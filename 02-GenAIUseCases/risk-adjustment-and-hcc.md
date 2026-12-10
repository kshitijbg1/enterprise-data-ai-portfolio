# Risk Adjustment: Find the Evidence, Not the Code

**An HCC suggestion without evidence attached is a compliance liability wearing a revenue costume.
The whole design question in risk adjustment AI is which direction the system points a coder.**

**Challenge** — In risk adjustment the revenue incentive and the compliance obligation pull in
opposite directions, so a system built to "find more HCCs" quietly manufactures audit risk.

**Industry problem** — Risk adjustment coding: the revenue incentive to document more HCCs runs
opposite to the RADV compliance obligation, so a capture-maximizing system manufactures extrapolated
audit liability.

**Approach** — Suggest nothing without a pointer to the supporting clinical text, surface codes to
delete as readily as codes to add, submit nothing; a certified coder confirms every suggestion.

**Standard pattern** — Evidence-first extraction with citation grounding, abstention on thin
records, two-way (add and delete) review, and human-in-the-loop (HITL) with no auto-submit.

**Outcome** — Evidence-linked suggestions with no auto-submit, raising coder throughput without
raising RADV exposure (career outcome).

Risk adjustment is where payer AI gets ethically interesting, because the financial incentive runs
in one direction and the compliance obligation runs in both. More documented conditions means a
higher risk score and more revenue. So a system built to "find more HCCs" will find them, including
ones the record does not support, and the organization will not discover the problem until a Risk
Adjustment Data Validation audit does. The system designed here suggests nothing without a pointer to
the clinical text that supports it, surfaces codes that should be deleted as readily as codes that
should be added, and never submits anything. A certified coder confirms every suggestion.

> **Provenance.** These are career outcomes delivered with a client team. The client is anonymous by
> design. No client systems, proprietary code, or PHI appear in this repository. Anything runnable
> here uses synthetic data and public standards.

This use case reached the intake queue as a revenue programme with an AI attachment, and was run as
a compliance programme with a revenue consequence. The four design principles below were set here,
the first version of the evidence-packet schema was written hands-on, and delivery was directed with
the plan's coding leadership and its compliance officer as joint reviewers rather than as sign-off
at the end. Requests for a code-capture target came more than once and were declined every time. It
took the full board review path at the Responsible AI board chaired here, and its add-to-delete
ratio is reported to governance every quarter.

## The problem

**Chart review does not scale.** Under the CMS-HCC model a member's risk score is built from
diagnoses documented in a face-to-face encounter during the data collection year, mapped from
ICD-10-CM to HCCs, with hierarchies, trumping rules and disease interaction factors on top. Chronic
conditions must be re-documented every year. For a Medicare Advantage plan with a few hundred
thousand members, that means a very large number of charts and a finite number of certified coders.
Traditional retrospective chart chase samples: it targets members whose history suggests unconfirmed
conditions, requests records, and has coders read. The sampling is the weak point. Coders read the
charts someone decided to pull.

**Suspected-condition identification is a precision problem.** A member on metformin with no
documented diabetes HCC in the current year is a suspect. So is a member with a prior-year HCC for
chronic kidney disease, a current eGFR value in range, and no CKD diagnosis on any encounter. Both
are worth a coder's attention. Neither is a code. The gap between "this looks likely" and "this is
documented and supportable" is exactly where risk adjustment programmes get into trouble.

**Documentation gaps are the real finding.** Often the condition is genuinely present and being
treated, and the problem is that the progress note mentions it in a medication list rather than in
assessed-and-treated language. That is a provider education and documentation-improvement finding,
not a coding finding. The highest-integrity output of this kind of system is frequently "the
evidence is suggestive but not sufficient; this is a prospective documentation gap for the care
team", not a code to submit.

**RADV exposure sets the risk posture.** CMS audits by pulling medical records and checking whether
each submitted diagnosis is supported. Under the 2023 RADV final rule, CMS extrapolates audit
findings across the contract, beginning with payment year 2018. That changes the arithmetic
completely: an unsupported-code rate that was once a sampled nuisance is now a multiplier on a
contract-level repayment. A system that nudges toward unsupported codes is not a revenue
opportunity, it is an extrapolated liability.

## The design

Four principles, and they are ordered by how much they constrain the build.

**1. Evidence first. The code is a consequence.** The unit of output is an evidence packet, not an
HCC: the clinical text spans that mention or describe a condition, the encounter they came from, the
rendering provider, the date of service, whether the encounter type is acceptable for risk
adjustment, and only then the candidate ICD-10-CM code and the HCC it maps to under the model
version in force. If the evidence is weak, the packet is still produced, labelled as a documentation
gap, and the code suggestion is withheld.

> **Pattern — Citation grounding with abstention:** The unit of output is an evidence packet with
> resolvable citations; weak evidence yields a documentation-gap label, not a code, so the system
> abstains rather than nudges.

**2. MEAT and TAMPER are scored explicitly, per criterion.** Coders assess documentation against
MEAT (Monitored, Evaluated, Assessed or Addressed, Treated) or TAMPER depending on the plan's coding
policy. The system scores each element separately with its own citation rather than emit one
overall confidence number. A condition with a treatment plan and a medication adjustment documented
in the assessment is very different from a condition that appears only in a historical problem list,
and collapsing those into one score destroys the information a coder needs.

**3. Two-way review, as a design requirement.** The system flags submitted codes that the record
does not support, with the same rigour it applies to additions. This was a condition of the build,
not a feature added later to look responsible. One-directional review is a known enforcement
concern: a programme that only ever adds codes is, in effect, a revenue-maximizing instrument.
Deletes also protect against RADV extrapolation, which makes the compliance argument and the
financial argument point the same way.

> **Pattern — Two-way review:** Flag unsupported submitted codes with the same rigour as additions,
> so the system lowers RADV extrapolation exposure instead of becoming a one-directional
> revenue-maximizing instrument.

**4. Never auto-submit.** It was built with no path from model output to an encounter data
submission. A certified coder reviews every suggestion, confirms or rejects with a reason, and the
coder's decision is the submission. Enforced structurally, not by policy, because policies get
relaxed under quarter-end pressure and code does not.

> **Pattern — Human-in-the-loop (HITL):** No path runs from model output to an encounter submission;
> a certified coder confirms or rejects every suggestion with a reason, and that decision is the
> submission.

### Where the system sits in the workflow

| Review mode                | What the system does                                                                                                                | Who decides                                                                                         |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Retrospective chart review | Prioritizes which members and charts to pull, then pre-reads the pulled chart and produces evidence packets.                        | Certified coder confirms each code.                                                                 |
| Concurrent review          | Reads encounters as they land, surfaces supportable conditions the encounter documents but the claim did not code.                  | Coder confirms.                                                                                     |
| Prospective gap closure    | Produces a pre-visit summary of likely-present conditions needing re-documentation this year, with the evidence that suggests them. | Care team documents what they clinically find. The system never tells a clinician what to diagnose. |
| Submitted-code validation  | Re-reads the record behind already-submitted codes and flags unsupported ones.                                                      | Coder confirms the delete.                                                                          |

The prospective path is the one to be most careful with. A pre-visit summary that reads like a list
of codes to capture is pressure on a clinician's documentation. One that reads like "this member had
a CKD stage 3 diagnosis last year and current labs are consistent; if this remains an active
condition, please assess and document" is clinical support. The difference is wording, and the
wording is a compliance control. That template went to compliance, not just to product, and under
change control.

## Architecture

```mermaid
flowchart TB
    subgraph SRC[Sources]
        S1[Claims and encounters, X12 837]
        S2[EHR clinical notes and reports]
        S3[Pharmacy and lab results]
        S4[Prior-year HCC and RAF history]
        S5[Submitted encounter data, EDPS]
        S6[Member eligibility and enrolment]
    end

    subgraph LAKE[Governed lakehouse]
        S1 --> SIL[(Conformed member, encounter, claim models)]
        S3 --> SIL
        S4 --> SIL
        S5 --> SIL
        S6 --> SIL
        S2 --> DOC[(Clinical document store<br/>span-addressable, de-identified for eval)]
    end

    subgraph SUSPECT[Suspect identification, deterministic]
        SIL --> SUS[Suspect logic<br/>prior-year HCC not re-documented,<br/>medication without diagnosis,<br/>lab value without diagnosis,<br/>related-condition patterns]
        SUS --> PRI[Member prioritization<br/>likelihood x open gap x encounter availability]
    end

    subgraph READ[Evidence retrieval and extraction]
        PRI --> RET[Retrieval over the member's clinical record<br/>scoped to the data collection year]
        DOC --> RET
        RET --> T[Condition mention extraction<br/>with source spans]
        T --> MEAT[MEAT / TAMPER element scoring<br/>per element, each with its own citation]
        MEAT --> ENC[Encounter eligibility check<br/>face-to-face, acceptable provider type, DOS in year]
    end

    subgraph MAP[Coding and model mapping]
        ENC --> CODE[Candidate ICD-10-CM<br/>with specificity check]
        CODE --> HCC[HCC mapping<br/>model version pinned: V24 / V28]
        HCC --> HIER[Hierarchy, trumping and<br/>disease interaction resolution]
    end

    subgraph GUARD[Guardrails]
        HIER --> G1[Citation resolution, hard gate]
        G1 --> G2[Evidence sufficiency classifier<br/>supportable / documentation gap / unsupported]
        G2 --> G3[No-nudge check<br/>no code suggested without MEAT evidence]
        G3 --> PKT[(Evidence packet)]
    end

    subgraph HUMAN[Coder in the loop]
        PKT --> Q{Packet type}
        Q -->|supportable add| CA[Coder reviews add]
        Q -->|unsupported submitted code| CD[Coder reviews delete]
        Q -->|documentation gap| CDI[Clinical documentation improvement<br/>and provider education queue]
        CA --> DEC[Coder decision with reason code]
        CD --> DEC
    end

    DEC --> SUB[Encounter data submission<br/>coder-authored, adds and deletes]
    DEC -.reason codes.-> FB[(Feedback and eval store)]
    CDI -.-> FB
    FB -.-> EVAL[Eval harness, RADV-style self-audit, drift monitoring]

    classDef human fill:#1f4e79,stroke:#0d2a44,color:#ffffff
    class CA,CD,CDI,DEC human
```

<!--
> 🖼 **Figure 1 — The evidence packet as a certified coder sees it.** _(image to generate)_
>
> - **Type:** screenshot (UI mock, synthetic data only)
> - **Shows:** that the unit of output is evidence with citations, scored per MEAT element, and that
>   the coder — never the system — decides what is submitted.
> - **Contains:** a two-pane coder review screen. Header strip: member `SYN-10233`, data collection
>   year 2024, HCC model `V28 (pinned)`, packet type chip reading `Supportable add`. Left pane,
>   "Candidate condition": condition name "Chronic kidney disease, stage 3a", candidate code
>   `ICD-10-CM N18.31`, mapped `HCC 138`, encounter eligibility block showing three green ticks —
>   face-to-face, acceptable provider type, date of service in year. Below it a MEAT table, one row
>   per element, each with its own status and its own citation chip: Monitored = Met, chip
>   `Progress note 2024-05-12, p1`; Evaluated = Met, chip `Progress note 2024-05-12, p2`; Assessed =
>   Met, chip `Assessment and plan, p2`; Treated = Insufficient, no chip, amber. Right pane: the
>   cited note with the exact supporting sentence highlighted. Action bar: Confirm add / Reject with
>   reason / Route to documentation improvement. Below the main panes, a thin strip showing the
>   other two packet types the same queue carries —
>   `Unsupported submitted code → coder reviews delete` and
>   `Documentation gap → provider education queue` — with a counter labelled "add-to-delete ratio,
>   reported to governance quarterly". No Submit-to-CMS control anywhere on the screen.
> - **Style:** clean enterprise clinical application UI mock, flat vector, muted blue and grey tones
>   with green and amber status only, legible at 1600px wide, light background, no vendor logos, no
>   real member or provider names, watermark "illustrative mock, synthetic data".
> - **File:** `images/hcc-evidence-packet.png`
> - **Size:** 1600×900
-->

<!-- When the image exists, replace the spec block above with:
     <p align="center"><img src="images/hcc-evidence-packet.png" alt="Evidence packet as a certified coder sees it" width="900"></p> -->

Two implementation points. The HCC model version is pinned per payment year, because V24 and V28
differ in which ICD-10-CM codes map to an HCC at all and in the coefficients applied; reasoning
against the wrong version produces confidently wrong RAF arithmetic. And Unity Catalog governs
access to the clinical document store, so coder access, model service access and eval access are
three distinct grants with three distinct audit trails rather than one shared service principal.

## The compliance line, stated plainly

These are the lines drawn here, including the two that requests tried to move. This is the part to
put in front of a compliance officer first, because it is the part that decides whether the
programme is defensible.

- **No code suggestion without a resolvable citation to clinical text in an eligible encounter.**
  Not a probability, not an inference from a medication alone. A medication without a documented
  diagnosis is a documentation gap, and it is labelled as one.
- **No targets, no incentives, no ranked leaderboards on codes captured.** The moment a coder or a
  care team is measured on HCC capture volume, the system's suggestions become pressure. Requests
  for a capture target came more than once and were declined every time. The measures were coder
  accuracy and review throughput, never codes added.
- **Deletes are first-class and reported alongside adds.** The add-to-delete ratio trend is the
  programme's integrity metric, reported to governance every quarter.
- **The prospective output never names a diagnosis to make.** It presents evidence and prior history
  and asks the clinician to assess. The template wording is a controlled artifact under change
  control.
- **RADV-style self-audit, continuously.** Own extrapolation-style sampling runs against submitted
  codes, using the same standard of evidence CMS applies, with the unsupported-code rate treated as
  a production SLO rather than an audit-season exercise. Finding problems internally is cheaper than
  CMS finding them.
- **Model outputs are retained with their evidence.** If a code is challenged years later, the
  record and what the coder saw can be reconstructed.
- **High-risk tier, full board review.** Decision impact is financial and regulatory, data
  sensitivity is PHI, and the autonomy is deliberately low. It got the full review path in
  [`../01-ResponsibleAI/`](../01-ResponsibleAI/).

## Eval design

The gold standard was built by certified coders, dual-adjudicated, on a stratified sample of charts
with a third coder resolving disagreement. Inter-coder agreement on the gold set itself was a
finding worth reporting: experienced coders disagree more than people expect, which sets a realistic
ceiling on any agreement metric and should temper anyone quoting 95%-plus accuracy.

| Metric                              | What it measures                                                           | Why it matters                                                                                                          |
| ----------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Evidence citation accuracy          | Share of citations that resolve to text genuinely supporting the condition | The hard gate. A bad citation is worse than no suggestion, because it manufactures false confidence in a coder.         |
| Precision on supportable adds       | Of codes the system marks supportable, share a coder confirms              | The compliance metric. Tuned for at the explicit cost of recall.                                                        |
| Recall on coder-confirmed codes     | Of codes a coder found in the chart, share the system surfaced             | Reported, but never optimized ahead of precision.                                                                       |
| MEAT element agreement              | Per-element agreement with coder assessment                                | Catches the common failure where the condition is right and the documentation support is overstated.                    |
| Specificity-of-code agreement       | Whether the suggested ICD-10-CM specificity matches the documentation      | Over-specific coding is a RADV finding even when the condition is real.                                                 |
| Delete detection recall             | Share of unsupported submitted codes the system flags                      | The two-way integrity metric. Deliberately tracked as prominently as adds.                                              |
| Documentation-gap precision         | Share of gap flags a CDI reviewer agrees with                              | Drives the provider education channel, which is the durable fix.                                                        |
| Abstention rate and calibration     | How often the system declines, and whether it declines on the right cases  | Abstention is correct behaviour on thin records.                                                                        |
| Cohort-differential suggestion rate | Suggestion and confirmation rates across member cohorts                    | Fairness control. Differential capture across populations distorts risk scores and distorts care management downstream. |
| Self-audit unsupported-code rate    | Our own RADV-standard sampling of submitted codes                          | The number that actually predicts audit exposure.                                                                       |

## Outcome, framed honestly

Here is what the case study will and will not claim.

**What the case study will claim.** Coders spent their time reading evidence instead of hunting for it. The
chart-pull prioritization raised the hit rate of retrospective review, so the same coder capacity
covered a materially larger member population. The documentation-gap channel created a provider
education feedback loop that did not previously exist, which is the only fix that compounds. And the
delete channel found unsupported submitted codes that nobody was looking for, which lowered
extrapolated audit exposure. This capability was part of the **25+ GenAI capabilities** taken to
production under the Responsible AI approval path that cut time-to-approval from 12 weeks to 3.

**What the case study will not claim.** No RAF lift or revenue figure is quoted for this one. One
could be computed, and in a risk adjustment programme it would be the most misleading number
available. RAF moves for many reasons: population mix, model version changes between V24 and V28,
enrolment, provider documentation behaviour, and the completeness of the prior year's baseline.
Attributing a risk score change to an AI system is not defensible, and in a programme where the
incentive runs toward revenue, a revenue metric is precisely the wrong thing to put on a scoreboard.
The metrics worth being judged on are precision on supportable adds, the self-audit unsupported-code
rate, and the add-to-delete ratio.

That restraint is the point of the case study, not a caveat on it.

## Lessons learned

**Direction of pressure is the design.** Every meaningful choice in this system was about which way
it leans. Evidence-first output, no capture targets, two-way review, a prospective template that
asks rather than tells. Get those right and the technology is ordinary retrieval and extraction. Get
them wrong and the better the technology performs, the worse the outcome.

**The most valuable output was not a code.** It was the documentation gap. Codes are one payment
year. Teaching a provider group to document an assessed and treated chronic condition properly fixes
every year after. That reframing came from coders, not from the delivery team.

**Pin the model version or produce nonsense.** V24 and V28 differ enough that unpinned reasoning
produces plausible, wrong RAF arithmetic. The same discipline as policy versioning in
[prior authorization](prior-authorization.md).

**Coder disagreement is a real ceiling.** Measuring inter-coder agreement on the gold set was
uncomfortable and necessary. It stopped the programme from chasing an accuracy target that no human
panel could hit, and it reframed the goal as consistency and evidence quality rather than
correctness against a standard that is itself fuzzy.

**This design had to be defended upward, not only downward.** The business case handed over valued
the programme in RAF points. That metric was taken out and replaced with precision on supportable
adds, the self-audit unsupported-code rate and the add-to-delete ratio, which meant explaining to a
sponsor why the number that made the case look good was being removed. That conversation was the
hardest part of the programme and the one that decided whether the rest of it was honest.

**Compliance should write part of the prompt.** The prospective template wording was reviewed by
compliance and placed under change control. Treating prompt text as a regulated artifact sounds
excessive until you consider that it is the text that influences what a clinician documents.

## Related

- [Prior authorization](prior-authorization.md) — the same citation-and-abstention discipline,
  different decision.
- [HEDIS and CMS Stars](hedis-and-stars-quality.md) — the other side of the quality and revenue
  pair, with a stricter line on what a model may not touch.
- [Responsible AI governance framework](../01-ResponsibleAI/).
- [Lessons learned across the GenAI portfolio](lessons-learned.md).

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
