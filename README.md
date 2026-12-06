# Waypoint: A Proof-Carrying SIEM Migration Copilot on Google Cloud

![License](https://img.shields.io/badge/license-Apache%202.0-blue) ![Status](https://img.shields.io/badge/status-design%20v1.1-6f42c1) ![Cloud](https://img.shields.io/badge/Google%20Cloud-reference%20architecture-4285F4) ![Data](https://img.shields.io/badge/data-100%25%20synthetic-2ea44f)

> Every migrated detection rule ships with **evidence**: a deterministic replay proves the new rule fires like the old one before anyone signs off.

<p align="center"><img src="docs/diagrams/F2_solution_architecture.png" width="640" alt="Waypoint solution architecture"></p>

## Why this exists

Moving a customer from a legacy on-prem SIEM to a cloud-native SIEM is high-value and high-risk. Today it is manual and expert-heavy: 10–16 weeks and roughly 450 professional-services hours for a mid-size estate. Nobody can *prove* that the converted detections behave like the originals, and there is no portfolio-level view of which migrations are blocked, why, and when the services bench will be overloaded. Waypoint turns migration into an evidence-driven pipeline.

## What the design does

- **Models the estate**: legacy exports land in Cloud Storage, are de-identified, and become a **Spanner Graph** migration knowledge graph (customers, log sources, parsers, fields, rules, MITRE techniques, blockers).
- **Converts with proof**: a deterministic transpiler handles clean rules. A multi-agent pipeline on **Agent Runtime** (Gemini 3.1 Pro) handles the rest, emitting the target rule plus portable **Sigma**. A replay engine written in code, *outside the model*, scores parity on the same synthetic event stream. A rule auto-advances only at parity ≥ 0.98, with no near-miss firing, *and* reviewer approval.
- **Reuses what's solved**: exact vector search in Spanner retrieves anonymized exemplar conversions as few-shot examples, without leaking one customer's content to another.
- **Plans the portfolio**: BigQuery `AI.FORECAST` (TimesFM) forecasts each target tenant's peak EPS and licence tier. BigQuery ML K-means groups customers into migration cohorts, and a capacity model flags overloaded quarters.
- **Localizes and operates**: Cloud Translation (Translation LLM, Adaptive MT, security glossary) localizes runbooks. An App Engine console and a Gemini Enterprise agent expose the portfolio.

## Targets the POC is designed to prove

- ≥ 85% of ~6,000 synthetic rules auto-verified end to end; ≥ 80% on the LLM path for rule templates it has never seen
- Parity harness catches ≥ 95% of deliberately injected conversion faults
- Correct licence tier for ≥ 80% of customers in back-test
- Localized runbooks in under a day; zero unplanned coverage regressions in seeded scenarios
- Estimated POC cloud cost: **$500–$1,000**

## Google Cloud services

| Service | Role in Waypoint |
|---------|----------------|
| Spanner Enterprise (Graph, GQL, vector & full-text search) | Migration knowledge graph, rule lineage, exemplar library, blockers |
| Cloud Storage | Landing zone for legacy exports, replay corpora, evidence bundles |
| Agent Runtime + ADK | Multi-agent conversion pipeline (translate → critique → repair) |
| Gemini 3.1 Pro / Gemini Flash | Rule translation and review; embeddings for exemplar retrieval |
| Cloud Run (jobs & services) | Ingest/inventory, deterministic transpiler, replay engine |
| BigQuery (`AI.FORECAST`, K-means) | EPS forecasting, licence-tier sizing, migration cohorts |
| Cloud Translation (LLM, Adaptive MT, glossary) | Runbook localization with preserved security terms |
| App Engine Standard + IAP | Migration console |
| Gemini Enterprise | Conversational portfolio access for engineers and executives |

## Key design decisions

1. **The model never grades itself.** Parity comes from a deterministic replay engine, not from LLM self-assessment.
2. **Deterministic first, LLM second.** The transpiler takes every rule it can. The LLM handles only the rules it declines, which cuts cost and variance.
3. **Sigma as a portable intermediate**, so the conversions outlive any one target DSL.
4. **Tenant isolation in the flywheel**: exemplars are vendor-owned or anonymized before reuse.
5. **Graph-native blockers**: "what blocks this customer's cut-over?" is one GQL traversal.

## Documents

| Document | Format |
|----------|--------|
| **Solution design** (19 sections: context, architecture, components, data model, security, cost, evaluation, risks, plan, demo) | [Markdown](docs/solution-design.md) · [Word (DOCX)](docs/Waypoint_Solution_Design.docx) · [PDF](docs/Waypoint_Solution_Design.pdf) |
| Blog draft: the story in about 10 minutes | [Markdown](docs/blog-draft.md) |
| Verification log: every API fact and syntax check, with official sources | [Markdown](docs/verification-log.md) |
| Shared platform figure (all sibling designs share one platform) | [PNG](docs/diagrams/S1_platform_architecture.png) · [draw.io](docs/diagrams/S1_platform_architecture.drawio) |

## Figures (A4 portrait, editable)

<table><tr><td width="50%" align="center"><img src="docs/diagrams/F3_end_to_end_flow.png" width="100%" alt="End-to-end flow, export to cut-over decision"><br><sub>Figure 1.3 · End-to-end flow, export to cut-over decision</sub></td> <td width="50%" align="center"><img src="docs/diagrams/F4_sequence_rule_conversion.png" width="100%" alt="Sequence: converting one rule with proof"><br><sub>Figure 1.4 · Sequence: converting one rule with proof</sub></td></tr></table>

| # | Figure | Source |
|---|--------|--------|
| Figure 1.1 | [Context and value map](docs/diagrams/F1_context_value_map.png) | [`.drawio`](docs/diagrams/F1_context_value_map.drawio) · [`.svg`](docs/diagrams/F1_context_value_map.svg) |
| Figure 1.2 | [Solution architecture (logical)](docs/diagrams/F2_solution_architecture.png) | [`.drawio`](docs/diagrams/F2_solution_architecture.drawio) · [`.svg`](docs/diagrams/F2_solution_architecture.svg) |
| Figure 1.3 | [End-to-end flow, export to cut-over decision](docs/diagrams/F3_end_to_end_flow.png) | [`.drawio`](docs/diagrams/F3_end_to_end_flow.drawio) · [`.svg`](docs/diagrams/F3_end_to_end_flow.svg) |
| Figure 1.4 | [Sequence: converting one rule with proof](docs/diagrams/F4_sequence_rule_conversion.png) | [`.drawio`](docs/diagrams/F4_sequence_rule_conversion.drawio) · [`.svg`](docs/diagrams/F4_sequence_rule_conversion.svg) |
| Figure 1.5 | [Data model: Spanner Graph, BigQuery, Cloud Storage](docs/diagrams/F5_data_model.png) | [`.drawio`](docs/diagrams/F5_data_model.drawio) · [`.svg`](docs/diagrams/F5_data_model.svg) |
| Figure 1.6 | [Deployment and security architecture](docs/diagrams/F6_deployment_security.png) | [`.drawio`](docs/diagrams/F6_deployment_security.drawio) · [`.svg`](docs/diagrams/F6_deployment_security.svg) |
| Figure 1.7 | [Approach and delivery plan](docs/diagrams/F7_approach_delivery_plan.png) | [`.drawio`](docs/diagrams/F7_approach_delivery_plan.drawio) · [`.svg`](docs/diagrams/F7_approach_delivery_plan.svg) |
| Figure 1.8 | [Demo storyline](docs/diagrams/F8_demo_storyline.png) | [`.drawio`](docs/diagrams/F8_demo_storyline.drawio) · [`.svg`](docs/diagrams/F8_demo_storyline.svg) |

## Repository layout

```
waypoint-siem-migration-copilot-gcp/
├── README.md
├── docs/
│   ├── solution-design.md          # master design (Markdown)
│   ├── Waypoint_Solution_Design.docx
│   ├── Waypoint_Solution_Design.pdf
│   ├── blog-draft.md
│   ├── verification-log.md
│   └── diagrams/                   # F1–F8 + S1 as .drawio / .svg / .png
├── CHANGELOG.md  CITATION.cff  CONTRIBUTING.md  SECURITY.md  CODE_OF_CONDUCT.md
└── LICENSE
```

## Status

**Design complete (v1.1), independently reviewed. Implementation is not included in this repository.** The design contains everything needed to build it: schemas, signature queries, the component catalogue, IAM, a cost model, evaluation protocol and a week-by-week plan. Reference code may be added later. Watch the repository to get updates.

## Sibling designs

- **[Constellation](https://github.com/khanna-vijay/constellation-ueba-behavior-graph-gcp)**: real-time behavior graph for UEBA
- **[Overwatch](https://github.com/khanna-vijay/overwatch-agent-behavior-analytics-gcp)**: behavior analytics and containment for AI agents
- **[Pulse](https://github.com/khanna-vijay/pulse-ingest-forecasting-cogs-gcp)**: forecast-driven ingest and COGS intelligence
- **[Polyglot SOC](https://github.com/khanna-vijay/polyglot-soc-multilingual-security-gcp)**: multilingual security operations with a glossary-safe translation router
- **[Foundry](https://github.com/khanna-vijay/foundry-agentic-detection-factory-gcp)**: agentic parser and detection factory with verifiable lineage
- **[Compass](https://github.com/khanna-vijay/compass-customer-success-intelligence-gcp)**: customer-success intelligence with explainable renewal risk

All seven designs share one platform (Figure S.1): Spanner Enterprise, Bigtable, BigQuery, Cloud Storage, Agent Runtime and Gemini Enterprise.

## Verify before you build

This is a **design**, written against Google Cloud documentation as of 2026-12-05. Several capabilities it relies on are new or in **Preview** (they are labelled in the design). Before implementing, re-check each item in the design's *verify before build* appendix and in [`docs/verification-log.md`](docs/verification-log.md), which records every API fact and syntax check with its official source.

## Editing the figures

Every figure is an **A4-portrait draw.io file** (`docs/diagrams/*.drawio`). Open it in [app.diagrams.net](https://app.diagrams.net) or draw.io Desktop, edit it, then re-export SVG and PNG:

```bash
drawio -x -f svg -o docs/diagrams/F2_solution_architecture.svg docs/diagrams/F2_solution_architecture.drawio
drawio -x -f png -s 2 -o docs/diagrams/F2_solution_architecture.png docs/diagrams/F2_solution_architecture.drawio
```

Colour encodes layer: blue = ingest, green = data, yellow = AI/ML, purple = agents, red = experience, grey = security.

## Disclaimer

- This is a personal reference architecture by a Google Cloud Customer Engineer. It is **not an official Google product**, and it is not supported by Google.
- It describes no specific customer and implies no endorsement by, or affiliation with, any third party. All organisations, people, logs and metrics are **synthetic**. KPIs are design targets until they are measured.
- Prices and quotas change; cost figures are planning estimates only.

## Author

**Vijay Khanna**, Customer Engineer & lead architect, Google Cloud.
Questions and corrections are welcome via [issues](../../issues).

## License

[Apache License 2.0](LICENSE). Diagrams and documents are under the same license.
