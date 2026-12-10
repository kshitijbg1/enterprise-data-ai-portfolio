# Building a Business Case a CFO Will Sign

**The business case is not the slide where you justify the program. It is the instrument that
decides whether the program is worth doing, and the only way you will ever prove it worked. Build it
before you start, or you will be arguing from belief for the next two years.**

**Challenge** — Without a business case built before you start, you argue a program from belief for
years and can never prove it worked.

**Industry problem** — Business cases are built to justify a program after the decision, not to
decide it, and almost none start from a measured baseline, so the outcome can never be proven either
way.

**Approach** — Cost is modelled in five categories, four labelled benefit types are kept separate,
the program is gated on a measured baseline, and payback, ROI and NPV are presented with a
realization curve and three-scenario sensitivity.

**Standard pattern** — A business-case discipline — payback, ROI and NPV over a benefit realization
curve, stress-tested with sensitivity analysis — anchored to a baseline measured before any build.

**Outcome** — The quantified ROI cases written this way backed $6M of won strategic pursuits (career
outcome).

These cases get built, and then lived inside. The role carries a **$12M** annual budget against a
**$25M+** delivery portfolio, with quarterly reporting to an executive committee and a client
governance board on portfolio performance and investment decisions, and **$6M** won across strategic
pursuits whose proposals were backed by quantified ROI cases written here. That means both sides of
the table: the one asking for the money, and the one explaining in quarter six why a promised
benefit has not arrived.

That second experience is what shaped this document. A case made optimistic in the build phase
became a recurring quarterly conversation about a benefit that was never going to appear. These
cases are now written the other way — honest about cost, conservative about benefit, and specific
about how the result will be measured — because that is the version still defensible three years
later.

The single most common failure is not over-claiming. It is **no baseline**. You cannot prove you cut
latency from six hours to thirty minutes unless someone measured the six hours before you touched
anything. Getting caught by this once, early, cost a benefit claim that was true and could not be
evidenced.

> **Provenance.** These are career outcomes used here as anchor examples. AI platform run-rate cost
> down **40% (~$400K/yr)**. **140 hours/month** of manual reconciliation eliminated. FWA recoveries
> lifted to **$4M annually** with false positives down **22%**. Prior authorization turnaround **5
> days → 24 hours** across **400K annual requests**. Infrastructure cost down **30%** while
> absorbing **3x** data volume growth. Any arithmetic in this document that combines or extends
> these figures is labelled **illustrative** and is not a client result.

---

## The cost model

These are the five categories to model, split this way because programs get approved on
three of them and fail on the two that were left out. Migration and change are the two that get left
out.

```mermaid
flowchart LR
  BL[Baseline<br/>measure before you touch anything] --> CM[Cost model<br/>build, run, migrate, change, forgotten]
  BL --> BM[Benefit model<br/>hard, avoidance, revenue, risk]
  CM --> M[Payback, ROI, NPV<br/>with a realization curve]
  BM --> M
  M --> SA[Sensitivity<br/>expected, downside, upside]
  SA --> EX[Executive decision<br/>named assumption owners]
  EX --> PR[Prove it<br/>monthly spend, quarterly benefit]
  PR -.->|re-baseline annually| BL
```

### 1. Build

| Item                                     | Notes                                                                                                                                                              |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Engineering effort                       | Internal person-cost at a loaded rate, not a salary rate. Loaded is typically 1.25–1.4x.                                                                           |
| Architecture and design                  | Including the design review cycle, which is real time                                                                                                              |
| Partner and vendor services              | With a contingency; fixed-price scope changes are where this grows                                                                                                 |
| Software and licences                    | New platform licences, committed-use discounts, their start dates                                                                                                  |
| Non-production environments              | Dev, test, UAT, and a performance environment sized for real volumes                                                                                               |
| Data migration and reconciliation effort | **Habitually under-estimated by half.** See [`modernization-playbook.md`](modernization-playbook.md) — parallel run is a staffed phase, not a background activity. |
| Testing and certification                | Including regulatory measure certification where applicable                                                                                                        |

### 2. Run

| Item                               | Notes                                                                                                          |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Cloud compute and storage          | Modelled at target volume, not today's volume, with the growth curve explicit                                  |
| Platform licences, ongoing         | Databricks, Snowflake, BI, orchestration, observability                                                        |
| Model and inference cost           | For AI workloads: tokens, GPU hours, vector and graph store. Model this per use case or you cannot control it. |
| Support and on-call                | A named team with capacity, not goodwill                                                                       |
| Platform engineering, ongoing      | The platform needs a team after go-live. A platform with no standing team degrades within two quarters.        |
| Governance and compliance run cost | Access reviews, audit evidence, quality monitoring, model risk management                                      |

### 3. Migrate

| Item                             | Notes                                                                   |
| -------------------------------- | ----------------------------------------------------------------------- |
| Parallel run                     | Two platforms running concurrently. Both bills, for 4–8 weeks per wave. |
| Reconciliation effort            | Build the harness, run the cycles, triage the variance register         |
| Legacy support during transition | The legacy team cannot be redeployed until cutover completes            |
| Decommissioning                  | Archive, restore testing, contract exits, early-termination charges     |
| Dual-skill period                | People maintaining the old estate and learning the new one              |

### 4. Change

| Item                        | Notes                                                                                            |
| --------------------------- | ------------------------------------------------------------------------------------------------ |
| Training and enablement     | For the delivery teams and for the end users; these are different programs                       |
| Workflow redesign           | Especially for AI capabilities, where the workflow change _is_ the benefit mechanism             |
| Communications and adoption | Champions, pilots, feedback loops, the shadow-mode phase                                         |
| Productivity dip            | Real, temporary, and worth naming. Assuming it away makes the first quarter look like a failure. |
| Documentation and runbooks  | Someone has to write them, and it is not free                                                    |

### 5. The costs people forget

This list exists because every item on it has been missed at least once.

| Forgotten cost                              | Why it bites                                                                                                   |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Data egress and inter-region transfer**   | Invisible in design, material at volume, and worse in multi-cloud estates                                      |
| **Non-production cloud spend**              | Often 30–40% of production. Teams model production only.                                                       |
| **Observability and logging**               | Log ingestion at scale is a line item, not a rounding error                                                    |
| **The second platform during parallel run** | Budgeted once, paid twice, for months                                                                          |
| **Governance run cost**                     | Access reviews, audit evidence, quality monitoring, stewardship time. Build gets funded; run does not.         |
| **Internal time from the business**         | Steward time, domain SME time, UAT, sign-off. Free on the page, scarce in reality, and the top cause of slips. |
| **Retained legacy that never dies**         | One report nobody will retire keeps a whole platform alive. Budget for it or force the decision.               |
| **Licence true-up and renewal timing**      | Volume growth triggers a tier change you did not model                                                         |
| **Hiring and ramp**                         | Recruitment cost plus a quarter at reduced productivity, especially in a healthcare domain                     |
| **Hypercare**                               | Every launch needs it. Unfunded, it comes out of the next project.                                             |
| **Rework from a changed regulation**        | In healthcare, assume one in-flight regulatory change per year of program                                      |
| **Model version churn**                     | For AI: re-running evaluation suites and re-validating when a provider deprecates a model version              |
| **Exit and portability**                    | What it would cost to leave. Ask it at the start, when you still have negotiating room.                        |

---

## The benefit model

Four benefit types, separated on every case presented, because a CFO treats them very
differently and knowing which is which is most of the credibility battle. Blending them into one
number is the fastest way to lose the room.

| Benefit type       | Definition                                                                                                                              | CFO acceptance                                                             | How to make it credible                                                                                                                                       |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Hard savings**   | Cash that stops leaving. A decommissioned platform, a cancelled licence, a reduced cloud bill.                                          | **High.** Goes in the plan.                                                | Name the contract, the line item and the date it stops. Hard savings are verifiable in the ledger.                                                            |
| **Cost avoidance** | Spend that would have happened and now will not. Scaling without adding headcount; absorbing volume growth without more infrastructure. | **Medium.** Accepted when the alternative was already funded or committed. | Show the committed plan it displaces. "We would have needed six more engineers" is only credible if six were in the approved hiring plan.                     |
| **Revenue**        | New or retained revenue enabled by the capability. Faster client onboarding, a new data product, a retained contract.                   | **Low to medium, and heavily discounted.**                                 | Get the revenue owner to commit to the number in their own forecast. If sales will not put it in their plan, do not put it in yours.                          |
| **Risk reduction** | Lower probability or impact of a loss event. Audit findings, regulatory penalty, breach, outage.                                        | **Low as a number, high as a motivation.**                                 | Do not fabricate an expected-value calculation. State the exposure, the current control gap, and the regulatory requirement. Let the risk committee price it. |

### Benefits a CFO will actually accept

This hierarchy is not theory. It is the order in which benefits survive or die in real
approval and quarterly review meetings:

1. **A contract you can cancel.** Unarguable. The $400K/yr AI run-rate reduction was accepted
   immediately because it showed up in the cloud and model-provider bills.
2. **Headcount you will not need to add,** where the addition was already in the approved plan.
3. **Labour hours eliminated, converted carefully.** The **140 hours/month** of manual
   reconciliation is a real, measured, defensible figure. What is _not_ defensible is converting all
   of it to cash at a loaded rate unless someone will actually leave the payroll or stop being
   backfilled. Present it as capacity released, state what the capacity will be redeployed to, and
   let finance decide whether to monetize it. Claiming it as cash and then not reducing headcount is
   how a business case loses credibility permanently.
4. **Recoveries and revenue the business already tracks.** The **$4M annual FWA recoveries** figure
   works because the special investigations unit was already reporting recoveries monthly. The
   measurement existed independently of the program.
5. **Cycle-time improvements with a named downstream consequence.** Prior authorization at **24
   hours instead of 5 days** across **400K annual requests** matters because it affects member
   experience, provider satisfaction, regulatory turnaround requirements and downstream
   utilization-management staffing. Give the consequence, not just the cycle time.

What gets discounted to zero, and you should expect it: productivity percentages with no headcount
consequence, "improved decision making," and strategic optionality. They belong in the narrative as
context and out of the payback calculation. That lesson came the hard way — a case that leaned on a
productivity percentage did not survive its second quarterly review, and the scrutiny then landed on
every other number in it.

---

## Baselining: the step everyone skips

**If you measure nothing before you start, you have no business case and no way to prove the
outcome.** Of everything in this folder, this is the step skipped most often, and it is
the reason good programs cannot demonstrate value they genuinely delivered.

What it has cost, concretely. On one modernization the new platform was demonstrably fast, but no
defensible figure existed for how slow the old one had been, because nobody had captured latency per
critical product beforehand. The improvement was real and the claim was weak. On another, the
**140 hours/month** of manual reconciliation was measured properly up front, by a two-week
self-report the business owner signed off on, and it went into the case unchallenged. Same kind of
benefit, opposite reception, and the only difference was two weeks of measurement.

So baselining is now a gate. No build starts until the baseline exists and the business owner
has agreed the measurement method in writing. These are the dimensions to baseline:

| Dimension        | What to measure                                                                                                                    | Source                                     |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| **Cycle time**   | Current end-to-end duration, with distribution not just mean. Prior auth turnaround. Client onboarding time. Report delivery time. | Operational system timestamps              |
| **Latency**      | Time from source event to availability in the consumption layer, per critical product                                              | Freshness audit against actual data        |
| **Cost**         | Current total cost of ownership: infrastructure, licences, support, labour. Split run and change.                                  | Cloud bills, contracts, timesheets         |
| **Unit cost**    | Cost per claim processed, per query, per pipeline run, per 1,000 model calls                                                       | Cost reports joined to workload telemetry  |
| **Quality**      | Error rates, defect rates, data quality scores, false positive rates, rework volume                                                | Quality framework, incident records        |
| **Reliability**  | Failure rate, MTTR, SLA breaches over 12 months                                                                                    | Job run history, incident log              |
| **Labour**       | Hours spent on the manual work the program will remove. Measure it, do not estimate it.                                            | Time study or a two-week self-report       |
| **Volume**       | Current and 24-month trend, so growth can be separated from improvement                                                            | System counts                              |
| **Satisfaction** | A simple before-measure of the user population you intend to serve                                                                 | Short survey, same instrument reused after |

Rules that hold, each one learned from a benefit claim that was argued with:

- **Agree the measurement method with the business owner before measuring.** Not after.
  Retro-fitting a method to a result is how a benefit claim gets rejected.
- **Use a period long enough to cover the cycle.** One month of claims data will not represent a
  year. Use 12 months where seasonality or regulatory cycles matter.
- **Separate growth from improvement.** Absorbing **3x data volume growth** while cutting
  infrastructure cost **30%** is two distinct claims, and both are stronger stated separately.
- **Record the measurement, not just the number.** The query, the date range, the filters. In two
  years nobody will remember, and the auditor will ask.
- **Baseline the things you will be asked about, not only the things you intend to improve.** You
  will be asked whether cost went up.

If you are already mid-program with no baseline: reconstruct what you can from system history, state
clearly what is reconstructed versus measured, and baseline everything else today. A partial honest
baseline beats a complete invented one.

---

## ROI, payback and NPV

Keep the structure simple and the assumptions visible. Elaborate models and simple ones both get
built; the simple ones are more persuasive every time. Sophistication in the model is not what wins
the room; assumptions a CFO can trace are.

### Structure

```
Year 0        Build + migrate + change costs, part-year run cost
Year 1        Full run cost, benefits ramping (apply a realization curve)
Year 2        Full run cost, full benefits, decommissioning savings land
Year 3        Steady state

Net benefit (year n) = Benefits(n) − Run cost(n)
Cumulative net       = Σ Net benefit − Total investment
Payback              = the month cumulative net crosses zero
ROI (3-year)         = (Σ Net benefit − Total investment) / Total investment
NPV                  = Σ [ Net benefit(n) / (1 + r)^n ] − Total investment
```

Use the organization's own discount rate. Ask finance for it rather than picking one — choosing
your own discount rate is an easy way to have the whole model questioned. And always show
**payback in months**, because that is the number executives remember and compare across proposals.

### The benefit realization curve

Benefits do not start on go-live day. Modelling them as if they do was the mistake in a first
serious case, and it is why the first quarterly review was spent defending a timeline rather than
discussing the program. These are the ramps to apply by default.

> **Pattern — benefit realization curve:** Benefits are ramped, not switched on at go-live —
> decommissioning as a step change, labour and AI gains over 6–18 months of adoption — so payback is
> modelled against when value actually lands.

| Benefit type                          | Typical ramp                                                             |
| ------------------------------------- | ------------------------------------------------------------------------ |
| Decommissioning savings               | Step change, on the decommission date. Not on cutover — on decommission. |
| Cloud and infrastructure optimization | 3–6 months, gradual, as tuning and right-sizing land                     |
| Labour and cycle time                 | 6–12 months, following adoption, not deployment                          |
| AI capability benefits                | 6–18 months. Adoption is the constraint, not the model.                  |
| Revenue                               | 12+ months, and discount it                                              |

<!--
> 🖼 **Figure 1 — Benefit realization curve against spend.** _(image to generate)_
>
> - **Type:** diagram (chart)
> - **Shows:** that benefits lag go-live by quarters while cost lands up front, and that payback is
>   a function of the decommissioning date more than of the build.
> - **Contains:** a line-and-area chart. X axis: Year 0 through Year 3, marked in quarters. Y axis:
>   dollars, zero line emphasized. A downward cost area in grey across Year 0 (build, migrate,
>   change). Four stacked benefit bands rising at different times, labelled and annotated with their
>   ramp: "Decommissioning savings — step change on the decommission date", "Cloud optimization —
>   3–6 months", "Labour and cycle time — 6–12 months, follows adoption", "AI capability benefits —
>   6–18 months". A bold cumulative-net line crossing zero, with a vertical marker reading
>   "payback". A second, dashed cumulative line six months later labelled "downside: decommissioning
>   6 months late". A clear caption strip: "Illustrative shape, not a client result."
> - **Style:** clean financial chart, flat vector, muted blue and grey tones with one accent colour
>   on the cumulative-net line, legible at 1600px wide, light background, no vendor logos.
> - **File:** `images/benefit-realization-curve.png`
> - **Size:** 1600×900
-->

### Worked illustration

**Illustrative only.** The anchor figures are real career outcomes; the surrounding arithmetic is
constructed to show the method and is not a client result.

|                                                                                                     | Year 0    | Year 1    | Year 2    | Year 3    |
| --------------------------------------------------------------------------------------------------- | --------- | --------- | --------- | --------- |
| Build, migrate, change _(illustrative)_                                                             | ($3,200K) | ($400K)   | —         | —         |
| Run cost, new platform _(illustrative)_                                                             | ($200K)   | ($900K)   | ($950K)   | ($1,000K) |
| Legacy run cost retained _(illustrative)_                                                           | ($1,100K) | ($400K)   | —         | —         |
| **Hard saving: AI platform run-rate** _(anchor: $400K/yr)_                                          | —         | $200K     | $400K     | $400K     |
| **Hard saving: legacy decommissioning** _(illustrative)_                                            | —         | $700K     | $1,100K   | $1,100K   |
| **Capacity released: 140 hrs/month reconciliation** _(anchor; shown as capacity, monetized at 50%)_ | —         | $50K      | $100K     | $100K     |
| **Cost avoidance: absorbing 3x volume without added infrastructure** _(illustrative)_               | —         | $300K     | $600K     | $700K     |
| Net _(illustrative)_                                                                                | ($4,500K) | ($450K)   | $1,250K   | $1,300K   |
| Cumulative _(illustrative)_                                                                         | ($4,500K) | ($4,950K) | ($3,700K) | ($2,400K) |

Read that table carefully, because it makes a point worth making in a real approval meeting. **On
these illustrative numbers the program does not pay back inside three years on hard savings and cost
avoidance alone.** That is a common and honest result for a platform modernization. A case like this
looks unapprovable, and is not: the version that gets approved is the one presented straight —
dressing it up is what gets it rejected.

What makes the case anyway, and how it should actually be presented:

- The **FWA recoveries at $4M annually** and the **prior authorization turnaround from 5 days to 24
  hours across 400K requests** are business-outcome benefits that dwarf the platform arithmetic —
  but they are only achievable _on_ the modernized platform. Present the platform as the enabler and
  the capabilities as the return, with the capability owners committing to their own numbers.
- The alternative is not zero. The legacy estate has a cost curve too, and it is rising. Model
  do-nothing properly.
- Regulatory and audit exposure is a board-level motivation that does not need a dollar figure to
  matter.

Show capacity released separately from cash, as above. Monetizing 140 hours/month at a full loaded
rate and calling it cash is the kind of move that gets the whole case audited.

---

## Sensitivity analysis

Every case has three or four assumptions that actually drive the answer. Find them, test them, and
show the test in the pack. A case with no sensitivity analysis reads to a CFO as a case nobody has
stress-tested, which is usually correct.

> **Pattern — sensitivity analysis:** The three or four assumptions that move the answer are tested
> openly — benefit timing, build effort, the decommissioning date — and presented as three
> scenarios, not a single point estimate.

| Variable                                 | Test range                  | Typically affects                                                    |
| ---------------------------------------- | --------------------------- | -------------------------------------------------------------------- |
| Benefit realization timing               | 6 months later than planned | Payback period, heavily. Usually the most sensitive variable.        |
| Adoption rate                            | 50% of plan                 | Labour and cycle-time benefits, AI capability benefits               |
| Build effort                             | +30%                        | Total investment, payback                                            |
| Reconciliation and parallel-run duration | 2x planned                  | Migration cost, legacy retention cost                                |
| Decommissioning date                     | 6 months late               | Hard savings; this is where most cases quietly lose their payback    |
| Cloud run cost                           | +25% at target volume       | Run cost, steady-state net                                           |
| Data volume growth                       | 2x assumed                  | Run cost and cost avoidance, in opposite directions                  |
| Model / inference cost                   | 2x, and 0.5x                | AI capability economics; model pricing moves fast in both directions |
| Discount rate                            | ±2 points                   | NPV, modestly                                                        |

Present three scenarios, never nine. Nine scenarios is a way of avoiding a recommendation:

| Scenario     | Construction                                                                                                                         |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| **Expected** | Your honest best estimate. Not the optimistic one.                                                                                   |
| **Downside** | Benefits 6 months late, build +30%, decommissioning 6 months late. If the program is still worth doing here, you have a strong case. |
| **Upside**   | Faster adoption, decommissioning on time. Mention it; never lead with it.                                                            |

**Name the one assumption the whole case rests on.** In almost every modernization case, it is the
decommissioning date. If the legacy platform does not get turned off, the hard savings do not arrive
and the program runs two platforms indefinitely. Saying this out loud in the approval meeting does
two things: it is honest, and it makes decommissioning someone's explicit commitment rather than an
assumption buried in a spreadsheet.

---

## How to present it

This is the order that works in the room, and it has not needed much variation across CFOs, CIOs and
client governance boards:

1. **The decision you are asking for.** Amount, duration, what they get. One slide, first slide.
2. **The problem in their numbers.** Not "the platform is legacy." Rather: client onboarding takes
   ten weeks, analytics are six hours stale, 140 hours a month go to reconciling by hand, and the
   cost curve is rising.
3. **Do-nothing cost.** The alternative is never zero. Model it with the same rigour as the
   proposal, including rising run cost, growing audit exposure, and the capabilities you cannot
   deliver.
4. **The proposal, in one picture.** Phases, duration, what lands when.
5. **Cost, by category and year.** All five categories, including the forgotten ones. Showing the
   uncomfortable line items is what makes the rest believable.
6. **Benefits, by type, labelled.** Hard savings, cost avoidance, revenue, risk reduction —
   separated and labelled. Never one blended benefit number.
7. **Payback, ROI, NPV.** Payback in months as the headline.
8. **Sensitivity, three scenarios.** Lead with the downside.
9. **The assumptions the case depends on,** named, with an owner for each.
10. **How you will prove it.** The baseline, the measurement method, and the reporting cadence. This
    slide earns more trust than any benefit number on it.

What has worked in these rooms: showing the downside case before being asked. Naming the
costs people usually hide. Giving capacity-released and cash-saving as separate numbers. Committing
to a measurement method up front. The first time the pitch led with the downside, losing the
decision seemed likely; it was the meeting with the least pushback on the rest of the model.

What does not work: a single blended ROI percentage; productivity benefits with no headcount
consequence; a benefit curve that starts at go-live; and claiming certainty about anything 24 months
out. Executives have seen the optimistic version many times. The straight version is distinctive,
and it is the one you can still defend in quarter six.

---

## After approval: prove it

A business case is a commitment, not a sales document. Reporting against it runs monthly on spend
and quarterly on benefit, to an executive committee and a client governance board — the single
biggest reason these cases are written conservatively in the first place.

| Cadence              | Content                                                                                       |
| -------------------- | --------------------------------------------------------------------------------------------- |
| Monthly              | Spend against plan, by category. Variance explained.                                          |
| Quarterly            | Benefit realization against the curve, measured with the baselined method. Assumption status. |
| At each decommission | Hard saving confirmed in the ledger, not asserted in a deck.                                  |
| Annually             | Re-baseline, re-forecast, and retire benefits that are not going to materialize               |

**Retire benefits that are not appearing, early and explicitly.** Both doing this and avoiding it
have happened here, and avoiding it is much worse. A benefit quietly kept in the plan costs the
credibility of every other number in the case. Saying "this one is not going to land, here is why,
and here is the plan instead" in quarter three buys the benefit of the doubt on
everything else. Defending it in quarter eight spends it.

---

## How to use this asset

|                |                                                                                                                                                                                                            |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Input**      | Measured baseline, cost estimates by category, business owners committed to benefit numbers, the organization's discount rate, do-nothing cost model                                                       |
| **Output**     | Cost and benefit model by year, payback and ROI, three-scenario sensitivity, executive presentation, measurement and reporting plan                                                                        |
| **Duration**   | 2–3 weeks given a baseline; add 2–4 weeks if the baseline has to be measured first                                                                                                                         |
| **Pairs with** | [`assessment-framework.md`](assessment-framework.md), [`modernization-playbook.md`](modernization-playbook.md), [`ai-adoption-playbook.md`](ai-adoption-playbook.md), [`../06-AIFinOps/`](../06-AIFinOps/) |

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
