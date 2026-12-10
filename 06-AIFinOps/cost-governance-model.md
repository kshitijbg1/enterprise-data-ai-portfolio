# FinOps Fails as a Policing Function and Works as an Engineering Habit

**A central team that reviews spend and asks teams to explain it becomes an obstacle to route
around. The same team publishing each team's unit cost every week, and letting the team own the fix,
changes behaviour within a month.**

**Challenge** — A central FinOps function that reviews spend and asks teams to justify it becomes an
obstacle people route around while spend keeps rising.

**Industry problem** — The team that holds the cost data has no authority to change the system, and
the teams that can change it never see the data, so a policing function slows delivery while spend
keeps climbing.

**Approach** — Make the central function own measurement, standards and tooling, and give each
engineering team its own weekly numbers and a unit-cost target it is accountable for.

**Standard pattern** — FinOps showback→chargeback: visible per-team unit economics owned by the team
that can move them.

**Outcome** — AI platform run-rate cost down 40%, roughly $400K annually, and infrastructure cost
down 30% while absorbing 3x data volume growth (career outcome).

The policing version came first. A central cost review, a spend policy, and an approval step in front
of new capacity requests. It failed inside a quarter, and it failed the
way it always does: the central team held the data and no authority to change the
system, the engineering teams held the authority and never saw the data, and spend kept rising while
everyone was technically following the process. The review turned into a meeting people prepared for
rather than a number anyone acted on.

So it was inverted. The central function owns the measurement, the standards and the tooling.
Engineering teams own their numbers, see them weekly, and are accountable for a unit-cost target
they agreed to. Removing the approval step for routine spend — the least comfortable part — made
cost fall faster afterwards. The central team's job is to make the numbers
trustworthy and visible, not to approve spend.

This operating model is owned end to end. The tag schema and the policy-as-code that enforces
it, the cost gate that runs inside the evaluation gate in CI, and the review where
commitments are approved all sit in role, alongside the weekly report to engineering, the monthly
reconciliation with finance, and the quarterly portfolio view. Across a 40-person organisation, four
direct-report leads and a $12M annual budget, the only cost number held centrally is the portfolio
total. Every other number on this page belongs to the team that can move it.

The result, in practice: **AI platform run-rate cost down 40%, roughly $400K annually**, and
**infrastructure cost down 30% while absorbing 3x data volume growth**, with cost accountability
across compute, storage and orchestration held in the engineering org rather than in a central
review board.

> **Provenance.** These are career outcomes from platform and FinOps work. The cadences,
> thresholds and tag schemas below are illustrative reference material.

## Showback before chargeback

Both have a place, and the order matters. Opening with chargeback once was the wrong order, and it
cost two months of arguing about allocation methodology with people who had no disagreement about
the cost.

|                     | Showback                                         | Chargeback                                          |
| ------------------- | ------------------------------------------------ | --------------------------------------------------- |
| What it is          | Teams see their cost; budgets stay central       | Cost moves to the team's or business unit's budget  |
| Behaviour it drives | Awareness, engineering optimisation              | Prioritisation, demand management, hard trade-offs  |
| What it requires    | Clean tagging and a trusted allocation method    | All of that, plus financial agreement on the method |
| Failure mode        | Teams look and do nothing, if no target attached | Teams dispute the method instead of reducing cost   |
| When to use it      | Always. Start here                               | Once the numbers survive scrutiny for two quarters  |

**Start with showback and do not rush past it.** Showback with a unit-cost target and weekly
visibility got most of the behaviour change. Chargeback arguments are about allocation methodology,
and you cannot win them until the allocation has been visible and uncontested for a while.

**Move to chargeback when demand needs managing, not when cost needs cutting.** Chargeback's real
value is making a business owner decide whether a capability is worth its cost. That is a
prioritisation tool. For engineering efficiency, showback plus a target is enough and causes less
friction.

**Chargeback with no lever is just resentment.** If a team is charged for cost they cannot
influence, you have created an adversary. Charge on drivers the team controls — request volume,
context size, cluster configuration — as set out in [unit economics](unit-economics.md).

> **Pattern — Showback → chargeback:** Start with visible per-team cost against a unit-cost target;
> move cost onto the team's budget only once the allocation has stood uncontested for two quarters.

## Tagging and allocation standards

Everything in FinOps rests on this, and it is the thing most organisations do badly. This is the
schema used here. The `managed-by` and `expires` tags are in it because of orphaned resources whose
ownership had to be established by hand, one at a time, before anyone would allow a deletion.

### The minimum tag schema

| Tag                   | Purpose                                                             | Enforcement                                       |
| --------------------- | ------------------------------------------------------------------- | ------------------------------------------------- |
| `use-case-id`         | The unit of cost reporting                                          | Required. Policy-as-code blocks deploy without it |
| `owner-team`          | Who gets the weekly report                                          | Required, validated against the team registry     |
| `environment`         | dev / test / stage / prod. Separates real cost from experiment cost | Required, enumerated values only                  |
| `cost-center`         | The finance mapping for showback and chargeback                     | Required, validated against the finance system    |
| `data-classification` | PHI / PII / internal / public. Not cost, but it rides along         | Required in a regulated estate                    |
| `tenant-id`           | Which account the cost serves, where relevant                       | Required on multi-tenant resources                |
| `managed-by`          | The IaC module or pipeline that created it                          | Required. Finds orphans                           |
| `expires`             | For temporary resources                                             | Required in non-prod. Automated cleanup reads it  |

### Enforcement, because standards without enforcement are documentation

- **Policy-as-code in the Terraform plan.** A plan that creates an untagged resource fails before
  apply. The check moved from a post-deploy report to the plan stage after the report
  grew faster than anyone could clear it. This is the control that matters, because it is the only
  one that works before the cost exists.
- **The gateway asserts `use-case-id` on every model call.** Resource tags cannot attribute a model
  call on shared infrastructure. The request-level assertion is what makes per-use-case AI cost real
  rather than estimated.
- **Daily untagged-resource report with an owner and an escalation path.** Untagged resources are
  quarantined after a grace period in non-production.
- **Cluster and warehouse policies carry mandatory tags.** Covered in
  [infrastructure cost optimization](infrastructure-cost-optimization.md).

### What breaks without it

Specific failures observed, each of which cost more to fix retroactively than tagging would have
cost upfront:

- **Shared resources become unallocable.** A Kubernetes cluster serving eight use cases with no
  request-level attribution produces one bill and eight teams who each believe it is mostly someone
  else's.
- **Dev cost hides inside production cost.** Without an `environment` tag you cannot see that a
  material share of spend is experimentation. That was one of the fastest savings available and it
  was invisible until tagging landed.
- **Orphans accumulate permanently.** A resource with no `owner-team` and no `managed-by` will never
  be deleted, because nobody can establish that deleting it is safe.
- **The report loses credibility and then nobody reads it.** One team successfully disputing their
  allocation on tagging grounds is enough to discredit the whole report. Clean tagging is what makes
  the numbers arguable in the right way — about the engineering, not about the method.

Retroactive tagging is painful and partial. Tag from day one, enforce in the plan stage, and treat a
tagging gap as a defect.

## Budget ownership and accountability

One named owner per budget. Not a committee, not a function. Every row in this table was assigned by
name, and the row that could not be delegated is the last one.

| Budget                            | Owner                                                                  | Accountable for                                         |
| --------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------- |
| Use case unit-cost target         | The engineering team that owns the use case                            | Unit cost and the quality SLA together                  |
| Use case total spend              | The business owner who funded it                                       | Volume, and whether the capability is worth its cost    |
| Shared platform cost              | The platform engineering lead                                          | Platform efficiency and the allocation method           |
| GPU warm floor and headroom       | The platform engineering lead, with the use cases that create the peak | The availability-versus-cost trade-off, made explicitly |
| Data platform compute and storage | The data domain owners, per data product                               | Cost per 1,000 runs, cost per TB                        |
| Commitments and reservations      | The FinOps function, with platform sign-off                            | Commitment coverage and utilisation                     |
| Enterprise AI portfolio total     | The portfolio owner, in role                                           | Portfolio-level efficiency and the investment case      |

Three principles.

**The team that can change the cost owns the number.** Unit cost belongs to engineering because
engineering changes retrieval `k`, routing rules, cluster sizes and cache configuration. Total spend
belongs to the business owner because volume is a business decision.

**Cost and quality are owned together, by the same person.** Splitting them produces a cost owner
who degrades quality and a quality owner who ignores cost. The weekly report has both columns for
this reason.

**There is no central approval step for routine spend.** Approval gates slow delivery and do not
reduce cost; visible numbers with an owner do. Approval is reserved for commitments and for new
capacity classes.

## The review cadence

This is the cadence run here, with the owner on every tier. The arrow that carries the weight is the
first one.

```mermaid
flowchart TB
    W["Weekly, 15 minutes<br/>unit cost, trend, quality, top movers<br/>owner: the use-case engineering team"]
    M["Monthly<br/>reconcile telemetry to the bill, allocation<br/>disputes, commitment coverage<br/>owner: platform and FinOps"]
    Q["Quarterly<br/>unit cost and ROI per use case,<br/>portfolio decisions, forecast reset<br/>owner: portfolio lead, with the business owners"]
    A["Annual<br/>commitment strategy and the architecture<br/>decisions that change the cost structure<br/>owner: portfolio lead, with platform sign-off"]

    W --> M --> Q --> A
    W -.->|"anomaly or breach"| ESC["Same-day escalation<br/>to the owning team,<br/>not to the FinOps function"]
    Q -.->|"retire, invest,<br/>or re-scope"| PORT["Portfolio decision<br/>executive committee and<br/>client governance board"]
```

**Weekly, to the engineering team, is the one that matters.** Fifteen minutes, automated report,
unit cost and quality side by side, top three movers with the change that caused them. This is where
behaviour changes, and everything else on this page is infrastructure for it. If you take
one thing from this page, take this.

<!--
> 🖼 **Figure 1 — Showback, then chargeback.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** how cost flows from metered telemetry to the team that can change it, and what
>   changes when chargeback is switched on.
> - **Contains:** a left-to-right flow in four lanes; lane 1 "Measure" with gateway token telemetry,
>   cloud billing and cluster telemetry feeding a single tagged cost store, with a small callout
>   "use-case-id asserted at the request, not inferred from a tag"; lane 2 "Attribute" showing the
>   cost store splitting into three visible lines per use case — direct, allocated platform, human
>   in the loop; lane 3 "Showback" showing the weekly report arriving at an engineering team box
>   that holds a unit-cost target and a quality SLA together, with a feedback arrow back to the
>   platform labelled "the team owns the fix"; lane 4 "Chargeback" drawn in a lighter tint and gated
>   by a toggle labelled "switch on only after two quarters of uncontested allocation", carrying
>   cost into a business-owner budget box whose decision options read "fund more, re-scope, retire";
>   a footer band reading "the central function owns measurement and standards, never approval".
> - **Style:** clean enterprise architecture diagram, flat vector, muted blue and grey tones with
>   one accent for the chargeback lane, legible at 1600px wide, light background, no vendor logos.
> - **File:** `images/showback-to-chargeback-flow.png`
> - **Size:** 1600×900
-->

**Monthly, platform and FinOps.** Reconcile metered telemetry to the actual bill. Review allocation
disputes. Review the optimisation backlog and what it returned. Check commitment coverage and
utilisation. Review the untagged-resource trend.

**Quarterly, business and executive.** Unit cost and ROI per use case, portfolio decisions, forecast
reset. This is where a use case gets more investment or gets retired, in a review chaired directly. Quarterly
reporting to an executive committee and a client governance board covers AI portfolio performance, risk
posture and investment decisions. The unit-cost view is the backbone of that report, and building it
is what turned that half of the meeting from a defence of the bill into an investment conversation.

**Annual.** Commitment strategy and the architecture decisions that change the cost structure rather
than optimising within it.

## Cost gates in CI

Cost regressions should be caught the same way quality regressions are: before merge.

This gate runs inside the evaluation gate rather than as a pipeline of its own, because
a cost change and a quality change are usually the same change and reviewing them separately
produced two decisions where there should have been one. It estimates the unit-cost impact of a
change and fails the build if projected unit cost regresses beyond a threshold, as part of the
evaluation gate described in
[LLMOps and ModelOps](../05-AIPlatformEngineering/llmops-and-modelops.md).

> **Pattern — Cost gates in CI:** Projected unit cost runs inside the evaluation gate and fails the
> build on a regression beyond threshold, so a cost change and a quality change are one reviewed
> decision.

```yaml
# Illustrative. Runs inside the evaluation gate.
- name: Project unit cost for the candidate bundle
  run: |
    python -m platform.cost project \
      --bundle build/bundle.json \
      --traffic-profile profiles/prior-auth-30d.json \
      --out build/cost-projection.json

- name: Enforce unit-cost budget
  run: |
    python -m platform.cost assert \
      --projection build/cost-projection.json \
      --max-unit-cost-usd 0.55 \
      --max-regression-vs-baseline-pct 10 \
      --baseline registry://prior-auth/Production

- name: Flag infrastructure cost deltas in the plan
  run: |
    terraform show -json tfplan | python -m platform.cost iac-delta \
      --warn-pct 10 --fail-pct 25 --comment-on-pr
```

What makes this work in practice:

- **Project against a real traffic profile**, not against a synthetic one. A 30-day replay of actual
  request distribution, so the projection reflects the tier mix and context sizes you really serve.
- **Gate on unit cost, not total cost.** Total cost rises with volume and a gate on it fails on
  success.
- **Warn generously, fail narrowly.** A 10% warning comment on the pull request educates. A 25% hard
  failure stops the genuinely bad change. The fail threshold was tighter at first, and
  engineers learned to route around it — a lesson about gate design worth more than the savings.
  Failing on small regressions trains people to bypass the gate.
- **Report cost and quality deltas in the same pull request comment.** The reviewer sees the
  trade-off in one place. "Unit cost +18%, groundedness +3 points" is a decision someone can make.
- **An exception path with a named approver and an expiry.** Sometimes the cost increase is correct.
  Make saying so easy and recorded.

## Forecasting and commitment strategy

**Forecast from unit cost and volume, never from trailing spend.** Trailing spend extrapolation is
wrong in both directions: it misses volume growth and it misses optimisation. The model is simple
and it is defensible:

```
Forecast = Σ over use cases of
             ( projected volume × current unit cost × expected unit-cost trajectory )
           + fixed platform cost
           + planned new use cases at their pilot unit cost
```

The useful part is that each term has an owner who can be asked about it. Volume is a business
projection. Unit cost trajectory is an engineering commitment. Fixed platform cost is a platform
decision. A single extrapolated number has nobody to ask.

**Commitment strategy, in the order to apply it:**

1. **Optimise first, then commit.** Committing to an unoptimised baseline locks in the waste for one
   to three years. This is the most expensive FinOps mistake around, nearly always made with
   good intentions.
2. **Commit to the floor, not to the forecast.** Cover the portion of the baseline you are confident
   will persist even if a use case is retired. Burst on demand. Under-committing costs you a
   discount; over-committing costs you cash.
3. **Target around 70-80% commitment coverage of the stable baseline.** The remainder stays
   flexible. Review coverage and utilisation monthly, because a retired use case can strand a
   commitment.
4. **Keep commitments out of fast-moving categories.** Model pricing and capability at a price point
   move quickly. Long commitments on specific accelerator classes or model capacity carry real
   obsolescence risk. Commit on general compute and storage, be cautious on AI-specific capacity.
5. **Track commitment utilisation as a metric with an owner.** An unused commitment is a cost with
   no corresponding value and it is invisible unless someone reports it.

## Anomaly detection and alerting

Cost anomalies need the same alert discipline as quality ones, for the same reason: a noisy cost
alert gets muted and then the real one is missed.

| Signal                                    | Detection approach                               | Response                                                       |
| ----------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------- |
| Daily spend above the forecast band       | Statistical, versus a trailing seasonal baseline | Alert the owning team, same day                                |
| Unit cost step change with flat volume    | Relative, correlated with deploy events          | Page if above threshold. Usually a release                     |
| Prompt cache hit rate drop                | Trailing baseline                                | Alert. Almost always a prompt change that broke prefix caching |
| Tier mix shift toward expensive tiers     | Trailing baseline on the routing distribution    | Alert. Either input drift or a routing change                  |
| Token-per-request step change             | Trailing baseline                                | Alert. Usually a retrieval `k` or context change               |
| New untagged resource                     | Binary                                           | Daily report, quarantine in non-prod after grace period        |
| Orphaned resource — no `managed-by`       | Inventory reconciliation against IaC state       | Weekly report to the owning team                               |
| Commitment utilisation below target       | Threshold                                        | Monthly review                                                 |
| Idle GPU or cluster above threshold hours | Threshold on utilisation telemetry               | Alert the platform team                                        |
| Non-prod spend above its share of budget  | Threshold                                        | Alert. Hard caps on non-prod are uncontroversial               |

Alert design rules that carried over directly from
[observability and monitoring](../05-AIPlatformEngineering/observability-and-monitoring.md):

- **Alert the team that can fix it, not the FinOps function.** FinOps gets the summary; the owning
  engineering team gets the alert.
- **Correlate with deploy events.** Most cost step changes are releases. An alert that names the
  release is actionable; one that names a dollar figure is not.
- **Set thresholds from observed variance after a month of observation.** Day-one thresholds are
  wrong and the false positives cost you the attention you will need later.
- **Delete alerts nobody acts on.** Reviewed monthly, same as quality alerts.

## The executive reporting view

One page, quarterly. What executives need, and nothing else.

| Section                   | Content                                                                  | Why it is there                                                          |
| ------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| Portfolio unit cost trend | Weighted average unit cost across production use cases, 4-quarter trend  | The single best indicator of platform health                             |
| Spend versus volume       | Both lines on one chart                                                  | Shows that rising spend with falling unit cost is success, not a problem |
| Top use cases by return   | Unit cost, unit value, ratio, quality status                             | Where to invest more                                                     |
| Use cases below the bar   | Unit cost, unit value, trend, recommendation                             | Where to re-scope or retire. Naming these is what buys credibility       |
| Realised savings          | What was delivered, by lever, against the commitment made last quarter   | Accountability for the FinOps function itself                            |
| Forecast                  | Next two quarters, with the volume and unit-cost assumptions stated      | Lets the assumptions be challenged rather than the number                |
| Risks                     | Commitment exposure, concentration on a single provider, pricing changes | What could move the forecast                                             |

This page is written every quarter rather than delegated, because the questions that come
back are the ones that set the next quarter's priorities. Two things made it land with executives:

**Always show spend and volume together.** The first question is always "why is spend up". A chart
where spend is up 18% and unit cost is down 27% answers it before it is asked, and it reframes the
whole conversation from control to efficiency.

**Name the use cases that are not working.** Reporting only the wins makes everything you report
suspect. Bringing a recommendation to retire a sponsored use case is what made the
recommendations to invest in others credible, and it cost less than protecting it would have.

<!--
> 🖼 **Figure 2 — The quarterly one-page executive view.** _(image to generate)_
>
> - **Type:** dashboard mock
> - **Shows:** what an executive committee actually needs to make a portfolio decision about AI
>   spend.
> - **Contains:** a single page in a 2x3 grid, headed "AI portfolio — quarterly review (illustrative
>   synthetic data)"; tile 1, portfolio weighted-average unit cost as a four-quarter declining line;
>   tile 2, spend and volume as two lines on one chart with a caption reading "spend up, unit cost
>   down"; tile 3, "Top use cases by return" as a small table with unit cost, unit value, ratio and
>   a quality status chip; tile 4, "Below the bar" as a two-row table with a recommendation column
>   reading "re-scope" and "retire"; tile 5, "Realised savings by lever" as a short horizontal bar
>   chart against the commitment made last quarter; tile 6, "Forecast and risks" as a two-quarter
>   forecast band with the volume and unit-cost assumptions written out as bullets beneath it, plus
>   a risks line naming commitment exposure and provider concentration.
> - **Style:** clean executive one-pager mock, flat vector, muted blue and grey tones with one amber
>   accent for the below-the-bar tile, legible at 1600px wide, light background, no vendor logos,
>   every figure visibly synthetic.
> - **File:** `images/quarterly-executive-finops-view.png`
> - **Size:** 1600×900
-->

## Lessons learned

**Weekly, to the engineering team, is the whole programme.** Everything else on this page is
infrastructure for that one report. Monthly is too slow to connect a change to its cost, and a
report that goes only to finance changes nothing.

**Tag from day one or pay for it twice.** Retroactive attribution is partial, disputed, and takes
longer than doing it right would have.

**Optimise before you commit.** Worth repeating because it is the most expensive mistake available.

**FinOps is a measurement function, not an approval function.** Built as an approval function
first, it cost a quarter. The moment it starts approving spend it becomes an obstacle, teams
work around it, and you lose the data that was the whole point. Own the numbers, publish them, and
let engineering own the fix.

**Put quality next to cost in every report.** It is the control that keeps cost optimisation from
quietly damaging the platform, and it is why the 40% reduction held alongside the 98% quality SLA
rather than at its expense.

## Where this connects

- [Unit economics](unit-economics.md) — the report this operating model produces.
- [Token budgeting and model tiering](token-budgeting-and-model-tiering.md) — the model-side levers.
- [Infrastructure cost optimization](infrastructure-cost-optimization.md) — the capacity-side
  levers.
- [LLMOps and ModelOps](../05-AIPlatformEngineering/llmops-and-modelops.md) — where the cost gate
  runs.
- [Responsible AI](../00-Overview/ResponsibleAI.md) — the risk tiering that puts some use cases out
  of reach of cost optimisation.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
