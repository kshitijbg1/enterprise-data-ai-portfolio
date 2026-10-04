# Frameworks and Playbooks: Turning Judgement Into Repeatable Advisory Work

**A senior architect's judgement does not scale. A framework does. These are the assessment
instruments, maturity models, playbooks and operating models I built so that good decisions could be
made the same way twice — by someone else, on a different client, without me in the room.**

Every instrument here is one I built and then used. I applied them across **14+** modernization
programs, used them to stand up a Data Governance Office across **12** domains, screened and
sequenced the enterprise AI portfolio that put **25+** capabilities into production, and designed
the operating model for the **40-person** organization I run through four leads across three
geographies, on a **$12M** annual budget against a **$25M+** delivery portfolio. I own the P&L, the
demand intake, the hiring and the architecture review board I chair. These documents are written
from the position of someone who has to live with the decisions they encode.

Early in my consulting work every engagement started from a blank page. A new assessment meant a new
question list, a new scoring approach, a new report structure. The work was good and it was
unrepeatable. Two architects assessing similar estates would reach different conclusions through
different reasoning, and neither result was comparable to the other. That is fine for one engagement
and fatal for a portfolio.

So I wrote my judgement down as instruments. Rubrics with observable criteria rather than
adjectives. Question sets with the actual questions. Reconciliation strategies with tolerance
thresholds. Scoring rules that two assessors can apply and land in the same place. The effect was
immediate and measurable: solution design and development cycle time fell **40%**, because a new
workstream starts from an approved reference design and a tested playbook instead of a blank page.
Assessments became comparable across clients and across time. And the portfolio grew from **$14M to
$25M+ in 12 months**, which is harder to do when every pursuit is bespoke.

> **Provenance.** These are career outcomes and career-developed frameworks, applied across payer,
> provider and life sciences estates. Portfolio growth **$14M → $25M+** (79% in 12 months); solution
> design and development cycle time **−40%**; **14+** modernizations; data quality **68% → 91%**
> across **12** domains at a **98%** regulatory audit pass rate; **25+** AI capabilities to
> production with approval time **12 weeks → 3**. No client systems, reports, assessments, or data
> are reproduced in this folder.

---

## How to use these assets

They are written to be picked up and used, not read and admired. A few notes on how they fit
together.

**Start with the problem, not the asset.** If you do not know the current state, start with
[`assessment-framework.md`](assessment-framework.md). If you know the state and need to decide where
to invest, start with [`data-ai-maturity-model.md`](data-ai-maturity-model.md). If the decision is
made and you need to execute, go to the relevant playbook.

**They chain.** The assessment produces the maturity score and the findings. The maturity score
locates the gap. The playbook executes against it. The business case funds it. The operating models
sustain it. Used in that order they reinforce each other; used in isolation each one still stands
alone.

```mermaid
flowchart LR
  A[Assessment framework<br/>find the real state] -->|scored evidence| M[Maturity model<br/>locate the gap]
  M -->|the blocking gap| B[Business case<br/>fund the decision]
  B -->|funded| P1[Modernization playbook<br/>waves and reconciliation]
  B -->|funded| P2[AI adoption playbook<br/>four-factor screen]
  P1 -->|controls to enforce| G[Data governance<br/>operating model]
  P2 -->|controls to enforce| G
  G -->|who owns what| O[Operating model<br/>and org design]
  P1 -->|who delivers it| O
  O -.->|re-score annually| M
```

> 🖼 **Figure 1 — The seven instruments and how they chain.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** that these are one connected consulting system — assess, locate the gap, fund it,
>   execute it, then sustain it — rather than seven unrelated documents.
> - **Contains:** left-to-right flow in five bands — _Find_ ("Assessment framework, 4–6 weeks"),
>   _Locate_ ("Maturity model, 11 dimensions"), _Fund_ ("Business case, payback in months"),
>   _Execute_ (two stacked boxes: "Modernization playbook — waves + reconciliation", "AI adoption
>   playbook — four-factor screen"), _Sustain_ (two stacked boxes: "Data governance — controls in
>   the platform", "Operating model — 40 people, 4 leads, 3 geographies"). Forward arrows between
>   bands, plus a dashed arrow from Sustain back to Locate labelled "re-score annually". Footer
>   strip of four outcome chips: design cycle time −40%; portfolio $14M → $25M+; data quality 68% →
>   91%; 25+ AI capabilities live.
> - **Style:** clean enterprise consulting poster, flat vector, muted blue and grey tones with one
>   accent colour on the footer chips, legible at 1600px wide, light background, no vendor logos.
> - **File:** `images/frameworks-instrument-chain.png`
> - **Size:** 1600×900

When a figure is generated, the spec block is replaced in place with:
`<p align="center"><img src="images/frameworks-instrument-chain.png" alt="..." width="900"></p>`

**Adapt the thresholds, keep the structure.** The maturity criteria, tolerance levels, SLA tiers and
scoring weights in these documents reflect healthcare payer and provider estates at a particular
scale. The structure travels; the specific numbers should be re-set against your own context and
agreed with your own stakeholders before you use them.

**The honest parts are the useful parts.** Each document says where my approach failed and why. I
tried to run governance as policy first and about a fifth of it was followed. I have watched
modernizations stall at reconciliation, never at migration. I have had AI pilots die for want of a
production owner, an integration budget and a baseline. Those sections are deliberate. A framework
that only describes the happy path will not survive its first real engagement.

**Nothing here is a substitute for a baseline.** Half of these assets depend on having measured the
current state before changing anything, and it is the step I have seen skipped more than any other —
including by me, once, early, which is why it is called out in every file. See
[`business-case-and-roi.md`](business-case-and-roi.md).

---

## Index

| Asset                                                                      | Purpose                                                                                                                                                                          | Input                                                                                                                                  | Output                                                                                                                                                                                      | Duration                                                 |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| [`data-ai-maturity-model.md`](data-ai-maturity-model.md)                   | Score a healthcare Cloud/Data/AI estate on 11 dimensions against observable criteria, so investment decisions are made on evidence and assessments are comparable across clients | Architecture documents, inventories, catalog export, cost reports, incident history, governance charters, 8–15 interviews              | Scored matrix with evidence appendix, weighted view against the business goal, gap analysis, 90-day moves per blocking dimension                                                            | 2–3 weeks standalone                                     |
| [`assessment-framework.md`](assessment-framework.md)                       | Run a structured current-state assessment that finds the gap between the documented estate and the running one                                                                   | Executive sponsor, a stated business objective, read-only estate access                                                                | Scored current state with evidence, clustered findings, target-state architecture, sequenced roadmap, business case, 90-day plan                                                            | 4–6 weeks                                                |
| [`modernization-playbook.md`](modernization-playbook.md)                   | Move off legacy data warehouses, marts and custom ETL onto a lakehouse, with reconciliation treated as the thing that decides the outcome                                        | Source inventory, legacy access, measured baseline, named domain owners, target architecture                                           | Wave plan, pattern decision per workload, reconciliation harness and tolerance agreement, cutover and rollback runbooks, decommissioning schedule                                           | 9–18 months multi-domain; 4–6 months single-domain       |
| [`data-governance-operating-model.md`](data-governance-operating-model.md) | Stand up a Data Governance Office whose controls are enforced in the platform rather than circulated as policy                                                                   | Domain boundaries, named stewards with committed time, catalog and platform access, current audit findings                             | Council charter and decision log, RACI, in-pipeline quality framework with published scores, data contract template and SLA tiers, access model, continuously generated audit evidence pack | 8–12 weeks to stand up; 2–3 quarters for scores to move  |
| [`ai-adoption-playbook.md`](ai-adoption-playbook.md)                       | Take an enterprise from AI interest to capabilities in production, screening and sequencing the portfolio on value, feasibility, risk and regulatory readiness                   | Candidate use-case list, business owners willing to commit to a number, data readiness assessment, compliance partner, platform budget | Scored and sequenced portfolio with stop/park/fund decisions, funding model, 90-day/6-month/12-month roadmap, adoption plan per capability                                                  | 3–4 weeks to screen; 12 months to outcome                |
| [`operating-model-and-org-design.md`](operating-model-and-org-design.md)   | Design and run a global data and AI organization: team topology, architecture governance, career ladder, capacity, intake, delivery governance                                   | Current org chart and boundaries, delivery and quality metrics, attrition and utilization data, demand pipeline                        | Team topology with owned boundaries, management rhythm, architecture board charter, published career ladder, capacity model, intake and prioritization process, delivery cadence            | 4–6 weeks to design; 2–3 quarters for metrics to move    |
| [`business-case-and-roi.md`](business-case-and-roi.md)                     | Build a cloud/data/AI business case that survives a CFO, a sensitivity test, and quarter six                                                                                     | Measured baseline, cost estimates by category, business owners committed to benefit numbers, discount rate, do-nothing cost model      | Cost and benefit model by year, payback and ROI, three-scenario sensitivity, executive presentation, measurement and reporting plan                                                         | 2–3 weeks given a baseline; add 2–4 weeks to measure one |

---

## What these frameworks have produced

Career outcomes from applying them, not results reproducible from this repository.

| Measure                                    | Outcome                                                      |
| ------------------------------------------ | ------------------------------------------------------------ |
| Portfolio growth                           | $14M → $25M+, 79% in 12 months                               |
| Solution design and development cycle time | −40%                                                         |
| Modernizations delivered                   | 14+                                                          |
| New-client data onboarding                 | 10 weeks → 2 weeks                                           |
| Analytics latency                          | 6 hours → 30 minutes across 30TB of claims and clinical data |
| Data quality across 12 domains             | 68% → 91%, at a 98% regulatory audit pass rate               |
| AI capabilities in production              | 25+, with approval time 12 weeks → 3                         |
| AI platform run-rate cost                  | −40% (~$400K/yr)                                             |
| Delivery performance                       | 96% on-time, 38% margin, 82% utilization, 90% retention      |

---

## Related folders

- [`../01-ResponsibleAI/`](../01-ResponsibleAI/) — the Responsible AI governance framework the AI
  adoption playbook depends on
- [`../02-GenAIUseCases/`](../02-GenAIUseCases/) — the AI capabilities these playbooks delivered
- [`../04-ReferenceArchitectures/`](../04-ReferenceArchitectures/) — the reference designs that make
  the design cycle-time reduction possible
- [`../05-AIPlatformEngineering/`](../05-AIPlatformEngineering/) — DataOps, ModelOps/LLMOps and the
  engineering practice behind the controls
- [`../06-AIFinOps/`](../06-AIFinOps/) — cost engineering, token budgeting, model tiering and unit
  economics

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. My own perspectives and independent work, not those of any employer or client._
