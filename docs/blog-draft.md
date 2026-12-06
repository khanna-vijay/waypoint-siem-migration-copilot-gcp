# Don't Trust the LLM, Replay It: Proof-Carrying SIEM Migration with Gemini, Spanner Graph and TimesFM

*By Vijay Khanna, Customer Engineer, Google Cloud* · **Draft v0.2. Not for publication until reviewed.**

> All data in this post and the companion repo is synthetic. The legacy rule format shown is a neutral schema designed for this project and is not any vendor's proprietary format.

---

Ask a security architect about the hardest part of moving from an on-premises SIEM to a cloud-native one, and they won't talk about data volume. They'll talk about **content**. Years of correlation rules, hand-tuned regex parsers and saved searches encode an organization's detection knowledge, and nobody fully remembers why half of them exist.

Migrations stall here. A mid-size estate might hold 150+ rules and dozens of custom parsers. Each rule has to be understood, rewritten in a new language, and then trusted to fire on exactly the same activity as before. Get it wrong and you've quietly opened a detection gap on cut-over day.

Large language models are obviously good at "translate this rule". Obviously isn't good enough in security. A rule that *looks* right but uses a 5-minute window where the original used 10 minutes is worse than no rule at all, because everyone believes they're covered.

So we built **Waypoint**, a reference architecture on Google Cloud built around one principle:

> **No rule counts as converted until a machine has proved it behaves the same.**

## The architecture in one picture

```mermaid
flowchart LR
  X[Legacy exports] --> G[(Cloud Storage)]
  G -->|Eventarc| W[Workflows]
  W --> I[Inventory job<br/>Cloud Run · DLP]
  I --> S[(Spanner Graph<br/>migration knowledge graph)]
  S <--> A[ADK pipeline on Agent Runtime<br/>Analyze → Convert → Replay gate → Review → Record]
  A <--> R[Replay engine<br/>Cloud Run]
  I --> B[(BigQuery)]
  B --> F[AI.FORECAST · K-means<br/>sizing & cohorts]
  S --> T[Cloud Translation<br/>LLM + Adaptive MT + glossary]
  S --> C[App Engine console]
  S --> E[Gemini Enterprise agent]
```

There are four ideas in it, and each one maps to a Google Cloud capability that matured in 2025–26.

## 1. Treat the migration estate as a graph, in Spanner

A migration isn't a list of rules. It's a dependency graph: customers ingest log sources, log sources go through parsers, parsers emit fields, rules use fields, and rules detect MITRE ATT&CK techniques. The questions that matter are path questions:

- *If we don't migrate this parser, which detections break?*
- *Which techniques lose coverage if these 12 rules stay blocked?*
- *Have we converted something like this before?*

**Spanner Graph** lets us model that directly with a property graph over ordinary tables. The coverage question becomes one GQL query:

```sql
GRAPH MigrationGraph
MATCH (c:Customer {customer_id: @customer})-[:INGESTS]->(:LogSource)
      -[:PARSED_BY]->(p:Parser {parser_id: @parser}),
      (p)-[:EMITS]->(f:Field)<-[:USES_FIELD]-(r:LegacyRule)-[:DETECTS]->(t:MitreTechnique),
      (c)-[:OWNS]->(r)
WHERE NOT EXISTS {            -- ignore fields another parser of this customer also emits
  MATCH (c)-[:INGESTS]->(:LogSource)-[:PARSED_BY]->(p2:Parser)-[:EMITS]->(f)
  WHERE p2.parser_id <> @parser }
RETURN t.technique_id, COUNT(DISTINCT r.rule_id) AS rules_at_risk
GROUP BY t.technique_id ORDER BY rules_at_risk DESC;
```

The same database also stores a vector embedding and a full-text index for every rule. That one store gives us a **migration flywheel**. Before converting a rule, an exact nearest-neighbour search finds the three closest conversions in a **vendor-owned or anonymized exemplar library** and hands them to the model as worked examples. One customer's rules are never shown to the model while it converts another customer's rules; approved conversions join the library only after anonymization. Graph, vectors, text and transactional state all live together, so concurrent agents never read a half-updated conversion.

## 2. Convert with agents, and gate every conversion on replay parity

The conversion pipeline is built with the **Agent Development Kit (ADK)** and deployed on **Agent Runtime** (formerly Agent Engine). Only two of its steps are LLMs:

1. **Analyzer** (deterministic). Parses the legacy rule into a neutral intermediate representation (IR) and tries a **deterministic transpiler** first. Cleanly structured rules never need a model.
2. **Converter** (Gemini 3.1 Pro). Handles what the transpiler declines: conditions written only in free text, odd constructs, malformed windows. It gets the IR, the customer's real field mappings and up to three library exemplars, and emits a target rule plus a portable **Sigma** rule, constrained to a JSON schema.
3. **Replay gate** (deterministic). No LLM judgment here. A custom ADK `BaseAgent` calls a replay engine on Cloud Run and writes the score into session state itself, so no model can alter it.
4. **Reviewer** (Gemini Flash). Checks a rubric: logic fidelity, field validity, MITRE mapping.
5. **Parity gate and record step** (deterministic). Exit the loop on a clean pass, keep the best attempt, and write the outcome to Spanner in one transaction.

The replay gate is the heart of the system. For every rule, a scenario generator creates about 800 boundary-targeted events, and a shared 50,000-event noise stream is replayed too:

- **Positive** events that should fire.
- **Near-miss** events that must *not* fire: threshold minus one, the window plus one second, the wrong group key, the wrong order.
- **Noise.**

The stream runs through *two* evaluators: one that implements the legacy semantics, and one for the new rule (Sigma is compiled to SQL via pySigma and run in DuckDB). Then we compare alerts:

```python
def parity(legacy, target, tol_s):
    """F1 with one-to-one matching on group key within a time tolerance."""
    unmatched, tp = list(target), 0
    for a in legacy:
        m = next((b for b in unmatched
                  if b.group_key == a.group_key and abs(b.ts - a.ts) <= tol_s), None)
        if m:
            unmatched.remove(m); tp += 1
    fp, fn = len(unmatched), len(legacy) - tp
    return 2 * tp / (2 * tp + fp + fn)   # every suite has ≥ 1 positive where legacy fires
```

F1 ignores true negatives, so near-miss events are checked separately: neither rule may fire on them.

Routing is simple:
- **F1 ≥ 0.98, near-miss clean and reviewer approves:** auto-approved.
- **Best attempt ≥ 0.90:** human review, with Gemini explaining the diff in plain English.
- **Otherwise:** after up to three attempts, the rule is marked *blocked* with a reason in the graph.

ADK expresses this with a `LoopAgent` whose last step is a small deterministic gate that escalates (the same mechanism as ADK's `exit_loop` tool) on a clean pass:

```python
class ParityGate(BaseAgent):
    async def _run_async_impl(self, ctx):
        p, r = ctx.session.state["parity"], ctx.session.state["review"]
        ok = p["f1"] >= 0.98 and p["near_miss_ok"] and r["approve"]
        yield Event(author=self.name, actions=EventActions(escalate=ok))

pipeline = SequentialAgent(name="waypoint", sub_agents=[
    analyzer,
    LoopAgent(name="convert_loop", max_iterations=3,
              sub_agents=[converter, replay_gate, reviewer, ParityGate(name="parity_gate")]),
    record_result,
])
```

**Lesson learned:** test the evaluators before you test the model. We use property-based tests (Hypothesis) that generate random IRs and check that a deterministic reference conversion yields identical alerts under both evaluators. If the referee is wrong, every parity score is fiction. Then we test the referee's eyesight: a **mutation suite** of 200 deliberately broken conversions (threshold off by one, swapped group key, dropped negation) must be caught at least 95% of the time.

**Be honest about where the LLM helps.** On cleanly structured synthetic XML, a deterministic transpiler should score close to 100%. So we report three numbers: the transpiler baseline, the end-to-end result, and the LLM alone on rule *templates it has never seen*. The LLM earns its place on messy rules, unseen patterns and, eventually, real exports.

## 3. Size the target and plan waves with zero-training forecasting

Every migration needs answers to "how big will the new tenant be?" and "when will our services team be overloaded?". Usually those answers come from a spreadsheet and a hunch.

**BigQuery's `AI.FORECAST`** runs Google's TimesFM foundation model directly in SQL. Licence tiers are driven by sustained peaks, not hourly noise, so we roll 12 months of hourly EPS up to a daily 95th percentile and forecast that, with no model training:

```sql
SELECT *
FROM AI.FORECAST(
  TABLE waypoint.eps_daily_p95,
  data_col => 'p95_eps', timestamp_col => 'day',
  id_cols => ['customer_id'],
  horizon => 90, confidence_level => 0.80);
```

We pick the smallest licence tier above the forecast's upper bound, then back-test on a 60-day hold-out: does the forecast pick the same tier the actuals would have? (Target: yes for at least 80% of customers, with WAPE reported per customer.) TimesFM 3.0, in Preview, can also take future covariates such as a planned onboarding. Then a **BigQuery ML K-means** model, with k swept from 4 to 6 and chosen by the Davies-Bouldin index, groups customers into migration cohorts by complexity: rule count, share of custom parsers, share of hard multi-stage rules, peak EPS and language. Waves become an informed plan instead of a first-come queue.

## 4. Localize the human parts, faithfully

Detection logic doesn't need translating, but people do. Runbooks, rule descriptions and cut-over checklists often go to SOC teams working in Arabic, Japanese, Spanish or German. Generic machine translation tends to "helpfully" translate field names and technique IDs.

We use **Cloud Translation** in two modes:
- The **Translation LLM** with a **glossary** (glossaries live in `us-central1`, so that's where we call it): a protected list of security terms plus a do-not-translate list for field names, MITRE IDs and CLI snippets.
- **Adaptive MT**, which matches house style from a few hundred reference sentence pairs.

An evaluation notebook scores both against plain NMT, and a simple script checks glossary adherence on every output.

## Putting it in front of people

Two surfaces sit on top of the graph:

- An **App Engine** console behind Identity-Aware Proxy: the portfolio view, per-customer readiness, a MITRE coverage heatmap, and rule diffs side by side. It scales to zero when nobody is looking. The console can only *read* the graph; its **Approve** button calls an agent operation that verifies the user's IAP identity and records it with the approval.
- A **Gemini Enterprise** agent, so a services engineer or customer-success manager can ask, *"What's blocking this customer's migration, and what should I tell them this week?"* It answers from Spanner and BigQuery, not from vibes, and drafts the update email.

## What we measured

On a synthetic estate of 40 customers, ~6,000 rules and ~900 parsers:

| Metric | Target | Result |
|--------|--------|--------|
| Rules auto-verified end to end (transpiler + LLM) | ≥ 85% | _TBD_ |
| LLM alone on held-out rule templates | ≥ 80% | _TBD_ |
| Transpiler baseline | reported | _TBD_ |
| Golden-set (120 rules) semantic match | ≥ 90% | _TBD_ |
| Injected faults caught by the harness | ≥ 95% | _TBD_ |
| Coverage-gap scenarios answered correctly | 10/10 | _TBD_ |
| Licence tier correct in back-test | ≥ 80% of customers | _TBD_ |
| Cloud cost per converted rule | — | _TBD_ (estimate: $0.04–$0.10) |

*(Results will be filled in from the repo's eval reports before publication. Effects on services hours and migration duration are projections until a pilot on real estates measures them.)*

## Lessons learned

1. **Deterministic first, LLM second.** Parsing XML, transpiling clean rules, scoring parity and writing state need no model. Save the model for the parts that need judgment.
2. **Proof beats confidence.** A parity score turns a model's output into evidence a security team can sign off on.
3. **Put the knowledge in a graph.** Coverage, blockers and similarity are all graph questions. Keeping vectors and full-text search next to the graph removes a whole class of sync bugs.
4. **Every conversion should make the next one cheaper, without leaking.** Anonymized, approved conversions join the exemplar library, so quality goes up as the program migrates more estates.
5. **Localize with constraints.** Glossaries and adaptive references matter more than model size for technical documents.

## Try it

This repository currently publishes the **design**: architecture, schemas, signature queries, IAM, cost model, evaluation protocol and delivery plan, plus editable figures. The reference implementation described in the design (synthetic data generator, Terraform, services, agents and evaluation harness) is planned. Watch the repository for updates, and open an issue if you build it yourself.

- **Design:** [`solution-design.md`](solution-design.md) (also as DOCX and PDF)
- **Repo:** https://github.com/khanna-vijay/waypoint-siem-migration-copilot-gcp

*Next in this series: real-time behavior analytics with Bigtable continuous materialized views and Spanner Graph, then UEBA for AI agents.*
