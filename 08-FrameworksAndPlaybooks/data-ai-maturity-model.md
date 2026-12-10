# A Maturity Model You Can Argue With

**Most maturity models rate adjectives. This one rates things you can see in the estate: a pipeline
inventory, a lineage graph, a cost report, a change ticket. If two assessors cannot land on the same
level from the same evidence, the rubric is broken.**

**Challenge** — Most maturity models rate adjectives, so "fairly mature" means eleven different
things and every assessment becomes a negotiation about vocabulary instead of a decision about
investment.

**Industry problem** — Self-assessed maturity claims are scored against an unstated scale, so the
results are neither comparable across clients nor defensible to the executive asked to fund the gap.

**Approach** — Score eleven dimensions on observable, evidence-backed criteria, keep them separate,
and refuse to average them into one number.

**Standard pattern** — A capability-based maturity model with evidence-based scoring, borrowing
DCAM's scored-levels discipline over the DAMA-DMBOK capability map rather than adopting either whole.

**Outcome** — The Data Governance Office this model fed raised data quality from 68% to 91% across 12
domains (career outcome).

This rubric was written dimension by dimension, then used to score payer, provider and life
sciences estates and to drive the investment conversations that followed. It feeds the assessments
run against it and the Data Governance Office built across 12 domains, and it keeps getting revised.
The observable criteria below are not the first version; most of the edits came from an assessment
where two assessors scored the same evidence differently and the rubric was the thing at fault.

It exists because one conversation kept recurring. A client would claim to be "fairly mature on
data" and mean eleven different things across eleven teams. Without a shared scale, every assessment
became a negotiation about vocabulary instead of a decision about investment. So the criteria were
made observable. Level 3 on data governance is not "governance is taken seriously." It is "every
production table has an accountable owner recorded in the catalog, and access is granted through a
group, not a person." When two assessors cannot land in the same place from the same evidence, the
rubric has failed, not their judgement.

The second design decision was to keep the eleven dimensions separate and refuse to average them.
Healthcare estates are almost never evenly mature. Payer platforms have scored Level 4 on cloud
foundation and Level 1 on Responsible AI governance — modern infrastructure, no model risk
management. A blended score would have hidden the only finding that mattered, and hiding it defeats
the purpose of the assessment.

> **Provenance.** These are career outcomes and a career-developed framework. The model was applied
> across payer, provider and life sciences estates; the Data Governance Office it fed raised data
> quality from **68% to 91%** across **12 domains** at a **98% regulatory audit pass rate**. Nothing
> here reproduces a client system, assessment report, or scored result.

---

## The five levels

| Level | Name           | What it looks like                                                                                                  | Typical evidence                                                                         |
| ----- | -------------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| 1     | **Ad hoc**     | Work happens, but it depends on specific people. Nothing is written down that an outsider could follow.             | Tribal knowledge, undocumented jobs, spreadsheets as systems of record                   |
| 2     | **Repeatable** | Patterns exist inside teams. Different teams solve the same problem differently.                                    | Team-level runbooks, inconsistent naming, duplicated pipelines                           |
| 3     | **Defined**    | One standard exists enterprise-wide, written down, and new work follows it. Old work has not been brought up to it. | Published standards, reference architecture, a design review that actually blocks things |
| 4     | **Managed**    | The standard is measured and enforced in the platform, not in policy. Deviations are detected automatically.        | SLO dashboards, policy-as-code, CI gates, chargeback reports                             |
| 5     | **Optimizing** | The platform improves itself. Changes are driven by measured outcomes, not opinion.                                 | Automated remediation, cost and quality feedback loops, retired capabilities             |

Two rules applied strictly, and both of them cost arguments:

- **A level you cannot evidence is a level you do not get.** If the standard exists but nobody
  follows it, that is Level 2 with good intentions, not Level 3.
- **Level 5 is rare and often wrong to target.** A Level 5 has been warranted on maybe three
  dimensions across every estate scored. Targeting it everywhere is how programs burn budget on
  capabilities nobody asked for.

> **Pattern — capability-based maturity model:** Five named levels with observable evidence per
> level is the DCAM and CMMI shape, kept but re-cut so each level is defended with an artifact rather
> than an adjective.

---

## The eleven dimensions

These are the dimensions and their criteria. The rubrics address the assessor, because an assessor
is who uses them — but each row is a line that has had to be defended in a readout, and the wording
is chosen so that it can be defended with an artifact rather than an opinion.

<!--
> 🖼 **Figure 1 — The maturity heatmap.** _(image to generate)_
>
> - **Type:** diagram (heatmap grid)
> - **Shows:** that a real healthcare estate is unevenly mature, that the gap worth funding is not
>   the lowest score, and that one blended number would hide the finding.
> - **Contains:** a grid, 11 rows by 5 columns. Rows, in this order: Strategy and funding; Cloud
>   foundation; Data platform; Data governance and quality; Interoperability; Analytics and BI;
>   AI/ML capability; Responsible AI governance; Platform engineering and DataOps; FinOps; Operating
>   model and talent. Columns: Level 1 Ad hoc, 2 Repeatable, 3 Defined, 4 Managed, 5 Optimizing.
>   Shade each row up to its current level on a five-step sequential scale, with a distinct outline
>   marker on the target level and a thin connecting line showing the gap. Add a right-hand column
>   of small weight chips reading 1, 2 or 3, headed "Weight against the stated goal". Mark three
>   rows with a left-edge accent bar labelled "blocks the stated objective". Show one example row as
>   half-level shading (3.5) to illustrate "defined but half-conformant". Footer: "Illustrative
>   scoring shape — not a client assessment", and a single line reading "no blended score shown, by
>   design".
> - **Style:** clean enterprise assessment chart, flat vector, muted blue sequential scale with one
>   warm accent for the blocking dimensions and the target markers, legible at 1600px wide, light
>   background, no vendor logos, no client names.
> - **File:** `images/maturity-heatmap.png`
> - **Size:** 1600×900
-->

### 1. Strategy and funding

| Level | Observable criteria                                                                                                                                               |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Data and AI work is funded project by project. No multi-year view. No named executive owner.                                                                      |
| 2     | A data strategy document exists. It is 18+ months old and not referenced in funding decisions.                                                                    |
| 3     | A current target-state architecture and 2–3 year roadmap exist, owned by a named executive, and new initiatives are checked against them.                         |
| 4     | Platform is funded as a product with its own run-rate budget, separate from project delivery. Roadmap is re-planned quarterly against measured business outcomes. |
| 5     | Investment is allocated from a portfolio view with unit economics per capability. Capabilities are actively sunset when they stop paying back.                    |

### 2. Cloud foundation

| Level | Observable criteria                                                                                                                                                                                 |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Resources created by hand in the portal. No consistent subscription or account structure. Public endpoints in use.                                                                                  |
| 2     | Some infrastructure as code, usually per team. Networking varies between environments. Identity is a mix of service principals and shared keys.                                                     |
| 3     | A documented landing zone: subscription/account topology, network segmentation, private endpoints for data services, managed identities, no long-lived keys. Terraform or Bicep for all new estate. |
| 4     | Landing zone is enforced with policy-as-code (Azure Policy / SCPs / Org Policy). Drift is detected and reported. Environments are reproducible from source.                                         |
| 5     | Landing zone changes ship as versioned platform releases with automated blast-radius testing. Regional and multi-cloud placement is a documented decision, not an accident.                         |

### 3. Data platform

| Level | Observable criteria                                                                                                                                                                                 |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Legacy enterprise data warehouse plus a spread of data marts. Custom ETL in stored procedures or hand-written scripts. Nightly batch only.                                                          |
| 2     | A data lake exists alongside the warehouse. Raw files land in it. Consumption still mostly from the legacy warehouse.                                                                               |
| 3     | Lakehouse in place with a medallion layout (bronze/silver/gold) on Delta Lake or Snowflake. Ingestion is idempotent and restartable. Orchestration is centralized in Airflow or an equivalent.      |
| 4     | Published freshness and availability SLOs per gold data product, measured and alerted. Streaming or micro-batch for the domains that need it. Schema evolution handled without downstream breakage. |
| 5     | Compute and storage tuned continuously against workload telemetry. Workload placement (lakehouse vs warehouse vs serving store) is decided by measured cost-per-query, not preference.              |

### 4. Data governance and quality

| Level | Observable criteria                                                                                                                                                                                                                           |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | No catalog. Ownership is unclear. Quality is discovered by business users in reports.                                                                                                                                                         |
| 2     | A catalog exists and is partly populated. A few critical tables have ownership. Quality checks are hand-written and inconsistent.                                                                                                             |
| 3     | Every production table has an accountable domain owner recorded in the catalog. Access is granted to groups, never individuals. A quality framework is defined with named dimensions and thresholds.                                          |
| 4     | Quality rules execute in-pipeline and can fail a load. Scores are published per domain. Access control and lineage are enforced in the platform — Unity Catalog or equivalent — not in documents. Audit evidence is generated, not assembled. |
| 5     | Quality issues are traced to root-cause source systems and fixed upstream. Rule coverage and remediation time are themselves tracked as metrics.                                                                                              |

See [`data-governance-operating-model.md`](data-governance-operating-model.md) for how levels 3 and
4 actually get built.

### 5. Interoperability

| Level | Observable criteria                                                                                                                                                                                  |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Point-to-point flat files over SFTP. Each partner integration is bespoke. X12 handled by a mix of a translator and manual steps.                                                                     |
| 2     | Some standardization of inbound formats. HL7v2 feeds parsed per interface. No FHIR.                                                                                                                  |
| 3     | A canonical internal model. X12 837/835/834/270/271/278 handled through a consistent parse-validate-persist path. A FHIR R4 server or façade exists for at least one domain.                         |
| 4     | FHIR R4 APIs in production for member, provider and clinical data, conformant to the relevant Da Vinci IGs. Terminology (ICD-10, CPT, HCPCS, SNOMED, LOINC) mapped and version-managed in one place. |
| 5     | Partner onboarding is self-service against published conformance tests. New trading partners land in days. Bulk FHIR and Delta Share / external data sharing replace file drops.                     |

### 6. Analytics and BI

| Level | Observable criteria                                                                                                                                                           |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Analysts extract to Excel. The same measure returns different numbers in different reports.                                                                                   |
| 2     | A reporting layer exists but metric definitions live inside individual dashboards.                                                                                            |
| 3     | A governed semantic layer with certified measures. HEDIS and Stars measures are defined once and reused. Dimensional models with explicit slowly-changing-dimension handling. |
| 4     | Self-service enabled for a broad analyst population against certified data products, with measured query latency and freshness. Dashboard sprawl is actively pruned.          |
| 5     | Usage telemetry drives the roadmap: unused reports retired, hot paths optimized, new data products commissioned from measured demand.                                         |

### 7. AI/ML capability

| Level | Observable criteria                                                                                                                                                 |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Notebooks on laptops. No model inventory. Nothing in production.                                                                                                    |
| 2     | One or two models in production, deployed by hand. No retraining path. Features recomputed per model.                                                               |
| 3     | A shared ML platform: tracked experiments and a model registry (MLflow or equivalent), reproducible training, a documented promotion path to production.            |
| 4     | ModelOps/LLMOps pipelines with CI/CD, automated evaluation, drift detection and rollback. RAG and agentic workloads run on the same governed path as classic ML.    |
| 5     | Model portfolio managed as an asset: performance, cost and business contribution tracked per model, underperformers retired, routing between model tiers automated. |

### 8. Responsible AI governance

| Level | Observable criteria                                                                                                                                                                                                                                   |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | No intake process. No model risk inventory. AI risk raised informally, if at all.                                                                                                                                                                     |
| 2     | Legal and compliance review AI case by case. Every review starts from scratch. Approval timelines are unpredictable.                                                                                                                                  |
| 3     | A documented intake and risk-tiering rubric. Model cards required. Approval gates with named owners and required artifacts.                                                                                                                           |
| 4     | Scrutiny scales to risk tier. Evidence is reused across use cases. Fairness and bias testing run as automated gates. Controls map to NIST AI RMF, ISO/IEC 42001, HTI-1 (Predictive DSI, FAVES) and HIPAA so one implementation serves several audits. |
| 5     | Post-deployment monitoring feeds back into tiering. Approved patterns are pre-cleared, so low-risk use cases ship without a board.                                                                                                                    |

See [`../01-ResponsibleAI/`](../01-ResponsibleAI/) for the framework itself.

### 9. Platform engineering and DataOps

| Level | Observable criteria                                                                                                                                                                                      |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Deployments are manual. No source control for pipeline code in places. Incidents are found by users.                                                                                                     |
| 2     | Source control everywhere, CI in some repos. Test coverage is thin. Environments drift.                                                                                                                  |
| 3     | GitHub Actions (or equivalent) CI/CD for all pipeline and infrastructure code. Documented environment handoff criteria. Unit and data tests run before merge.                                            |
| 4     | Pipeline reliability measured as an SLO. Failed loads alert with an owner and a runbook. Reprocessing is idempotent and safe. Observability covers freshness, volume, schema and cost.                   |
| 5     | Self-healing for known failure classes. Golden paths and templates mean a new pipeline is scaffolded, not written. Platform changes are released with automated regression against real workload shapes. |

### 10. FinOps

| Level | Observable criteria                                                                                                                                                                               |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | One cloud bill. Nobody can attribute it. Cost surprises arrive monthly.                                                                                                                           |
| 2     | Tagging partly in place. Cost reviewed after the fact by finance, not engineering.                                                                                                                |
| 3     | Consistent tagging and a showback model by domain and workload. Budgets and alerts configured. Reserved capacity and storage tiering decided deliberately.                                        |
| 4     | Chargeback with unit economics: cost per pipeline run, per query, per 1,000 model calls. Engineers see cost in their own dashboards. Token budgeting and model tiering in place for AI workloads. |
| 5     | Unit cost is a tracked engineering metric with targets. Workload placement and model routing decisions are made on measured cost-per-outcome.                                                     |

See [`../06-AIFinOps/`](../06-AIFinOps/).

### 11. Operating model and talent

| Level | Observable criteria                                                                                                                                                                                   |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | One central team does everything and is the bottleneck. No architecture function.                                                                                                                     |
| 2     | Teams aligned to projects, not to products or domains. Architecture is advisory and routinely bypassed.                                                                                               |
| 3     | Platform, domain and enablement teams with defined boundaries. An architecture review board with real decision rights. A documented career ladder.                                                    |
| 4     | Domain teams own their data products end to end against published contracts. Demand intake is prioritized against a visible capacity model. Retention, utilization and on-time delivery are measured. |
| 5     | Teams are formed and dissolved against measured demand. Internal platform adoption, not mandate, is how standards spread.                                                                             |

See [`operating-model-and-org-design.md`](operating-model-and-org-design.md).

---

## How to score it

This is the scoring discipline the practice holds assessors and architects to. Each dimension is
scored independently, on evidence, against the criteria above.

> **Pattern — evidence-based scoring:** Every score cites one artifact and a blind re-score tests
> inter-assessor agreement — the DCAM discipline that makes a maturity number defensible rather than
> negotiable.

```mermaid
flowchart LR
  E[Collect evidence<br/>artifacts + system output] --> SC[Score each dimension<br/>independently]
  SC --> EV[Record one artifact<br/>per score]
  EV -->|cannot name one| DR[Drop the score<br/>by a level]
  EV --> BL[Blind re-score<br/>two dimensions]
  BL -->|disagree by more than 0.5| FX[Fix the criteria<br/>before the report]
  BL --> W[Weight 1, 2 or 3<br/>against the stated goal]
  W --> P[Present: 11 bars,<br/>3 blocking dimensions,<br/>90-day move each]
```

1. **Collect evidence first, score second.** Use the artifact list in
   [`assessment-framework.md`](assessment-framework.md). Score from documents and system output, not
   from interviews alone. Interviews tell you the intended state.
2. **Score the estate, not the best team.** If three of eleven domains are at Level 4 and the rest
   are at Level 2, the dimension is Level 2 with a noted bright spot. Scoring the pilot is the most
   common way an assessment gets inflated; being shown the pilot and nothing else often enough is
   reason to ask for the weakest domain by name.
3. **Use half-levels only for the gap between "defined" and "followed".** 3.5 means the standard is
   real and roughly half the estate conforms. Avoid finer precision; it implies accuracy the method
   does not have.
4. **Record one piece of evidence per score.** A table name, a dashboard, a ticket number, a policy
   ID. If you cannot name one, drop the score by a level.
5. **Have someone else re-score two dimensions blind.** Do this on every engagement. A disagreement
   of more than half a level means the criteria interpretation is drifting, so fix the rubric before
   the report goes out — that is where version three of this model came from.

### Weighting

An unweighted average is almost always misleading, because the dimensions do not matter equally to
the client's actual goal. Weighting follows the stated business objective, with the weights shown on
the page, so the judgement is visible and arguable rather than buried in the arithmetic.

| If the goal is…                        | Weight heavily                                    | Weight lightly                     |
| -------------------------------------- | ------------------------------------------------- | ---------------------------------- |
| Cut analytics latency and cost         | Data platform, platform engineering, FinOps       | Interoperability, AI/ML            |
| Launch AI capabilities safely          | Responsible AI, AI/ML, data governance            | Analytics and BI, interoperability |
| Onboard new clients or partners faster | Interoperability, data platform, operating model  | FinOps, analytics and BI           |
| Pass a regulatory audit                | Data governance, Responsible AI, cloud foundation | FinOps, analytics and BI           |
| Scale the organization                 | Operating model, platform engineering, strategy   | Interoperability                   |

The approach that holds up in a steering committee: assign each dimension a weight of 1, 2 or 3,
publish the weights, compute the weighted mean. No invented decimals. The weights are a judgement
call and are presented as one.

---

## How to present it to an executive

The order to present in, built from readouts that went well and one that did not:

1. **One slide, eleven bars.** Current level, target level, and the gap. No spider charts — they
   make small gaps look dramatic and large gaps look manageable.
2. **Name the three dimensions that block the stated business goal.** Not the three lowest. The
   three that are load-bearing. A Level 1 FinOps score is not urgent if the goal is an audit.
3. **State the cost of staying put**, in the client's own numbers. "Each new client takes ten weeks
   to onboard" lands. "Interoperability is Level 2" does not.
4. **Give a 90-day move per blocking dimension.** Executives buy sequenced action, not a score.
5. **Show the evidence appendix.** The credibility of the whole assessment rests on it. A Level 2
   score on governance has been accepted without a word of argument because the appendix listed the
   eleven production tables with no recorded owner. The same score, asserted without the list, would
   have taken the meeting.

What does not work, learned by doing it: presenting the blended score as the headline. Leading with
a single number once meant spending the meeting defending the arithmetic instead of discussing the
three findings that mattered.

---

## The honest caveat

**Maturity level is not the goal. Business outcomes are.** This section exists because the model has
been watched getting misused, and the method bears part of the responsibility.

Three ways it goes wrong. First, **the score becomes the objective.** A programme adopted "get every
dimension to Level 4" as its goal, which is how budget goes to capabilities nobody asked for; a
Level 2 estate that onboards clients in two weeks and passes its audits is in better shape than a
Level 4 estate that does neither. Second, **the score becomes a performance measure for a team.**
Once a domain lead is appraised on their own maturity score, the honest evidence dries up, and the
rubric's whole value is that it runs on evidence. Third, **the score travels without its appendix.**
A number gets lifted into a steering deck, the evidence stays behind, and three months later nobody
can reconstruct why governance was a 2 — so the finding is argued rather than fixed.

What the model is asked to do now is narrower: find the gap that is actually blocking the stated
outcome, make assessments comparable across clients and across time, and make the investment
conversation concrete. A level is not a target unless the business outcome it unlocks can be named,
and the readout says so.

One more thing worth saying out loud: maturity decays. Standards stop being followed, owners leave,
the catalog goes stale. Re-scoring annually against the same criteria, the trend has proven more
useful than any absolute score.

---

## How to use this asset

|              |                                                                                                                                                          |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Input**    | Architecture documents, pipeline and table inventories, catalog export, cost reports, incident history, governance charters, 8–15 stakeholder interviews |
| **Output**   | Scored matrix with evidence appendix, weighted view against the business goal, gap analysis, 90-day moves per blocking dimension                         |
| **Duration** | 2–3 weeks standalone; folds into the 4–6 week assessment in [`assessment-framework.md`](assessment-framework.md)                                         |
| **Re-run**   | Annually, or at the end of a major program phase                                                                                                         |

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
