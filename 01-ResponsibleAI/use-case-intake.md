# Intake Is Where You Win or Lose the 12 Weeks

**Approval time is mostly waiting, not working. The intake instrument and the pattern library are
what remove the waiting.**

**Challenge** — Twelve-week AI approvals were almost entirely queue time, rework, and serial
hand-offs, not actual review effort.

**Industry problem** — governance intake and approval-cycle-time reduction without lowering the
standard.

**Approach** — A sharper 18-question intake, a published definition of done per tier, parallel
reviews off one shared record, a board SLA with a default outcome, and a pre-approved pattern
library that lets conforming use cases inherit approval.

**Standard pattern** — shift-left governance, pre-approved patterns (reference architectures),
parallel review, SLAs with default outcomes, risk tiering.

**Outcome** — Approval time cut from roughly 12 weeks to 3 (career outcome).

Ownership of the approval path this feeds meant answering for it when sponsors called governance
slow. The response was to time it rather than defend it. Pulling the last several approvals apart
gate by gate showed that almost none of the twelve weeks was review effort. It was queue time
waiting for a board that met monthly, rework because the team did not know what evidence would be
asked for, and serial hand-offs where privacy would not start until architecture finished. The
reviews themselves took a few days of real work spread over three months of calendar.

That diagnosis changed what got built. If the problem were reviewer capacity, the answer would have
been more reviewers. The problem was **sequencing and ambiguity**, so the work was a sharper intake,
a published definition of done per tier, reviews re-sequenced to run in parallel, a board chartered
with an SLA, and a pattern library that lets most use cases skip the board entirely. Those five
things, not a lighter standard, are where 12 weeks became 3. The intake form and the pattern library
below were written directly, question by question and pattern by pattern.

> **Provenance.** These are career outcomes from professional roles. The template and process below
> are an independent write-up, with no client names, client systems, proprietary forms, or PHI.

---

## Where the time went, and what each fix bought

This is the decomposition taken to the executive committee, because "governance is slow" is not a
problem you can get funded and "board queue time is the largest single block" is.

> **Pattern — Shift-left governance:** Moving the evidence requirements to intake, so teams build
> them during development instead of after, is what converts approval time from waiting into work
> the delivery team controls.

| Cause of delay                  | What was actually happening                                                                                          | Fix                                        | Mechanism                                                                                                                                                                   |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Queue time at the board         | Board met monthly. Miss the agenda cut-off and you wait four weeks for a thirty-minute slot.                         | Tiering plus delegated approval            | Only Tier 1 reaches the board. Tier 2 is approved by a named delegate. Tier 3 rides a pattern. The board's agenda shrinks to the cases that need it.                        |
| Rework loops                    | Teams brought what they thought was needed, were told what was actually needed, and went away for two weeks. Repeat. | Published definition of done per tier      | The evidence list is known at intake. Teams build it during development instead of after.                                                                                   |
| Serial reviews                  | Privacy waited for architecture, which waited for security, which waited for the data owner.                         | Parallel gates with a shared intake record | G2 and G3 run concurrently off the same record. Four reviewers, one artifact, one clock.                                                                                    |
| Re-litigating settled questions | Every team argued its own encryption model, its own logging model, its own grounding approach.                       | Pre-approved pattern library               | The pattern already answers them. You inherit the answer and the evidence.                                                                                                  |
| No clock on anyone              | Nobody was late because nothing was due.                                                                             | SLA per gate, with a default outcome       | A gate that misses its SLA escalates, and for Tier 3 a missed SLA auto-approves against the pattern. That last part is uncomfortable and it is also what made the SLA real. |

<!--
> 🖼 **Figure 1 — Where the twelve weeks went, and where the three weeks go.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** that approval time was almost entirely queue time, not review effort — the
>   decomposition that changed what I built, and the one slide that got the work funded.
> - **Contains:** two stacked horizontal stacked-bar timelines sharing one week axis running 0
>   to 12. Top bar labelled "Before" spans the full 12 weeks, segmented left to right with each
>   segment labelled and proportioned roughly as: "board queue time" (largest segment), "rework
>   loops", "serial review hand-offs", "actual review effort" (visibly the smallest segment, called
>   out with a leader line and the note "a few days of real work"). Bottom bar labelled "After"
>   spans 3 weeks on the same axis, segmented as: "tiering session", "parallel review window G2+G3",
>   "evidence build (team's clock)", "approval". Between the two bars, five short annotation arrows
>   pointing from the removed segments to the fix that removed each one: tiering and delegated
>   approval, published definition of done, parallel gates, pattern library, SLA with a default
>   outcome. A third much shorter bar beneath, labelled "Tier 3 on a pre-approved pattern — 3 days",
>   drawn at true scale against the same axis so the gap is obvious.
> - **Style:** clean enterprise chart, flat vector, muted blue and grey tones with one accent colour
>   used only for the "actual review effort" segment and the Tier 3 bar. Horizontal, generous
>   whitespace, legible at 1600px wide, light background, no vendor logos, no client names. Label
>   the axis "elapsed calendar weeks" so it cannot be read as effort.
> - **File:** `images/approval-time-decomposition.png`
> - **Size:** 1600×900
-->

When an image in this file exists, replace its spec block with:
`<p align="center"><img src="images/approval-time-decomposition.png" alt="Where the twelve weeks went" width="900"></p>`

The uncomfortable one is worth dwelling on, because it was a deliberate decision that had to be
lived with. A default-approve on a missed SLA for Tier 3 only works because Tier 3 is defined
narrowly and the pattern carries the controls. It is a forcing function on the governance function
itself, not a loophole for the delivery teams. If you are not willing to put a default outcome on
your own gates, your SLA is a wish.

> **Pattern — SLA with a default outcome:** A gate that auto-approves a conforming Tier 3 case on a
> missed SLA binds the governance function to its own clock, which is what makes the service-level
> commitment real rather than aspirational.

---

## The intake instrument

These are the eighteen questions, in four blocks, with the reason each one is on the form. Take the
question set as it is; the reasons are there so you can tell which ones you need. It should take a
sponsor and an architect an hour, not a week. If your intake form takes longer than the review it
feeds, you have built a gate that looks like a form — which is what the first version was.

### Block A — What and who

**A1. In one sentence, what does this system do and for whom?** _Why:_ It is the intended-use
statement. It goes verbatim into the model card, into the NIST AI RMF MAP evidence, and into the
HTI-1 purpose-of-the-intervention attribute. Every downstream out-of-scope decision is defined
against it. _Good:_ "Suggests candidate HCC-mappable diagnosis codes from clinical documentation for
a certified coder to validate before CMS submission." _Bad:_ "Uses AI to improve risk adjustment
accuracy and efficiency." That is a benefit, not a function. You cannot test it, and you cannot say
what is out of scope.

**A2. Who is accountable, by name, for this system in production?** _Why:_ One name, with budget and
the authority to turn it off. Not a team, not a committee. Most governance failures observed were
ownership failures wearing a technical costume. _Good:_ A named director with the use case in their
objectives. _Bad:_ "The AI platform team." That is who operates it, not who owns the decision it
makes.

**A3. What is the decision or action the output feeds, and what happens today without it?** _Why:_
The current-state baseline is both the business case and the safety floor. If you cannot describe
today's process, you cannot tell whether the model is better or whether the human review you are
promising is real. _Good:_ "Today a coder reads the chart unaided at roughly N charts per day; the
suggestion list changes the order of review, not the determination." _Bad:_ "Replaces manual
effort."

**A4. Who is harmed if it is wrong, and how would they find out?** _Why:_ Of the eighteen, this is
the one to keep if only one could be kept. It drives decision impact scoring, and the second half —
how would they find out — exposes silent harms that no other question surfaces: the member never
called, the provider quietly deprioritized. The second clause was added after an outreach use case
cleared review cleanly and nobody in the room could say who would complain if it was wrong. If the
answer is "they would not find out", that is a reason for tighter monitoring, not lighter. _Good:_
"A member with an open care gap is not contacted and does not know they were ranked low." _Bad:_
"Nobody, there's a human in the loop." See B4.

### Block B — Risk and oversight

**B1. Decision impact, data sensitivity, autonomy: score each 1 to 4 with a rationale sentence.**
_Why:_ This is the [tiering rubric](risk-tiering-rubric.md). The sponsor scores it; the challenge
stays with governance. Self-scoring was a design choice nearly not made, on the assumption that
sponsors would score themselves down. It forces them to read the levels, and the argument that
follows is where the real design constraints surface.

**B2. What data does it read, at what identifiability, and what is the permitted purpose?** _Why:_
Feeds G2. Under HIPAA this is minimum necessary and permitted-purpose analysis, and if it is a
limited data set or de-identified you need to say which standard you met and how. _Good:_ "Reads 7
named fields from the member eligibility table plus the plan benefit documents. Health care
operations. De-identification not applicable; identifiable PHI at inference, no training on PHI."
_Bad:_ "The claims lakehouse." A whole platform is not a data scope. This answer is the single most
common cause of a bounced G2, so the field list is now requested at intake rather than at the
privacy review, which moved a two-week loop to a ten-minute one.

**B3. Does it train, fine-tune, or otherwise persist on this data?** _Why:_ Reading PHI at inference
and training on PHI are different risk postures and different contractual questions. It also flags
vendor terms: a model endpoint that retains prompts for provider-side training is a different
conversation entirely.

**B4. Describe the human oversight: what does the reviewer see, who are they, how long do they have,
and what happens when they disagree?** _Why:_ "Human in the loop" on its own is worthless, and it is
treated as an unanswered question. Four specifics or it does not count as oversight at autonomy
level 2. _Good:_ "A licensed clinical reviewer sees the recommendation, the cited policy criteria,
the specific chart evidence, and a confidence band. Median review budget is X minutes against the
existing UM queue standard. Disagree is one click with a structured reason code that is logged and
reviewed weekly." _Bad:_ "Clinician reviews the output before it is finalized." Nothing in that
sentence is testable.

**B5. What is the rollback plan, and who can pull it without an approval chain?** _Why:_ Maps to
NIST AI RMF MANAGE 2.4 and is the thing people discover they do not have during an incident. A named
on-call role, a tested mechanism, and a stated blast radius. _Good:_ "Feature flag disables the
suggestion panel and reverts coders to unaided review. Platform on-call can pull it. Tested in the
last release." _Bad:_ "Roll back the deployment." That is a deployment plan, not a rollback plan,
and it does not help if the model is live and wrong rather than down.

**B6. Does the output allocate anything across people — a benefit, a resource, or scrutiny?** _Why:_
This is the fairness trigger. It is a better trigger than "is this a protected-class decision",
because it catches the quiet allocation cases like outreach targeting and investigation worklists
where nobody files a complaint.

**B7. What are the known failure modes you expect, before testing?** _Why:_ A rule of thumb, learned
from reviews that went badly: a team that cannot name three plausible failure modes has not thought
about the system hard enough. The pre-registered list is what G4 tests against. Requiring it before
any results exist also stops the post-hoc rationalisation of whatever the evals happen to show. This
question also gets at the label — if the label is a decision somebody made rather than an outcome,
the real failure mode is already baked in. See
[`bias-and-fairness-testing.md`](bias-and-fairness-testing.md).

### Block C — Build and evidence

**C1. Which pre-approved pattern does this match, and where does it deviate?** _Why:_ This is the
question on the form that saves the most time, and it did not exist for the first year. A clean
match collapses most of the remaining review. A deviation is fine, it just has to be named, because
the review can then be scoped to the deviation rather than to the whole system.

**C2. What is the evaluation set, where did it come from, and who labelled it?** _Why:_ No eval set,
no gate. Provenance matters because a golden set built by the same engineer who tuned the prompts
measures agreement with that engineer, not quality.

**C3. What are the proposed gate thresholds and the rationale for each number?** _Why:_ Thresholds
set after you see the results are not thresholds. See [`evaluation-gates.md`](evaluation-gates.md)
for how to set them defensibly.

**C4. What does it cost to run at expected volume, per unit of work?** _Why:_ This question was added
because the same platform's AI FinOps function showed cost pressure driving model downgrades and
autonomy increases on systems that had been approved on different evidence. Cost is a governance
concern, not just a finance one. Capturing per-use-case unit cost at intake is what made it possible
to refuse those changes later with a number rather than an opinion.

**C5. What is the monitoring plan, and is it instrumented before launch?** _Why:_ G6 does not open
after go-live. Monitoring that is "coming in the next sprint" never arrives, because the next sprint
is the next use case.

**C6. What are the third-party dependencies and their terms?** _Why:_ Model provider, retrieval
stack, guardrail service. Data retention, training on inputs, regional processing, subprocessors,
BAA status. This maps to NIST AI RMF GOVERN 6 and ISO/IEC 42001 Annex A.10, and for a HIPAA covered
entity or business associate the BAA question is binary.

### Block D — Scope boundaries

**D1. What is explicitly out of scope, and how is that enforced in the system?** _Why:_ The HTI-1
cautioned-out-of-scope-use attribute, and genuinely the most useful field in any model card.
Enforcement matters: out of scope in a document is a wish, out of scope in a classifier or a refusal
rule is a control. _Good:_ "Does not answer medical necessity questions. Enforced by a topic
classifier that routes those to a licensed reviewer, tested in the refusal suite with N adversarial
phrasings." _Bad:_ "Not intended for clinical use." Says so where, to whom, enforced how?

**D2. What populations or scenarios was it not validated on?** _Why:_ Honest generalization limits.
A model validated on commercial claims is not validated on Medicaid, and a grounding corpus of
current-year plan documents does not answer questions about last plan year.

**D3. What would make you turn this off?** _Why:_ A question worth asking early. At intake you get a
thoughtful answer. During an incident you get a negotiation. The answer becomes the alert threshold,
which means the team has already agreed to the condition that will take their system offline.

---

## The triage process

This is the flow that ran, with the committed SLAs. The SLAs are the part that bound the governance
function rather than the delivery teams, and that asymmetry was intentional.

```mermaid
flowchart LR
    SUB["Intake submitted"] --> COMP{"Complete and<br/>scorable?"}
    COMP -->|"No"| BACK["Returned same day<br/>with the specific gaps"]
    BACK --> SUB
    COMP -->|"Yes"| SCORE["Tiering session<br/>2 people, 30 min, within 2 business days"]

    SCORE --> T{"Tier"}

    T -->|"Tier 3 + clean<br/>pattern match"| PAT["Pattern attestation<br/>SLA: 3 business days<br/>Approver: RAI lead (delegated)<br/>Default on SLA breach: approved"]
    T -->|"Tier 3, deviates<br/>from pattern"| PARA
    T -->|"Tier 2"| PARA
    T -->|"Tier 1"| PARA

    PARA["Parallel review window<br/>G2 privacy and data + G3 design<br/>run concurrently off one record<br/>SLA: 10 business days"]

    PARA --> EV["G4 evidence build and eval run<br/>owned by the delivery team<br/>against the published definition of done"]

    EV --> APP{"Approval route"}
    APP -->|"Tier 2"| DEL["Delegated approver<br/>SLA: 5 business days"]
    APP -->|"Tier 1"| BOARD["Governance board<br/>fixed fortnightly cadence<br/>agenda cut-off 3 days prior"]

    PAT --> LIVE["Live under monitoring (G6)"]
    DEL --> LIVE
    BOARD --> LIVE
```

Three details carry most of the weight, and all three were changes to a process that already
existed:

- **Returned same day, with specifics.** An incomplete intake that sits for a week is a week lost.
  Same-day return with named gaps was a governance-side commitment — "A2 has no name and B2 names a
  platform instead of a field set" — and it is the cheapest acceleration available.
- **One record, four reviewers.** Four sequential reviews were collapsed into one. Privacy, data
  ownership, security, and architecture read the same intake record concurrently and comment in
  place. The hand-off was the delay, not the reading, which took longer to see than it should have
  because every individual reviewer was fast.
- **The evidence build is the team's clock, not governance's.** Once the definition of done was
  published, how fast G4 closes is up to the delivery team. That is the right incentive, and it
  moved the conversation with sponsors from "governance is slow" to "we need another week on evals".
  That is a much healthier argument, and one where governance was on the same side of the table.

---

## The pre-approved pattern library

This is the mechanism. Everything else is process hygiene; the pattern library is the structural
change, and it is the piece that inspires the most confidence — and the most regret for having built
it second.

A **pattern** is defined as a pre-approved combination of five things: a data class, a model and
serving pattern, an oversight design, an evaluation suite, and a monitoring baseline. Each pattern
went to the board once, with its full evidence package, for approval. After that, a use case that
conforms to the pattern **inherits the approval and the evidence** and only has to show conformance
plus its own eval run.

The eventual insight was that the expensive part of a review is not the use case. It is the
architecture underneath it, and that architecture is the same for the tenth grounded Q&A system as
for the first. Reviewing it ten times is waste. Reviewing it once and attesting nine times is not a
shortcut, it is the correct factoring of the problem, and it is the same instinct applied to
reference architectures on the data side.

> **Pattern — Pre-approved patterns (reference architectures):** Reviewing an architecture once and
> attesting conformance thereafter is the same reuse principle as a reference architecture — the
> expensive review is amortised across every use case that rides the pattern.

```mermaid
flowchart LR
    subgraph ONCE["Reviewed once, at the board"]
        direction TB
        P["Pattern<br/>versioned, owned"]
        E["Evidence package<br/>architecture · oversight design<br/>eval suite · monitoring baseline"]
        P --- E
    end

    ONCE ==>|"board approval"| INH["Inheritable<br/>approval"]

    INH --> R1["Rider 1"]
    INH --> R2["Rider 2"]
    INH --> RN["Rider n"]

    R1 --> A["Each rider shows only:<br/>conformance attestation<br/>+ its own eval run"]
    R2 --> A
    RN --> A

    A --> LIVE(["Live under<br/>monitoring"])

    P -.->|"material pattern change<br/>re-approves the pattern,<br/>re-runs every rider's evals"| INH

    classDef once fill:#e8eef5,stroke:#4a6a8a,color:#12202e
    classDef rider fill:#e8f0e8,stroke:#5a7a5a,color:#1a2a1a
    class P,E,INH once
    class R1,R2,RN,A rider
```

The dotted arrow is the part that keeps it honest. A pattern is not a one-time blessing; changing it
re-opens the pattern's own approval and forces every rider's evals to re-run in CI.

These are the five patterns written and approved. They covered the large majority of what came
through intake, which is the test of whether a pattern library is worth having.

| Pattern                                            | What it covers                                                                                                                                                 | Tier ceiling                       | What it pre-approves                                                                                                                                                                            | What you still must do                                                                                                                                                                               |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **P1 — Grounded internal Q&A, non-PHI corpus**     | Retrieval over published policy, guidelines, and internal non-PHI documentation. Internal users only.                                                          | Tier 3                             | Retrieval architecture, citation requirement, logging and retention, refusal behavior on out-of-corpus questions, cost guardrails                                                               | Declare the corpus and its owner. Run the pattern eval suite on your corpus. Confirm no PHI in the index.                                                                                            |
| **P2 — Member-facing grounded Q&A**                | Retrieval over plan documents plus the member's own eligibility and benefit record, answering the member directly.                                             | Tier 1 or 2, depending on autonomy | Grounding and citation architecture, PHI handling and session isolation, refusal and escalation design, standing jailbreak and prompt-injection suite, PHI-leakage probes                       | Groundedness and citation-accuracy evals on your corpus. Scope-boundary tests for clinical advice. Low-confidence escalation path. Fairness check on answer quality by language and literacy cohort. |
| **P3 — SME-in-the-loop recommendation on PHI**     | A recommendation with evidence citations, reviewed by a licensed or certified human before it has effect. Prior auth, UM, HCC coding, clinical review support. | Tier 1                             | PHI boundary and access model, reviewer UI contract (output, evidence, confidence, disagree path), disagree-reason logging, review-dwell-time monitoring, enhanced monitoring baseline          | Everything domain specific: eval set and clinical sign-off, fairness cohorts and floors, threshold rationale, out-of-scope enforcement, independent review of the eval design.                       |
| **P4 — Internal scoring and worklist ranking**     | Classical ML or gradient-boosted scoring over internal data, producing a ranked worklist that a human adjudicates. FWA, retention, prioritization.             | Tier 2                             | Feature store and lineage, training-serving skew checks, drift detection on inputs and scores, adjudication logging, calibration monitoring                                                     | Fairness testing on the allocation axes. Calibration-within-group. Threshold rationale tied to adjudication capacity.                                                                                |
| **P5 — Agentic coding assistant in a secure SDLC** | Code generation and agentic workflows on internal repositories, inside existing code review and CI controls.                                                   | Tier 3                             | Repository scoping and PHI-schema exclusions, secrets scanning on agent-authored diffs, provenance labelling, vendor terms including no-training-on-inputs, mandatory human review before merge | Confirm your repositories are in scope. Keep merge rights human. Report agent-authored defect escape rate separately.                                                                                |

**Governing a pattern.** Every pattern has an owner, a version, an eval suite held in the platform
repository, and a review date. Changing a pattern re-opens approval for the pattern, not for every
use case riding it, but every rider is notified and a material pattern change forces a re-run of the
rider's evals in CI. Patterns that nothing rode on were retired, because an unused pattern that
still looks approved is a trap, and one sat there for two quarters before it was caught.

**When not to use a pattern.** If the deviation is in the oversight design or the data class, do not
stretch the pattern. Those are the two dimensions the pattern's evidence actually rests on. A
request for a "P1 but with a bit of PHI" attestation was refused, because that is precisely how you
end up with an unreviewed Tier 1 system. The design rule: patterns should be easy to match and hard
to bend.

---

## Lessons learned

- **The intake form was too long for two revisions.** It started at over forty questions. Every one
  of them was defensible and the whole thing was unusable. Cutting to eighteen improved the answers,
  because people read all eighteen.
- **The pattern library should have come first.** The tiering rubric and the gates came first and
  the pattern library in the second year. The pattern library delivered more of the time saving
  than the rubric did. The rubric tells you how much review to do; the pattern library removes the
  review. If you are starting now, write two patterns before you write the policy.
- **Self-scoring was a better idea than expected.** The assumption was that sponsors would game
  their scores down. Mostly they over-scored themselves, because the levels read as a description of
  seriousness and nobody wants their project to look trivial. Either way the argument that follows
  is where the value is.

Next: [`evaluation-gates.md`](evaluation-gates.md) for the definition of done that intake points at,
and [`model-card-template.md`](model-card-template.md) for where the intake answers end up.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
