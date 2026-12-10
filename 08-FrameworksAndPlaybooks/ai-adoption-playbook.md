# The AI Adoption Playbook: From Interest to 25+ Capabilities in Production

**Most healthcare AI pilots do not fail on model quality. They fail because nobody owned the
production system, nobody funded the integration, and nobody measured the baseline the pilot was
supposed to beat.**

**Challenge** — Healthcare AI pilots rarely fail on model quality; they fail because nobody owned the
production system, funded the integration, or measured the baseline they were meant to beat.

**Industry problem** — The field treats the model as the project, so the 80% that is production
ownership, workflow integration and baseline measurement goes unfunded and the pilot dies at the demo.

**Approach** — Candidates are screened and sequenced on four factors, a platform is funded and then
capabilities against it, governance scrutiny scales to risk, and clinician trust is treated as a
design requirement.

**Standard pattern** — An intake funnel with risk-tiering, feeding a control set mapped once to NIST
AI RMF, ISO/IEC 42001, HTI-1 and HIPAA, funded as a platform-plus-capability portfolio with a
business-case gate.

**Outcome** — 25+ generative AI capabilities reached production under one governance standard, with
approval time cut from 12 weeks to 3 (career outcome).

This is an enterprise AI investment portfolio, owned end to end. Candidate use cases are screened and
sequenced against value, feasibility, risk and regulatory readiness; the Responsible AI governance
framework established here became the single approval path for all of them; and portfolio
performance, risk posture and investment decisions are reported quarterly to an executive committee
and a client governance board. **25+** generative AI capabilities reached production that way, in a
HIPAA-regulated payer and provider estate, with approval time down from **12 weeks to 3**.

The pattern that got them there is not technical sophistication. It is the screen below, written to
stop the wrong use cases early and cheaply; a funding model split so the unglamorous 80% of the work
is actually paid for; a governance path that scales scrutiny to risk; and treating clinician trust
as a design requirement rather than a training problem. That last one was a reversal — adoption
began as a change-management workstream bolted on at the end, and it did not work.

This playbook is the sequencing. The governance framework it depends on lives in
[`../01-ResponsibleAI/`](../01-ResponsibleAI/); the delivered capabilities live in
[`../02-GenAIUseCases/`](../02-GenAIUseCases/).

> **Provenance.** These are career outcomes. **25+** generative AI use cases reached production
> under a single governance standard, with AI approval time cut from **12 weeks to 3**. Prior
> authorization turnaround went from **5 days to 24 hours** across **400K annual requests**. FWA
> false positives fell **22%** while recoveries rose to **$4M annually**. Enterprise AI assistants
> reached **6,000 active users** and **35K conversations/month** at **25% ticket deflection** and a
> **98% quality SLA**. AI platform run-rate cost fell **40% (~$400K/yr)**. No client systems, data,
> or PHI are reproduced here.

---

## Why most AI pilots stall

Before the framework, the failure modes. This is not a literature review — each of these happened,
more than once, and the first three account for most of it. Every "fix" below is a rule held to now
because of what the failure cost.

**No production owner.** The pilot was run by a data science team or an innovation group with no
operational mandate. When it worked, there was no team whose job was to run it, no on-call, no
budget line. A technically successful pilot can sit for two quarters with nowhere to go.
Fix: name the production owner at intake, before the pilot starts. If no operational team will own
it in production, do not build the pilot.

**No integration budget.** The model was 20% of the work. The other 80% — the data pipeline, the
workflow integration into the UM or care management system, the identity and audit plumbing, the
clinician review interface, the monitoring — was never funded. Fix: fund the capability, not the
model. A business case that covers only the model build is a plan to stop at the demo, and does not
reach the board.

**No baseline.** Nobody measured the current turnaround time, the current false positive rate, or
the current cost per transaction before the pilot. So the pilot could not prove it was better, and
the funding conversation became a matter of belief rather than evidence. Fix: baseline measurement
is a hard gate to pilot start. See [`business-case-and-roi.md`](business-case-and-roi.md).

**Governance arriving at the end.** The use case was built, then sent for review, and spent twelve
weeks in a queue because every case was treated as equally risky and each team rebuilt the same
controls. That queue was the thing to fix. Fix: intake and risk tiering on day one, scrutiny scaled
to risk, evidence reused across cases. That redesign is what took approval from 12 weeks to 3.

**Data that was not ready.** The use case needed clean, timely, governed data that did not exist.
Six months went into data work that was not in the plan, funded out of a budget meant for the
capability. Fix: no feasibility score is accepted without a data-readiness assessment, scored by the
data engineering lead rather than the sponsor.

**No adoption plan.** The capability shipped and the intended users did not use it, because it did
not fit their workflow or they did not trust the output. Fix: adoption is now a deliverable with a
target — active users, usage per user, override rate — owned by the capability owner.

---

## The four-factor screen

This is the screen used to sequence the enterprise AI investment portfolio. Every candidate is
scored on four factors before it gets funded. Its job is to say no early and cheaply, and to
sequence the ones that pass. The rubrics below address the assessor, because that is who uses
them — but the thresholds are hard-won, and most of them moved after a case taught a lesson.

> **Pattern — intake funnel:** Every candidate enters through one scored gate that rejects early and
> sequences the rest, so scrutiny is spent on the use cases that can actually pass.

### Value (1–5)

| Score | Criteria                                                                                                                                               |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 5     | Quantified benefit above $1M/yr or a direct regulatory/contractual requirement. Baseline already measured. Named business owner commits to the number. |
| 4     | Quantified benefit $250K–$1M/yr, baseline measurable, owner committed                                                                                  |
| 3     | Credible benefit, quantifiable with work; benefit is mostly time saved rather than cash                                                                |
| 2     | Benefit asserted but not quantified; no baseline exists                                                                                                |
| 1     | Benefit is strategic or qualitative only. "We should be doing AI here."                                                                                |

The question that separates 4 from 2: _if this works perfectly, what number changes, who owns
that number, and what is it today?_ If any of the three answers is missing, it is not a 4.

### Feasibility (1–5)

| Score | Criteria                                                                                                                                         |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| 5     | Data exists, governed and timely. Workflow integration point is clear and owned. Pattern is already proven in the estate.                        |
| 4     | Data exists with modest preparation. Integration point known. Pattern is close to one already in production.                                     |
| 3     | Data needs real work (new source, quality remediation) or the integration is into a system outside the team's control. New pattern but a known technique. |
| 2     | Data does not exist in usable form, or the model capability is genuinely unproven for this task                                                  |
| 1     | Requires data that cannot be obtained, or a capability nobody has demonstrated                                                                          |

Score data readiness explicitly as part of this, using the same evidence base as
[`data-ai-maturity-model.md`](data-ai-maturity-model.md). Optimistic feasibility scores have been
the single largest source of schedule overrun in the portfolio, which is why this factor is
scored by the data engineering lead and not by the requester.

### Risk (1–5, where 5 is low risk)

Risk here is the Responsible AI risk tier, assessed on decision impact, data sensitivity and
autonomy — the same three factors as the governance framework established here, so a case is tiered
once and the tier follows it through every gate.

| Score | Criteria                                                                                                           |
| ----- | ------------------------------------------------------------------------------------------------------------------ |
| 5     | No clinical or coverage decision affected. Non-sensitive data. Human does all acting; AI only drafts or retrieves. |
| 4     | Operational decision support with human review. PHI involved but access-controlled and minimal.                    |
| 3     | Influences a clinical or coverage decision, with mandatory clinician-in-the-loop review and full audit trail       |
| 2     | High decision impact, meaningful autonomy, or a population where bias risk is material                             |
| 1     | Autonomous action on a clinical or coverage decision. Not approvable in current practice.                          |

A 1 is a stop, not a low score to be averaged away. It has had to be used on a high-value request,
and holding that line in public is what gave the screen authority with everyone else.

### Regulatory readiness (1–5)

| Score | Criteria                                                                                                                                |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 5     | Controls map to existing approved patterns. Evidence requirements already met by the platform. No new regulatory interpretation needed. |
| 4     | Fits an approved pattern with incremental evidence (a new fairness test, an extra model card section)                                   |
| 3     | Needs a new control or a compliance interpretation, with a known path to getting it                                                     |
| 2     | Regulatory position is unclear; requires legal and compliance work before build, with an uncertain outcome                              |
| 1     | Likely non-compliant under current rules, or the rules are actively changing in a way that makes it unsafe to commit                    |

HTI-1 Predictive DSI and FAVES transparency obligations, HIPAA minimum-necessary, and state-level
AI-in-utilization-management rules all land here. This factor is weighted hardest, because getting
it wrong is more expensive than getting feasibility wrong — the cost arrives after the build, as a
rework bill rather than a schedule slip.

### Reading the score

The four are not blended into one number. Averaging lets a regulatory stop be outvoted by value,
which is exactly backwards. So the screen gates first, then ranks:

```mermaid
flowchart LR
  SC[Scored candidate] --> G1{Risk = 1 or<br/>Regulatory = 1?}
  G1 -->|yes| ST[Stop<br/>no value compensates]
  G1 -->|no| G2{Value 2 or less?}
  G2 -->|yes| PK[Park<br/>back for baseline + owner]
  G2 -->|no| G3{Feasibility = 2?}
  G3 -->|yes| EN[Fund enablement first<br/>then re-score]
  G3 -->|no| G4{All factors 4 or more?}
  G4 -->|yes| FT[Fast-track<br/>pre-approved pattern]
  G4 -->|no| FN[Fund now<br/>full board review]
```

| Rule                                 | Effect                                                                                                           |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| Risk = 1 or Regulatory readiness = 1 | **Stop.** No amount of value compensates. Revisit if the rules or the design change.                             |
| Value ≤ 2                            | **Park.** Send it back for a baseline and a committed owner. Most parked cases never return, which is the point. |
| Feasibility = 2 and Value ≥ 4        | **Enable first.** Fund the data or integration work as its own item, then re-score.                              |
| Risk = 2, Value ≥ 4, Regulatory ≥ 3  | **Full board review**, enhanced monitoring, staged rollout                                                       |
| All factors ≥ 3, Value ≥ 4           | **Fund now.** This is the front of the queue.                                                                    |
| All factors ≥ 4                      | **Fast-track** against a pre-approved pattern                                                                    |

Scoring happens in a room with the business owner, the architect and compliance present, never on
paper circulated for comment. The disagreements in that room are the real output. A case where the
business scores value at 5 and the architect scores feasibility at 2 is a conversation worth having
in week one; having it in month six instead is expensive.

| Use case (illustrative shape)                                                   | Value | Feas. | Risk | Reg. | Decision                      |
| ------------------------------------------------------------------------------- | ----- | ----- | ---- | ---- | ----------------------------- |
| Prior authorization intake and clinical-criteria matching with clinician review | 5     | 4     | 3    | 4    | Fund now, full review, staged |
| FWA detection with investigator triage                                          | 5     | 4     | 4    | 4    | Fund now                      |
| Internal support assistant over policy and IT documentation                     | 4     | 5     | 5    | 5    | Fast-track                    |
| Autonomous coverage denial without human review                                 | 5     | 3     | 1    | 1    | Stop                          |
| Risk adjustment chart review assistance with coder confirmation                 | 4     | 3     | 3    | 4    | Fund after data enablement    |

<!--
> 🖼 **Figure 1 — The scored AI portfolio.** _(image to generate)_
>
> - **Type:** diagram (bubble chart)
> - **Shows:** how the four-factor screen turns a list of AI requests into a sequenced portfolio,
>   and that stop decisions are made on risk and regulatory readiness, never on value.
> - **Contains:** a bubble chart. X axis "Feasibility (1–5)", Y axis "Value (1–5)". Bubble size =
>   regulatory readiness. Bubble colour = risk tier on a three-step scale (low / medium / stop).
>   Plot the five illustrative use cases from the table above, labelled: prior authorization intake;
>   FWA detection with investigator triage; internal support assistant; autonomous coverage denial
>   (plotted high on value but coloured as a stop, with a strike-through marker); risk adjustment
>   chart review. Four shaded regions labelled "Fund now" (high value, high feasibility), "Fund
>   enablement first" (high value, low feasibility), "Fast-track" (chip on the top-right corner) and
>   "Park" (low-value band across the bottom). Caption strip: "Illustrative shape of a screened
>   portfolio, not a client portfolio."
> - **Style:** clean enterprise chart, flat vector, muted blue and grey tones with one warm accent
>   for the stop decision, legible at 1600px wide, light background, no vendor logos.
> - **File:** `images/ai-portfolio-four-factor-screen.png`
> - **Size:** 1600×900
-->

---

## Funding and sequencing

The model settled on, after first trying to fund capabilities on their own: **fund a platform,
then fund capabilities against it.** The first version charged the first use case for the whole
platform and nearly killed it.

| Funding line               | What it covers                                                                                                                                          | Why separate                                                                         |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **AI platform (run-rate)** | Model access and gateway, vector and graph stores, orchestration, evaluation harness, ModelOps/LLMOps pipelines, monitoring, guardrails, cost telemetry | Every use case needs it; charging the first use case for it kills the first use case |
| **Governance (run-rate)**  | Intake, risk tiering, fairness testing, model risk management, audit evidence                                                                           | Shared cost, reused evidence; this is what makes the 3-week approval possible        |
| **Capability (project)**   | Use-case build: data preparation, prompt and retrieval engineering or model training, workflow integration, UI, testing, change management              | Scoped per use case with a named owner and a benefit commitment                      |
| **Enablement (project)**   | Data readiness work that unblocks multiple use cases                                                                                                    | Funded on its own merits, not buried in one use case's budget                        |

Three rules hold here:

1. **No capability is funded without its integration and change-management cost in the number.** If
   the business case is only the model, the project will stop at the demo. In practice, model work
   is around a fifth of the effort.
2. **Platform cost is attributed back, not absorbed.** Per-use-case unit-cost reporting — cost per
   1,000 calls, cost per transaction — from the first capability. Token budgeting, model tiering and
   routing, and GPU right-sizing cut AI platform run-rate **40% (~$400K/yr)**, and none of it is
   possible without per-use-case attribution. See [`../06-AIFinOps/`](../06-AIFinOps/).
3. **Sequence to build reusable assets.** The second use case should cost materially less than the
   first because it reuses the retrieval layer, the evaluation harness, the guardrails and the
   approval evidence. If capability number five still costs what number one did, the platform is not
   real.

The sequencing: start with a **high-value, low-risk, high-feasibility** case to prove the
platform and the governance path. Then deliberately take one **high-value, higher-risk** case
through full review, to prove the governance path holds under load while there is still time to fix
it. Then scale on patterns. Proving the path before scaling it is the decision in this document to
defend hardest.

---

## Build vs buy

| Decide                                   | When                                                                                                                                     | Watch for                                                                                                                                                                                                       |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Buy a vendor application**             | The capability is a commodity, the workflow is standard, and the vendor's model risk and compliance posture is documented and acceptable | You still own the outcome and the audit evidence. "The vendor is responsible" is not a position that survives a regulator. Require their model cards, fairness testing and monitoring evidence contractually.   |
| **Buy the model, build the application** | This is the default for most healthcare use cases. Foundation models via API, your data, your retrieval, your workflow, your guardrails. | Model version changes under you. Pin versions, re-run your evaluation suite on every change, keep the routing layer so you can switch.                                                                          |
| **Build or fine-tune the model**         | Domain performance genuinely requires it, data is available and licensed, and you can sustain retraining and evaluation                  | The ongoing cost. A fine-tuned model is a permanent commitment to a retraining and evaluation pipeline. Measure the lift against a well-engineered retrieval baseline first; it is often smaller than expected. |
| **Build the platform**                   | Always build the thin layer you own: gateway, routing, guardrails, evaluation, cost telemetry, audit logging                             | This is where portability and FinOps control live. Outsourcing it means you cannot tier models, cannot measure unit cost, and cannot switch providers.                                                          |

The non-negotiable: **own the evaluation harness and the audit trail**, whatever else you buy. They
are what let a capability be approved, monitored, and defended to a regulator. A vendor capability
has been declined on that basis alone.

---

## Capability and talent plan

Five capabilities have to be present before scaling past the first few use cases. Not five teams —
five capabilities, which in a mid-size organization may be fifteen people. These were built out of
the existing data and platform organization rather than a separate AI team — a call worth making
again.

| Capability                          | What it does                                                                                           | Sourcing reality                                                                                                                      |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| **AI platform engineering**         | Gateway, orchestration, retrieval infrastructure, ModelOps/LLMOps pipelines, monitoring, cost controls | Build from strong platform and data engineers. Easier to grow internally than to hire.                                                |
| **Applied AI / ML engineering**     | Retrieval and prompt engineering, model selection and tuning, evaluation design                        | Hardest to hire. Grow from senior data engineers with real support.                                                                   |
| **Data engineering**                | Governed, timely data products the use cases depend on                                                 | Already exists in most estates; the constraint is capacity, not skill                                                                 |
| **Responsible AI / model risk**     | Intake, tiering, fairness testing, model cards, audit evidence                                         | A hybrid role: part compliance, part technical. Often one excellent person plus process.                                              |
| **Domain and clinical informatics** | Validates clinical logic, designs the human-in-the-loop step, owns adoption                            | **Underweighted everywhere, and the most common cause of a technically sound capability failing in the field.** Fund it from day one. |

How it was sourced: platform and applied AI grown internally from the strongest data engineers,
hires for Responsible AI and clinical informatics where there was no bench, and partners for surge
capacity on capability builds — never for the platform or the governance layer, because those are
the assets you keep. Underweighting clinical informatics was the first mistake here, and correcting
it changed the field performance of two capabilities more than any model change did.

A related programme: enabling **1,200 engineers** with agentic coding tools inside a secure SDLC
with automated governance gates raised engineering throughput **45%** and cut defect escape rate
**30%**. AI adoption inside the engineering organization is itself a capability play, and it funds
the rest.

---

## Change management and the clinician adoption problem

This is the part most teams underestimate. It gets a slide and it needs a workstream.

Clinicians, coders, investigators and care managers do not resist AI because they are change-averse.
They resist it because they are accountable for the decision and the tool has not earned their
trust. That is a rational position. Design for it.

What actually worked, each line earned:

| Problem                                  | What works                                                                                                                                                                                         |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **"I do not know why it said that."**    | Every output carries its evidence: the source document, the specific criteria matched, the passage cited. Unexplained output gets ignored by the people whose judgement you need.                  |
| **"It is extra clicks."**                | Integrate into the system they already use. A separate portal, however good, loses. If the capability adds steps to the workflow, net time saved can be negative even when the model is right.     |
| **"It is going to be used against me."** | Be explicit and truthful about what is measured and how. If output is used in performance review, say so. If it is not, say that and mean it.                                                      |
| **"It was wrong once."**                 | A single visible error costs more trust than a hundred correct outputs earn. Set the review threshold conservatively at launch and loosen it with measured performance, never the other way round. |
| **"Who is accountable?"**                | Say it plainly: the human. The AI drafts and retrieves; the clinician decides and signs. Document it in the workflow, not just the policy.                                                         |
| **"Nobody asked me."**                   | Involve the end users in design, and pilot with volunteers before mandating. The first cohort becomes the credibility channel.                                                                     |

The mechanics now built in by default: a **clinical or operational champion** from the user group,
not from IT; a **shadow mode** phase where the AI produces output nobody is required to act on, so
users can judge it at no risk; a **one-click feedback path** on every output, with users shown what
changed because of their feedback; and **published quality metrics** to the user group, including
the bad months. Publishing a bad month was the most reluctantly adopted mechanic and the one that
bought the most trust. Adoption is measured against a target — active users, usage per user,
override rate — not hoped for.

The override rate is the single most useful number to track. A very high override rate means the
capability is not good enough or not trusted. A near-zero override rate on a high-stakes workflow
means the human-in-the-loop step has become a rubber stamp, which is its own governance problem.
Watch both tails.

---

## The governance path

Governance is not the gate at the end. It is the path, and running it well is what makes speed
possible. The path below was designed here, and the review that approves cases onto it is chaired
directly.

The approach, in brief — the full framework is in [`../01-ResponsibleAI/`](../01-ResponsibleAI/):

- **Intake on day one.** Every use case registers before build. Intake captures the business owner,
  the benefit and baseline, the data involved, the decision affected, and the autonomy level.
- **Risk tiering on three factors:** decision impact, data sensitivity, autonomy. The tier
  determines how much scrutiny follows.
- **Six gates from intake to live monitoring**, each with a named owner and a required artifact.
- **Scrutiny scales to risk.** Low-risk use cases against pre-approved patterns move without a
  board. High-risk cases get full board review, independent validation and enhanced monitoring.
- **Evidence is reused.** The fairness testing harness, the monitoring stack and the control
  mappings serve every use case. Case number twenty does not rebuild case number one's controls.
- **Controls map once to NIST AI RMF, ISO/IEC 42001, HTI-1 (Predictive DSI, FAVES) and HIPAA**, so
  one implementation produces evidence for several audits.

> **Pattern — control-set mapping:** One control set mapped once to NIST AI RMF, ISO/IEC 42001,
> HTI-1 and HIPAA produces evidence for several audits at once, so scrutiny scales to risk instead
> of being rebuilt on every case.

That design is what moved approval from **12 weeks to 3**. The gain did not come from reducing
rigour — controls were added, not removed. It came from not re-litigating the same controls
on every case, and from front-loading the risk conversation to the point where acting on it is still
cheap.

---

## Sequencing: 90 days, 6 months, 12 months

```mermaid
timeline
  title Enterprise AI adoption roadmap
  section First 90 days
    Governance path live : Intake, risk tiering, model card template, approval gates
    Platform thin slice : Gateway, retrieval, evaluation harness, cost telemetry, audit logging
    Portfolio screened : Four-factor scoring on all candidates, stop and park decisions made
    Capability 1 in pilot : High value, low risk, high feasibility; baseline measured first
  section Months 4-6
    Capability 1 in production : Named operational owner, monitoring, adoption target
    First high-risk case through full review : Proves the governance path under load
    Patterns published : RAG pattern, human-in-the-loop pattern, evaluation pattern pre-approved
    FinOps in place : Per-use-case unit cost, token budgeting, model tiering and routing
    Talent plan executing : Applied AI and clinical informatics capability stood up
  section Months 7-12
    Scale on patterns : Fast-track low-risk cases; 3-4 capabilities concurrently in build
    Portfolio reporting : Quarterly to the executive committee on performance, risk and cost
    Drift and quality monitoring mature : Automated evaluation in CI, drift alerts, rollback tested
    Retirement discipline : Underperforming capabilities sunset, not quietly maintained
```

### First 90 days

The goal in the first 90 days is a working path, not a working model. What day 90 requires:
intake and risk tiering live, a thin platform slice in production, the full candidate portfolio
scored, and one capability in pilot with its baseline measured.

The first case is not the hardest or most visible one, even when senior stakeholders push for it.
Start with the one that proves the path and has a real consumer. The first capability's job is to
make the second one cheap.

### Months 4–6

Get capability one into production with a named operational owner, and take one high-risk case
through full board review. Publish the patterns that worked as pre-approved patterns. Stand up
per-use-case cost reporting now, while there is almost nothing to report. Retrofitting FinOps across
a portfolio that is already growing is several times the work of building it in early.

### Months 7–12

Scale on patterns. This is where the number of capabilities grows quickly, because the marginal cost
of a case against an approved pattern is a fraction of the first one. Add portfolio reporting to the
executive committee: performance, risk posture and investment decisions, quarterly.

And start retiring. By month twelve some capabilities will not be earning their run-rate. Sunsetting
them is how the portfolio stays credible with the committee funding it, and it is the discipline
almost nobody applies — a lapse shared here too, until a quarterly review meant defending a
capability already known not to be paying back.

---

## What this produces

| Measure                                  | Outcome                                                                             |
| ---------------------------------------- | ----------------------------------------------------------------------------------- |
| Generative AI capabilities in production | 25+ under one governance standard                                                   |
| AI approval time                         | 12 weeks → 3 weeks                                                                  |
| Prior authorization turnaround           | 5 days → 24 hours across 400K annual requests                                       |
| FWA false positives / recoveries         | −22% / lifted to $4M annually                                                       |
| Enterprise AI assistants                 | 6,000 active users, 35K conversations/month, 25% ticket deflection, 98% quality SLA |
| AI platform run-rate cost                | −40% (~$400K/yr)                                                                    |
| Engineering throughput / defect escape   | +45% / −30% with 1,200 engineers enabled                                            |

---

## How to use this asset

|                |                                                                                                                                                                                              |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Input**      | Candidate use-case list, business owners willing to commit to a number, data readiness assessment, compliance partner, platform budget                                                       |
| **Output**     | Scored and sequenced portfolio with stop/park/fund decisions, funding model, 90-day/6-month/12-month roadmap, adoption plan per capability                                                   |
| **Duration**   | 3–4 weeks to screen and sequence a portfolio; 12 months to the outcomes above                                                                                                                |
| **Pairs with** | [`../01-ResponsibleAI/`](../01-ResponsibleAI/), [`../02-GenAIUseCases/`](../02-GenAIUseCases/), [`../06-AIFinOps/`](../06-AIFinOps/), [`business-case-and-roi.md`](business-case-and-roi.md) |

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
