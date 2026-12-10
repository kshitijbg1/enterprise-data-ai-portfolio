# Responsible AI Governance for Healthcare, Built to Ship

**The hard part of enterprise healthcare AI is not building models. It is getting them into
production safely, and fast enough to matter.**

Most healthcare organizations have a backlog of AI ideas stuck in review. Not because the review is
wrong, but because every use case is treated as equally risky, every team rebuilds the same
controls, and the board that was meant to unblock work becomes the queue everyone waits in.
Experience on both sides of that queue informs what follows. The fix is not a lighter policy. It is
a governance system that scales scrutiny to risk, reuses evidence across use cases, and produces the
audit trail regulators expect as a by-product of building, not as a separate project at the end.

This folder is that system, written down. It is the framework built and run as the approval path
for an enterprise AI portfolio in a HIPAA-regulated payer environment: a three-factor risk tiering
model, six gates with named owners and required artifacts, a pre-approved pattern library, a model
card standard, a fairness testing method, automated evaluation gates that run in CI, and a crosswalk
that maps every control to the standards an auditor will actually ask about.

Ownership of the enterprise AI investment portfolio this governed — evaluating and sequencing
candidate use cases against value, feasibility, risk, and regulatory readiness — came with
establishing the Responsible AI framework that became the approval path for all of them. The tiering
rubric, the intake instrument, the model card standard and the crosswalk were authored directly,
then the platform team inside a 40-person organisation built the eval gates and card regeneration
into CI. The governance path was chaired, the board's SLA set, and AI portfolio performance, risk
posture, and investment decisions reported quarterly to the executive committee and a client
governance board.

The result, in practice: enterprise AI approvals moved from roughly **12 weeks to 3**, and more than
**25 generative AI use cases** reached production under a single, defensible standard.

> **Provenance.** These are career outcomes from professional roles, not results reproducible from
> this repository. Everything runnable or illustrative here is independent work built on synthetic
> data and public standards, with no client systems, proprietary code, client names, or PHI. See
> [Data & provenance](../00-Overview/README.md#data--provenance).

---

## The six gates

The path is designed as six gates, from intake to live monitoring. Each gate has one owner, one
required artifact, and one question it answers. A gate can only be closed by its owner, and the
artifact is the evidence. No artifact, no gate. That last rule was a deliberate choice and it was
not popular at first, because it removed the option of closing a gate on a verbal assurance in a
board meeting.

The important design choice is in the first gate: tiering decides how heavy the remaining five
gates are. A Tier 3 use case riding a pre-approved pattern clears G2 through G5 in days, because the
pattern already carries the evidence. A Tier 1 use case gets the full path, including board review
and enhanced monitoring. Same framework, very different weight. That is deliberate — scrutiny is a
budget, and spending it evenly across the portfolio is how you end up with neither speed nor safety.

Each node below carries the one question that gate answers. Owners and required artifacts are in the
table underneath, so the diagram stays readable.

```mermaid
flowchart TD
    IDEA["Use case idea<br/>business or clinical sponsor"] --> G1

    G1["G1 — Intake and tiering<br/>How much scrutiny does this need?"]
    G1 --> TIER{"Tier<br/>assigned"}

    TIER -->|"Tier 3 — low<br/>clean pattern match"| FAST["Pattern-based approval<br/>Does it conform, and do its evals pass?"]
    TIER -->|"Tier 2 — moderate"| G2
    TIER -->|"Tier 1 — high"| G2

    G2["G2 — Data and privacy clearance<br/>Is this data permitted for this use?"]
    G3["G3 — Design and oversight review<br/>Is the design safe and reversible?"]
    G4["G4 — Evaluation, fairness, red team<br/>Does it work, and for whom?"]
    G5["G5 — Release approval<br/>Who owns this decision, by name?"]
    G6["G6 — Monitoring and re-review<br/>Would it be approved again today?"]

    G2 --> G3 --> G4 --> G5
    FAST --> G6
    G5 --> G6

    G6 -->|"drift, incident, or<br/>material change"| G4
    G6 -->|"scheduled re-review"| G1
    G6 --> LIVE(["In production<br/>under monitoring"])

    classDef fast fill:#e8f0e8,stroke:#5a7a5a,color:#1a2a1a
    classDef full fill:#e8eef5,stroke:#4a6a8a,color:#12202e
    classDef term fill:#f0ece4,stroke:#8a7a5a,color:#2a2418
    class FAST fast
    class G1,G2,G3,G4,G5,G6 full
    class IDEA,LIVE term
```

Two paths leave G1, and the gap between them is the whole point. The green path is what most of the
portfolio takes; the blue path is what care and coverage decisions take.

<!--
> 🖼 **Figure 1 — The six-gate approval path.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** the full governance lifecycle on one page, with the fast pattern path visibly shorter
>   than the full path — the single picture that explains how 12 weeks became 3.
> - **Contains:** a left-to-right spine of six numbered gate blocks: G1 Intake and tiering, G2 Data
>   and privacy clearance, G3 Design and oversight review, G4 Evaluation fairness and red team, G5
>   Release approval, G6 Monitoring and re-review. Each block shows three stacked lines in small
>   type: the gate question, the owner, and the required artifact (use the "What each gate is really
>   for" table in this file for the exact wording). Above the spine, a short branch leaving G1
>   labelled "Tier 3 — pre-approved pattern" that bypasses G2–G5 and rejoins at G6, drawn visibly
>   shorter and in a contrasting accent colour. Below the spine, G2 and G3 shown as a bracketed pair
>   with the label "run in parallel, one shared intake record". A thin feedback arrow from G6 back
>   to G4 labelled "drift, incident, material change" and a second from G6 back to G1 labelled
>   "scheduled re-review". A footer strip of three SLA chips: "pattern attestation: 3 days",
>   "parallel review window: 10 days", "delegated approval: 5 days". No calendar or week numbers
>   beyond those three chips.
> - **Style:** clean enterprise architecture poster, flat vector, muted blue and grey tones with one
>   green accent for the fast path, generous whitespace, legible at 1600px wide, light background,
>   no vendor logos, no client names.
> - **File:** `images/six-gate-approval-path.png`
> - **Size:** 1600×900

When the image exists, replace the block above with:
`<p align="center"><img src="images/six-gate-approval-path.png" alt="The six-gate approval path" width="900"></p>`
-->

### What each gate is really for

| Gate                                  | Owner                                                       | Required artifact                                                                         | Hard stop condition                                                                                    |
| ------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **G1** Intake and tiering             | Responsible AI lead with the use-case owner                 | Intake record, tier score, risk rationale                                                 | Intended use is not stated in one sentence, or no named accountable owner                              |
| **G2** Data and privacy clearance     | Data governance office and privacy office                   | Data use record, minimum-necessary basis, de-identification determination, catalog grants | PHI used without a documented permitted purpose, or training on data the contract does not allow       |
| **G3** Design and oversight review    | Architecture review board                                   | Solution design, draft model card, human-oversight design, rollback plan                  | No rollback path, or "human in the loop" is asserted without specifying what the human sees and can do |
| **G4** Evaluation, fairness, red team | ML engineering with clinical or domain SME                  | Eval report, fairness report, adversarial and PHI-leakage results                         | Any hard-stop eval gate fails, or a subgroup falls below its performance floor                         |
| **G5** Release approval               | AI governance board (Tier 1) or delegated approver (Tier 2) | Signed release record, residual risk acceptance                                           | Residual risk not accepted by a named person with the authority to accept it                           |
| **G6** Monitoring and re-review       | Platform operations with the use-case owner                 | Live monitoring, drift and incident log, re-review date, regenerated model card           | Monitoring is not instrumented before traffic is routed                                                |

Two rules make this work in practice, both added after watching the first version fail:

- **Gates run in parallel where they can.** G2 and G3 were re-sequenced to overlap so privacy does
  not wait for architecture. Running them serially was most of the original 12 weeks, and nobody had
  designed it that way — it was just the order the hand-offs happened to fall in.
- **The board has an SLA.** It was chartered with a fixed cadence, a published agenda cut-off, and a
  default outcome if the board does not meet. Putting a default outcome on the governance board
  itself was the uncomfortable part and the part that made the SLA real. A governance board without
  an SLA becomes the bottleneck it was created to remove. That is the single most common failure in
  this space.

<!--
> 🖼 **Figure 2 — A use case moving through the gates.** _(image to generate)_
>
> - **Type:** animation (GIF/MP4)
> - **Shows:** that the framework is a clock, not a checklist — where time is actually spent, and
>   how much of it the Tier 3 pattern path removes. **Motion beats:** (1) A single token labelled
>   "use case" enters at G1 on the six-gate spine from Figure 1; a tier badge resolves on it reading
>   "Tier 1". (2) The token advances to G2 and G3, which light up _simultaneously_ rather than in
>   sequence, with a bracket label "parallel". (3) It advances to G4, which pulses while four small
>   artifact chips fill in one by one: eval report, fairness report, adversarial results, PHI probe.
>   (4) One chip turns red — "fairness floor breach" — and the token is pushed back to a holding
>   position above G4 labelled "promotion blocked". (5) The chip turns green, the token resumes to
>   G5, where a signature line and the label "named approver" appear. (6) The token settles into G6
>   and a small monitoring sparkline starts running. (7) Final beat: the loop replays compressed,
>   with a second token labelled "Tier 3 — pattern match" taking the short branch from G1 straight
>   to G6 and arriving while the first token is still at G3. Hold on both tokens at G6 to end.
> - **Contains:** an elapsed-day counter in the corner that advances with each beat, and a
>   persistent legend showing the two path colours. No real dates, no client names, no dashboard
>   screenshots.
> - **Style:** same palette and geometry as Figure 1 so the two read as one system. Flat vector, no
>   3D, no bounce easing — steady linear motion. Loop cleanly. 12–18 seconds.
> - **File:** `images/use-case-through-gates.gif`
> - **Size:** 1600×900
-->

---

## Tiering, in one paragraph

Risk is scored across three factors: **decision impact** (what happens to a person if the output is
wrong), **data sensitivity** (what the system touches and what it can emit), and **autonomy** (how
much of the decision it makes without a human). Each is scored 1 to 4, the total maps to a tier, and
a short list of overrides can force Tier 1 regardless of score. Tier 1 is the highest risk, which is
the opposite of how some teams read it, so that statement leads the rubric's first line — added
after the third meeting where someone had it backwards. The full rubric, the override list, and six
worked healthcare examples are in
[`risk-tiering-rubric.md`](risk-tiering-rubric.md).

## Built to the standards that matter

Every control is mapped to NIST AI RMF 1.0, ISO/IEC 42001:2023, HTI-1 Predictive DSI transparency
and the FAVES principles, and the HIPAA Security and Privacy Rules. For a payer, the NAIC model
bulletin on insurer use of AI and the CMS Medicare Advantage rules on utilization management also
bind directly, and those are in the crosswalk too — added late, because they were the last two
anyone raised.

The point of the crosswalk is not compliance theatre. It is that **one implementation produces
evidence for several audits at once**. A model card that CI regenerates on every promotion satisfies
an ISO 42001 technical documentation control, a NIST AI RMF transparency subcategory, and most of
the HTI-1 source attribute list, from a single artifact that engineers already maintain. Where a
mapping is an approximation rather than a literal requirement, it is marked as such, because the
risk and audit colleagues who used this trusted it more for the caveats than for the coverage.

---

## What is in this folder

Each of these is an instrument built and used in production, written up to take and adapt. The
rubric, the intake questions, the card template and the gate config are meant to be lifted. The
reasoning behind each design choice is there so you can tell which parts will not fit your context.

| File                                                                       | What it gives you                                                                                                                                                                                                                                                  |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`risk-tiering-rubric.md`](risk-tiering-rubric.md)                         | The three-factor scoring rubric with level definitions, tier-to-obligation mapping, Tier 1 overrides, and six worked healthcare examples with scores and reasoning.                                                                                                |
| [`use-case-intake.md`](use-case-intake.md)                                 | The intake template question by question, with why each question exists and what a good versus bad answer looks like, the triage process and SLAs, and the pre-approved pattern library that is the real mechanism behind 12 weeks to 3.                           |
| [`model-card-template.md`](model-card-template.md)                         | The model and system card standard for both classical ML and LLM-based systems, plus one fully worked card on a synthetic use case.                                                                                                                                |
| [`bias-and-fairness-testing.md`](bias-and-fairness-testing.md)             | How to actually test fairness in healthcare AI: cohort construction on synthetic data, which metric to use when, the healthcare-specific traps, the mathematical conflicts between fairness metrics, and the escalation ladder when a model fails a fairness gate. |
| [`evaluation-gates.md`](evaluation-gates.md)                               | The automated eval gates that run in CI and block promotion, for classical ML and for LLM systems, with threshold-setting method, flaky-eval handling, waiver policy, a sample gate config, and the promotion flow.                                                |
| [`control-to-regulation-crosswalk.md`](control-to-regulation-crosswalk.md) | Every control in the framework mapped to NIST AI RMF, ISO/IEC 42001, HTI-1 and FAVES, HIPAA, and the payer-specific rules, with explicit notes on where the mapping is approximate.                                                                                |
| [`lessons-learned.md`](lessons-learned.md)                                 | What worked, what did not, and what to do differently. The politics of tiering, board SLAs, model card rot, the emptiness of "human in the loop", shadow AI, and why evals are the real governance artifact.                                                  |

## How to read this, by role

- **CIO or CDAO:** this README, then [`lessons-learned.md`](lessons-learned.md). That is the honest
  version of what this costs and what it returns.
- **Enterprise or solution architect:** [`risk-tiering-rubric.md`](risk-tiering-rubric.md) then
  [`evaluation-gates.md`](evaluation-gates.md). Those two files are the design contract.
- **Risk, privacy, or compliance:**
  [`control-to-regulation-crosswalk.md`](control-to-regulation-crosswalk.md) first, then
  [`model-card-template.md`](model-card-template.md) as the evidence format.
- **ML or platform engineer:** [`evaluation-gates.md`](evaluation-gates.md) and
  [`bias-and-fairness-testing.md`](bias-and-fairness-testing.md). Everything else is downstream of
  what your CI actually blocks on.

## What this framework does not do

Requests to extend this framework past these edges came up more than once, and declining was part
of the job. Being clear about the edges matters more than claiming coverage.

- **It is not a substitute for clinical validation.** If a model informs diagnosis or treatment, you
  need clinical evidence and, depending on claims and function, a regulatory pathway. Governance
  tells you whether you have that evidence. It does not create it.
- **It does not decide whether the use case is worth doing.** Value and feasibility are a separate
  portfolio decision. Governance answers "is it permitted, and under what conditions", not "should
  it be done".
- **It assumes a platform underneath it.** Tiering and gates are cheap talk without a catalog that
  can enforce access, a CI system that can block a promotion, and monitoring that can detect drift.
  If you do not have those, build them first.
- **It does not scale down well below a handful of use cases.** For two or three models, this is
  overhead. The framework pays for itself at portfolio scale, where the reuse of evidence across use
  cases is where the time actually comes from.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
