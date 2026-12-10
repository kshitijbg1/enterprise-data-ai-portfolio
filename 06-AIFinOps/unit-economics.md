# Stop Reporting What AI Costs Per Month. Report What It Costs Per Decision.

**"Our AI platform costs $85K a month" starts an argument nobody can win. "Prior authorization
review costs $0.38 per request and saves 47 minutes of nurse time" ends it.**

**Challenge** — Reporting AI spend per month starts an argument nobody can win, because the total
mixes unrelated use cases, rises with volume, and has no denominator to compare against value.

**Industry problem** — A monthly AI total gives an executive only two moves, approve it or cut it,
and what gets cut is the capability whose value is least visible rather than the one that is
genuinely expensive.

**Approach** — Pick a unit of value for every use case, build the fully loaded cost to produce
one unit, and report it weekly beside quality.

**Standard pattern** — FinOps unit economics: cost per unit of value, fully loaded and reported
beside quality.

**Outcome** — Per-use-case unit-cost reporting was one of the four levers behind AI platform
run-rate cost down 40%, roughly $400K annually (career outcome).

Monthly spend was reported for two quarters before the reason it kept losing arguments became clear. Monthly
spend mixes use cases that have nothing in common, so no single team can act on it. It rises with
volume, so success looks like a problem. And it has no denominator, so it cannot be compared to the
value produced. A monthly AI total gives an executive exactly two options: approve it or cut it. That
choice got made, and what got cut was not the expensive capability. It was the one
whose value was least visible.

So the unit changed. A unit of value for every use case, the fully loaded cost to
produce one unit, set next to the value of that unit. That reframe is the single change that
moved the executive conversation off "AI is expensive" and onto a return question: what does this
capability give back per dollar it consumes, and should it be funded more. Every conversation after
that was about a specific number a specific team could move, and the use cases that were not worth
their cost became visible without endangering the ones that were.

> **Pattern — FinOps unit economics:** Cost is reported per unit of value — per authorization
> reviewed, per chart abstracted — fully loaded and beside quality, so a growing platform is judged
> on return rather than on absolute spend.

The unit-cost model for an enterprise AI portfolio is owned work. The units were defined with the business
owners, the allocation method designed, the first version of the weekly report written as a
scheduled job over gateway telemetry, and the portfolio view taken to an executive committee and a
client governance board every quarter. FinOps cost accountability across compute, storage and
orchestration sits with this role, against a $12M annual budget, so when a number in this report is wrong,
it is an owned number.

The result, in practice: **per-use-case unit-cost reporting** was one of the four levers behind
**AI platform run-rate cost down 40%, roughly $400K annually**. Its contribution was not direct
savings — it was making the other three levers targetable, and making the case for the use cases
that deserved more investment.

> **Provenance.** The outcome above is a career outcome. Every dollar figure in the worked example
> below is **illustrative** and does not represent client financials.

## Defining the unit of value

The unit has to be something the business already counts. If you have to invent a metric to measure
your AI system, you have picked the wrong unit, and the business will not accept the number. The
right-hand column below is not hypothetical. Cost per API call was the first thing reported, and nobody
in utilization management could do anything with it.

| Use case                             | Unit of value                                                  | Not this                 |
| ------------------------------------ | -------------------------------------------------------------- | ------------------------ |
| Prior authorization review           | Cost per authorization request reviewed                        | Cost per API call        |
| Fraud, waste and abuse screening     | Cost per claim screened, and cost per dollar recovered         | Cost per model inference |
| Chart abstraction for HEDIS          | Cost per chart abstracted                                      | Cost per page processed  |
| Risk adjustment coding support       | Cost per chart reviewed, and cost per validated HCC identified | Cost per token           |
| Enterprise AI assistant              | Cost per conversation, and cost per ticket deflected           | Cost per user per month  |
| Utilization management summarisation | Cost per case summarised                                       | Cost per GPU hour        |
| Data pipelines                       | Cost per 1,000 pipeline runs, and cost per TB processed        | Cost per cluster         |
| Self-service analytics               | Cost per active user per month, and cost per 1,000 queries     | Warehouse spend          |

Three settled rules, two of them learned after getting it wrong.

**Pick the unit the business budgets in.** Utilization management already tracks cases per month.
Quality already tracks charts abstracted. Use their denominator and the number lands immediately in
a conversation they are already having.

**Report two units when the first can be gamed.** Cost per claim screened falls if you screen more
claims badly. Cost per dollar recovered does not. Pair a volume unit with a value unit and the
incentive is honest.

**Measure the unit end to end, including the human.** A system that halves its own cost by
escalating 40% more cases to a nurse has increased the true cost per decision. If the human step is
in the workflow, it is in the unit cost. This is the number that stops bad optimisation.

## What goes into the cost

Fully loaded or it is not credible, a lesson learned the direct way. An early version of the report
showed inference cost only, a finance partner asked where the GPU warm floor and the reviewer time
were, and the next quarter went to earning back credibility that should not have been spent. Partial numbers
get discovered in the first serious review, and after that nothing you report is trusted.

This is the settled cost stack. Every line is in the number, including the two that teams
prefer to leave out.

```mermaid
flowchart LR
    D["Direct, per request<br/>tokens, embeddings,<br/>rerank, guardrail calls"] --> U
    P["Attributed platform<br/>GPU warm floor, gateway,<br/>index, observability"] --> U
    DA["Attributed data<br/>pipelines, storage,<br/>embedding refresh"] --> U
    H["Human in the loop<br/>reviewer minutes at<br/>a loaded rate"] --> U
    B["Amortised build<br/>engineering and SME,<br/>over 24 months"] --> U
    U["Fully loaded cost"] --> UC["Divided by units<br/>of value"]
    UC --> R["Unit cost<br/>reported weekly,<br/>beside quality"]
```

**Direct, per-request cost.** Input tokens, output tokens, cached tokens, retrieved context tokens,
embedding calls, reranker calls, tool and function calls, guardrail model calls. All of it available
from the gateway telemetry described in
[observability and monitoring](../05-AIPlatformEngineering/observability-and-monitoring.md). The
guardrail and reranker calls are the ones teams forget, and on a high-volume cheap-tier use case
they can be a material share.

**Attributed platform cost.** GPU capacity including the warm floor, Kubernetes nodes for
orchestration and retrieval, the gateway, vector and graph index storage and compute, observability
and logging, the evaluation harness, and the platform engineering team.

**Attributed data cost.** The pipelines that build and refresh the corpus, lakehouse storage,
embedding regeneration on corpus refresh, and the data quality controls that keep the grounding
trustworthy.

**Human-in-the-loop cost.** Reviewer time at a loaded rate. For clinician review this usually
dominates everything else, which is exactly why it must be in the number.

**Amortised build cost.** Engineering and SME effort to build and validate the use case, spread over
a defined period — 24 months here. It stops a cheap-to-run use case that took a year to build from
looking free.

## Attributing shared platform cost fairly

This is where unit economics usually dies. The shared platform is a real cost, the allocation method
is always arguable, and a bad method gets the whole report dismissed. The first method here was
arguable: allocating the platform engineering cost by activity tracking took more effort to maintain
than the allocation ever redirected, and it was dropped after a quarter.

The rule that replaced it, and the one that survived scrutiny: **allocate each cost pool by the
driver that the use case actually controls.**

| Cost pool                                 | Allocation driver                                                | Why                                                         |
| ----------------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------------------- |
| Model inference on hosted providers       | Direct, metered                                                  | No allocation needed. It is measured per request            |
| Self-hosted GPU serving                   | GPU-seconds consumed                                             | Directly attributable from serving telemetry                |
| GPU warm floor and headroom               | Share of peak concurrent demand                                  | The use cases that create the peak are why the floor exists |
| Gateway, orchestration, retrieval compute | Request count, weighted by context size                          | Request count alone under-charges heavy-context use cases   |
| Vector and graph index                    | Index storage plus refresh compute, per corpus                   | Each use case's corpus is identifiable                      |
| Observability and logging                 | Trace volume                                                     | Proportional to requests and payload size                   |
| Shared data pipelines                     | Consumption share of the data product                            | Aligns with the data-as-a-product model                     |
| Platform engineering team                 | Even split across production use cases, with a new-use-case ramp | Deliberately crude. See below                               |
| Evaluation harness and SME time           | Direct per use case where identifiable, else even split          | Golden-set work is mostly use-case specific                 |

Four principles that hold now, each one a correction to something done first:

**Allocate by what the team can change.** A team charged for something they cannot influence will
ignore the number and the whole report with it. Charging by request count and context size works
because both are engineering decisions.

**Make the shared-cost portion visible and separate.** Show direct cost, allocated platform cost,
and human cost as three lines. Teams accept allocation they can see the basis for. A single blended
number invites a fight about the method.

**Do not over-engineer the platform-team allocation.** An even split is wrong in detail and right in
effect. Elaborate activity-based allocation of a people cost consumes more effort than it redirects,
and it generates arguments that distract from the levers that matter.

**Charge the peak to whoever creates the peak.** The GPU warm floor exists because interactive
assistants need sub-second availability at 9am. Batch workloads should not subsidise it. Getting
this allocation right is what made the warm-floor conversation a quality trade-off owned by one team
rather than a platform overhead nobody questioned.

## Building the per-use-case unit-cost report

This report, of everything on this page, is the artifact that actually changed
behaviour. Five columns, weekly, generated from gateway telemetry rather than from the cloud bill.

| Column            | Definition                                                                       |
| ----------------- | -------------------------------------------------------------------------------- |
| Units this period | The business volume. Requests reviewed, charts abstracted, conversations handled |
| Fully loaded cost | Direct plus allocated platform plus data plus human plus amortised build         |
| **Unit cost**     | Cost divided by units. The number teams act on                                   |
| Trend             | Unit cost versus the trailing 4-week average, and versus the target              |
| Quality           | The use case's eval score and SLA status, next to the cost                       |

The last column was not in the first version, and leaving it out was a mistake. A team hit the
unit-cost target by cutting retrieval `k`, groundedness fell, and the report showed
only the half of that trade it had asked them to optimise. The quality column went in the following
week. Unit cost without quality beside it is an invitation to optimise a system into uselessness.
Side by side, unit cost down 15% with groundedness down 4 points reads as the loss it is, and the
report says so without anyone having to argue it.

<!--
> 🖼 **Figure 1 — The weekly per-use-case unit-cost report.** _(image to generate)_
>
> - **Type:** dashboard mock
> - **Shows:** that cost and quality are read side by side, per use case, by the engineering team
>   that owns both.
> - **Contains:** a header bar reading "Weekly unit-cost report — illustrative synthetic data"; a
>   six-row table, one row per use case (Prior authorization review, FWA screening, HEDIS chart
>   abstraction, Risk adjustment coding support, Enterprise AI assistant, UM summarisation), with
>   five columns in this order — Units this period, Fully loaded cost, Unit cost, Trend (a small
>   sparkline plus a signed percentage against the trailing 4-week average), Quality (eval score
>   with a green or amber status chip); two rows flagged amber, one of them showing unit cost
>   falling and quality falling together; a right-hand panel headed "Top 3 movers" with a cause
>   written next to each (retrieval k 6 to 12; tier mix shift to tier 3; prompt cache hit rate
>   drop); a footer line reading "Owner: the use-case engineering team · generated from gateway
>   telemetry, not the cloud bill".
> - **Style:** clean enterprise dashboard mock, flat vector, muted blue and grey tones with a single
>   amber accent, legible at 1600px wide, light background, no vendor logos, every figure visibly
>   synthetic.
> - **File:** `images/unit-cost-weekly-report-mock.png`
> - **Size:** 1600×900
-->

Mechanics that matter:

- **The gateway asserts a use case ID on every model call.** Not inferred from a resource tag, not
  derived from a subscription. Asserted at the request. Everything else is reconstruction.
- **Costs land on the same calendar as the business volume.** Cloud billing lags; business volume
  does not. Use metered telemetry at list-equivalent rates for the weekly report and reconcile to
  the actual bill monthly. Waiting for the bill makes the report too slow to act on.
- **It goes to the engineering team that owns the use case, not only to finance.** Weekly. This is
  the single most important implementation detail on the page.
- **It is published openly across teams.** This was the least certain decision and it
  turned out to be the one that worked. Visible comparison between peer teams moved unit cost faster
  than any mandate could have.

## A worked example

**All numbers below are illustrative.** They are structured realistically to show the method, and
they are not client financials.

Use case: AI-assisted prior authorization review. Clinical criteria are retrieved and summarised, a
recommendation is produced with citations, and a nurse reviewer makes the decision. Volume in this
illustration: 33,000 requests per month.

### Cost per request reviewed

| Cost line                                                      | Monthly (illustrative) | Per request | Notes                                        |
| -------------------------------------------------------------- | ---------------------- | ----------- | -------------------------------------------- |
| Model inference — tier 2 classification and extraction         | $1,980                 | $0.060      | 88% of requests resolve at tier 2            |
| Model inference — tier 3 escalation                            | $3,560                 | $0.108      | 12% escalate on low confidence               |
| Embedding and reranking                                        | $430                   | $0.013      | Corpus refresh plus query-time rerank        |
| Guardrail calls — PHI redaction, output policy                 | $290                   | $0.009      | Two calls per request                        |
| Allocated GPU serving and warm floor                           | $2,310                 | $0.070      | Share of peak concurrent demand              |
| Allocated gateway, orchestration, retrieval                    | $890                   | $0.027      | Request count weighted by context size       |
| Allocated index storage and refresh                            | $360                   | $0.011      | Clinical criteria corpus                     |
| Allocated observability                                        | $210                   | $0.006      | Trace volume                                 |
| Allocated data pipelines                                       | $1,120                 | $0.034      | Criteria, claims and member context products |
| Allocated platform engineering                                 | $2,600                 | $0.079      | Even split across production use cases       |
| Amortised build — engineering and clinical SME, over 24 months | $3,750                 | $0.114      | $90K build, 24-month amortisation            |
| **Platform subtotal**                                          | **$17,500**            | **$0.531**  |                                              |
| Human review time — 6 min at $78/hr loaded                     | $257,400               | $7.800      | Nurse reviewer, post-AI                      |
| **Fully loaded total**                                         | **$274,900**           | **$8.331**  |                                              |

### The comparison that matters

|                                   | Before (illustrative) | After (illustrative) |
| --------------------------------- | --------------------- | -------------------- |
| Reviewer time per request         | 23 min                | 6 min                |
| Human cost per request            | $29.90                | $7.80                |
| Platform cost per request         | $0.00                 | $0.53                |
| **Fully loaded cost per request** | **$29.90**            | **$8.33**            |
| Turnaround                        | 5 days                | 24 hours             |

**Platform cost per request: $0.53. Human cost avoided per request: $22.10. Ratio: 42:1.**

That ratio is the entire argument. The platform cost is not the point — it is rounding error against
the labour it displaces. And note what the table does _not_ claim: the reviewer is still in the
loop, still making the decision, and the 6 minutes is real. A version of this table that removed the
human entirely would be both dishonest and clinically unacceptable.

### The ROI calculation structure

Use this structure, with your own numbers.

```
Annual gross benefit
  = Volume × (baseline unit cost − post-AI unit cost, excluding platform cost)
  + Annualised value of secondary outcomes
       e.g. turnaround improvement → reduced appeals, improved Stars measure,
            avoided penalty, recovered revenue

Annual platform cost
  = Volume × platform unit cost
  + Annual share of fixed platform cost not volume-driven
  + Annual governance, evaluation and SME maintenance cost

Net annual benefit  = Annual gross benefit − Annual platform cost
Payback period      = Build cost ÷ (Net annual benefit ÷ 12)
ROI                 = Net annual benefit ÷ (Build cost + Annual platform cost)
```

Applied to the illustrative numbers above:

```
Volume:                      396,000 requests/year
Human cost avoided:          396,000 × $22.10         = $8,751,600
Annual platform cost:        396,000 × $0.531         =   $210,276
Governance, eval, SME maintenance (illustrative)      =   $120,000
Net annual benefit                                    = $8,421,324
Build cost                                            =    $90,000
Payback                                               = ~0.13 months
```

A payback that short should make you suspicious, and the suspicion is useful. It tells you the
sensitive variable is not platform cost at all — it is the reviewer-time reduction. Four
sensitivities to state alongside any number like this:

- **Time saved is the whole case.** If reviewer time falls to 14 minutes rather than 6, net benefit
  roughly halves. Measure it from real workflow data, not from a pilot with motivated participants.
- **Quality failures reverse the benefit.** A wrong recommendation that a reviewer accepts creates
  rework, appeals, and clinical risk whose cost exceeds the saving many times over. This is why the
  eval gate is a hard constraint and why quality sits next to cost in the weekly report.
- **Adoption is not 100%.** Reviewers who distrust the output ignore it and you pay platform cost
  for no benefit. Model partial adoption explicitly.
- **Secondary benefits should be claimed conservatively or not at all.** Turnaround from 5 days to
  24 hours plausibly improves member experience, reduces appeals, and helps quality measures. Those
  are left out of the primary ROI and listed as unquantified upside. A business case built on
  soft benefits does not survive its first review.

## How this changes the conversation

Before the unit changed, the quarterly conversation with executives was: _AI is
expensive, how much more do you need, and when does it stop growing?_ It could not be won, because
the answer was a total and the question was about return.

After, it became three different conversations, each with an owner:

**With the business.** "This use case returns 42 dollars of avoided labour cost per dollar of
platform cost. This other one returns 1.4 and the quality trend is flat. Should we invest in the
first and reconsider the second?" That is a portfolio conversation, and it is the right one. It also
produced decisions to _increase_ spend on high-return use cases, which a monthly-total view never
does.

**With engineering.** "Your unit cost rose 22% this week and volume was flat. Retrieval `k` went
from 6 to 12 in Tuesday's release and groundedness improved 1 point. Is that trade worth it?" A
specific, answerable, weekly question that the team can act on. Most of the 40% reduction came out
of these conversations rather than from any central initiative.

**With finance.** "Spend is up 18% quarter over quarter. Volume is up 61% and unit cost is down
27%." That is a healthy platform, and the unit-cost denominator is the only thing that lets you say
so credibly. Without it, growth looks identical to waste.

<!--
> 🖼 **Figure 2 — Spend up, unit cost down.** _(image to generate)_
>
> - **Type:** diagram (chart mock)
> - **Shows:** why absolute spend is the wrong metric for a growing platform, in one picture.
> - **Contains:** a dual-axis chart across eight quarters, titled "Illustrative"; left axis total
>   monthly AI spend drawn as a solid dark rising line; right axis cost per transaction drawn as a
>   solid accent falling line; a third, fainter line for request volume rising most steeply; three
>   annotation callouts anchored on the unit-cost line reading "model tiering and routing", "prompt
>   and context optimisation", "GPU right-sizing"; a caption box in the lower right reading "Spend
>   +18% · volume +61% · unit cost −27% — illustrative".
> - **Style:** clean enterprise chart mock, flat vector, muted blue and grey tones with one accent
>   colour reserved for unit cost, legible at 1600px wide, light background, no vendor logos, axis
>   values visibly synthetic.
> - **File:** `images/unit-cost-vs-spend-trend.png`
> - **Size:** 1600×900
-->

## Where this connects

- [Token budgeting and model tiering](token-budgeting-and-model-tiering.md) — the lever that moves
  unit cost most.
- [Infrastructure cost optimization](infrastructure-cost-optimization.md) — the allocated platform
  cost lines above.
- [Cost governance model](cost-governance-model.md) — how the report gets produced, reviewed and
  enforced.
- [Observability and monitoring](../05-AIPlatformEngineering/observability-and-monitoring.md) — the
  telemetry every number here depends on.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
