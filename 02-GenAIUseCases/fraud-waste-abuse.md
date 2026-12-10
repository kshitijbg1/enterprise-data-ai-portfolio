# Fraud, Waste and Abuse: Precision Is the Product

**Directed the work that cut false positives 22% and lifted recoveries to $4M a year. The win did
not come from finding more suspicious claims. It came from finding fewer, better ones, and
explaining them well enough that investigators could act.**

**Challenge** — Rules engines flag far more claims than an investigations unit can work, so the
constraint is precision and explanation, not recall.

**Industry problem** — Alert fatigue in fraud, waste and abuse: a rules engine produces far more
flags than the Special Investigations Unit can work, so precision at the top of the queue is the
only metric that pays.

**Approach** — Rules, then statistical and graph features, then an LLM that reads and explains, to
rank and justify fewer, better cases investigators can act on.

**Standard pattern** — Precision-vs-recall at working capacity, graph features and entity
resolution, LLM narrative review with citation grounding, human-in-the-loop (HITL).

**Outcome** — False positives down 22%, recoveries lifted to $4M a year (career outcome).

Every payer already has a fraud, waste and abuse rules engine, and every one of them generates more
alerts than the Special Investigations Unit can work. That is the actual problem. Recall is not the
constraint. A rules engine will happily flag 40,000 claims a month. An SIU with 20 investigators can
open maybe 300 cases. So the system's job was reframed as ranking and explanation rather than
detection. Most FWA programmes measure the wrong thing, because recall is easy to improve and
precision is hard.

The second problem is subtler. When precision is poor, investigators learn to distrust the queue.
They work the alert types they personally believe in and ignore the rest. At that point the model's
ranking is irrelevant, because a human heuristic has silently replaced it.

> **Pattern — Precision-vs-recall (alert fatigue):** When investigator capacity, not alert volume,
> is the binding constraint, optimize precision at the top of the queue; extra recall the unit
> cannot work is worth nothing, and the extra false positives are worth less than nothing.

> **Provenance.** These are career outcomes delivered with a client team. The client is anonymous by
> design. No client systems, proprietary code, or PHI appear in this repository.

This use case was scored into the portfolio and then run end to end. The reframe from recall to
precision at the Special Investigations Unit's working capacity was the first change made to an
inherited FWA roadmap. The three-layer split, the decision of which layer got a language model and
which deliberately did not, and delivery leadership alongside the plan's SIU director — who
co-owned the outcome metric — were all set here. It was placed in the high-risk tier at the review
board chaired here, over some objection, because flagging a provider has consequences even though no
clinical decision is being made.

<!--
> 🖼 **Figure 1 — The FWA funnel, and where the constraint actually sits.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** that investigator capacity, not alert volume, is the binding constraint, so the only
>   ranking metric that matters is precision at the top of the queue.
> - **Contains:** a horizontal funnel in five narrowing stages, left to right, each a labelled band
>   with its own caption underneath. Stage 1 "Rules and edits fire" — 40,000 alerts a month, drawn
>   widest. Stage 2 "Statistical and graph scoring" — same volume, re-ordered rather than reduced,
>   shown as the same width but with the band re-sorted into a gradient from dark (high score) to
>   pale (low). Stage 3 "LLM narrative review, top-N only" — a narrow slice taken from the dark end,
>   annotated "cost-capped, a few hundred packets". Stage 4 "SIU opens cases" — about 300 cases a
>   month with 20 investigators, drawn as the narrowest band and marked with a bracket labelled "the
>   real constraint". Stage 5 "Substantiated and recovered" — annotated "false positives down 22%,
>   recoveries lifted to $4M annually". Below the funnel, a thin horizontal arrow spanning stages 1
>   to 4 labelled "recall is free here"; a second arrow spanning stages 3 to 5 labelled "precision
>   is what pays here". A small side note at stage 2: "ranking changes the order, not the volume".
> - **Style:** clean enterprise diagram, flat vector, muted blue and grey tones with a single accent
>   for the capacity bracket, legible at 1600px wide, light background, no vendor logos, no client
>   or provider names.
> - **File:** `images/fwa-alert-funnel.png`
> - **Size:** 1600×900
-->

<!-- When the image exists, replace the spec block above with:
     <p align="center"><img src="images/fwa-alert-funnel.png" alt="FWA funnel from raw alerts to recoveries" width="900"></p> -->

## What is actually hard

**Rules are precise and brittle.** "Flag any claim with modifier 25 on an E/M code billed with a
minor procedure" is a legitimate edit. It also fires on thousands of entirely proper claims. Rules
encode a pattern, not a context.

**Fraud is relational, not per-claim.** A single claim almost never looks fraudulent. A provider
whose billing distribution has drifted three standard deviations from their specialty peer cohort
over nine months looks fraudulent. A cluster of providers who share a billing address, a taxpayer ID
history and a suspiciously closed referral loop looks very fraudulent. None of that is visible at
the claim grain.

**The evidence is half unstructured.** The structured claim tells you what was billed. Whether it
was warranted lives in the medical record, the plan of care, the operative note, the time
documentation. An investigator spends most of their day reading, not querying.

**Precision has a hard floor set by due process.** Flagging a provider is a serious act. It can
trigger a pre-payment review that affects their cash flow, a records request that costs them staff
time, or a referral to a regulator. A false positive is not a harmless extra row in a queue. That
reality is what should set the design, and it is the reason FWA sits in a high-risk tier even though
no clinical decision is being made.

## The design: rules, then statistics and graph, then LLM reading

Three layers, each doing what it is good at, in the order that preserves explainability.

**Layer 1: deterministic rules and edits.** Kept, against pressure to replace them with a model.
NCCI procedure-to-procedure and medically-unlikely edits, modifier misuse, duplicate and unbundling
patterns, place-of-service mismatches, licensure and exclusion-list checks. Rules are
auditable, fast, and defensible in a dispute. They also produce the alert volume, which is fine —
their output is a candidate set, not a case list.

**Layer 2: statistical and graph features.** This is the scoring layer. It answers "is this unusual
for this provider, in this specialty, in this region, at this time" and "what does this provider's
network position look like". Gradient-boosted scoring over a feature store does this, not an LLM. Numeric
anomaly work does not need a language model, and a language model makes it less explainable.

**Layer 3: LLM-assisted narrative review.** For the top of the ranked queue only, the model reads
the claim, the provider's billing history summary, the peer-cohort comparison, and the supporting
clinical documentation, and writes a structured case narrative: what the pattern is, which specific
claims and documents evidence it, which plausible benign explanations exist and whether the record
rules them out, and what the investigator should request next. Every assertion carries a citation.

The language model was restricted to the top of the ranked queue, and that line held through several
requests to widen it. Running it over the whole candidate set would be expensive and pointless.
Running it over the top few hundred, where an investigator was going to look anyway, is where the
economics work, and it is why this capability's unit cost never became a finance conversation.

### Provider-network graph features

The change-point and peer-divergence features were prototyped hands-on before a team was assigned,
to show the SIU director that the signal was there and that it was different from the signal they
already had. The graph is built from claims and provider data: providers, members,
facilities, billing entities, and the encounters that connect them. Edges come from shared members,
referral relationships inferred from encounter sequences, shared addresses, shared taxpayer IDs over
time, and rendering-to-billing provider relationships.

| Feature family                          | What it detects                                                                                                   | How it is computed                                                                                                                                                                        |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Peer-cohort billing divergence          | Upcoding. A provider whose E/M level distribution skews to 99215 while their taxonomy-matched peers sit at 99213. | Per-provider code-mix distribution versus a cohort defined by NPI taxonomy, region, and panel size. Divergence scored and trended, not threshold-tripped.                                 |
| Impossible-day detection                | Service volume that cannot physically have happened.                                                              | Sum of typical service time across all claims for a rendering NPI on a date of service, against hours available. Catches both outright fabrication and rendering-provider identity reuse. |
| Referral ring and closed-loop structure | Collusive referral patterns where a member is cycled among a small provider set with little outside care.         | Community detection on the referral graph, then a closure ratio per community: share of a community's members whose care stays inside the community.                                      |
| Billing pattern similarity              | Billing-mill behaviour, where unrelated providers submit near-identical claim templates.                          | Vector similarity over per-provider code-mix and modifier-usage signatures, clustered. High similarity among providers with no legitimate shared practice is a strong signal.             |
| Shared-identity linkage                 | Shell entities and re-enrolment after exclusion.                                                                  | Entity resolution across address, phone, TIN history and ownership fields. Links a newly enrolled NPI to a previously sanctioned one.                                                     |
| Member-sharing concentration            | Patient brokering and unnecessary-service rings.                                                                  | Jaccard overlap of member panels between providers, relative to what geography and specialty would predict.                                                                               |
| Temporal onset                          | New schemes, which matter more than old ones.                                                                     | Change-point detection on each provider's feature series. A provider who was normal for three years and changed in April is more interesting than one who has always been an outlier.     |

Two of those features are relational, and they are the reason this use case has a graph in it at
all. A closed referral loop with a shared billing identity looks like this, and it has no good SQL
form:

```mermaid
flowchart LR
    subgraph RING[Community detected on the referral graph]
        direction LR
        PA[Provider A<br/>primary care] --> PB[Provider B<br/>pain management]
        PB --> PC[Provider C<br/>imaging]
        PC --> PD[Provider D<br/>DME supplier]
        PD -->|loop closes, member returns to A| PA
    end
    MP[(Shared member panel<br/>high Jaccard overlap)] --> PA
    MP --> PC
    TIN[Shared TIN and<br/>address history] --> PB
    TIN --> PD
    RING --> CR{Closure ratio<br/>share of care<br/>staying inside}
    CR -->|high| FLAG[Scored up, routed to<br/>narrative review]
    CR -->|low| NORM[Ordinary referral pattern,<br/>not scored up]

    classDef flag fill:#6b2737,stroke:#3d1620,color:#ffffff
    class FLAG flag
```

Provider labels are synthetic. The point is the shape: four providers, one member panel, one shared
billing identity, and almost no care leaving the community.

> **Pattern — Graph features and entity resolution:** Model providers, members and billing entities
> as a graph so closed referral loops and shared-identity shell entities surface as single
> traversals rather than multi-join SQL that misses them.

That last one is worth dwelling on. Static outlier detection surfaces the same well-known high
utilizers every month, and investigators have already cleared them. Change-point detection surfaces
new behaviour, which is where unrecovered dollars actually are. Moving the feature emphasis from
"who is unusual" to "who changed" was the change pushed hardest for, and it did more for the queue
than any single model improvement.

## Architecture

```mermaid
flowchart TB
    subgraph SRC[Sources]
        C1[X12 837 claims]
        C2[X12 835 remittance]
        C3[Provider data and NPI registry]
        C4[Exclusion and sanction lists]
        C5[Clinical documentation and records requests]
        C6[Member eligibility and enrolment]
    end

    subgraph LAKE[Governed lakehouse]
        C1 --> B[(Bronze, raw as received)]
        C2 --> B
        C3 --> B
        C4 --> B
        C6 --> B
        B --> S[(Silver, conformed claim and provider models)]
        S --> G[(Gold, feature store and peer cohorts)]
        C5 --> DOC[(Document store, span-addressable)]
    end

    subgraph L1[Layer 1: deterministic]
        S --> R[Rules and edits engine<br/>NCCI, MUE, modifier, duplicate, unbundling]
        R --> CAND[(Candidate alert set)]
    end

    subgraph L2[Layer 2: statistical and graph]
        G --> GR[Provider network graph<br/>shared members, referrals, shared identity]
        GR --> GF[Graph features<br/>community closure, similarity, centrality]
        G --> SF[Statistical features<br/>peer divergence, impossible day, change point]
        GF --> SC[Gradient-boosted risk score]
        SF --> SC
        CAND --> SC
        SC --> RANK[(Ranked queue, precision-tuned)]
    end

    subgraph L3[Layer 3: LLM narrative review]
        RANK --> TOPN[Top-N only, cost-capped]
        TOPN --> RET[Retrieval over claim history,<br/>peer benchmark, clinical documentation]
        DOC --> RET
        RET --> NAR[Case narrative generator<br/>pattern, evidence, benign explanations, next step]
        NAR --> GUARD[Guardrails<br/>citation resolution, no legal conclusions,<br/>no protected-attribute reasoning]
        GUARD --> CASE[(Investigator case packet)]
    end

    subgraph SIU[Investigator workflow]
        CASE --> INV[SIU investigator triage]
        INV --> DEC{Disposition}
        DEC -->|open| WORK[Records request, pre-pay review, audit]
        DEC -->|clear| CLR[Cleared, with reason]
        WORK --> OUT{Outcome}
        OUT -->|substantiated| REC[Overpayment recovery or referral]
        OUT -->|unsubstantiated| CLR
    end

    CLR -.labelled negative.-> FB[(Feedback store)]
    REC -.labelled positive plus recovered amount.-> FB
    INV -.narrative usefulness rating.-> FB
    FB -.-> SC
    FB -.-> EVAL[Eval harness and fairness monitoring]

    classDef human fill:#1f4e79,stroke:#0d2a44,color:#ffffff
    class INV,WORK human
```

Note what the feedback arrow carries. Not just a binary label. It carries the disposition reason,
the recovered amount, and the investigator's rating of whether the narrative was useful.
Training on the binary alone optimizes for cases investigators happened to open, which bakes in
their existing bias toward alert types they already trust.

## Why explanation quality drives recovery rate

This is the unexpected finding, and the one worth carrying to any similar programme.

An investigator does not recover money by identifying a suspicious provider. They recover money by
building a case: pulling the right records, documenting the pattern, surviving the provider's
response, and in some cases supporting an extrapolated overpayment calculation. Every one of those
steps is writing. A ranked score tells an investigator where to start. A well-structured narrative
with resolvable citations gives them most of a first draft.

> **Pattern — Citation grounding with human-in-the-loop (HITL):** The model's output is a cited
> case narrative, never a disposition; a human investigator opens every case, and every assertion
> resolves to a claim line or document span.

So the deliverable changed. The model's output is not a score, it is a document. And the quality
metric the team reported was not AUC. It was the share of case packets an investigator rated as
usable without rework.

The ranked queue ran in parallel with the existing alert queue for the first weeks of rollout, with
investigators working both and rating both, and only then did the ranked queue become the queue.
That parallel run is what produced the precision baseline reported against later.

The secondary effect was on cycle time. Cases that would have taken an investigator two days to
assemble were triageable in an hour, which meant more cases worked per investigator per month at the
same headcount. Recoveries went up because throughput went up and precision went up at the same
time. Either alone would have been a weaker result.

One design detail added late did a lot of work here: making the narrative argue against itself.
Each packet includes a "plausible benign explanations" section, and for each one it states whether
the record rules it out. This forced the model to look for exculpatory evidence rather than only
building a prosecution, and investigators trusted it far more as a result. It also meant that when
the model could not rule out a benign explanation, the case was deprioritized before anyone spent a
day on it. That is where a good chunk of the false-positive reduction came from.

## Fairness and due process

Flagging a provider has consequences. Treating this as a routine fraud-detection problem would have
been a mistake, so the controls specified are closer to what a credit-decisioning model gets.

- **No protected attributes, and no close proxies.** Not member race or ethnicity, not provider
  demographics. Proxies were reviewed too, and this is where it gets uncomfortable: service area
  deprivation indices, language, and certain specialty-plus-geography combinations can proxy for the
  population a provider serves. A model that flags safety-net providers because their patient mix is
  sicker and their coding is legitimately higher is not detecting fraud, it is penalizing a practice
  pattern.
- **Peer cohorts defined to be fair, not just convenient.** Cohorts control for taxonomy, region,
  panel size and case-mix. Without case-mix adjustment, a provider serving a complex population
  looks like an upcoder. Getting cohort definition right removed a visible slice of false positives
  on its own.
- **Flag-rate parity monitoring.** Flag rates and substantiation rates are monitored across provider
  segments including practice size, safety-net status and geography. Divergence between flag rate
  and substantiation rate in a segment is the signal to care about: it means the model is suspicious
  of a group it is wrong about.
- **No legal conclusions from the model.** The narrative describes patterns and evidence. It does
  not use the word fraud, does not assert intent, and does not recommend a referral. Intent is a
  legal determination and the model has no basis for it.
- **Human disposition always.** No automated pre-payment review, payment suspension or records
  request is triggered by a score. An investigator opens every case.
- **Appeal and correction path.** A provider who disputes a finding gets a human review, and the
  outcome feeds the model as a labelled negative. A system that flags providers needs a route for
  being wrong, and it needs to learn from it.
- **Retained reasoning trail.** Every case packet, with its citations and the feature values that
  drove its score, is retained. If a determination is challenged, the system's exact inputs can be
  reconstructed.

## Metrics

| Metric                                      | What it measures                                                                | Note                                                                                                |
| ------------------------------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Precision at the SIU's working capacity     | Share of the top-N ranked alerts that an investigator substantiates             | The only ranking metric that reflects reality. N is the number of cases the unit can actually work. |
| False positive rate                         | Alerts opened and cleared as unsubstantiated                                    | Down **22%**. The headline.                                                                         |
| Recovered dollars                           | Confirmed overpayment recovery and referral value                               | Lifted to **$4M annually**.                                                                         |
| Recovery per investigator-month             | Throughput-adjusted yield                                                       | Separates "better ranking" from "more investigators".                                               |
| Case packet usability rate                  | Share of narratives an investigator uses without rework                         | The explanation-quality metric, and the best leading indicator of recovery.                         |
| Citation resolution rate                    | Share of narrative citations that resolve to a real claim line or document span | Hard gate. Unresolved citations block the packet.                                                   |
| Time to triage                              | Investigator hours from queue to open/clear decision                            | Where the throughput gain showed up.                                                                |
| Change-point yield                          | Substantiation rate on change-point-driven alerts versus static-outlier alerts  | Justified the shift in feature emphasis.                                                            |
| Flag-rate versus substantiation-rate parity | Per provider segment                                                            | Fairness control.                                                                                   |

Precision at working capacity is the metric any FWA team should adopt first. A model with better
overall AUC and worse precision in the top 300 is worse in production, and the aggregate metric will
not show it.

## Lessons learned

**The first queue size was set by model confidence instead of by the unit's real capacity.** It did
not work. Investigators went back to working the alert types they personally trusted, and the
ranking stopped mattering. Resetting N to the number of cases the unit can actually open in a month,
and reporting precision at that N, is what made the model's ordering count for anything.

**Precision at capacity, not recall, is the objective function.** Teams optimize recall because it
is easier to move and it demos well. The SIU cannot work the extra alerts, so the extra recall is
worth nothing and the extra false positives are worth less than nothing.

**The output is a document, not a score.** This reframing changed the project. Once the team
measured narrative usability rather than classifier performance, the work went in the right
direction.

**Keep the rules.** There was real pressure to replace the rules engine with a model, and that
pressure was refused. Rules are auditable and defensible when a provider disputes a finding. The
model ranks and explains; the rules still define the edit.

**Cohort definition is a fairness control, not a modelling detail.** Case-mix adjustment removed
false positives and removed a real unfairness at the same time. It is rare to get both from one
change.

**Train on disposition reasons, not binary labels.** Binary labels encode investigator selection
bias. Reason codes let the model learn why something was cleared, which is what distinguishes an
unusual-but-legitimate provider from a problem.

**Make the model argue the other side.** Requiring an explicit benign-explanation section improved
precision and trust more than any scoring change. If a system is going to accuse someone, it should
be made to consider that it is wrong.

**Graph features earned their cost here, unlike most places.** Referral rings and shared-identity
linkage are genuinely multi-hop relational questions that are awkward in SQL and natural in a graph.
This is one of the few use cases in the portfolio where a graph is worth reaching for early rather
than late. The reasoning is in [RAG or GraphRAG, and when to use neither](rag-vs-graphrag.md).

## Related

- [Responsible AI governance framework](../01-ResponsibleAI/) — the tiering that put FWA in the
  high-risk tier despite there being no clinical decision.
- [RAG or GraphRAG, and when to use neither](rag-vs-graphrag.md).
- [Lessons learned across the GenAI portfolio](lessons-learned.md).

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
