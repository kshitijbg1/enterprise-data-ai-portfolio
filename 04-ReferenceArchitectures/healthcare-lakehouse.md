# The Healthcare Lakehouse: One Governed Copy, Many Consumers

**A payer or provider does not need another warehouse. It needs one governed copy of claims,
clinical and member data that batch reporting, self-service BI and model training can all read
without arguing about which number is right.**

**Challenge** — Payers and providers run slow warehouses and a handful of data marts that each define a member month differently, so the real semantic layer ends up living in Excel.

**Industry problem** — Warehouse estates weld storage, compute and governance together, so every new workload spawns another copy of the data and another definition of the same metric.

**Approach** — Separate storage, compute and governance so data lands once in open format under one catalog, letting batch reporting, self-service BI and model training read the same governed tables.

**Standard pattern** — Medallion lakehouse with separation of storage, compute and governance under a single Unity Catalog governance plane.

**Outcome** — Analytics latency cut from 6 hours to 30 minutes across 30TB, serving 2,000+ self-service BI users on 50+ production pipelines for a 3M-member payer (career outcome).

The estates that come up for modernization look the same every time. An enterprise data warehouse
that takes six hours to refresh. Four or five data marts built by different teams, each with its own
definition of a member month. Custom ETL in stored procedures nobody will touch. A Hadoop cluster
someone bought in 2016. Analysts extract to spreadsheets because the warehouse is too slow and too
narrow, so the real semantic layer lives in Excel.

The lakehouse fixes this by separating three things the warehouse welded together: storage, compute,
and governance. Data lands once in open format on object storage. Compute is elastic and sized per
workload. Governance sits above both, in one catalog, so a permission or a lineage question has one
answer regardless of which engine asks. That separation is what lets you serve a nightly regulatory
extract, a 2,000-user BI estate and a feature pipeline off the same tables.

> **Pattern — medallion lakehouse, storage/compute/governance separated:** Data lands once in open
> format on object storage; compute is sized per workload; one catalog governs both, so every engine
> gets the same answer.

The result, in practice: analytics latency went from **6 hours to 30 minutes** across **30TB** of
claims and clinical data. **50+ production pipelines** in operation. **2,000+ self-service BI
users** served at 30-minute latency. **22 source systems** unified onto one platform for a
**3M-member** payer. New-client data onboarding went from **10 weeks to 2**.

> **Provenance.** These are career outcomes. Everything runnable in this repository is an
> independent reference implementation on synthetic data and public standards, with no client
> systems, proprietary code, or PHI.

This is the most frequently built architecture here and the one held with the most conviction. The
first full version was designed and delivered for a 3M-member payer: 22 source systems, 30TB, the
end-to-end design owned directly, with a 20-person cross-functional team directed through 5
production releases. The ingestion and reconciliation framework was written first-hand before being
handed to that team. It is now the reference design for the programs governed from this role, and
every element below is a call made and now enforced at design review. The medallion layout, the
one-catalog rule and the single-transformation-engine standard originate here, and so do the few
places where it went wrong first.

---

<!--
> 🖼 **Figure 1 — Legacy warehouse estate versus the governed lakehouse.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** the before and after of the modernization, side by side, so the reader can see that
>   the win is structural rather than a faster version of the same shape.
> - **Contains:** two panels of equal width. **Left panel, "Before":** an enterprise data warehouse
>   box labelled _6-hour refresh_; four separate data mart boxes fanning off it, each annotated with
>   a different definition of "member month"; a _custom ETL in stored procedures_ box with a
>   padlock; a greyed-out _Hadoop cluster_ box; and above them a cluster of spreadsheet icons
>   labelled _the real semantic layer_. Source systems on the far left connect to the warehouse
>   through tangled crossing lines. **Right panel, "After":** the same source systems on the left
>   connecting through one tidy ingestion band into four stacked layers — Landing, Bronze, Silver,
>   Gold — with a vertical governance column beside them labelled _one catalog, row filters, column
>   masks, lineage, audit_; to the right, three clean consumer outlets labelled _BI (2,000+ users)_,
>   _Regulatory extracts_, _ML and GenAI_. **Between the panels:** three stacked outcome chips — _6
>   hours → 30 minutes_, _onboarding 10 weeks → 2_, _data quality 68% → 91%_.
> - **Style:** clean enterprise architecture diagram, flat vector, muted greys for the Before panel
>   and muted blue tones for the After panel, one accent colour for the outcome chips, legible at
>   1600px wide, light background, no vendor logos.
> - **File:** `images/lakehouse-before-after.png`
> - **Size:** 1600×900
-->

---

## C4 Level 1 — system context

Who uses the platform, and what it talks to.

```mermaid
graph TB
    subgraph Users
        ANALYST["Business analyst<br/>self-service BI"]
        ACTUARY["Actuary and finance<br/>trend, reserving, PMPM"]
        QUALITY["Quality and risk teams<br/>HEDIS, Stars, HCC"]
        DS["Data scientist<br/>ML and GenAI"]
        STEWARD["Data steward<br/>domain owner"]
    end

    subgraph Sources["Source systems"]
        CLAIMS["Claims and encounters<br/>adjudication platform"]
        ENROLL["Enrollment and eligibility<br/>834, member master"]
        PROV["Provider network<br/>contracts, credentialing"]
        EHR["EHR reporting models<br/>relational and dimensional"]
        LAB["Lab and pharmacy<br/>HL7v2, NCPDP"]
        LEGACY["Legacy flat files<br/>SFTP drops"]
        REF["Reference and terminology<br/>ICD-10, CPT, HCPCS, SNOMED, LOINC"]
    end

    PLATFORM["Healthcare Lakehouse<br/>governed medallion platform<br/>Databricks + Delta Lake + Unity Catalog"]

    subgraph Downstream
        BI["BI and executive reporting"]
        REG["Regulatory submissions<br/>HEDIS, encounters, Stars"]
        APPS["Operational apps and APIs<br/>prior auth, care management"]
        AI["AI platform<br/>RAG, GraphRAG, agents"]
        PARTNER["External partners<br/>Delta Share, Fabric sharing"]
    end

    CLAIMS --> PLATFORM
    ENROLL --> PLATFORM
    PROV --> PLATFORM
    EHR --> PLATFORM
    LAB --> PLATFORM
    LEGACY --> PLATFORM
    REF --> PLATFORM

    PLATFORM --> BI
    PLATFORM --> REG
    PLATFORM --> APPS
    PLATFORM --> AI
    PLATFORM --> PARTNER

    ANALYST --> BI
    ACTUARY --> BI
    QUALITY --> REG
    DS --> AI
    STEWARD --> PLATFORM
```

Two things in that diagram are deliberate choices. Reference and terminology data is a first-class
source rather than an afterthought, because most "data quality" problems in healthcare analytics
turn out to be code-system problems. And the AI platform is not allowed its own extracts: it
consumes the same governed tables as BI. That call came after watching a program elsewhere spend a
year explaining why the chatbot and the report disagreed.

---

## C4 Level 2 — container diagram

```mermaid
graph TB
    subgraph ING["Ingestion"]
        direction LR
        BATCH["Batch loader<br/>ADF / Glue / Airflow<br/>full and incremental"]
        CDC["CDC reader<br/>log-based capture<br/>from OLTP sources"]
        STREAM["Stream consumer<br/>Kafka + Structured Streaming<br/>HL7v2, events, eligibility"]
        FILE["File gateway<br/>SFTP landing + checksum<br/>X12, fixed-width, CSV"]
    end

    subgraph RAW["Landing zone"]
        LAND["Object storage<br/>ADLS Gen2 / S3<br/>immutable, dated, as-received"]
    end

    subgraph LAKE["Medallion lakehouse - Delta Lake"]
        BRONZE["Bronze<br/>raw typed history<br/>append-only, source-shaped<br/>full fidelity + audit columns"]
        SILVER["Silver<br/>conformed canonical model<br/>deduplicated, SCD2, terminology-mapped<br/>member, claim, provider, encounter"]
        GOLD["Gold<br/>business-ready marts<br/>star schemas, measure tables<br/>HEDIS, Stars, HCC, PMPM, network"]
    end

    subgraph GOV["Governance plane"]
        UC["Unity Catalog<br/>catalog / schema / table<br/>row filters + column masks<br/>lineage, tags, audit log"]
        DQ["Data quality engine<br/>expectations, thresholds<br/>quarantine + scorecards"]
        MDM["Identity resolution<br/>member and provider MPI<br/>survivorship rules"]
    end

    subgraph ORCH["Orchestration"]
        AF["Airflow<br/>cross-system DAGs, SLAs<br/>backfill and replay"]
        JOBS["Databricks Workflows<br/>task graphs inside the platform"]
    end

    subgraph SERVE["Serving tier"]
        SQLW["SQL warehouse<br/>BI concurrency, result cache"]
        SEM["Semantic layer<br/>certified metrics, conformed dims"]
        PBI["Power BI<br/>certified datasets, RLS"]
        FS["Feature store<br/>point-in-time correct features"]
        MLF["MLflow<br/>model registry and lineage"]
        API["Data product APIs<br/>low-latency reads"]
        SHARE["Delta Share<br/>external partner access"]
    end

    SNOW["Snowflake<br/>where it is the incumbent<br/>or the consumption standard"]

    BATCH --> LAND
    CDC --> LAND
    STREAM --> BRONZE
    FILE --> LAND
    LAND --> BRONZE

    BRONZE --> SILVER
    SILVER --> GOLD

    MDM --> SILVER
    DQ -.-> BRONZE
    DQ -.-> SILVER
    DQ -.-> GOLD
    UC -.->|"governs every object"| LAKE

    AF --> JOBS
    JOBS --> LAKE

    GOLD --> SQLW
    GOLD --> SEM
    SEM --> PBI
    SILVER --> FS
    GOLD --> FS
    FS --> MLF
    GOLD --> API
    GOLD --> SHARE
    GOLD -->|"governed replication"| SNOW
```

---

## The layers, and what each one is actually for

The same flow with the scale it ran at, so the layer boundaries are read against real volume rather
than in the abstract:

```mermaid
flowchart LR
    SRC["22 source systems<br/>claims, clinical, member,<br/>provider, pharmacy, reference"] --> LAND["Landing<br/>as-received, immutable<br/>replay source"]
    LAND --> BR["Bronze<br/>typed, append-only<br/>full history"]
    BR --> SV["Silver<br/>canonical + SCD2<br/>bi-temporal"]
    SV --> GD["Gold<br/>marts + measures<br/>certified"]
    GD --> BI["BI<br/>2,000+ users<br/>30-min latency"]
    GD --> REG["Regulatory<br/>as-of snapshot"]
    SV --> ML["ML and GenAI<br/>point-in-time features"]
    PIPE["50+ production pipelines<br/>99% reliability<br/>4M claims records/day"] -.->|"move data between layers"| BR
    PIPE -.-> SV
    PIPE -.-> GD
    VOL["30TB under management<br/>3M members<br/>3x growth absorbed at -30% cost"] -.-> LAND
```

That is the architecture the layer contract is enforced against. The right-hand column below is the
part that gets pull requests rejected.

| Layer       | Contract                                                                                        | What lives here                                                                                  | What must never happen here                                                   |
| ----------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| **Landing** | Byte-for-byte as received, immutable, partitioned by receipt date                               | X12 files, HL7v2 messages, CDC change files, extracts                                            | No transformation. This is your replay source and your audit answer.          |
| **Bronze**  | Typed, append-only, source-shaped, full history                                                 | One table per source object, plus `_ingested_at`, `_source_file`, `_batch_id`, `_is_late`        | No business logic, no dedup, no joins across sources.                         |
| **Silver**  | Conformed canonical model, deduplicated, SCD2 on slowly changing attributes, terminology mapped | Member, claim header and line, provider, encounter, enrollment span, authorization               | No report-specific logic. If only one dashboard needs it, it belongs in gold. |
| **Gold**    | Business-ready, documented, certified, SLA-bound                                                | Star schemas, measure tables, HEDIS numerators and denominators, HCC gap tables, PMPM aggregates | No undocumented metric. Every column has an owner and a definition.           |

The medallion split earns its keep when something breaks, which it will. It is there for exactly one
reason: replay. A claims vendor changed a field's meaning without warning, and because bronze kept
full history and landing kept the raw file, the fix was the silver transform plus a replay instead
of an eighteen-month re-extract from the vendor. That one incident paid for the extra storage
several times over, and it is the argument against collapsing the layers whenever someone proposes it.

The discipline that is hardest to hold is the silver/gold boundary. Teams under delivery pressure
push report logic into silver because it is faster this week. Six months later silver is a mart and
nobody can tell what the canonical definition of an eligible member month is. This is enforced at
design review: a silver pull request that encodes a single consumer's rule gets rejected.

---

## Ingestion: four patterns, not one

```mermaid
flowchart LR
    subgraph P1["Batch - daily and monthly"]
        A1["Source extract"] --> A2["Watermark<br/>high-water mark per table"] --> A3["Merge into bronze<br/>idempotent on business key + batch"]
    end
    subgraph P2["CDC - near real time"]
        B1["Transaction log"] --> B2["Change stream<br/>I/U/D with sequence"] --> B3["MERGE into bronze<br/>ordered by LSN"]
    end
    subgraph P3["Streaming - events and HL7v2"]
        C1["Kafka topic"] --> C2["Structured Streaming<br/>Auto Loader / readStream"] --> C3["Append to bronze<br/>exactly-once via checkpoint"]
    end
    subgraph P4["Flat file and SFTP - legacy"]
        D1["SFTP landing"] --> D2["Arrival contract<br/>manifest, count, checksum"] --> D3["Parse + quarantine<br/>then append to bronze"]
    end
```

All four are idempotent by design, and that is a standard rather than a recommendation. In
healthcare, reprocessing is a given: a retroactive eligibility change, a claim adjustment, a vendor
resend of the same file with a new name. If a rerun double-counts, PMPM is wrong and the actuaries
stop trusting the platform. Idempotency means a MERGE on a stable business key plus a batch
identifier, never a blind INSERT.

The flat-file and SFTP pattern is the one people underestimate — a mistake made first-hand here too.
In most payer and provider estates it is still the largest volume of inbound data by file count. The
work that makes it reliable is unglamorous, and the first version was written first-hand: an arrival
contract per feed stating the expected filename pattern, cadence, record count tolerance and
checksum, enforced before a single row is parsed. An early assumption that the failed loads were a
transformation problem cost weeks of tuning transforms before the arrivals got a look. Roughly 70%
of the failed-load incidents cut since came from the contract, not the code. On one platform that
work took pipeline reliability to **99%** and cut failed-load incidents **70%** at **4M claims
records per day**.

### Late-arriving and retroactive data

Bi-temporality is not a modelling preference imported into healthcare. The domain forces it. A
member's eligibility for January can change in April. A claim adjudicated in March can be adjusted
in August. The platform has to answer two different questions — what is true now, and what was
believed on the date the report was filed — a lesson that landed the hard way, when a quality team
asked for a filed HEDIS rate to be reproduced and it could not be.

So it is modelled bi-temporally in silver: an effective date range for the business fact and a
separate system load timestamp. Gold marts for operational use read the current view; gold marts for
regulatory submission read as-of the submission snapshot date. This is now a floor rather than a
design option, and a silver model without it does not get through review. Skip it and a filed rate
cannot be reproduced six months later, which is an audit finding, not an inconvenience.

---

## Orchestration: Airflow above, native workflows inside

```mermaid
flowchart TD
    AF["Airflow<br/>enterprise control plane"] --> S1["Sensor: file arrival contract met"]
    S1 --> S2["Trigger ingestion workflow"]
    S2 --> DBX["Databricks Workflows<br/>bronze to silver to gold task graph"]
    DBX --> DQG["Quality gate<br/>expectations evaluated"]
    DQG -->|"pass"| PUB["Publish + refresh semantic layer<br/>mark data product fresh"]
    DQG -->|"fail hard rule"| HOLD["Hold publication<br/>page the domain on-call<br/>last good version stays live"]
    DQG -->|"fail soft rule"| WARN["Publish with warning flag<br/>scorecard updated"]
    PUB --> NOTIFY["SLA clock stopped<br/>consumers notified"]
    HOLD --> RUNBOOK["Runbook: diagnose, fix, replay from bronze"]
```

The split is deliberate. Airflow owns anything that crosses systems: waiting on an SFTP drop,
calling a vendor API, coordinating a Snowflake load after a Databricks publish, gating an external
submission. Databricks Workflows or Data Factory own the task graph inside the platform, where they
have native retry, cluster reuse and lineage.

Running two orchestrators sounds like a smell, and it has had to be defended in review more than
once. It is a knowingly accepted trade. One orchestrator for everything means either Airflow
micro-managing Spark tasks it cannot see inside, or a platform-native scheduler trying to be an
enterprise job control system. So there is a boundary rule, and teams are held to it: Airflow owns
dependencies between systems, the platform scheduler owns dependencies inside one system. When a
team cannot say which side of that line their DAG sits on, the design is not ready.

The hold-on-failure behaviour matters more than the gate itself, and this is a place where the
position changed. The first version shipped a gate that warned and published anyway, because holding
a publication felt like making the platform the problem. Within two months consumers were ignoring
the flag entirely. It was changed to hold publication and leave the last good version live — a late
dashboard instead of a wrong one — and the flag started meaning something.

---

## Unity Catalog as the governance plane

One catalog sits above all compute rather than a permission model per engine. It is the most
consequential decision in the architecture, taken to the solution approval board directly, and the
one defended most often in design review. It was written up as an ADR to stop defending it from
memory — the full version is in [`adr-template.md`](adr-template.md).

> **Pattern — Unity Catalog governance plane:** One catalog owns grants, row filters, column masks,
> tags, lineage and the audit log across every engine, so there is a single answer to who can access
> a table and who did.

| Capability                | How it is used in healthcare                                                                                                                                                   |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Three-level namespace** | `catalog` per environment and legal entity, `schema` per domain, so domain ownership is visible in the object name.                                                            |
| **Row filters**           | Restrict a line of business, a state, or a client's rows on shared tables. One table serves many tenants without physical copies.                                              |
| **Column masks**          | Mask or hash direct identifiers for analysts who need the cohort but not the member. Clear text stays available to the few roles that need it.                                 |
| **Lineage**               | Table and column level, captured automatically. Answers "what feeds this HEDIS measure" without a maintained spreadsheet.                                                      |
| **Tags**                  | `pii`, `phi`, `sensitive_diagnosis`, `regulatory_submission`, `retention_7y`. Policies and scans key off tags, not table names.                                                |
| **Audit log**             | Every query against PHI, with identity, object and time. This is the evidence an auditor asks for, and it is produced by using the platform rather than by a separate control. |
| **Delta Share**           | External partner access without copying data out or standing up an SFTP feed.                                                                                                  |

The practical payoff of column masks and row filters is that copies stop being made. The inherited
estate had the old pattern: a de-identified mart for analysts, a full mart for the clinical team,
a client-specific mart per tenant — four physical copies drifting apart, and a monthly meeting about
which was right. They were replaced with policy-based access on one set of tables. The Data
Governance Office and its operating model were built to enforce it across **12 domains**, and that
is what took data quality from **68% to 91%** at a **98% regulatory audit pass rate**.

An honest limit: fine-grained policy on shared tables makes performance less predictable than a
purpose-built physical mart. Row filters are evaluated per query. For the handful of extremely
latency-sensitive operational reads, a narrow gold table is still materialized — with the reason
documented, so it is a decision rather than a drift.

<!--
> 🖼 **Figure 2 — The platform as one governed plane.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** that governance is a single vertical plane spanning every layer and every engine, not
>   a permission model repeated per tool — the point Mermaid's left-to-right layout cannot carry.
> - **Contains:** a wide layered poster. Four stacked horizontal layers across the full width,
>   bottom to top, each carrying its contract line and its own volume annotation on the right edge:
>   _Landing — as-received, immutable, partitioned by receipt date; 22 source systems inbound_;
>   _Bronze — typed, append-only, full history; 30TB under governed management_; _Silver —
>   canonical, SCD2, bi-temporal, terminology-mapped; 3M members_; _Gold — marts, measure tables,
>   certified, SLA-bound; 30-minute latency, down from 6 hours_. A left-hand vertical band labelled
>   _Ingestion_ split into four lanes — Batch, CDC, Streaming, File/SFTP with arrival contracts —
>   annotated _50+ production pipelines, 99% reliability, 4M claims records/day_. A right-hand
>   vertical band labelled _Serving_ split into lanes — SQL warehouse, semantic layer, Power BI
>   (_2,000+ users_), feature store, MLflow, Delta Share, data product APIs. A small corner note:
>   _3x data volume growth absorbed at 30% lower infrastructure cost_. A tall vertical column
>   overlaying the full height of all four layers, visually in front of them, labelled _Governance
>   plane — one catalog, three-level namespace, row filters, column masks, tags, column-level
>   lineage, query-level audit log_. A separate narrower box to the right of Gold labelled
>   _Snowflake — consumption only, publication step, no transformation_ with a one-way arrow into it
>   and a small "✗" on any arrow leaving it. A thin bottom strip labelled _Orchestration — Airflow
>   across systems, native workflows within_.
> - **Style:** clean enterprise architecture poster, flat vector, muted blue tones for the layers, a
>   single contrasting accent for the governance column so it visibly spans everything, legible at
>   1600px wide, light background, no vendor logos.
> - **File:** `images/lakehouse-governed-plane.png`
> - **Size:** 1600×900
-->

---

## Databricks, Snowflake, or both

This is the question that comes up most often, and in the current role it is the one to answer —
approver on platform selection for the programs governed here. The honest caveat is that the
choice is frequently already made, in which case the useful question is not which one but
what each one should own. Here is how the decision actually goes.

| Dimension          | Databricks lakehouse                                                               | Snowflake                                                                                 |
| ------------------ | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Strongest at**   | Large-scale transformation, streaming, ML and GenAI on the same data, open formats | SQL analytics, concurrency for many BI users, operational simplicity, data sharing        |
| **Governance**     | Unity Catalog across clouds and engines, column-level lineage                      | Strong RBAC, masking policies, row access policies; governance scoped to Snowflake        |
| **Format**         | Delta Lake on your own object storage. Other engines can read it.                  | Proprietary internal format; Iceberg tables narrow the gap but change the operating model |
| **ML path**        | Native: MLflow, feature store, notebooks, GPU compute in the platform              | Possible via Snowpark and partners; heavier lifting for deep learning and LLM work        |
| **Team fit**       | Python, Scala, Spark, engineering-led                                              | SQL-first, analyst-led, smaller platform team                                             |
| **Cost behaviour** | Cheaper at scale for heavy transformation; needs real cluster discipline           | Predictable per-warehouse cost; expensive if ungoverned auto-scaling is left on           |

**When Databricks is the primary platform.** Heavy transformation over tens of terabytes,
streaming ingestion, and ML or GenAI workloads that need the same governed data as BI. Also whenever
multi-cloud is real, because Unity Catalog gives one governance plane across Azure and AWS and Delta
on object storage means the data is not locked behind one engine.

**When Snowflake is the primary platform.** A SQL-first organization with a small platform
team, a large analyst population, and no significant ML ambition in the next two years. Snowflake
gets a team to a good governed warehouse faster, with fewer ways to build it badly. If the main
workload is concurrent BI on curated data and the engineering bench is thin, Databricks gives
capability the organization cannot yet operate.

**When both run deliberately.** More often than architecture purists would like, and usually for a
sound reason. Snowflake is the incumbent consumption layer with hundreds of established BI
connections and a trained analyst community. Ripping it out buys a migration project and no business
outcome. So Databricks owns ingestion, transformation and ML through gold; curated gold tables
replicate into Snowflake for BI consumption. One place where transformation logic lives, one place
where analysts connect.

What makes that work is a standard set and enforced here: **transformation happens in exactly one
engine.** The failure mode of a two-platform estate is not cost, it is two sets of business logic.
That lesson came from an estate where some gold tables were built in Spark and others in Snowflake
SQL, which produced two definitions of a member month and a standing monthly reconciliation meeting.
So the rule was written down: replication into Snowflake is a publication step, never a second
transformation stage. Any new logic on the Snowflake side of that boundary is a design review
failure, and pull requests have been rejected over it. It is the single most useful one-line
standard written here, because it is unambiguous — a reviewer does not need extra judgement to apply
it.

> **Pattern — single transformation engine:** Business logic is built in exactly one engine;
> replication to any other platform is a publication step, never a second place metrics get defined.

**Where Microsoft Fabric fits.** Fabric has become a real third option, and the same
one-engine standard decides where it belongs. It fits when the organization is already
deep in Microsoft 365 and Power BI, the analyst population lives in that stack, and OneLake plus
Direct Lake removes an import-and-refresh step that was genuinely costing people time. The shape to
run is the mirror of the Snowflake pattern: Databricks (or Fabric's own Spark) owns transformation
to gold on OneLake Delta, and Fabric/Power BI is the governed consumption surface over it — one
transformation engine, OneLake as the shared store, Purview carrying lineage and sensitivity labels
across both. The remaining caution is treating Fabric as the primary transformation engine for a
heavy, multi-cloud, 30TB-plus workload: the capacity model and the cross-cloud governance story are
less proven there than Unity Catalog on Databricks, so the workload — not the vendor
relationship — decides, and that decision goes into an ADR so the next reviewer inherits the
reasoning rather than the preference.

---

## Serving: the gold layer and the semantic contract

The serving tier is where most lakehouse programs lose the business — this one included on the first
attempt. The data was right, the dashboards still disagreed, because every BI author had
re-implemented the metric. Fixing that was a semantic-layer problem, not a pipeline problem.

```mermaid
flowchart LR
    GOLD["Gold marts<br/>star schemas + measure tables"] --> SEM["Semantic layer<br/>certified metric definitions<br/>conformed dimensions<br/>one place per measure"]
    SEM --> CERT["Certified datasets<br/>row-level security applied"]
    CERT --> DASH["Executive dashboards"]
    CERT --> SELF["Self-service workspaces<br/>2,000+ users"]
    GOLD --> EXTRACT["Regulatory extracts<br/>as-of snapshot"]
    GOLD --> FEAT["Feature pipelines<br/>point-in-time correct"]
    SEM -.->|"same definition"| FEAT
```

Three rules make self-service safe at that scale.

**One definition per measure, in one place.** Member months, PMPM, risk score, HEDIS numerator and
denominator, network adequacy — each defined once in the semantic layer. BI authors consume the
measure; they do not rebuild it. When finance and quality disagree about a number, the conversation
is about the definition, not about whose SQL is right.

**Certification is a visible state.** A dataset is certified, or it is a sandbox, and the user can
tell at a glance. Analysts are allowed to build uncertified things — that is how good ideas start.
They are not allowed to put uncertified things in an executive deck without the label.

**Features read the same definitions as reports.** A model trained on a feature that means something
different from the report of the same name will be unexplainable in production. The feature store
derives from the same semantic definitions, with point-in-time correctness so a training set never
sees a value that was not known at the prediction timestamp. Training on the current eligibility
flag instead of the as-of flag is the most common target leak in healthcare models, and it
makes a model look excellent in validation and useless in production.

---

## Design decisions and trade-offs

Each row is a call made on this architecture, and the last column is what was accepted in exchange.

| #   | Decision                  | Options considered                                                  | What was chosen and why                                                                                                                                                      | What it costs                                                                                                                                              |
| --- | ------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Table format              | Delta Lake, Iceberg, Hudi, Parquet only                             | **Delta Lake.** ACID MERGE, time travel for audit, best-supported path with Unity Catalog, mature `OPTIMIZE`/`Z-ORDER`/liquid clustering.                                    | Tighter coupling to Databricks for write workloads. Mitigated by open format on your own storage and UniForm for Iceberg readers.                          |
| 2   | Layering                  | Medallion, warehouse-style staging/core/mart, one-big-table         | **Medallion.** Replay from bronze is the property that saves you during an incident; also maps cleanly onto domain ownership.                                                | Three physical copies: more storage and more compute per record. Storage is cheap; the replay capability is not.                                           |
| 3   | Governance plane          | Unity Catalog, cloud-native IAM only, third-party catalog           | **Unity Catalog.** One permission and lineage model across clouds and engines; audit log is an artifact of use, not a side project.                                          | Platform lock-in on governance. Deliberate: a governance plane per engine is the worse outcome. See [`adr-template.md`](adr-template.md) for the full ADR. |
| 4   | Canonical model in silver | FHIR-native, canonical relational, source-shaped only               | **Canonical relational, with FHIR as an interface shape.** Analytics on deeply nested FHIR resources is slow and hard to write.                                              | A mapping layer to maintain in both directions. Covered in [`healthcare-interoperability.md`](healthcare-interoperability.md).                             |
| 5   | Streaming scope           | Stream everything, stream nothing, stream selectively               | **Selective.** Stream HL7v2 clinical events, eligibility and operational events. Keep claims on batch or CDC.                                                                | Two ingestion paradigms to operate. Streaming claims adds cost and complexity for a business that reconciles daily anyway.                                 |
| 6   | Orchestration             | Airflow only, platform-native only, both                            | **Both, with a hard boundary.** Airflow across systems, native scheduler within.                                                                                             | Two tools to run. The boundary rule is what keeps it from becoming a mess.                                                                                 |
| 7   | Identity resolution       | Deterministic rules, probabilistic matching, vendor MPI             | **Deterministic first, probabilistic for the remainder, with a stewardship queue.** Deterministic matches are explainable, which matters when a match decision affects care. | Residual manual review. Fully automated probabilistic matching is unacceptable when a false merge joins two members' clinical histories.                   |
| 8   | Dedup and history         | Overwrite current state, SCD2 everywhere, SCD2 selectively          | **SCD2 on attributes that drive measures** — eligibility, plan, PCP assignment, provider contract status. Current-state only elsewhere.                                      | More complex joins. Mandatory: without it you cannot reproduce a filed regulatory number.                                                                  |
| 9   | Cost control              | Autoscale and hope, fixed clusters, workload-tiered compute         | **Workload-tiered.** Job clusters with instance pools for pipelines, serverless SQL warehouses for BI, spot for non-SLA backfills, photon where it pays.                     | Ongoing tuning effort. This is where **30%** infrastructure cost reduction came from while absorbing **3x** data growth.                                   |
| 10  | Multi-tenant client data  | Catalog per client, schema per client, row filters on shared tables | **Catalog per client where contracts demand isolation; row filters where they do not.** Contractual isolation requirements beat architectural elegance.                      | Some duplicated pipeline definitions across catalogs. Parameterized and templated to keep one codebase.                                                    |

---

## Lessons learned

**Build the data quality layer before the third pipeline, not the thirtieth.** Retrofitting
expectations across 50 pipelines is dull, expensive work that could have been a template. The
quality framework should be part of the pipeline scaffold a team gets on day one.

**Treat terminology and reference data as a product with an owner.** Twice a platform has delivered
on time and then lost credibility over code-system drift: an ICD-10 annual update applied in one
mart and not another, a local lab code mapped to two different LOINC codes. It presents as a data
quality problem and it is really an ownership gap.

**Do not let the semantic layer lag the gold layer.** If gold tables ship and certified measures
arrive two quarters later, analysts will have already built their own, and you will spend longer
deprecating shadow definitions than you would have spent building the real ones.

**Size the platform team for operations, not for the build.** This is a staffing mistake made here
and then corrected in the capacity plan. 50+ production pipelines across 22 source systems generate
a steady operational load — vendor file changes, retroactive restatements, schema drift. Staffing
for the build left a build-sized team that moves on at go-live and a platform that degrades quietly.
The run team is now sized before the build plan is approved, and its lead named at design review
rather than at handoff.

---

## Related

- [`multi-cloud-landing-zone.md`](multi-cloud-landing-zone.md) — the foundation this platform
  deploys onto
- [`data-mesh-and-data-products.md`](data-mesh-and-data-products.md) — the ownership model above the
  gold layer
- [`healthcare-interoperability.md`](healthcare-interoperability.md) — FHIR, HL7v2 and X12 ingestion
  into bronze
- [`rag-and-graphrag-platform.md`](rag-and-graphrag-platform.md) — the AI platform that consumes
  gold
- [`adr-template.md`](adr-template.md) — how these decisions get recorded

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
