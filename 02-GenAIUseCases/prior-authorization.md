# Prior Authorization: The Model Recommends, A Clinician Decides

**Directed the programme that cut prior authorization turnaround from 5 days to 24 hours across 400K
annual requests. Not by automating the decision. By automating the reading.**

**Challenge** — Prior auth is slow because reviewers read documents by hand, and getting AI wrong
here harms patients and invites a regulatory problem.

**Industry problem** — Utilization management: coverage determinations require mapping unstructured
clinical narrative onto structured medical policy by hand, under CMS decision-clock rules.

**Approach** — The model extracts, retrieves, matches criteria and cites; a nurse or medical
director decides, and the model never issues a denial.

**Standard pattern** — Unstructured-to-structured extraction, hybrid retrieval (vector + BM25),
schema-constrained criteria matching with citation grounding, abstention, and human-in-the-loop
(HITL).

**Outcome** — Turnaround cut from 5 days to 24 hours across 400K annual requests (career outcome).

Prior auth is the most hated transaction in US healthcare and the most obvious place for generative
AI in a payer. It is also the place where getting the design wrong does real harm to real patients
and buys a regulatory problem. So the first design decision was the one that mattered most: the
system extracts, retrieves, reasons and cites, and then a nurse or a medical director decides. The
rule set here is that the model never issues a denial, in any tier, for any service line, at any
confidence threshold, enforced in the routing code rather than written into a policy document. A
policy can be amended in a meeting.

The result, in practice: median turnaround from **5 days to 24 hours** on a volume of **400K
requests a year**, with the clinical review step kept intact and the audit trail stronger than
before, because every recommendation carries a citation to the exact policy clause it relied on.

> **Provenance.** These are career outcomes delivered with a client team. The client is anonymous by
> design. No client systems, proprietary code, or PHI appear in this repository. Anything runnable
> here uses synthetic data and public standards.

Prior auth was the use case sequenced first in the enterprise AI investment portfolio it came out
of, because it had a named executive owner, a measured cycle time and a cost per touch. The
architecture was set here, the first clinical extraction prototype was built hands-on, and the
delivery team was directed through build and a staged rollout by service line. More effort went to
the clinical and compliance side than to the engineering side: agreeing the automation boundary with
the plan's medical directors, getting utilization management nurses to co-design the review screen,
and taking the design through the Responsible AI board chaired here. Performance and risk posture
were reported to the executive committee and the client governance board every quarter.

## Why prior auth is slow

It is not slow because nurses are slow. It is slow because of a structural mismatch, and five queues
that each add a day.

**The mismatch.** The provider sends unstructured clinical narrative: progress notes, imaging
reports, PT notes, a scanned sheet of labs, sometimes a fax. The payer holds structured medical
policy: coverage criteria written as nested conditions, with code sets, durations, prior-therapy
requirements and step-therapy sequences. Somebody has to read the first and map it onto the second.
That somebody is a licensed nurse reviewer, and the mapping takes 20 to 40 minutes per case when the
documentation is complete.

**The documentation is usually not complete.** The single largest driver of the 5-day median was not
review time. It was the pend-and-request cycle. The nurse reads the packet, finds that criterion 3b
(failed conservative therapy, six weeks, documented) is not evidenced, pends the case, and requests
additional information. The provider responds in two to four days. The case re-enters the queue at
the back.

**The transaction flow.** Most volume still arrives as an X12 278 health care services review
request, through a clearinghouse, or lands in a provider portal, or arrives by fax into an intake
scan queue. The 278 carries the who, the what and the codes well. It does not carry clinical
narrative. The attachments come separately, sometimes by X12 275 or a portal upload, often by fax,
and reassociating an attachment with its request is its own source of delay.

**The queues.** Intake and indexing. Eligibility and benefit check. Nurse clinical review against
criteria. Medical director review for anything not clearly approvable. Peer-to-peer, where the
ordering physician and the medical director talk, which requires scheduling two busy clinicians.
Each handoff is a wait state, and a wait state is where the days go.

**The regulatory clock is also moving.** Under the CMS Interoperability and Prior Authorization
final rule (CMS-0057-F), impacted payers must decide expedited requests within 72 hours and standard
requests within 7 calendar days, give a specific reason for every denial, publicly report prior auth
metrics, and stand up a FHIR Prior Authorization API. A 5-day median with a long tail does not
survive that. So this was never only an efficiency project. It was compliance work with an
efficiency payoff.

Drawn as a timeline, the problem and the result look like this. The bars are the wait states, sized
to the medians in the metrics above, not measured per-step durations. The lane at the bottom is the
one that matters most: the median is a comfortable number, and the tail is where the complaints, the
appeals and the regulatory attention live. That lane shows shape only — p90 is reported internally and
the figure is not published here, so read the two bars as "long" and "short", not as values.

```mermaid
gantt
    title Prior auth turnaround, before and after
    dateFormat YYYY-MM-DD
    axisFormat Day %d
    tickInterval 1day
    todayMarker off
    section Before, 5-day median
    Intake, indexing, attachment reassociation :done, b1, 2024-01-01, 1d
    Eligibility and benefit check              :done, b2, after b1, 1d
    Nurse clinical review queue                :done, b3, after b2, 1d
    Pend and provider re-ask, largest driver   :crit, b4, after b3, 1d
    Medical director review and peer-to-peer   :done, b5, after b4, 1d
    section After, 24-hour median
    Extraction, retrieval, criteria match, clinician decision :active, a1, 2024-01-01, 1d
    section The tail, shape only
    Before, a second pend cycle and a peer-to-peer :crit, t1, 2024-01-01, 9d
    After, still inside the decision clock         :active, t2, 2024-01-01, 2d
```

Five handoffs became one pass with a clinician at the end of it. Day numbers on the axis, so the
single bar in the lower lane is the 24-hour path.

## The solution: read, retrieve, match, cite, hand to a human

Four components, in order. They were sequenced so each one was independently useful, with clinical
document extraction shipped well before criteria matching existed. That was a deliberate call.
Extraction paid for itself in intake and indexing on its own, and it bought the programme
credibility with the clinical team before the hard part started.

**1. Clinical document extraction.** Normalize whatever arrives into a structured clinical fact set:
diagnoses with ICD-10-CM codes, procedures with CPT and HCPCS, medications, dates of service, prior
therapies with durations, relevant labs with LOINC codes, imaging findings, functional assessments.
A span pointer is mandatory on every extracted fact: source document, page and character offset. If
the source of a fact cannot be pointed at, the fact is not asserted.

**2. Retrieval over policy and coverage criteria.** The corpus is the payer's own medical policy
library, coverage determination documents, and the relevant national and local coverage
determinations. Retrieval is hybrid — BM25 for exact code and policy-number matching, dense vectors
for the clinical paraphrase problem, then a rerank — because policy numbers are exact strings and
clinical language never is. Policy documents are chunked on criteria boundaries rather than token
windows, because splitting criterion 3 across two chunks produces exactly the failure mode that
implies. And policy version sits in the retrieval key, so a case reviewed in March is reasoned
against the policy that was in force in March.

> **Pattern — Hybrid retrieval (vector + BM25):** Fuse exact-match BM25 for policy numbers and codes
> with dense vectors for clinical paraphrase, then rerank, because a criteria lookup is half lexical
> and half semantic.

**3. Criteria-match reasoning with citations.** For each criterion in the applicable policy, the
system emits one of three states: met, not met, or insufficient evidence. Met and not met require a
citation into the clinical record and a citation into the policy clause. Insufficient evidence is a
first-class answer. Designing for it honestly is the difference between a tool nurses trust and a
tool they route around. The output is a criteria worksheet, not a verdict.

> **Pattern — Schema-constrained decoding with abstention:** Emit a typed per-criterion verdict —
> met, not met, or insufficient evidence — with citations required, so the output is a reviewable
> worksheet and "insufficient evidence" is a first-class answer rather than a guess.

**4. Human review in the loop.** The worksheet lands in the existing utilization management workflow
rather than in a new AI console: pre-populated, with every claim clickable through to its source
span. A second screen is a tool nurses abandon. The nurse confirms, corrects, or overrides.
Overrides are captured with a reason code, which becomes training and eval signal. Medical directors
see the same worksheet plus the nurse's annotations.

<!--
> 🖼 **Figure 1 — The criteria worksheet as a nurse reviewer sees it.** _(image to generate)_
>
> - **Type:** screenshot (UI mock, synthetic data only)
> - **Shows:** that the system presents evidence a clinician can check, not a verdict, and that
>   every claim is traceable to a policy clause and a record span in one click.
> - **Contains:** a three-pane layout inside a utilization management screen. Left pane: request
>   header — member ID `SYN-00412`, requested service `CPT 97110`, place of service, policy
>   `MP-0423 v4.2 (in force at DOS)`, decision clock `18h remaining`. Centre pane: criteria
>   worksheet as a table, one row per criterion, columns Criterion / Status / Evidence. Row 1 "Age
>   and diagnosis" = Met (green), Row 2 "Conservative therapy, 6 weeks documented" = Met (green),
>   Row 3 "Functional deficit on a validated scale" = Insufficient evidence (amber), Row 4
>   "Exclusion: post-surgical within 90 days" = Not triggered (grey). Each Met row shows two chips,
>   one reading `Policy MP-0423 §3b` and one reading `Progress note 2024-03-04, p2`. Right pane: the
>   cited source document with the exact quoted span highlighted, and above it the policy clause
>   text with its own highlight. Bottom action bar: Confirm / Correct / Override with reason code /
>   Pend for information, and a drafted pend request that names the missing element, with no Deny
>   control present anywhere in the screen.
> - **Style:** clean enterprise clinical application UI mock, flat vector, muted blue and grey tones
>   with green / amber / grey status chips, legible at 1600px wide, light background, no vendor
>   logos, no real member or provider names, watermark "illustrative mock, synthetic data".
> - **File:** `images/prior-auth-criteria-worksheet.png`
> - **Size:** 1600×900
-->

<!-- When the image exists, replace the spec block above with:
     <p align="center"><img src="images/prior-auth-criteria-worksheet.png" alt="Criteria worksheet as a nurse reviewer sees it" width="900"></p> -->

### What is automated and what is not

| Path                 | Who decides                                   | Condition                                                                                                                                                                                                                                                                                                                |
| -------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Auto-approval        | System, on a pre-agreed list                  | Only service lines where the plan's clinical leadership agreed in writing that the criteria are clear-cut and fully evidenced, all criteria scored met with citations, no exclusion triggered, confidence above threshold. Sampled for audit. No service line is added to this list without that written sign-off. |
| Approve with review  | Nurse reviewer                                | Default path. Worksheet pre-populated, nurse confirms.                                                                                                                                                                                                                                                                   |
| Escalate             | Medical director                              | Any not-met, any exclusion, any high-cost or high-risk service line, any case the model abstains on.                                                                                                                                                                                                                     |
| Pend for information | Nurse, with a system-drafted specific request | Insufficient evidence on a named criterion. The request names the exact missing element, which cut the pend-reask loop.                                                                                                                                                                                                  |
| Denial               | Medical director only, always                 | No model output, at any confidence, ever results in a denial. Non-negotiable.                                                                                                                                                                                                                                            |

> **Pattern — Human-in-the-loop (HITL):** The model recommends and cites; a nurse or medical
> director makes every non-trivial determination, and no model output can issue a denial at any
> confidence — the routing layer has no such path.

**Why auto-denial was ruled out.** Three reasons, and the first is sufficient on its own. A denial is
an adverse determination affecting care; it belongs to a licensed clinician whose judgment is
accountable and reviewable. Second, a denial creates appeal rights, and an appeal requires a
defensible clinical rationale authored by a person. Third, the asymmetry of harm is extreme: a false
auto-approval costs the plan money, a false auto-denial can cost a member their treatment. Those are
not the same error and no single accuracy number should be allowed to blur them.

The pend-request improvement deserves a note, because it was the quiet win. Making the system name
the exact missing criterion, in the provider's language, with the specific document type needed, did
more for turnaround than any model upgrade. Generic "additional clinical information required"
requests are why the pend loop took four days.

## Architecture

```mermaid
flowchart TB
    subgraph INTAKE[Intake and normalization]
        A1[X12 278 via clearinghouse]
        A2[Provider portal submission]
        A3[Fax and scan queue]
        A4[FHIR PAS Claim submit]
        A1 --> N[Request normalizer]
        A2 --> N
        A3 --> OCR[OCR and document classifier] --> N
        A4 --> N
        N --> ATT[Attachment reassociation<br/>X12 275 and portal uploads]
    end

    subgraph EXTRACT[Clinical extraction]
        ATT --> E1[Section segmentation]
        E1 --> E2[Entity and value extraction<br/>ICD-10-CM, CPT, HCPCS, LOINC, RxNorm]
        E2 --> E3[Temporal and duration resolution<br/>prior therapy, failed conservative care]
        E3 --> FACTS[(Clinical fact set<br/>with source spans)]
    end

    subgraph RETRIEVE[Policy retrieval]
        P[(Medical policy library<br/>version-pinned, criteria-chunked)]
        P --> IDX[Hybrid index<br/>BM25 plus dense vectors]
        FACTS --> Q[Policy selection<br/>by code set, LOB, place of service]
        Q --> IDX
        IDX --> RR[Reranker] --> CRIT[(Applicable criteria set)]
    end

    subgraph REASON[Criteria-match reasoning]
        FACTS --> M[Per-criterion evaluator<br/>met / not met / insufficient]
        CRIT --> M
        M --> CITE[Citation binder<br/>policy clause plus record span]
        CITE --> GUARD[Guardrail layer<br/>schema, citation validity, abstention, PHI egress]
        GUARD --> WS[(Criteria worksheet)]
    end

    subgraph HUMAN[Clinician in the loop]
        WS --> ROUTE{Routing}
        ROUTE -->|clear-cut, pre-agreed list| AUTO[Auto-approve, sampled for audit]
        ROUTE -->|default| RN[Nurse reviewer]
        ROUTE -->|not met, exclusion, abstain, high risk| MD[Medical director]
        RN --> MD
        MD --> PEER[Peer-to-peer if requested]
    end

    subgraph OUT[Response and feedback]
        AUTO --> RESP[X12 278 response<br/>or FHIR PAS response]
        RN --> RESP
        MD --> RESP
        RESP --> PROV[Provider and member notification<br/>specific reason on every denial]
        RN -.override reason codes.-> FB[(Feedback and eval store)]
        MD -.override reason codes.-> FB
        FB -.-> EVAL[Eval harness and drift monitoring]
    end

    classDef human fill:#1f4e79,stroke:#0d2a44,color:#ffffff
    class RN,MD,PEER human
```

<!--
> 🖼 **Figure 2 — One request traversing the pipeline.** _(image to generate)_
>
> - **Type:** animation (GIF/MP4)
> - **Shows:** how a single authorization request becomes a cited criteria worksheet, and that the
>   decision is made by a clinician at the end rather than by the model.
> - **Contains:** a left-to-right pipeline of five labelled stages — Intake and normalization,
>   Clinical extraction, Policy retrieval, Criteria match, Clinician decision — with a single
>   request token travelling through them, and a running clock in the corner. Open on the old path
>   for context: (0) the same request card enters, stalls at a nurse's desk, and a red "pend —
>   additional clinical information required" arrow throws it back to the provider and round to the
>   back of the queue; the loop runs twice while the clock spins through days, and the loop is
>   captioned "where the 5 days actually went". Then the new path, roughly one second a beat: (1) a
>   fax page, an X12 278 envelope and a portal upload converge into one request card; (2) the card's
>   free text resolves into tagged facts, each sprouting a thin line back to a highlighted span on
>   the source page; (3) the request's codes fan out into a policy library and pull back one
>   version-pinned policy card, with BM25 and dense retrieval shown as two lanes merging into a
>   rerank; (4) a criteria list fills in row by row — two rows turn green "Met", one turns amber
>   "Insufficient evidence", and that amber row emits a _specific_ pend request naming the exact
>   missing document, drawn as a short tight loop rather than the long one from beat 0; (5) the
>   worksheet slides into a clinician's queue and a nurse icon presses Confirm, with a greyed-out,
>   crossed-through "Auto-deny" path shown as structurally absent. Final held frame: the full
>   pipeline with the caption "the model recommends, a clinician decides" and the clock dropping
>   from 5 days to 24 hours. The contrast between the two pend loops — long and generic versus short
>   and specific — is the single most important thing the animation has to land.
> - **Style:** clean enterprise architecture motion graphic, flat vector, muted blue and grey tones
>   with green and amber only for criterion status, no vendor logos, no PHI, loops smoothly, legible
>   at 1600px wide on a light background.
> - **File:** `images/prior-auth-request-animation.gif`
> - **Size:** 1600×900
-->

Platform notes, kept brief because the pattern matters more than the vendor. Documents and the
clinical fact set land on Delta Lake with Unity Catalog enforcing row and column access, so PHI
access is governed by the same policy as the rest of the data estate rather than by a bespoke rule
inside an AI app. Serving runs on Kubernetes with Terraform-managed infrastructure. The
models are tiered: a small cheap model does document classification and section segmentation, a mid
model does extraction, the strongest model does criteria reasoning only. Routing by step rather than
by request is where most of the AI FinOps savings on this capability came from.

## Built to the standards that matter

| Standard                                                   | Where it sits in this design                                                                                                                                                                                 |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| X12 278 (health care services review request and response) | Primary inbound and outbound transaction for the bulk of volume. 278 carries the request skeleton; clinical narrative arrives separately.                                                                    |
| X12 275 (patient information attachment)                   | Attachment transport and reassociation to the parent 278.                                                                                                                                                    |
| HL7 FHIR R4                                                | Internal canonical model for the clinical fact set and the API surface for the modern path.                                                                                                                  |
| Da Vinci CRD (Coverage Requirements Discovery)             | CDS Hooks call from the ordering workflow that answers "is authorization required for this, for this member". Removes unnecessary requests entirely, which is the cheapest turnaround improvement available. |
| Da Vinci DTR (Documentation Templates and Rules)           | CQL-driven questionnaire that collects exactly the required documentation at order time. Fewer pends by construction.                                                                                        |
| Da Vinci PAS (Prior Authorization Support)                 | FHIR request mapped to and from X12 278, so the FHIR API and the legacy transaction share one decision engine.                                                                                               |
| CMS-0057-F                                                 | 72-hour expedited and 7-day standard decision clocks, specific denial reasons, public metric reporting, and the FHIR Prior Authorization API requirement. The programme's compliance driver.                 |
| ICD-10-CM, CPT, HCPCS, SNOMED CT, LOINC, RxNorm            | Code systems for extraction targets, policy criteria matching, and value set membership tests.                                                                                                               |

The architecture point that had to be made repeatedly, usually to people who wanted the AI and not
the standards work: CRD and DTR reduce the number of requests and the number of incomplete requests,
and AI reduces the cost of reviewing the ones that remain. Both were funded inside one programme
plan for that reason. Doing the AI without the standards work gets a faster version of a broken
process.

## Guardrails

Guardrails here are not a content filter bolted on at the end. They are checks that can block a
worksheet from reaching a reviewer. The first version of the citation resolver was written hands-on,
before the team scaled up, so the hard constraint existed in code before anyone could argue it down
into a guideline.

- **Citation validity, enforced programmatically.** Every citation is resolved against the source
  document and the policy version. If the quoted span does not exist in the cited document at the
  cited offset, the claim is dropped and the criterion is marked insufficient evidence. A
  hallucinated citation never reaches a nurse, because it fails a string match, not a judgment call.
- **Policy version pinning.** Reasoning uses the policy in force on the date of service. Policy
  updates do not retroactively change what a reviewer saw.
- **Schema-constrained output.** The criteria worksheet is a typed object. Free-form prose outside
  the rationale field is rejected.
- **Abstention is required, not optional.** The evaluator must return insufficient evidence when the
  record does not support a determination. Tuning favours abstention, accepting lower coverage for
  higher precision, because a confident wrong answer costs a nurse more time than no answer.
- **No auto-denial, enforced in code.** The routing layer has no path from model output to a denial
  disposition. It is a structural constraint, not a configuration setting someone can flip.
- **PHI egress control.** Prompts and completions are logged to a governed store inside the same
  HIPAA boundary as the clinical data. Retention and access follow the data classification, not the
  application.
- **Fairness testing on the review path.** Differential abstention and differential criteria-met
  rates are tested across member cohorts, because a model that abstains more often for one
  population produces slower care for that population even if it never denies anything.
- **Sampled audit of the auto-approval path.** A fixed percentage of auto-approvals is reviewed
  retrospectively by a nurse. The sample rate is a control, not a nice-to-have, and it is the only
  honest way to know the auto path is still behaving.

## Eval design

The eval set was a precondition of funding: built before the system, then frozen. Roughly 1,200
historical cases, stratified by service line, policy complexity and final disposition, each
adjudicated by two clinical reviewers with a third resolving disagreement. Building it took weeks
and it was the single highest-value artifact in the programme. Most of those weeks went on
negotiating clinical reviewer time with the plan's medical directors directly. An eval set assembled
by engineers is an eval set nurses do not accept.

| Metric                             | What it measures                                                                  | Why it is the one watched                                                                                                                                   |
| ---------------------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Citation accuracy                  | Share of asserted citations that resolve to a span genuinely supporting the claim | The trust metric. Nurses stop clicking through once this dips, and once they stop clicking through the tool is a liability.                                 |
| Criteria-coverage recall           | Share of policy criteria in the applicable set that the system evaluated at all   | Catches silent omission. A worksheet that skips criterion 4 looks clean and is wrong.                                                                       |
| Determination agreement            | Agreement with the clinical gold standard on met / not met / insufficient         | Reported per criterion, never as one headline accuracy number.                                                                                              |
| Abstention calibration             | On cases where the record is genuinely insufficient, does the system abstain      | Measures the behaviour the design actually wants. Tracked against over-abstention, which just moves work.                                                   |
| Pend-reason specificity            | Share of pend requests naming the exact missing element and document type         | Directly drove the turnaround gain.                                                                                                                         |
| Nurse override rate and reason mix | How often reviewers disagree and why                                              | Our real production signal. Rising overrides in one service line means policy drift or extraction drift, and it shows up before any aggregate metric moves. |
| Cohort-differential abstention     | Abstention rate spread across member cohorts                                      | Fairness control.                                                                                                                                           |
| Time to decision, by percentile    | p50 and p90 turnaround                                                            | p90 is the honest number. A good median with a terrible tail is still a patient waiting.                                                                    |

Two things about measurement worth insisting on anywhere. Report the tail, not the median, because
the median hides the cases that generate complaints and appeals. And baseline against the real
pre-AI process, measured the same way, on the same mix of service lines. Comparing a new system's
clean cases against an old system's everything is how programmes claim wins they did not earn.

## Outcome

- Median turnaround **5 days to 24 hours**, across **400K annual requests**.
- Clinical review retained on every non-trivial case. No reduction in licensed review authority.
- Stronger audit position than the manual process, because every recommendation carries resolvable
  citations to the policy clause and the record span. That was an unexpected benefit and it is what
  won over compliance.
- Part of the **25+ GenAI capabilities** taken to production under the Responsible AI approval path
  that cut time-to-approval from 12 weeks to 3.

## Lessons learned

**Retrieval quality decided this, not the model.** Chunking policy on criteria boundaries and
pinning policy versions moved determination agreement more than any model swap tried. Teams
reflexively reach for a bigger model when the real problem is that criterion 3 was split across two
chunks.

**Abstention is a feature that has to be sold.** Engineers see "insufficient evidence" as a miss.
Nurses see it as the system being honest. Once reviewers learned the system would say when it did
not know, they started trusting the cases where it did say something. Trust came from abstention and
citations, not from an accuracy figure in a deck.

**The pend loop was the real bottleneck and nobody had instrumented it.** The programme went in
expecting to speed up review time and found most of the 5 days sitting in pend-and-reask. Instrument
the process before designing the solution, or the part that was already fine gets optimized.

**The auto-approval list was scoped too wide at first and pulled back.** The opening proposal
included a service line the plan's clinical leadership said had a soft criterion set. They were
right. It was cut, and written clinical sign-off became a condition of adding any service line to
that list. It slowed the auto path down considerably and it was the right trade.

**Fax is not a legacy footnote.** A meaningful share of volume arrived as scanned images of varying
quality. OCR and document classification quality set the ceiling on everything downstream. It is
unglamorous work and it was load-bearing.

**Standards work and AI work have to be funded together.** Da Vinci CRD stops unnecessary requests
and DTR stops incomplete ones. Without them, AI is reviewing a pile that should have been smaller.
The combination is what produced the result; the AI alone would have produced a demo.

**The compliance team became the strongest ally, once citations existed.** The initial reaction to
an AI prior auth project was, reasonably, alarm. What changed the conversation was showing that the
system produces a better evidence trail than a nurse working from a PDF and her own notes. Lead with
auditability, not with throughput.

## Related

- [Responsible AI governance framework](../01-ResponsibleAI/) — the tiering and approval path this
  ran through.
- [RAG or GraphRAG, and when to use neither](rag-vs-graphrag.md) — why this one is hybrid RAG and
  where the multi-hop policy references pushed toward a graph.
- [Lessons learned across the GenAI portfolio](lessons-learned.md).

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
