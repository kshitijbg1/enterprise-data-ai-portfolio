# Data Mesh and Data-as-a-Product: An Operating Model, Not an Architecture

**Data mesh is an ownership change dressed as an architecture change. If you deliver the
architecture without the ownership, you have built a more expensive data lake with more owners of
nothing.**

**Challenge** — A central data team becomes the bottleneck for every domain, so each domain builds its own shadow extract and the same metric gets computed three different ways.

**Industry problem** — Centralised data teams cannot scale their understanding of every domain's semantics, so delivery queues grow, shadow data proliferates, and enterprise metrics fragment.

**Approach** — Move data ownership to the domains that own the business process and give them a self-serve platform that makes publishing a governed data product easier than building a shadow extract.

**Standard pattern** — Data mesh / data-as-a-product: domain ownership, data contracts and a self-serve marketplace under federated governance.

**Outcome** — A data-as-a-product operating model and marketplace on Azure across 12 domains, with data quality up from 68% to 91% at a 98% regulatory audit pass rate (career outcome).

The problem data mesh solves is real, and it builds up over years — including on well-built
platforms. A central data team becomes the bottleneck for every domain. Claims knows claims, quality
knows HEDIS, provider network knows contracts — but none of them can publish data, so they file
tickets with a platform team that understands the pipeline and not the semantics. The platform team
becomes a translation layer for domain knowledge it does not have. Meanwhile every domain builds its
own shadow extract because waiting eight weeks is worse than building it badly. Three teams now
compute member months three different ways.

The fix is to move data ownership to the domains that already own the business process, and give
them a platform good enough that publishing a governed data product is easier than building a shadow
extract. That second half is where most programs fail. A data mesh mandate without a self-serve
platform is just a reorganization that makes the same problem harder to see.

> **Pattern — data mesh / data-as-a-product:** The domain that owns the business process owns the
> data product, publishing it through a self-serve platform under federated governance rather than
> through a central team's queue.

The result, in practice: a data mesh and data-as-a-product operating model with a data products
marketplace on Azure, across **12 domains**. Redundant pipelines and duplicate extracts came down,
enterprise data maturity went up, and data quality went from **68% to 91%** at a **98% regulatory
audit pass rate**.

> **Provenance.** These are career outcomes. Everything runnable in this repository is an
> independent reference implementation on synthetic data and public standards, with no client
> systems, proprietary code, or PHI.

This operating model was designed and delivered across 12 domains for payer and provider
organisations, including the data products marketplace on Azure. The data contract schema and the
certification rules were authored directly, the Data Governance Office that enforced them was built,
and the federated governance council that settled the global-versus-local argument below was chaired
from this role. The part that went wrong gets the most attention here: the first sequencing was bad,
ownership was announced before the platform could carry it, and recovery followed. The incentive
design in the second half is what actually made domains publish, and it was more organisational work
than technical.

<!--
> 🖼 **Figure 1 — The bottleneck, and what replaced it.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** that the mesh changed who owns data rather than where it sits — and that the failure
>   it removes is redundancy, not latency.
> - **Contains:** two panels side by side. **Left panel, "Central team as the bottleneck":** twelve
>   small domain boxes down the left edge, all funnelling arrows into one narrow _central data team_
>   box in the middle, which is visibly a pinch point with a queue of ticket icons stacked beside it
>   labelled _8-week wait_; from the pinch point a few arrows out to consumers on the right; and
>   crucially, dashed bypass arrows going from six of the domain boxes directly to the consumer
>   side, each ending in a small box labelled _shadow extract_ — three of them annotated _member
>   months, computed differently_. **Right panel, "Domain ownership on a self-serve platform":** the
>   same twelve domain boxes, now each publishing upward into a single wide horizontal _data
>   products marketplace_ strip, which feeds the consumers; beneath the domains a wide platform band
>   labelled _self-serve platform — scaffold, ingestion framework, declarative quality, managed
>   orchestration, observability, cost attribution_; a narrow side panel labelled _federated
>   governance council — global policy, duplication referee_; and no bypass arrows at all. **Between
>   the panels:** two outcome chips — _data quality 68% → 91%_, _98% regulatory audit pass rate_,
>   with a label _across 12 domains_.
> - **Style:** clean enterprise architecture diagram, flat vector, muted greys with red-tinted
>   bypass arrows on the left panel and muted blue tones on the right, legible at 1600px wide, light
>   background, no vendor logos.
> - **File:** `images/mesh-before-after.png`
> - **Size:** 1600×900
-->

---

## C4 Level 1 — the operating model in context

```mermaid
graph TB
    subgraph Domains["Domain teams - own their data products"]
        D1["Claims and encounters"]
        D2["Member and enrollment"]
        D3["Provider network"]
        D4["Clinical and EHR"]
        D5["Quality - HEDIS and Stars"]
        D6["Risk adjustment"]
        D7["Pharmacy"]
        D8["Finance and actuarial"]
        D9["Care management"]
        D10["Utilization management"]
        D11["Member experience"]
        D12["Operations"]
    end

    MKT["Data products marketplace<br/>discover, understand, request, consume"]

    PLATFORM["Self-serve data platform<br/>built and run by the central team"]

    GOV["Federated governance council<br/>domain leads + platform + security<br/>sets global policy, not local design"]

    subgraph Consumers
        C1["Analysts and BI authors"]
        C2["Data scientists"]
        C3["Application teams"]
        C4["Regulatory reporting"]
        C5["External partners"]
    end

    Domains -->|"publish products"| MKT
    PLATFORM -->|"capabilities the domains build on"| Domains
    GOV -->|"policy, standards, certification"| Domains
    GOV -->|"enforced through"| PLATFORM
    MKT --> Consumers
    Consumers -->|"request access, raise issues,<br/>propose changes"| MKT
```

The arrow that defines the model is the one from the platform to the domains. The central team's
output changed from datasets to capability, which meant telling a team of competent data engineers
that building pipelines for people was no longer their job. That conversation was harder than any of
the architecture. If a domain team has to ask the platform team to write their pipeline, it is not a
mesh.

---

## What a data product actually is

"Data product" gets used for any table someone cared about. A definition is enforced here, because
without one the marketplace fills with abandoned tables and consumers stop trusting it.

This is the definition authored and certified against. A data product has all eight of these, or it
does not enter the marketplace:

| Element                | Requirement                                                                           |
| ---------------------- | ------------------------------------------------------------------------------------- |
| **Named owner**        | A person, not a team mailbox. Published in the catalog. Their name is on the SLA.     |
| **Documented purpose** | What business question it answers, and explicitly what it is not for.                 |
| **Data contract**      | Schema, semantics, quality SLOs, change policy, deprecation policy. Versioned in git. |
| **Delivery SLA**       | Freshness, availability, and support response. Measured, published, and visible.      |
| **Quality metrics**    | Live scorecard against the contract's SLOs, not a one-time certification.             |
| **Access path**        | Self-service request with an approval owner and a logged decision.                    |
| **Lineage**            | Upstream sources and downstream consumers, captured automatically by the catalog.     |
| **Cost attribution**   | Storage and compute attributed to the domain that owns it.                            |

The two that draw pushback every time are the named owner and the cost attribution, and both are
the point. The line holds on them. A product with no named owner has no one to call at 6am when the
pipeline fails, which means the central team becomes the owner by default and the estate is back
where it started. And a domain that does not see the cost of its product will publish eleven variants
of it — which is exactly what happened before attribution was turned on.

---

## Data contracts: the actual contract

The contract is the interface. It is a versioned file in the domain's repository, reviewed like code
and enforced in the pipeline — not a description written after the fact. The schema below is the
standardised one; the shape is fixed centrally, the contents belong to the domain.

```yaml
# Illustrative data contract. Synthetic structure, no client schema.
product: claims_line_curated
version: 3.2.0
domain: claims_and_encounters
owner: claims-data-product-owner
classification: phi
tier: gold

purpose: >
  Adjudicated claim line detail, conformed to the enterprise canonical model, for analytics and
  measure calculation.
not_for: >
  Real-time adjudication status. Use the operational API. This product is a post-adjudication
  analytical view and lags the transaction system.

schema:
  - name: claim_line_id
    type: string
    nullable: false
    semantics: Unique identifier for the claim line. Stable across adjustments.
  - name: member_id
    type: string
    nullable: false
    semantics: Enterprise member identifier from the member MPI, not the source system id.
    pii: true
  - name: service_from_date
    type: date
    nullable: false
    semantics: First date of service on the line. Service dates, not adjudication dates.
  - name: procedure_code
    type: string
    nullable: true
    semantics:
      CPT or HCPCS as submitted, validated against the active code set for the service year.
  - name: diagnosis_code_primary
    type: string
    nullable: true
    semantics: ICD-10-CM, mapped to the code set version in force on the service date.
  - name: allowed_amount
    type: decimal(18,2)
    nullable: true
    semantics: Plan-allowed amount after contractual adjustment. Not billed, not paid.
  - name: adjustment_sequence
    type: integer
    nullable: false
    semantics: 0 for original, incrementing per adjustment. Latest sequence is current truth.

quality_slos:
  - rule: completeness
    column: member_id
    threshold: ">= 99.9%"
    severity: hard # fails the build, holds publication
  - rule: referential_integrity
    column: member_id
    against: member_and_enrollment.member_curated
    threshold: ">= 99.5%"
    severity: hard
  - rule: valid_code_set
    column: procedure_code
    against: terminology.cpt_hcpcs_active
    threshold: ">= 99.0%"
    severity: soft # publishes with a warning flag
  - rule: freshness
    threshold: "<= 30 minutes after source batch completion"
    severity: hard
  - rule: volume_anomaly
    threshold: "within 3 sigma of trailing 30-day daily volume"
    severity: soft

delivery_sla:
  freshness: 30 minutes after upstream batch completion
  availability: 99.5% monthly
  support_response: 4 business hours; 1 hour for a hard SLO breach in production

change_policy:
  additive_change: minor version, announced 2 weeks ahead, no consumer action required
  semantic_change: major version, 90 days notice, both versions live during migration
  breaking_change:
    major version, 90 days notice, migration guide required, owner contacts every registered
    consumer directly
  emergency_fix: allowed for correctness, announced within 24 hours, post-incident note required

deprecation_policy:
  notice: 180 days for a gold-tier product
  overlap: previous major version stays live for 90 days after the new one is certified
  blocked_if: any registered consumer in regulatory reporting has not migrated

consumers_registered:
  - quality_hedis_measures
  - risk_adjustment_hcc
  - finance_pmpm_reporting
  - fwa_detection_platform
```

Three things in there make a contract real rather than decorative, and each of them took arguing
for.

**The SLOs run in the pipeline.** A hard SLO breach holds publication; the previous good version
stays live. A soft breach publishes with a flag on the scorecard. If the contract is a document and
not an executable gate, it describes intentions.

**Consumers are registered, not anonymous.** Lineage tells you who queried the table. Registration
tells you who depends on it and who to call before a breaking change. Without registration, the
90-day notice period is an announcement into the void and you will break a regulatory submission.

**Deprecation can be blocked by a consumer.** This went in over product-owner objection. It is an
uncomfortable constraint to carry, and it is the one that makes consumers willing to depend on the
product at all.

---

## C4 Level 2 — the self-serve platform and the marketplace

```mermaid
graph TB
    subgraph CENTRAL["Central platform team - builds capability, not datasets"]
        subgraph SELFSERVE["Self-serve platform capabilities"]
            SCAF["Product scaffold<br/>repo template, pipeline skeleton,<br/>contract file, CI workflow"]
            INGEST["Ingestion framework<br/>batch, CDC, stream, file patterns<br/>idempotent by construction"]
            DQF["Quality framework<br/>declare expectations in the contract,<br/>engine runs them"]
            ORCH["Orchestration service<br/>managed Airflow + workflows"]
            COMP["Compute provisioning<br/>tiered, tagged, budgeted"]
            OBSV["Observability<br/>freshness, volume, SLA burn,<br/>failure alerting to the domain"]
            COST["Cost attribution<br/>per product unit economics"]
        end
        subgraph GOVPLANE["Governance plane"]
            UC["Unity Catalog<br/>grants, row filters, column masks,<br/>lineage, tags, audit"]
            POL["Policy as code<br/>classification rules, retention,<br/>PHI handling"]
            CERT["Certification service<br/>contract validated, SLOs live,<br/>owner confirmed"]
        end
    end

    subgraph MARKET["Data products marketplace"]
        SEARCH["Search and browse<br/>by domain, subject, tag, certification"]
        DETAIL["Product page<br/>contract, schema, semantics,<br/>live quality score, SLA attainment,<br/>owner, sample rows"]
        REQ["Access request<br/>purpose, duration, approver, decision log"]
        FEED["Consumer feedback<br/>issues, change requests, ratings"]
        LIN["Lineage explorer<br/>upstream and downstream"]
    end

    subgraph DOMAIN["A domain team - owns the product"]
        REPO["Domain repo<br/>contract + transforms + tests"]
        PIPE["Their pipeline<br/>built on platform frameworks"]
        PROD["Their data product<br/>gold tables, in their schema"]
    end

    SCAF --> REPO
    INGEST --> PIPE
    DQF --> PIPE
    ORCH --> PIPE
    COMP --> PIPE
    PIPE --> PROD
    PROD --> CERT
    CERT -->|"certified products only"| MARKET
    UC -.->|"governs"| PROD
    POL -.-> UC
    OBSV --> DOMAIN
    COST --> DOMAIN
    MARKET --> UC
    FEED --> REPO
    PROD --> LIN
```

### The capabilities to build before announcing the mesh

This is the list worth insisting on before announcing anything. Not all of it was ready the first
time, and the gap cost two quarters of credibility with the domains. Until all of these exist, a
domain team cannot publish a governed product without central help, and "cannot without help" means
"will not".

| Capability                            | Why it blocks the mesh if missing                                                                                                                                                           |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Product scaffold**                  | Without a template, each domain invents its own structure and the platform team ends up reviewing twelve different pipeline designs. Day-one scaffold is the single biggest adoption lever. |
| **Ingestion framework**               | Domains will not correctly build idempotent CDC or exactly-once streaming. They should not have to.                                                                                         |
| **Declarative quality**               | If writing SLO checks means writing test code, the SLOs will be aspirational. Declaring them in the contract and having the engine run them is what makes them real.                        |
| **Managed orchestration**             | A domain that has to operate its own scheduler now runs infrastructure instead of owning data.                                                                                              |
| **Observability with domain routing** | Alerts have to reach the domain on-call, not the platform team. Otherwise the platform team is still operating every pipeline.                                                              |
| **Catalog with policy-based access**  | Access requests must be self-service with a logged approval, or the central team becomes a permissions help desk.                                                                           |
| **Cost attribution**                  | Without it, the domain has no feedback loop on what it publishes and the platform absorbs unbounded cost.                                                                                   |
| **Certification service**             | The gate that keeps the marketplace trustworthy. An uncertified marketplace is a stale wiki.                                                                                                |

---

## Federated governance: what is global, what is local

The hardest conversations in a mesh program are about this table, all of them chaired from this
role. Domains hear "ownership" and expect full autonomy; security hears "federated" and expects
nothing to change. The split was written down, taken to the council, and formally approved — which
removed most of the recurring argument, because after that the question in review was whether a
decision was on the list, not whether the list was right.

| Decision                                    | Global - set centrally, non-negotiable            | Local - the domain decides                 |
| ------------------------------------------- | ------------------------------------------------- | ------------------------------------------ |
| Data classification and PHI handling        | ✅ One scheme, enforced in the catalog            |                                            |
| Access control mechanism                    | ✅ Catalog grants, row filters, column masks      | Who gets access to their product           |
| Contract format and required fields         | ✅ One schema for contracts                       | The contents of their contract             |
| Quality SLO framework                       | ✅ How SLOs are declared and enforced             | Which SLOs and what thresholds             |
| Identity resolution for member and provider | ✅ One MPI, one enterprise identifier             |                                            |
| Shared conformed dimensions                 | ✅ Member, provider, date, geography, plan        | Their own domain dimensions                |
| Enterprise metric definitions               | ✅ Member months, PMPM, risk score, measure logic | Domain-specific metrics                    |
| Retention and deletion policy               | ✅ By classification and regulation               |                                            |
| Naming and tagging standard                 | ✅                                                |                                            |
| Pipeline technology                         | Must be from the approved platform set            | Which approved pattern, and how they model |
| Internal data model                         |                                                   | ✅ Entirely theirs                         |
| Release cadence                             | SLA must be met                                   | ✅ How often they ship                     |
| Which products to build                     | Must not duplicate an existing certified product  | ✅ Their roadmap and priority              |

The "must not duplicate" rule needs a referee, and that is the council's real job — and the chair's.
Two domains both want to publish a provider roster. One of them should own it and the other
should consume it, and someone has to say which. Left alone, both will build it, and the redundancy
the mesh was meant to remove is reintroduced. That call has gone against the louder domain more than
once.

Enterprise metric definitions are kept global, a point argued over every time. The reason is simple:
if each domain defines member months, the CFO gets three numbers and the mesh gets blamed. Shared
conformed dimensions and shared enterprise metrics are the minimum centralization that keeps
federation from becoming fragmentation.

---

## Product lifecycle

```mermaid
stateDiagram-v2
    [*] --> Proposed: domain proposes, council checks for duplication
    Proposed --> Incubating: approved, scaffold provisioned
    Incubating --> Certified: contract complete, SLOs passing, owner named
    Incubating --> Retired: no consumer demand found, kill it early
    Certified --> Certified: minor version, additive change
    Certified --> Migrating: major version published, both live
    Migrating --> Certified: all registered consumers migrated
    Certified --> Deprecating: 180-day notice issued
    Deprecating --> Retired: all consumers migrated, no regulatory dependency
    Deprecating --> Certified: a consumer cannot migrate, deprecation blocked
    Certified --> Suspended: hard SLO breach or ownership vacated
    Suspended --> Certified: remediated and re-certified
    Retired --> [*]
```

Two states carry the weight.

**Incubating to Retired is a deliberate path.** Products that nobody consumes should die
visibly and quickly. The alternative is a marketplace of forty products where eight are real, and
consumers who have learned to distrust the catalog.

**Suspended on a vacated ownership is how owners stay real.** When the named owner leaves and no
one takes the product, it is suspended rather than silently absorbed by the platform team. That is
uncomfortable, and it is the forcing function that stops the mesh collapsing back into a central
team by attrition.

---

## The marketplace experience, and why it decides adoption

A catalog is a list of tables. A marketplace is somewhere a consumer finds what they need, judges
whether to trust it, and gets access without asking a human. The difference is adoption.

This is the specified product page, in the order the elements were placed. The ordering is not
cosmetic — items 1 and 2 moved to the top after watching consumers scroll past them:

1. **What it is and what it is not for.** The "not for" line prevents most misuse. The pharmacy
   product that is not a real-time fill status feed will otherwise be used as one.
2. **Live quality score and SLA attainment for the last 30 days.** Not a certification badge from
   eight months ago. Trust comes from a current number.
3. **Owner, with a direct contact path.** A name and a channel.
4. **Schema with semantics per column.** Types tell you nothing. "Service dates, not adjudication
   dates" prevents a whole class of wrong analysis.
5. **Sample rows, de-identified.** Nothing builds confidence faster than seeing the shape of the
   data. For PHI products the sample is synthetic or masked.
6. **Lineage, both directions.** Upstream for trust, downstream for "who else uses this and what did
   they do with it".
7. **Request access.** Purpose, duration, approver, decision logged. Minutes, not a ticket queue.
8. **Issues and change requests.** Visible to other consumers, which turns one person's discovery
   into everyone's knowledge.

<!--
> 🖼 **Figure 2 — A data product page.** _(image to generate)_
>
> - **Type:** dashboard mock
> - **Shows:** what "data product" means concretely — that a consumer can judge trust and get access
>   from one screen, without talking to anyone.
> - **Contains:** a single product page mock, synthetic content only, clearly watermarked
>   _illustrative — synthetic data_. Header: product name `claims_line_curated`, chips for _v3.2.0_,
>   _Claims and encounters_, _PHI_, _Gold_, a green _Certified_ badge, and an owner row with a name
>   placeholder and a contact button. Beneath it two prose blocks side by side: _What it is_, and a
>   visually distinct _Not for — real-time adjudication status; use the operational API_. Then four
>   live metric tiles, each with a 30-day sparkline: _Quality score 94%_, _SLA attainment 99.6%_,
>   _Freshness 18 min against a 30 min SLO_ (sparkline showing one amber dip), _Registered consumers
>   4_. Below that a quality-SLO table of five rows — completeness, referential integrity, valid
>   code set, freshness, volume anomaly — each with a hard/soft severity chip, threshold and
>   pass/warn state, one row in warn. Then a schema section with three example columns, a semantics
>   line each and a _PII_ tag on one; then a de-identified three-row sample strip. Right sidebar: a
>   _Request access_ primary button, a lineage mini-graph of two upstream and four downstream nodes,
>   and an _Issues (2)_ list. Footer strip carrying the change policy: _additive = minor, 2 weeks
>   notice; semantic = major, 90 days; deprecation blocked while a regulatory consumer has not
>   migrated_.
> - **Style:** clean enterprise web UI mock, flat design, muted blue and grey tones, one green and
>   one amber accent for state only, generous whitespace, legible at 1600px wide, light background,
>   no vendor logos, no real names, no PHI.
> - **File:** `images/data-product-page-mock.png`
> - **Size:** 1600×1100
-->

Searching by business question rather than table name matters more than it sounds. Consumers do not
search for `claims_line_curated`. They search for "readmission" or "high cost claimant". Subject
tags and a decent synonym list on the search index did more for marketplace usage than any UI work.

The access path is the other half of adoption, because this is the step that decides whether the
central team stays a permissions help desk:

```mermaid
flowchart LR
    C["Consumer finds<br/>the product"] --> REQ["Request access<br/>purpose + duration"]
    REQ --> POL{"Central policy:<br/>is this data class<br/>grantable to this role?"}
    POL -->|no| DENY["Denied by policy<br/>reason shown,<br/>decision logged"]
    POL -->|yes| OWN{"Domain owner<br/>approves use"}
    OWN -->|reject| DENY
    OWN -->|approve| GRANT["Catalog grant applied<br/>row filters and column<br/>masks inherited"]
    GRANT --> REG["Consumer registered<br/>against the product"]
    REG --> NOTE["Owner must contact them<br/>before any breaking change"]
    GRANT --> EXP["Duration expiry<br/>re-request or lapse"]
    DENY --> AUD["Decision log"]
    GRANT --> AUD
```

The registration step was added late and should have been there on day one. A grant tells you who
can read the product; registration tells you who depends on it, which is what a 90-day breaking
change notice has to be sent to.

---

## Being honest: how data mesh fails

Both of these mistakes happened here, in this order.

**It fails when the platform is not ready, and here it was announced too early.** The catalog, the
orchestration service and a rough scaffold were in place, judged good enough to start moving
ownership. It was not. Announcing domain ownership before the self-serve platform exists moves
accountability without moving capability. The domains became responsible for pipelines they could
not build, so they asked the central team, which was now a service desk with a mesh org chart — the
exact thing the program was meant to end. The rollout was stopped, a quarter went on finishing the
scaffold, the ingestion framework and declarative quality, and it restarted with two domains instead
of twelve.

The sequence to insist on: build the platform, prove it with two willing domains, then expand. The
restart began with the domain that already had engineering capability and a real pain, because an
early win recruits the next domain better than any mandate — and better than a mandate could, even
one that was available.

**It fails when domains have no incentive to publish, and goodwill is not an incentive.** Publishing
a governed product costs a domain real effort: a contract, SLOs, documentation, an on-call rotation,
an owner's name on an SLA. The benefit goes to consumers in other domains. For the first two
quarters it was requested on the strength of the strategy, and that trade lost to the domain's own
roadmap every quarter, correctly.

So the economics changed rather than the argument. These are the five incentives actually put in
place, roughly in order of how much they moved:

- **Platform resources were attached to publishing.** Compute budget and platform support go to
  certified products. A shadow extract gets neither. Direct control of that budget is what made this
  enforceable rather than aspirational.
- **Consumption was charged back and publishing subsidized.** The domain that publishes sees its
  platform cost offset by consumer chargeback. Central budget carries the difference. That was a
  call made from this role, and it is the one that changed behaviour fastest, because it stopped
  publishing being a tax.
- **Product ownership was written into the career ladder.** Owning a certified enterprise data
  product is a recognized senior contribution on the documented architecture career path, and
  promotions have been made against it. It is not a thankless extra duty if it is in the promotion
  criteria.
- **The council kills duplicate builds, enforced from the chair.** If a domain cannot build its own
  copy, consuming someone else's product is the only route — which creates demand, which gives
  publishers a reason.
- **Executive reporting was moved onto certified products only.** Nothing creates publishing urgency
  like a CFO dashboard that will not accept an uncertified source. That constraint was requested
  from the executive committee rather than manufactured from below.

One more honest note: a mesh is not right for every organization, and clients have been advised
against it. With four domains and twenty engineers, the central team is not the bottleneck and a
mesh adds ceremony to a problem that does not exist. The model earns its cost somewhere around a
dozen domains with genuine semantic depth and domain teams that can staff engineering. That is
roughly the scale at which this one ran, and it was still close.

---

## Design decisions and trade-offs

Each row is a call made on this operating model, and what was accepted in exchange.

| #   | Decision             | Options considered                                                         | What was chosen and why                                                                                                                                                                                                | What it costs                                                                                                                          |
| --- | -------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Sequencing           | Mesh first, platform first, both together                                  | **Platform first, with two pilot domains.** Ownership without capability produces a service desk.                                                                                                                      | Looks slow for two quarters. Faster overall, and the pilots become the reference and the advocates.                                    |
| 2   | Domain granularity   | By source system, by business capability, by consumer                      | **By business capability.** Source systems change; capabilities persist.                                                                                                                                               | Some domains span several source systems, which is harder initially and correct long term.                                             |
| 3   | Storage topology     | Physically distributed per domain, logically distributed on shared storage | **Logically distributed.** Schema per domain in a shared catalog. Clear ownership, no cross-account join pain.                                                                                                         | Less physical isolation. Enforced with catalog grants, which is sufficient outside contractual isolation clauses.                      |
| 4   | Contract enforcement | Documentation only, CI validation, runtime gates                           | **CI validation plus runtime SLO gates.** A contract that is not executed is a wish.                                                                                                                                   | Pipelines fail more often, visibly. That is the system working.                                                                        |
| 5   | Metric definitions   | Fully federated, fully central, central core plus domain extensions        | **Central enterprise core, federated domain metrics.** Prevents three answers to the CFO's question.                                                                                                                   | Friction over which metrics are core. Resolved at the council, with a documented decision.                                             |
| 6   | Access approval      | Central approval, domain owner approval                                    | **Domain owner approves, central policy constrains.** The owner knows the appropriate use; policy guarantees the floor.                                                                                                | Approval latency varies by owner responsiveness. SLA on approval time, published per product.                                          |
| 7   | Identity resolution  | Each domain resolves its own, one enterprise MPI                           | **One enterprise MPI, non-negotiable.** Federated identity resolution means products cannot be joined, which destroys the value.                                                                                       | A central dependency with its own SLA. Correct: this is the join key for the whole estate.                                             |
| 8   | Marketplace build    | Buy a catalog product, build on the native catalog, both                   | **Native catalog for governance and lineage, thin built layer for the marketplace experience.** The native catalog is where grants and lineage truly live; the discovery experience needed to be better than it ships. | A built component to maintain. Kept deliberately thin — it reads from the catalog, it does not own metadata.                           |
| 9   | Quality SLO severity | All breaches block, all breaches warn, tiered                              | **Hard and soft tiers.** Everything blocking makes teams weaken thresholds; everything warning gets ignored.                                                                                                           | Judgment needed per rule. Reviewed at certification.                                                                                   |
| 10  | Chargeback           | No chargeback, full chargeback, publish-subsidized                         | **Consumption charged, publishing subsidized.** The incentive has to favour publishing or nobody publishes.                                                                                                            | Central budget carries the publishing cost. That is the cost of the operating model, and it is cheaper than the redundancy it removes. |

---

## Lessons learned

**Register consumers from day one.** Consumer registration was added after the first breaking change
surprised a regulatory submission. Lineage shows who queried a table last month; it does not tell
you who depends on it for a filing next quarter.

**Fund the contract work explicitly.** Domains were asked to write contracts alongside their
existing roadmap. The ones that got dedicated capacity produced genuinely useful contracts. The ones
that did not produced schema dumps with empty semantics fields.

**Build the duplication check into intake, not into review.** Catching a duplicate product at the
council after a domain has spent a sprint on it wastes the sprint and costs you goodwill. A search
step in the proposal workflow is cheap and catches most of it.

**Put the quality scorecard on the product page before launching the marketplace.** The first
version of the marketplace showed a certification badge. Usage grew when it showed a live number
instead, because trust tracks the current state, not a past approval.

---

## Related

- [`healthcare-lakehouse.md`](healthcare-lakehouse.md) — the platform the domains build their
  products on
- [`multi-cloud-landing-zone.md`](multi-cloud-landing-zone.md) — the foundation and the self-service
  vending model
- [`adr-template.md`](adr-template.md) — how the Unity Catalog governance decision was recorded

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
