# The Value Came From Automating the Reading, Not the Deciding

**Every GenAI use case that paid off in a payer workflow did the same thing: it turned unstructured
text into a structured, cited claim that a human then acted on. None of them made the decision.**

Owns the enterprise AI investment portfolio this came out of. Screened every candidate on value,
feasibility, risk and regulatory readiness, designed the extract-retrieve-cite pattern nearly all
the shipped use cases share, and built the first criteria-matching prototype for prior authorization
before the delivery teams took it to 400K annual requests. Runs the intake review that funds a use
case or kills it — and has killed more than it has funded.

Healthcare AI programmes start at the decision, because that is where the cost sits. This one started
there too. The first prior authorization design taken to review put a recommendation on the
determination itself, and the board was right to stop it: that decision carries regulatory weight, a
clinician's licence, and a member's coverage. Most programmes stall there and conclude AI is not
ready.

So the work moved one step earlier. A prior authorization reviewer spends most of a case reading:
the request, the medical policy, the provider's attachments, the chart. The decision was to automate
the reading and leave the judgement alone. Give the reviewer the criteria already matched and the
evidence already cited and the decision takes minutes, with the same reviewer, the same authority
and the same audit trail. Cycle time moved because the reading moved.

The result, in practice: prior authorization turnaround from **5 days to 24 hours across 400K annual
requests**; fraud, waste and abuse false positives down **22%** with recoveries lifted to **$4M
annually**; enterprise assistants at **6,000 active users** and **35K conversations per month** at
**25% ticket deflection** and a **98% quality SLA**. **25+ GenAI capabilities** reached production
under one approval path.

> **Provenance.** These are career outcomes delivered with teams at client organizations, which are
> anonymous by design. Everything runnable in this repository is independent work on synthetic data
> and public standards, with no client systems, proprietary code, or PHI. See
> [`../docs/data-provenance.md`](../docs/data-provenance.md).

## How the portfolio was picked

Candidates are screened on three axes before an engineer is assigned. Value: a named metric with a
named owner and a pre-AI baseline. Feasibility: mostly source-system access and corpus ownership,
not model capability. Risk: decision impact, data sensitivity, autonomy — used as a gate, not a
score, because a weighted score lets a high-impact use case average its way into approval. Every
candidate carries a kill date, and the eval set is frozen before the build starts.

```mermaid
quadrantChart
    title Candidate screen - value against feasibility, with risk tier
    x-axis Low feasibility --> High feasibility
    y-axis Low value --> High value
    quadrant-1 Build now
    quadrant-2 Fund the blocker first
    quadrant-3 Park with a kill date
    quadrant-4 Cheap, do between releases
    Prior auth assist T2: [0.68, 0.94]
    FWA narrative review T2: [0.62, 0.78]
    Risk adjustment HCC T2: [0.46, 0.84]
    HEDIS and Stars assist T2: [0.44, 0.66]
    Enterprise assistants T1: [0.86, 0.58]
    Autonomous determination T3: [0.22, 0.90]
```

Top-left is the quadrant that teaches you something: risk adjustment sat there until the chart
corpus was available to index, which was a contract problem, not a model problem. Bottom-left is the
one that was declined — high value, no verifier, a control failure under HIPAA whatever the
accuracy.

## Where the human stays

Clinician-in-the-loop is a design, not a disclaimer, so every use case specifies what the reviewer
sees, how long they have, what the system may pre-fill, and what happens when they disagree. Nothing
auto-submits a code, a denial or a coverage determination. Certified HEDIS measure logic stays
deterministic, with GenAI assisting only the abstraction around it.

## Built to the standards that matter

These sit inside real healthcare plumbing, not next to it. X12 278 with the Da Vinci PAS, CRD and
DTR guides for authorization; X12 837 and 835 for claims and remittance; FHIR R4 for exchange;
ICD-10-CM, CPT, HCPCS, SNOMED CT and LOINC for coding; CMS-HCC for risk adjustment; NCQA HEDIS and
CMS Stars for quality.

## What is in this folder

- [Prior authorization](../02-GenAIUseCases/prior-authorization.md) — the flagship: extraction, RAG,
  criteria matching, clinician decides.
- [Fraud, waste and abuse](../02-GenAIUseCases/fraud-waste-abuse.md) — rules, graph features and LLM
  narrative review.
- [Risk adjustment and HCC](../02-GenAIUseCases/risk-adjustment-and-hcc.md) — evidence-linked
  suggestions, coder confirms, no auto-submit.
- [HEDIS and CMS Stars](../02-GenAIUseCases/hedis-and-stars-quality.md) — abstraction assist around
  certified measure logic.
- [Enterprise AI assistants](../02-GenAIUseCases/enterprise-ai-assistants.md) — ACL-aware hybrid
  retrieval at 6,000 users.
- [RAG or GraphRAG, and when to use neither](../02-GenAIUseCases/rag-vs-graphrag.md) — the selection
  guide, and the case for a semantic layer instead.
- [Lessons learned](../02-GenAIUseCases/lessons-learned.md) — what actually decided outcomes,
  including what did not work.
- [Folder README](../02-GenAIUseCases/README.md) — the full portfolio screen and candidate flow.

---

_Part of [Healthcare Cloud, Data & AI](README.md). Built on synthetic data and public standards.
Independent perspectives and work, not those of any employer or client._
