# The Pattern Catalog: Eighteen Choices, and When Each One Is Wrong

**Most data and AI architecture arguments are not about which pattern is better. They are about
which problem you actually have. A pattern catalog ends the argument by writing down the fit
criteria and the operational cost before anyone is emotionally invested.**

**Challenge** — Most data and AI architecture arguments are not about which pattern is better but about which problem the team actually has, and the same decisions were being re-argued from first principles in review after review.

**Industry problem** — Every new workstream rediscovers the fit criteria and operational cost of each pattern, so review boards spend their time re-litigating first principles instead of judging fit.

**Approach** — A pattern catalog fixes each pattern's fit criteria, failure modes and operational cost before anyone is invested, with an honest adopt / run / refuse verdict on all eighteen.

**Standard pattern** — A pattern catalog of reference designs, each carrying its fit-criteria-and-failure-modes, so the board argues fit rather than first principles.

**Outcome** — The catalog and its reusable reference designs cut solution design and development cycle time 40% and let the same patterns be reused across a multi-cloud estate (career outcome).

This is not a survey of the market. It is the catalog built, maintained and approved against. Owns
architecture standards, patterns and reference designs as a core stakeholder and approver, and
chairs the design reviews and solution approvals across concurrent workstreams on Azure, AWS and GCP.
Every pattern below is here because it arrived at one of those reviews. Most have run in production
across payer, provider and life sciences estates; several were taken through proof-of-concept and
refused; three were adopted that would not be adopted the same way again. Each entry gives what it
is, the problem it solves, when to pick it, when it is the wrong call, and the operational cost it
carries, because the operational cost is the part that gets left off the slide and shows up in year
two, on the budget.

The catalog exists because the same decisions were being re-argued from first principles in review
after review, and the arguments were not getting better. The result, in practice: the catalog plus
the reusable reference designs behind it cut solution design and development cycle time **40%** and
let the same patterns be reused across a multi-cloud estate instead of being redesigned per platform.

> **Provenance.** These are career outcomes. The patterns and trade-offs here are independent
> reference material built on public documentation and vendor standards. No client systems,
> proprietary code, or PHI.

## The verdict on all eighteen

Read this first. It is the part of a catalog that usually goes unwritten, because saying "refused
this" is harder than saying "it depends."

| Pattern                             | Verdict                               | In one line                                                                                   |
| ----------------------------------- | ------------------------------------- | --------------------------------------------------------------------------------------------- |
| Lakehouse with medallion            | **Adopted as the default**            | The enterprise default for every healthcare data platform designed here                       |
| Data warehouse                      | **Run in production**                 | Still the right answer behind anything that must reconcile exactly                            |
| Data lake                           | **Inherited, then migrated off**      | Called in to clean up several swamps. Never a serving layer                                   |
| Operational data store              | **Approved, scoped**                  | Approved only with a written statement of which store is authoritative                        |
| Semantic and metrics layer          | **Run — and late to it**              | Highest-return governance investment, under-invested in for too long                          |
| Data virtualization                 | **Approved once, regretted**          | Approved as a strategy, it did not survive load. Now a bridge with an exit date only          |
| Data mesh                           | **Adopted, then re-sequenced**        | Right operating model, wrong order. The first attempt ran ahead of domain capacity            |
| Data fabric                         | **Evaluated, refused**                | Took two products through proof-of-concept and refused both. Built the components instead     |
| Zero-copy sharing                   | **Adopted as default**                | Replaced flat-file extracts wherever both sides could honour a share                          |
| Composable vs integrated            | **Integrated, chosen deliberately**   | Delivery capacity was the binding constraint, so integrated was the call                      |
| Streaming-first and CDC             | **Run, scoped**                       | Approved only where the operations were funded, not just the engine                           |
| Retrieval-augmented generation      | **Adopted as default**                | The default pattern for enterprise GenAI, not an advanced one                                 |
| Vector store and hybrid retrieval   | **Changed the call**                  | Started on pure vector. Moved to hybrid after watching exact-code recall fail                 |
| Knowledge graph and GraphRAG        | **Run in production**                 | Earned its place on fraud, waste and abuse, where the signal is relational                    |
| Feature store                       | **Evaluated, deferred**               | Real value, too few consumers at the time. Gold-layer tables with as-of semantics did the job |
| Prompting / retrieval / fine-tuning | **Run — fine-tuning rarely approved** | Almost every fine-tuning request that arrived was a retrieval or eval problem                 |
| Agentic orchestration               | **Run with a human gate**             | Approved for prior authorization. Refused repeatedly on deterministic processes               |
| Model Context Protocol              | **Adopted as the standard**           | Once more than one agent ran on the same internal systems, the N×M sprawl was the problem     |

Three of those verdicts cost something before they became verdicts: the data mesh sequencing, the
fabric evaluations, and the one virtualization approval that should not have been granted. None of
the three was bad technology. All three were the wrong decision about where and when. Each section
below says what it cost.

> **Pattern — pattern catalog / reference designs:** Writing each pattern's fit criteria and an
> explicit adopt/run/refuse verdict down once turns every later review into a fit decision instead
> of a first-principles debate.

<!--
> 🖼 **Figure 1 — The pattern catalog, grouped by layer and colour-coded by verdict.** _(image to
> generate)_
>
> - **Type:** diagram
> - **Shows:** the whole catalog at a glance, so a reader can see which patterns are standing
>   defaults, which are scoped approvals, and which were evaluated and refused.
> - **Contains:** Five labelled horizontal bands, top to bottom — "Storage and serving" (Lakehouse +
>   medallion, Data warehouse, Data lake, Operational data store, Semantic layer, Data
>   virtualization), "Organisation and federation" (Data mesh, Data fabric, Zero-copy sharing,
>   Composable vs integrated), "Movement and integration" (Streaming-first + CDC), "AI and
>   retrieval" (RAG, Hybrid retrieval, GraphRAG, Feature store, Prompting / retrieval / fine-tuning,
>   Agentic orchestration), "Tool integration" (MCP servers). Each pattern is a rounded chip filled
>   by verdict, with a three-to-five word caption under it from the verdict table. Legend top-right:
>   dark green "adopted as default" (Lakehouse + medallion, Zero-copy sharing, RAG, MCP), light
>   green "run in production" (Data warehouse, Operational data store, Semantic layer,
>   Streaming-first, Hybrid retrieval, GraphRAG, Agentic orchestration), amber "scoped or deferred"
>   (Data lake, Composable vs integrated, Feature store, Fine-tuning), red "evaluated and refused"
>   (Data fabric), green fill with a red outline "adopted and regretted" (Data virtualization, Data
>   mesh).
> - **Style:** clean enterprise architecture poster, flat vector, muted blue and grey tones for the
>   band backgrounds with green / amber / red only on the chips, generous white space, legible at
>   1600px wide, light background, no vendor logos.
> - **File:** `images/pattern-catalog-verdicts.png`
> - **Size:** 1600×900

When an image is ready, the spec block above is replaced with:
`<p align="center"><img src="images/pattern-catalog-verdicts.png" alt="The pattern catalog grouped by layer and colour-coded by verdict" width="900"></p>`
-->

## Storage and serving patterns

### Data warehouse

**What it is.** Schema-on-write, modeled, governed relational store. Star or snowflake dimensional
models, conformed dimensions, slowly changing dimensions, curated marts.

**Problem it solves.** Trustworthy, repeatable, auditable numbers. If a HEDIS measure or a CMS Stars
submission has to reconcile to the cent, you want a modeled warehouse behind it.

**Pick it when.** Your questions are known. Your reporting is regulatory or financial. Your
consumers are SQL and BI tools. Latency tolerance is minutes to hours, not seconds.

**Wrong choice when.** You do not know the questions yet, or your inputs are semi-structured HL7v2
messages, FHIR bundles, clinical notes, images or event streams. Forcing those into schema-on-write
means you model before you understand, and a remodel follows. Signing off on that remodel more than
once has shown it is always more expensive than waiting.

**Operational cost.** Modeling effort is the cost, and it is front-loaded. Every new source is a
mapping exercise. Schema change is a change-control event. A data modeler is now funded as a standing
role, because early platforms that treated it as project work saw the models decay the moment the
project closed.

### Data lake

**What it is.** Schema-on-read object storage. Land raw files, apply structure at query time.

**Problem it solves.** Cheap retention of everything, including the things you cannot justify
modeling yet. Decouples ingestion from consumption.

**Pick it when.** You have high-volume, heterogeneous or semi-structured sources, exploratory ML
workloads, or a retention obligation that makes a warehouse uneconomic.

**Wrong choice when.** It is your serving layer for business reporting. A lake with no table format,
no catalog and no contracts is a swamp, and cleaning up several has been a recurring assignment. The
failure mode is not technical — it is that nobody can tell which copy is right.

**Operational cost.** Governance is the cost. Without a catalog, lineage and ownership, discovery
cost grows faster than storage cost. A lake needs more governance investment than a warehouse, not
less — a lesson that would have been worth writing down in 2016.

### Lakehouse with medallion layering

**What it is.** Open table format (Delta, Iceberg or Hudi) over object storage, giving ACID
transactions, schema enforcement, time travel and upserts on lake-priced storage. Organised in
bronze (raw, append-only, source-faithful), silver (cleansed, conformed, deduplicated) and gold
(business-level, modeled, serving) layers.

**Problem it solves.** The warehouse-versus-lake split. One copy of the data serves SQL analytics,
Spark engineering and ML training, with transactional guarantees and governed access.

**Pick it when.** This became the standing default for enterprise healthcare data platforms several
years ago, and nothing since has changed that. Pick it for mixed batch and streaming, mixed SQL
and ML consumers, 10TB and up, a real governance obligation. Pair it with Unity Catalog or an
equivalent, because fine-grained access control and end-to-end lineage over the whole estate is what
turns the pattern into something approvable for PHI.

**Wrong choice when.** Your estate is one transactional source and a few hundred gigabytes. A
managed warehouse is simpler and cheaper, and you will not use the ML path. Also wrong if your team
has no Spark or distributed-systems capability and no appetite to build it.

**Operational cost.** Small-file and compaction management, OPTIMIZE and VACUUM scheduling, liquid
or Z-order clustering decisions, and a real need for cluster or warehouse sizing discipline.
Medallion layering triples the storage footprint by design. That is the right trade, made every
time, but it is priced into the business case now rather than explained at the first invoice review.

> The lakehouse architectures delivered here cut analytics latency from **6 hours to 30 minutes
> across 30TB** of claims and clinical data, on Databricks and Snowflake across AWS and Azure,
> orchestrated with Airflow. The latency win came from a decision, not from hardware: moving the
> silver layer to incremental processing instead of full reloads.

### Operational data store

**What it is.** A near-real-time, lightly modeled, integrated store built for operational lookup and
transactional read, not analytics. Current-state, not history.

**Problem it solves.** An application needs a single consistent view of a member, patient or
provider right now, at single-digit-millisecond latency, and the warehouse is the wrong shape and
the wrong SLA.

**Pick it when.** Operational workflows need it: a care management console, a provider directory
API, eligibility and benefits lookup for a 270/271 exchange, an agent that needs current
authorization status.

**Wrong choice when.** You are using it as a cheap warehouse. An ODS that accumulates history and
grows report consumers becomes a warehouse with none of a warehouse's modeling discipline. This is
one of the most common accidental architectures seen in practice.

**Operational cost.** An ODS adds a second serving tier with its own sync, reconciliation and
failure modes. No ODS gets approved here without a written statement of which store is authoritative
for which question. That one paragraph has settled more reconciliation arguments than any tooling
purchased.

### Semantic layer and metrics layer

**What it is.** A governed, versioned definition of business entities, dimensions and metrics that
sits between physical storage and consumers, and compiles to SQL on request.

**Problem it solves.** The same metric computed four different ways in four tools. Semantic layers
make the definition of "readmission rate" or "member months" a reviewed, version-controlled artifact
instead of a dashboard filter.

**Pick it when.** You have multiple BI tools, or self-service analytics at scale, or metrics with
regulatory definitions. It is also now the cleanest way to give an LLM structured data access —
text-to-SQL against a semantic layer is far more reliable than text-to-SQL against raw tables,
because the join paths and grain are already decided.

**Wrong choice when.** You have one BI tool, one team and fifty metrics. The layer adds a hop and a
build step for no gain.

**Operational cost.** It needs an owner with authority to arbitrate definitions. The technology is
the easy half, and the other half went underestimated for years — treated as a build item rather
than an ownership decision, the semantic layer stalled until an owner was named with the authority
to overrule a business unit. The self-service BI delivered for **2,000+ users at 30-minute latency**
worked because the metric definitions were governed, not because the dashboards were good.

### Data virtualization

**What it is.** A federated query layer that pushes queries down to source systems and joins results
at runtime. No copy.

**Problem it solves.** Access without migration. Useful when a source cannot be replicated for
legal, latency, cost or political reasons.

**Pick it when.** Short-lived integration, a migration bridge, low query volume against systems you
are not allowed to copy, or a genuine data residency constraint. It is approved now only with an
exit date written into the ADR.

**Wrong choice when.** It is your analytics strategy. Approved as one, once. Federated joins
across a mainframe, a warehouse account and a vendor API were slow, and worse, they pushed
unpredictable load onto operational systems that other people were accountable for — which turned an
architecture problem into a cross-team political one. Scheduled replication replaced it before the
next planning cycle closed. Virtualization has never since survived contact with a real analytical
workload at volume.

**Operational cost.** Performance is bounded by the slowest source, which you do not control. That
is the part weighed wrongly here: the SLA sat on one side and the bottleneck on another. Caching
brings back all the consistency problems virtualization was adopted to avoid.

> **Pattern — strangler-fig migration:** Virtualization earns approval only as a bridge with a
> written exit date, replaced wave by wave as scheduled replication takes over — never as the
> destination.

## Organisational and federation patterns

### Data mesh and data-as-a-product

**What it is.** An operating model, not a technology. Four principles: domain ownership of data,
data as a product with a named owner and a published contract, self-serve platform, and federated
computational governance.

**Problem it solves.** The central data team as permanent bottleneck. When every request queues
behind one team, throughput is capped by headcount, and domain knowledge sits in the wrong place.

**Pick it when.** You have genuinely independent domains with their own engineering capacity, a
platform mature enough to be self-serve, and executive backing for the org change. The product
thinking is the valuable part — a named owner, a versioned contract, a published SLA, a lifecycle.

**Wrong choice when.** You do not have domain engineering capacity. This is the usual case, and it
was the case here the first time. A mesh without domain teams is just a central team with new
vocabulary and worse accountability. **Data mesh is the single most over-adopted pattern in
enterprise data right now**, a trend this practice fed for a while. Most organisations that announce
a mesh are describing a central platform with domain-aligned squads, which is a fine architecture and
should be called that.

**What that lesson cost.** The mesh vocabulary went into an estate before the domains had engineers,
producing accountability without capacity: domain owners named on products they could not build or
fix, a governance document nobody enforced, and every escalation landing back on the central platform
team anyway. The cost was not an outage. It was two quarters of planning redone, and ownership
commitments withdrawn in front of the people asked to make them. The sequence changed after that:
platform self-service first, then contracts, then ownership — and the word went unused until the org
change was real.

**Operational cost.** A bottleneck is traded for coordination overhead. Federated governance means
standards must be computational — enforced in the platform, not in a document — or domains diverge
within two quarters. Policy-first enforcement failed here; enforcing it in the platform worked.
Contract testing, interoperability standards and a real data product catalog are not optional extras.

> On the second attempt, the data mesh and data-as-a-product operating model shipped with a data
> products marketplace on Azure across **12 domains**, with the domain ownership, data contracts,
> delivery SLAs and product lifecycle management set up behind it. It worked because the platform
> was made self-serve first and the governance was enforced through Unity Catalog rather than
> through a standards document. Data quality moved **68% to 91%** at a **98% regulatory audit pass
> rate**.

### Data fabric

**What it is.** A metadata-driven integration layer that uses active metadata, knowledge graphs and
automation to discover, connect and govern data across a distributed estate.

**Problem it solves.** On paper, automated integration and governance across heterogeneous sources
without centralising the data.

**Pick it when.** Honestly, rarely as a stated architecture, and it has never been approved here as
one. The useful components are real and were built: an active metadata catalog, automated lineage,
policy-as-code, semantic enrichment. Those pay for themselves. The wrapper does not.

**Wrong choice when.** You are buying "a data fabric." **Data fabric is the most vendor-driven term
in this catalog.** It is an analyst category that every integration vendor now claims to occupy. Two
fabric products went through proof-of-concept here and both were refused, and the deciding question
is now the first one put to every fabric vendor: which of these capabilities come with the product,
and which still have to be built? In both cases the answer was that the product supplied the
connectors while the metadata quality, the ownership model and the policy enforcement had to be built
in-house — which is the whole job.

**What the over-adoption cost.** Less than the mesh mistake, because it was caught in evaluation
rather than in delivery: a quarter of architect time on two proofs-of-concept, and a roadmap
commitment unwound with a sponsor who had already seen the vendor's slide. "What still has to be
built" went into the standard proof-of-concept exit criteria afterwards, so the process asks it
rather than a person.

**Operational cost.** The automation is only as good as the metadata, and the metadata is bad
until someone owns it. Every fabric evaluation run here failed at the metadata quality step, not
the tooling step.

### Lakehouse federation and zero-copy sharing

**What it is.** Query or share data in place, across platforms and accounts, without copying it.
Delta Sharing (an open protocol), Snowflake secure data sharing and the Snowflake Marketplace,
Microsoft Fabric shortcuts and external data sharing, and query federation from a lakehouse into
external catalogs.

**Problem it solves.** Copies. Every copy is a reconciliation problem, a governance surface and a
breach surface. In healthcare, data sharing with payers, providers, HIEs and vendors is constant,
and the default answer has historically been an SFTP extract.

**Pick it when.** Cross-organisation or cross-business-unit sharing where both sides are on a
compatible platform, or where the provider can expose an open protocol. Also when you are mid-
migration and two platforms need to see one dataset. The governed share is the default here and the
SFTP extract the exception that needs justification, because replacing a nightly flat-file extract
with a governed share is the highest-return, lowest-risk modernization available.

**Wrong choice when.** The consumer needs heavy transformation, or the egress and compute cost sits
on the wrong side of the relationship, or the recipient's platform cannot honour your access
policies. Zero-copy does not mean zero-governance: a share still needs row and column policies,
expiry and audit.

**Operational cost.** A governed share takes a hard dependency on a provider's availability and
schema discipline. Shares are required here to be contracted and versioned like an API, because that
is what they are, and because the first unversioned share approved here broke a downstream consumer
on a Monday morning with no deprecation window.

### Composable versus integrated platform

**What it is.** The structural choice. Either assemble best-of-breed components — open table format,
separate catalog, separate engine, separate orchestrator, separate BI — or buy an integrated
platform where storage, catalog, compute, governance and serving ship together.

**Problem it solves.** Composable buys optionality and avoids lock-in at the storage layer.
Integrated buys velocity, one support contract and fewer integration seams.

**Where this stands now, and how the advice changed.** The open table formats have converged more
than the marketing suggests. Iceberg has become the de facto interchange format: Databricks supports
Iceberg reads and writes and exposes Delta tables with Iceberg metadata, Snowflake supports Iceberg
tables with external catalogs, and Fabric virtualizes across formats. Hudi remains technically
capable but has lost new enterprise adoption to the other two. The practical consequence is that
**storage-layer lock-in is largely solved, and the lock-in has moved up the stack to the catalog,
the governance model and the compute engine.** Vendor negotiations here used to turn on file
formats; they now turn on the catalog, because that is where the exit cost actually sits.

**Pick composable when.** You have strong platform engineering, multiple engines you genuinely need,
or a multi-cloud mandate. Open formats plus an open catalog keep your exit cheap.

**Pick integrated when.** Your constraint is delivery speed and engineering capacity, not
flexibility. Most organisations are in this bucket and should admit it. This practice was too, and
said so: integrated where the delivery commitment sat here, with the storage layer kept open so the
choice stayed reversible.

**Operational cost.** Composable costs an integration team, permanently — headcount that has had to
be defended in budget reviews where it looked like overhead. Integrated costs negotiating leverage at
renewal. An exit plan is required with the decision record now, because one renewal here happened
with none.

## Movement and integration patterns

### Streaming-first and event-driven

**What it is.** Events as the integration primitive. A log (Kafka, Event Hubs, Kinesis, Pub/Sub) as
the backbone, change data capture off operational databases (Debezium-style log-based CDC), and
stream processing for enrichment and aggregation.

**Problem it solves.** Batch latency, and the brittleness of point-to-point integration. One
published event stream serves many consumers without the source knowing who they are.

**Pick it when.** You need sub-minute reaction, or you have many consumers of the same change, or
you are decomposing a monolith, or your source is an HL7v2 ADT feed that is already a stream and you
have been batching it for no reason. CDC is also the cleanest way to get off nightly full extracts
without touching application code.

**Wrong choice when.** Your consumers all report daily. Streaming a dataset nobody reads faster than
once a day is cost and complexity with no return. Also wrong when you need multi-table transactional
consistency and your CDC is per-table — you will spend more on reconciliation than you saved on
latency.

**Operational cost.** This is the highest-operational-burden pattern in the catalog, and the one
refused most often on cost rather than on design. Schema registry and compatibility rules, partition
and key design, exactly-once or idempotent consumers, replay and backfill procedures, consumer lag
monitoring, dead-letter handling, and on-call engineers who understand all of it. Streaming is not
approved here unless the operations are funded in the same business case as the engine — a rule that
exists because the engine was once approved here and the on-call came with it.

> The resilient ingestion and transformation pipelines delivered here handle **4M claims records
> daily**, at **99%** pipeline reliability with failed-load incidents down **70%**. The wins came
> from two decisions, code-reviewed on the way in — idempotent ingestion and explicit replay
> design — not from the streaming engine.

## AI and retrieval patterns

### Retrieval-augmented generation

**What it is.** Retrieve relevant context from your own corpus at inference time, put it in the
prompt, and have the model answer from it with citations.

**Problem it solves.** Grounding. The model answers from your policy documents, your clinical
guidelines, your contracts — not from its training data — and you can show where the answer came
from.

**Pick it when.** The knowledge changes, the corpus is large, provenance matters, or the answer must
be traceable to a source document. In regulated healthcare that is almost always, which is why RAG is
the default pattern for enterprise GenAI in this estate rather than an advanced one. A retrieval
change is a data change; a weight change is a new approval. That asymmetry decided it.

**Wrong choice when.** The task is reasoning or formatting rather than recall, the corpus is small
enough to fit in context, or the real problem is that the documents are contradictory. Two RAG
builds here were stopped and sent back to content governance first, because the corpus held two live
versions of the same clinical policy. RAG faithfully retrieves bad documents. It does not fix
content governance.

**Operational cost.** Retrieval quality is the whole system, and it is where the engineering goes:
chunking strategy, embedding model choice and the re-embedding cost when you change it, index
freshness, reranking, and an eval set that catches retrieval regressions before users do. Also the
compliance cost — retrieved context is PHI, so the prompt, the index and the traces are all in
scope.

### Vector store and hybrid retrieval

**What it is.** Dense vector similarity search, usually combined with lexical BM25 search and fused
(reciprocal rank fusion), then reranked with a cross-encoder.

**Problem it solves.** Semantic recall that keyword search misses, without losing the exact-match
precision that keyword search gives you.

**Pick it when.** You are doing RAG at all. The starting point here was pure dense retrieval, and
the call changed: **hybrid beats pure vector in essentially every enterprise healthcare corpus
tested here**, because clinical and administrative text is full of exact tokens that must match
exactly — ICD-10 and CPT codes, NDC numbers, member IDs, policy numbers, measure names. Pure
semantic search will cheerfully return a near-miss code, and a near-miss code in a prior
authorization answer is a wrong answer. BM25 fusion and cross-encoder reranking became the standard
after that, not an optimisation.

**Wrong choice when.** You are standing up a dedicated vector database for 50,000 chunks. Several of
those requests have been refused here. Postgres with pgvector, or the vector index already in the
lakehouse or search service, is enough and is one fewer system to secure, network, audit and get a
BAA for.

**Operational cost.** Index rebuilds on embedding model change, which is a full reprocessing of the
corpus. Metadata filtering that must enforce the same row-level permissions as the warehouse. That
is a hard review item here because it is the control most teams miss, and because access management
on a HIPAA estate sits with this role — it is how a retrieval system quietly leaks records the user
was not entitled to see.

### Knowledge graph and GraphRAG

**What it is.** Model entities and their relationships explicitly, then traverse the graph to
assemble context, either instead of or alongside vector retrieval.

**Problem it solves.** Multi-hop questions and relationship reasoning. "Which providers in this
network treated members with this condition who were later readmitted, and what authorizations were
involved" is a traversal, not a similarity search. Vector retrieval cannot answer it reliably
because the answer is not in any one chunk.

**Pick it when.** The domain is inherently relational and you already have the entity resolution.
Healthcare qualifies: member, provider, claim, encounter, authorization, diagnosis, procedure,
network, contract. Also strong for fraud, waste and abuse, where the signal is in the pattern of
relationships between providers and billing behaviour rather than in any single claim.

**Wrong choice when.** Entity resolution is not solved. A graph over badly resolved providers
produces confidently wrong traversals, which is why provider identity resolution has been sequenced
ahead of a graph build here. Graph is also wrong when the questions are single-hop lookups
answerable with SQL. Do not build a graph to avoid writing a join; that design has been declined
here more than once.

**Operational cost.** Ontology design and ongoing curation, entity resolution and identity
management as a standing capability, and a second query language and skill set in the team. That
skill set had to be hired for rather than retrained into. The ontology is the hard part and it is
never finished.

> The GraphRAG platform directed here, over provider and claims relationships, cut FWA false
> positives **22%** and lifted recoveries to **$4M annually**. Graph was chosen over per-claim
> scoring because the missing signal was the pattern of relationships between providers, which
> per-claim scoring structurally cannot see.

### Feature store

**What it is.** A shared registry of computed features with consistent definitions, point-in-time
correct training retrieval, and a low-latency path for online serving.

**Problem it solves.** Training-serving skew and feature duplication. Five models computing
"member's inpatient admissions in the trailing 12 months" five slightly different ways is both a
quality problem and a waste.

**Pick it when.** You have several models in production sharing features, and real-time inference
that needs features computed from historical data. The point-in-time correctness is the real value —
it is what stops you training on data that did not exist at prediction time, which is the most
common and most embarrassing cause of a model that validates beautifully and fails in production.

**Wrong choice when.** You have three batch models. This is where the call landed here: a feature
store was evaluated, deferred, and well-governed gold-layer tables with explicit as-of semantics used
instead. Feature stores are infrastructure, and infrastructure without enough consumers is just cost
on the budget line. The call would be revisited the moment real-time inference arrives.

**Operational cost.** Two compute paths (offline and online) that must stay consistent, backfill
machinery, and feature freshness monitoring. If online and offline drift apart silently, you have
built a skew generator.

### Prompting versus retrieval versus fine-tuning

**What it is.** Three ways to make a model do your task. Prompting changes instructions. Retrieval
changes the context. Fine-tuning changes the weights.

**How to decide.** This is the order enforced at intake, and the rule is to stop as soon as the
evals pass:

| Need                                                                      | Approach                              | Why                                                                       |
| ------------------------------------------------------------------------- | ------------------------------------- | ------------------------------------------------------------------------- |
| Different output format, tone, or task framing                            | Prompting, then few-shot              | Cheapest, fastest to change, no new artifact to govern                    |
| Model needs facts it does not have, or facts that change                  | Retrieval                             | Updates without retraining, gives citations, auditable                    |
| Model needs a behaviour or style that prompting cannot reach consistently | Fine-tuning                           | Reliable format adherence, shorter prompts, lower per-call cost at volume |
| Model needs specialist vocabulary it genuinely lacks                      | Continued pre-training or fine-tuning | Rare; verify a frontier model actually fails first                        |

**What people get wrong.** Teams reach for fine-tuning to fix a knowledge gap. Fine-tuning teaches
behaviour, not facts, and a fine-tuned model still hallucinates — it just hallucinates in your house
style. Almost every "we need to fine-tune" conversation here turned out to be a retrieval quality
problem or an eval design problem.

**Operational cost of fine-tuning specifically.** A model artifact now owned and governed: a
model card, a bias and fairness evaluation, a retraining trigger, a rollback path, and a migration
plan for when the base model is deprecated. In this estate every fine-tune is a new approval through
the gate built here, run by this role. Retrieval changes are a data change. That asymmetry is why
retrieval is the default here and fine-tuning is rarely approved.

### Agentic orchestration

**What it is.** An LLM that plans, calls tools, observes results and iterates, rather than producing
one response. Single agent with tools, or multiple specialised agents with a supervisor.

**Problem it solves.** Multi-step work where the steps depend on intermediate results and cannot be
hard-coded as a workflow.

**Pick it when.** The path genuinely varies per case and the tools are well-defined and safe. Prior
authorization review is where it was approved here: gather the clinical documentation, check it
against the policy criteria, look up the member's benefit, identify what is missing, and route to a
clinician with a recommendation. The steps differ per request, which is exactly why the earlier
fixed workflow struggled.

**Wrong choice when.** The process is deterministic. If you can draw the flowchart, build the
flowchart — it is cheaper, faster, testable and auditable. **Agentic orchestration is becoming the
third over-adopted pattern on this list**, usually applied to workflows that were already solved. It
has been refused repeatedly here on that basis, and the refusal is almost always unpopular, because
the team has already built something that demos well. Also wrong when the agent has write access to
anything consequential without a human gate; that one is non-negotiable here rather than a
trade-off.

**Operational cost.** Non-determinism is the cost, and it touches everything. Latency and token cost
vary per request, so capacity planning and budgeting get harder. Testing needs trajectory
evaluation, not just output evaluation. Failures are partial. You need per-step tracing, step and
spend limits, idempotent tools, and a clinician or analyst in the loop for anything that affects a
member. In this environment, clinician-in-the-loop review was a design constraint from the start,
not a control added later.

> Delivery of that platform, directed here, moved prior authorization turnaround from **5 days
> to 24 hours across 400K annual requests**. The design decision worth defending hardest is the
> narrowest one: the agent assembles and checks the case, and a clinician still makes the decision.

### Model Context Protocol as a tool-integration standard

**What it is.** An open protocol for exposing tools, resources and prompts to a model host, so that
a capability is implemented once as an MCP server and consumed by any compliant client.

**Problem it solves.** N×M integration sprawl. Without a standard, every agent framework gets its
own bespoke connector to your FHIR server, your claims warehouse and your policy repository, and you
maintain all of them. MCP makes the integration a server you own and govern once.

**Pick it when.** You are building more than one agentic application against the same internal
systems, or you want tool access to be an auditable, independently deployed boundary rather than
code inside each agent. That was the situation here, and it was adopted as the standard: MCP servers
are governed internal products in this estate — versioned, access controlled, logged, and owned by a
named team — not libraries each application vendors in.

**Wrong choice when.** You have one agent and two tools. Direct function calling is less machinery.
Also be deliberate about third-party MCP servers: a connector is a data egress path and a prompt
injection surface, and in a HIPAA estate a third-party server touching PHI is a business associate
needing a BAA. Anthropic's own documentation notes that MCP integrations can involve third-party
data flows outside its BAA coverage, which is exactly the right thing to check before you connect
one.

**Operational cost.** Server lifecycle management, authentication and authorization that maps to the
end user's entitlements rather than a service account's, tool-level audit logging, and a review
process for which servers are allowed in which environments. That allowlist sits with this role and
is treated as a security control, not a convenience list.

## The decision table the board uses

This is the table put on the screen in a design review when a team arrives with a technology
rather than a constraint. Read down the left to find your constraint, not your preferred technology.
Every row is a default that has had to be defended at least once.

> **Pattern — fit-criteria-and-failure-modes:** The table routes from the dominant constraint to a
> default pattern and its anti-pattern, so the decision turns on which problem is in the room rather
> than which technology the team brought.

| If your dominant constraint is...                            | Default pattern                                          | Avoid                             | Why                                                |
| ------------------------------------------------------------ | -------------------------------------------------------- | --------------------------------- | -------------------------------------------------- |
| Regulatory reporting must reconcile exactly                  | Warehouse or lakehouse gold layer with a semantic layer  | Virtualization, raw lake          | Auditability needs a modeled, versioned definition |
| Mixed SQL, Spark and ML consumers on one dataset             | Lakehouse with medallion                                 | Separate lake plus warehouse      | Two copies means two truths                        |
| Central team is the bottleneck and domains have engineers    | Data mesh with computational governance                  | Mesh without domain capacity      | The org change is the pattern                      |
| Central team is the bottleneck and domains have no engineers | Self-serve platform, domain-aligned squads               | Calling it a mesh                 | Vocabulary does not add capacity                   |
| Sub-minute reaction needed by multiple consumers             | Streaming-first with CDC                                 | Faster batch                      | Batch latency has a floor                          |
| Operational lookup at millisecond latency                    | Operational data store                                   | Querying the warehouse            | Wrong SLA, wrong shape                             |
| Cannot copy the source (legal, residency, political)         | Virtualization, as a bridge                              | Virtualization as strategy        | Bounded by your slowest source                     |
| Sharing with an external organisation                        | Zero-copy share (Delta Sharing, secure share, shortcuts) | SFTP extract                      | Governed, revocable, auditable                     |
| The same metric means four things                            | Semantic layer with a named owner                        | More dashboards                   | Definition is an org problem with a technical fix  |
| LLM must answer from your documents with citations           | RAG with hybrid retrieval                                | Fine-tuning                       | Facts change; weights should not                   |
| Questions are multi-hop and relational                       | Knowledge graph or GraphRAG                              | Pure vector retrieval             | The answer is not in one chunk                     |
| Several models share features, real-time inference           | Feature store                                            | Ad hoc feature SQL                | Point-in-time correctness                          |
| Output format is wrong                                       | Prompting, then evals                                    | Fine-tuning                       | Cheapest reversible change first                   |
| Steps depend on intermediate results                         | Agentic orchestration with a human gate                  | Agents on a deterministic process | Non-determinism has a price                        |
| Many agents, same internal systems                           | MCP servers as governed products                         | Per-framework connectors          | N×M sprawl                                         |
| Delivery speed, limited platform engineering                 | Integrated platform                                      | Composable best-of-breed          | Integration is a permanent team                    |
| Multi-cloud mandate, strong platform team                    | Composable on open formats and an open catalog           | Single-vendor everything          | Negotiate about the catalog                        |

## The routing decision tree for a review

This tree answers one recurring question — "where should this workload go?" — without reopening
the catalog each time. Follow it from the top; the first question is about workload, not technology,
on purpose, because that is the substitution that causes the argument.

```mermaid
flowchart TD
    A["What is the primary workload?"] --> B["Analytics and reporting"]
    A --> C["Operational and transactional"]
    A --> D["AI and LLM"]

    B --> B1{"Volume and variety?"}
    B1 -->|"Under ~10TB, mostly relational, known questions"| B2["Managed data warehouse<br/>+ semantic layer"]
    B1 -->|"10TB+, mixed structured and semi-structured,<br/>ML consumers too"| B3["Lakehouse with medallion<br/>+ catalog + lineage"]
    B3 --> B4{"Do domains have their own<br/>engineering capacity?"}
    B4 -->|"Yes, and exec backing for org change"| B5["Data mesh:<br/>domain ownership, contracts, SLAs"]
    B4 -->|"No"| B6["Central self-serve platform,<br/>domain-aligned squads"]
    B3 --> B7{"Consumers outside<br/>your organisation?"}
    B7 -->|"Yes"| B8["Zero-copy share<br/>not an SFTP extract"]

    C --> C1{"Latency requirement?"}
    C1 -->|"Milliseconds, current state only"| C2["Operational data store<br/>+ API layer"]
    C1 -->|"Seconds to a minute,<br/>many consumers of each change"| C3["Streaming-first:<br/>log + CDC + stream processing"]
    C1 -->|"Minutes to hours"| C4["Scheduled batch<br/>into the lakehouse"]
    C --> C5{"Can you copy the source?"}
    C5 -->|"No, and it is temporary"| C6["Virtualization as a bridge<br/>with an exit date"]

    D --> D1{"Does it need your<br/>private knowledge?"}
    D1 -->|"No, it is a reasoning or<br/>formatting task"| D2["Prompting + evals"]
    D1 -->|"Yes"| D3{"Are the questions<br/>multi-hop and relational?"}
    D3 -->|"No"| D4["RAG with hybrid retrieval<br/>+ reranking"]
    D3 -->|"Yes"| D5["Knowledge graph / GraphRAG,<br/>once entity resolution is solved"]
    D4 --> D6{"Still failing evals on<br/>format or behaviour?"}
    D6 -->|"Yes, and retrieval is good"| D7["Fine-tune<br/>new model artifact to govern"]
    D6 -->|"No"| D8["Ship it"]
    D --> D9{"Does the path vary<br/>per case?"}
    D9 -->|"Yes, and tools are safe"| D10["Agentic orchestration<br/>+ human in the loop"]
    D9 -->|"No, you can draw the flowchart"| D11["Build the workflow"]
    D10 --> D12{"More than one agent<br/>on the same systems?"}
    D12 -->|"Yes"| D13["MCP servers as<br/>governed internal products"]

    classDef standing fill:#1b5e20,color:#ffffff,stroke:#0f3d14
    classDef scoped fill:#1e3a5f,color:#ffffff,stroke:#122540
    classDef conditional fill:#7c2d12,color:#ffffff,stroke:#5a1f0c
    class B3,B5,B8,C2,C3,D4,D5,D10,D13 standing
    class B2,B6,C4,D2,D8,D11 scoped
    class C6,D7 conditional
```

Green is a standing default in the catalog. Blue is the right answer in a narrower case. Brown is
approved only with a condition attached — virtualization needs an exit date in the ADR, a fine-tune
needs a model card, a fairness evaluation and a deprecation plan before it ships.

## What is over-adopted, and what is under-adopted

Being honest about this is most of the value of a catalog, and two of these cost something before
the honesty arrived.

```mermaid
quadrantChart
    title Attention a pattern gets, against the return it delivered
    x-axis Little attention --> Lots of attention
    y-axis Low return --> High return
    quadrant-1 Earns the attention
    quadrant-2 Do this instead
    quadrant-3 Leave it
    quadrant-4 Over-adopted
    "Data contracts": [0.15, 0.95]
    "Semantic layer": [0.30, 0.90]
    "Zero-copy sharing": [0.25, 0.86]
    "Hybrid retrieval": [0.35, 0.80]
    "Written exit plans": [0.10, 0.78]
    "Lakehouse + medallion": [0.80, 0.92]
    "RAG": [0.90, 0.85]
    "Data mesh": [0.92, 0.55]
    "Agentic orchestration": [0.95, 0.45]
    "Fine-tuning": [0.78, 0.30]
    "Dedicated vector DB": [0.68, 0.25]
    "Data fabric": [0.85, 0.12]
```

**Over-adopted.**

1. **Data fabric.** An analyst category, not an architecture. Evaluated twice and refused twice
   here. The underlying capabilities — active metadata, automated lineage, policy-as-code — are
   real and were built. The product on sale is a subset of them.
2. **Data mesh.** A genuinely good operating model applied to organisations that do not have the
   prerequisite domain engineering capacity. That happened here, and it cost a full replan and a set
   of ownership commitments that had to be withdrawn. Most declared meshes are centralised platforms
   with domain-aligned teams. That is a perfectly good architecture. Name it accurately and the
   expectations set are ones that can actually be met — the practice now does.
3. **Agentic orchestration.** Being applied to deterministic processes because the technology is
   interesting. These get refused here, and the room is lost in the moment. If you can draw the
   flowchart, build the flowchart.
4. **Dedicated vector databases.** Added as a new system, with its own BAA, network path and
   operational burden, for corpora that the vector index in the existing platform would handle. The
   BAA lands on this role, which is why the question gets asked early.
5. **Fine-tuning.** Reached for when the actual problem is retrieval quality or eval design. Almost
   every request received here was one of those two.

**Under-adopted.**

1. **Semantic and metrics layers.** The highest-return governance investment available, and the one
   slowest to land here, because it needs an owner with authority rather than a budget line, and a
   budget line kept being tried instead.
2. **Zero-copy sharing.** There are still nightly flat-file extracts moving PHI between
   organisations that a governed share would replace in a sprint, with better audit and
   revocability. The share is the default here and the extract the exception.
3. **Hybrid retrieval.** Teams ship pure vector search and then spend months debugging recall
   problems that BM25 fusion and reranking would have prevented. This practice was one of those
   teams first.
4. **Data contracts.** Cheap, unglamorous, and the thing that most reliably stops silent breakage.
   Contracts plus delivery SLAs went in before domain ownership on the second mesh attempt, and that
   ordering is what made the ownership stick.
5. **Written exit plans.** One is required with every platform decision record now — the cost of
   reversing it, written while negotiating leverage still holds rather than at renewal.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
