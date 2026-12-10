# RAG or GraphRAG, and When to Use Neither

**Most teams reach for a knowledge graph too early. The honest default is hybrid retrieval over
well-chunked documents, and the honest second option is SQL over a governed semantic layer. A graph
earns its cost when the question is genuinely multi-hop and the relationships are the answer.**

**Challenge** — Teams ask for GraphRAG by default, when better chunking and a BM25 index would
answer the same questions in a fraction of the time and cost.

**Industry problem** — Retrieval architecture selection: choosing among SQL over a semantic layer,
vector RAG, hybrid retrieval, and GraphRAG for enterprise question answering.

**Approach** — Five ordered questions that make the graph justify itself last, with hybrid retrieval
and a governed semantic layer as the honest defaults.

**Standard pattern** — Hybrid retrieval (vector + BM25), GraphRAG, and text-to-SQL over a governed
semantic layer, routed by question type.

**Outcome** — Decision guide drawn from production sign-offs across a payer AI portfolio (reference
design).

This conversation comes up dozens of times, in design reviews and in pre-sales rooms, and it usually
starts the same way: "we think we need GraphRAG". Sometimes that is right. In healthcare it is right
more often than in other industries, because provider networks, code hierarchies and care pathways
are real graphs that matter. But a six-month graph build has, too many times, solved a problem that
better chunking and a BM25 index would have solved in three weeks — often enough that the same five
questions now come before anyone draws an ontology.

The questions come from getting this wrong firsthand. Early in this portfolio, a graph build was
approved before anyone had tested whether hybrid retrieval over better-chunked documents would
answer the same questions. It took months. The questions users actually asked turned out to be one
or two hops, and when the project closed nobody owned the ontology. The hybrid version shipped in
the end and the graph stayed alive as maintenance, which is the worst of both outcomes. That is the
cost this page exists to save a reader, and it is why the questions below make the graph justify
itself last.

> **Provenance.** This is a consultative guide drawn from production decisions across a payer AI
> portfolio. Clients are anonymous by design. The cost and latency figures in the comparison table
> are **illustrative relative magnitudes** for planning conversations, not measured benchmarks.

This is the guide built out of those reviews and still in use. The chair of the design-review and
solution-approval path for a multi-cloud data and AI estate sees this choice several times a year
across payer and provider programmes, and what follows is what has actually been signed off and what
has been refused.

## Five questions before you pick

These are the questions to ask, in this order, and the order matters more than the questions.

**1. Is the answer in one document, or does it require joining several?** If a competent human would
answer by finding the right page, you need good retrieval, not a graph. If they would answer by
tracing from this member to that encounter to this provider to that network contract, you have a
traversal problem.

**2. Are the entities and relationships already modelled somewhere governed?** If claims, members,
providers and encounters are conformed in a lakehouse with a semantic layer on top, the relational
model already is your graph for one or two hops. Build a separate graph only when traversal depth or
shape makes SQL genuinely unworkable, not because "graph" sounds more capable.

**3. Is the question aggregate or specific?** "How many members with CKD stage 4 saw a nephrologist
in the last six months" is a SQL question. Routing it through a retriever is slower, costlier and
wrong more often. Retrieval answers questions about text. SQL answers questions about counts.

**4. Does the corpus have strong lexical anchors?** Policy numbers, ICD-10 codes, CPT codes, form
numbers, measure identifiers. If yes, BM25 will beat pure dense retrieval on a meaningful slice of
queries, and hybrid will beat both. This is the single highest-return, lowest-effort retrieval
improvement available, and it is skipped constantly.

**5. Can you afford the maintenance?** A graph is not a build, it is an ongoing obligation. Entity
resolution drifts, the ontology needs governance, extraction pipelines need monitoring, and somebody
owns all of it next year. If no team will own it, do not build it.

## The decision

```mermaid
flowchart TD
    Q[The question your users actually ask] --> A{Is it aggregate, numeric,<br/>or a filtered count?}
    A -->|yes| SQL[SQL over a governed semantic layer<br/>text-to-SQL, not retrieval]
    A -->|no| B{Is the evidence in<br/>unstructured text?}
    B -->|no| SQL
    B -->|yes| C{Answerable from one<br/>document or passage?}
    C -->|yes| D{Strong lexical anchors: codes, policy numbers, IDs?}
    D -->|yes| HY[Hybrid retrieval<br/>BM25 plus dense plus rerank]
    D -->|no| VEC[Dense vector retrieval plus rerank]
    C -->|no| E{How many hops to<br/>assemble the answer?}
    E -->|one or two, over governed tables| JOIN[Structured join plus<br/>retrieval on the resulting document set]
    E -->|three or more, or variable depth| F{Are the relationships<br/>themselves the answer?}
    F -->|no| MULTI[Multi-step retrieval<br/>query decomposition and iterative search]
    F -->|yes| G{Will a team own<br/>the ontology and<br/>entity resolution?}
    G -->|no| MULTI
    G -->|yes| GR[GraphRAG<br/>traversal plus retrieval on<br/>the retrieved subgraph]

    classDef rec fill:#1f4e79,stroke:#0d2a44,color:#ffffff
    class HY,SQL rec
```

The two blue boxes are where most production value lives. That is not a criticism of graphs. It is
an observation about the distribution of real questions.

## When plain vector RAG is enough

Single-document question answering over a maintained corpus with paraphrase-heavy queries. Internal
policy and HR questions. Onboarding. Runbook lookup. A good chunking strategy, decent embeddings and
a reranker will get you a long way, and the effort is better spent on corpus curation than on
retrieval sophistication.

Where it fails, predictably:

- Exact identifier lookup. Ask for policy MP-0423 and dense retrieval returns five policies that are
  semantically about the same clinical topic and not the one you named.
- Negation and exclusion. "Which members are not eligible" and "coverage excludes" are
  embedding-hostile. The vectors for the inclusion and exclusion criteria of the same policy are
  close together.
- Anything needing enumeration or completeness. "List all criteria" is not a top-k problem. If the
  policy has eleven criteria and k is eight, you have a silent omission, which is the most dangerous
  failure mode in clinical work.

## When you need hybrid and BM25

Almost always, in healthcare. The corpus is full of identifiers that must match exactly: ICD-10-CM
and CPT codes, HCPCS codes, policy numbers, LOINC codes, HEDIS measure abbreviations, form numbers,
NDC codes. BM25 nails those and dense retrieval blurs them.

Hybrid is not sophisticated. It is BM25 plus dense, fused, then reranked. On the
[prior authorization](prior-authorization.md) corpus this moved retrieval quality more than any
embedding model change the team tested, because a criteria lookup is half lexical and half semantic.
If there is one thing to do to a healthcare RAG system, do this.

> **Pattern — Hybrid retrieval (vector + BM25):** Fuse BM25 for exact identifiers — codes, policy
> numbers — with dense vectors for paraphrase, then rerank; the incremental cost over pure vector is
> near noise and the quality gain on a code-heavy corpus is large.

Two companions that matter as much as the retrieval method:

- **Chunk on semantic boundaries, not token windows.** Policy criteria, measure specifications and
  coverage determinations have structure. Splitting criterion 3 across two chunks produces exactly
  the failure that implies. Structure-aware chunking was worth more than any model upgrade.
- **Pin the version.** Policy, HEDIS measure year, HCC model version. Version is part of the
  retrieval key. Retrieving the current policy to reason about a March case is a correctness bug
  that looks like a model quality problem.

## When a knowledge graph earns its cost

A graph is worth it when the relationships carry the meaning, traversal depth is three or more or
variable, and the questions are about structure rather than content. In healthcare these conditions
genuinely occur, which is why GraphRAG is less easily dismissed here than elsewhere.

**Provider networks.** Network adequacy, referral patterns, affiliation hierarchies, group-to-TIN-
to-NPI structures, which specialists are reachable within a given distance for a given product. The
question "find a closed referral loop among providers sharing a billing identity" has no good SQL
form and a trivial graph form. This is the clearest win in the portfolio and it is why
[fraud, waste and abuse](fraud-waste-abuse.md) uses graph features.

**Code hierarchies and roll-ups.** ICD-10-CM chapter and category structure, SNOMED CT's poly-
hierarchy with its is-a relationships, CPT groupings, HCC hierarchies with their trumping rules,
HEDIS value set membership. These are graphs by definition. SNOMED in particular is miserable to
traverse in SQL, because a concept can have multiple parents and the depth varies. "Find all
descendants of this concept" is one line of traversal and a recursive CTE nightmare.

**Care pathways and longitudinal journeys.** Claim to encounter to member to provider to episode,
with temporal ordering. Episode grouping, readmission chains, condition progression. Two hops is a
join. Five hops with variable shape and temporal constraints is a traversal.

**Multi-hop policy references.** Medical policy that cites another policy, which cites a coverage
determination, which references a value set, which is defined in a code list. Resolving the full
criteria set for one request can require following three or four references. Flat retrieval gets the
first document and misses the chain, and it misses it silently. This is where
[prior authorization](prior-authorization.md) pushed hardest toward a graph. Modelling the policy
reference structure as a graph while keeping the document retrieval hybrid is the split worth
recommending to most teams.

**Entity resolution across source systems.** Twenty-two source systems, the same provider
represented six ways. The resolution itself is a graph problem, and once the identity graph exists
it may as well be used for retrieval.

The pattern that worked repeatedly: **use the graph for traversal and scoping, use document
retrieval for content.** Traverse to find the relevant subgraph, pull the documents attached to
those nodes, then run hybrid retrieval inside that scoped set. Trying to make a graph hold the text
and answer content questions is where GraphRAG projects get expensive and disappointing.

> **Pattern — GraphRAG:** Traverse the graph to scope the relevant subgraph, then run document
> retrieval on the nodes it returns — the graph carries structure, the retriever carries content.

## When to skip retrieval entirely

The most common architectural mistake is routing a structured question through a retriever.

If the question is "how many", "what is the average", "which members", "trend over time", "by
region" — that is SQL. Put a governed semantic layer in front of the lakehouse with defined metrics,
conformed dimensions and enforced access control, and let the model generate SQL against that
semantic layer rather than against raw tables. You get:

- **Correct numbers.** Deterministic, reproducible, auditable. The same question asked twice gives
  the same answer, which retrieval cannot promise.
- **Governed definitions.** "Active member" means one thing. The metric definition lives in the
  semantic layer, not in a prompt, and it is the same definition the BI dashboards use.
- **Access control that already exists.** Unity Catalog row and column policies apply. You are not
  reimplementing authorization in a retrieval layer.
- **Far lower cost.** One SQL generation call and a query, against an embedding pipeline, a vector
  store and a long-context synthesis call.

Text-to-SQL against raw tables is a different and much worse thing. Hundreds of tables, cryptic
column names, no metric definitions, and a model guessing at join keys. The semantic layer is what
makes this approach work, and building it is data modelling, not AI work. That is usually the real
finding: the team asking for GraphRAG needs a semantic layer.

A lot of production systems route. Classify the question first, send aggregates to SQL, send
document questions to hybrid retrieval, send structural questions to the graph. One front door,
three engines. That is the architecture to default to for an enterprise payer assistant.

> **Pattern — Text-to-SQL over a governed semantic layer:** Send aggregate and filtered-count
> questions to SQL against defined metrics and conformed dimensions, not a retriever, for exact,
> reproducible, access-controlled answers.

```mermaid
flowchart LR
    U[User question] --> CLS[Question classifier<br/>one front door]
    CLS -->|aggregate, numeric,<br/>filtered count| SQL[SQL over a governed<br/>semantic layer]
    CLS -->|document or<br/>passage question| HY[Hybrid retrieval<br/>BM25 plus dense plus rerank]
    CLS -->|structural, multi-hop,<br/>relationships are the answer| GR[Graph traversal<br/>to scope the subgraph]
    GR --> HY
    SQL --> ANS[Answer with citations,<br/>or the SQL as the explanation]
    HY --> ANS

    classDef rec fill:#1f4e79,stroke:#0d2a44,color:#ffffff
    class SQL,HY rec
```

Note the one edge that matters: the graph feeds the retriever, it does not replace it. Traverse to
scope, then retrieve for content.

## Cost, latency and effort comparison

**These are illustrative relative magnitudes for planning conversations, not measured benchmarks.**
Index your own corpus and measure. The ratios are the takeaway, not the absolute values.

| Dimension                    | SQL over semantic layer                                                      | Vector RAG                                          | Hybrid RAG                                              | GraphRAG                                                                                                     |
| ---------------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Build effort                 | Medium, mostly data modelling                                                | Low                                                 | Low to medium                                           | High                                                                                                         |
| Time to first useful version | Weeks, if the semantic layer exists                                          | Days                                                | 1 to 2 weeks                                            | Months                                                                                                       |
| Query latency                | Lowest. One generation call plus query execution                             | Low. One retrieval plus one generation              | Low. Two retrievals fused plus rerank adds modestly     | Highest. Traversal plus retrieval plus synthesis, often multi-call                                           |
| Relative cost per query      | Lowest, roughly 1x                                                           | Low, roughly 2 to 3x                                | Low to medium, roughly 3 to 4x                          | Medium to high, roughly 8 to 20x depending on traversal depth and multi-step reasoning                       |
| Ongoing maintenance          | Semantic layer and metric governance                                         | Index refresh, embedding model migration            | Same plus two retrieval paths to tune                   | Ontology governance, entity resolution drift, extraction monitoring, graph refresh                           |
| Numeric accuracy             | Exact                                                                        | Poor. Do not use for counts                         | Poor. Do not use for counts                             | Poor for aggregates, good for structure                                                                      |
| Explainability               | High. The SQL is the explanation                                             | Medium. Citations to passages                       | Medium to high                                          | High, if you surface the traversal path                                                                      |
| Fails at                     | Anything in unstructured text                                                | Exact identifiers, negation, enumeration, multi-hop | Deep multi-hop, relationship questions                  | Cost, build time, and anything a join would have answered                                                    |
| Best healthcare fit          | Quality rates, utilization analytics, population counts, financial reporting | Single-document policy and knowledge lookup         | Medical policy, coverage criteria, clinical document QA | Provider networks, referral patterns, SNOMED and HCC hierarchies, episode traversal, policy reference chains |

Two observations about this table from real projects. GraphRAG's cost is dominated by multi-step
reasoning calls, not by the traversal, so the variance is enormous and a 20x figure is reachable
without trying. And hybrid's incremental cost over pure vector is close to noise while its quality
gain on a code-heavy corpus is large, which makes it the easiest decision on the page.

## How to sequence a payer AI platform

Opinionated, and this is the order actually used.

1. **Governed semantic layer first.** It serves BI, analytics and AI. It is the highest-reuse
   investment available and it is the thing that makes every later AI use case cheaper. It is also
   not an AI project, which is why it gets underfunded.
2. **Hybrid document retrieval second.** BM25 plus dense plus rerank, structure-aware chunking,
   version pinning, ACL-aware filtering from day one. This covers most document use cases.
3. **A query router third.** Classify and dispatch. Cheap to build once the first two exist, and it
   stops users having to know which system to ask.
4. **A graph only when a named use case justifies it**, with a named owner for the ontology. Here
   that was provider network analysis and FWA, where the relational questions were the whole point.
   Not before, and not speculatively.

The failure mode to warn against most strongly: building the graph first because it is the most
interesting problem. It is the most interesting problem. It is rarely the most valuable one, and a
graph with no owner is a liability to maintain for years. That lesson came from approving one.

## Related

- [Prior authorization](prior-authorization.md) — hybrid retrieval over policy, with a graph for
  policy reference chains.
- [Fraud, waste and abuse](fraud-waste-abuse.md) — where graph features genuinely earned their cost.
- [Enterprise AI assistants](enterprise-ai-assistants.md) — hybrid retrieval, no graph, ACL
  enforcement as the hard part.
- [Lessons learned across the GenAI portfolio](lessons-learned.md).

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
