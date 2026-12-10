# Tier the Use Case, Not the Technology

**Tier 1 is the highest risk. Tier 3 is the lowest. Say that out loud in every meeting, because half
the room will assume the opposite.**

**Challenge** — Treating every AI use case as equally risky turns review into a queue that teams
route around, so scrutiny has to scale to actual risk.

**Industry problem** — AI risk classification: deciding how much governance each use case warrants,
defensibly and consistently.

**Approach** — Score each use case on three factors — decision impact, data sensitivity, autonomy —
1 to 4, map the total to a tier, and apply an override list that forces Tier 1 for named high-risk
conditions.

**Standard pattern** — risk tiering, NIST AI RMF, risk-based scrutiny, human-in-the-loop (HITL)
autonomy caps, control-to-regulation crosswalk.

**Outcome** — A mechanical rubric that sorted 25-plus production use cases into proportionate review
paths (career outcome).

This rubric was written and then applied to every candidate use case in an enterprise AI portfolio
under direct ownership, in a HIPAA-regulated payer environment, as the first gate on the chaired
approval path. It is the instrument used to decide how much scrutiny each of 25-plus production use
cases got, and the one defended in front of sponsors who disagreed with their score. The three
factors and the override list below are original work; so are the arguments in the worked examples,
because the arguments are what actually came up in the room.

The first thing a governance framework has to do is stop treating a document summarizer and a prior
authorization recommender as the same problem. If every use case gets the same review, the review
becomes a queue, and the queue becomes the reason teams route around you. Tiering is how the
framework bought back time: most of the portfolio is genuinely low risk and should move in days,
which is only affordable if you can defend why it is low risk.

The surprise was that tiering is a **political** exercise before it is a technical one. Sponsors read
a Tier 1 label as "my project is in trouble" and a Tier 3 label as "I won". One team escalated to
senior leadership on the grounds that the tier was a judgement on them. So the rubric was designed
to be mechanical enough that nobody can argue with the arithmetic, and the output was reframed: a
tier is a service level, not a verdict. Tier 1 means you get the board's attention and a validation
budget. That reframing did more for adoption than any control in the framework.

> **Provenance.** This rubric reflects the framework built and chaired in a HIPAA-regulated payer
> environment. The worked examples below are generic healthcare use cases with illustrative scoring,
> not descriptions of any client's system. No client names, systems, or PHI.

---

## The three factors

Score each factor 1 to 4. Add them. The total is 3 to 12.

Three factors, not fifteen. The first version was a weighted questionnaire with more than a dozen
dimensions, and it produced worse decisions than three, because scorers satisficed and the signal
got diluted across items that mostly moved together. It was cut down by asking what actually changed
a decision in a review. It was always one of three things: what happens to a person if this is
wrong, what this system can touch and emit, and whether a human is genuinely in the path. Everything
else being scored was a proxy for one of those. Three factors that people can hold in their head
beat twelve that they fill in from memory.

> **Pattern — Risk tiering:** Scoring impact, data sensitivity, and autonomy and mapping the total
> to an obligation set is the risk-based scrutiny NIST AI RMF's MAP function calls for — scrutiny
> proportioned to risk, not spread evenly across the portfolio.

### Factor 1 — Decision impact

_What happens to a person if the output is wrong, and how easily is it caught and undone?_

| Score | Level                       | Definition                                                                                                                             | Healthcare signal                                                                                                  |
| ----- | --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| 1     | Negligible                  | A wrong output wastes a little time. The error is obvious to the user and trivially corrected.                                         | Internal draft text, code suggestion, meeting summary.                                                             |
| 2     | Operational                 | A wrong output causes rework, a bad member experience, or a misallocation of internal effort. No change to care or payment.            | Routing a service request to the wrong queue, a confusing benefits answer, a member omitted from an outreach list. |
| 3     | Financial or administrative | A wrong output affects payment, a regulatory submission, or a provider's standing. Recoverable, but with real cost and an audit trail. | Claim adjudication support, HCC coding suggestions, FWA flags, provider directory updates.                         |
| 4     | Clinical or coverage        | A wrong output can deny, delay, or limit care, or can influence a clinical decision about an individual. Harm may be irreversible.     | Prior authorization and medical necessity, utilization management, triage or acuity scoring, care escalation.      |

The second half of each definition is deliberate, and it matters as much as the first.
**Reversibility is part of impact.** A wrong internal forecast is a 1. A wrong forecast that
auto-executes a provider network change is not. That clause was added after a forecasting use case
scored a 1 and then turned out, at design review, to feed an automated job.

### Factor 2 — Data sensitivity

_What does the system read, what can it emit, and who can see the output?_

| Score | Level                                  | Definition                                                                                                                                | Healthcare signal                                                                                                                 |
| ----- | -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Public or published                    | Only public or already-published content. No member, provider, or employee data.                                                          | Published policy PDFs, public clinical guidelines, CMS manuals, public rate tables.                                               |
| 2     | Internal non-PHI                       | Internal confidential data with no PHI and no personal data. Source code, architecture, operational metrics.                              | Engineering assistants, runbook search, platform telemetry.                                                                       |
| 3     | De-identified or limited PHI           | De-identified data, a limited data set, or PHI confined to a narrow field set, with no egress outside the controlled boundary.            | Aggregate claims analytics, HEDIS denominators, cohort-level risk models.                                                         |
| 4     | Identifiable PHI or sensitive category | Identifiable PHI, or data in a heightened-sensitivity category, or any path where generated output reaches a member or an external party. | Clinical notes, prior auth packets, behavioral health, substance use disorder (42 CFR Part 2), HIV, genetic, reproductive health. |

Two rules on this factor push the score up more often than people expect. First, **egress is
sensitivity.** A system that reads only plan documents but writes directly to a member is a 4 on the
output side even if its inputs are tame, because the generated text is now a communication from the
health plan. That rule was missing from the first draft, and the first member-facing assistant
scored far too low because of it. Second, **a special category overrides a narrow field set.** Part
2 data does not become less sensitive because you only pulled three columns, and that argument does
not hold.

### Factor 3 — Autonomy

_How much of the decision does the system make without a human, and can the human realistically
disagree?_

| Score | Level                                  | Definition                                                                                                | What it requires to be credible                                                                                                   |
| ----- | -------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Suggestion in a workflow               | A human is already doing the task. The system offers a draft or option that the human edits or discards.  | Nothing beyond normal review.                                                                                                     |
| 2     | Decision support with mandatory review | Every output is reviewed by a qualified human before it has any effect.                                   | A named reviewer role, the information they need shown alongside the output, time budgeted to review, and a logged disagree path. |
| 3     | Acts unless a human intervenes         | The output takes effect by default. A human can sample, intercept, or reverse it, but is not in the path. | Sampling rate and coverage defined, reversal mechanism tested, alerting on anomalies.                                             |
| 4     | Fully autonomous                       | The output takes effect with no human in the path and no practical reversal before impact.                | Not approvable above Tier 3 impact without board-level acceptance and a kill switch.                                              |

Autonomy is the factor people game. "Human in the loop" gets written into every intake form and
means almost nothing on its own. **Level 2 is scored only when four things are specified**: what the
reviewer sees, who the reviewer is by role and qualification, how long they have, and what happens
when they disagree. If a reviewer gets 90 seconds and 400 outputs an hour, that is not Level 2. That
is Level 3 with a rubber stamp, and scoring it honestly is the whole point.

> **Pattern — Human-in-the-loop (HITL) oversight:** Autonomy counts as genuine review only when the
> reviewer, what they see, their time budget, and the disagreement path are all specified;
> otherwise it is autonomy one level higher with a rubber stamp.

---

## Score to tier

| Total  | Tier       | Label         |
| ------ | ---------- | ------------- |
| 9 – 12 | **Tier 1** | High risk     |
| 6 – 8  | **Tier 2** | Moderate risk |
| 3 – 5  | **Tier 3** | Low risk      |

<!--
> 🖼 **Figure 1 — The tiering matrix.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** how the three factor scores combine into a tier, and that the Tier 1 region is small
>   but has a hard edge — the picture I put on one slide when I socialised the rubric with sponsors.
> - **Contains:** three stacked horizontal score bands, one per factor, each divided into four
>   segments labelled 1 to 4 with the short level name underneath (Decision impact: Negligible /
>   Operational / Financial or administrative / Clinical or coverage. Data sensitivity: Public /
>   Internal non-PHI / De-identified or limited PHI / Identifiable PHI or sensitive category.
>   Autonomy: Suggestion / Mandatory review / Acts unless intervened / Fully autonomous). To the
>   right, a 3-to-12 total scale rendered as a continuous gradient strip with three labelled zones:
>   3–5 Tier 3 Low, 6–8 Tier 2 Moderate, 9–12 Tier 1 High. Below the strip, a separate boxed callout
>   headed "Overrides — force Tier 1 at any score" listing the seven override conditions from this
>   file as short chips, connected to the Tier 1 zone by a single bold arrow. A small corner note
>   reading "Tier 1 is the highest risk."
> - **Style:** clean enterprise diagram, flat vector, a single sequential colour ramp from pale grey
>   through muted amber to deep slate for low-to-high risk — no traffic-light red and green, because
>   a tier is a service level and not a verdict. Legible at 1600px wide, light background, no vendor
>   logos, no client names.
> - **File:** `images/tiering-matrix.png`
> - **Size:** 1600×900

When the image exists, replace the block above with:
`<p align="center"><img src="images/tiering-matrix.png" alt="The three-factor tiering matrix" width="900"></p>`
-->

### Tier 1 overrides

Score is a floor, not a ceiling. Any one of these forces Tier 1 regardless of the arithmetic. The
override list was added in the second revision, because a scoring model will always have edge cases
and the edge cases should fail safe rather than argue. Each entry on this list is here because
something nearly got through on arithmetic.

- The output can **deny, delay, or limit a covered benefit or service**, at any level of autonomy.
- The system **writes to a clinical record** or to a regulatory submission.
- The output is **clinical advice to a member or patient** without a licensed human in the path.
- The system **trains or fine-tunes on identifiable PHI**, rather than only reading it at inference.
- The use case involves a **heightened-sensitivity data category** (42 CFR Part 2, behavioral
  health, genetic, reproductive health, HIV status).
- The system makes or materially informs a decision about **employment, credit, or insurance
  eligibility, rating, or underwriting**.
- A **regulator, accreditor, or contract** names this use case specifically.

### What each tier demands

This table is the obligation set written and enforced. The column a sponsor cares about is their
own; the column that made the framework affordable is Tier 3.

|                         | **Tier 1 — High**                                                                                                                                                                                                      | **Tier 2 — Moderate**                                                                                                   | **Tier 3 — Low**                                                                   |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **Approver at G5**      | AI governance board, with clinical and privacy representation present                                                                                                                                                  | Delegated approver: Responsible AI lead plus the domain owner                                                           | Responsible AI lead, delegated; or automatic on a pre-approved pattern attestation |
| **Design review (G3)**  | Full architecture review board, recorded decision                                                                                                                                                                      | Architecture review board, written design, async approval allowed                                                       | Pattern conformance check only                                                     |
| **Model card**          | Full card, all sections, clinical SME sign-off, published internally                                                                                                                                                   | Full card, CI-regenerated, no SME sign-off required                                                                     | Short card generated from the pattern plus the eval run                            |
| **Evaluation evidence** | Full eval suite, held-out set, external or independent validation where available, documented threshold rationale                                                                                                      | Full eval suite on a golden set, thresholds from the pattern baseline                                                   | Pattern eval suite, pass/fail only                                                 |
| **Fairness testing**    | Mandatory, pre-registered cohorts, subgroup performance floors, calibration within group, intersectional check on the two largest axes                                                                                 | Mandatory where the output allocates a benefit, resource, or scrutiny; otherwise a documented justification for why not | Not required unless the output allocates something across members                  |
| **Adversarial testing** | Red team engagement plus the standing jailbreak and prompt-injection suites, PHI-leakage probes, data-exfiltration scenarios                                                                                           | Standing automated suites                                                                                               | Standing automated suites (inherited from the pattern)                             |
| **Human oversight**     | Specified in the card: reviewer role, information shown, time budget, disagree path, and the escalation route                                                                                                          | Specified in the card                                                                                                   | Not required below impact 2                                                        |
| **Monitoring**          | Enhanced: output quality sampling with human scoring, drift detection on inputs and outputs, fairness metrics re-computed on a schedule, cost and latency, full prompt and response logging with PHI handling controls | Standard: quality sampling, drift detection, cost and latency, incident capture                                         | Baseline: availability, cost, latency, user-reported issues, error rate            |
| **Re-review cadence**   | Every 6 months, and on any material change                                                                                                                                                                             | Every 12 months, and on any material change                                                                             | On material change only; annual pattern-level attestation                          |
| **Change control**      | Any model, prompt, grounding corpus, or threshold change re-opens G4. Base model version changes are material by default.                                                                                              | Model and prompt changes re-run the eval suite in CI; a pass promotes without a new approval                            | CI pass promotes                                                                   |
| **Rollback**            | Tested rollback plus a kill switch that a named on-call role can pull without an approval chain                                                                                                                        | Documented and tested rollback                                                                                          | Documented rollback                                                                |
| **Incident handling**   | Named incident owner, defined notification path including privacy and clinical leadership, post-incident review at the board                                                                                           | Named incident owner, post-incident review at the domain level                                                          | Standard production incident process                                               |

**What "material change" means.** This definition was written down after losing an argument about
it, and it is the one that stops the argument later: a change to the base model or its version, the
system prompt or decision logic, the grounding corpus or training data, a decision threshold, the
population served, the autonomy level, or the integration surface. A prompt whitespace fix is not
material. Swapping a model tier to cut cost is, even when the evals pass, because the failure modes
move. That last clause had to be insisted on against a cost-reduction programme under the same
accountability, which is the clearest case for writing the definition before you need it.

---

## Six worked examples

Each of these is a generic healthcare use case, scored the way it would be scored at intake. The
arguments are included, because the arguments are what the rubric is actually for.

Plotted on two of the three factors, they look like this:

```mermaid
quadrantChart
    title Six use cases on impact and autonomy
    x-axis "Low autonomy" --> "High autonomy"
    y-axis "Low impact" --> "High impact"
    quadrant-1 "Highest risk: acts, and it matters"
    quadrant-2 "Capped autonomy by design"
    quadrant-3 "Pattern path"
    quadrant-4 "Autonomy is the whole risk"
    "Prior auth recommendation": [0.375, 0.875]
    "HCC code suggestion": [0.40, 0.655]
    "FWA claim flagging": [0.345, 0.595]
    "Benefits Q&A assistant": [0.625, 0.40]
    "HEDIS outreach targeting": [0.655, 0.345]
    "Coding assistant": [0.375, 0.125]
```

Two things in that picture are worth more than the picture. **FWA flagging and HCC suggestion sit on
top of each other** — same impact, same autonomy — and land in different tiers, because the third
factor and the override list do the work a 2D plot cannot show. And **prior auth sits on the left,
not the right**, because its autonomy is capped at 2 by CMS rather than by this framework. If you
plot your own portfolio this way, the useful cases are the ones that look misplaced.

### 1. Member-facing benefits Q&A assistant

A grounded retrieval assistant answering member questions about coverage, copays, and network
status, from plan documents and the member's own eligibility record. Answers go straight to the
member in a portal chat.

| Factor           | Score | Why                                                                                                                                                           |
| ---------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Decision impact  | 2     | A wrong benefits answer can cause a member to forgo care or incur unexpected cost. Real harm, but administrative and recoverable through appeals and service. |
| Data sensitivity | 4     | Reads the member's eligibility and benefit record, and emits generated text directly to the member. Egress to a member is the deciding factor.                |
| Autonomy         | 3     | No human reads the answer before the member does. Service staff can intervene after the fact.                                                                 |
| **Total**        | **9** | **Tier 1**                                                                                                                                                    |

**Why this is the most instructive example.** Everyone intakes this as "just an FAQ bot" and expects
Tier 3. It lands in Tier 1 on sensitivity and autonomy, with impact only moderate. The model is
simple. The deployment is not. The controls that matter here are not clinical validation but
groundedness, citation accuracy, refusal behavior on anything that drifts toward clinical advice,
and a hard scope boundary so it never answers a medical necessity question. If you cap autonomy by
routing low-confidence answers to a human, the score drops to 8 and Tier 2, which is usually the
right design and the conversation worth having at intake.

### 2. Prior authorization clinical recommendation

An LLM and RAG system that reads the submitted clinical packet against medical policy and produces a
recommendation with cited policy criteria, for a licensed clinical reviewer to accept or override.

| Factor           | Score  | Why                                                                                                                                |
| ---------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| Decision impact  | 4      | Bears directly on whether care is approved, delayed, or denied.                                                                    |
| Data sensitivity | 4      | Identifiable clinical PHI, full chart excerpts, X12 278 and attachment content.                                                    |
| Autonomy         | 2      | A licensed clinician reviews every recommendation and makes the determination. Autonomy is capped at 2 by design, not by accident. |
| **Total**        | **10** | **Tier 1** — and also caught by the override on limiting a covered benefit.                                                        |

**The design constraint comes from outside the framework.** For Medicare Advantage, CMS has been
explicit that an algorithm may assist but the determination must rest on the individual's
circumstances, so autonomy 3 or 4 is not a governance choice here, it is non-compliant. That makes
the real governance work the **oversight design**: the reviewer sees the recommendation, the cited
policy text, the specific chart evidence, and the confidence, with a one-click disagree that
captures a structured reason. Those disagree reasons became the best drift signal available, better
than any statistical monitor. Approval rate parity across lines of business and across member
demographic cohorts is a standing fairness gate. The honest trade-off: cutting turnaround from days
to hours is only defensible if the clinician's review time did not shrink to nothing, so review
dwell time was monitored as a control, not just a metric.

> **Pattern — HITL autonomy cap:** CMS rules fix this use case at mandatory human review; the
> autonomy ceiling comes from regulation, not framework preference, so the real governance work is
> the oversight design, not the model.

### 3. FWA claim flagging for investigation

A model that scores claims and provider patterns for fraud, waste, and abuse risk, producing a
ranked worklist for the special investigations unit.

| Factor           | Score | Why                                                                                                                                                          |
| ---------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Decision impact  | 3     | A false positive consumes investigator capacity and can put a provider under scrutiny. Financial and reputational, with an audit trail. Not a care decision. |
| Data sensitivity | 3     | Claims and encounter data with clinical codes, inside the controlled boundary. No generated output leaves the organization.                                  |
| Autonomy         | 2     | Every flag is adjudicated by an investigator before any action reaches a provider.                                                                           |
| **Total**        | **8** | **Tier 2**                                                                                                                                                   |

**This is the example that proves tiering is about deployment, not the model.** The same model with
auto-pend enabled, holding payment before any human looks, scores autonomy 4, totals 10, and is Tier
1 — plus it trips the override, because withholding payment limits a benefit. Nothing about the
mathematics changed. The decision made was to keep the model at Tier 2 and invest the saved review
effort in precision, which is also what drove false positives down and recoveries up: a ranked
worklist an investigator trusts is worth more than an automated hold they have to unwind. Fairness
testing here is not optional even at Tier 2, because the output allocates scrutiny. Flag rates were
tested by provider specialty, practice size, and geography, because a model trained on
historical investigations will happily rediscover which providers were investigated before.

### 4. HCC code suggestion for risk adjustment

A system that reads clinical documentation and suggests candidate HCC-mappable diagnosis codes for a
certified coder to validate before submission.

| Factor           | Score | Why                                                                                                                                                        |
| ---------------- | ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Decision impact  | 3     | Feeds a regulatory submission. Errors create RADV audit and False Claims Act exposure, and the resulting risk score also drives care management targeting. |
| Data sensitivity | 4     | Full clinical notes, identifiable PHI.                                                                                                                     |
| Autonomy         | 2     | A certified coder validates every suggestion against the documentation.                                                                                    |
| **Total**        | **9** | **Tier 1** — and the override applies, because output feeds a regulatory submission.                                                                       |

**The non-obvious control is directional bias.** A suggestion model trained to find codes will tend
to find codes that raise the risk score, because that is the direction the training labels point. A
model that only ever suggests upward is a compliance problem dressed as a performance win. So the
eval gate tests **symmetry**: the system must surface candidate deletions and unsupported existing
codes at a measured rate, not only additions, and suggestion acceptance rate is tracked by
direction. The coder's rejection reasons are logged and are the primary input to the next retraining
cycle. This is the use case where an independent review of the eval design matters most, because the
party that benefits from the model's errors is the party that owns the model.

### 5. Internal engineering coding assistant

An agentic coding assistant available to engineers in the IDE and in CI, operating on internal
repositories within a secure SDLC.

| Factor           | Score | Why                                                                                                                                                  |
| ---------------- | ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Decision impact  | 1     | Wrong code is caught by review, tests, and CI. Obvious to the user and trivially discarded.                                                          |
| Data sensitivity | 2     | Internal source code and architecture. No PHI. Secret-scanning and no-training-on-code terms are contractual prerequisites, not scoring factors. |
| Autonomy         | 2     | The engineer accepts or rejects every suggestion; agent-opened pull requests still go through mandatory human review.                                |
| **Total**        | **5** | **Tier 3**                                                                                                                                           |

**Why this one is worth including.** It is the highest-value, lowest-risk use case in most
portfolios, and the most common place governance destroys value by over-reviewing it. Tier 3 with a
pre-approved pattern is the right answer. But the pattern carries real conditions: repositories that
touch PHI schemas are excluded from context by policy, secrets scanning runs on every agent-authored
diff, and agent-authored changes are labelled so you can measure their defect rate separately. If
the assistant ever gets merge rights without human review, autonomy becomes 4, the total is 7, and
it is Tier 2. That is a reasonable future state, but it is a governance decision, not a tooling
toggle.

### 6. HEDIS gap-closure outreach targeting

A model that ranks members with open HEDIS care gaps by likelihood of responding to outreach, to
allocate limited call-centre and mailer capacity.

| Factor           | Score | Why                                                                                                                                             |
| ---------------- | ----- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Decision impact  | 2     | A member left off the list keeps an open care gap. No direct clinical decision, but a real and cumulative effect on access.                     |
| Data sensitivity | 3     | Member clinical, demographic, and utilization data inside the boundary. Outbound contact is a mailer or a call, not generated clinical content. |
| Autonomy         | 3     | The ranked list goes to the outreach operation. Nobody reviews individual members.                                                              |
| **Total**        | **8** | **Tier 2** — with a mandatory fairness gate.                                                                                                    |

**This is where the quiet equity harm lives.** The model is optimizing response likelihood, and
response likelihood correlates with phone reachability, stable address, language, digital access,
and prior engagement — which is to say, it correlates with advantage. Optimize it naively and you
systematically under-serve the members with the widest gaps, while your aggregate HEDIS rate
improves. Nobody files a complaint, because nobody knows they were not called.

The control is to **change the objective, not just measure the output**: rank on expected gap
closure with a floor on outreach coverage per cohort, and gate on coverage parity across cohorts in
addition to overall lift. A lower top-line response rate was accepted for a more even distribution
of contact. That was a business decision made at the board with the quality team in the room, and
documenting that trade-off in the model card was more useful than any metric in it.

---

## Scoring in practice

These are the operating rules the tiering sessions ran by. Each one replaced a habit that was
costing time or credibility.

- **Score at intake, in the room, in ten minutes.** If scoring takes a week you have built another
  gate. Two people, the rubric, and a rationale sentence per factor.
- **Record the rationale, not just the number.** The number ages badly. The sentence "autonomy is 2
  because a certified coder validates every suggestion" is what lets you re-tier correctly when
  somebody later proposes to remove the coder.
- **Re-tier on material change.** Tier is a property of the deployed system, not of the idea. Most
  re-tiering events in practice were autonomy increases driven by a cost or throughput target.
- **Let the owner appeal, to a person, with a written reason.** An appeal path that gets used a
  couple of times a quarter is healthy. An appeal path that never gets used means people are routing
  around you instead.
- **Publish the tier distribution.** When the portfolio can see that most use cases are Tier 2 and
  3, the Tier 1 label stops feeling like a punishment.

Next: [`use-case-intake.md`](use-case-intake.md) for the intake instrument that feeds this, and
[`evaluation-gates.md`](evaluation-gates.md) for what each tier's evidence requirement means in CI.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
