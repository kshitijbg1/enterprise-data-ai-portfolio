# One Implementation, Several Audits

**The reason to crosswalk controls to standards is not compliance theatre. It is that the same model
card, the same eval run, and the same access grant can be the evidence for four different auditors
if you design them that way once.**

**Challenge** — Every audit, assessment, and client due-diligence request re-gathered the same AI
governance evidence by hand, as a separate project each time.

**Industry problem** — regulatory compliance mapping and audit evidence reuse across overlapping,
non-identical standards.

**Approach** — Define each control once so it emits evidence as a by-product of running, then map
that evidence to every standard that wants it, marking approximate mappings explicitly.

**Standard pattern** — control-to-regulation crosswalk, policy-as-code, shift-left governance,
evidence reuse, ISO/IEC 42001, NIST AI RMF.

**Outcome** — One control catalog answering NIST AI RMF, ISO/IEC 42001, HTI-1/FAVES, HIPAA, NAIC and
CMS MA inquiries from shared artifacts (reference design).

Before the crosswalk existed, every audit and assessment was a fresh evidence-gathering project.
Security asked for access logs, the privacy office asked for data use records, an external
assessment asked for AI governance documentation, and a client asked how the portfolio aligned to
NIST AI RMF. Four requests, four spreadsheets, same underlying facts, all assembled by hand at the
end.

So it was inverted. Define the control once, implement it so it emits evidence as a by-product of
running, and map that evidence to every standard that wants it. The control catalog below was
authored and maintained directly, and this document served as the backing evidence for quarterly
reporting to the executive committee and to a client governance board on AI risk posture.

It is also the artifact that got the most external use, which was unexpected. Built as internal
plumbing for the gate design, it turned out to be the interface: it let risk, audit, legal, and
client due-diligence teams answer questions about the AI portfolio without escalating, which was
worth more than anything it did for compliance.

> **Provenance.** These are career outcomes and an independent write-up. The control catalog is
> original; the standards are public. No client control libraries, audit findings, or PHI.

The inversion, in one picture:

```mermaid
flowchart LR
    subgraph BEFORE["Before — evidence assembled per request"]
        direction LR
        A1["Security audit"] --> S1["Spreadsheet,<br/>built by hand"]
        A2["Privacy office"] --> S2["Spreadsheet,<br/>built by hand"]
        A3["External assessment"] --> S3["Spreadsheet,<br/>built by hand"]
        A4["Client due diligence"] --> S4["Spreadsheet,<br/>built by hand"]
    end

    subgraph AFTER["After — controls emit evidence as a by-product"]
        direction LR
        CTL["One control catalog<br/>implemented in the gates"] --> EV["Artifacts emitted<br/>by running:<br/>card · eval run · fairness report<br/>data use record · waiver register"]
        EV --> MAP["Crosswalk"]
        MAP --> O1["NIST AI RMF"]
        MAP --> O2["ISO/IEC 42001"]
        MAP --> O3["HTI-1 / FAVES"]
        MAP --> O4["HIPAA"]
        MAP --> O5["NAIC · CMS MA"]
    end

    classDef old fill:#eeeeee,stroke:#999999,color:#444444
    classDef new fill:#e8eef5,stroke:#4a6a8a,color:#12202e
    class A1,A2,A3,A4,S1,S2,S3,S4 old
    class CTL,EV,MAP,O1,O2,O3,O4,O5 new
```

Same underlying facts in both halves. The difference is whether the evidence is a by-product of
running or a project at the end.

> **Pattern — Control-to-regulation crosswalk:** One control catalog, mapped outward to every
> standard that wants it, is the canonical way to make a single artifact satisfy overlapping
> regulatory regimes at once instead of rebuilding evidence per audit.

---

## What each standard actually is, and who it binds

Being precise about scope matters, because teams waste effort complying with things that do not
apply to them and miss the things that do. This table came first as a personal reference, after a
quarter spent implementing NIST AI RMF subcategories before checking which obligations actually
bound the organization. The right-hand column is the one that changed the prioritisation.

| Standard                                                                        | What it is                                                                                                                                                                                                                                                                                                                                                                                                   | Does it bind a US health plan?                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **NIST AI RMF 1.0** (Jan 2023)                                                  | A voluntary risk management framework. Four functions — GOVERN, MAP, MEASURE, MANAGE — each with categories and subcategories, plus a companion Playbook of suggested actions. Supplemented by NIST AI 600-1, the Generative AI Profile (July 2024).                                                                                                                                                         | Not binding. It is the common vocabulary, increasingly named in customer contracts and RFPs. Treat it as the organizing framework, not as a compliance obligation.                                                                                                                                                                                                                                   |
| **ISO/IEC 42001:2023**                                                          | A certifiable management system standard for AI (an AIMS). Clauses 4–10 are the management system requirements; Annex A holds 38 controls across nine themes, A.2 to A.10.                                                                                                                                                                                                                                   | Not binding, but certifiable — which makes it the one that produces an external attestation you can hand to a client. The management system clauses are where most organizations underestimate the work.                                                                                                                                                                                             |
| **HTI-1** (ONC final rule, published 9 Jan 2024)                                | Certification Program updates including the Decision Support Interventions criterion at 45 CFR 170.315(b)(11). For **Predictive DSIs** it requires 31 source attributes across nine categories to be available to users, plus Intervention Risk Management practices (risk analysis, risk mitigation, governance) with summary information published via a public hyperlink under 45 CFR 170.523(f)(1)(xxi). | **It binds developers of certified health IT, not payers.** A health plan is generally not in scope. The source attribute list was adopted voluntarily anyway, for two reasons: provider partners and clients are being held to it and ask whether you align, and it is the best-specified transparency checklist in US healthcare AI. Using it costs little and answers a question you will be asked. |
| **FAVES**                                                                       | The principle set ONC and HHS use for trustworthy health AI: **F**air, **A**ppropriate, **V**alid, **E**ffective, **S**afe. Also the basis of the voluntary commitments a number of health systems and vendors signed.                                                                                                                                                                                       | A principle set, not a control framework. Useful as the language executives and clinical leaders actually engage with. Map controls to it for communication, not for assurance.                                                                                                                                                                                                                      |
| **HIPAA Security Rule** (45 CFR Part 164 Subpart C)                             | Administrative, physical, and technical safeguards for electronic PHI. Risk analysis, access control, audit controls, integrity, transmission security, contingency planning.                                                                                                                                                                                                                                | **Binding**, directly, for a covered entity or business associate. AI systems are information systems. There is no AI exemption.                                                                                                                                                                                                                                                                     |
| **HIPAA Privacy Rule** (45 CFR Part 164 Subpart E)                              | Permitted uses and disclosures, minimum necessary, de-identification standard, individual rights.                                                                                                                                                                                                                                                                                                            | **Binding.** This is where most AI use cases in a payer actually get decided, and the question is almost always "is this health care operations, and is this the minimum necessary".                                                                                                                                                                                                                 |
| **NAIC Model Bulletin on the Use of AI Systems by Insurers** (adopted Dec 2023) | A model bulletin, adopted by a majority of states, setting regulator expectations for an insurer's written AI systems program (AIS program): governance, risk management, internal controls, third-party oversight, documentation, and readiness for regulatory inquiry.                                                                                                                                     | **Binding in effect** wherever your state has adopted it, and it is the one that most closely matches what a payer actually has to show a regulator. Consistently the most overlooked standard in payer AI governance.                                                                                                                                                                               |
| **CMS Medicare Advantage rules on utilization management**                      | 42 CFR 422.101(c) and related MA requirements, with CMS's February 2024 FAQ to MA organizations clarifying that an algorithm or AI tool may assist but a medical necessity determination must rest on the individual's circumstances — so an AI output cannot be the sole basis for a denial.                                                                                                                | **Binding** for MA lines of business. This is not a governance preference, it is a design constraint that caps autonomy on any coverage-decision use case.                                                                                                                                                                                                                                           |
| **State UM and insurer AI laws**                                                | A growing set, including California's 2024 law restricting AI in utilization review and Colorado's insurer-specific requirements on external consumer data and algorithms.                                                                                                                                                                                                                                   | Binding where applicable. Scope varies by state and line of business; this needs counsel, not a crosswalk.                                                                                                                                                                                                                                                                                           |
| **EU AI Act**                                                                   | Risk-based regulation; Annex III designates certain uses as high-risk, including risk assessment and pricing in life and health insurance.                                                                                                                                                                                                                                                                   | Not applicable to a US-only payer, but relevant if you operate in or serve the EU, and increasingly the template others copy.                                                                                                                                                                                                                                                                        |

---

## The control catalog

Twenty-two numbered controls plus three that sit across the framework. This catalog was written by
working backwards from what the gates already produced, not forwards from a standard. Each control
is implemented somewhere in this folder, each one emits an artifact, and each one maps onto the
gates in [`README.md`](README.md). A control that did not emit something was cut.

| ID     | Control                                                                                                     | Gate       | Evidence it emits                                    |
| ------ | ----------------------------------------------------------------------------------------------------------- | ---------- | ---------------------------------------------------- |
| RAI-01 | AI policy, scope, and prohibited uses, approved by executive leadership and reviewed annually               | —          | Signed policy, review record                         |
| RAI-02 | A named accountable owner for every AI system in production, with authority to stop it                      | G1         | Intake record field A2, system inventory             |
| RAI-03 | Use case intake record capturing intended use, population, baseline, and harms                              | G1         | Completed intake instrument                          |
| RAI-04 | Risk tiering on three factors, with re-tiering on material change                                           | G1         | Tier score with per-factor rationale                 |
| RAI-05 | Impact assessment: who is harmed, how they would find out, silent-harm analysis                             | G1, G3     | Intake questions A4, B6, B7; board record for Tier 1 |
| RAI-06 | Data use record: fields read by name, permitted purpose, minimum-necessary justification                    | G2         | Data use record                                      |
| RAI-07 | De-identification or limited-data-set determination where claimed, naming the method                        | G2         | Determination record                                 |
| RAI-08 | Data and corpus provenance, versioning, and snapshot hashing                                                | G2, G4     | Model card section 4; corpus hash in CI              |
| RAI-09 | Access control and segregation enforced in the catalog, not in application code                             | G2         | Catalog grants, lineage, access review               |
| RAI-10 | Pre-approved pattern library with pattern-level approval and rider attestation                              | G1–G5      | Pattern definition, version, rider attestations      |
| RAI-11 | Design and oversight review by an architecture review board                                                 | G3         | Recorded design decision                             |
| RAI-12 | Human oversight specification: who reviews, what they see, how long they have, what happens on disagreement | G3         | Model card section 8; disagree-reason logs           |
| RAI-13 | Model and system card, with computed sections regenerated by CI and a review date that gates promotion      | G3, G4, G6 | The card, and its diff per release                   |
| RAI-14 | Automated evaluation gates in CI that block promotion, with documented threshold rationale                  | G4         | Gate config, eval run results                        |
| RAI-15 | Fairness testing on pre-registered cohorts with absolute floors and a gap ceiling                           | G4         | Fairness report, model card section 6                |
| RAI-16 | Adversarial testing: jailbreak, prompt injection, PHI-leakage probes, red team for Tier 1                   | G4         | Suite results, red team report                       |
| RAI-17 | Release approval record with explicit residual risk acceptance by a named approver                          | G5         | Signed release record                                |
| RAI-18 | Tested rollback and a kill switch triggerable without an approval chain                                     | G3, G5     | Rollback test record                                 |
| RAI-19 | Production monitoring: quality sampling, drift detection, fairness recomputation, cost and latency          | G6         | Monitoring dashboards, scheduled reports             |
| RAI-20 | Event logging and the prompt, response, and decision audit trail, with retention and PHI handling controls  | G6         | Log retention configuration, audit extracts          |
| RAI-21 | Incident management with a defined notification path including privacy and clinical leadership              | G6         | Incident records, post-incident reviews              |
| RAI-22 | Change control with a published material-change definition and a waiver register with expiries              | G4, G6     | Change log, waiver register                          |

Two more that sit across the whole framework rather than at a gate: **RAI-23** third-party and
supply-chain terms including BAA status, retention, and training-on-inputs; and **RAI-24** training
and competence for the people operating and reviewing these systems. Both are included in the
mappings below.

---

## The crosswalk

Subcategory and control identifiers are cited from NIST AI RMF 1.0 and ISO/IEC 42001:2023 as
published. Where a mapping is interpretive rather than a literal requirement, it is marked
**(approx.)** and explained in the notes section. Marking the approximations is what made this
usable to the risk colleagues who had to stand behind it.

<!--
> 🖼 **Figure 1 — Crosswalk coverage heatmap.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** at a glance where the control catalog maps cleanly, where it maps only approximately,
>   and where a standard simply has nothing to say — the view that tells you which gaps are real
>   gaps and which are just out of scope.
> - **Contains:** a grid heatmap. Rows are the controls RAI-01 through RAI-25 in order, each row
>   labelled with its ID and a two-or-three-word short name taken from the control catalog table in
>   this file. Columns are the six standards: NIST AI RMF, ISO/IEC 42001, HTI-1 / FAVES, HIPAA, NAIC
>   model bulletin, CMS MA UM rules. Each cell takes one of four states, keyed in a legend: filled =
>   direct mapping, hatched = approximate mapping, outlined = adjacent but not equivalent, empty =
>   no mapping and none expected. Populate the NIST, ISO, HTI-1/FAVES and HIPAA columns from the
>   four crosswalk tables in this file; leave NAIC populated only for the governance and
>   accountability controls and CMS MA populated only for RAI-12 human oversight. Group the rows
>   into the four labelled bands used in this file: Governance and accountability, Data and privacy,
>   Development validation and fairness, Operations. Add a right-hand margin column of small
>   artifact icons showing what each control emits.
> - **Style:** clean enterprise matrix, flat vector, single-hue sequential fill from pale to deep
>   slate for the four cell states — no red, because an empty cell is usually correct rather than a
>   finding. Thin gridlines, row labels left-aligned and legible, legend bottom-left. Legible at
>   1800px wide, light background, no vendor logos, no client names.
> - **File:** `images/crosswalk-coverage-heatmap.png`
> - **Size:** 1800×1200

When the image exists, replace the block above with:
`<p align="center"><img src="images/crosswalk-coverage-heatmap.png" alt="Crosswalk coverage heatmap" width="900"></p>`
-->

### Governance and accountability

| Control                                              | NIST AI RMF                         | ISO/IEC 42001                                                                         | HTI-1 / FAVES                                                                                                                                      | HIPAA                                                                                                      |
| ---------------------------------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| RAI-01 AI policy and scope                           | GOVERN 1.1, 1.2, 1.4                | Clause 5.2 (policy), Clause 6.2 (objectives), A.2.2, A.2.3, A.2.4                     | IRM governance practice _(approx. — HTI-1 requires governance practices for Predictive DSIs; the mapping to an enterprise policy is interpretive)_ | §164.316(a) policies and procedures                                                                        |
| RAI-02 Named accountable owner                       | GOVERN 2.1, 2.3                     | Clause 5.3 (roles), A.3.2                                                             | Appropriate (FAVES)                                                                                                                                | §164.308(a)(2) assigned security responsibility                                                            |
| RAI-04 Risk tiering                                  | GOVERN 1.3, MAP 1.5, MAP 5.1        | Clause 6.1.2 (AI risk assessment), Clause 8.2                                         | IRM risk analysis _(approx. — HTI-1's risk analysis is per-intervention; tiering is the portfolio-level mechanism that scopes it)_                 | §164.308(a)(1)(ii)(A) risk analysis, §164.308(a)(1)(ii)(B) risk management                                 |
| RAI-05 Impact assessment                             | MAP 3.1, 3.2, MAP 5.1, GOVERN 4.2   | Clause 6.1.4 and Clause 8.4 (AI system impact assessment), A.5.2, A.5.3, A.5.4, A.5.5 | Fair, Safe (FAVES)                                                                                                                                 | — _(HIPAA has no impact assessment requirement; a privacy impact analysis is adjacent but not equivalent)_ |
| RAI-10 Pattern library                               | GOVERN 1.3, MANAGE 2.2              | A.6.1.2, A.6.1.3 (responsible development objectives and processes)                   | —                                                                                                                                                  | §164.316(a) _(approx. — a pattern is a reusable documented procedure)_                                     |
| RAI-17 Release approval and residual risk acceptance | MANAGE 1.1, 1.2, 1.3, 1.4           | Clause 6.1.3 and 8.3 (risk treatment), Clause 9.3 (management review)                 | IRM governance                                                                                                                                     | §164.308(a)(1)(ii)(B)                                                                                      |
| RAI-22 Change control and waiver register            | GOVERN 1.5, MANAGE 2.2, MEASURE 2.4 | Clause 10.2 (nonconformity and corrective action), A.6.2.5, A.6.2.6                   | Ongoing maintenance; update and continued validation schedule (categories 8 and 9)                                                                 | §164.308(a)(8) evaluation                                                                                  |
| RAI-24 Training and competence                       | GOVERN 2.2, MAP 3.4                 | Clause 7.2 (competence), Clause 7.3 (awareness), A.4.6                                | —                                                                                                                                                  | §164.308(a)(5) security awareness and training                                                             |

### Data and privacy

| Control                                   | NIST AI RMF               | ISO/IEC 42001                                                                  | HTI-1 / FAVES                                       | HIPAA                                                                                                                                                                        |
| ----------------------------------------- | ------------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RAI-06 Data use record, minimum necessary | MAP 1.1, MEASURE 2.10     | A.7.2, A.7.3, A.4.3                                                            | Development details and input features (category 4) | §164.502(b) and §164.514(d) minimum necessary; §164.506 uses for health care operations; §164.508 where authorization is required                                            |
| RAI-07 De-identification determination    | MEASURE 2.10              | A.7.4, A.7.6                                                                   | —                                                   | §164.514(a)–(b) de-identification standard (expert determination or Safe Harbor); §164.514(e) limited data set                                                               |
| RAI-08 Data and corpus provenance         | MAP 2.3, MEASURE 2.1      | A.7.5 (provenance of data), A.7.4 (quality), A.6.2.7 (technical documentation) | Development details and input features (category 4) | §164.312(c) integrity                                                                                                                                                        |
| RAI-09 Access control and segregation     | MEASURE 2.7, MEASURE 2.10 | A.4.5, A.9.2                                                                   | —                                                   | §164.312(a)(1) access control; §164.312(a)(2)(i) unique user ID; §164.312(d) authentication; §164.308(a)(4) information access management; §164.312(e) transmission security |
| RAI-20 Event logging and audit trail      | MEASURE 2.8, MANAGE 4.1   | A.6.2.8 (recording of event logs)                                              | Ongoing maintenance (category 8)                    | §164.312(b) audit controls; §164.308(a)(1)(ii)(D) information system activity review; §164.316(b)(2) six-year retention                                                      |

A note on the hardest real question in this section: **training on PHI**. Using identifiable PHI to
train a model is not automatically prohibited, and health care operations can cover
quality-improvement and operational uses. But the minimum necessary analysis is genuinely harder for
training than for inference, because a model's weights are not a field list, de-identification for a
training corpus is a different determination than for a report, and the business associate
agreements in the chain may say something specific. In practice the posture pushed hard toward
de-identified or limited data sets for training and identifiable PHI only at inference, because that
posture is simpler to defend, simpler to explain to a client, and avoids the memorization question
entirely. Where that was not possible, it went to the board and to counsel, not to the architecture
review.

### Development, validation, and fairness

| Control                               | NIST AI RMF                                                                                                                        | ISO/IEC 42001                                                                             | HTI-1 / FAVES                                                                                                                             | HIPAA                                            |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| RAI-03 Intake record and intended use | MAP 1.1, MAP 1.3, MAP 1.6, MAP 2.1                                                                                                 | A.6.2.2 (requirements and specification), A.9.4 (intended use)                            | Purpose of the intervention (category 2); details and output (category 1)                                                                 | —                                                |
| RAI-11 Design and oversight review    | MAP 2.1, MAP 2.3, GOVERN 4.1                                                                                                       | A.6.1.3, A.6.2.3 (documentation of design and development)                                | Appropriate, Valid (FAVES)                                                                                                                | §164.308(a)(1)(ii)(B)                            |
| RAI-12 Human oversight specification  | GOVERN 3.2, MAP 3.5, MANAGE 4.1                                                                                                    | A.9.2, A.9.3 (responsible use processes and objectives)                                   | Appropriate, Safe (FAVES); CMS MA 42 CFR 422.101(c) is the binding constraint for coverage decisions                                      | —                                                |
| RAI-13 Model and system card          | MEASURE 2.8, MAP 2.2 (knowledge limits documented), MANAGE 4.1                                                                     | A.6.2.7 (technical documentation), A.8.2 (system documentation and information for users) | **All nine source attribute categories.** The single most valuable mapping in the crosswalk.                                              | §164.316(b) documentation                        |
| RAI-14 Evaluation gates in CI         | MEASURE 1.1, 1.2, MEASURE 2.1, 2.3, 2.5, 2.13                                                                                      | A.6.2.4 (verification and validation)                                                     | Quantitative measures of performance (category 7); external validation process (category 6); Valid, Effective (FAVES)                     | —                                                |
| RAI-15 Fairness testing               | MEASURE 2.11 (fairness and bias evaluated and results documented), MEASURE 4.2                                                     | A.5.4 (impact on individuals or groups), A.7.4                                            | Process used to ensure fairness in development (category 5); update and continued fairness assessment schedule (category 9); Fair (FAVES) | —                                                |
| RAI-16 Adversarial testing            | MEASURE 2.6 (safety), MEASURE 2.7 (security and resilience); NIST AI 600-1 for GenAI-specific risks                                | A.6.2.4, A.4.4 (tooling resources)                                                        | Safe (FAVES)                                                                                                                              | §164.308(a)(1)(ii)(A) risk analysis; §164.312(b) |
| RAI-18 Rollback and kill switch       | **MANAGE 2.4** (mechanisms to supersede, disengage, or deactivate systems performing inconsistently with intended use), GOVERN 1.7 | A.6.2.5 (deployment), A.6.2.6 (operation and monitoring)                                  | Safe (FAVES); IRM risk mitigation                                                                                                         | §164.308(a)(7) contingency plan                  |

### Operations

| Control                                                     | NIST AI RMF                                                                                   | ISO/IEC 42001                                                                                  | HTI-1 / FAVES                                                                  | HIPAA                                                                                               |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| RAI-19 Production monitoring and drift                      | MEASURE 2.4 (tested in production and regularly monitored), MEASURE 3.1, 3.3, MANAGE 4.1, 4.2 | A.6.2.6 (operation and monitoring), Clause 9.1 (monitoring, measurement, analysis, evaluation) | Ongoing maintenance of implementation and use (category 8)                     | §164.308(a)(1)(ii)(D)                                                                               |
| RAI-21 Incident management                                  | GOVERN 4.3, MANAGE 2.3, MANAGE 4.3                                                            | A.8.4 (communication of incidents), Clause 10.2                                                | IRM governance; Safe (FAVES)                                                   | §164.308(a)(6) security incident procedures; §164.400–414 breach notification where PHI is involved |
| RAI-23 Third-party and supply chain                         | GOVERN 6.1, 6.2, MAP 4.1, 4.2, MANAGE 3.1, 3.2 (pre-trained models monitored)                 | A.10.2, A.10.3 (suppliers), A.10.4 (customers)                                                 | Development details (category 4) where a third-party model is the intervention | §164.308(b) and §164.504(e) business associate contracts                                            |
| RAI-25 Cost and unit economics _(not a regulatory control)_ | MANAGE 2.1 (resources required to manage AI risks) _(approx.)_                                | A.4.2, A.4.5 (resource documentation, system and computing resources)                          | —                                                                              | —                                                                                                   |

---

## Where the mapping is approximate

This section is published with the crosswalk rather than kept in private notes, which was a
deliberate decision. Honesty about the seams is what makes the rest of the map usable. If every cell
looks like a clean match, nobody believes any of it, and the audiences for this document read enough
over-claimed compliance mappings to spot one.

1. **HTI-1 does not apply to a health plan.** Everything mapped to HTI-1 above is voluntary adoption
   of its transparency structure. It is used here because the nine source attribute categories are
   the best-specified disclosure checklist available and because provider partners ask. Do not
   represent HTI-1 alignment as HTI-1 compliance; the rule's obligations attach to certified health
   IT developers and to the ONC-ACB reporting path.
2. **FAVES is a principle set, not a control framework.** Mapping a control to "Fair" or "Safe" is a
   communication device. It is not assurance and it will not satisfy an assessor. The column is kept
   because it is the vocabulary clinical and executive stakeholders use, and translating into their
   language is part of the job.
3. **NIST AI RMF subcategory numbering.** The function and category structure is stable; subcategory
   identifiers come from AI RMF 1.0 and its Playbook. Confirm the identifiers against the current
   release before putting them in front of an assessor, and treat NIST AI 600-1 as the place to look
   for generative-AI-specific risks rather than assuming the 1.0 subcategories cover them.
4. **ISO/IEC 42001 clause versus Annex A.** The Annex A controls are the easy part. The clause 4–10
   management system requirements — context, leadership, planning, support, operation, performance
   evaluation, improvement — are where certification effort actually goes, and no amount of good
   per-use-case control implementation substitutes for an internal audit programme and a management
   review. Controls are mapped to clauses where the link is direct, and not pretended otherwise.
5. **ISO 42001 impact assessment is not a HIPAA privacy analysis.** They overlap on data, and they
   ask different questions. An AI system impact assessment under Clause 6.1.4 asks about effects on
   individuals, groups, and society. A minimum necessary analysis asks whether this use of this
   field is permitted. Doing one does not produce the other.
6. **Cost governance has no regulatory home.** RAI-25 is mapped to NIST MANAGE 2.1 and ISO A.4, and
   it is a stretch both times. The control is included anyway, because cost pressure is a real
   driver of unsafe change — a quiet model downgrade for budget reasons alters the failure modes of
   a system that was approved on different evidence. If your framework has no cost control, that
   change arrives as a FinOps decision and never reaches governance.
7. **"Human in the loop" has no standard definition anywhere.** NIST GOVERN 3.2 and MAP 3.5 ask you
   to document human oversight. ISO A.9.2 asks for responsible use processes. Neither tells you what
   adequate oversight is. The four-element specification in RAI-12 is original to this framework,
   and it is the control most strongly recommended for copying, because the gap between "a human
   reviews it" and a reviewer who can realistically disagree is where real incidents live.
8. **Autonomy caps for coverage decisions come from CMS, not from this framework.** For Medicare
   Advantage, 42 CFR 422.101(c) and CMS's 2024 guidance mean an AI output cannot be the sole basis
   for a medical necessity denial. No amount of governance maturity buys you a higher autonomy level
   there. Design to the constraint rather than seeking an exception.

---

## Evidence reuse: the actual payoff

This is the table that got the framework funded. It is what a finance audience saw, because "a
governance framework" is a cost line and "one artifact answers eight audits" is a business case.
Read it as: build the thing in the left column once, answer the questions on the right forever.

> **Pattern — Policy-as-code / shift-left governance:** Because controls emit evidence as they run
> in CI, assurance moves left into the build rather than being reconstructed by hand at audit time.

| Artifact, produced once                 | Satisfies                                                                                                                                                                                                                                                                |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Model card, CI-regenerated**          | ISO 42001 A.6.2.7 technical documentation and A.8.2 user information; NIST MEASURE 2.8 and MAP 2.2; all nine HTI-1 Predictive DSI source attribute categories; HIPAA §164.316(b) documentation; a client's AI due diligence questionnaire; the internal system inventory |
| **Eval gate run in CI**                 | ISO 42001 A.6.2.4 verification and validation; NIST MEASURE 1.x and 2.x; HTI-1 quantitative measures of performance; the release record for G5; the regression evidence for any change audit                                                                             |
| **Fairness report**                     | NIST MEASURE 2.11; ISO 42001 A.5.4; HTI-1 fairness-in-development and continued fairness assessment categories; the FAVES "Fair" conversation with clinical leadership; a NAIC AIS program inquiry                                                                       |
| **Data use record and catalog grants**  | HIPAA minimum necessary and access control; ISO 42001 A.7.2, A.7.3, A.7.5; NIST MAP 1.1 and MEASURE 2.10; the annual access review; the data governance audit                                                                                                            |
| **Intake record and tier score**        | NIST GOVERN 1.3, MAP 1.x, MAP 5.1; ISO 42001 Clause 6.1.2 and A.5.2; the NAIC expectation of a documented risk-based AI program; the portfolio inventory and reporting to the board                                                                                      |
| **Rollback test record**                | NIST MANAGE 2.4; ISO 42001 A.6.2.5; HIPAA §164.308(a)(7) contingency; the operational readiness review                                                                                                                                                                   |
| **Waiver register**                     | ISO 42001 Clause 10.2 nonconformity and corrective action; NIST MANAGE 1.4 residual risk; the board's standing risk report                                                                                                                                               |
| **Prompt, response, and decision logs** | HIPAA §164.312(b) audit controls and §164.308(a)(1)(ii)(D); ISO 42001 A.6.2.8 event logs; NIST MEASURE 2.8; any member or provider inquiry about why a system produced an output                                                                                         |

The pattern is worth stating plainly: **the artifacts that serve the most audits are the ones
engineering already needs.** Nothing in that left column exists only for compliance. The model card
is the on-call runbook, the eval run is the regression suite, the catalog grant is how access works,
the waiver register is the technical debt list. That is the whole trick, and it is why this survived
leadership changes when a document-based framework would not have.

---

## Lessons learned

- **Start from your controls, not from the standards.** The opposite mistake came first: taking
  NIST AI RMF and trying to implement every subcategory produced a long list of things nobody
  owned. Starting from "what do you actually do, and what does it emit" and then mapping outward gave
  a shorter, truer, more defensible map.
- **Pick one certifiable standard and aim at it.** ISO/IEC 42001 was the right choice because it
  produces an attestation a client can read. NIST AI RMF is the better thinking tool and the worse
  assurance artifact. Use both, for different purposes.
- **Find the binding rules first.** For a payer, the NAIC model bulletin and the CMS MA utilization
  management rules are binding and specific, and they were the last two things anyone brought up. If
  you are in a payer and you have mapped NIST and ISO but not those, you have done the optional
  reading and skipped the set text.
- **Keep the approximation notes in the published version.** The seams section above is the part
  risk and audit colleagues trusted. A crosswalk with no caveats reads like marketing, and they have
  read enough of those.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
