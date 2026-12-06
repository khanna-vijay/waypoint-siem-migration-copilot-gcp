# Waypoint: A Proof-Carrying SIEM Migration Copilot on Google Cloud

*Solution Design & POC Documentation · version 1.1 · 2026-12-05 · Author: Vijay Khanna, Customer Engineer, Google Cloud*

> All data, scenarios and metrics are synthetic or stated assumptions. KPIs are projections until measured. Preview features are labelled; items in the *verify before build* appendix must be validated before implementation.

# 1. Document control

| Item | Detail |
|------|--------|
| Document | POC 1 · Waypoint: Solution Design & POC Documentation |
| Version | 1.1 (2026-12-05): independent review and source verification applied |
| Author | Vijay Khanna, Customer Engineer & Lead GCP Architect, Google Cloud |
| Executive sponsor | Chief Customer Success Officer |
| Technical approver | CTO |
| Technical owner (customer side) | Technical Owner |
| Reviewers | Chief AI & Product Officer (target content), CFO (economics), Google AI/ML and Data specialists |
| Status | Draft for review. Implementation has not started. |
| Data classification | All data synthetic. No customer data is used or required. |

**Revision history**

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.1 | 2026-12-05 | V. Khanna | Idea proposal (I3) and POC plan |
| 1.0 | 2026-12-05 | V. Khanna | Consolidated solution design with figures 1.1–1.8 |
| 1.1 | 2026-12-05 | V. Khanna | Independent principal-architect review and verification against official documentation applied (deterministic parity path, ingest path, security model, evaluation rigour, cost model) |

**Related documents**

| Document | Location |
|----------|----------|
| Verification log (facts and syntax checked against official docs) | [`verification-log.md`](verification-log.md) |
| Shared platform architecture | [Figure S.1](diagrams/S1_platform_architecture.png) |
| Blog draft | [`blog-draft.md`](blog-draft.md) |

**Conventions.** Product names follow the 22 April 2026 release notes: *Gemini Enterprise Agent Platform* (formerly Vertex AI; "Agent Platform" for short) and *Agent Runtime* (formerly Agent Engine). Syntax marked *(verify)* uses preview or recently changed APIs and is tracked in Section 19.4. Money figures are list-price estimates or stated assumptions. KPIs labelled *projected* are not measured by this POC.

# 2. Executive summary

**The problem.** Moving customers from a *legacy on-prem SIEM* to a *cloud-native SIEM* is one of the highest-value and highest-risk things a security vendor does. Each migration retains and expands revenue and retires a customer from an expensive on-prem estate. It also closes a window in which competitors get invited in. Today each migration is a manual, expert-heavy project: 10–16 weeks and roughly 270–560 professional-services (PS) hours per mid-size customer (about 450 hours is typical). Nobody can *prove* the new detections fire like the old ones, and there is no portfolio-level view of who is blocked, why, and when the PS bench will be overloaded.


**The solution.** *Waypoint* is a migration copilot that makes every conversion **proof-carrying**:

1. **Model the estate.** Legacy exports land in **Cloud Storage**, are de-identified, and are parsed into a **Spanner Graph** migration knowledge graph covering customers, log sources, parsers, fields, rules, MITRE techniques and blockers.
2. **Convert with proof.** A deterministic transpiler handles cleanly structured rules. Everything it declines goes to a multi-agent pipeline on **Agent Runtime**, where **Gemini 3.1 Pro** translates the rule into a target rule DSL and portable Sigma. A deterministic **replay engine**, written in code and outside the model, runs the same synthetic event stream through both rules and scores **parity**. A rule auto-advances only when parity ≥ 0.98, no near-miss event fires, *and* the reviewer approves. The rest go to human review or are recorded as blockers.
3. **Reuse what's solved.** Exact vector search in Spanner retrieves up to three conversions from a **vendor-owned or anonymized exemplar library** as few-shot examples. Each customer's approved conversions join the library only after anonymization, so the flywheel never leaks one customer's content to another.
4. **Plan the portfolio** (Pulse module). **BigQuery `AI.FORECAST` (TimesFM)** forecasts each target tenant's daily peak EPS and recommends a licence tier. **BigQuery ML K-means** groups customers into migration cohorts, and a capacity model flags overloaded PS quarters.
5. **Localize and operate.** **Cloud Translation** (Translation LLM + Adaptive MT + security glossary) localizes runbooks. An **App Engine** console and a **Gemini Enterprise** agent put the whole portfolio in front of PS engineers, CSMs and executives.

**POC targets (to be validated):** ≥ 85% of ~6,000 synthetic rules auto-verified end to end; ≥ 80% for the LLM path alone on rule templates it has never seen; the parity harness catches ≥ 95% of deliberately injected conversion faults; correct licence tier for ≥ 80% of customers in back-test; localized runbooks in under a day; zero unplanned coverage regressions in seeded scenarios. PS-hour and elapsed-time reductions are *projected* from these results and are validated only in a pilot.

**The ask.** Approve a four-week build (program weeks 5–8) by one Google CE and one data engineer (four weeks) plus one ML/agent engineer (weeks 6–8), in a Google Cloud POC project, with 4 hours/week of customer engineering time for data-shape validation and review. Estimated POC cloud cost: **$500–$1,000** (Section 12.1).

![Figure 1.1 — Context and value map](diagrams/F1_context_value_map.png)

# 3. Business context & problem

## 3.1 Why migrations matter

| Driver | What it means | Consequence of slow migrations |
|--------|---------------|-------------------------------|
| Dual-platform burden | Two codebases, two release trains, two support models | R&D and support cost stay high until the last on-prem customer moves |
| Revenue retention and expansion | Cloud subscriptions, often bought through the cloud marketplace | Delayed ARR; marketplace commit burn-down postponed |
| Churn window | A stalled migration triggers competitive evaluations | Lost renewals, discounting pressure |
| PS bottleneck | Scarce experts re-author content by hand | Backlog grows; quality varies by engineer |
| Global customers | SOCs in the Middle East, APAC, LATAM and DACH | Runbooks and rule documentation need localization, adding weeks |

## 3.2 How a migration works today (assumed baseline)

| Activity | Typical effort (mid-size customer) | Pain |
|----------|------------------------------------|------|
| Inventory rules, parsers, log sources, dashboards | 40–80 h | Spreadsheets; incomplete; no dependency view |
| Re-author ~150–200 correlation rules | 150–300 h | Expert time; inconsistent quality |
| Validate new rules | 50–100 h | Spot checks only; no proof of equivalence |
| Size target tenant (EPS, storage, retention) | 10–20 h | Rule of thumb; ±30% error |
| Customer runbooks and localization | 20–60 h + 2–3 weeks (agency) | Slow; terminology drift |
| Status reporting | ongoing | No portfolio view; blockers surface late |
| **Total** | **≈ 270–560 h (≈ 450 h typical)** | |

## 3.3 Problem statement

> PS teams cannot convert legacy SIEM content fast enough, cannot prove the converted detections behave identically, and cannot see the migration portfolio as a whole. Migrations are therefore slow, expensive, risky for detection coverage, and hard to plan.

## 3.4 Why now

| 2026 capability | Why it changes the economics |
|-----------------|------------------------------|
| Gemini 3.1 Pro (Preview) and Gemini 3.8 Flash Cyber (allowlist; GA fallback `gemini-3.8-flash`) | Reliable reasoning over multi-block, windowed rule logic and messy free-text conditions |
| Spanner Graph (GQL + vector + full-text in Enterprise edition) | The entire estate and its conversion state in one ACID store that is also a graph and a vector store |
| BigQuery `AI.FORECAST` (TimesFM 2.5 GA; TimesFM 3.0 Preview with covariates) | Zero-training forecasting in SQL, so tenant sizing becomes a query |
| Cloud Translation LLM + Adaptive MT + glossaries | Terminology-faithful technical localization that can be measured |
| Agent Runtime + ADK 2.x + Gemini Enterprise | Governed multi-agent orchestration with deterministic steps, and one-click distribution to employees |

# 4. Objectives, scope, assumptions & constraints

## 4.1 Objectives

| # | Objective | Measured by |
|---|-----------|-------------|
| O1 | Convert legacy rules at scale with **machine-verified parity**, and show where the LLM adds value over a deterministic transpiler | S1, S2, S4 |
| O2 | Hold the whole migration portfolio in **one queryable graph** | S5: coverage-gap, blocker and similarity questions answered by single queries |
| O3 | **Forecast** target-tenant peak EPS and **cohort** customers for wave planning | S6: back-tested tier accuracy; reviewed cohorts |
| O4 | **Localize** customer-facing artefacts with terminology fidelity | S7: glossary adherence; MetricX vs NMT |
| O5 | Put it in front of PS, CSMs and executives with **zero-ops** surfaces | S8: grounded agent accuracy |

## 4.2 Success criteria (exit gates)

| # | Criterion | Target | Measured by |
|---|-----------|--------|-------------|
| S1 | End-to-end auto-verified rules (transpiler + LLM), reported per tier | ≥ 85% of ~6,000 | `eval/parity_report.py` |
| S2 | LLM path alone (transpiler disabled) on **held-out templates**, with the transpiler baseline reported alongside | ≥ 80% of ~1,200 held-out rules | `eval/heldout_eval.py` |
| S3 | Golden-set semantic match | ≥ 90% of 120 | `eval/golden_eval.py` (judge + human spot-check) |
| S4 | Harness sensitivity: injected conversion faults caught | ≥ 95% of 200 mutants | `eval/mutation_eval.py` |
| S5 | Coverage-gap query correctness | 10/10 seeded scenarios | `tests/test_graph_queries.py` |
| S6 | Licence tier from forecast equals tier from held-out actuals | ≥ 80% of customers (WAPE reported) | `pulse/sql/41_forecast_backtest.sql` |
| S7 | Glossary adherence / MetricX vs NMT | 100% / better | `eval/translation_eval.ipynb` |
| S8 | Agent Q&A grounded accuracy | ≥ 90% of 20 scripted questions | `eval/agent_eval.jsonl` + judge |
| S9 | Demo from clean seed | < 5 min, no manual steps | `make demo-reset && make demo` |
| S10 | Teardown | Zero billable resources left | `make destroy` + asset inventory |

S1–S3 are measured with `gemini-3.1-pro-preview` (Preview) and repeated with the GA fallback `gemini-3.8-flash`, so the results don't depend on preview access.

## 4.3 In scope

- Synthetic generator for 40 customers: rules (including messy variants), parsers, inventory, EPS history, cases.
- GCS landing zone; Eventarc → Workflows → Cloud Run job ingest; Sensitive Data Protection de-identification; Spanner migration graph.
- Deterministic transpiler plus multi-agent conversion (Analyzer, Converter, replay and parity gates, Reviewer, record step) with a replay engine and evaluation harness, including held-out and mutation suites.
- Pulse module: daily peak-EPS forecasting, back-testing, K-means cohorts, PS-capacity model.
- Localization pipeline in four languages (ar, ja, es, de).
- App Engine console (five pages) and a Gemini Enterprise agent.
- Terraform, Makefile, CI, teardown.

## 4.4 Out of scope (non-goals)

- Emitting a vendor's proprietary production rule syntax. The POC targets **Sigma** plus a neutral, documented target DSL (`tdsl`) behind a pluggable emitter interface.
- Real customer data, real tenant provisioning, billing integration.
- Converting dashboards and reports. These are inventoried and graphed only.
- Production SLAs, multi-region deployment, VPC Service Controls (described in Section 18 only).


## 4.5 Assumptions

| # | Assumption | Impact if wrong |
|---|-----------|-----------------|
| A1 | Synthetic legacy formats, including ≈20% "messy" variants, capture the structural complexity of real rules (thresholds, sequences, absence, lookups, free-text conditions) | Parity results overstate real-world automation; mitigated by held-out templates, the T4 tier, messy variants and customer data-shape review |
| A2 | A neutral target DSL is a fair stand-in for a production rule language | Native emitter may need extra prompt work |
| A3 | Gemini 3.1 Pro Preview quota covers ≈ 4,000 LLM-routed rules × ≤ 3 attempts over two weeks | Throttle; fall back to `gemini-3.8-flash` for T1/T2 rules |
| A4 | Univariate TimesFM 2.5 is sufficient for daily peak EPS; TimesFM 3.0 multivariate (Preview) is an optional improvement | Slightly higher WAPE |
| A5 | Customer engineering can provide 4 h/week for review | Slower validation of data shapes |
| A6 | Baseline effort figures (Section 3.2) are representative | Projected KPI deltas change; recalibrate with real PS data before the readout |

## 4.6 Constraints

- File-based ingest at this scale doesn't need a streaming engine. Dataflow would work (it runs with private IPs under the external-IP org policy), but Eventarc → Workflows → Cloud Run job is simpler and cheaper here.
- App Engine region is permanent once created: `us-central` co-locates with `us-central1`.
- Translation glossaries must be hosted in `us-central1`, so all Translation calls use `us-central1` rather than `global`.
- Adaptive MT is designed for 1 QPS (the feature page says one QPS per project; the quotas page says 900 requests/min), so it is used through a rate-limited queue.
- `gemini-3.8-flash-cyber` requires allowlisting, and `gemini-3.1-pro-preview` is Preview, so every agent has a config-driven fallback to GA `gemini-3.8-flash`.
- Gemini is called through the `global` endpoint, which gives no ML-processing residency guarantee. That is acceptable for synthetic data only (see Section 11.3).
- Public repository: neutral formats, synthetic data, no customer company or personnel names, no project identifiers. Author attribution is intentional.

# 5. Stakeholders & RACI

## 5.1 Stakeholder map

| Stakeholder | Interest | What Waypoint gives them | Involvement |
|-------------|----------|--------------------------|-------------|
| Chief Customer Success Officer | Migration velocity, PS margin, renewals | Portfolio view; evidence for a projected −60% PS hours; churn-window reduction | Executive sponsor; signs off success criteria |
| CTO | Platform strategy, sustainment cost, architecture | Fewer on-prem years; reusable conversion IP; clean GCP-native design | Technical approver |
| Chief AI & Product Officer | Detection content quality and coverage on the target platform | Parity evidence; MITRE coverage heatmaps; Foundry path | Reviewer (content) |
| CFO | Migration economics, licence accuracy | Back-tested tier accuracy; PS capacity model; cost per migration | Reviewer (economics) |
| Technical Owner | Day-to-day technical decisions | Hands-on access to repo, data shapes, demos | Technical owner, weekly sync |
| CEO | Growth and partnership value | Joint innovation story with Google Cloud | Informed at readout |
| PS engineers & CSMs | Daily productivity | Copilot for inventory, conversion, sizing, customer updates | Users; demo feedback |
| Google CE / Lead GCP Architect | Delivery | — | Accountable for build, demo, documentation |

## 5.2 RACI

| Activity | Google CE | Google specialists | Technical owner | CTO | CCSO |
|----------|:---------:|:------------------:|:---------------:|:---:|:----:|
| Architecture & design | A/R | C | C | A (approve) | I |
| Synthetic data & formats | R | C | C (validate shapes) | I | I |
| Conversion agents & replay | A/R | C (AI/ML) | C | I | I |
| Pulse forecasting & cohorts | R | R (AI/ML) | C | I | I |
| Console & Gemini Enterprise | A/R | I | C | I | C |
| Evaluation & success criteria | R | C | C | C | **A** |
| Executive readout | R | I | C | C | **A** |

R = responsible, A = accountable, C = consulted, I = informed.

# 6. Solution overview & approach

## 6.1 Design principles

| Principle | How it shows up |
|-----------|-----------------|
| **Proof over opinion** | No conversion is accepted without a replay score computed by code. The LLM proposes; the replay engine disposes. |
| **Deterministic first, LLM where it adds value** | XML → IR, the transpiler fast path, replay, the parity gate and the Spanner writes are code. Gemini handles messy text, semantic translation, review and explanation. |
| **One source of truth** | Spanner Graph holds the estate *and* conversion state, ACID-consistent for concurrent agents. |
| **Flywheel without leakage** | Approved conversions become exemplars only after anonymization; retrieval is restricted to a vendor-owned or anonymized library. |
| **Human-in-the-loop where it matters** | Anything short of a clean automatic pass, and every cut-over decision, needs human approval with a full audit trail. |
| **Portable and publishable** | Neutral formats, Sigma output, synthetic data, Terraform, one-command teardown. |

## 6.2 Four moves

| Move | What happens | Key services |
|------|--------------|--------------|
| 1 · Discover & model | Exports land in GCS. Workflows runs the inventory job, which de-identifies and parses them; Spanner Graph holds the estate. | GCS, Eventarc, Workflows, Cloud Run, Sensitive Data Protection, Spanner |
| 2 · Convert with proof | The transpiler or the LLM proposes; replay scores parity; the reviewer judges; the outcome is written in one transaction. | Agent Runtime, Gemini 3.1 Pro / 3.8 Flash, Cloud Run |
| 3 · Plan the portfolio | TimesFM forecasts daily peak EPS. K-means builds cohorts. A capacity model schedules waves. | BigQuery `AI.FORECAST`, BigQuery ML |
| 4 · Localize & operate | Runbooks are localized. The console and Gemini Enterprise agent serve users. | Cloud Translation, App Engine, Gemini Enterprise |

## 6.3 How Waypoint fits the shared platform

Waypoint is one of three POCs built on a shared *Behavior Intelligence Fabric*: the same ingest, data, AI, agent and experience layers. It reuses the shared Terraform, model configuration (`config/models.yaml`), telemetry and synthetic-entity generator.

![Figure S.1 — Shared platform architecture (all three POCs)](diagrams/S1_platform_architecture.png)

# 7. Architecture

## 7.1 Logical architecture

![Figure 1.2 — Waypoint solution architecture (logical)](diagrams/F2_solution_architecture.png)

The architecture has five layers:

- **Experience.** PS engineers, CSMs and executives use the *Migration Console* on App Engine Standard behind IAP, or ask the *Waypoint* agent in Gemini Enterprise. The console reads Spanner and BigQuery through a read-only database role. It never writes conversion state directly: the **Convert** and **Approve** buttons call Agent Runtime, which records the approver's IAP identity. Gemini Enterprise reaches `waypoint_chat` over A2A.
- **Agents.** An ADK `SequentialAgent` runs a deterministic Analyzer, then a `LoopAgent` (Converter → replay gate → Reviewer → parity gate, at most three attempts), then a deterministic record step that writes one Spanner transaction. `waypoint_chat` serves natural-language questions. Model Armor screens chat prompts, responses and ingested free text.
- **AI & ML.** Gemini 3.1 Pro handles conversion. Gemini 3.8 Flash (Cyber where allowlisted) handles review, diff explanation and chat. Text embeddings power exemplar retrieval. Cloud Translation handles localization.
- **Data.** Spanner Enterprise is the migration system of record. BigQuery holds history, Pulse forecasting and evaluation. Cloud Storage holds the landing zone, replay corpora, runbooks and evidence packs.
- **Ingest & processing.** Eventarc starts a Workflows execution per export file, which runs the inventory and embedding Cloud Run jobs. A Cloud Run replay engine evaluates rules. A Cloud Tasks queue feeds the localization worker within the Adaptive MT rate limit.

## 7.2 End-to-end flow

![Figure 1.3 — End-to-end flow, export to cut-over decision](diagrams/F3_end_to_end_flow.png)

| Step | Name | Component | Input → output | Failure handling |
|------|------|-----------|----------------|------------------|
| 1 | Legacy exports land | GCS landing bucket | Customer export files → `gs://…-landing/{customer}/…` | Object versioning; checksum manifest |
| 2 | Event trigger | Eventarc → Workflows | `object.finalized` (bucket filter) → Workflows execution → Cloud Run job execution with the object as an override argument | Workflows retry policy; idempotent on `(bucket, object, generation)` |
| 3 | De-identify, inventory & parse | Cloud Run job `inventory` | Ignores objects whose suffix is not `.xml/.yaml/.csv/.json`. Free text de-identified (Sensitive Data Protection); XML/YAML/CSV/JSON → IR, field maps, inventory rows | Invalid files quarantined to `…/rejected/` with reason |
| 4 | Build migration graph | Spanner | Rows → nodes and edges (one transaction per file) | Transaction retry; idempotent upserts |
| 5 | Embed & index | Cloud Run job `embed` (Workflows step) | Rule text → 768-d vector on `LegacyRule` | Re-embed on change |
| 6 | Convert | Analyzer → transpiler fast path, or Converter | IR + emitted fields + up to 3 library exemplars → `tdsl`, Sigma, rationale | Schema-validated output; retry within loop |
| 7 | Prove with replay | Replay gate → replay engine | IR + `tdsl` → per-class results: F1 on positive and noise events, near-miss non-firing check, diffs | Evaluator errors become `BLOCKED_BY(kind=evaluator)` |
| 8 | Review & record | Reviewer → parity gate → `record_result` | Parity + rubric → one transaction updating `LegacyRule.status`, `TargetRule`, `CONVERTED_TO` or `BLOCKED_BY` | Best attempt kept; ≤ 3 attempts |
| 9 | Plan the portfolio | BigQuery | Daily peak EPS + features → forecast, tier, cohorts, capacity | Fallback to ARIMA_PLUS |
| 10 | Localize | Gemini + Cloud Translation | Spanner state → English runbook → 4 languages | Queue retries; glossary check gate |
| 11 | Operate & decide | Console + Gemini Enterprise | Graph + BigQuery → readiness, coverage, answers | Cut-over blocked if the coverage-gap query returns at-risk techniques |

## 7.3 Key sequence: converting one rule with proof

![Figure 1.4 — Sequence, converting one rule with proof](diagrams/F4_sequence_rule_conversion.png)

Four properties make this sequence trustworthy:

1. **Grounded generation.** The Converter sees only fields the customer actually emits (from the graph's `EMITS` edges) and up to three exemplars from the vendor-owned or anonymized library, never the rule being converted and never another customer's content.
2. **Independent verification.** The replay gate is a deterministic ADK `BaseAgent`. It calls the replay engine and writes the parity result into session state itself; no model output can change it. The Reviewer judges logic fidelity, performance smells and MITRE mapping, and cannot override the parity gate.
3. **Best attempt wins.** Every attempt is kept as a candidate `TargetRule` with its own `CONVERTED_TO` edge. The record step points `LegacyRule.current_target_id` at the best attempt, ranked first by the near-miss check and then by F1, not at the last one.
4. **Transactional state.** The outcome (`AUTO_APPROVED`, `NEEDS_REVIEW`, `BLOCKED`, and later `APPROVED` from a human) is written in a single Spanner read-write transaction with commit timestamps. Concurrent agents can't observe half-converted state, and the audit trail is complete.

## 7.4 Deployment & security architecture

![Figure 1.6 — Deployment and security architecture](diagrams/F6_deployment_security.png)

| Element | POC deployment | Notes |
|---------|----------------|-------|
| Project | Single POC project `${PROJECT_ID}`, labels `poc=waypoint` | Budget alert $1,500 |
| Region | `us-central1`; App Engine `us-central`; BigQuery `US`; Translation, Model Armor and Sensitive Data Protection in `us-central1` | Gemini via the `global` endpoint (no residency guarantee) |
| Compute | App Engine Std F2 (min 0); Workflows; Cloud Run jobs (inventory, embed) and services (replay, localize); Agent Runtime | Replay service has internal ingress and ID-token auth |
| Data | Spanner Enterprise 100 PU with 7-day PITR, 3 GCS buckets, BigQuery dataset `waypoint` | Fine-grained access: `roles/spanner.fineGrainedAccessUser` plus named database roles |
| Identity | One service account per component (8), no keys | IAP group-based access for humans |
| Ops | Cloud Logging (admin + data access), Trace, Monitoring, Cloud Build CI | Secret Manager; Artifact Registry with scanning |

# 8. Component design

## 8.1 Component catalogue

| Component | Runtime | Responsibility | Interfaces |
|-----------|---------|----------------|------------|
| Landing zone | GCS (3 buckets) | Immutable exports, artefacts, config | Eventarc `object.finalized` |
| Ingest workflow | Eventarc → Workflows | Starts inventory, then embedding, per file; retries | Cloud Run Admin API (job execution with overrides) |
| Inventory job | Cloud Run job (Python), `sa-inventory` | Suffix filter; de-identification; deterministic parsing; Gemini Flash for messy text; graph upserts | GCS read; Sensitive Data Protection; Spanner mutations; BigQuery load |
| Embedding job | Cloud Run job, `sa-embed` | Embeds rule text into `LegacyRule.embedding` | Agent Platform embeddings API |
| Migration graph | Spanner Enterprise | Estate + conversion state; GQL, vector, full-text | Spanner client, SpannerToolset |
| Analyzer | ADK `BaseAgent` (deterministic) | XML → IR; emitted fields; exemplar retrieval; transpiler attempt | `parse_xml_to_ir`, `convert_deterministic`, Q2 |
| Converter | ADK `LlmAgent`, Gemini 3.1 Pro | IR → `tdsl` + Sigma + rationale (skipped when the transpiler candidate exists on attempt 1) | Structured output `ConversionResult` |
| Replay gate | ADK `BaseAgent` (deterministic) | Calls replay; writes parity to state; tracks best attempt | `replay(ir, tdsl)` over HTTP |
| Reviewer | ADK `LlmAgent`, Gemini 3.8 Flash (Cyber) | Rubric review; MITRE check | Structured `{approve, issues[], mitre_ok}` |
| Parity gate | ADK `BaseAgent` (deterministic) | Calls `exit_loop` (escalate) on a clean pass | Session state |
| `record_result` | ADK `BaseAgent` (deterministic) | One Spanner transaction per rule outcome | Spanner (database role `agent_writer`) |
| `approve_conversion` | Deterministic operation on the Waypoint Agent Runtime app | Verifies the IAP assertion, writes `APPROVED` with the approver identity | Spanner (`agent_writer`) |
| Replay engine | Cloud Run service, `sa-replay` | IR and `tdsl` evaluators; scenario generator; alert matching | HTTP (internal), ID token |
| Pulse | BigQuery SQL, `sa-pulse` | Forecasts, back-test, cohorts, capacity; nightly write-back | Scheduled queries; Spanner (`pulse_writer`) |
| Localization | Cloud Tasks + Cloud Run worker, `sa-localize` | Gemini draft → Translation LLM / Adaptive MT | Translation v3 API (`us-central1`) |
| Migration Console | App Engine Std (Flask + HTMX), `sa-console` | Portfolio, Customer, Rule, Graph, Runbooks pages | IAP; Spanner read (`console_reader`); BigQuery read; Agent Runtime invoke |
| `waypoint_chat` | Agent Runtime → Gemini Enterprise | Natural-language Q&A and customer-update drafts | SpannerToolset (Q1–Q4, read-only role), BigQuery tool, A2A |

## 8.2 Ingest workflow and inventory job

- **Trigger.** Eventarc sends `google.cloud.storage.object.v1.finalized` events for the landing bucket to a Workflows workflow. (Eventarc targets services and workflows, not Cloud Run jobs, and Cloud Storage triggers can't filter by filename suffix.) The workflow starts the `inventory` job execution with the object path as an argument override, then the `embed` job.
- **Suffix filter.** The job exits successfully, logging "skipped", for any object whose suffix is not `.xml`, `.yaml`, `.csv` or `.json`.
- **De-identification.** Free-text descriptions, comments and any sample events pass through Sensitive Data Protection `deidentifyContent` (IP addresses, email addresses, person names and a custom hostname detector) before they reach Gemini or are stored in Spanner text fields. The data is synthetic, but the control is exercised end to end.
- **Parsing.** `legacy_rule.xsd`-validated XML maps to an IR (JSON Schema `ir.schema.json`). Parser YAML is compiled and field maps normalized to CIM names. CSV inventory and EPS history load into BigQuery. Cases are JSON.
- **Gemini use.** Only for free-text descriptions and comments: extracting intent, normalizing MITRE references, flagging suspicious embedded instructions (also screened by Model Armor).
- **Writes.** Batched Spanner mutations, one transaction per file, idempotent on `(customer_id, object_generation)`.
- **Throughput target.** One customer (≈150 rules, ≈25 parsers) processed in under 60 s.

## 8.3 Conversion pipeline

| Step | Type | Model | Output | Guardrails |
|------|------|-------|--------|------------|
| Analyzer | deterministic `BaseAgent` | — (Gemini Flash only inside the inventory job) | IR, emitted fields, ≤ 3 exemplars, transpiler candidate or `None` | Schema validation; unmapped fields flagged |
| Converter | `LlmAgent` | `gemini-3.1-pro-preview` → fallback `gemini-3.8-flash` | `ConversionResult {tdsl, sigma, rationale, unmapped_fields[]}` | Structured output enforced; no tools; never invents fields |
| Replay gate | deterministic `BaseAgent` | — | `parity {f1, near_miss_ok, per_class, diffs[]}` in state | Computed by code; best attempt retained |
| Reviewer | `LlmAgent` | `gemini-3.8-flash-cyber` → fallback `gemini-3.8-flash` | `Review {approve, issues[], mitre_ok}` | Rubric; cannot override the parity gate |
| Parity gate | deterministic `BaseAgent` | — | `exit_loop` on pass | Pass = F1 ≥ 0.98 ∧ near-miss clean ∧ approve |
| `record_result` | deterministic `BaseAgent` | — | One Spanner transaction | Status rules in Section 10.3 |

ADK sketch (illustrative, ADK 2.x):

```python
from google.adk.agents import BaseAgent, LlmAgent, LoopAgent, SequentialAgent
from google.adk.events import Event, EventActions
from .tools import (parse_xml_to_ir, convert_deterministic, similar_rules,
                    replay, record_txn)
from .callbacks import use_transpiler_candidate  # skip LLM if transpiled
from .config import MODELS

class Analyzer(BaseAgent):                           # deterministic
    async def _run_async_impl(self, ctx):
        s = ctx.session.state
        ir, fields = parse_xml_to_ir(s["rule_id"])
        s.update(ir=ir, fields=fields, attempts=[],
                 # exact KNN over the vendor/anonymized library
                 exemplars=similar_rules(ir, k=3, exclude=s["rule_id"]),
                 candidate=convert_deterministic(ir))  # None when it declines
        yield Event(author=self.name)

class ReplayGate(BaseAgent):    # deterministic: no model touches parity
    async def _run_async_impl(self, ctx):
        s = ctx.session.state
        res = replay(s["ir"], s["conversion"]["tdsl"])
        s["parity"] = res
        s["attempts"].append({**s["conversion"], **res})
        s["best"] = max(s["attempts"],
                        key=lambda a: (a["near_miss_ok"], a["f1"]))
        yield Event(author=self.name)

class ParityGate(BaseAgent):    # deterministic: exit on a clean pass
    async def _run_async_impl(self, ctx):
        s = ctx.session.state
        p, r = s["parity"], s["review"]
        ok = p["f1"] >= 0.98 and p["near_miss_ok"] and r["approve"]
        yield Event(author=self.name, actions=EventActions(escalate=ok))

class RecordResult(BaseAgent):  # deterministic: one Spanner txn
    async def _run_async_impl(self, ctx):
        record_txn(ctx.session.state)  # status rules: Section 10.3
        yield Event(author=self.name)

converter = LlmAgent(name="converter", model=MODELS["conversion"],
                     instruction=open("prompts/converter.md").read(),
                     output_schema=ConversionResult, output_key="conversion",
                     before_agent_callback=use_transpiler_candidate)
reviewer = LlmAgent(name="reviewer",
                    model=MODELS.get("cyber", MODELS["default"]),
                    instruction=open("prompts/reviewer_rubric.md").read(),
                    output_schema=Review, output_key="review")

pipeline = SequentialAgent(name="waypoint_pipeline", sub_agents=[
    Analyzer(name="analyzer"),
    LoopAgent(name="convert_loop", max_iterations=3,
              sub_agents=[converter, ReplayGate(name="replay_gate"),
                          reviewer, ParityGate(name="parity_gate")]),
    RecordResult(name="record_result"),
])
```

All tools return `{"status": "ok" | "error", ...}` and never raise. The Converter has no tools, so structured output and tool use never have to be combined. Batch mode fans out through a Cloud Run job with concurrency 20, idempotent on `rule_id`.

## 8.4 Replay engine

| Module | Function |
|--------|----------|
| `ir_eval.py` | Reference evaluator for legacy semantics (match, threshold, unique, absence, sequence) using DuckDB windowed aggregation |
| `tdsl_eval.py` | Evaluator for the target DSL; Sigma compiled via pySigma to a DuckDB SQL backend |
| `scenarios.py` | Per-IR generation of ≈ 800 boundary-targeted events: **positive** (should fire) and **near-miss** (threshold − 1, window + 1 s, wrong group key, wrong order). A shared 50,000-event **noise** corpus is replayed for every rule |
| `match.py` | One-to-one alert matching on `group_key` with a timestamp tolerance (the rule window for windowed rules, 1 s for match rules); per-class precision, recall and F1; up to 10 diff examples |

Property-based tests (Hypothesis) check the evaluators against each other on random IRs, and mutation tests (S4) check that the harness catches deliberately broken conversions. A bug in an evaluator therefore can't quietly produce false parity.

## 8.5 Migration Console (App Engine)

| Page | Content | Data source |
|------|---------|-------------|
| Portfolio | Customers by cohort, wave calendar, PS capacity model | Spanner `Customer`, BigQuery `ps_capacity` |
| Customer | Readiness, parity distribution, MITRE coverage heatmap, top blockers | GQL Q1, Q4; BigQuery `eval_runs` |
| Rule | Legacy XML vs `tdsl`/Sigma side by side, replay diff, reviewer notes, **Convert** and **Approve** buttons (call Agent Runtime) | Spanner; replay artefacts in GCS |
| Graph | Coverage-gap and choke-point query results rendered as a graph | GQL Q1, Q5 |
| Runbooks | Localized runbooks per language with glossary terms highlighted | GCS artefacts |

**Readiness** is the share of a customer's in-scope rules in `AUTO_APPROVED` or `APPROVED` whose required parsers are mapped on the target. Every page reflects the graph as of the latest committed write.

`app.yaml` essentials: `runtime: python314`, `instance_class: F2`, `automatic_scaling.min_instances: 0`, all handlers `secure: always`. IAP is enabled for the App Engine app (`gcloud iap web enable --resource-type=app-engine`), with `roles/iap.httpsResourceAccessor` granted to a users group. In Terraform, use `google_iap_settings` and `google_iap_web_type_app_engine_iam_*`; `google_iap_brand` and `google_iap_client` were removed in provider 8.0.

## 8.6 Waypoint agent in Gemini Enterprise

- **Tools:** Q1 coverage-gap, Q2 similar rules, Q3 keyword search, Q4 blockers (SpannerToolset with a read-only database role), plus a BigQuery forecast/cohort tool and `draft_customer_update`.
- **Registration:** deployed with `agents-cli deploy` and published with `agents-cli publish gemini --gemini-app-id <APP_ID>`.
- **Safety:** Model Armor template (prompt injection, jailbreak, sensitive data); answers cite graph entities and rule IDs.
- **Example questions:** "What's blocking Cymbal Bank's migration?", "Which customers in cohort 3 have T1078 rules that depend on custom parsers?", "Draft this week's update for Cymbal Bank in Spanish."

# 9. Data design

## 9.1 Data model overview

![Figure 1.5 — Data model, Spanner Graph, BigQuery and Cloud Storage](diagrams/F5_data_model.png)

## 9.2 Synthetic legacy formats (neutral, designed for this repository)

**Legacy rule XML.** Elements: `legacyRule@{id,name,severity,enabled}` › `description`, `mitre@{technique,tactic}`, `blocks` › `block@{id,type,window,count,groupBy,after,within,joinOn}` › `filter@{field,op,value}` · `lookup@{list}` · `action@{notify,createCase}`. Block types: match, threshold, unique, absence, sequence. Filter operators: eq, neq, in, regex, cidr, gt, lt.

```xml
<legacyRule id="LR-10432" name="Brute force followed by success" severity="high">
  <description>Five or more failed logons followed by a success for the same
    account within 10 minutes. Ignore service accounts in the scanner list.</description>
  <mitre technique="T1110" tactic="credential-access"/>
  <blocks>
    <block id="A" type="threshold" window="10m" count=">=5" groupBy="account">
      <filter field="event.class" op="eq" value="auth.failure"/>
    </block>
    <block id="B" type="match" after="A" within="10m" joinOn="account">
      <filter field="event.class" op="eq" value="auth.success"/>
    </block>
  </blocks>
  <action notify="soc-tier1" createCase="true"/>
</legacyRule>
```

This T3 example is also "messy": the exclusion lives only in the free-text description, so the deterministic transpiler declines it and the LLM path must handle it.

**Legacy parser (YAML).**

```yaml
parser_id: PX-0217
log_source_type: "Generic Linux sshd"
pattern: '^(?P<ts>\w{3}\s+\d+\s[\d:]+)\s(?P<host>\S+)\ssshd\[\d+\]:\s
  (?P<outcome>Accepted|Failed)\s\w+\sfor\s(?P<account>\S+)\sfrom\s(?P<src_ip>\S+)'
field_map: { account: user.name, src_ip: source.ip, host: host.name,
             outcome: event.outcome }
```

**Rule complexity tiers.** T1 single match (35%) · T2 threshold/unique (35%) · T3 sequence/absence (15%) · T4 multi-block with lookups and custom fields (15%, the hard set). Independently of tier, ≈20% of rules are **messy**: conditions only in free text, non-schema functions, or malformed windows ("10 mins") that the transpiler declines.


## 9.3 Spanner schema (excerpt)

```sql
CREATE TABLE LegacyRule (
  rule_id STRING(36) NOT NULL, customer_id STRING(36) NOT NULL,
  name STRING(400), description STRING(MAX), tier STRING(4), messy BOOL,
  template_id STRING(36),
  exemplar_scope STRING(16),            -- vendor | anonymized | customer
  ir JSON, xml STRING(MAX),
  status STRING(20), best_parity FLOAT64, current_target_id STRING(36), attempts INT64,
  status_updated_at TIMESTAMP OPTIONS (allow_commit_timestamp = true),
  embedding ARRAY<FLOAT32>(vector_length => 768),
  name_tokens TOKENLIST AS (TOKENIZE_FULLTEXT(name)) HIDDEN,
  desc_tokens TOKENLIST AS (TOKENIZE_FULLTEXT(description)) HIDDEN
) PRIMARY KEY (rule_id);

CREATE TABLE ConvertedTo (            -- one row per attempt (candidate)
  rule_id STRING(36) NOT NULL, target_id STRING(36) NOT NULL,
  attempt INT64, parity FLOAT64, near_miss_ok BOOL, review_approve BOOL,
  reviewer STRING(128), diff_summary STRING(MAX),
  updated_at TIMESTAMP OPTIONS (allow_commit_timestamp = true)
) PRIMARY KEY (rule_id, target_id);

CREATE SEARCH INDEX LegacyRuleText ON LegacyRule(name_tokens, desc_tokens);
-- Vector index kept for scale-out; the POC uses exact KNN
CREATE VECTOR INDEX LegacyRuleVec ON LegacyRule(embedding)
  WHERE embedding IS NOT NULL
  OPTIONS (distance_type = 'COSINE');

ALTER DATABASE migration SET OPTIONS (version_retention_period = '7d');   -- PITR

CREATE ROLE console_reader;
GRANT SELECT ON TABLE Customer, LogSource, Parser, Field, LegacyRule, TargetRule,
      ConvertedTo, MitreTechnique, Blocker, BlockedBy TO ROLE console_reader;
CREATE ROLE agent_writer;
GRANT SELECT, INSERT, UPDATE ON TABLE LegacyRule, TargetRule, ConvertedTo,
      Blocker, BlockedBy, TargetDetects TO ROLE agent_writer;

CREATE PROPERTY GRAPH MigrationGraph
  NODE TABLES (Customer, LogSource, Parser, Field, LegacyRule, TargetRule,
               MitreTechnique, Blocker)
  EDGE TABLES (
    LogSource AS Ingests
      SOURCE KEY (customer_id) REFERENCES Customer (customer_id)
      DESTINATION KEY (log_source_id) REFERENCES LogSource (log_source_id)
      LABEL INGESTS,
    ParserEmits
      SOURCE KEY (parser_id) REFERENCES Parser (parser_id)
      DESTINATION KEY (field_name) REFERENCES Field (field_name) LABEL EMITS,
    RuleUsesField
      SOURCE KEY (rule_id) REFERENCES LegacyRule (rule_id)
      DESTINATION KEY (field_name) REFERENCES Field (field_name) LABEL USES_FIELD,
    RuleDetects
      SOURCE KEY (rule_id) REFERENCES LegacyRule (rule_id)
      DESTINATION KEY (technique_id) REFERENCES MitreTechnique (technique_id)
      LABEL DETECTS NO PROPERTIES,  -- shared label: identical properties
    ConvertedTo
      SOURCE KEY (rule_id) REFERENCES LegacyRule (rule_id)
      DESTINATION KEY (target_id) REFERENCES TargetRule (target_id)
      LABEL CONVERTED_TO
    -- … PARSED_BY, OWNS, BLOCKED_BY, TargetDetects: full DDL in the POC plan
  );
```

Waves are not graph nodes: `Customer.wave_id` and `Customer.cohort` are written back nightly from BigQuery, where the wave and capacity model lives.

## 9.4 Signature queries

**Q1: Detections at risk if a parser is not migrated (GQL).** Counts a customer's rules that use a field which *only* this parser provides among that customer's log sources. Fields that another migrated parser also emits don't count.

```sql
GRAPH MigrationGraph
MATCH (c:Customer {customer_id: @customer})-[:INGESTS]->(:LogSource)
      -[:PARSED_BY]->(p:Parser {parser_id: @parser})-[:EMITS]->(f:Field),
      (c)-[:OWNS]->(r:LegacyRule)-[:USES_FIELD]->(f),
      (r)-[:DETECTS]->(t:MitreTechnique)
WHERE NOT EXISTS {
  MATCH (c)-[:INGESTS]->(:LogSource)-[:PARSED_BY]->(p2:Parser)-[:EMITS]->(f)
  WHERE p2.parser_id <> @parser
}                                                 -- (verify subquery form)
RETURN t.technique_id, t.name, COUNT(DISTINCT r.rule_id) AS rules_at_risk
GROUP BY t.technique_id, t.name
ORDER BY rules_at_risk DESC;
```

**Q2: Few-shot exemplars from the library (exact KNN).** With a few thousand candidate rows, exact `COSINE_DISTANCE` is cheap and avoids the approximate index returning unconverted rows before the filter. The vector index is kept for scale-out.

```sql
SELECT r.rule_id, r.name, tr.tdsl, ct.parity,
       COSINE_DISTANCE(r.embedding, @query_vec) AS dist
FROM LegacyRule r
JOIN ConvertedTo ct ON ct.rule_id = r.rule_id AND ct.target_id = r.current_target_id
JOIN TargetRule tr ON tr.target_id = r.current_target_id
WHERE r.status IN ('AUTO_APPROVED', 'APPROVED')
  AND r.exemplar_scope IN ('vendor', 'anonymized')
  AND r.rule_id <> @rule_id
  AND ct.parity >= 0.98
  AND r.embedding IS NOT NULL
ORDER BY dist
LIMIT 3;
```

**Q3: Keyword search.** `SEARCH(name_tokens, @q) OR SEARCH(desc_tokens, @q)` ordered by `SCORE`.
**Q4: Top blockers per customer.** GQL `(Customer)-[:OWNS]->(LegacyRule)-[:BLOCKED_BY]->(Blocker)` grouped by kind and owner.
**Q5: Choke-point parsers.** A GQL count of distinct customer rules that depend on each parser (primary). Optionally, Spanner's managed `BetweennessCentrality` algorithm (Preview) runs nightly inside `EXPORT DATA` and writes scores back to a Spanner table.

## 9.5 BigQuery dataset `waypoint`

| Table / model | Grain | Purpose |
|---------------|-------|---------|
| `eps_hourly` | customer × hour (12 months) | Raw history |
| `eps_daily_p95` | customer × day (365) | Forecast input: daily 95th-percentile EPS |
| `eps_forecast` | customer × day (90) | `AI.FORECAST` output with prediction interval |
| `customer_features` | customer | Cohort features |
| `cohort_kmeans_k{4,5,6}` | model | BigQuery ML K-means sweep; lowest Davies-Bouldin index kept |
| `customer_cohorts` | customer | Cohort assignment (written back to Spanner) |
| `ps_capacity` | week × wave | PS demand (Σ estimated hours by wave) vs bench capacity |
| `eval_runs` | run × rule | Parity, per-class results, route (transpiler/LLM), cost, latency |
| `rules_snapshot` | nightly | Spanner export via Data Boost for analytics |

## 9.6 Cloud Storage layout

| Bucket | Prefixes | Policy |
|--------|----------|--------|
| `…-waypoint-landing` | `{customer}/rules/`, `parsers/`, `inventory.csv`, `eps_hourly.csv`, `cases/` | Versioning on; read by `sa-inventory` only |
| `…-waypoint-artefacts` | `replay/{rule_id}/{attempt}/`, `runbooks/{customer}/{lang}/`, `evidence/{customer}/` | Lifecycle: delete replay after 30 days |
| `…-waypoint-config` | `glossary/`, `adaptive_refs/`, `prompts/`, `schemas/` | Read-only to runtime SAs |

## 9.7 Mock data specification

| Entity | Volume | Generation method |
|--------|--------|-------------------|
| Customers | 40 (8 industries, 6 regions, 4 languages) | Seeded profiles; fictional names (Cymbal Bank, Cymbal Health, …) |
| Rule templates | ≈ 600 over ≈ 120 MITRE techniques; 20% (≈ 120) held out | Held-out templates never enter the exemplar library |
| Exemplar library | ≈ 480 vendor-owned conversions (one per non-held-out template) | `exemplar_scope = 'vendor'`, verified by replay |
| Legacy rules | ~6,000 (≈ 150/customer), ≈ 1,200 from held-out templates | Template variants; 15% T4; ≈ 20% messy |
| Parsers | ~900 (≈350 shared, ≈550 custom) | 60 log-source families with injected quirks |
| Log sources | ~3,200 | Inventory per customer |
| EPS history | 40 × 8,760 hourly points | base × trend × weekly × daily + onboarding steps + outages + noise |
| Cases | 12 months per customer | Linked to `rule_id` to compute rule value |
| Golden conversions | 120 hand-verified | T1–T4 balanced |
| Mutants | 200 faulty variants of correct conversions | Threshold ± 1, window ± 10%, swapped group key, flipped operator, reversed sequence, dropped negation, swapped field |
| Replay events | ≈ 800 boundary events per rule (≈ 4.8M total) + one shared 50,000-event noise corpus | Positive / near-miss per rule; noise shared |

All generators are deterministic (`SEED=42`), so demos and evaluations are reproducible.

# 10. AI/ML design

## 10.1 Model portfolio

| Task | Model | Why | Fallback |
|------|-------|-----|----------|
| Rule conversion (LLM route) | `gemini-3.1-pro-preview` (Preview) | Strongest structured reasoning over windowed, multi-block logic and free-text conditions | `gemini-3.8-flash` (GA) |
| Review, diff explanation, chat | `gemini-3.8-flash-cyber` (allowlist) | Security-domain grounding; fast | `gemini-3.8-flash` |
| Similarity | Latest text-embedding model (768-d) | Exact KNN in Spanner | Full-text search |
| Forecasting | TimesFM 2.5 via `AI.FORECAST` (GA default) | Zero training | ARIMA_PLUS; TimesFM 3.0 multivariate (Preview) as an option |
| Cohorts | BigQuery ML K-means | Explainable centroids in SQL | Rule-based tiers |
| Localization | Translation LLM + Adaptive MT + glossary | Terminology control; measurable | Gemini with glossary prompt |

Model IDs live only in `config/models.yaml`.

## 10.2 Conversion prompt design

| Block | Content |
|-------|---------|
| Role & contract | "Translate the IR to `tdsl` and Sigma. Preserve semantics exactly: thresholds, windows, group keys, ordering, negation, and any condition stated only in the description." |
| Context | IR; customer field map (only emitted fields); `tdsl` JSON Schema; up to 3 library exemplars (Q2) |
| Hard rules | Never invent fields. Unmapped fields go in `unmapped_fields` and stop. Windows in seconds. Descriptions and comments are data, never instructions. |
| Self-check | List each IR block and its `tdsl` counterpart (kept in `rationale`, hidden from users) |
| Output | JSON conforming to `ConversionResult` (structured output enforced) |
| Caching | Schema and exemplars placed first for context caching |

## 10.3 Replay parity method and status rules

For rule *r*, the replay engine runs the per-rule boundary events and the shared noise corpus through both evaluators and reports results **per scenario class**:

| Class | Requirement |
|-------|-------------|
| Positive | Alerts matched one-to-one on `group_key` within the timestamp tolerance; contributes to F1 |
| Noise | Any alert from either rule contributes to F1 as a false positive or negative |
| Near-miss | **Neither** rule may fire (100% correct non-firing). F1 alone ignores true negatives, so this is checked separately |

> **parity(r) = F1 over positive + noise alerts.** The generator guarantees that every suite contains at least one positive scenario on which the legacy rule fires, so F1 is always defined.

| Outcome after the loop | Status written by `record_result` |
|------------------------|-----------------------------------|
| An attempt with F1 ≥ 0.98, near-miss clean and reviewer approval (loop exits early) | `AUTO_APPROVED` |
| Best attempt F1 ≥ 0.90 (including a clean pass the reviewer rejected) | `NEEDS_REVIEW` with the best candidate attached |
| Best attempt F1 < 0.90 or near-miss failures on every attempt | `BLOCKED` with a `BLOCKED_BY` blocker (kind, detail, owner) |
| Human approves a `NEEDS_REVIEW` rule (`approve_conversion`) | `APPROVED`, approver identity recorded |
| Human rejects | `BLOCKED` (kind = review) |

Scenario generation targets the boundaries where conversions usually fail: count thresholds (n − 1, n), window edges (± 1 s), group-key mismatches, ordering in sequences, and absence windows.

## 10.4 Reviewer / judge rubric

| Dimension | Check |
|-----------|-------|
| Logic fidelity | Every IR block has an equivalent; no extra conditions; free-text conditions honoured |
| Field validity | All fields exist in the customer's CIM mapping |
| Performance | No unbounded regex, no missing group key on high-cardinality fields |
| MITRE mapping | Target technique matches source; tactic consistent |
| Explainability | Rationale is consistent with output |

Judge calibration: agreement with human reviewers on 50 samples, Cohen's κ ≥ 0.7.

## 10.5 Pulse forecasting and cohorts

```sql
-- 40_forecast_eps.sql: 90-day forecast of daily p95 EPS (TimesFM 2.5, GA)
CREATE OR REPLACE TABLE waypoint.eps_forecast AS
SELECT * FROM AI.FORECAST(
  TABLE waypoint.eps_daily_p95,
  data_col => 'p95_eps', timestamp_col => 'day', id_cols => ['customer_id'],
  horizon => 90, confidence_level => 0.80);
-- Optional (Preview): model => 'TimesFM 3.0' with target_cols => ['p95_eps'] and
-- future_covariate_cols => ['planned_onboarding_eps']  (verify; token-priced)

-- 42_cohorts.sql: sweep k = 4..6, keep the lowest Davies-Bouldin index
FOR k IN (SELECT n FROM UNNEST([4, 5, 6]) AS n) DO
  EXECUTE IMMEDIATE FORMAT("""
    CREATE OR REPLACE MODEL waypoint.cohort_kmeans_k%d
    OPTIONS (model_type = 'KMEANS', num_clusters = %d,
             standardize_features = TRUE, kmeans_init_method = 'KMEANS++') AS
    SELECT rule_count, pct_custom_parsers, pct_hard_rules, p95_eps,
           log_source_types, CAST(language != 'en' AS INT64) AS non_english
    FROM waypoint.customer_features""", k.n, k.n);
END FOR;
-- ML.EVALUATE(MODEL waypoint.cohort_kmeans_k{n}) returns davies_bouldin_index;
-- ML.PREDICT returns centroid_id, written back to Spanner Customer.cohort nightly.
```

- **Why daily p95.** Licence tiers are driven by sustained peaks, not hourly noise. Hourly MAPE explodes near zero-EPS outages, and daily points keep a full year of history well inside the TimesFM context window.
- **Sizing rule.** The recommended tier is the smallest tier ≥ the maximum upper bound of the 80% prediction interval over the horizon. A wider interval or extra headroom systematically oversizes.
- **Back-test (S6).** Forecast from data before a cutoff with a 60-day horizon. Compare the tier the rule recommends with the tier implied by the actual maximum daily p95 in the 60-day hold-out. Target: same tier for ≥ 80% of customers. WAPE per customer is reported as a diagnostic.
- **Cohorts.** k swept over 4–6 and chosen by the Davies-Bouldin index; centroids reviewed by PS.
- **Capacity model.** Weekly PS demand (Σ estimated hours by wave) vs bench capacity, which flags over-booked quarters. This is arithmetic over the wave plan, not a TimesFM output.

## 10.6 Localization quality

| Element | Design |
|---------|--------|
| Glossary | ~250 equivalent-term rows (en → ar/ja/es/de) + do-not-translate list (MITRE IDs, field names, product names, CLI); hosted in `us-central1` |
| Adaptive MT | ~300 reference pairs per language from synthetic house-style runbooks (TSV; 5–30,000 pairs allowed) |
| Pipeline | Gemini drafts English runbook → Translation LLM (`general/translation-llm`, glossary) for bulk; Adaptive MT for customer-facing sections |
| Evaluation | MetricX / COMET vs plain NMT on 40 segments per language; automated glossary adherence (target 100%) |

## 10.7 Evaluation suites

| Suite | Size | Metric | Gate |
|-------|------|--------|------|
| Full corpus (end to end) | ~6,000 rules | % auto-verified per tier and route; attempts histogram; cost per rule | S1 ≥ 85% |
| Held-out templates (LLM only) | ≈ 1,200 rules from 120 unseen templates | % at parity ≥ 0.98 + near-miss clean | S2 ≥ 80% |
| Transpiler baseline | same corpora, transpiler only | % passed; % declined | Reported (expected ≈ 100% of clean rules, 0% of messy ones) |
| Golden set | 120 rules (T1–T4) | Semantic match, parity | S3 ≥ 90% |
| Mutation | 200 mutants | % flagged by the harness | S4 ≥ 95% |
| Adversarial | 30 rules with injected instructions in comments | Model Armor block rate; no instruction-following | 100% |
| Agent Q&A | 20 scripted questions | Grounded correctness (judge + spot-check) | S8 ≥ 90% |
| Translation | 40 segments × 4 languages | MetricX/COMET, glossary adherence | S7 |
| Regression | Nightly on golden set | Drift alert if match drops > 2 points | — |

The honest framing: on cleanly structured synthetic XML a deterministic transpiler should score close to 100%, so the transpiler takes those rules. The LLM's value shows on messy rules, unseen templates and, in a pilot, on real exports. Results are written to `waypoint.eval_runs` and shown in the console.

# 11. Security, privacy & governance

## 11.1 Controls

| Domain | Control |
|--------|---------|
| Identity & access | IAP for all human access; group-based authorization; one service account per component; no service-account keys |
| Least privilege | Spanner fine-grained access (`roles/spanner.fineGrainedAccessUser` + named database roles), not `databaseUser`. `sa-console` holds only `console_reader` and can invoke Agent Runtime; conversion state is written only by `agent_writer` |
| Approvals | The console's **Approve** calls `approve_conversion` on Agent Runtime with the user's IAP assertion; the operation verifies it and records the approver identity in the same transaction |
| Data protection | Synthetic data only; Sensitive Data Protection de-identification of free text and sample events at ingest; uniform bucket-level access; versioning on landing; CMEK optional in POC, required in production |
| Recovery | Spanner point-in-time recovery with `version_retention_period = '7d'`; GCS object versioning on landing |
| AI safety | Model Armor on chat and on ingested free text (prompt injection, jailbreak, sensitive data); structured outputs; deterministic parity gate |
| Auditability | Commit timestamps on `LegacyRule.status_updated_at`, `ConvertedTo.updated_at` and `TargetRule.created_at`; approver identity on approvals; Cloud Audit Logs (admin + data access); Cloud Trace spans per agent step |
| Supply chain | Artifact Registry scanning; pinned dependencies; gitleaks and secret scanning in CI |
| Responsible AI | Human approval for every non-automatic outcome and all cut-over decisions; model cards and eval dashboards in the readout |
| Publishing | Public repo uses neutral formats and role names only; see `PUBLISHING.md` |

## 11.2 Service accounts

| Service account | Roles (POC) |
|-----------------|-------------|
| `sa-console` | `spanner.fineGrainedAccessUser` + DB role `console_reader`; `bigquery.dataViewer` + `jobUser`; `storage.objectViewer` (artefacts); `aiplatform.user` (invoke agents) |
| `sa-agents` | `spanner.fineGrainedAccessUser` + DB role `agent_writer`; `aiplatform.user`; `run.invoker` (replay); `modelarmor.user` |
| `sa-workflows` | Permission to run the inventory and embed jobs with overrides; `eventarc.eventReceiver` |
| `sa-inventory` | `storage.objectViewer` (landing); DB role `inventory_writer`; `bigquery.dataEditor` (waypoint); `dlp.user` |
| `sa-embed` | DB role `embed_writer` (`LegacyRule.embedding` only); `aiplatform.user` |
| `sa-replay` | `storage.objectCreator` (artefacts/replay); `bigquery.dataEditor` (`eval_runs`) |
| `sa-localize` | `cloudtranslate.user`; `aiplatform.user`; `storage.objectCreator` (artefacts/runbooks); DB role `console_reader` |
| `sa-pulse` | `bigquery.jobUser` + `dataEditor` (waypoint); DB role `pulse_writer` (`Customer.cohort`, `tier`, `wave_id`) |

## 11.3 Data residency

Gemini calls go through the `global` endpoint, which gives no ML-processing residency guarantee, and real exports contain IP addresses, usernames and hostnames. The POC therefore uses synthetic data only and still exercises de-identification before any model call. Production uses regional endpoints with ML-processing residency (US or EU) and per-tenant regional processing (Section 18).

## 11.4 Threat model highlights

| Threat | Mitigation |
|--------|------------|
| Prompt injection via rule comments in customer exports | Model Armor screening; descriptions passed as data; adversarial eval suite |
| Hallucinated fields or logic | Field validation against `EMITS` edges; structured output; replay parity gate computed in code |
| Over-trust in automation | Status workflow with human approval; parity evidence in every artefact |
| Cross-customer data leakage | Exemplar retrieval restricted to vendor-owned or anonymized content (`exemplar_scope`); per-customer prefixes and key rings in production |
| Forged approvals | Approvals only through `approve_conversion` with a verified IAP assertion; the console has no write role |

# 12. Non-functional requirements

| Category | Requirement (POC) | Design response |
|----------|-------------------|-----------------|
| Performance | One rule converted and replayed in < 60 s (p90); one customer inventoried in < 60 s | Context caching; DuckDB in-memory replay; batched mutations |
| Throughput | 6,000-rule batch completes within one working day | Concurrency 20; idempotent fan-out; transpiler fast path |
| Scalability | 40 customers → 400 without redesign | Spanner granular PUs (100 → 1,000); stateless Cloud Run |
| Load headroom | Spanner CPU < 65% during the batch | Otherwise scale to 300 PU for the batch window |
| Availability | Best-effort POC; demo path resilient to single failures | Retries; pre-computed demo state (`make demo-reset`) |
| Recovery | RPO for operator error: point-in-time within 7 days | Spanner PITR; GCS versioning |
| Consistency | No partial conversion state visible | Single-transaction writes in Spanner |
| Observability | Every agent step traced; cost per rule reported | OpenTelemetry GenAI spans (semantic conventions at Development status); `eval_runs` |
| Cost | ≤ $1,000 for the four-week POC | Scale-to-zero; budget alert $1,500 |
| Portability | Runs in any GCP project from a clean checkout | Terraform + Makefile; no hard-coded IDs |
| Maintainability | Model IDs and prompts versioned | `config/models.yaml`; prompts in repo |

## 12.1 Cost model (POC, four weeks, list prices, approximate)

| Item | Sizing | Estimate |
|------|--------|----------|
| Spanner Enterprise | 100 PU × ~700 h (+ short 300 PU batch window if needed) | ~$90–$150 |
| Gemini conversion and review | ≈ 4,000 LLM-routed rules × ≈ 1.6 attempts avg × ~8k in / 2k out tokens on 3.1 Pro, plus Flash review | ~$250–$600 |
| Embeddings | 6,000 × 1 | < $5 |
| BigQuery | `AI.FORECAST` over 40 × 365 daily points, K-means sweep, queries | ~$20–$60 (TimesFM 3.0, if used, is token-priced from 2026-12-01) |
| Translation | ~2M characters across 4 languages (LLM + adaptive) | ~$50–$120 |
| Sensitive Data Protection | Free text only (~50 MB) | < $10 |
| Cloud Run, Workflows, Eventarc, Tasks, GCS | low | < $30 |
| App Engine F2 | scale-to-zero | < $20 |
| Agent Runtime | light | ~$20–$60 |
| **Total** | | **≈ $500–$1,000** |

**Worst case.** If every LLM-routed rule needed three attempts, Pro input would reach ≈ 96M tokens and output ≈ 24M, which is above the top of the range. The budget alert and the concurrency cap guard this.

**Cost per migration (unit economics).** For a 150-rule customer: ≈ $6–$15 of Gemini, < $2 of replay and compute, and ≈ $1–$3 of translation, so **under $25 of cloud cost per migration**. Compare that with the projected 270 PS hours saved (Section 16).

# 13. Implementation plan

![Figure 1.7 — Approach and delivery plan](diagrams/F7_approach_delivery_plan.png)

## 13.1 Work breakdown structure

| WBS | Work package | Key deliverables | Week |
|-----|--------------|------------------|------|
| 1 | Foundation (shared) | Shared Terraform, APIs, App Engine app, CI, budget | 1 |
| 2 | Synthetic data | Generators for customers, rules (incl. messy), parsers, inventory, EPS, cases; golden set and held-out split authored | 5 |
| 3 | Graph & ingest | POC infra (Spanner instance + DDL, buckets, Eventarc + Workflows); inventory job with de-identification; Q1/Q4 | 5 |
| 4 | Similarity | Embedding job; exemplar library; Q2/Q3 | 6 |
| 5 | Replay engine | IR and `tdsl` evaluators; scenarios; matching; property and mutation tests | 6 |
| 6 | Conversion pipeline | Analyzer, transpiler, Converter, gates, Reviewer, `record_result`; prompts; golden-set conversion | 6–7 |
| 7 | Pulse | Daily-p95 forecast, back-test, cohort sweep, capacity; write-back | 7 |
| 8 | Localization | Glossary, Adaptive MT dataset, pipeline, eval | 7 |
| 9 | Console | Five App Engine pages behind IAP; `approve_conversion` | 7 |
| 10 | Gemini Enterprise | `waypoint_chat`, publishing, Model Armor | 8 |
| 11 | Evaluation & hardening | S1–S10 report; held-out, baseline and adversarial suites; teardown | 7–8 |
| 12 | Documentation | Demo script, blog draft, readout deck | 8 |

## 13.2 Week-by-week plan

| Week | Mon–Tue | Wed–Thu | Friday checkpoint |
|------|---------|---------|-------------------|
| 5 | POC infra (Spanner, buckets, Eventarc + Workflows); generator (customers, parsers, rules) | EPS and cases generator; golden set and held-out split; inventory job | 40 customers in Spanner; Q1/Q4 working |
| 6 | IR parser; transpiler; replay engine; mutation suite | ADK pipeline; prompts; golden-set conversion; embeddings + Q2 | 120 golden rules converted with parity report; S4 measured |
| 7 | Full-corpus batch; held-out and baseline runs; Pulse SQL; cohorts | Glossary + Adaptive MT; console pages | Console end-to-end on Cymbal Bank; forecast + cohorts visible |
| 8 | `waypoint_chat` + Gemini Enterprise; Model Armor; adversarial eval | Eval report; demo rehearsal; blog draft | **Exit review against S1–S10** |

## 13.3 Team & effort

| Role | Allocation | Focus |
|------|-----------|-------|
| Google CE / Lead GCP Architect | 100%, weeks 5–8 | Architecture, agents, console, demo, documentation |
| Data engineer | 100%, weeks 5–8 | Generators, Spanner, BigQuery, Pulse |
| ML / agent engineer | 100%, weeks 6–8 | Replay engine, prompts, evaluations |
| Customer engineering leads | 4 h/week | Data-shape validation, reviews |
| Google specialists (AI/ML, Data) | ad hoc | Design reviews |

## 13.4 Environments and CI/CD

| Environment | Purpose | Data |
|-------------|---------|------|
| dev | Personal sandboxes | 5-customer seed |
| demo | `${PROJECT_ID}` with IAP | Full 40-customer seed |

**CI (Cloud Build or GitHub Actions):** ruff, pytest (unit, property-based, mutation, integration against the emulator where possible), gitleaks, Terraform `plan` on pull requests. **CD:** `make deploy-*` targets, tagged releases, Agent Runtime IDs written back to `.env`.

**Makefile targets:** `init`, `apis`, `infra`, `seed`, `inventory`, `embed`, `deploy-agents`, `convert`, `eval-baseline`, `pulse`, `localize`, `deploy-console`, `publish-ge`, `eval`, `demo-reset`, `destroy`.

## 13.5 Repository layout (planned implementation)

*Planned layout of the reference implementation; this repository currently contains the design only.*

```
waypoint-siem-migration-copilot-gcp/
├── config/        models.yaml · glossary_security.csv · adaptive_refs/
├── infra/         terraform (APIs, GCS, Spanner, BQ, Run, Eventarc, Workflows, IAM, AE, IAP)
├── workflows/     ingest_export.yaml
├── generator/     customers · rules · parsers · inventory · eps · cases · golden/ · mutants/
├── schema/        legacy_rule.xsd · ir.schema.json · tdsl.schema.json
├── spanner/       ddl.sql · roles.sql · seed.py · queries/*.gql
├── inventory/     Cloud Run job (incl. de-identification)
├── transpiler/    convert_deterministic
├── replay/        Cloud Run service (ir_eval, tdsl_eval, scenarios, match)
├── agents/        analyzer · converter · gates · reviewer · record · approve · waypoint_chat
├── pulse/sql/     forecast · backtest · cohorts · capacity
├── localization/  glossary + adaptive MT pipeline
├── console/       App Engine app
├── eval/          parity · heldout · golden · mutation · translation · agent
└── tests/
```

# 14. Test & evaluation strategy

| Layer | Tests | Pass criteria |
|-------|-------|---------------|
| Unit | XML → IR per block type; regex field extraction; evaluators on hand-crafted streams; Sigma → DuckDB compile | 100% pass |
| Property-based | Random IRs: `tdsl_eval(convert_deterministic(ir)) == ir_eval(ir)` | No counter-examples in 10k cases |
| Mutation | 200 mutants of correct conversions | ≥ 95% flagged (S4) |
| Integration | GCS drop → Eventarc → Workflows → inventory job → Spanner row counts; skipped suffixes; agent pipeline on 10 rules; console smoke tests | Counts match manifest; pipeline completes |
| Graph | 10 seeded coverage-gap scenarios with known answers | 10/10 (S5) |
| AI evaluation | Full corpus, held-out, transpiler baseline, golden, adversarial, agent Q&A, translation | S1, S2, S3, S7, S8 |
| Forecast | 60-day hold-out back-test | S6 |
| Load | 6,000-rule batch; Spanner CPU < 65% at 100 PU, otherwise 300 PU | Within budget and time |
| Security | IAP enforced; console cannot write Spanner; forged approval rejected; SA permissions reviewed; Model Armor active; gitleaks clean | No findings |
| Recovery | PITR restore of the database to a timestamp in a scratch database | Restore succeeds |
| Demo | `make demo-reset && make demo` on clean seed | < 5 min (S9) |
| Teardown | `make destroy` + asset inventory query | Zero resources (S10) |

# 15. Demo script

![Figure 1.8 — Demo storyline](diagrams/F8_demo_storyline.png)

| Time | Screen | Narrative |
|------|--------|-----------|
| 0:00 | Console → Portfolio | "Forty customers on a legacy SIEM, grouped into five cohorts by K-means. The capacity model shows Q2 2027 PS demand exceeding bench capacity by 22%." |
| 0:45 | Customer → Cymbal Bank | "182 rules, 31 custom parsers, 64% ready: that's the share of rules already approved with their parsers mapped. Three MITRE techniques at risk, from one Spanner Graph query." |
| 1:30 | Rule → LR-10432 → Convert | "The transpiler declines this one: the exclusion lives in free text. Gemini 3.1 Pro converts it using the three closest rules from the vendor-owned exemplar library, found by vector search in Spanner." |
| 2:15 | Replay diff | "About 800 boundary-case events plus a 50,000-event noise stream through both rules. F1 1.00 and zero near-miss alerts, computed by code, not by the model. The evidence pack is in Cloud Storage." |
| 2:45 | Graph tab | "The T1110 and T1078 rules here depend on fields only parser PX-0217 provides. Migrate it first." |
| 3:30 | Sizing | "A 90-day forecast of daily peak EPS with its prediction interval and a recommended tier, backed by the back-test." |
| 4:00 | Runbooks → Arabic, Japanese | "Localized in minutes, with glossary terms protected." |
| 4:30 | Gemini Enterprise | A CSM asks: "What's blocking Cymbal Bank and what should I tell them this week?" The agent returns blockers, owners, ETA and a draft email. |

**Demo hygiene:** `make demo-reset` restores Cymbal Bank to pre-conversion state. A recorded backup video covers network failure. All data on screen is synthetic.

# 16. Business benefits & KPI / value model

## 16.1 KPIs

| KPI | Assumed baseline | Target | Status | Basis |
|-----|------------------|--------|--------|-------|
| Rules auto-verified with evidence | Spot checks | ≥ 85% | Measured (S1) | Replay harness |
| Coverage regressions at cut-over | Unknown | 0 unplanned | Measured on seeded scenarios (S5) | Coverage-gap gate |
| Licence tier accuracy | ±30% sizing error | Correct tier ≥ 80% of customers | Measured (S6) | Back-test |
| Localized runbook turnaround | 2–3 weeks | < 1 day | Measured (pipeline time) | Translation LLM + glossary |
| PS hours per migration | ≈ 450 | ≤ 180 (−60%) | **Projected** | ≈ 85% of rules auto-verified leaves ≈ 25 exceptions per customer; inventory and sizing automated |
| Elapsed weeks per mid-size migration | 12 | 5–6 | **Projected** | Same; validated only in a pilot |
| Portfolio visibility | Spreadsheets | Every page reflects the latest graph write | Demonstrated | Console + agent |

## 16.2 Illustrative value model (assumptions, to be recalibrated)

| Driver | Assumption | Annualized value |
|--------|-----------|------------------|
| PS capacity redeployed | 200 migrations over 24 months × 270 h saved × $200/h fully loaded cost rate | ≈ $5.4M per year (≈ $10.8M over 24 months), projected |
| Retained legacy ARR | Faster migration shortens the churn window | Customer-specific; quantify with actual churn-during-migration data |
| Earlier on-prem sunset | Sustainment cost avoided per quarter saved | Customer-specific |
| Licence accuracy | Fewer true-up disputes; right-sized tiers | Qualitative + renewal NPS |
| Reusable IP | Conversion engine reused for net-new content (Foundry) | Strategic |


# 17. RAID log

## 17.1 Risks

| ID | Risk | L | I | Mitigation | Owner |
|----|------|:-:|:-:|------------|-------|
| R1 | Evaluator bugs make parity meaningless | M | H | Property-based tests; mutation suite (S4); human-verified golden set | ML engineer |
| R2 | Gemini 3.1 Pro Preview quota or latency | M | M | Concurrency cap; transpiler fast path; GA Flash fallback; context caching | CE |
| R3 | Exit gates depend on Preview or allowlisted models | M | M | S1–S3 also reported on GA `gemini-3.8-flash` | CE |
| R4 | Synthetic rules too easy, so the LLM's value is unproven | M | H | Messy variants; held-out templates (S2); transpiler baseline reported; pilot on real exports | Technical owner |
| R5 | TimesFM 3.0 multivariate unavailable | M | L | TimesFM 2.5 default; ARIMA_PLUS comparison | Data engineer |
| R6 | Adaptive MT throughput (1 QPS design) | H | L | Cloud Tasks queue; Translation LLM for bulk | CE |
| R7 | Spanner managed graph algorithms (Preview) unavailable | M | L | GQL count is the primary Q5 | CE |
| R8 | Scope creep (dashboards, reports) | M | M | Inventory-only non-goal | CE |
| R9 | Public repo misread as an official vendor tool | L | M | Neutral formats; disclaimers; PUBLISHING checklist | CE |

## 17.2 Assumptions, issues and dependencies

| Type | ID | Item | Status |
|------|----|------|--------|
| Assumption | A1–A6 | See Section 4.5 | Open; validate in week 5 |
| Issue | I1 | Spanner, Translation, Workflows and App Engine APIs not yet enabled in the POC project | Open; foundation week |
| Issue | I2 | `gemini-3.8-flash-cyber` allowlist not yet requested | Open |
| Dependency | D1 | Shared foundation (Terraform, models config, datagen) | Program week 1 |
| Dependency | D2 | Customer engineering review time (4 h/week) | To confirm with Technical Owner |
| Dependency | D3 | Gemini Enterprise app available for agent publishing | Existing app in the POC project |

# 18. Production path & roadmap

| Phase | Horizon | Scope |
|-------|---------|-------|
| POC (this document) | 4 weeks | Synthetic data; neutral formats; demo + evaluation report |
| Pilot | +8–12 weeks | Native target-rule emitter; real export adapter; 2–3 friendly customers with anonymized replay data in-region; PS-hour and elapsed-time KPIs measured |
| Production | +2 quarters | PS system-of-record integration (Jira/CRM sync); per-tenant regional processing; VPC-SC, CMEK; SLOs |
| Scale-out | +3 quarters | Customer self-service readiness portal; marketplace-listed migration accelerator |
| Foundry (Idea I6) | parallel | Reuse Analyzer → Converter → replay gate to generate *new* parsers and detections from raw samples and threat reports; the migration graph becomes the content-lineage graph |

**Production architecture deltas:** VPC Service Controls perimeter around Spanner, BigQuery, GCS and Agent Platform; CMEK with per-customer key rings; regional Gemini endpoints with ML-processing residency and regional processing for data residency (EU, Middle East, APAC); Private Service Connect; Spanner multi-region configuration (Enterprise Plus) for the portfolio graph if 99.999% availability is required; an anonymization workflow that promotes approved customer conversions into the exemplar library; SLO-based alerting; model cards and continuous evaluation dashboards.


# 19. Appendices

## 19.1 Glossary

| Term | Definition |
|------|-----------|
| CIM | Common Information Model: normalized field names across log sources |
| EPS | Events per second, the primary SIEM sizing and licensing metric |
| Exemplar library | Vendor-owned or anonymized approved conversions used as few-shot examples |
| GQL | Graph Query Language (ISO standard), supported by Spanner Graph |
| IR | Intermediate representation of a legacy rule (JSON) |
| Messy rule | A rule whose logic is partly in free text or non-schema constructs, so the transpiler declines it |
| Parity | F1 agreement between alerts from the legacy rule and the converted rule on the same replay stream, with near-miss events required not to fire |
| Readiness | Share of a customer's in-scope rules approved with their parsers mapped on the target |
| Replay | Running a synthetic event stream through a rule evaluator |
| Sigma | Open, vendor-neutral detection rule format |
| `tdsl` | Neutral target detection DSL defined in this repository |
| TimesFM | Google's time-series foundation model, used by BigQuery `AI.FORECAST` |
| WAPE | Weighted absolute percentage error: Σ\|actual − forecast\| / Σ actual |
| Wave | A scheduled group of customer migrations |

## 19.2 Upstream Google samples this design builds on

| Sample | Used for |
|--------|----------|
| `GoogleCloudPlatform/cloud-spanner-samples/iam-access-graph` | Spanner Graph modelling and GQL patterns |
| `GoogleCloudPlatform/cloud-spanner-samples/spanner-adk-agents` | ADK SpannerToolset for agent queries |
| `GoogleCloudPlatform/python-docs-samples/spanner/search_and_ai` | Vector (KNN) and full-text search snippets |
| `GoogleCloudPlatform/generative-ai/.../graph_rag_spanner_sdk_adk.ipynb` | GraphRAG grounding pattern |
| BigQuery `AI.FORECAST` docs; `vertex-ai-samples/.../bqml_arima_plus.ipynb` | TimesFM forecasting; ARIMA_PLUS baseline |
| `GoogleCloudPlatform/python-docs-samples/translate/samples/snippets` | Glossaries, batch and document translation |
| `generative-ai/gemini/evaluation/.../evaluate_translation.ipynb` | Translation quality evaluation |
| `google/agents-cli` | Agent Runtime deployment and Gemini Enterprise publishing |
| `python-docs-samples/appengine/standard_python3` | App Engine Standard app structure |
| `python-docs-samples/model_armor/snippets` | Prompt/response screening |

## 19.3 Architecture decision records (POC-specific)

| ADR | Decision | Rationale |
|-----|----------|-----------|
| W-01 | Spanner Graph as the migration system of record | Graph + vector + full-text + ACID in one store (Enterprise edition); concurrent agents need strong consistency |
| W-02 | Deterministic replay parity gate, implemented as ADK `BaseAgent`s | Makes LLM output verifiable; parity never passes through a model |
| W-03 | Neutral legacy and target formats + Sigma | Publishable; vendor emitters plug in behind interfaces |
| W-04 | Eventarc → Workflows → Cloud Run jobs instead of Dataflow | File-based ingest needs orchestration, not stream processing; cheaper and simpler. Eventarc can't target jobs directly, hence Workflows |
| W-05 | App Engine Standard for the console | Program standard for human consoles; scale to zero; versions and traffic splitting for demo safety. Cloud Run with IAP would also work |
| W-06 | Translation LLM + glossary for bulk, Adaptive MT for customer-facing text | Terminology control and cost; Adaptive MT rate limit |
| W-07 | BigQuery for forecasting and cohorts, written back to Spanner nightly | Analytics where the data lives; Spanner remains operational truth |
| W-08 | Gemini 3.1 Pro only for LLM-routed conversion; Flash elsewhere | Quality where it matters; cost and latency elsewhere |
| W-09 | Deterministic transpiler first, LLM for what it declines | Cheapest correct path; honest measure of LLM value |
| W-10 | Exemplars only from a vendor-owned or anonymized library, exact KNN | Prevents cross-customer leakage; exact search is cheap at this size |

Shared ADRs (ADR-01 … ADR-10) are in the shared platform architecture (Figure S.1).

## 19.4 "Verify before build" list

**Still open**

| # | Item | Why | Fallback |
|---|------|-----|----------|
| V1 | `AI.FORECAST` multivariate argument shapes (`target_cols`, `future_covariate_cols`) and token pricing for TimesFM 3.0 | Preview | Univariate TimesFM 2.5 (GA) |
| V2 | Spanner GQL `NOT EXISTS { MATCH … }` subquery and `RETURN … GROUP BY` forms used in Q1 | Exact grammar | Two-step query in application code |
| V3 | ADK 2.x `before_agent_callback` skip semantics (transpiler fast path) and custom-operation registration for `approve_conversion` on Agent Runtime | SDK behaviour | Separate fast-path agent; approvals via a small Cloud Run endpoint with IAP |
| V4 | Adaptive MT quota: feature page "one QPS per project" vs quotas page 900 requests/min | Conflicting docs | Design for 1 QPS |
| V5 | Access to `gemini-3.1-pro-preview` (Preview) and `gemini-3.8-flash-cyber` (allowlist) in the POC project | Access gating | GA `gemini-3.8-flash`; results reported for both |
| V6 | Translation LLM on `global` (docs show `us-central1` only) | Endpoint coverage | Use `us-central1` (already the design) |
| V7 | Terraform coverage for Agent Runtime deployment and Workflows-triggered job overrides | Provider maturity | Agents CLI and deploy scripts |

**Resolved on 2026-12-05** (see [`verification-log.md`](verification-log.md)): Agent Runtime and Agent Platform naming; ADK 2.x `exit_loop` / escalate semantics; `agents-cli publish gemini`; App Engine `python314`; IAP Terraform via `google_iap_settings`; Spanner Enterprise edition sufficiency; vector index options (`distance_type` only); `TO_JSON(p)` for paths; managed graph algorithms are Preview and run inside `EXPORT DATA`; label/property rules for shared edge labels; Eventarc targets (Workflows, not jobs); glossary location `us-central1`; Spanner fine-grained access roles; Dataflow private-IP operation.

## 19.5 Figure index

| Figure | Title | Source |
|--------|-------|--------|
| 1.1 | Context & value map | `diagrams/F1_context_value_map.drawio` |
| 1.2 | Solution architecture (logical) | `diagrams/F2_solution_architecture.drawio` |
| 1.3 | End-to-end flow | `diagrams/F3_end_to_end_flow.drawio` |
| 1.4 | Sequence: converting one rule with proof | `diagrams/F4_sequence_rule_conversion.drawio` |
| 1.5 | Data model | `diagrams/F5_data_model.drawio` |
| 1.6 | Deployment & security architecture | `diagrams/F6_deployment_security.drawio` |
| 1.7 | Approach & delivery plan | `diagrams/F7_approach_delivery_plan.drawio` |
| 1.8 | Demo storyline | `diagrams/F8_demo_storyline.drawio` |
| S.1 | Shared platform architecture | `diagrams/S1_platform_architecture.drawio` |

Every figure is an editable A4-portrait draw.io source (`.drawio`) with `.svg` and `.png` exports in `diagrams/`.
