# Architecture Decision Records: The Decision Is the Deliverable

**A diagram shows what you built. An ADR shows why, what you rejected, and what it will cost you
later. Six months on, the second one is the document people actually need.**

The failure I set out to fix was repetition in my own review board. The same questions came back
every quarter — canonical model or FHIR-native, one catalog or per-engine permissions, Terraform or
Bicep — and each time the discussion started from zero, because the previous answer lived in
somebody's memory and a slide deck. Often that somebody was me, which is not a governance model.
Worse, when a decision turned out to be wrong, nobody could tell whether it was wrong from the start
or whether the conditions had changed.

ADRs fix that cheaply. One page per decision, written at the time, with the options that were
genuinely considered and the consequences accepted. They are the cheapest architecture artifact per
unit of value I know of, and they are the one most often skipped because writing down a rejected
option feels like admitting uncertainty. It is the opposite: a decision with no recorded
alternatives reads like a preference, and a preference does not survive its author leaving.

> **Provenance.** These are career outcomes. Everything runnable in this repository is an
> independent reference implementation on synthetic data and public standards, with no client
> systems, proprietary code, or PHI.

I standardised this template and I use it every week. I introduced ADRs on a program where the same
five questions kept coming back to my review board, wrote the format, attached the pre-read rule to
it, and then enforced that rule until it stuck. The template below is yours to take. The two worked
examples after it are not illustrations — they are decisions I made, written up the way I wrote them
at the time, with the consequences that actually followed. Both are still the enterprise standards I
govern to.

---

## How ADRs are used in design review

```mermaid
flowchart TD
    INTAKE["Solution intake<br/>business need + constraints"] --> SHAPE["Architect drafts the approach"]
    SHAPE --> IDENT{"Decision that is<br/>costly to reverse,<br/>crosses a boundary,<br/>or sets a precedent?"}
    IDENT -->|no| BUILD["Build. No ADR needed."]
    IDENT -->|yes| DRAFT["Draft ADR<br/>status: Proposed<br/>options + consequences"]
    DRAFT --> PRE["Pre-read circulated<br/>48 hours before review"]
    PRE --> DR["Design review<br/>discuss the options,<br/>not the slides"]
    DR -->|"accepted"| ACC["Status: Accepted<br/>merged to the decision log"]
    DR -->|"needs work"| REV["Status: Proposed<br/>specific questions to answer"]
    DR -->|"rejected"| REJ["Status: Rejected<br/>kept in the log with the reason"]
    REV --> DR
    ACC --> SAB{"Cost, risk or<br/>enterprise-wide impact<br/>above threshold?"}
    SAB -->|yes| BOARD["Solution approval board<br/>funding and risk sign-off"]
    SAB -->|no| BUILD2["Build against the ADR"]
    BOARD --> BUILD2
    BUILD2 --> LATER{"Conditions change,<br/>or the decision<br/>proves wrong?"}
    LATER -->|yes| SUPER["New ADR.<br/>Old one: Superseded by X.<br/>Never edited, never deleted."]
```

**I made the ADR the pre-read, and that is the change that made my design reviews useful.** Before,
reviews opened with twenty minutes of context-setting and ended with the architect's recommendation
being accepted because nobody had time to form a view — including me, and I was chairing. Now the
ADR circulates 48 hours ahead with the options already laid out, and the hour goes on the actual
trade-off. A review without a pre-read ADR gets rescheduled. That sounds harsh, I had to do it to a
few people early on, and it became normal within a month.

**Not every decision needs one.** The test I use: is this costly to reverse, does it cross a team or
system boundary, or does it set a precedent others will follow? If none of those, build it and move
on. I over-corrected at first and asked for too many, and ADR inflation kills the practice faster
than ADR absence — a log of two hundred records with no hierarchy is a log nobody reads, mine
included.

**An ADR is immutable once accepted, and I will revert an edit to one.** You do not edit an accepted
ADR to reflect a new decision; you write a new one and mark the old one superseded. The history of
how thinking changed is as valuable as the current state, especially when the conditions that
justified the original choice come back — which they do, usually with a new sponsor.

**The decision log is indexed and searchable.** One table of all ADRs with status, date, domain and
one-line summary. When a new program asks me "why do we use one catalog across clouds", I send a
link rather than booking a meeting. That exchange is most of what the practice bought me.

### Status lifecycle

```mermaid
stateDiagram-v2
    [*] --> Proposed: drafted and circulated as the pre-read
    Proposed --> Proposed: needs work, specific questions to answer
    Proposed --> Accepted: design review decides, build to this
    Proposed --> Rejected: considered and declined, kept in the log
    Accepted --> Deprecated: in force for existing systems, not for new work
    Accepted --> Superseded: a new ADR replaces it
    Deprecated --> Superseded: the replacement lands
    Superseded --> [*]
    Rejected --> Proposed: conditions changed, reopened as a new draft
    note right of Superseded
        The original text is never
        edited and never deleted.
        How the thinking changed
        is the valuable part.
    end note
```

| Status                    | Meaning                                                                                                |
| ------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Proposed**              | Drafted, circulated, not yet decided.                                                                  |
| **Accepted**              | Decided. Build to this.                                                                                |
| **Rejected**              | Considered and declined. Kept in the log — rejected options are the most reused content.               |
| **Superseded by ADR-NNN** | Replaced. The original text stays untouched.                                                           |
| **Deprecated**            | Still in force for existing systems, not for new work. The usual state of a decision being phased out. |

The self-loop on **Proposed** is the state teams skip. An ADR that comes back to review with three
specific questions answered is the practice working; an ADR that goes from draft to accepted in one
sitting usually means nobody read the pre-read.

---

## The template

This is the format I standardised. Take it as it is. The only fields I added beyond the common ADR
shape are **Consulted** — including the people who disagreed, because an options section written
without them is a monologue — and **Revisit when**, which is the field I argue hardest for.

> 🖼 **Figure 1 — Anatomy of a one-page ADR.** _(image to generate)_
>
> - **Type:** illustration
> - **Shows:** which part of an ADR does the work, and which parts are the ones people skip — so the
>   template reads as a set of obligations rather than a form to fill in.
> - **Contains:** one page, sections laid out in order down it as labelled blocks, with annotation
>   callouts pointing in from the margins. Blocks: _Title stated as a decision_, _Metadata table_
>   (status, date, decision makers, consulted, domain, scope, supersedes), _Context_, _Decision
>   drivers_, _Options considered_ (three or four stacked sub-blocks, each split Pros / Cons),
>   _Decision_, _Consequences_ (Positive / Negative / Neutral), _Compliance and risk notes_,
>   _Revisit when_, _Related_. Margin callouts, each tied to one block: on _Consulted_ — "name the
>   people who disagreed; without them this reads as a preference"; on _Context_ — "if the driver is
>   a contract clause or an acquisition, say so; usually the most important line"; on _Options
>   considered_ — "include the option you were expected to pick and did not"; on _Negative
>   consequences_ — "an ADR with none has not been thought through"; on _Revisit when_ — "most often
>   left out, most useful". One callout on the whole page: "circulates 48 hours before review; no
>   pre-read, no slot". Two side chips: _two to four hours to write_, _immutable once accepted_.
> - **Style:** clean annotated document illustration, flat vector, muted blue and grey tones with
>   one accent colour used only for the three callouts on Consulted, Negative consequences and
>   Revisit when; placeholder lorem-style body text so no real content is legible; legible at 1600px
>   wide, light background, no vendor logos, no real names.
> - **File:** `images/adr-anatomy.png`
> - **Size:** 1600×1100

```markdown
# ADR-NNN: <decision stated as a decision, not a topic>

|                     |                                                                                |
| ------------------- | ------------------------------------------------------------------------------ |
| **Status**          | Proposed / Accepted / Rejected / Superseded by ADR-NNN / Deprecated            |
| **Date**            | YYYY-MM-DD                                                                     |
| **Decision makers** | Roles, and who approved                                                        |
| **Consulted**       | Who was asked, including the people who disagreed                              |
| **Domain**          | Data platform / Cloud foundation / Interoperability / AI platform / Governance |
| **Scope**           | Enterprise standard / Program / Single system                                  |
| **Supersedes**      | ADR-NNN, if applicable                                                         |

## Context

What forced this decision now. The constraints that are real: regulatory, contractual, budget, team
capability, existing estate, timeline. Be specific about what is fixed and what is negotiable. If
the decision is driven by something non-technical — a contract clause, an acquisition, a client
mandate — say so plainly. That is usually the most important line in the ADR.

## Decision drivers

The criteria the options are judged against, ordered by weight. Anyone reading later should be able
to tell whether the drivers still hold.

## Options considered

### Option A: <name>

What it is, in two or three sentences. **Pros.** Specific, not generic. **Cons.** Specific,
including what it costs to operate, not just to build.

### Option B: <name>

As above.

### Option C: <name>

As above. Include the option you were expected to pick and did not — and why.

## Decision

The option chosen, stated plainly, and the reasoning against the decision drivers. One paragraph. If
it was close, say it was close and say what would have tipped it.

## Consequences

**Positive.** What this enables. **Negative.** What it costs, what it makes harder, what risk is now
accepted. An ADR with no negative consequences has not been thought through. **Neutral.** What
changes without being better or worse — new skills needed, new operational surface, new vendor
relationship.

## Compliance and risk notes

Where relevant: HIPAA, data residency, contractual isolation, auditability, PHI handling.

## Revisit when

The conditions that would make this decision worth reopening. This is the field most often left out
and the most useful one — it turns a decision into something reviewable instead of permanent by
default.

## Related

Other ADRs, reference architectures, and the design review this came from.
```

---

## Worked example: ADR-014

This is my decision, anonymised and otherwise unchanged. I wrote it, I took it to design review, and
I took it to the solution approval board because it was an enterprise standard. It is the one I have
had to defend most often since.

# ADR-014: Unity Catalog as the single governance plane across clouds

|                     |                                                                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Status**          | Accepted                                                                                                                              |
| **Date**            | Illustrative                                                                                                                          |
| **Decision makers** | Enterprise data architecture, with security architecture and the data governance office                                               |
| **Consulted**       | Cloud platform engineering, domain data leads for 12 domains, compliance, the two client security teams with contractual audit rights |
| **Domain**          | Data platform / Governance                                                                                                            |
| **Scope**           | Enterprise standard                                                                                                                   |

## Context

The estate spans Azure and AWS, with a payer modernization program running on GCP. Data lands in
ADLS Gen2 and S3, is transformed on Databricks, and is consumed from Power BI, Snowflake and Python
notebooks, plus a growing set of AI workloads.

Before this decision, access control was implemented per engine — and I had let that happen, one
program at a time. Storage-level IAM on the object stores, Databricks table ACLs in the legacy
workspace model, separate Snowflake RBAC, and Power BI row-level security defined in each dataset.
Four permission models with no common identity mapping beyond the enterprise identity provider
groups.

Three forcing factors arrived together. A client contract gave an external security team audit
rights over access to their data, and I could not produce a single coherent answer to "who can read
this table" — I spent a week assembling one by hand and it was still not defensible. The data mesh
program I was running needed domains to grant access to their own products self-service, which four
permission models made impossible. And the first AI use cases needed retrieval to honour the same
access rules as BI, which meant the rules had to be readable by something other than a BI tool.

Fixed constraints: HIPAA-regulated PHI across the estate; existing client contracts requiring data
isolation and auditability; the GCP program's data cannot leave GCP; the Snowflake estate has
several hundred established BI connections and is not being migrated.

## Decision drivers

1. One auditable answer to "who can access this data, and who did access it" across the whole estate
2. Fine-grained control — row and column level — without physical data copies
3. Automatic column-level lineage, not a maintained spreadsheet
4. Self-service grant delegation to domain owners, constrained by central policy
5. Works across Azure, AWS and GCP without a per-cloud reimplementation
6. Readable by analytical, BI and AI workloads alike

## Options considered

### Option A: Cloud-native IAM only, per cloud

Permissions on storage and managed services using each cloud's own IAM, with group mapping from the
enterprise identity provider.

**Pros.** No additional platform dependency. Cloud teams already know the model. Nothing new to buy
or operate.

**Cons.** No row or column level control at the table abstraction, so fine-grained access means
physical copies — a de-identified mart, a full mart, a per-tenant mart, all drifting. No
cross-engine lineage. Three different models to audit, and the auditor's single question needs three
answers stitched together. Delegation to domain owners means granting IAM rights that are far
broader than "grant access to my data product".

### Option B: Third-party data governance and catalog platform

A dedicated governance tool above all platforms, with policy push-down to each engine.

**Pros.** Genuinely engine-neutral, including non-lakehouse sources. Strong business glossary and
stewardship workflow features. Avoids tying governance to one data platform vendor.

**Cons.** Push-down enforcement is only as good as each connector, and the connectors were
materially uneven in capability — several supported masking but not row filters, and lineage
coverage was partial. This creates the worst outcome: a governance plane that _appears_ to be the
single source of truth and is not enforcing uniformly. Added licence cost. A second system to keep
synchronized with the platform's own permission state, which is a drift problem with a security
consequence.

### Option C: Unity Catalog as the governance plane, with native IAM underneath

Unity Catalog owns table-level objects, grants, row filters, column masks, lineage, tags and the
access audit log. Cloud-native IAM secures the storage layer beneath it, with access to the raw
storage path restricted to the platform's own service identities so that the catalog is the only
route to the data.

**Pros.** One grant model across Azure, AWS and GCP. Row filters and column masks remove the need
for physical copies. Column-level lineage captured automatically by use. Three-level namespace makes
domain ownership visible in the object name, which the mesh model needs. Access audit log is
produced as a by-product of querying, which is exactly what the client audit asked for. Readable by
SQL, by Python, by BI and by the AI platform's retrieval layer.

**Cons.** Governance is now coupled to one data platform vendor. Sources that are not under the
lakehouse — the Snowflake-native estate, operational databases, SaaS systems — are not governed by
it. Row filters are evaluated per query, so performance is less predictable than a purpose-built
physical mart. A migration from the legacy workspace permission model, touching every existing
grant.

### Option D: Snowflake as the governance plane

Use Snowflake RBAC, masking policies and row access policies as the enterprise model, with
Databricks writing into Snowflake.

**Pros.** Strong, mature policy model. The analyst community already lives there. Fewer moving parts
for a SQL-first consumer base.

**Cons.** Governance scoped to data inside Snowflake, so the lakehouse layers where transformation
and ML happen would be ungoverned or separately governed. Moving all data into Snowflake to be
governed is a cost and architecture change we had rejected elsewhere, and it does not serve the GCP
program or the ML workloads. This option was the incumbent-friendly one and it did not survive the
multi-cloud driver.

## Decision

**Option C.** Unity Catalog is the governance plane for all data under the lakehouse, across Azure,
AWS and GCP. Cloud-native IAM secures the storage layer, with direct storage path access restricted
to platform service identities so the catalog cannot be bypassed. Snowflake remains the consumption
layer where it is established; gold tables replicate into it as a publication step, and the
Snowflake-side access model is kept consistent with the catalog grant model by construction rather
than by a sync process.

Drivers 1, 2, 3 and 6 decided it for me. No other option gave one auditable grant model with
fine-grained control and automatic lineage, readable by every consumer type. Option B was closest on
paper and I rejected it on enforcement uniformity — a governance plane that is believed to be
authoritative and is not is worse than an honestly fragmented one, and I would rather defend a known
gap than an assumed guarantee.

This was not a close decision on the lakehouse scope. It was close on whether to also bring the
Snowflake-native estate and operational sources under it, and I decided not to. That remains a real
gap and it is mine, recorded below rather than smoothed over.

## Consequences

**Positive.**

- One answer to the auditor's question, produced by the platform, not assembled by hand. This is a
  direct contributor to the 98% regulatory audit pass rate the governance programme achieved.
- Physical copies for access reasons eliminated. Four drifting marts became one set of tables with
  policies.
- Column-level lineage available without maintaining documentation, which made impact analysis for
  schema changes tractable.
- Domain owners can grant access to their own products within central policy, which unblocked the
  data mesh operating model.
- The AI platform's retrieval layer reads the same grant model as BI, so permission-aware retrieval
  did not need a parallel permission system.

**Negative.**

- Governance is coupled to one data platform vendor. I accepted that deliberately and said so at the
  approval board: the alternative was a governance plane per engine, which is the worse outcome.
  Partially mitigated by open table format on our own storage, so the data itself is not captive.
- Sources outside the lakehouse are not governed by this plane. The Snowflake-native estate and
  operational systems remain separately governed and are a known gap.
- Row filter evaluation per query makes performance less predictable. For a small set of
  latency-critical operational reads I still approve a materialized narrow table, each one with a
  recorded exception.
- A one-time migration of every existing grant from the legacy workspace model. Non-trivial and
  dull.

**Neutral.**

- A new skill requirement for platform engineering and for domain leads.
- Catalog and schema naming becomes an enterprise standard conversation, because the namespace now
  encodes ownership.

## Compliance and risk notes

PHI access is logged at query level with identity, object and timestamp, satisfying the HIPAA audit
control requirement without a separate mechanism. Minimum-necessary is implemented through column
masks and row filters rather than through copies, which both reduces the PHI surface and makes the
control legible to an auditor. Catalog-per-client isolation is used where contracts require
isolation; row filters serve tenancy where they do not. The storage-path restriction is the control
that makes the catalog authoritative, and it is tested in CI — a deployment that leaves a storage
container directly readable by a user principal fails the build.

## Revisit when

- An open catalog standard reaches enforcement parity for row filters, column masks and lineage
  across engines. This is the condition that would make Option B viable, and it is moving.
- The Snowflake-native estate grows to a size where leaving it outside the plane is the dominant
  audit gap rather than a known exception.
- A client contract requires a governance plane we do not control.

## Related

- [`healthcare-lakehouse.md`](healthcare-lakehouse.md) — governance plane in the container
  architecture
- [`data-mesh-and-data-products.md`](data-mesh-and-data-products.md) — the delegation model this
  enables
- [`rag-and-graphrag-platform.md`](rag-and-graphrag-platform.md) — permission-aware retrieval
  reading this grant model
- ADR-015 — canonical model versus FHIR-native storage, below

---

## Worked example: ADR-015

Also mine. This is the one where a capable team on my program had argued for FHIR-native and I
decided against them. I listed them in **Consulted** on purpose: an ADR that does not name the
dissent reads like a preference, and this decision needed to survive my disagreeing with people who
knew FHIR better than I did.

# ADR-015: Canonical relational model, not FHIR-native, as the analytical store

|                     |                                                                                                                                          |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Status**          | Accepted                                                                                                                                 |
| **Date**            | Illustrative                                                                                                                             |
| **Decision makers** | Enterprise data architecture, with interoperability architecture                                                                         |
| **Consulted**       | Quality and risk analytics leads, actuarial, the UM platform team, two clinical informaticists, the team that had argued for FHIR-native |
| **Domain**          | Data platform / Interoperability                                                                                                         |
| **Scope**           | Enterprise standard                                                                                                                      |

## Context

The platform ingests claims and clinical data from 22 source systems for a payer with roughly 3
million members and about 30TB under management. Inbound formats are X12 (837, 835, 834, 270/271,
278), HL7v2 from clinical systems, flat-file extracts from EHR reporting databases, and a growing
volume of FHIR R4 from newer partners and from CMS-mandated exchange.

CMS interoperability rules require FHIR R4 APIs for Patient Access, Provider Access, Provider
Directory, Payer-to-Payer exchange and Prior Authorization. That requirement is not negotiable and
is sometimes read as implying FHIR should be the storage model.

Consumers of the same data include HEDIS and Stars measure calculation across the full member
population, risk adjustment and HCC gap analysis, actuarial trend and PMPM reporting, 2,000+
self-service BI users, and ML and GenAI workloads. Regulatory submissions must be reproducible
as-filed: a HEDIS rate filed in June must be reproducible in December using the value sets and the
data as they stood at filing.

Fixed constraints: FHIR R4 exposure is mandated; analytics must serve population-scale queries;
filed numbers must be reproducible; the canonical layer must serve both operational reads and
analytical workloads.

## Decision drivers

1. Analytical query performance at population scale over 30TB
2. Bi-temporality — current truth and as-filed truth, both queryable
3. No information loss from inbound formats, especially X12 fields FHIR does not carry
4. FHIR R4 exposure that satisfies the mandates and the implementation guides
5. Analyst and engineer productivity; the model has to be writable against by people who are not
   FHIR specialists
6. One source of truth, not two stores to reconcile

## Options considered

### Option A: FHIR-native storage

Store FHIR resources as the primary analytical model, as documents or as a resource-shaped schema.
Expose them directly; derive analytics from them.

**Pros.** One model end to end. Mandated APIs are nearly free. Profiles and implementation guides
give a shared, externally validated contract. Strong alignment with how the industry talks about
interoperability.

**Cons.** Population-scale analytics on nested resources is genuinely slow and painful. Computing a
HEDIS denominator across 3M members means exploding nested arrays on every query or maintaining a
flattened copy — and the moment you maintain the flattened copy, you have a canonical model and are
pretending otherwise. FHIR has no native bi-temporality, which regulatory reproducibility requires.
Material information from X12 does not map cleanly: adjustment reason code pairs, coordination of
benefits detail, trading-partner specifics. And writing analytical SQL against FHIR resources
requires FHIR expertise from every analyst, which is a staffing constraint we would be choosing.

### Option B: Canonical relational model, FHIR as a projection

A conformed relational canonical model in the silver layer — member, enrollment span, claim header
and line, provider, encounter, diagnosis, procedure, observation, authorization, remittance. FHIR
resources projected from it at the edge by a facade.

**Pros.** Analytical queries are fast and ordinary SQL. Bi-temporality is natural — effective date
ranges plus system load timestamps. No information loss: the model carries what X12 has and what
FHIR has. Analysts and engineers are productive immediately. One source of truth, with FHIR as an
interface shape rather than a second store.

**Cons.** A mapping layer to build and maintain in both directions, with its own tests and its own
versioning. FHIR projection at request time is slower than reading a native FHIR store, so a serving
cache becomes part of the design. Mapping to the Da Vinci implementation guides, particularly PAS,
is real and ongoing work. And the canonical model is ours — it does not come with an externally
validated specification, so its correctness is on us.

### Option C: Both — FHIR store plus analytical warehouse

Run a FHIR server for exposure and a separate analytical model, synchronized.

**Pros.** Each store is good at its job. Fastest FHIR read performance available.

**Cons.** Two sources of truth with a reconciliation obligation. In healthcare that means a
recurring question of which store is right when they differ, and they will differ. Doubled ingestion
paths and doubled storage. This is the option that looks pragmatic in a design session and generates
a permanent operational tax. Rejected on driver 6 alone.

### Option D: Canonical model with FHIR materialized periodically

Canonical as the source of truth, with FHIR resources materialized on a schedule rather than
projected on demand.

**Pros.** Fast FHIR reads without a request-time projection cost. Simpler than a facade with a
cache.

**Cons.** Staleness is visible to external consumers, and Patient Access expectations are
near-real-time. Materializing all resources for 3M members is substantial recurring compute for data
that is mostly never requested. I kept this pattern for bulk export, where it is exactly right, and
rejected it for interactive reads.

## Decision

**Option B.** A canonical relational model in the silver layer is the analytical source of truth.
FHIR R4 is projected by a facade for interactive reads, with a read-through serving cache. Bulk FHIR
export uses the Option D pattern — asynchronous materialization by a Spark job — because that is
where scheduled materialization genuinely fits. X12 outbound is likewise projected from canonical.
Raw inbound files and messages are retained immutably in bronze, so any mapping can be corrected and
replayed.

Drivers 1, 2 and 3 decided it. Option A fails on all three and the failures are structural, not
tooling problems — that was the argument I had to make to the team that wanted it, and it is the
argument that convinced them. Driver 4 is satisfied by the facade, which is engineering work rather
than an architectural compromise.

The part that was genuinely close: whether to run a real FHIR server for the prior authorization
workflow specifically, since Da Vinci PAS is more write-heavy and more transactional than the other
mandates. I chose the facade for consistency and accepted that if PAS volume and write patterns grow
materially, that specific workload may need a transactional FHIR server in front of the canonical
model. That is the most likely revisit trigger, and I would not treat reopening it as a reversal.

## Consequences

**Positive.**

- Population-scale analytics performs. Analytics latency went from 6 hours to 30 minutes across
  30TB, which a FHIR-native store would not have supported at this scale.
- Regulatory reproducibility works, because bi-temporality is in the model rather than bolted on.
- No information loss from X12. Adjustment reason detail and coordination of benefits survive into
  analytics, which matters for both FWA and actuarial work.
- Analysts write ordinary SQL. Self-service analytics reaching 2,000+ users depends on this.
- One source of truth. Standardized enterprise data models and FHIR-based interoperability pipelines
  lifted reporting accuracy 25% and removed 140 hours a month of manual reconciliation.

**Negative.**

- A bidirectional mapping layer to own: canonical to FHIR, canonical to X12, and inbound both ways.
  I staffed it as permanent work rather than project work, because that is what it is. It is
  versioned and tested against a synthetic corpus.
- Interactive FHIR read latency is higher than a native store. Mitigated by the serving cache, and
  the cache is now a component with its own invalidation correctness requirement.
- The canonical model's correctness is mine. There is no external specification to validate against,
  so I made model review a standing agenda item on my review board rather than a one-time sign-off.
- A genuinely write-heavy FHIR workload would not be well served. Accepted knowingly.

**Neutral.**

- The team needs both FHIR fluency and dimensional modelling fluency. Fewer people have both than
  have either.
- Terminology services become a hard dependency rather than a convenience, because the canonical
  model carries codes that must be validated against the code set version in force on the service
  date.

## Compliance and risk notes

The canonical model carries PHI and is governed under ADR-014 — classification tags, row filters,
column masks, query-level audit. Consent is enforced at access time in the facade and in bulk
export, not at ingestion, because consent changes and ingested data does not retroactively
un-ingest. Sensitive-category segmentation is applied at the canonical attribute level so that a
diagnosis, a medication and a facility type all inherit the restriction rather than only the
diagnosis field. Bi-temporality is what satisfies the reproducibility expectation for filed
regulatory numbers.

## Revisit when

- Da Vinci PAS volume or write patterns make the facade the bottleneck for prior authorization. This
  is the most likely trigger and would mean a transactional FHIR server for that workload only, not
  a change to the analytical store.
- A query engine makes population-scale analytics over nested FHIR resources genuinely performant at
  30TB and above. That would change the calculus on Option A for a greenfield build, though not
  obviously enough to justify a migration.
- A mandate requires FHIR as the system of record rather than as the exchange format.

## Related

- [`healthcare-interoperability.md`](healthcare-interoperability.md) — the facade, the mapping layer
  and the canonical entity table
- [`healthcare-lakehouse.md`](healthcare-lakehouse.md) — where the canonical model sits in the
  medallion layers
- ADR-014 — Unity Catalog as the governance plane, above

---

## Keeping the practice alive

Four things that determined whether ADRs survived past the first quarter, on every program where I
have introduced them:

**The pre-read rule, enforced.** No ADR, no review slot. This is the whole practice. Everything else
is detail.

**ADRs live in the repository with the code they govern.** Not in a wiki, not in a slide deck. They
get reviewed in pull requests, which means they get read by people who disagree, which is the point.

**A numbered, indexed decision log.** One table, every ADR, status and one-line summary. The log is
how a new architect gets up to speed in a day instead of a month, and it is how you stop
relitigating settled questions.

> 🖼 **Figure 2 — The decision log.** _(image to generate)_
>
> - **Type:** dashboard mock
> - **Shows:** that the log is a working index rather than an archive — the thing I actually send
>   someone instead of booking a meeting.
> - **Contains:** a table view, synthetic content only, clearly watermarked _illustrative —
>   synthetic content_. Columns: _ADR_, _Decision_ (one line, phrased as a decision), _Domain_,
>   _Scope_, _Status_, _Date_, _Revisit when_ (short condition), _Supersedes / superseded by_.
>   Around fourteen rows spanning the five domains used in the template — Data platform, Cloud
>   foundation, Interoperability, AI platform, Governance — with a realistic mix of statuses: most
>   _Accepted_, two _Superseded_ with a visible link to the replacing number, one _Deprecated_, one
>   _Rejected_ with a one-line reason shown inline, one _Proposed_. Two rows should visibly match
>   this document's worked examples: _ADR-014 — Unity Catalog as the single governance plane across
>   clouds_ and _ADR-015 — Canonical relational model, not FHIR-native, as the analytical store_.
>   Above the table: a filter bar with domain, scope and status chips, and a search box containing
>   the typed query _governance plane_ with two matching rows highlighted. A small side panel of
>   counts by status, and one callout arrow pointing at the _Revisit when_ column labelled _this is
>   what stops a 2022 trade-off being defended in 2026_.
> - **Style:** clean enterprise table UI mock, flat design, muted blue and grey tones, status chips
>   in four distinguishable tints, dense but legible at 1600px wide, light background, no vendor
>   logos, no real names.
> - **File:** `images/adr-decision-log-mock.png`
> - **Size:** 1600×1000

**"Revisit when" is mandatory.** This is the field that stops ADRs calcifying into dogma. A decision
with stated revisit conditions is a decision somebody can reopen responsibly. A decision without
them becomes "the way we do things", and that is how an estate ends up defending a 2019 choice
in 2026.

The honest cost: an ADR takes two to four hours to write properly, and the first half-dozen took my
teams longer because they were learning what a real options section looks like — I rewrote a few of
them myself to show what I meant. The return showed up the first time a decision was questioned by
someone with authority and my answer was a link rather than a meeting.

---

## Related

- [`README.md`](README.md) — how the design review and solution approval path works
- [`healthcare-lakehouse.md`](healthcare-lakehouse.md) ·
  [`multi-cloud-landing-zone.md`](multi-cloud-landing-zone.md) ·
  [`healthcare-interoperability.md`](healthcare-interoperability.md) ·
  [`data-mesh-and-data-products.md`](data-mesh-and-data-products.md) ·
  [`rag-and-graphrag-platform.md`](rag-and-graphrag-platform.md) ·
  [`agentic-ai-platform.md`](agentic-ai-platform.md) — each carries its own decision table

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. My own perspectives and independent work, not those of any employer or client._
