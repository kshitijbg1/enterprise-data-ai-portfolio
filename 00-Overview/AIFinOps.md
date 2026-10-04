# AI Cost Is a Design Variable, Not a Bill You Receive

**Almost every expensive AI system I have reviewed was expensive because of decisions made at design
time, not because of what the vendor charged.**

I instituted AI FinOps in my current role and I own the budget it sits inside. I wrote the first
per-use-case unit-cost report myself as a notebook over gateway logs, then had the platform team
turn it into a weekly report every engineering lead receives. I set the token budgets, approved the
tiering and routing policy, and I take the unit-cost numbers to the executive committee quarterly
alongside delivery and risk.

The first version of this conversation went badly for me. Finance saw the cloud bill climbing, asked
what AI cost, and I answered with a monthly total. A monthly total cannot be argued with and cannot
be acted on, and it produces one of two outcomes: a blanket spending cap that kills good use cases
alongside bad ones, or a shrug and a bigger budget. I got the cap.

So I made cost a measured property of each use case, owned by the team that could change it. I
tagged every request to a use case at the gateway and published cost per unit of value instead of
cost per month. I gave each use case a token budget with real caps, matched model capability to task
class instead of routing everything to the most capable model available, and right-sized GPU
capacity to actual utilisation rather than a peak that happened twice a day. Then I put the numbers
in front of engineering teams weekly, where they could act on them.

The result, in practice: **AI platform run-rate cost down 40%, roughly $400K annually**, across AWS
and Azure through token budgeting, model tiering and routing, GPU right-sizing and per-use-case
unit-cost reporting. On the data platform, **infrastructure cost down 30% while absorbing 3x data
volume growth** — the number I prefer to quote, because cutting cost during flat growth is easy and
cutting it during 3x growth is not. None of it reduced capability: the assistant platform held its
**98% quality SLA** through the optimisation.

> **Provenance.** These are career outcomes from platform and FinOps work I led. Worked examples in
> the folder use clearly labelled illustrative numbers, not client financials. See
> [`../docs/data-provenance.md`](../docs/data-provenance.md).

## Where the 40% came from

> 🖼 **Figure 1 — Where the 40% came from.** _(image to generate)_
>
> - **Type:** diagram (waterfall chart)
> - **Shows:** that the two largest cost levers were design decisions, not procurement decisions.
> - **Contains:** a left-to-right waterfall. Opening bar labelled "Baseline run-rate (indexed to
>   100)". Then five descending reduction bars in this order and this relative magnitude — "Model
>   tiering and routing" (largest), "Prompt and context optimisation" (next largest), "GPU
>   right-sizing" (moderate), "Caching" (moderate), "Waste elimination: retry storms, dev traffic on
>   prod tiers, abandoned sessions" (smallest). Closing bar labelled "Run-rate after, -40%". Shade
>   the first two bars in the accent colour and annotate them "design decisions"; shade the
>   remaining three in grey and annotate "operational decisions". Label only the opening bar, the
>   closing bar and the -40% total with numbers; label the five levers by name and relative bar
>   height only, with a footnote "lever order is measured; per-lever split not published".
> - **Style:** clean enterprise chart, flat vector, muted blue and grey tones with one accent
>   colour, legible at 1600px wide, light background, no vendor logos.
> - **File:** `images/finops-40-percent-waterfall.png`
> - **Size:** 1600×900

Model tiering and routing was the largest lever, because I had let everything go to the most capable
model by default. Prompt and context optimisation was next — retrieval `k` tuned for recall with no
cost term, no caching of stable prefixes, no output limits. GPU right-sizing and caching were
moderate. Token budgets and waste elimination were smaller in total but immediate: retry storms, dev
traffic on production tiers, sessions still generating after the user left.

Two things matter in that order. **The two biggest levers are design choices, not procurement
choices** — they cost engineering time, not negotiation. And the cheapest win is the smallest one:
turning off waste takes a week and buys credibility for the harder work.

## Three positions I hold

**Quality is a constraint, not a variable.** Every routing decision has to pass the evaluation gate
for its task class. A cheaper system that is wrong more often has not saved anything; it has moved
the cost to the clinician reviewing the output.

**Central FinOps teams do not cut cost. Visible numbers do.** I set up the policing version first
and it became an adversary to route around. The same people publishing each team's unit cost weekly
changed behaviour almost immediately.

**Unit cost is the only number worth arguing about.** Spend up 30% is not a problem if volume
doubled and unit cost fell. Flat spend is not success if unit cost rose and volume fell.

## What is in this folder

- [Unit economics](../06-AIFinOps/unit-economics.md) — cost per use case instead of cost per month:
  defining the unit of value, attributing shared cost, and the ROI structure.
- [Token budgeting and model tiering](../06-AIFinOps/token-budgeting-and-model-tiering.md) — the
  biggest lever. Budgets with real caps, task classes mapped to tiers, confidence-based routing.
- [Infrastructure cost optimization](../06-AIFinOps/infrastructure-cost-optimization.md) — GPU
  right-sizing, batching, caching, Databricks and Snowflake cost control, egress, orchestration.
- [Cost governance model](../06-AIFinOps/cost-governance-model.md) — showback and chargeback,
  tagging standards, cost gates in CI, forecasting, anomaly detection, the executive view.
- [Folder README](../06-AIFinOps/README.md) — the measure-attribute-budget-optimise-enforce loop and
  where it usually breaks.

---

_Part of [Healthcare Cloud, Data & AI](README.md). Built on synthetic data and public standards. My
own perspectives and independent work, not those of any employer or client._
