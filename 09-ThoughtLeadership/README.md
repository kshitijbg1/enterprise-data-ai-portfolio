# Perspectives From Running the Platforms

**I write about healthcare cloud, data and AI from the position of someone accountable for the
outcome, not someone observing the market. Every essay here takes a position I have had to defend
with a budget behind it.**

There is a lot of healthcare AI commentary and most of it is written from outside the work. It
describes what is possible, surveys the vendor landscape, and avoids saying anything that could be
wrong. I am not interested in that. These essays argue specific claims — some of them unpopular —
drawn from running multi-cloud data and AI platforms in HIPAA-regulated payer and provider
environments: a 40-person organization, a $12M budget, 25+ generative AI use cases in production,
and the approval path, cost model and human-review design that made them possible.

Each piece is written to be useful to a reader who disagrees. That means the strongest
counter-argument I know gets stated honestly rather than dismissed, and each essay ends with what
the position actually costs. A conclusion that costs nothing to hold is not a conclusion.

Behind each position is a decision I made and then had to live with, and most of the essays include
something I got wrong first: a confidence score I shipped and removed, a cross-cloud abstraction
layer I built and killed, a pilot I funded without the integration money, a review board I chaired
that was the bottleneck I now write about. The third column below says where each argument comes
from.

> **Provenance.** Outcomes cited across these essays are career outcomes from programs I led. They
> are not reproducible from this repository, and nothing here reproduces client systems, proprietary
> code, or PHI. Everything runnable elsewhere in this repo uses synthetic data and public standards.

## The essays

| Essay                                                                       | The position it argues                                                                                                                                                         | Where it comes from in my work                                                                                                            |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| [Governance is a speed feature](governance-is-a-speed-feature.md)           | Good AI governance makes you faster, and the slow governance everyone complains about is a committee without an SLA, not oversight as such.                                    | The Responsible AI framework I built and the approval board I chair — approval time 12 weeks to 3, 25+ use cases to production            |
| [Why AI pilots stall](why-ai-pilots-stall.md)                               | Healthcare AI pilots die of organizational causes — no production owner, no baseline, no integration budget — that get written up as technical ones.                           | Sequencing the enterprise AI investment portfolio: what I funded, what I killed, and what I kept alive longer than I should have          |
| [Clinician-in-the-loop design](clinician-in-the-loop-design.md)             | "Human in the loop" is a slogan until you specify what the reviewer sees, how long they have, and what happens when they disagree.                                             | The reviewer interfaces I designed for prior auth, HCC coding and FWA investigation, and the review telemetry that corrected me           |
| [Data foundation before AI](data-foundation-before-ai.md)                   | Most AI programs are blocked on data governance — but "data foundation first" is also how AI programs stall for two years, so sequence by dependency and parallelise the rest. | Building the Data Governance Office across 12 domains, then owning the AI portfolio whose dates a foundation program can consume          |
| [Multi-cloud reality](multi-cloud-reality.md)                               | Multi-cloud is an inheritance, not a strategy. Standardize identity, IaC and the governance plane; do not try to abstract the managed data services.                           | Architecture standards across Azure, AWS and GCP, including a payer modernization on GCP and an abstraction layer I built and then killed |
| [AI cost is a design decision](ai-cost-is-a-design-decision.md)             | AI unit cost is set in architecture, not procurement, and a team that cannot state its cost per transaction is not managing cost.                                              | The AI FinOps governance I instituted on a platform whose budget I carry — run-rate down 40%, roughly $400K a year                        |
| [Agentic AI in regulated industries](agentic-ai-in-regulated-industries.md) | Agent autonomy should be earned per action, not granted per system. Much of today's agent enthusiasm will not survive contact with an audit.                                   | A 1,200-engineer agentic coding rollout I drove, and signing off agent autonomy onto a HIPAA-regulated estate                             |

> 🖼 **Figure 1 — Seven positions and what each one costs.** _(image to generate)_
>
> - **Type:** illustration — one-page poster
> - **Shows:** the seven arguments in this folder at a glance, each paired with the price of holding
>   it.
> - **Contains:** a 7-row poster on a single page. Title: "Perspectives from running the platforms".
>   Each row is a card with three fields left to right: the position in four or five words
>   ("Governance is a speed feature", "Pilots die of organizational causes", "Specify the reviewer's
>   interface", "Sequence by dependency, not by phase", "Multi-cloud is inherited, not chosen",
>   "Unit cost is architecture", "Autonomy is earned per action"); the evidence behind it as a short
>   metric chip (12wk → 3wk · 25+ use cases; 5d → 24h across 400K requests; FP −22%, recoveries $4M;
>   onboarding 10wk → 2wk, quality 68% → 91%; standards across 3 clouds, design cycle −40%; run-rate
>   −40% ≈ $400K; 1,200 engineers, throughput +45%, escapes −30%); and one line reading "What it
>   costs:" with the trade-off in a few words. A footer strip reads "Career outcomes from programs I
>   led. No client systems, no proprietary code, no PHI."
> - **Style:** clean editorial poster, flat vector, muted blue and grey tones with one accent colour
>   on the metric chips, light background, strong typographic hierarchy, legible at 1600px wide, no
>   vendor logos, no photographs.
> - **File:** `images/seven-positions-poster.png`
> - **Size:** 1600×2000

When an image above is ready, replace the whole spec block with an `<img>` tag, for example:

```html
<p align="center">
  <img
    src="images/seven-positions-poster.png"
    alt="Seven positions and what each one costs"
    width="900"
  />
</p>
```

## Book in progress

**AI Governance in Healthcare: Patterns That Protect.**

The argument of the book is the one in the first essay, extended: that the governance apparatus
healthcare organizations build to control AI risk is usually the thing preventing them from managing
it. The chapters are patterns rather than principles — risk tiering that holds up under pressure,
pre-approved architectures, evaluation gates that run in CI, human-review interfaces that produce
real oversight, audit evidence as a build output, and the control-to-regulation crosswalk across
NIST AI RMF, ISO/IEC 42001, HTI-1 and HIPAA.

It is written for the person who has to get an AI use case into production in a regulated
environment and be able to defend it afterwards. In progress.

## Speaking and industry engagement

I engage with industry forums including **AHIP**, the **Databricks Data + AI Summit** and
**Snowflake Summit**, and work with healthcare technology leaders on cloud and data modernization,
enterprise architecture, responsible AI adoption and production-scale AI.

The topics I speak and advise on are the ones I am accountable for day to day:

- Responsible AI governance that ships — risk tiering, pre-approved patterns, automated evaluation
  gates
- Healthcare lakehouse and data mesh architecture on Databricks and Snowflake
- Clinician-in-the-loop design for utilization management, risk adjustment and FWA workflows
- AI FinOps and the unit economics of production AI
- Agentic AI under HIPAA constraints, and what an audit will actually ask for
- Multi-cloud architecture governance across Azure, AWS and GCP

## Recognition

- **Marquis Who's Who (2025)** — AI and machine learning work published.
- **Marquis Who's Who (2024)** — recognized as a distinguished technology leader in AI and machine
  learning.

## Related material in this repository

The essays here state positions. The folders below contain the frameworks, architectures and
implementation patterns behind them.

| Where to look                                                 | What it holds                                                                                                                                  |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| [`01-ResponsibleAI/`](../01-ResponsibleAI/)                   | The governance framework the first essay argues for — intake, risk tiering, model cards, fairness testing, evaluation gates, control mappings. |
| [`02-GenAIUseCases/`](../02-GenAIUseCases/)                   | Prior authorization, FWA, risk adjustment, HEDIS and Stars, enterprise assistants — the use cases cited throughout.                            |
| [`04-ReferenceArchitectures/`](../04-ReferenceArchitectures/) | C4 reference architectures for the lakehouse, multi-cloud landing zones, data mesh, RAG/GraphRAG and agentic platforms.                        |
| [`06-AIFinOps/`](../06-AIFinOps/)                             | Token budgeting, model tiering and routing, and the unit-cost model behind the cost essay.                                                     |
| [`08-FrameworksAndPlaybooks/`](../08-FrameworksAndPlaybooks/) | Maturity models, assessment frameworks and the adoption playbooks.                                                                             |

## Reuse

Written content in this folder is © Kshitij Gajjar. Reuse with attribution is welcome. If you want
to argue with any of it, [LinkedIn](https://www.linkedin.com/in/kshitijgajjar/) is the best place.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. My own perspectives and independent work, not those of any employer or client._
