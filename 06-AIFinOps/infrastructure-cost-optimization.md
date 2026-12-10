# The Most Expensive Thing in an AI Platform Is a GPU Doing Nothing

**Idle reserved GPU capacity is the single largest category of waste measured in AI
infrastructure. Not read about. Measured, on an hourly utilisation chart of a real platform, and it
was almost entirely the result of sizing for peak and never revisiting it.**

**Challenge** — Compute, storage and orchestration sized for peak and never revisited leaves idle
reserved capacity as the largest category of waste in an AI and data platform.

**Industry problem** — Capacity gets benchmarked for peak, reserved with headroom and never looked
at again, so diurnal workloads run far below their reservation while the bill stays a single line
item nobody owns.

**Approach** — Measure utilisation hourly and apply right-sizing, scheduling, batching, caching
and cluster, warehouse and storage lifecycle policies enforced as code.

**Standard pattern** — Right-sizing and reserved-vs-on-demand discipline: scale to real duty cycle,
commit only to the optimised floor.

**Outcome** — Infrastructure cost down 30% while absorbing 3x data volume growth, a GPU right-sizing
lever behind AI platform run-rate cost down 40%, roughly $400K annually (career outcome).

The pattern is consistent, and this platform followed it exactly. A team benchmarks peak concurrency,
reserves capacity to serve it with headroom, and ships. Traffic turns out to be strongly diurnal
with a sharp morning peak, so average utilisation sits far below the reservation. Nobody looks
again, because the platform is working and the bill is a single line item nobody owns. Here, that
not-looking went on longer than it should have.

The same pattern repeats on the data side with different names: clusters with no auto-termination,
warehouses sized for the worst query, nightly pipelines feeding dashboards nobody opens, and a
storage tier that has never had a lifecycle policy.

The result, in practice: **infrastructure cost down 30% while absorbing 3x data volume growth** on
an enterprise platform, **15% cloud and infrastructure spend reduction** in a prior role, and GPU
right-sizing as one of the four levers behind **AI platform run-rate cost down 40%, roughly $400K
annually**.

This is direct accountability rather than an observation about other people's estates. FinOps cost
accountability across compute, storage and orchestration sits with this role, against a $12M annual
budget. The hourly GPU telemetry was pulled in role when the bill stopped matching the story being
told about it, the cluster and warehouse policies that enforce most of this page written, and the
four teams who implemented it led while the data platform absorbed 3x volume growth.

> **Provenance.** These are career outcomes from platform and FinOps work. Settings and
> thresholds below are illustrative reference values, not client configuration.

## GPU right-sizing and utilisation

### Measure the right thing first

Most GPU cost decisions are made on the wrong metric, including the ones signed off for the
first year of this platform.

- **GPU utilisation percentage is misleading.** It can read high while memory-bound and
  throughput-poor. Measure tokens per second per GPU, and queue wait time, alongside it.
- **Average utilisation over a day hides the problem and the opportunity.** Plot it hourly for a
  fortnight. The shape tells you whether you need scheduling, right-sizing, or a smaller warm floor.
- **Separate the warm floor from the elastic tier in reporting.** The floor is a deliberate quality
  decision with a fixed cost. The elastic tier scales with volume. Blending them makes both
  unmanageable.
- **Memory is usually the binding constraint, not compute.** A model that barely fits leaves compute
  idle. Right-sizing often means a different accelerator class, not fewer of the same one.

<!--
> 🖼 **Figure 1 — Reserved GPU capacity against actual hourly utilisation.** _(image to generate)_
>
> - **Type:** diagram (chart mock)
> - **Shows:** the gap between what was reserved and what was used, which is the finding that
>   started the GPU work.
> - **Contains:** two stacked panels sharing a 24-hour x-axis, both marked illustrative; the upper
>   panel titled "Before" with a flat horizontal dashed line labelled "reserved capacity" and a
>   filled area curve of actual GPU-seconds beneath it, showing a sharp two-hour morning peak that
>   nearly touches the line, a smaller afternoon bump, and a long flat overnight trough; the
>   whitespace between the line and the curve shaded and annotated "paid for, not used"; the lower
>   panel titled "After" with a lower dashed line labelled "warm floor at the diurnal baseline", a
>   small step up annotated "scheduled pre-warm ahead of the 9am peak", the trough annotated "batch
>   and embedding work moved here", and a marker at 03:00 reading "the hour that started the
>   review"; a side legend listing the levers applied between the two panels.
> - **Style:** clean enterprise chart mock, flat vector, muted blue and grey tones with one amber
>   accent for the wasted band, legible at 1600px wide, light background, no vendor logos, axis
>   values visibly synthetic.
> - **File:** `images/gpu-utilisation-vs-reservation.png`
> - **Size:** 1600×900
-->

### The levers, in order of what they returned

| Lever                                                    | What it does                                          | Honest trade-off                                                                                  |
| -------------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Resize the warm floor to the real diurnal baseline       | Removes capacity held for a peak that lasts two hours | Cold-start risk on an unexpected spike. Mitigate with scheduled pre-warm, not with a bigger floor |
| Scheduled scale-up ahead of known peaks                  | Capacity arrives before the traffic                   | Needs predictable traffic. It was predictable to the hour                                         |
| Move non-interactive work to batch and off-peak          | Fills the trough instead of growing the peak          | Requires classifying workloads by real latency need                                               |
| Right-size the accelerator class per model               | Stop running a small model on a large GPU             | Benchmarking effort per model. Worth it for anything high-volume                                  |
| Fractional GPU for embedding and dev workloads           | Several small workloads per GPU                       | Not for latency-sensitive interactive serving                                                     |
| Preemptible or spot for batch                            | Large discount on interruptible work                  | Needs checkpointing and retry. Never for interactive serving                                      |
| Commit to a baseline, burst on demand                    | Discount on the predictable portion                   | Over-committing is worse than not committing. See [cost governance](cost-governance-model.md)     |
| Consolidate low-traffic models onto a multi-model server | Many idle endpoints become one busy one               | Cold-load latency on first hit per model                                                          |

The two at the top of that list were most of the GPU saving, and neither required new technology.
They required someone to look at an hourly utilisation chart and ask why capacity was reserved at
3am. The question took an afternoon, and the answer was that the number had
been set during a load test eighteen months earlier and nobody owned revisiting it. That
chart now sits in the weekly engineering report, because no written policy moved capacity as fast as
the chart did.

> **Pattern — GPU right-sizing:** Capacity is sized to the real diurnal baseline from hourly
> utilisation, with scheduled pre-warm for peaks, rather than reserved for a peak that lasts two
> hours.

**The counterintuitive one:** for spiky low-volume workloads, a hosted provider at per-token pricing
is frequently cheaper than owned capacity, even at a higher unit price, because you pay nothing for
the trough. This reversed an earlier decision. The case for owned capacity had rested on
unit price; moving several low-volume use cases off owned GPUs onto hosted endpoints through the
gateway dropped the bill. Owned capacity wins on sustained high volume. Know which one you
have before you buy, and be willing to change the call once you do.

## Inference batching and concurrency tuning

- **Continuous batching on by default.** It groups requests at the token level rather than the
  request level and lifts throughput severalfold on interactive traffic for a modest p50 latency
  cost. The single highest-value serving setting, and it is off by default in more stacks than it
  should be.
- **Set per-request concurrency and output limits alongside it.** Without them, one long generation
  occupies a batch slot and starves everything behind it.
- **Tune max batch size against your latency SLO, not against throughput.** Larger batches are more
  efficient and raise p99. Find the batch size where p95 is still inside budget, then stop.
- **Provider batch APIs for everything non-interactive.** Substantially cheaper per token, latency
  measured in hours. Evaluation runs, corpus embedding, chart abstraction, bulk claim screening.
  Moving the evaluation harness to batch was free money.
- **Separate interactive and batch serving pools with priority and preemption.** Sharing a pool
  means a batch job degrades interactive latency, and the fix people reach for is more capacity.

## Serverless versus provisioned

The decision that gets made once and never revisited, which is how it becomes expensive.

|                      | Serverless wins                         | Provisioned wins                |
| -------------------- | --------------------------------------- | ------------------------------- |
| Traffic shape        | Spiky, intermittent, unpredictable      | Sustained, predictable baseline |
| Utilisation          | Below roughly 40% of a provisioned unit | Above roughly 60% sustained     |
| Latency tolerance    | Can absorb cold start                   | Needs consistent p95            |
| Operational capacity | Small team, no platform engineers       | Platform team exists            |
| Cost shape           | Pay per use, scales to zero             | Fixed, amortised over volume    |

The practical rule: **start serverless, move to provisioned when sustained utilisation would
exceed about 60%, and re-check quarterly.** Both directions happen. A use case that grew into
provisioned capacity can shrink back out of it, and nobody ever looks. The quarterly re-check
is a standing agenda item for exactly that reason.

This is the decision as run here, and the third branch is the one teams forget exists:

```mermaid
flowchart LR
    W["Workload"] --> Q1{"Sustained<br/>duty cycle?"}
    Q1 -->|"below ~40%"| Q2{"Latency<br/>sensitive?"}
    Q1 -->|"above ~60%"| PROV["Provisioned<br/>own the capacity,<br/>commit to the floor"]
    Q1 -->|"in between"| RECHECK["Stay serverless,<br/>re-check next quarter"]
    Q2 -->|"yes, interactive"| HOST["Hosted per-token<br/>through the gateway,<br/>pay nothing for the trough"]
    Q2 -->|"no, deferred"| BATCH["Provider batch API<br/>or spot and preemptible"]
    PROV --> REV["Quarterly review<br/>both directions"]
    HOST --> REV
    BATCH --> REV
    RECHECK --> REV
```

> **Pattern — Reserved vs on-demand:** Provisioned capacity for a sustained, predictable baseline;
> serverless or hosted per-token for spiky and low-duty-cycle work, re-checked quarterly in both
> directions.

This applies identically to Databricks SQL warehouses, Snowflake warehouses, and model serving
endpoints. The arithmetic is the same: compare the provisioned unit cost against metered usage at
your actual duty cycle, and make sure you are using the real duty cycle rather than the one from the
capacity plan.

## Caching tiers

Caching is the cheapest optimisation available and the most commonly skipped. Four tiers, each
cheaper than the one below it.

| Tier                          | What it caches                                        | Typical return                                                     |
| ----------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------ |
| Exact response cache          | Identical query plus identical context, tenant-scoped | Large on assistant traffic. Query repetition is high               |
| Semantic response cache       | Near-identical queries above a similarity threshold   | Extends the hit rate. Tighten the threshold conservatively         |
| Prompt prefix cache           | The stable system and policy portion of the prompt    | Large and nearly free. Requires stable-to-variable prompt ordering |
| Retrieval and embedding cache | Query embeddings and retrieval result sets            | Removes redundant embedding and vector-search calls                |

Rules learned the hard way:

- **Cache keys include the tenant and the bundle version.** Tenant scoping is a compliance control.
  A shared cache without it is a cross-tenant data leak. Bundle versioning prevents serving
  yesterday's behaviour after a release.
- **Invalidate on corpus change.** A cached answer grounded in a document that has since changed is
  a stale-but-plausible answer, which is the hardest failure mode to detect.
- **Semantic caching needs a tight threshold and a quality check.** A near-miss served from cache is
  a wrong answer. In a benefits context, a wrong answer about coverage has consequences. A lower
  hit rate is the better trade.
- **Monitor the hit rate as a first-class metric.** A prompt change that breaks prefix caching looks
  exactly like an unexplained cost spike, and it is the most common cause of one.

> **Pattern — Caching:** Exact, semantic, prompt-prefix and retrieval caches cut cost hardest on
> repetitive assistant traffic, keyed by tenant and bundle version so they stay a compliance-safe
> optimisation.

## Databricks cost control

Most Databricks waste is cluster lifecycle, not query efficiency.

**Cluster policies, enforced, not suggested.** Policies are the control that makes everything else
stick, a lesson that landed only after a quarter of asking politely in a standards document. They
constrain: maximum node count and instance families, mandatory auto-termination, mandatory
cost-allocation tags, no all-purpose clusters for scheduled jobs, and runtime version floors.
Enforced through policy-as-code in Terraform, as described in
[the Kubernetes and IaC page](../05-AIPlatformEngineering/platform-on-kubernetes.md).

**Job clusters for jobs, all-purpose clusters for people.** Running scheduled work on an all-purpose
cluster costs materially more per unit of work. This is the most common single misconfiguration and
the easiest to fix.

**Auto-termination on everything interactive, aggressively.** A 20-minute idle timeout on
development clusters. Longer timeouts are a convenience that costs more than the convenience is
worth, and nobody defends them once they see the number.

**Autoscaling with a sane floor.** Min workers of 1 or 2, not 8. Spark jobs that need 8 workers will
scale to 8 workers. The floor is what you pay during every idle moment.

**Photon and serverless where the workload suits them.** Photon's higher per-DBU cost is more than
repaid on scan-heavy SQL and ETL; it is not repaid on UDF-heavy Python. Benchmark the actual job
rather than assuming either way. Serverless SQL warehouses win on spiky BI traffic — the 2,000+
self-service users had bursty query patterns that suited serverless well — and lose on sustained
high-concurrency load.

**Spot or preemptible workers for fault-tolerant batch, on-demand for the driver.** A spot driver
loses the whole job. Mixed-mode clusters are the default here.

**File sizing and compaction.** The small-file problem is the most expensive data-engineering defect
there is: a table with hundreds of thousands of small files spends most of its query time on
metadata and listing. Optimise and compact on a schedule, target file sizes in the hundreds of
megabytes, and turn on auto-optimise for streaming writes.

**Z-order and liquid clustering on the columns people actually filter by.** Clustering on a column
nobody filters on costs compute and returns nothing. Derive the column list from query history, not
from the data model. Liquid clustering where available, because it avoids the full-rewrite cost of
Z-order maintenance.

**Pipelines nobody consumes.** A query of the access logs during a storage review found scheduled
jobs feeding dashboards that had not been opened in six months. Publish the list of unconsumed data
products, then retire them with the owner's agreement rather than unilaterally, because the one
dashboard that mattered to a regulator will be on that list. This is unglamorous and it was a
meaningful share of the 30%.

## Snowflake cost control

**Warehouse sizing from the actual workload.** Snowflake scales up, not out, for a single query.
Oversizing a warehouse for one heavy nightly query means every small query that day runs on an
oversized warehouse. Split by workload class instead: a small warehouse for BI, a larger one for
ETL, a separate one for data science, each sized to its own profile.

**Auto-suspend aggressively.** 60 seconds for interactive BI warehouses. The default is far longer
and the idle time is pure cost. Re-resume is fast and the result cache survives suspension, which is
the fact that makes aggressive auto-suspend safe.

**Multi-cluster warehouses for concurrency, not larger warehouses.** A queue is a concurrency
problem. Scaling up a single cluster does not fix it and costs more.

**Result cache and materialised views.** The result cache is free and underused — identical queries
within 24 hours return at no compute cost, which rewards consistent query patterns in the semantic
layer. Materialised views for expensive repeated aggregations, with the maintenance cost measured,
because an MV over a frequently-updated table can cost more than the queries it serves.

**Clustering keys only where the data is large and the filter is consistent.** Automatic clustering
has an ongoing cost. On a table that is not large or is filtered inconsistently, it is a permanent
charge for nothing.

**Query optimisation where it pays.** Find the top 20 queries by credit consumption and fix those.
Typical findings: `SELECT *` on wide tables, joins missing a partition or cluster predicate,
unnecessary `DISTINCT`, window functions over unpartitioned sets, and transformations that should be
materialised once rather than recomputed per dashboard load. Twenty queries is usually most of the
bill.

**Storage, time travel and failsafe.** Time travel retention costs storage. 90 days on every table
is rarely needed. Set it per table class: short retention on reproducible derived tables, long on
raw landed data where it is the audit record.

## Storage lifecycle and tiering

- **Lifecycle policy on every storage account, from day one.** Hot for the current operating window,
  cool for the medium term, archive for the retention tail. Healthcare retention requirements are
  long and specific, which makes archive tiering both necessary and substantial.
- **The retention policy needs a named owner.** "Keep everything forever" is a decision made by
  nobody, and it is the most expensive default in the estate. Decide it per data class with legal
  and compliance, write it down, and automate it.
- **Delete intermediate and scratch data on a schedule.** Pipeline staging areas, failed-run output,
  old checkpoints. This accumulates invisibly and is pure waste.
- **Watch orphaned data.** Delta tables whose pipelines were retired, snapshots whose source is
  gone, dev datasets from a project that ended. An inventory-versus-catalog reconciliation finds
  these.
- **Compaction is a storage saving as well as a query saving.** Small files carry metadata overhead
  per file.

## Data egress

Usually small and occasionally a nasty surprise.

- **Cross-region reads are the common mistake.** Compute in one region reading storage in another is
  charged per gigabyte on every read, and it is easy to do accidentally during a migration.
  Colocate, or replicate deliberately.
- **Cross-cloud data movement is the expensive version.** The multi-cloud estate spanned Azure, AWS
  and GCP, and the right answer was to minimise movement rather than optimise it. Delta Share and
  Fabric external data sharing let consumers read in place instead of copying, which removes the
  egress and the stale-copy problem together.
- **BI tools extracting full datasets.** A dashboard pulling the whole table on every refresh,
  rather than pushing the aggregation down, generates both egress and compute cost. Push down the
  aggregation.
- **Egress for data sharing with partners.** Predictable and budgetable, but budget for it rather
  than discovering it.

## Orchestration cost

Small per unit and large in aggregate, because orchestration runs constantly.

- **Right-size the orchestration tier itself.** An Airflow deployment sized for peak DAG concurrency
  running 24/7 for a workload concentrated in a four-hour overnight window is waste.
- **Schedule away from peak.** Spreading jobs across the window instead of a 02:00 stampede lets the
  compute tier run smaller.
- **Kill failed retries fast.** A job retrying three times with exponential backoff on a cluster
  that stays warm between attempts pays for the waiting. Classify errors and fail fast on the ones
  retry cannot fix, as covered in [DataOps](../05-AIPlatformEngineering/dataops.md).
- **Sensors with deadlines.** An unbounded sensor holds a slot indefinitely and eventually forces
  the orchestration tier to be larger than it needs to be.
- **Retire the pipelines nobody consumes.** Same finding as above, and it is where orchestration,
  compute and storage savings compound on a single decision.

## How 3x volume growth landed at 30% lower cost

This is the number worth being asked about, because cost reduction during flat growth is easy and
cost reduction during 3x growth is not. The target was owned and the work sequenced in role. Where it came
from, in rough order:

1. **Storage tiering and lifecycle.** The largest single contributor. Most of a 3x volume increase
   is data that is rarely read, and it was all sitting in hot storage with no policy.
2. **File sizing and compaction.** Query compute fell substantially on the heavily-used tables
   because scans stopped being metadata-bound.
3. **Cluster lifecycle discipline.** Policies, job clusters, auto-termination, sane autoscaling
   floors. Unglamorous and immediate.
4. **Retiring unconsumed pipelines and data products.** Compute, storage and orchestration savings
   from one decision each.
5. **Warehouse and workload separation with aggressive auto-suspend.** Stopped BI queries running on
   ETL-sized compute.
6. **Query optimisation on the top consumers.** Twenty queries, most of the remaining bill.
7. **Commitment strategy on the predictable baseline.** Last, deliberately — commit only to what the
   optimised baseline actually needs, or you lock in the waste.

The sequencing is the lesson, and it is the part most worth getting right faster next time.
**Optimise before you commit.** Buying reserved capacity for an unoptimised workload locks in the
inefficiency for one to three years. It is the most common FinOps mistake around, and the push to
make it comes from people acting in good faith on a discount; resisting it is worth more than
any discount on the table.

<!--
> 🖼 **Figure 2 — Cost down 30% while volume grew 3x.** _(image to generate)_
>
> - **Type:** diagram (chart mock)
> - **Shows:** that the 30% reduction happened while the platform was absorbing three times the
>   data, which is the only version of the number worth quoting.
> - **Contains:** a dual-axis chart over a 24-month x-axis, marked illustrative; left axis monthly
>   infrastructure cost drawn as a solid dark line that rises early then declines to roughly 70% of
>   its starting point; right axis governed data volume in TB drawn as an accent line rising to
>   roughly 3x; seven numbered annotation markers placed along the cost line in the order given in
>   the list above, each with a two-word label (storage tiering, file compaction, cluster lifecycle,
>   pipeline retirement, warehouse separation, query tuning, commitments), with the commitments
>   marker deliberately last and captioned "optimise before you commit"; a corner stat block reading
>   "cost −30% · volume 3x — illustrative".
> - **Style:** clean enterprise chart mock, flat vector, muted blue and grey tones with one accent
>   colour for volume, legible at 1600px wide, light background, no vendor logos, axis values
>   visibly synthetic.
> - **File:** `images/cost-down-volume-up-trend.png`
> - **Size:** 1600×900
-->

## Where this connects

- [Token budgeting and model tiering](token-budgeting-and-model-tiering.md) — the model-side levers.
- [Unit economics](unit-economics.md) — how this infrastructure cost gets attributed.
- [Cost governance model](cost-governance-model.md) — commitment strategy, tagging and the review
  cadence.
- [Platform on Kubernetes](../05-AIPlatformEngineering/platform-on-kubernetes.md) — the runtime
  these settings apply to.
- [DataOps](../05-AIPlatformEngineering/dataops.md) — the pipeline standards behind the data-side
  savings.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
