# Senior Care and Post-Acute: Where GenAI Reaches the People Most at Risk

**Senior care is where payer, provider, and the home finally meet — and where the data is thinnest,
the stakes are highest, and a confident wrong answer does the most harm. So the design rule is
stricter here than anywhere else: AI reads and routes, a person decides.**

**Challenge** — Senior care spans settings (hospital → SNF → home) on thin, stale data, where a
confident wrong answer carries a clinical cost, not just a credibility one.

**Industry problem** — Care transitions in senior care: the hand-off across hospital, SNF and home
runs on thin, stale, largely unstructured data, where a confident wrong answer carries a clinical
cost.

**Approach** — Read-and-route extraction with abstention as a first-class output and fairness checked
across age bands; a nurse or care manager always makes the decision.

**Standard pattern** — Unstructured-to-structured extraction with schema-constrained decoding,
citation grounding, abstention as a first-class output, bias-and-fairness testing across age bands,
and human-in-the-loop (HITL).

**Outcome** — Reference design for post-acute transition summaries, readmission-risk triage, and
medication reconciliation (reference design).

Medicare Advantage, PACE programs, skilled nursing, and home health share a population that is older,
sicker, and moving across settings — hospital to SNF to home — faster than any one system can track.
That transition is where readmissions happen, where medication lists drift, and where a missed
signal becomes an avoidable admission. It is also, for the same reasons, where the right GenAI
pattern pays off most: the work is overwhelmingly **reading unstructured text and turning it into a
structured, cited signal a nurse or care manager acts on**.

> **Provenance.** This is independent reference work on synthetic data and public standards — HL7
> FHIR R4, CMS program structure, and Synthea-generated cohorts aged 65+. No client systems, no
> proprietary code, no PHI. Where outcome figures from professional work appear elsewhere in this
> repository they are labelled as career outcomes; this page makes no such claim and is a design
> reference.

## Why senior care gets the strictest design

Three things are true of this population at once, and together they set the rule.

**The data is thin and stale.** A newly enrolled 82-year-old may arrive with a scanned discharge
summary, a faxed medication list, and nothing structured. The corpus a model has to reason over is
exactly the kind that is easiest to misread.

**The decisions touch care, not paperwork.** A fall-risk flag, a "this member is deteriorating"
signal, a change to a care plan — these move a clinician's attention and sometimes a visit. That is
a high decision-impact tier under the [risk-tiering rubric](../01-ResponsibleAI/risk-tiering-rubric.md),
every time.

**The failure mode is quiet.** A stale-but-plausible answer — a medication that was stopped last
month, a benefit that rolled over — is the one a busy care manager is least equipped to catch. It is
the same failure underestimated in the
[enterprise assistant work](enterprise-ai-assistants.md), and in senior care it has a clinical cost,
not just a credibility one.

So nothing here auto-decides. The pattern is read-and-route with a person on the decision, and the
groundedness gate is non-negotiable.

> **Pattern — Abstention with human-in-the-loop (HITL):** A low-confidence read is routed to a
> person unread rather than guessed, and a nurse or care manager owns every decision; the
> groundedness gate is non-negotiable.

## Four candidates, screened

Run through the same screen as the rest of the [portfolio](README.md) — value, feasibility, risk —
senior care sorts cleanly.

| Candidate | What the model does | What the human does | Risk tier |
| --- | --- | --- | --- |
| **Post-acute transition summary** | Read discharge documents, draft a structured hand-off (diagnoses, meds, follow-ups) with every item cited to the source | Care manager confirms before it enters the care plan | High |
| **Readmission-risk triage** | Combine structured history with a GenAI read of recent notes to rank who a limited nursing panel should call first | Nurse owns the call list and the outreach | High |
| **Remote-monitoring signal summarization** | Turn a noisy stream of device readings and check-in notes into a short "what changed" brief per member | Clinician decides whether it warrants contact | Moderate to high |
| **Medication reconciliation assist** | Line up the pre-admission, inpatient, and discharge med lists and surface the discrepancies | Pharmacist or nurse reconciles | High |

The highest-value one is the least glamorous: the **post-acute transition summary**. It attaches to
a transition that has a cycle time (hours after discharge) and a cost per miss (a readmission), which
is exactly the signature the [portfolio screen](README.md#the-pattern-behind-the-pattern) rewards.
Remote-monitoring dashboards demo better and move less.

## The pattern

```mermaid
flowchart LR
    SRC[Discharge docs, med lists,<br/>device readings, check-in notes<br/>synthetic, FHIR + text] --> EXT[Extract + summarize<br/>schema-constrained, every claim cited]
    EXT --> G{Groundedness + schema gate}
    G -- fails --> ABS[Abstain: route to human unread,<br/>flag as low-confidence]
    G -- passes --> RANK[Rank / brief<br/>who changed, what changed]
    RANK --> HUMAN[Nurse / care manager<br/>owns the decision and the outreach]
    HUMAN --> EHR[Care plan / system of record]

    classDef gate fill:#1f4e79,stroke:#0d2a44,color:#ffffff
    class G,ABS gate
```

It is the extraction pattern from
[`../03-Projects/AgenticAI/foundational-patterns.md`](../03-Projects/AgenticAI/foundational-patterns.md)
with two senior-care-specific choices bolted on: **abstention is a first-class output** (a
low-confidence read is routed to a human unread, never guessed), and **the fairness gate is checked
across age bands**, because an extractor that works well at 68 and poorly at 88 fails exactly the
people the program exists for.

That fairness check is not a slogan. The method is documented in
[`../01-ResponsibleAI/bias-and-fairness-testing.md`](../01-ResponsibleAI/bias-and-fairness-testing.md):
stratify a synthetic evaluation cohort by age band (`65-74`, `75-84`, `85+`), measure the
clean-extraction rate in each, and treat a rate that drifts too far between bands as a release
blocker — not a note in a report.

> **Pattern — Bias-and-fairness testing:** Stratify the evaluation cohort by age band and block any
> release whose clean-extraction rate drifts too far between bands, so the extractor does not fail
> the oldest members the programme exists for.

## What to watch

- **Transitions, not snapshots.** The value is in the moments a member moves between settings. Build
  for the hand-off, not the dashboard.
- **Abstention rate is a health metric, not an embarrassment.** A senior-care assistant that never
  abstains is not confident, it is unsafe. Track the abstention rate and who it routes to.
- **One wrong medication is the whole product.** Med reconciliation is the highest-trust surface in
  the list. It earns the tightest eval set and the slowest rollout.

## Built to the standards that matter

Grounded in the plumbing this population actually moves through: HL7 FHIR R4 for clinical data, CMS
program structure for Medicare Advantage and PACE, and CMS-HCC and the Stars measures where quality
and risk adjustment intersect with the [HEDIS and Stars work](hedis-and-stars-quality.md). Governance
maps to NIST AI RMF, ISO/IEC 42001, HTI-1 Predictive DSI and FAVES, and HIPAA.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
