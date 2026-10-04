# AI Cost Is a Design Variable, Not a Bill You Receive

**Almost every expensive AI system I have reviewed was expensive because of decisions made at design
time: one model class for every task, no token budget, retrieval returning twenty documents where
five would do, and GPU capacity reserved for a peak that happens twice a day.**

The usual conversation goes badly. Finance sees the cloud bill climbing, asks what AI costs, and
engineering answers with a monthly total. A monthly total cannot be argued with and cannot be acted
on. It produces one of two outcomes: a blanket spending cap that kills good use cases alongside bad
ones, or a shrug and a bigger budget.

What I did was make cost a measured property of each use case, owned by the team that could change
it. I had the gateway assert a use-case ID on every request. I replaced cost per month with cost per
unit of value. I gave each use case a token budget with caps that actually fire, matched model
capability to task class instead of routing everything to the most capable model available, and
right-sized GPU capacity to real utilisation rather than to the capacity plan. Then I put the
numbers in front of engineering teams weekly, where they could act on them.

I instituted the AI FinOps governance this folder describes — token budgeting, model tiering and
routing, GPU right-sizing, and per-use-case unit-cost reporting across AWS and Azure. I designed the
model, wrote the first version of the unit-cost report myself, and led the teams who productised it.
FinOps cost accountability across compute, storage and orchestration sits in my role against a $12M
annual budget, and I report quarterly to an executive committee and a client governance board on
portfolio performance and investment decisions. The conversation with executives about what AI costs
is my conversation, which is why this folder is written as a cost model rather than a cost-cutting
checklist.

The result, in practice: **AI platform run-rate cost down 40%, roughly $400K annually**, across AWS
and Azure through AI FinOps governance — token budgeting, model tiering and routing, GPU
right-sizing, and per-use-case unit-cost reporting. On the data platform, **infrastructure cost down
30% while absorbing 3x data volume growth**, and **15% cloud and infrastructure spend reduction** in
a prior role. None of this reduced capability: the assistant platform held its **98% quality SLA**
through the optimisation.

> **Provenance.** These are career outcomes from platform and FinOps work I led. Worked examples in
> this folder use clearly labelled illustrative numbers, not client financials.

## What is in this folder

| File                                                                           | What it covers                                                                                                                                                  |
| ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`unit-economics.md`](unit-economics.md)                                       | Cost per use case instead of cost per month. Defining the unit of value, attributing shared cost, and the ROI structure that changes the business conversation. |
| [`token-budgeting-and-model-tiering.md`](token-budgeting-and-model-tiering.md) | The biggest lever. Token budgets with real caps, task classes mapped to model tiers, confidence-based routing, and prompt and context optimisation.             |
| [`infrastructure-cost-optimization.md`](infrastructure-cost-optimization.md)   | GPU right-sizing and utilisation, batching, serverless versus provisioned, caching, Databricks and Snowflake cost control, egress and orchestration.            |
| [`cost-governance-model.md`](cost-governance-model.md)                         | The operating model. Showback and chargeback, tagging standards, budget ownership, cost gates in CI, forecasting, anomaly detection, and the executive view.    |

## The cost control loop

```mermaid
flowchart LR
    M["Measure<br/>token and resource telemetry<br/>per request, at the gateway<br/>owner: platform"]
    A["Attribute<br/>use case, tenant, task class, team<br/>asserted, never inferred<br/>owner: platform"]
    B["Budget<br/>unit-cost target and token<br/>budget per use case<br/>owner: business and engineering"]
    O["Optimise<br/>tiering, routing, caching,<br/>right-sizing, context pruning<br/>owner: engineering team"]
    E["Enforce<br/>soft and hard caps, cost gates<br/>in CI, anomaly alerts<br/>owner: automated"]

    M --> A --> B --> O --> E --> M
    E -.->|"weekly, 15 minutes,<br/>cost beside quality"| R["Engineering review"]
    B -.->|"quarterly, with unit<br/>cost and ROI per use case"| X["Executive committee and<br/>governance board"]
    R -.-> O
```

My loop failed at **Attribute** first, and I have since seen it fail there more often than anywhere
else. Without clean tagging, every number downstream is an estimate, and estimates do not change
behaviour. Tagging standards are enforced by policy-as-code in Terraform plans and by the gateway
asserting a use case ID on every model call — see [cost governance](cost-governance-model.md) and
[the Kubernetes runtime](../05-AIPlatformEngineering/platform-on-kubernetes.md).

## Where the 40% actually came from

Rough proportions, so the number is useful rather than impressive. The order matters more than the
precision, and the order is what I would hand to someone starting this work tomorrow.

| Lever                               | Share of the saving   | Why it was available                                                                              |
| ----------------------------------- | --------------------- | ------------------------------------------------------------------------------------------------- |
| Model tiering and routing           | Largest               | Everything was going to the most capable model because that was the easy default                  |
| Prompt and context optimisation     | Large                 | Retrieval `k` tuned for recall with no cost term; no caching of stable prefixes; no output limits |
| GPU right-sizing and scheduling     | Moderate              | Reserved capacity sized for peak, running at low average utilisation                              |
| Caching                             | Moderate              | High query repetition in assistant traffic, entirely unexploited                                  |
| Token budgets and waste elimination | Smaller but immediate | Retry storms, abandoned sessions still generating, dev traffic on production tiers                |
| Commitment and purchase strategy    | Smaller               | On-demand pricing for a predictable baseline                                                      |

Two things to take from that table. **The two largest levers are design choices, not procurement
choices** — they cost engineering time, not negotiation. And **the cheapest saving available to most
organisations is the one at the bottom of the list by size and the top by effort**: turning off
waste. Dev traffic on production model tiers, retries that nobody capped, sessions generating tokens
after the user left. I found those first, in about a week, and the credibility that bought me is
what made the harder levers approvable.

> 🖼 **Figure 1 — Where the 40% came from, lever by lever.** _(image to generate)_
>
> - **Type:** diagram (chart mock)
> - **Shows:** that the AI run-rate reduction came mostly from design decisions, not from
>   procurement.
> - **Contains:** a horizontal waterfall chart, left to right, marked illustrative; an opening bar
>   labelled "AI platform run-rate, baseline"; then six descending step bars in this order and
>   roughly this relative size — model tiering and routing (largest), prompt and context
>   optimisation (large), GPU right-sizing and scheduling (moderate), caching (moderate), token
>   budgets and waste elimination (small), commitment and purchase strategy (small); a closing bar
>   labelled "run-rate after, −40%, roughly $400K annually"; each step annotated with a one-line
>   reason beneath it (for example "mechanical traffic was on the frontier tier"); the first two
>   steps bracketed with a label reading "design choices, paid for in engineering time"; the last
>   step bracketed with "procurement, deliberately last"; a persistent footer reading "98% quality
>   SLA held throughout".
> - **Style:** clean enterprise chart mock, flat vector, muted blue and grey tones with one accent
>   colour for the two design levers, legible at 1600px wide, light background, no vendor logos,
>   proportions illustrative and labelled as such.
> - **File:** `images/finops-40-percent-waterfall.png`
> - **Size:** 1600×900

_(The `🖼` block above is a placeholder, not an image. When the image exists it is replaced with_
`<p align="center"><img src="images/finops-40-percent-waterfall.png" alt="Where the 40% came from" width="900"></p>`_.)_

## The data platform FinOps track

AI FinOps gets the attention, but the data platform is usually the larger bill and the one with more
accumulated waste. The accountability I own spans compute, storage and orchestration:

- **Compute** — cluster policies, autoscaling and auto-termination on Databricks, warehouse sizing
  and auto-suspend on Snowflake, serverless where the workload is spiky, query optimisation where it
  is not.
- **Storage** — lifecycle tiering, file sizing and compaction, Z-ordering and liquid clustering,
  retention policies that someone actually owns.
- **Orchestration** — job concurrency, scheduling away from peak, and killing the pipelines that run
  nightly for a dashboard nobody opens.

I set the targets for that work and sequenced it. It cut **infrastructure cost 30% while data volume
grew 3x**, which is the number I prefer to quote because absolute cost reduction during flat growth
is easy and cost reduction during 3x growth is not. Detail is in
[`infrastructure-cost-optimization.md`](infrastructure-cost-optimization.md).

## Three positions I hold

**Quality is a constraint, not a variable.** Every routing and optimisation decision has to pass the
evaluation gate for its task class. If it does not pass, the saving does not count. A cheaper system
that is wrong more often has not saved anything; it has moved the cost to the clinician reviewing
the output and to the organisation's trust in the platform. This is the discipline that makes
aggressive cost work safe, and it is covered in
[token budgeting and model tiering](token-budgeting-and-model-tiering.md).

**Central FinOps teams do not reduce cost. Visible numbers do.** I know because I built the central
policing version first and it failed inside a quarter. A team policing spend becomes an adversary to
route around. The same team publishing each engineering team's unit cost weekly, and letting the
team own the fix, changes behaviour. Engineers are competitive about numbers they can see and
influence.

**Unit cost is the only number worth arguing about.** This is the position I hold most firmly and
the one I had to learn by reporting the wrong number for two quarters. "AI spend is up 30%" is not a
problem if volume doubled and unit cost fell. "AI spend is flat" is not success if unit cost rose
and volume fell. Absolute spend is the wrong metric for a growing platform, and reporting it is how
good programmes get cut.

## Where this connects

- [AI Platform Engineering](../05-AIPlatformEngineering/README.md) — the platform whose economics
  these pages govern.
- [Observability and monitoring](../05-AIPlatformEngineering/observability-and-monitoring.md) — the
  token telemetry that every number here is built on.
- [Responsible AI](../00-Overview/ResponsibleAI.md) — the evaluation gates that keep cost
  optimisation from quietly degrading quality.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. My own perspectives and independent work, not those of any employer or client._
