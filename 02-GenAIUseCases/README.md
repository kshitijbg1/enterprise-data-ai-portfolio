# Pick GenAI Use Cases Like a Portfolio Manager, Not a Lab

**In a payer organization the constraint is never ideas. It is review capacity, source-system
access, and clinician trust. So the job is sequencing, not invention.**

Most enterprise AI programmes stall for the same reason. Fifty ideas arrive, all of them sound good,
and each one is worked as if it were equally valuable, equally buildable, and equally risky. Six
months later there are eight pilots, no production users, and a steering committee asking what
happened. The fix is to screen candidates on three axes before a single engineer is assigned, and to
put the first wave where unstructured text becomes structured decisions inside a workflow a human
already owns.

That is the discipline applied here. Ownership of the enterprise AI investment portfolio for three
payer and provider organizations covers scoring candidates on value, feasibility, risk and
regulatory readiness, sequencing the build, and chairing the board that approves each one onto the
platform. Direction of a 40-person global organization runs through four direct-report leads; the
architecture on the use cases in this folder is set here, and the first of them was coded before
being handed to a team. **25+ GenAI capabilities reached production** under one approval path. The
flagship cut prior authorization turnaround from **5 days to 24 hours across 400K annual requests**.
Portfolio performance and risk posture are reported to the executive committee every quarter.

> **Provenance.** These are career outcomes delivered with teams at client organizations. Clients
> are anonymous by design. Everything runnable in this repository is independent work on synthetic
> data and public standards, with no client systems, proprietary code, or PHI.

## The screen: value, feasibility, risk

This is the screen built and still run here. Three questions, asked in this order, before anything is
funded.

**Value.** Not "is this interesting" but "what line on a P&L or a quality scorecard moves, by how
much, and who owns that line". If no named executive owns the metric, the use case has no sponsor
and will not survive integration. A pre-AI baseline is required at intake. Without a baseline, any
improvement claim later is unfalsifiable, which is the same as worthless.

**Feasibility.** Mostly a data question, not a model question. Can the source systems be reached? Is
the corpus curated, or is it 4TB of SharePoint with no owner? Do the permissions in the source
survive into retrieval? The single biggest predictor of delivery date is how long it takes to get a
service principal with read access to the clinical document store, not anything about the model.

**Risk.** Decision impact, data sensitivity, autonomy. These three factors set the tier, and the
tier sets the depth of review. A use case that drafts an internal policy summary is not the same
animal as one that touches a coverage determination. Tiering on day one is what let approvals move
from 12 weeks to 3, because low-tier work runs against patterns approved in advance instead of
queuing behind full board review. The framework is in
[`../01-ResponsibleAI/`](../01-ResponsibleAI/).

```mermaid
quadrantChart
    title GenAI candidate screen, value against feasibility
    x-axis Low feasibility --> High feasibility
    y-axis Low value --> High value
    quadrant-1 Build now
    quadrant-2 Fund the unblock first
    quadrant-3 Park and revisit
    quadrant-4 Quick wins, keep cheap
    Prior auth criteria match: [0.72, 0.95]
    FWA narrative review: [0.68, 0.82]
    HCC evidence linking: [0.60, 0.80]
    HEDIS gap prioritization: [0.75, 0.62]
    Internal knowledge assistant: [0.88, 0.55]
    Appeals letter drafting: [0.80, 0.45]
    Autonomous claim adjudication: [0.22, 0.90]
    Member-facing symptom triage: [0.30, 0.70]
    Contract language extraction: [0.70, 0.35]
```

Risk is the third axis, and it does not fit on a quadrant. It acts as a gate, not a score. A
high-value, high-feasibility use case that cannot be made safe does not get built. Autonomous claim
adjudication sits top-left for exactly that reason: the value is obvious, the feasibility is poor,
and the risk tier means the human stays in the loop regardless of how good the model gets.

That third axis is why the Mermaid version above is only half the picture, and why this one is worth
rendering properly.

<!--
> 🖼 **Figure 1 — The portfolio screen, with risk as a gate rather than an axis.** _(image to
> generate)_
>
> - **Type:** diagram
> - **Shows:** how I actually sequence candidates — value against feasibility for position, risk
>   tier for whether the candidate is buildable at all, and what each quadrant means as an action.
> - **Contains:** a square scored bubble chart. X axis "Feasibility: source access, corpus
>   ownership, permissions model", low to high. Y axis "Value: does a named owner's metric move",
>   low to high. Bubble area carries the quantity the two axes cannot: the size of the metric at
>   stake, so prior auth criteria match is the largest bubble on the chart and contract language
>   extraction is among the smallest. Four quadrants labelled with actions, not adjectives — top
>   right "Build now", top left "Fund the unblock first", bottom left "Park, and write down why",
>   bottom right "Quick wins, keep them cheap". Nine plotted candidates, each a marker with a short
>   label, positioned as in the Mermaid chart above: Prior auth criteria match and FWA narrative
>   review in Build now; HCC evidence linking and HEDIS gap prioritization in Build now toward the
>   middle; Internal knowledge assistant and Appeals letter drafting in Quick wins; Autonomous claim
>   adjudication and Member-facing symptom triage in Fund the unblock first; Contract language
>   extraction in Park. Risk tier is encoded on the marker, not on an axis: solid fill = low or
>   moderate tier, heavy dark outline = high tier, and a hatched overlay with a small lock glyph =
>   gated, meaning the human stays in the loop regardless of model quality. Autonomous claim
>   adjudication and member-facing symptom triage carry the hatched gate. A legend explains the
>   three marker treatments. A short caption under the plot: "Position is value and feasibility.
>   Size is the metric at stake. The gate is risk, and a gated candidate does not get built just
>   because it moved right."
> - **Style:** clean enterprise strategy diagram, flat vector, muted blue and grey tones with one
>   accent for the gated markers, legible at 1600px wide, light background, no vendor logos, no
>   client names.
> - **File:** `images/genai-portfolio-screen.png`
> - **Size:** 1600×1600
-->

<!-- When the image exists, replace the spec block above with:
     <p align="center"><img src="images/genai-portfolio-screen.png" alt="The portfolio screen, with risk as a gate rather than an axis" width="760"></p> -->

## How a candidate moves

```mermaid
flowchart TD
    A[Intake: business problem, named metric owner, pre-AI baseline] --> B{Value: does a real metric move?}
    B -- no --> X[Reject, write down why]
    B -- yes --> C{Feasibility: source access, corpus owner, permissions model}
    C -- blocked --> D[Fund the data work as its own project]
    C -- clear --> E[Risk tiering: decision impact, data sensitivity, autonomy]
    E --> F{Tier}
    F -- low --> G[Pre-approved pattern, light review]
    F -- moderate --> H[Design review plus eval gate]
    F -- high --> I[Full board review, clinical validation, enhanced monitoring]
    G --> J[Build against a frozen eval set]
    H --> J
    I --> J
    J --> K{Eval gate passed and human-in-loop workflow accepted by the business owner?}
    K -- no --> L[Iterate or kill, no silent pilots]
    K -- yes --> M[Production with unit-cost reporting and drift monitoring]
    D --> C
```

Two enforced rules make this work in practice.

First, **no silent pilots**. Every candidate has a kill date. A pilot with no decision date becomes
a permanent cost centre and a permanent excuse.

Second, **the eval set is frozen before the build starts**. If the team builds and then writes the
eval, the eval will describe what the system happens to do. That pattern, seen firsthand, produces a
marketing number, not an engineering one.

The hard part of running this screen is not the scoring. It is telling a sponsor with an
executive-level idea that it is parked, and writing down why, so the same idea does not come back
next quarter under a different name.

## What is documented here

Each of these is a case study of work designed and directed here. They are written to say what was
decided, why, what it returned, and where the call was wrong. They fit together like this:

```mermaid
flowchart LR
    SCREEN[The screen<br/>value, feasibility, risk] --> RAI[Responsible AI<br/>tiering and approval]
    RAI --> PA[Prior authorization<br/>high tier]
    RAI --> FWA[Fraud, waste and abuse<br/>high tier]
    RAI --> HCC[Risk adjustment<br/>high tier]
    RAI --> HED[HEDIS and Stars<br/>moderate to high]
    RAI --> ASST[Enterprise assistants<br/>low to moderate]
    RAI --> SC[Senior care / post-acute<br/>high, abstention-first]
    PA --> PLAT[Shared platform<br/>hybrid retrieval, eval harness,<br/>guardrails, unit-cost reporting]
    FWA --> PLAT
    HCC --> PLAT
    HED --> PLAT
    ASST --> PLAT
    SC --> PLAT
    PLAT --> LL[Lessons learned<br/>what decided outcomes]
    PLAT --> RG[RAG, GraphRAG<br/>or neither]

    classDef guide fill:#1f4e79,stroke:#0d2a44,color:#ffffff
    class LL,RG guide
```

| Use case                                                | Pattern                                                     | Risk tier        | Measured outcome                                                             |
| ------------------------------------------------------- | ----------------------------------------------------------- | ---------------- | ---------------------------------------------------------------------------- |
| [Prior authorization](prior-authorization.md)           | Extraction + RAG + criteria-match reasoning, human decision | High             | Turnaround 5 days to 24 hours across 400K annual requests                    |
| [Fraud, waste and abuse](fraud-waste-abuse.md)          | Rules + graph features + LLM narrative review               | High             | False positives down 22%, recoveries lifted to $4M annually                  |
| [Risk adjustment and HCC](risk-adjustment-and-hcc.md)   | RAG with evidence linking, coder confirms                   | High             | Evidence-linked suggestions, no auto-submit, coder throughput up             |
| [HEDIS and CMS Stars](hedis-and-stars-quality.md)       | Deterministic measure logic + GenAI abstraction assist      | Moderate to high | Hybrid chart abstraction effort cut, certified logic untouched               |
| [Enterprise AI assistants](enterprise-ai-assistants.md) | ACL-aware vector + BM25 hybrid RAG                          | Low to moderate  | 6,000 active users, 35K conversations/month, 25% deflection, 98% quality SLA |
| [Senior care and post-acute](senior-care-and-post-acute.md) | Extraction + summarization, abstention, human decides   | High             | Reference design — transition summaries, readmission triage, med reconciliation |

Two cross-cutting notes sit alongside the case studies.

- [RAG or GraphRAG, and when to use neither](rag-vs-graphrag.md) — the decision guide, including the
  case for skipping retrieval and querying a governed semantic layer instead.
- [Lessons learned across the GenAI portfolio](lessons-learned.md) — what actually decided outcomes,
  including the things that did not work.

## The pattern behind the pattern

Look at the table and one thing stands out. The highest-return work is not chat. It is
**unstructured to structured**: taking a clinical note, a medical policy, a provider's supporting
documentation, a chart, and turning it into a structured, cited, reviewable claim that a human then
acts on inside a system of record they already use.

Chat is where programmes start because chat demos well. Extraction and criteria matching are where
the money is, because they attach to a transaction with a cycle time and a cost per touch. Declining
a lot of chat proposals to keep delivery capacity on the extraction work is most of what portfolio
ownership turns out to be. If only one thing can be funded, fund the one with a cycle time.

## Built to the standards that matter

Every use case here lives inside real healthcare plumbing, not next to it. X12 278 for authorization
request and response, HL7 FHIR R4 and the Da Vinci PAS, CRD and DTR implementation guides for the
modern path, X12 837 and 835 for claims and remittance, ICD-10-CM, CPT, HCPCS, SNOMED CT and LOINC
for coding, CMS-HCC for risk adjustment, NCQA HEDIS and CMS Stars for quality. Governance maps to
NIST AI RMF, ISO/IEC 42001, HTI-1 Predictive DSI and FAVES, and HIPAA.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
