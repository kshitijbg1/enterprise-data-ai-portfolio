# Production RAG and GraphRAG: Retrieval Is the Product

**In a production RAG system the model is the least interesting component. Retrieval quality,
permission correctness and citation integrity decide whether the thing is usable, and all three are
engineering problems.**

**Challenge** — A RAG demo takes an afternoon, but in an enterprise retrieval returns the wrong policy version, leaks content users are not cleared to see, and gives citations nobody can verify.

**Industry problem** — Enterprise RAG fails on the parts a demo skips: near-duplicate corpora with no notion of the current version, source-system access control flattened away in the index, and citations that point at a chunk rather than a verifiable location.

**Approach** — Put most of the engineering into retrieval, permissions and evidence, and treat the generation step as the part that is easiest to swap.

**Standard pattern** — Hybrid retrieval with permission-aware filtering: dense plus lexical retrieval, ACLs enforced before ranking, citation verification, and a control-plane/data-plane split when retrieval becomes an agent tool.

**Outcome** — Domain-tuned RAG and GraphRAG platforms that cut prior auth turnaround from 5 days to 24 hours across 400K annual requests and reached 6,000 assistant users (career outcome).

A retrieval demo takes an afternoon. Chunk some documents, embed them, stuff the top five into a
prompt, and the answers look good. Then it meets an enterprise and three things break at once.
Retrieval returns plausible but wrong passages because the corpus has near-duplicate policy versions
and nothing distinguishes the current one. Users see content they are not cleared to see, because
the vector index flattened away the source system's access control. And nobody can tell whether an
answer is grounded or invented, because the citations point at a chunk rather than at a verifiable
location in a document.

In healthcare those are not polish items. A utilization management reviewer acting on the wrong
version of a medical policy is a clinical and a compliance problem. So the architecture puts most of
its engineering into retrieval, permissions and evidence, and treats the generation step as the part
that is easiest to swap.

> **Pattern — permission-aware retrieval:** ACLs from the source system are enforced for the calling
> user before ranking, so a user only ever retrieves — and only ever cites — what they are cleared
> to open.

The result, in practice: domain-tuned LLM, RAG and GraphRAG platforms across prior authorization,
utilization management, risk adjustment and HEDIS/Stars workflows with clinician-in-the-loop review.
Prior auth turnaround went from **5 days to 24 hours** across **400K annual requests**. FWA false
positives came down **22%** with recoveries lifted to **$4M annually**. Enterprise assistants
reached **6,000 active users** and **35K conversations per month** at **25% ticket deflection** and
a **98% quality SLA**. Platform run-rate cost came down **40%**, roughly **$400K a year**.

> **Provenance.** These are career outcomes. Everything runnable in this repository is an
> independent reference implementation on synthetic data and public standards, with no client
> systems, proprietary code, or PHI.

Ownership of the enterprise AI investment portfolio in the current role means picking which use
cases get built and carrying accountability for what they cost and what they return. Delivery of
these platforms across prior authorization, utilization management, risk adjustment and HEDIS/Stars
was directed from this role, and the retrieval architecture itself was designed here — the hybrid
index, the permission filter position, the citation verification step. The chunking and the eval
harness were prototyped first-hand before being handed to the platform team, with quarterly
reporting on this portfolio to the executive committee and the client governance board. The
permission-filter decision below is the one that went wrong first and had to be paid for.

<!--
> 🖼 **Figure 1 — Where a question actually goes.** _(animation to generate)_
>
> - **Type:** animation (GIF/MP4)
> - **Shows:** that retrieval is a funnel with a permission gate inside it, and that the gate sits
>   before ranking rather than after — the single most consequential ordering decision in the
>   platform.
> - **Contains:** a left-to-right funnel with a candidate counter at every stage and the caller's
>   identity badge pinned at the top. Stages animating in sequence: (1) _Question_ and _intent
>   classified — factual lookup_; (2) two parallel lanes filling at once, _Dense — top 50_ and
>   _Lexical BM25 — top 50_; (3) _Reciprocal rank fusion — ~100_; (4) _Metadata filter — effective
>   date, line of business, plan_, counter dropping, with a chip reading _policy version in force on
>   the date of service_; (5) **Permission filter** as a distinct emphasised gate, counter dropping
>   again, side readout _removed by ACL: 23_; (6) _Cross-encoder reranker — top 8_; (7) _Context
>   assembly with citation anchors_; (8) _Generation_; (9) _Groundedness verification_, where one
>   claim is struck through and removed; (10) _Answer with citations_, each badged _openable by this
>   user_. Then a short second pass labelled _the wrong way_, with the permission gate moved to sit
>   after the reranker: the reranker counter is unchanged but the final set collapses from 8 to 2,
>   captioned _post-filtering: narrow permissions get worse answers, and the answer shape leaks what
>   exists_. Beats: ~1s per stage, 2s hold on the permission gate, 2s on the struck-through claim,
>   3s on the final comparison, loop.
> - **Style:** clean flat vector motion graphic, muted blue tones with one accent colour used only
>   for the permission gate and one red accent for the removed claim and the collapsed set, counters
>   large and legible, light background, no vendor logos, no PHI, synthetic content only.
> - **File:** `images/retrieval-funnel.gif`
> - **Size:** 1600×700
-->

---

## C4 Level 1 — system context

```mermaid
graph TB
    subgraph Users
        UM["UM nurse / clinical reviewer"]
        CODER["Risk adjustment coder"]
        QA["Quality analyst - HEDIS, Stars"]
        SVC["Member services agent"]
        ENG["Internal staff<br/>enterprise assistant"]
    end

    RAG["RAG and GraphRAG platform<br/>retrieve, ground, generate, cite"]

    subgraph Corpora["Knowledge sources"]
        POLICY["Medical policies and<br/>coverage criteria"]
        GUIDE["Clinical guidelines and<br/>care pathways"]
        CONTRACT["Provider contracts and<br/>benefit documents"]
        REG["Regulatory and<br/>measure specifications"]
        SOP["Internal SOPs and<br/>operational runbooks"]
        CLIN["Clinical notes and<br/>structured clinical data"]
        CLAIM["Claims and<br/>authorization history"]
    end

    LAKE["Governed lakehouse<br/>canonical and gold data"]
    RAI["Responsible AI gates<br/>see ../01-ResponsibleAI/"]

    Users --> RAG
    Corpora --> RAG
    LAKE --> RAG
    RAI -.->|"approval, evals,<br/>monitoring obligations"| RAG
```

Structured data from the lakehouse is a first-class retrieval source rather than an afterthought.
Most useful healthcare answers need both: the policy text that states the criteria, and the member's
actual claims and clinical history to evaluate against it. The first pilot read documents only, and
clinical reviewers flagged within a fortnight that it was answering half the question.

---

## C4 Level 2 — container diagram

```mermaid
graph TB
    subgraph INGEST["Corpus ingestion"]
        CONN["Source connectors<br/>document stores, wikis,<br/>policy systems, lakehouse"]
        EXTRACT["Extraction<br/>PDF, DOCX, HTML, tables<br/>layout-aware parsing"]
        NORM["Normalization<br/>canonical text + structure,<br/>version and effective dates"]
        ACLSYNC["ACL extraction<br/>source permissions captured<br/>per document at ingest"]
        CHUNK["Chunking<br/>structure-aware, with<br/>heading path and overlap"]
        ENRICH["Metadata enrichment<br/>doc type, effective date,<br/>line of business, jurisdiction,<br/>plan, superseded-by"]
        PII["PHI handling<br/>classify, tag, decide<br/>index vs reference"]
    end

    subgraph INDEX["Index tier"]
        EMB["Embedding service<br/>batched, cached, versioned"]
        VEC["Vector index<br/>dense embeddings + metadata"]
        BM["Lexical index<br/>BM25 - codes, exact terms"]
        KG["Knowledge graph<br/>entities and relationships<br/>policy, condition, procedure,<br/>member, provider, authorization"]
        META["Metadata store<br/>doc registry, versions,<br/>ACL snapshots, lineage"]
    end

    subgraph RETRIEVE["Retrieval tier"]
        ROUTER["Query router<br/>classify intent:<br/>lookup, comparison, multi-hop,<br/>aggregation"]
        REWRITE["Query understanding<br/>expansion, code normalization,<br/>decomposition for multi-hop"]
        HYB["Hybrid retrieval<br/>dense + lexical, fused"]
        GRAPHQ["Graph traversal<br/>bounded multi-hop<br/>with path capture"]
        SQLQ["Structured query<br/>governed SQL over gold"]
        ACLF["Permission filter<br/>applied pre-ranking,<br/>caller identity enforced"]
        RERANK["Cross-encoder reranker<br/>top-k from ~100 to ~8"]
        ASSEM["Context assembler<br/>dedupe, order, budget,<br/>attach citations"]
    end

    subgraph GEN["Generation tier"]
        TIER["Model router<br/>tier by task complexity<br/>and risk class"]
        LLM["LLM inference<br/>small / mid / frontier tiers"]
        CITE["Citation enforcement<br/>every claim mapped to a span;<br/>unsupported claims stripped<br/>or answer refused"]
        GUARD["Output guardrails<br/>PHI leak check, scope check,<br/>clinical-advice boundary"]
        HITL["Human-in-the-loop<br/>clinician review for<br/>decision-support outputs"]
    end

    subgraph PLANE["Platform plane"]
        CACHE["Caching<br/>embedding, retrieval,<br/>semantic response"]
        EVAL["Eval harness<br/>offline suites + online sampling<br/>runs in CI and in production"]
        OBS["Observability<br/>traces, retrieval diagnostics,<br/>groundedness, latency"]
        COST["Cost control<br/>token budgets, per-use-case<br/>unit economics, quotas"]
        FEED["Feedback capture<br/>thumbs, corrections,<br/>reviewer overrides"]
    end

    CONN --> EXTRACT --> NORM --> CHUNK --> ENRICH --> EMB
    NORM --> ACLSYNC --> META
    NORM --> PII
    EMB --> VEC
    CHUNK --> BM
    ENRICH --> KG
    ENRICH --> META

    ROUTER --> REWRITE
    REWRITE --> HYB
    REWRITE --> GRAPHQ
    REWRITE --> SQLQ
    VEC --> HYB
    BM --> HYB
    KG --> GRAPHQ
    HYB --> ACLF
    GRAPHQ --> ACLF
    SQLQ --> ACLF
    META --> ACLF
    ACLF --> RERANK --> ASSEM --> TIER --> LLM --> CITE --> GUARD --> HITL

    CACHE -.-> HYB
    CACHE -.-> LLM
    OBS -.-> RETRIEVE
    OBS -.-> GEN
    EVAL -.-> RETRIEVE
    EVAL -.-> GEN
    COST -.-> TIER
    FEED --> EVAL
```

---

## Permissions-aware retrieval

This section leads because the lesson landed too late the first time. On an early platform,
retrieval was built first and ACL filtering added afterwards; it touched ingestion, the index
schema, the retriever and the cache, and it invalidated the index. It was close to a rebuild, and
that is why this section leads.

**The rule now set before any retrieval work starts: retrieval honours the source system's ACLs,
evaluated for the calling user, applied before ranking.** Not after. Not as a post-hoc filter on the
answer.

```mermaid
sequenceDiagram
    participant U as User
    participant API as Platform API
    participant ID as Identity<br/>groups + roles
    participant R as Retriever
    participant IDX as Indexes<br/>vector + lexical + graph
    participant ACL as ACL store<br/>per-document
    participant RR as Reranker
    participant G as Generation

    U->>API: question
    API->>ID: resolve caller identity<br/>groups, roles, purpose of use
    ID-->>API: principal set
    API->>R: query + principal set
    R->>IDX: candidate retrieval<br/>with ACL predicate pushed down
    IDX->>ACL: filter by principal set
    ACL-->>IDX: permitted candidates only
    IDX-->>R: filtered candidate set
    R->>RR: rerank permitted candidates
    RR-->>G: top-k, all permitted
    G-->>U: answer + citations<br/>all to documents the user can open
    Note over R,ACL: Filter runs BEFORE ranking.<br/>Post-filtering shrinks the<br/>result set and leaks via<br/>answer-shape side channels.
```

Three reasons pre-filtering is non-negotiable:

**Post-filtering breaks relevance.** Retrieve 100, rank, then drop what the user cannot see, and a
user with narrow permissions gets two results instead of eight. Their answers are measurably worse
for a reason they cannot see.

**Post-filtering leaks.** If the generation step saw a restricted document before filtering,
phrasing and framing carry information. "I found nothing about that" versus "I cannot answer that"
is itself a signal about what exists.

**Every citation must be openable by the user.** A citation to a document the user cannot access is
both useless and a disclosure that the document exists.

The implementation detail that matters: **ACLs are captured at ingestion and refreshed on a
schedule, and the authorization decision is made at query time against current identity.** An index
holding a six-month-old ACL snapshot will serve content to someone who changed teams in March. On a
PHI corpus, ACL snapshots refresh far more often than re-embedding, because permission staleness is
a disclosure risk while embedding staleness is only a quality issue.

For PHI specifically there was a further decision: **index the content, or index a reference.** The
choice was to index it, with a hard scope predicate. Member clinical notes are indexed per-member
with the member identifier as a hard retrieval predicate — a query can only ever retrieve chunks for
the member in scope for that request. Policy and guideline content carries no PHI and is indexed
openly within its ACL. Mixing those two in one index with only metadata separating them is how
cross-member leakage happens.

---

## Chunking: the decision with the largest quality effect

Chunking determines what retrieval can possibly find. Get it wrong and no amount of reranking
recovers — a month went into tuning rerankers on a corpus whose real problem was that criteria had
been split away from the conditions they applied to. The table below is how the choice is made now,
and the row marked as the default is the one in use.

| Strategy                     | How it works                                                                                                               | Where it wins                                                                                                       | Where it fails                                                                    |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Fixed-size with overlap      | N tokens, sliding window                                                                                                   | Simple, predictable, fine for homogeneous prose                                                                     | Splits tables, separates criteria from the condition they apply to                |
| Sentence or paragraph        | Natural language boundaries                                                                                                | Clean units, good for narrative                                                                                     | Paragraphs vary wildly in length; a clinical note paragraph may be one line       |
| **Structure-aware**          | Split on document structure — headings, sections, list items, table boundaries — with a parent heading path on every chunk | **Default.** Medical policies, guidelines and SOPs are heavily structured, and the structure carries the meaning | Needs decent layout extraction; scanned PDFs need OCR plus layout analysis first  |
| Semantic                     | Split where embedding similarity drops                                                                                     | Good on unstructured prose with no markup                                                                           | Compute-heavy at corpus scale, and unpredictable chunk sizes complicate budgeting |
| Parent-child                 | Retrieve small precise chunks, return the larger parent section as context                                                 | **Used with structure-aware for policies.** Precision in matching, completeness in context                          | Two indexes to keep consistent                                                    |
| Per-entity (structured data) | One chunk per entity or per event, rendered as text with its key attributes                                                | Claims, authorizations, lab results                                                                                 | Needs a rendering template per entity type and careful date handling              |

What runs for a healthcare corpus: **structure-aware chunking with a parent-child
retrieval pattern and a heading path on every chunk.**

A medical policy has sections — indications, exclusions, documentation requirements, codes. Chunking
on structure keeps a criterion with its section. The heading path
(`Policy 412 > Coverage Criteria > Exclusions`) goes into the chunk text and into metadata, which
does two things: it gives the embedding disambiguating context, and it lets the citation point at a
section a human can navigate to.

The parent-child pattern solves a specific failure. Small chunks match precisely but arrive without
context, so the model sees "must be documented within 30 days" and does not know what must be. Large
chunks carry context but dilute the embedding and match poorly. So: embed and match on small chunks,
return the parent section for generation.

**Tables need separate handling.** Coverage tables, code lists and fee schedules destroy
prose-shaped chunking. Tables are extracted as structured objects, a text rendering is indexed for
retrieval, and the structured form is passed to generation. This went in after a reviewer flagged a
partial code list in an answer — a code list split across three chunks is worse than useless,
because the model reports the fragment confidently.

**Versioning is part of chunking rather than metadata trivia.** Policy corpora are full of
near-duplicate versions. Every chunk carries the effective date range, the version and a
superseded-by pointer, and retrieval filters to the version in force on the relevant date by default
— which for a UM review is the date of service, not today. This fixed more wrong answers than any
model change. Without it the retriever returns three versions of the same criterion and the
reranker, which has no notion of currency, picks on textual similarity alone.

---

## Hybrid retrieval and reranking

```mermaid
flowchart TD
    Q["User query"] --> CLS["Intent classification"]
    CLS -->|"factual lookup"| PATH1["Hybrid retrieval"]
    CLS -->|"multi-hop / relationship"| PATH2["Graph traversal<br/>+ hybrid"]
    CLS -->|"aggregation / count"| PATH3["Structured SQL<br/>over gold tables"]
    CLS -->|"comparison"| PATH4["Decompose into sub-queries,<br/>retrieve each, then synthesize"]

    PATH1 --> DENSE["Dense retrieval<br/>embedding similarity<br/>top 50"]
    PATH1 --> LEX["Lexical BM25<br/>top 50"]
    DENSE --> FUSE["Reciprocal rank fusion"]
    LEX --> FUSE
    FUSE --> MFILT["Metadata filter<br/>effective date, LOB,<br/>jurisdiction, plan"]
    MFILT --> ACLF["Permission filter"]
    ACLF --> RR["Cross-encoder reranker<br/>~100 candidates to top 8"]
    RR --> DIV["Diversity pass<br/>cap chunks per document"]
    DIV --> CTX["Context assembly<br/>token budget, ordering,<br/>citation anchors"]
    PATH2 --> ACLF
    PATH3 --> CTX
    PATH4 --> FUSE
```

**Why lexical search stays in the stack.** Dense retrieval is poor at exact identifiers, and
healthcare queries are full of them. A user asking about CPT 99215 or ICD-10 E11.9 needs an exact
match; embeddings treat E11.9 and E11.8 as nearly identical, and those are different conditions. So
retrieval is hybrid — BM25 for the codes, policy numbers and acronyms, dense vectors for
clinical paraphrase — because policy numbers are exact strings and clinical language never is.
Dropping lexical retrieval because dense embeddings are more modern is the most common
self-inflicted quality loss in designs brought to review here. Reciprocal rank fusion combines them
because it needs no tuned score weights, and dense and lexical scores are not on comparable scales.

> **Pattern — hybrid retrieval:** Lexical BM25 catches exact codes and identifiers, dense vectors
> catch clinical paraphrase, and reciprocal rank fusion merges them without tuned score weights.

**When a reranker earns its cost.** A cross-encoder reads the query and the candidate together, so
it is far more accurate than vector similarity — and it costs a forward pass per candidate, adding
latency and compute.

| Add a reranker when                                                          | Skip it when                                                               |
| ---------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| The corpus has many near-duplicate documents (policy versions, SOP variants) | The corpus is small and distinct, and top-5 recall is already high         |
| Precision at small k matters because the context budget is tight             | Latency budget is under a few hundred milliseconds end to end              |
| Queries are long and specific, where embedding similarity is weakest         | Queries are short keyword lookups that BM25 already nails                  |
| The decision is consequential and a wrong passage has real cost              | Cost per query is the binding constraint and quality is already acceptable |

This is measured rather than assumed: retrieval recall at 50 versus precision at 8, with and without
the reranker, on a labelled eval set. On a healthcare policy corpus the reranker was worth it
clearly, because near-duplicate versions are exactly its strength. On an internal IT helpdesk corpus
it was not — the documents were distinct enough that fusion already got the right one into the top
three.

---

## GraphRAG: when to add a graph, and when not to

A knowledge graph is a real cost: entity extraction, relationship extraction, resolution, schema
maintenance, keeping it fresh. Graph proposals at design review are refused more often than approved
here, because a graph is only worth adding when the questions are structurally multi-hop and vector
retrieval genuinely cannot get there. That is a narrower set of cases than the enthusiasm suggests —
early enthusiasm here included.

```mermaid
graph LR
    subgraph KGBUILD["Graph construction"]
        SRC["Canonical data<br/>+ document corpus"] --> NER["Entity extraction<br/>LLM-assisted, schema-constrained"]
        NER --> REL["Relationship extraction<br/>typed edges with provenance"]
        REL --> RES["Entity resolution<br/>to enterprise identifiers<br/>member MPI, provider, code"]
        RES --> GRAPH["Property graph"]
        GRAPH --> COMM["Community detection<br/>+ hierarchical summaries"]
    end

    subgraph SCHEMA["Graph schema - healthcare"]
        M["Member"] -->|"has_condition"| C["Condition"]
        M -->|"received"| P["Procedure"]
        M -->|"enrolled_in"| PL["Plan"]
        M -->|"attributed_to"| PR["Provider"]
        PR -->|"contracted_under"| CT["Contract"]
        PR -->|"practices_at"| L["Location"]
        C -->|"governed_by"| POL["Policy"]
        P -->|"requires_auth_per"| POL
        POL -->|"cites"| GL["Guideline"]
        C -->|"maps_to"| CODE["Code - ICD / SNOMED"]
        P -->|"maps_to"| CODE
        POL -->|"supersedes"| POL2["Prior policy version"]
        A["Authorization"] -->|"for_member"| M
        A -->|"for_procedure"| P
        A -->|"decided_under"| POL
    end
```

**Where the graph clearly wins.**

_Prior authorization and utilization management._ The question is "does this member's situation meet
the criteria for this procedure under the policy in force, given their history?" That is a
traversal: member to conditions to governing policy to criteria, plus member to prior authorizations
and claims. Vector retrieval finds the policy text. It cannot establish that the member has the
prerequisite diagnosis and failed the required conservative therapy first.

_Fraud, waste and abuse._ FWA signal lives in relationship patterns — provider referral rings,
shared addresses, billing patterns across linked entities. These are graph structures by nature.
Pattern and centrality analysis on the graph is what cut false positives **22%**: the graph supplied
the context that explained why an apparently anomalous claim was legitimate, and conversely surfaced
linked-entity patterns that per-claim scoring could not see.

_Risk adjustment._ Finding supporting documentation for an HCC means connecting a condition to the
encounters, notes and claims that evidence it, across the year, under the coding guidelines in
force. Multi-hop with provenance on every edge.

_Policy lineage._ "Which guideline does this criterion come from, and what changed in the last
version?" Supersession is an edge, not a text similarity.

**Where a graph is the wrong answer.** This is the judgement applied here, with the workloads above
plotted on it:

```mermaid
quadrantChart
    title Does this workload justify a knowledge graph
    x-axis Small corpus few entities --> Large corpus resolved entities
    y-axis Single hop lookup --> Multi hop with relationships
    quadrant-1 Build the graph
    quadrant-2 Fix chunking and retrieval first
    quadrant-3 Hybrid retrieval only
    quadrant-4 Route to governed SQL
    Prior auth and UM: [0.82, 0.88]
    Fraud waste and abuse: [0.88, 0.92]
    Risk adjustment HCC: [0.78, 0.8]
    Policy lineage: [0.62, 0.72]
    Enterprise assistant FAQ: [0.7, 0.15]
    Member services lookup: [0.55, 0.12]
    Measure counts and rates: [0.85, 0.2]
    Small SOP corpus: [0.18, 0.55]
```

The lower-right quadrant is the one teams get wrong most often. Counting and aggregation look like
graph questions because they involve relationships, and they are SQL questions over gold tables —
running them as traversals is slower and less correct. The upper-left is the other trap: a genuinely
multi-hop question on a small corpus is usually a chunking problem wearing a graph costume.

| Situation                                     | Why not                                                                                                                          |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Single-document factual lookup                | Hybrid retrieval answers it faster and cheaper. A graph adds latency and nothing else.                                           |
| Corpus under a few thousand documents         | Construction and maintenance cost exceeds the benefit. Make hybrid retrieval and chunking good first.                            |
| Aggregation and counting                      | This is a SQL query against gold tables. Running counts over a graph is slower and less correct. Route it to structured query.   |
| Fast-changing content with no stable entities | Graph freshness becomes the dominant operational cost.                                                                           |
| No entity resolution available                | A graph with unresolved duplicate entities produces confidently wrong traversals. The MPI is a prerequisite, not a nice-to-have. |

**Honest costs of running a graph.** Entity and relationship extraction needs evaluation like any
other model output — extraction precision and recall, measured, with a labelled set. Schema changes
are migrations. Freshness is a pipeline with its own SLA. And traversal needs depth and breadth
bounds, because an unbounded multi-hop query on a dense healthcare graph will return half the graph
and blow the context budget. Hops are bounded explicitly per query type and the traversal path is
captured so the answer can cite the reasoning chain, not just the endpoint.

The combination that works best in practice is not graph-instead-of-vector. It is **graph for
structure and vector for text**: traverse to find the relevant entities and policies, retrieve text
for those specific nodes, and generate from both. The graph narrows the search space; the vector
index supplies the language.

---

## Generation, citation enforcement and the human in the loop

```mermaid
flowchart TD
    CTX["Assembled context<br/>with citation anchors"] --> ROUTE["Model router"]
    ROUTE -->|"simple extraction,<br/>classification, formatting"| SMALL["Small model tier<br/>cheapest, fastest"]
    ROUTE -->|"standard synthesis"| MID["Mid model tier"]
    ROUTE -->|"complex clinical reasoning,<br/>high-risk decision support"| FRONT["Frontier model tier"]
    SMALL --> DRAFT["Draft answer<br/>with inline span references"]
    MID --> DRAFT
    FRONT --> DRAFT
    DRAFT --> VER["Groundedness verification<br/>decompose into claims,<br/>check each against cited span"]
    VER -->|"all claims supported"| GUARD["Output guardrails"]
    VER -->|"some unsupported"| STRIP["Strip unsupported claims<br/>or refuse with explanation"]
    STRIP --> GUARD
    GUARD -->|"PHI scope check,<br/>clinical-advice boundary,<br/>prompt-injection output check"| OUT["Answer + citations"]
    OUT --> RISK{"Risk class<br/>from Responsible AI tiering"}
    RISK -->|"low risk,<br/>informational"| SHIP["Return to user"]
    RISK -->|"decision support"| REVIEW["Clinician in the loop<br/>reviewer sees answer,<br/>citations and the evidence"]
    REVIEW --> DEC["Reviewer decides<br/>decision and override logged"]
    SHIP --> LOG["Trace + eval sample + feedback"]
    DEC --> LOG
```

**Citation enforcement is a verification step rather than a prompt instruction.** Asking the
model to cite its sources produces citations; it does not produce correct ones, and an early version
relied on the prompt before that was clear. The enforcement that works decomposes the generated
answer into atomic claims and checks each against the span it cites. A claim with no supporting span
is removed, or the whole answer is refused when the unsupported claim is load-bearing. It costs an
extra model call per answer, and that cost is approved without argument — it is the difference
between a system clinical staff will use and one they abandon after the second fabricated criterion.

**Refusal has to be a first-class, well-handled outcome.** If the retrieved context does not support
an answer, the system says so and shows what it did find. Reviewers consistently said the same
thing: a confident wrong answer costs them more time than no answer, because they have to disprove
it.

**Clinician-in-the-loop is scoped by risk class, not applied uniformly.** The risk tiering comes
from the Responsible AI framework in [`../01-ResponsibleAI/`](../01-ResponsibleAI/). Informational
retrieval returns directly. Anything that informs a coverage, authorization or care decision goes to
a reviewer with the answer, the citations and the underlying evidence side by side. The reviewer's
decision and any override is logged, and overrides are the single most valuable eval signal the
platform produces — they are expert labels, generated as a by-product of normal work.

---

## Caching, cost control and the evaluation harness

### Caching, by layer

| Layer             | What is cached                                                                                 | Invalidated by                                                  | Why it matters                                                    |
| ----------------- | ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------- | ----------------------------------------------------------------- |
| Embedding         | Embedding per chunk hash                                                                       | Content change, embedding model version change                  | Re-embedding a large corpus is one of the largest avoidable costs |
| Retrieval         | Candidate set per normalized query plus principal set plus filters                             | Index update, ACL refresh                                       | Repeated operational queries are extremely common                 |
| Semantic response | Answer keyed on semantic similarity of query, within the same principal set and corpus version | Corpus version change, ACL change, policy effective-date change | High hit rate on FAQ-shaped traffic in an assistant               |
| Graph traversal   | Resolved subgraph per entity and query pattern                                                 | Graph refresh                                                   | Traversal is expensive and entity-level patterns repeat           |

The one rule no team is allowed to break: **the cache key includes the principal set.** A semantic
cache keyed on query text alone will serve a restricted answer to the next user who asks a similar
question. That is a disclosure incident originating in an optimization, it is an easy mistake to
make, and it was caught in a design review once at the point where it would have gone to production.

Semantic response caching also needs a conservative similarity threshold. "Is procedure X covered
for plan A" and "...for plan B" are textually close and answered differently. The structured filter
set goes in the key rather than relying on the embedding to separate them.

### Cost control

The AI FinOps governance behind this was instituted from this role, with direct ownership of the
budget it protects. **40%** off the AI platform run rate, roughly **$400K a year**, came from these
levers in roughly this order of contribution:

| Lever                           | What it does                                                                                                                                                                                                                           |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Model tiering and routing**   | Most requests do not need the frontier model. Classification, extraction and formatting go to the small tier. Routing by task complexity and risk class was the single biggest saving.                                                 |
| **Token budgeting**             | A per-use-case budget on context and output tokens, enforced at the API, with alerting on burn rate. Context windows get filled to capacity by default; a budget forces retrieval to be selective, which usually improves quality too. |
| **Caching**                     | Embedding, retrieval and semantic response caching, with correct keys.                                                                                                                                                                 |
| **GPU right-sizing**            | Self-hosted inference sized to measured concurrency rather than peak fear, with autoscaling and spot for batch work.                                                                                                                   |
| **Context pruning**             | Returning top-8 reranked instead of top-20 unranked cut tokens per request substantially with no measured quality loss.                                                                                                                |
| **Per-use-case unit economics** | Cost per conversation and cost per resolved task, reported per use case. This changes behaviour: a use case with a visible cost per answer gets optimized by its own owner.                                                            |

Unit-cost reporting deserves emphasis. Aggregate AI spend is a number nobody can act on. Cost per
resolved prior auth review, per assistant conversation, per coded encounter — those are numbers a
product owner can own and improve.

### Evaluation harness, in line and continuous

```mermaid
flowchart LR
    subgraph OFFLINE["Offline - in CI, every change"]
        GOLD["Golden set<br/>curated Q/A with<br/>known correct sources"]
        RET["Retrieval metrics<br/>recall@k, precision@k,<br/>MRR, nDCG"]
        GEN["Generation metrics<br/>groundedness, citation accuracy,<br/>answer correctness, refusal correctness"]
        SAFE["Safety suites<br/>PHI leakage, cross-member leakage,<br/>prompt injection, scope violation,<br/>permission bypass attempts"]
        REG["Regression gate<br/>block the release on<br/>a drop beyond tolerance"]
    end
    subgraph ONLINE["Online - continuous in production"]
        SAMP["Sampled traffic<br/>LLM-judge scoring<br/>+ periodic human review"]
        FB["User feedback<br/>thumbs + corrections"]
        OVER["Reviewer overrides<br/>expert labels, free"]
        DRIFT["Drift monitors<br/>retrieval distribution,<br/>refusal rate, latency,<br/>groundedness trend"]
    end
    GOLD --> RET --> REG
    GOLD --> GEN --> REG
    SAFE --> REG
    SAMP --> SET["Golden set growth"]
    FB --> SET
    OVER --> SET
    DRIFT --> ALERT["Alert + investigate"]
    SET --> GOLD
```

Three decisions made this harness useful rather than decorative. The first version was written
first-hand, as a script, before it was a platform service.

**It runs in CI so it gates the release.** Evals that run and report are ignored — these were, for a
quarter. A retrieval recall drop beyond tolerance now blocks the merge, same as a failing unit test.
A report is advice; a failing build is a decision.

**Retrieval and generation are measured separately.** When answer quality drops, you need to know
whether retrieval stopped finding the right passage or generation stopped using it. A single
end-to-end score tells you something is wrong and nothing about where.

**The golden set grows from production.** A static eval set built at launch stops representing real
traffic within a quarter. Sampled production traffic, user corrections and — most valuably —
reviewer overrides feed back into the labelled set. The **98% quality SLA** on the assistant
platform was sustained by this loop, not by a one-time evaluation.

Safety suites get their own emphasis because they are the ones with asymmetric consequences. Every
release runs adversarial tests for cross-member PHI retrieval, permission bypass via prompt
injection, and scope violation. A permission bypass found in CI is a bug; found in production it is
a breach notification.

---

## Observability

A RAG trace that shows only the prompt and the response is nearly useless for debugging — a lesson
from a first production incident debugged against exactly that. This is the trace schema now
required before a platform goes live:

- The original query, the rewritten or decomposed query, and the detected intent
- The principal set used for the permission filter
- Metadata filters applied, including the effective-date filter
- Candidate chunks from each retriever with scores, pre-fusion and post-fusion
- Post-ACL-filter candidate count, and how many candidates were removed by the filter
- Reranker scores and the final selected set
- Graph traversal path, if used, with hop count
- Assembled context with token count per chunk
- Model tier selected and why
- Groundedness verification result per claim
- Guardrail decisions
- Total tokens, cost, and latency broken down by stage

The ACL-removal count is the one people leave out and the one that explains the most mysterious
quality complaints. It went in after two days spent on a "bad answers" report that turned out to
be a group membership problem. A user reporting bad answers often has a permission problem, not a
retrieval problem, and the trace should make that obvious at a glance.

<!--
> 🖼 **Figure 2 — The retrieval diagnostics panel.** _(image to generate)_
>
> - **Type:** dashboard mock
> - **Shows:** what a usable RAG trace looks like — enough to diagnose a quality complaint in one
>   screen instead of re-running the query by hand.
> - **Contains:** a single-trace detail view, synthetic content only, clearly watermarked
>   _illustrative — synthetic data_. Top bar: trace id, timestamp, use case _Utilization management
>   review_, risk class chip _decision support_, total latency _2.4s_, total cost _$0.031_, outcome
>   chip _answered with 4 citations_. A _Query_ block: original question, rewritten query, detected
>   intent _factual lookup with date constraint_. A _Principal_ block: resolved group and role set,
>   plus a purpose-of-use chip _treatment_. A _Filters_ block listing applied metadata filters, with
>   the effective-date filter highlighted and annotated _resolved to date of service, not today_.
>   The centre is a horizontal stage bar carrying candidate counts: _dense 50 → lexical 50 → fused
>   97 → metadata filter 61 → **ACL filter 38 (removed 23)** → reranked 8_, with the ACL stage
>   emphasised. Beneath it a candidate table of eight rows — document title, section heading path,
>   version and effective date, dense score, lexical score, fused rank, reranker score, selected
>   mark — with two rows from superseded policy versions shown _not selected_. Right sidebar: _model
>   tier — mid, reason: standard synthesis_; a _Groundedness_ list of five claims, four green and
>   one struck through as _unsupported, stripped_; four passing _Guardrails_; and a per-stage token
>   and cost breakdown. A greyed-out _graph traversal — not used_ row.
> - **Style:** clean enterprise observability UI mock, flat design, muted blue and grey tones, one
>   accent colour on the ACL stage and one red accent for the stripped claim, dense but legible at
>   1600px wide, light background, no vendor logos, no real names, no PHI.
> - **File:** `images/retrieval-trace-panel-mock.png`
> - **Size:** 1600×1100
-->

---

## Design decisions and trade-offs

Each row is a call made on this platform, and what was accepted in exchange.

| #   | Decision            | Options considered                                                           | What was chosen and why                                                                                                                                 | What it costs                                                                                        |
| --- | ------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| 1   | Chunking            | Fixed-size, semantic, structure-aware, parent-child                          | **Structure-aware with parent-child and a heading path.** Healthcare policy documents are structured and the structure carries the meaning.             | Layout-aware extraction is real work, and scanned documents need OCR first.                          |
| 2   | Index choice        | Dense only, lexical only, hybrid                                             | **Hybrid with reciprocal rank fusion.** Dense retrieval mishandles codes and identifiers, which are everywhere in this domain.                          | Two indexes to build, keep in sync and operate. Non-negotiable here.                                 |
| 3   | Permission model    | Post-filter results, pre-filter with ACL pushdown                            | **Pre-filter, evaluated per caller at query time.** Post-filtering degrades relevance and leaks through answer shape.                                   | ACL snapshots must be captured at ingest and refreshed often. Adds ingestion complexity.             |
| 4   | Reranker            | Always, never, measured per corpus                                           | **Measured per corpus.** Clear win on near-duplicate policy corpora; not worth it on distinct internal docs.                                            | An extra forward pass per candidate: latency and compute. Justify it with numbers.                   |
| 5   | Graph               | No graph, graph for everything, graph for multi-hop and relationship queries | **Selective.** Prior auth, UM, FWA, risk adjustment and policy lineage. Not for lookup or aggregation.                                                  | Construction, resolution, freshness and schema maintenance. Needs the MPI to exist first.            |
| 6   | Aggregation queries | Answer from retrieved chunks, route to SQL over gold                         | **Route to governed SQL.** Counting from retrieved text is slow and wrong.                                                                              | A query router that can misclassify. Mitigated by making the router's decision visible in the trace. |
| 7   | Citation handling   | Prompt the model to cite, verify claims against spans                        | **Verify.** Prompted citations are frequently wrong, and a wrong citation is worse than none.                                                           | An extra verification call per answer. The highest-value cost in the stack.                          |
| 8   | Model selection     | One frontier model, tiered routing                                           | **Tiered routing by task complexity and risk class.** Most requests do not need the largest model.                                                      | Router maintenance and per-tier eval. This produced the largest share of the 40% cost reduction.     |
| 9   | PHI in the index    | Do not index PHI, index with member-scoped predicates                        | **Index with a hard member-scope predicate.** Member-specific answers need member data; the control is the mandatory predicate.                         | Strict discipline and adversarial testing on cross-member retrieval every release.                   |
| 10  | Semantic cache      | Cache on query text, cache on query plus principal plus filters              | **Query plus principal set plus filter set plus corpus version.** Caching on text alone serves restricted content to the wrong user.                    | Lower hit rate. Correct trade without discussion.                                                    |
| 11  | Human review        | Review everything, review nothing, review by risk class                      | **By risk class, from the Responsible AI tiering.** Reviewing everything removes the benefit; reviewing nothing is not deployable in clinical workflow. | Reviewer capacity planning. Overrides pay it back as eval labels.                                    |
| 12  | Freshness           | Rebuild index nightly, incremental with change detection                     | **Incremental, with ACL refresh on a faster cycle than re-embedding.** Permission staleness is a disclosure risk; content staleness is a quality issue. | Two refresh cadences to operate and monitor.                                                         |

---

## Lessons learned

**Build permission-aware retrieval before the first pilot.** Covered above, and it is still the
thing to change first. The index rebuild was the visible cost; the credibility cost with the
security team was the one that took longer to recover.

**Treat effective-date filtering as a core feature, not metadata.** Near-duplicate policy versions
caused more wrong answers than any model limitation. Date-aware retrieval filtering fixed a class of
problem that no amount of reranking touched.

**Instrument retrieval diagnostics before launch.** The first production incidents were debugged by
re-running queries by hand because the traces only had prompt and response. A day of instrumentation
would have saved a week.

**Capture reviewer overrides from the first day of pilot.** They are the highest-quality eval labels
available and they are generated for free by normal work. Capture was added three months in, losing
three months of expert labels.

---

## Related

- [`healthcare-lakehouse.md`](healthcare-lakehouse.md) — the governed data this platform retrieves
  from
- [`healthcare-interoperability.md`](healthcare-interoperability.md) — canonical clinical and claims
  data, terminology, MPI
- [`agentic-ai-platform.md`](agentic-ai-platform.md) — what changes when retrieval becomes a tool an
  agent calls
- [`../01-ResponsibleAI/`](../01-ResponsibleAI/) — risk tiering, approval gates and monitoring
  obligations
- [`adr-template.md`](adr-template.md) — how these decisions get recorded

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
