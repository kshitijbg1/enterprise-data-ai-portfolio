# HEDIS and Stars: The Model Feeds the Measure, It Never Is the Measure

**NCQA-certified measure logic is deterministic, audited, and off limits. So the only places AI can
sit in a quality programme are upstream of the numerator and downstream of the rate. Both are worth
a lot.**

**Challenge** — A HEDIS rate is computed by certified, audited logic, so a language model can never
decide whether a member is in a numerator — yet the manual work around it is large.

**Industry problem** — Regulated quality measurement: NCQA-certified HEDIS logic and CMS Stars rates
are deterministic and audited, so AI can only sit upstream of the numerator or downstream of the
rate.

**Approach** — Leave the certified logic untouched; use GenAI for chart-abstraction assist upstream
and gap prioritization downstream, behind guardrails.

**Standard pattern** — Unstructured-to-structured extraction with audit-grade provenance,
abstention, human-in-the-loop (HITL) abstraction, and expected-value prioritization.

**Outcome** — Chart-abstraction effort cut while the certified measure logic and audit posture
stayed untouched (career outcome).

Quality measurement is the most rule-bound workload in a health plan. A HEDIS rate is computed by
logic that has been certified against NCQA's specification, validated by a licensed audit
organization, and submitted through IDSS with a Roadmap documenting every data source. A Star
Ratings point is worth real money through the quality bonus payment and rebate percentage. Nobody is
going to let a language model decide whether a member is in a numerator, and nobody should.

That constraint is clarifying rather than limiting. The expensive, manual, unstructured work in a
quality programme is not the measure calculation. It is getting clinical evidence into a form the
certified logic can consume, abstracting charts for hybrid and medical-record review, and deciding
which of 60,000 open gaps to chase with a finite outreach budget. All three are legitimate AI
targets.

> **Provenance.** These are career outcomes delivered with a client team. The client is anonymous by
> design. No client systems, proprietary code, or PHI appear in this repository.

This capability was designed and delivered end to end, and the first artifact produced was the
allowed and not-allowed table below, signed by the plan's quality leadership and its audit liaison
before any architecture existed. Requests to put a model inside numerator determination came more
than once and were declined every time. What was built instead sits either side of the certified
engine: an extraction pipeline that turns faxed and scanned clinical evidence into supplemental data
with audit-grade provenance, and a gap prioritization model that ranks by expected Star impact
rather than measure weight. The delivery team was led directly, with the audit liaison brought into
design review rather than into acceptance.

## How a measure is actually computed

Worth stating precisely, because the AI design follows from it.

**Eligible population and denominator.** Age, continuous enrolment with allowable gaps, product
line, anchor date, and for some measures an event or diagnosis criterion. Built from enrolment and
claims data. Entirely deterministic.

**Numerator.** Evidence that the required service happened in the required window, identified
through the measure's value sets: CPT, HCPCS, ICD-10-CM, ICD-10-PCS, LOINC, CVX, SNOMED CT, and for
pharmacy measures NDC. The HEDIS Value Set Directory defines exactly which codes count. Also
deterministic, and the determinism is the point: two plans running the same spec on the same data
must get the same rate.

**Exclusions.** Required exclusions (hospice, palliative care, death, certain conditions) and
optional exclusions (advanced illness and frailty combinations, for example). These are where
measure logic gets genuinely complicated, and they are also where plans most often get audit
findings, because the logic is nested and the value sets are large.

**Administrative versus hybrid versus ECDS.** Administrative measures compute from claims and
enrolment alone. Hybrid measures permit a systematic sample of the eligible population, usually 411
members, where the plan may supplement claims evidence with medical record abstraction for members
who did not hit the numerator administratively. ECDS measures (Electronic Clinical Data Systems)
require structured electronic clinical data and are the direction NCQA is pushing, retiring hybrid
measures over time. Prenatal and Postpartum Care, Childhood Immunization Status and Weight
Assessment and Counseling are familiar hybrid or recently-transitioned examples.

**Supplemental data has two tiers, and the distinction matters enormously.** Standard supplemental
data comes from a system-generated feed, such as a lab result interface, an immunization registry,
or an HIE extract, and carries a defined provenance. Non-standard supplemental data comes from
medical record abstraction and must undergo primary source verification during the audit. Auditors
scrutinize non-standard supplemental data closely, and an unverifiable source gets the whole data
stream excluded. Any AI touching this path has to produce audit-grade provenance or it produces
nothing usable.

**Stars layers on top.** Part C and Part D measures, many HEDIS-derived, plus CAHPS survey measures,
HOS, pharmacy adherence measures computed as proportion of days covered, and administrative
measures. Weights differ by measure category, cut points move year to year based on the distribution
of plan performance, and recent policy changes have reduced the weight on patient experience
measures and are introducing a health equity index in place of the reward factor. The operational
consequence: a plan cannot just improve rates, it has to improve them relative to a moving cut point
it cannot see until after the fact.

## Where AI is allowed to sit, and where it is not

This table was the first artifact of the project, written before any architecture and signed by the
plan's quality leadership and its audit liaison. It is the line that requests tried to move and that
held.

| Function                                                                                   | AI allowed?                  | Why                                                                                                                            |
| ------------------------------------------------------------------------------------------ | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Eligible population and denominator construction                                           | **No**                       | Certified deterministic logic. Auditable, reproducible, and already correct.                                                   |
| Numerator compliance determination                                                         | **No**                       | Certified against the measure spec and value sets. A probabilistic numerator is an audit failure and a rate nobody can defend. |
| Exclusion logic                                                                            | **No**                       | Certified, and the highest-scrutiny part of an audit.                                                                          |
| Rate calculation and IDSS submission                                                       | **No**                       | Certified software, audited process.                                                                                           |
| Value set interpretation or expansion                                                      | **No**                       | The Value Set Directory is the specification. A model suggesting that a code "should" count is a path to a finding.            |
| Normalizing unstructured clinical data into coded, structured facts for supplemental feeds | **Yes, with provenance**     | The fact becomes an input to certified logic, carrying source document, date and code. The logic still decides.                |
| Hybrid and medical-record abstraction assist                                               | **Yes, abstractor confirms** | Pre-locates candidate evidence in the chart. A trained abstractor makes every determination.                                   |
| Gap identification and outreach prioritization                                             | **Yes**                      | Not a measure computation. Downstream of the rate, upstream of operations.                                                     |
| Member and provider outreach content drafting                                              | **Yes, with review**         | Communication, not measurement. Needs readability and compliance review.                                                       |
| Provider gap-closure summaries for care teams                                              | **Yes**                      | Clinical operations support.                                                                                                   |
| Explaining measure definitions to staff                                                    | **Yes**                      | Internal knowledge retrieval. The specs are long and staff questions are endless.                                              |
| Reconciling rate movement and investigating drops                                          | **Yes, as analyst assist**   | Explaining a number is not computing it.                                                                                       |

The line is simple to state and was repeated in every design review: **the model produces facts and
priorities; certified logic produces rates.** Every architecture decision below falls out of that
sentence.

That line is a deployment boundary before it is a design principle, which is the only form of it
that survives contact with a delivery schedule:

```mermaid
flowchart TB
    subgraph AIZ[AI zone, model serving]
        EX[Extraction and<br/>terminology binding]
        AB[Abstraction assist]
        PR[Gap prioritization<br/>and drafting]
    end

    subgraph GOV[Governed data zone, the only way in]
        FACTS[(Structured facts,<br/>audit-grade provenance)]
        SUPP[(Supplemental intake,<br/>standard and non-standard<br/>flagged separately)]
    end

    subgraph CERT[Certified zone, no model dependency]
        ENG[NCQA-certified<br/>measure engine]
        RATE[(Measure rates)]
        IDSS[Audit, Roadmap, IDSS]
    end

    EX --> FACTS
    AB --> FACTS
    FACTS --> SUPP
    SUPP --> ENG
    ENG --> RATE
    RATE --> IDSS
    RATE --> PR
    AIZ -. no direct call path, no credential .-x ENG

    classDef nocode fill:#6b2737,stroke:#3d1620,color:#ffffff
    class ENG,RATE,IDSS nocode
```

Facts enter the certified zone one way, through governed supplemental intake, and rates come out the
other side. The crossed edge is the control: nothing in the AI zone can call the measure engine or
holds a credential for it, so the boundary is not a rule someone can relax under schedule pressure.
Rates flow back out to prioritization, which is reading a published number, not touching the logic
that produced it.

> **Pattern — Guardrails:** Enforce the model / certified-logic boundary in deployment topology — no
> model dependency, no network route to the engine — so it cannot be relaxed under schedule
> pressure.

## Architecture

```mermaid
flowchart TB
    subgraph SRC[Sources]
        A1[Claims and encounters, X12 837]
        A2[Enrolment and eligibility, X12 834]
        A3[Pharmacy claims, NDC]
        A4[Lab feeds, LOINC]
        A5[Immunization registry, CVX]
        A6[HIE and EHR clinical extracts]
        A7[Unstructured: notes, discharge summaries, faxed results]
    end

    subgraph LAKE[Governed lakehouse]
        A1 --> CONF[(Conformed member, claim, pharmacy, clinical models)]
        A2 --> CONF
        A3 --> CONF
        A4 --> CONF
        A5 --> CONF
        A6 --> CONF
        A7 --> DOCS[(Clinical document store, span-addressable)]
    end

    subgraph AI1[AI upstream: unstructured to structured]
        DOCS --> X1[Document classification and date resolution]
        X1 --> X2[Clinical fact extraction<br/>result, value, unit, date, performing provider]
        X2 --> X3[Terminology binding<br/>LOINC, CVX, SNOMED CT, CPT, ICD-10-CM]
        X3 --> X4[Guardrails: citation resolution,<br/>date plausibility, unit sanity, abstain on ambiguity]
        X4 --> PROV[(Structured facts with<br/>audit-grade provenance)]
    end

    subgraph CERT[Certified measure engine, no AI]
        CONF --> ENG[NCQA-certified measure logic<br/>Value Set Directory pinned to measure year]
        PROV --> SUPP[Supplemental data intake<br/>standard and non-standard, flagged separately]
        SUPP --> ENG
        ENG --> DEN[(Denominator)]
        ENG --> NUM[(Numerator)]
        ENG --> EXC[(Exclusions)]
        DEN --> RATE[(Measure rates)]
        NUM --> RATE
        EXC --> RATE
        RATE --> IDSS[Audit, Roadmap and IDSS submission]
    end

    subgraph AI2[AI in the hybrid path]
        ENG --> SAMP[Hybrid systematic sample]
        SAMP --> CHASE[Chart retrieval]
        CHASE --> ABS[Abstraction assist<br/>locate candidate evidence, cite page and span]
        DOCS --> ABS
        ABS --> ABSG[Guardrails: no determination,<br/>evidence only, abstain when unclear]
        ABSG --> HUM[Trained abstractor decides]
        HUM --> SUPP
        HUM --> MRRV[Medical record review validation evidence pack]
    end

    subgraph AI3[AI downstream: gaps and outreach]
        RATE --> GAP[Open gap set per member and measure]
        GAP --> PRIOR[Prioritization model<br/>cut-point sensitivity x measure weight x<br/>closure likelihood x days remaining x contactability]
        PRIOR --> ACT[Outreach and care-team work queues]
        ACT --> DRAFT[Member and provider communication drafting<br/>readability and compliance reviewed]
        GAP --> PSUM[Provider panel gap summaries]
    end

    HUM -.abstractor overrides.-> FB[(Feedback and eval store)]
    ACT -.closure outcomes.-> FB
    FB -.-> EV[Eval harness and drift monitoring]

    classDef human fill:#1f4e79,stroke:#0d2a44,color:#ffffff
    classDef nocode fill:#6b2737,stroke:#3d1620,color:#ffffff
    class HUM,MRRV human
    class ENG,DEN,NUM,EXC,RATE,IDSS nocode
```

The dark block in the middle is the certified engine. Nothing probabilistic crosses into it, and
that is enforced by deployment topology rather than by a coding standard: the engine has no model
dependency and no network route to one. What crosses in is structured facts with provenance, which
is exactly what a lab interface or an immunization registry feed also provides. The AI is,
architecturally, just another supplemental data source that happens to read documents instead of
parsing an HL7 message.

## Where the effort actually went

**Unstructured to structured was the biggest win.** A large volume of clinical evidence arrives in
forms the certified engine cannot read: a faxed retinal exam result, a scanned colonoscopy report, a
discharge summary, a specialist letter. Historically these were either abstracted manually or simply
lost, and a lost result is a measure gap that was clinically closed and administratively open.
Extracting the result, binding it to a LOINC or CPT code, resolving the service date, and submitting
it as supplemental data with a resolvable citation turned invisible care into countable care. No
measure logic was touched. The rate moved because the data got more complete. Shipping went one
document type at a time, starting with clean lab PDFs and finishing with faxed scans, because the
quality curve across document types is steep and the auditor needed to see the easy cases first.

> **Pattern — Unstructured-to-structured extraction:** Turn faxed and scanned clinical evidence into
> coded, cited supplemental facts with audit-grade provenance, so certified logic — untouched —
> simply reads a more complete data set.

The audit constraint shaped this heavily. Each extracted fact carries the source document
identifier, page, span, service date, performing provider and the code binding. When an auditor asks
for primary source verification on a non-standard supplemental record, the evidence is one click
away. The pilot covered a small set of document types and brought the auditor into the design
conversation early, which is the only sane sequence. An abstraction pipeline the auditor rejects in
June of the reporting year is a catastrophe.

**Hybrid abstraction assist, carefully scoped.** For hybrid measures the system reads the retrieved
chart and locates candidate evidence, with page and span, for each numerator element the abstractor
is looking for. It was designed with two abstractors in the room and kept out of the
determination entirely. It does not say compliant or non-compliant. It says "here are the three
places in these 180 pages that look relevant, and here is why". Abstractors made every
determination, and the system was measured on how often it put the right page in front of them,
never on whether it agreed with them. Abstraction time per chart fell substantially; determination
authority did not move at all. Medical record review validation passed, because the evidence trail
was better than handwritten abstraction notes.

> **Pattern — Human-in-the-loop (HITL):** The system locates candidate evidence with page and span
> and makes no determination; a trained abstractor decides every numerator element, and the system
> is scored on surfacing the right page, never on agreeing.

**Gap prioritization is a different kind of problem.** Sixty thousand open gaps and an outreach
budget that covers a fraction of them. A ranking by measure weight was replaced with one by expected
Star impact, which means combining measure weight, the plan's distance from the next cut point on
that measure, the probability this specific member's gap closes if contacted, the channel they
respond to, and how many days remain in the measure year. A member two weeks from aging out of a
measure denominator, with a scheduled visit, on a measure where the plan is 0.4 points below a cut
point, is worth ten calls to a member on a measure already comfortably above the next threshold.

This part is mostly classical modelling, not GenAI. Where GenAI contributed was in the provider-
facing output: a care team does not want a spreadsheet of 340 gaps, they want a per-panel summary
that says which members to see, what is open, and what evidence is already on file so nobody
re-orders a test that was done in March and arrived by fax.

Seasonality is easier to see than to describe, so here it is as a calendar. The shipping windows are
the ones releases are held to; the measure-year and submission dates are fixed by the programme.

```mermaid
gantt
    title Measure year, and the window where it is safe to ship
    dateFormat YYYY-MM-DD
    axisFormat %b
    todayMarker off
    section Shipping windows
    Safe window for system change        :done, s1, 2024-01-01, 182d
    Rising risk, change control tightens :active, s2, 2024-07-01, 92d
    Freeze, do not ship                  :crit, s3, 2024-10-01, 92d
    section Operations
    Gap closure outreach, value rises toward year end :o1, 2024-01-01, 365d
    Measure year closes                               :milestone, m1, 2024-12-31, 0d
    section Close and submit
    Hybrid chart chase and abstraction  :c1, 2025-01-01, 90d
    Audit, Roadmap and IDSS submission  :c2, 2025-04-01, 60d
```

**Measure-year pressure is the operating reality.** A measure year closes on 31 December and
submission follows in the spring. Everything is seasonal. Gap closure capacity in November is worth
far more than in February, chart chase capacity in the first quarter of the following year is the
binding constraint on hybrid performance, and any system change after about September is too risky
to make. That lesson came from letting a change through in the autumn on an earlier release and
spending the close managing risk instead of improving a rate. Any quality AI programme should ship
in the first half of the measure year or wait for the next one. Shipping into the close is how an
audit finding gets made instead of a rate improvement.

## Guardrails

- **No AI in certified logic.** Enforced by architecture. The measure engine has no model dependency
  and no network path to one.
- **Provenance on every extracted fact.** Source document, page, span, date, provider, code binding.
  An unresolvable citation means the fact is dropped, not flagged.
- **Standard and non-standard supplemental data tagged separately** and reported separately, so the
  audit can treat them differently, as it must.
- **Abstraction assist makes no determinations.** Output is evidence location plus rationale. Schema
  prevents a compliance verdict field from existing.
- **Value Set Directory and measure spec pinned to the measure year.** Reasoning against the wrong
  year's spec is as bad as reasoning against the wrong HCC model version.
- **Abstain on ambiguity.** Illegible scans, missing dates, conflicting results route to a human
  rather than guessing. Date ambiguity is the most common abstention trigger and the one most likely
  to cause a wrong numerator if guessed.
- **Equity review on prioritization.** An outreach model optimized purely for closure likelihood
  will systematically deprioritize the members who are hardest to reach, which is the population the
  plan most needs to reach and, with a health equity index entering Star Ratings, the population the
  methodology increasingly rewards reaching. The ranking was constrained so that hard-to-reach
  cohorts retain an allocated share of outreach capacity rather than competing purely on expected
  yield. It costs measured closure rate, and the same call is worth making again. Reported to
  governance as outreach coverage parity across cohorts.
- **Communication content reviewed.** Member-facing drafts pass readability and compliance review
  before any channel sends them.

## Metrics

<!--
> 🖼 **Figure 1 — Gap prioritization, ranked by expected Star impact.** _(image to generate)_
>
> - **Type:** dashboard mock (illustrative, synthetic numbers)
> - **Shows:** why ranking gaps by expected Star impact beats ranking them by measure weight, and
>   that an equity floor is an explicit constraint on the ranking rather than an afterthought.
> - **Contains:** a three-panel dashboard. Panel 1, "Distance to next cut point", a horizontal bar
>   chart of six measures with each bar showing the plan's rate and a vertical marker for the next
>   cut point; two measures sit just below their marker and are highlighted. Panel 2, "Outreach
>   queue, ranked", a table of ten rows with columns Member (synthetic IDs like `SYN-44821`),
>   Measure, Days remaining in measure year, Closure likelihood, Measure weight, Expected Star
>   impact — sorted by the last column, with a side-by-side ghost column showing the rank the naive
>   measure-weight ordering would have given, so the reordering is visible. Panel 3, "Outreach
>   coverage parity", a small grouped bar chart of outreach coverage by member cohort with a dashed
>   horizontal line labelled "allocated floor for hard-to-reach cohorts". Header tiles: open gaps
>   60,000, outreach capacity "a fraction of that", days remaining in measure year. A clear banner
>   across the top: "Illustrative mock. Synthetic data. Not a client dashboard."
> - **Style:** clean enterprise analytics dashboard mock, flat vector, muted blue and grey tones
>   with one accent colour for the highlighted measures, legible at 1600px wide, light background,
>   no vendor logos, no real member names.
> - **File:** `images/hedis-gap-prioritization-dashboard.png`
> - **Size:** 1600×900
-->

<!-- When the image exists, replace the spec block above with:
     <p align="center"><img src="images/hedis-gap-prioritization-dashboard.png" alt="Gap prioritization ranked by expected Star impact" width="900"></p> -->

| Metric                                           | What it measures                                                                                                                                           |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Extraction precision and recall by document type | Quality of the unstructured-to-structured path, reported per document type because performance varies enormously between a clean lab PDF and a faxed scan. |
| Provenance resolution rate                       | Share of extracted facts whose citation resolves. Hard gate at 100% for anything submitted.                                                                |
| Primary source verification pass rate            | How non-standard supplemental records held up in audit. The metric that decides whether the pipeline survives.                                             |
| Supplemental data yield                          | Numerator hits attributable to newly structured evidence that was previously unreadable.                                                                   |
| Abstraction time per chart                       | Hybrid efficiency. Where the operational saving showed up.                                                                                                 |
| Abstractor agreement with surfaced evidence      | Whether the system puts the right page in front of a human.                                                                                                |
| MRRV outcome                                     | Pass or fail on medical record review validation. Binary and non-negotiable.                                                                               |
| Gap closure rate by priority decile              | Whether the prioritization model is actually ranking.                                                                                                      |
| Outreach coverage parity across cohorts          | Equity control on prioritization.                                                                                                                          |
| Certified-logic change control violations        | Should be zero, permanently. Tracked as a control, not a performance metric.                                                                               |

## Lessons learned

**Constraints make better architecture.** Being told the measure logic was untouchable, and then
holding that line when the pressure to relax it came from inside, forced the design to the
places with the best return per unit of risk. If the certified engine had been negotiable, somebody
would have spent a year building a probabilistic numerator and produced something unauditable.

**Bring the auditor in during design.** The audit liaison's input on provenance requirements changed
the extraction schema before it was built, which is the cheapest moment to change a schema. Finding
out in the spring that a supplemental data stream is excluded is the most expensive way to learn
a requirement.

**The rate moved because the data got more complete, not because the model got smarter.** The best
quality AI work is data engineering with a language model doing the reading. Excellent extraction
from faxes beats a clever model anywhere near a numerator.

**Prioritization beats more capacity.** Ranking gaps by expected Star impact rather than raw count
redirected the same outreach budget to materially better effect. Most plans have more gaps than
capacity forever; the ranking is the leverage.

**Seasonality is a hard engineering constraint.** The measure year is a deadline that cannot move
and an audit that cannot be talked away. Plan releases around it.

**Equity in prioritization is both right and increasingly scored.** Optimizing purely for closure
likelihood quietly abandons the members who need outreach most. With a health equity index entering
Star Ratings, the ethical choice and the scored choice converge, which is a good argument to have
available in a prioritization review.

## Related

- [Risk adjustment and HCC](risk-adjustment-and-hcc.md) — the same clinical record, a different
  obligation, and a different place to draw the automation line.
- [Prior authorization](prior-authorization.md) — citation discipline and abstention as trust
  mechanisms.
- [Payer–provider network digital twin](../04-ReferenceArchitectures/payer-provider-network-digital-twin.md)
  — simulating how a network change moves these quality measures before it is made.
- [Responsible AI governance framework](../01-ResponsibleAI/).
- [Lessons learned across the GenAI portfolio](lessons-learned.md).

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
