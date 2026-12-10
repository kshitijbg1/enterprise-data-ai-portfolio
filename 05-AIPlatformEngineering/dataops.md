# AI Fails on Data Problems Far More Often Than on Model Problems

**Every AI incident investigated in healthcare has traced back to data: a late file, a silently
changed schema, a duplicated claim batch, a reference table nobody owned. The model was fine. The
pipeline underneath it was not.**

**Challenge** — Every AI incident investigated traces back to data — a late file, a changed schema,
a duplicated batch, a reference table nobody owned — not to the model.

**Industry problem** — Healthcare data arrives late, adjusts for months and mutates schema silently,
so pipelines not built to re-run safely quietly corrupt the numbers downstream of them.

**Approach** — Enforce DataOps as operational engineering: idempotent and replayable pipelines,
quality tested in the path with consequences, freshness and completeness as owned SLOs, and AI
applied to the platform itself through the ETKL framework.

**Standard pattern** — DataOps on idempotent, replayable pipelines with in-path data quality gates
and freshness and completeness SLOs.

**Outcome** — Data quality rose from 68% to 91% at a 98% regulatory audit pass rate across 50+
pipelines, with analytics latency cut from 6 hours to 30 minutes (career outcome).

DataOps is the unglamorous discipline that makes AI possible. It is pipeline engineering with
operational rigour applied: pipelines that can be re-run safely, data quality tested in the path
rather than reported on afterwards, freshness and completeness as service levels with owners, and an
on-call rotation that treats a stale table as a production incident.

The engineering quality standards and the environment handoff criteria in this file are owned work.
Writing them, chairing the architecture review board that applies them, and blocking pipelines at
handoff for failing them is the only reason anyone takes the criteria seriously. The estate
behind them is 50+ production pipelines across 12 domains, built and run by four leads and their
teams across three geographies. The ETKL framework at the end of this file was designed in role, and
the first mapping prototype built before it became something the team maintains.

The result, in practice: **50+ production data pipelines** across **30TB+ under governed
management**, data quality from **68% to 91%** at a **98% regulatory audit pass rate** across **12
domains**, analytics latency from **6 hours to 30 minutes**, self-service analytics for **2,000+
users** at 30-minute latency, pipeline reliability to **99%** with failed-load incidents down
**70%** at **4M claims records per day**, and **140 hours per month** of manual reconciliation
eliminated.

> **Provenance.** These are career outcomes from platform and delivery work. The standards
> below are written generically and contain no client systems, proprietary code, or PHI.

## Pipeline design standards

These are the non-negotiables enforced at design review. They were not written in one sitting; each
one was added after something broke without it, and there is a nameable incident behind every line below.

### Idempotency

Running a pipeline twice with the same input must produce the same result. Not "roughly the same" —
the same. This is first on the list because it is the one that cost the most: a duplicate 837 batch
inflated paid amounts, the numbers reached a financial report, and the reconciliation to prove what
had happened took longer than the fix. The pattern required ever since:

- Every record carries a deterministic business key. For claims that is payer-assigned claim ID plus
  line number plus adjustment sequence, not a surrogate key the pipeline generated.
- Loads are `MERGE` on that key, never `INSERT`. Delta Lake makes this cheap.
- Every batch carries a `source_batch_id` and a watermark. Re-processing a batch id replaces its
  rows; it does not add to them.
- No `current_timestamp()` in a transformation that affects output values. It makes a run
  irreproducible. Capture ingestion time once at the boundary and carry it.

> **Pattern — Idempotent, replayable pipelines:** Deterministic business keys, MERGE-on-key loads
> and immutable, append-only bronze make a re-run reproduce its result exactly and let months of
> history be rebuilt on demand.

### Replayability

You will need to re-run three months of history. Plan for it before you need it.

- Keep raw landed data immutable and partitioned by source and arrival date. Bronze is append-only
  and never corrected in place; corrections happen in silver.
- Transformations must be pure functions of their inputs plus a declared parameter set. If a run
  depends on what was in the target table at the time, it cannot be replayed.
- Delta time travel is the audit answer, not the replay answer. For replay you need the raw files.
- Test replay on a schedule. A replay path that has not been exercised in six months does not work.

### Late-arriving data

In healthcare, late is normal. Claims adjust for months. Lab results land days after the encounter.
Eligibility is retroactive.

- Separate event time from ingestion time on every record, and partition on event time for
  analytics, ingestion time for operations.
- Define a restatement window per domain and publish it. Claims restate for 90 days; after that a
  change is an exception requiring review. Getting each domain to commit to a published number was
  harder than implementing it, and it did more for consumer trust than any reliability fix.
- Aggregates over a restating window must be recomputed, not incrementally patched. Incremental
  patching of restating data is the single most common source of numbers that do not tie out.
- Mark records that arrived outside the window so downstream users can see them.

### Schema evolution

- Additive changes — a new nullable column — are allowed automatically and logged.
- Breaking changes — a type change, a dropped column, a renamed field, a semantic change to an
  existing column — require a contract version bump and a consumer notice period. The semantic
  change is the dangerous one, because nothing technical detects it.
- Enforce at the boundary with explicit schemas. Schema inference in production ingestion is how a
  numeric field becomes a string and a sum becomes a concatenation.
- Contracts are versioned files in Git with an owner, and CI fails a producer change that breaks a
  declared contract.

### Slowly changing dimensions

Healthcare reference data changes constantly and history matters for every retrospective
calculation. Get this wrong and HEDIS measures, risk scores and network adequacy all become wrong in
ways that are hard to see.

| Entity                              | Type                    | Why                                                                         |
| ----------------------------------- | ----------------------- | --------------------------------------------------------------------------- |
| Member enrollment and eligibility   | Type 2                  | Continuous-enrollment logic in HEDIS needs the spans, not the current state |
| Provider demographics and specialty | Type 2                  | Network adequacy and attribution are as-of-date questions                   |
| Provider contract and fee schedule  | Type 2                  | Repricing must use the schedule in force on the service date                |
| Plan and benefit design             | Type 2                  | Benefit accumulators depend on the plan year in force                       |
| Code sets: ICD-10, CPT, HCPCS       | Type 2, effective-dated | Codes retire. A 2019 claim must map with 2019 codes                         |
| Member contact details              | Type 1                  | No analytic value in history                                                |

The rule to apply: if any calculation asks "what was true on the service date", the dimension is
Type 2. This lesson came from the wrong side — retrofitting Type 2 onto a provider dimension that had
been Type 1 for two years was data archaeology, and some history was simply gone. It is now a
question asked in every design review, before the model is drawn.

## Data quality testing in the pipeline

A quality dashboard that reports yesterday's problems is a report, not a control. That distinction
is the whole design: moving the tests into the pipeline path and giving them consequences is where
most of the movement from 68% to 91% data quality came from.

> **Pattern — Data quality gates in the path:** Checks run inline with fail, quarantine and
> block-publish consequences, so data quality is an enforced control rather than an after-the-fact
> report.

```mermaid
flowchart LR
    SRC["Source<br/>837 / 835 / 834 / HL7 / FHIR"] --> LAND["Land raw<br/>immutable, partitioned"]
    LAND --> V1{"Structural<br/>checks"}
    V1 -->|fail| HALT["Halt batch<br/>page on-call"]
    V1 -->|pass| BRONZE["Bronze"]
    BRONZE --> V2{"Record-level<br/>expectations"}
    V2 -->|fail row| QUAR["Quarantine<br/>with reason code"]
    V2 -->|pass| SILVER["Silver<br/>conformed"]
    SILVER --> V3{"Aggregate and<br/>reconciliation checks"}
    V3 -->|breach| BLOCK["Block publish<br/>hold prior version"]
    V3 -->|pass| GOLD["Gold<br/>data products"]
    QUAR --> TRIAGE["Steward triage<br/>and re-submit"]
    TRIAGE --> BRONZE
    GOLD --> CONS["Analytics, BI,<br/>ML, AI retrieval"]
```

### The quarantine versus fail decision

This is the judgment call that separates a usable pipeline from one that pages nightly and one
that publishes garbage. Both sides have been a lived experience. This is the decision table to hand
to a new lead:

| Failure class            | Example                                                                  | Action                  | Why                                                                       |
| ------------------------ | ------------------------------------------------------------------------ | ----------------------- | ------------------------------------------------------------------------- |
| Structural               | File unparseable, wrong record count in trailer, unexpected segment      | **Fail the batch**      | The file is not what it claims to be. Nothing downstream is trustworthy   |
| Referential, high impact | Claim references a member ID not in enrollment                           | **Quarantine the row**  | Usually a timing issue. One bad row should not block 4M good ones         |
| Value-level              | Invalid ICD-10 code, service date in the future, negative allowed amount | **Quarantine the row**  | Fixable by a steward, isolated impact                                     |
| Completeness             | Batch is 40% smaller than the 30-day trailing median                     | **Block publish**       | Data is valid but incomplete. Publishing it makes every metric wrong      |
| Reconciliation           | Claim counts or paid totals do not tie to the source control report      | **Block publish**       | A financial report will be built on this                                  |
| Distributional           | A diagnosis category jumped 3x week over week                            | **Alert, do not block** | Often real — a coding policy change or an outbreak. Needs a human to look |

Two principles underneath it. **Quarantine protects throughput; blocking protects trust.** And
**quarantine is only legitimate if someone works the queue.** A quarantine table with months
of unexamined rows in it on one estate is silent data loss — worse than a failure, because a
failure gets noticed. That is why environment handoff is gated on quarantine queue _age_, not just on
volume, and why the steward who works the queue is named in the handoff document.

Thresholds are set per domain from trailing behaviour, not picked from intuition. Start loose,
observe for a month, tighten. Setting them from intuition once trained people to
ignore the alerts through false positives, and getting that attention back took longer than setting
the thresholds properly would have.

## Freshness and completeness SLOs

Quality scores are a lagging indicator. SLOs are what consumers actually depend on, so they are what
gets published per data product.

> **Pattern — Freshness and completeness SLOs:** Each data product publishes freshness and
> completeness as owned service levels with an error budget, measured on the data itself rather than
> on whether the job ran.

| SLO            | Definition                                                                  | Example target               |
| -------------- | --------------------------------------------------------------------------- | ---------------------------- |
| Freshness      | Age of the newest event in the product, at the p95 of observations          | Claims analytics: 30 minutes |
| Completeness   | Share of expected sources landed for the period                             | 100% of 22 feeds by 06:00    |
| Accuracy       | Share of records passing the domain expectation suite                       | 91% and rising               |
| Reconciliation | Variance against the source control total                                   | Under 0.1% on paid amount    |
| Availability   | Share of scheduled windows where the product met freshness and completeness | 99%                          |

Freshness measured as a p95 of event age, not as "the job ran", is the change that matters, made
after a green dashboard sat next to an empty table for most of a day. A job can succeed and
publish nothing. Measuring the data rather than the pipeline is how that gets caught.

<!--
> 🖼 **Figure 1 — The data product scorecard consumers actually see.** _(image to generate)_
>
> - **Type:** dashboard mock — **all numbers illustrative and synthetic, labelled as such on the
>   figure**
> - **Shows:** that every data product publishes its own freshness, completeness, accuracy and
>   reconciliation status with a named owner, so a consumer can tell whether to trust a figure
>   before they build on it.
> - **Contains:** a table-style scorecard, one row per data product down the left — Claims
>   analytics, Member enrollment and eligibility, Provider network, Risk adjustment, HEDIS and Stars
>   quality, Population health. Columns: **Owner** (role name only, no people), **Freshness** (event
>   age p95, against target, with a green / amber / red pill), **Completeness** (sources landed,
>   e.g. "22 of 22 by 06:00"), **Accuracy** (expectation pass rate with a small trend arrow),
>   **Reconciliation** (variance against the source control total, against a 0.1% threshold),
>   **Availability** (share of scheduled windows met), **Quarantine queue** (open rows and
>   oldest-row age), **Status** (Published / Holding last good version / Blocked). One row shown
>   amber on freshness and one shown "Holding last good version" with a staleness banner, to make
>   the degraded states visible. A left sidebar showing an error-budget bar per product, one of them
>   visibly burnt down with a note "feature work stopped". Prominent caption: "Illustrative
>   synthetic values. Not production data."
> - **Style:** clean enterprise data-quality scorecard, flat vector, muted blue and grey tones with
>   amber and red reserved for breach and hold states, generous whitespace, legible at 1600px wide,
>   light background, no vendor logos, no client or product names.
> - **File:** `images/data-product-scorecard-mock.png`
> - **Size:** 1600×900
-->

When an image in this file is ready it replaces its whole spec block with
`<p align="center"><img src="images/data-product-scorecard-mock.png" alt="Data product scorecard, illustrative" width="900"></p>`.

Every SLO has a named owner in the domain, a consumer-visible status, and an error budget. Burn the
budget and feature work stops until reliability work lands — a rule enforced against the team's own
delivery commitments more than once, which is the only test of whether the rule is real. Getting
analytics latency from 6 hours to 30 minutes was not one clever optimisation; it was an SLO, an
error budget, and eight months of removing the things that burned it.

## Orchestration standards

Airflow for the lakehouse pipelines, Azure Data Factory where the estate was Azure-native and the
work was movement-heavy. Which one a team picks matters little; what matters is that the standards below
hold either way, because those are what make a pipeline someone else can operate at 3am.

- **One DAG per data product, not per table.** The DAG boundary should match the ownership boundary.
  Cross-product dependencies are declared through datasets, not by reaching into another team's DAG.
- **Tasks are idempotent and parameterised by the logical run date.** No task reads the wall clock.
- **Sensors have deadlines.** An unbounded sensor on an SFTP drop is a slot leak that eventually
  stalls the whole scheduler. Every wait has a timeout and a defined action on timeout.
- **No business logic in the orchestrator.** Airflow decides _when_ and _in what order_. Databricks
  or the warehouse decides _what_. Logic in a DAG cannot be unit tested and cannot be replayed
  outside Airflow.
- **Retries only for transient faults.** Retrying a data quality failure three times produces three
  identical failures and a delayed page. Classify the error, then decide.
- **Backfill is a first-class, rate-limited path.** A backfill that saturates the cluster and
  starves the daily load turns one problem into two.
- **Dependencies are data-aware.** Trigger on dataset readiness, not on a clock offset from the
  upstream job. Clock-offset chaining is how a 20-minute upstream delay becomes a six-hour
  downstream one.
- **Lineage is emitted, not drawn.** Pipelines publish lineage to Unity Catalog as a side effect of
  running. A lineage diagram maintained by hand is wrong within a month.

## Incident response and on-call for data

Data teams resist on-call, and then an executive finds a wrong number in a board deck — a meeting
worth avoiding. The compromise negotiated with the leads: on-call covers data product SLOs, not
every job failure. That boundary is what made it acceptable to the engineers and sufficient for the
business, and it has held.

**Severity is defined by consumer impact, never by which job failed.**

| Severity | Definition                                                                                    | Response                                    |
| -------- | --------------------------------------------------------------------------------------------- | ------------------------------------------- |
| Sev 1    | A regulatory submission, financial report, or clinical-facing product is wrong or unavailable | Page immediately, exec comms within an hour |
| Sev 2    | A data product has breached freshness or completeness SLO                                     | Page during business hours, consumer notice |
| Sev 3    | Quarantine volume above threshold, or a non-SLO pipeline failed                               | Ticket, next business day                   |
| Sev 4    | Distributional alert needing a look                                                           | Backlog, weekly review                      |

Practices that made the biggest difference:

- **Publish status to consumers, automatically.** Most of the pain in a data incident is analysts
  building on data they do not know is broken. A visible freshness and completeness status per
  product removed more escalations than any reliability fix.
- **Hold the last good version.** If today's load is bad, consumers see yesterday's good data with a
  staleness banner. They do not see a partial load. This is why blocking publish beats publishing
  incomplete data.
- **Blameless review on every Sev 1 and Sev 2, with a control as the output.** These are chaired to
  close only when a review has produced a new automated test. Not a note to be careful, not a
  training reminder — a control. Failed-load incidents dropping 70% was the accumulation of roughly
  thirty such controls, not one clever fix, and that is the honest shape of reliability work.
- **Runbook per data product, owned by the domain.** Written by the people who built it, tested by
  someone who did not.

## Environment handoff criteria and engineering standards

A pipeline does not reach production because it works on the developer's laptop. These are the
criteria enforced at handoff, alongside the design review that precedes it. They are
deliberately a checklist rather than a judgment call, because a judgment call made under release
pressure is not a control.

**Code standards.** Transformations in version control, peer reviewed. Parameterised, no hardcoded
environment values, no credentials in code — managed identities and secret scopes only. Unit tests
on transformation logic with synthetic fixtures. Static analysis and secret scanning in CI. PySpark
and SQL to a published style standard.

**Data standards.** Explicit schema contract with a named owner. Expectation suite covering
structure, referential integrity, value domains and completeness. Idempotent and replayable, with
replay demonstrated. Reconciliation against a source control total defined and passing. Lineage
emitted to the catalog. Classification and access policy registered in Unity Catalog, with PHI
columns tagged and masking applied.

**Operational standards.** Freshness, completeness and accuracy SLOs published with an owner.
Alerting wired to the on-call rotation and tested. Runbook written and reviewed. Cost per run
measured and inside the budget for the data product — see
[cost governance](../06-AIFinOps/cost-governance-model.md). Rollback and last-good-version behaviour
verified.

The handoff is a gate with a checklist and a sign-off, run as part of the architecture review board.
It was unpopular for a quarter. The argument that won was a staffing one: without the gate,
production debugging becomes a permanent line in the run budget, paid by the team's best engineers.
The 98% regulatory audit pass rate is downstream of this checklist more than of anything else here,
because the evidence an auditor asks for is exactly what the handoff makes a pipeline produce.

## AI-assisted data quality and the ETKL framework

Two places where applying AI to the data platform itself paid off.

**AI-assisted data quality monitoring.** This one was asked for after an incident, not from a roadmap.
Rule-based expectations catch what you thought to check. They do not catch the thing nobody
anticipated: a provider's coding pattern shifting, a feed that is still arriving but with a quietly
narrower population, a field that is populated but no longer meaningful. Learned baselines on key
distributions flag those as anomalies for a steward to review. Deliberately advisory, never blocking
— a model blocking a regulatory submission is an unacceptable risk. Its job is to direct human
attention, and that is where most of the 68% to 91% movement on data quality came from in the later
stages.

**ETKL — Extract, Transform, Knowledge, Learn.** Classical ETL ends at Load. The expensive part of
onboarding a new client's data was never the load; it was understanding the source. Hundreds of
undocumented tables, names like `CLM_ADJ_RSN_CD_3`, and a tribal-knowledge mapping exercise that
took weeks of analyst time.

- **Extract** — land the source as-is, immutably.
- **Transform** — conform to the canonical model.
- **Knowledge** — build a semantic layer over source metadata, sample values, and code-set
  references. Use LLMs to propose field mappings to the canonical healthcare model with a confidence
  score and a rationale, infer relationships from value overlap and cardinality, and generate
  candidate lineage and documentation. A human SME approves or corrects every mapping. The output of
  the correction is a better prior for the next client.
- **Learn** — feed production behaviour back. Which mappings were corrected and how. Which pipelines
  consistently need the same optimisation. Which quality rules fire and which never do.

The acronym reads Extract, Transform, Knowledge, Learn, but the work happens in a different order —
you land, then understand, then conform. The flow as it actually runs:

```mermaid
flowchart LR
    SRC["Undocumented source<br/>hundreds of tables,<br/>names like CLM_ADJ_RSN_CD_3"]
    EX["Extract<br/>land as-is, immutable"]
    KN["Knowledge<br/>semantic layer over metadata,<br/>sample values, code sets"]
    PROP["LLM proposes mappings<br/>+ confidence + rationale"]
    SME{"SME reviews<br/>every mapping"}
    TR["Transform<br/>conform to canonical model"]
    GOLD["Gold data products"]
    LN["Learn<br/>corrections, rule hit rates,<br/>recurring optimisations"]
    CAN["Canonical healthcare<br/>data model"]

    SRC --> EX --> KN --> PROP --> SME
    SME -->|approved| TR --> GOLD
    SME -->|corrected| LN
    GOLD --> LN
    CAN --> KN
    LN -.->|"better prior for the<br/>next onboarding"| PROP
```

This cut new-client data onboarding from **10 weeks to 2**. The gain was almost entirely in
Knowledge. Mapping discovery went from a blank page to a reviewed draft, and review is far faster
than discovery.

Now the limits, because this is the piece of the work that draws the most interest, and setting
expectations beats defending them.

**Human approval cannot be removed.** The model proposes mappings confidently and is wrong often
enough to matter. A wrong mapping on a diagnosis field is a clinical data error, not a defect
ticket. The confidence score orders the SME's queue; it is not a gate, and it must never become one.

**It only works with a strong canonical model to map _to_.** Without one you get fast, confident
mappings into a target nobody agrees on, and the speed makes the mess bigger. The canonical model is
the expensive prerequisite, and most organisations asking about ETKL do not have one yet.

**Learn was the weakest leg.** Correction feedback genuinely improved proposals within a domain, but
it needs volume to earn its machinery, and the pipeline-optimisation half never got past advisory
suggestions. A rebuilt ETKL would keep Knowledge as it is and cut Learn back to one thing: a
reviewed library of corrected mappings per source archetype. That is where the gain came from.

**It does not touch the hard part of a bad source.** ETKL reads structure and values. It cannot tell
that a field is populated but was abandoned by the business three years ago, or that two codes mean
the same thing to one department and different things to another. That knowledge exists only in
people, and the two-week figure still includes time with them.

## Where this connects

- [LLMOps and ModelOps](llmops-and-modelops.md) — the AI delivery pipeline this feeds.
- [Observability and monitoring](observability-and-monitoring.md) — the data layer of AI monitoring.
- [Infrastructure cost optimization](../06-AIFinOps/infrastructure-cost-optimization.md) — the cost
  side of Databricks and Snowflake pipeline operation.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
