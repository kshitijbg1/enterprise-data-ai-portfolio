# The Data Modernization Playbook

**Modernizations do not fail at the migration. They fail at reconciliation — the moment someone runs
the old report and the new report side by side and the numbers do not match.**

**Challenge** — Modernizations fail not at the migration but at reconciliation, when the old report
and the new report are run side by side and the numbers disagree.

**Industry problem** — Legacy warehouses, marts and custom ETL carry undocumented logic, and a
cutover cannot proceed until the new platform is proven to produce the same answers as the old one.

**Approach** — Choose a migration pattern per workload, sequence the work in waves, and prove
parity with automated three-grain reconciliation against tolerances agreed before parallel run.

**Standard pattern** — Modernization waves with a strangler-fig cutover and parallel-run
reconciliation against a frozen legacy reference.

**Outcome** — Across 14+ programs, new-client onboarding went from 10 weeks to 2 and analytics
latency from 6 hours to 30 minutes across 30TB (career outcome).

Led **14+** modernizations off legacy enterprise data warehouses, data marts and custom ETL
onto Databricks and Snowflake lakehouse platforms. Designed the target architectures, wrote the
first version of the reconciliation harness before handing it to the team to productise, made the
wave-sequencing calls, and ran the conversations where a business owner learns the number they
have reported for six years was wrong. The accelerators and reference designs that came out of it
cut solution design and development cycle time **40%** and are a large part of why the owned
portfolio grew from **$14M to $25M+** in twelve months.

The technical migration is the part that goes to plan. What decides the outcome is whether parity
can be proven, line by line — that the new platform produces the same answer as the old one — and
then whether the unavoidable differences can be explained. Every modernization that stalls, stalls
there, and the architect is the one who has to explain why.

So this playbook is weighted accordingly. The phases, the migration-pattern decision and the wave
plan get the space they need. Parallel run and reconciliation get more.

> **Provenance.** These are career outcomes across 14+ modernization programs. New-client data
> onboarding went from **10 weeks to 2 weeks**. Analytics latency went from **6 hours to 30
> minutes** across **30TB** of claims and clinical data. The reference architectures and
> accelerators behind it cut solution design and development cycle time **40%**. Nothing here
> reproduces a client system, schema, or data.

---

## Phases

```mermaid
flowchart TD
  P0[Phase 0 — Mobilize<br/>scope, baseline, access, team] --> P1
  P1[Phase 1 — Discover and profile<br/>source inventory, data profiling, lineage recovery] --> P2
  P2[Phase 2 — Design<br/>target architecture, canonical model, pattern decision, wave plan] --> P3
  P3[Phase 3 — Build the foundation<br/>landing zone, lakehouse, orchestration, governance, CI/CD] --> P4
  P4[Phase 4 — Migrate by wave<br/>ingest, transform, serve, test] --> P5
  P5[Phase 5 — Parallel run and reconcile<br/>dual-write, compare, explain, sign off] --> P6
  P6[Phase 6 — Cutover<br/>redirect consumers, freeze legacy] --> P7
  P7[Phase 7 — Decommission<br/>retire jobs, release licences, archive] --> P8
  P8[Phase 8 — Optimize<br/>cost, latency, reliability, self-service]
  P4 -.->|next wave| P4
  P5 -.->|variance unexplained| P4
```

| Phase                     | Duration (typical)           | Exit criteria                                                                                         |
| ------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------------------- |
| 0 Mobilize                | 2–3 weeks                    | Baseline measured and signed, access granted, wave-0 team in place                                    |
| 1 Discover and profile    | 3–5 weeks                    | Source inventory complete, profiling done, legacy logic recovered for wave 1                          |
| 2 Design                  | 3–4 weeks                    | Target architecture approved, canonical model decided, wave plan agreed, pattern per workload chosen  |
| 3 Foundation              | 4–8 weeks                    | Landing zone, lakehouse, orchestration, catalog and CI/CD live; one end-to-end pipeline in production |
| 4 Migrate (per wave)      | 6–12 weeks per wave          | Wave data products in the new platform, tests passing                                                 |
| 5 Parallel run (per wave) | 4–8 weeks per wave           | Reconciliation within tolerance, variances explained and accepted, business sign-off                  |
| 6 Cutover (per wave)      | 1–2 weeks                    | Consumers redirected, legacy writes frozen                                                            |
| 7 Decommission            | 2–4 weeks after last cutover | Jobs retired, licences released, archive verified and restorable                                      |
| 8 Optimize                | Continuous                   | Cost, latency and reliability targets met                                                             |

Phase 0 is the one teams skip, and skipping it once is a hard lesson. Without a measurement of the
legacy platform's latency, cost, failure rate and report-level numbers taken _before_ anything
changed, there is no credible way to claim the improvement actually delivered and no reference
point for reconciliation. Treat the signed baseline as a gate on Phase 1, not a Phase 0
deliverable that can slip. See [`business-case-and-roi.md`](business-case-and-roi.md).

---

## The migration pattern decision

Three patterns. Most programs need all three, chosen per workload, and the choice is recorded per
workload in writing before the wave starts. Picking one pattern globally is the most expensive
mistake available at this stage: a "refactor everything" decision can add two quarters to a program
because a third of the estate has logic nobody can restate.

| Pattern      | What you do                                                                                                                                       | Cost   | Risk                                                         | Payback                                   |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | ------------------------------------------------------------ | ----------------------------------------- |
| **Rehost**   | Move the workload with minimal change. Lift stored procedures to the new engine, keep the schema and logic.                                       | Low    | Low, short term. High, long term — you inherit the debt.     | Infrastructure savings only               |
| **Refactor** | Keep the logic and the output contract, rebuild the implementation to platform-native patterns (Delta Lake, Spark, dbt-style SQL, orchestration). | Medium | Medium — logic is preserved, so reconciliation is tractable. | Cost, latency, maintainability            |
| **Rebuild**  | Re-derive the business logic from requirements onto a new model. Output may legitimately differ.                                                  | High   | High — reconciliation becomes a redefinition exercise.       | New capability, correctness, self-service |

### When each is right

**Rehost** when the deadline is immovable (data centre exit, licence expiry, contract end), when the
workload is low-value and retiring anyway, or when the logic is undocumented and the business cannot
restate the requirement. In that last case, rehost to buy time, then refactor from a running
baseline.

**Refactor** when the logic is correct and the implementation is the bottleneck, when
reconciliation has to be provable, or when cost and performance are the drivers. This is the right
answer for most of the estate. Most of the 6-hour-to-30-minute improvement came from refactoring
decisions: replacing row-by-row procedural transforms with set-based Spark and Delta, removing
intermediate staging layers that carried no information, and partitioning on the actual query
predicates from the legacy query log rather than on load date, which is what the legacy platform did
and what everyone assumed was correct.

**Rebuild** when the output is known to be wrong, when the business definition has changed and the
legacy code encodes the old one, when you are consolidating marts with conflicting definitions
(there is no single legacy output to preserve), or when the capability does not exist in the legacy
estate at all — streaming, FHIR-based interoperability, ML feature serving.

**The rule to enforce hardest:** never rebuild and migrate in the same wave. The expensive lesson —
a wave where a definition change was approved mid-refactor, after which no variance could be
attributed to a cause and the parallel run turned into three weeks of argument. If a domain
genuinely needs a rebuild, refactor it first to prove parity, cut over, and _then_ rebuild
from a stable baseline.

### Decision aid

| If the workload is…       | …and the logic is…         | Pattern                               |
| ------------------------- | -------------------------- | ------------------------------------- |
| Critical, high-volume     | Documented and correct     | Refactor                              |
| Critical, high-volume     | Undocumented, authors gone | Rehost, then refactor                 |
| Critical                  | Known to be wrong          | Refactor to parity, cut over, rebuild |
| Low value, retiring soon  | Any                        | Rehost or retire outright             |
| Several conflicting marts | Conflicting by definition  | Rebuild on a canonical model          |
| Does not exist yet        | n/a                        | Build native                          |

And always ask the question nobody asks: **can this be retired instead?** In every modernization,
between 15% and 30% of legacy reports and jobs have no current consumer. Query logs and report
usage telemetry will tell you. Retiring is the cheapest migration there is.

---

## Source-system discovery and profiling

In healthcare the source estate is the hard part: claims adjudication systems, enrollment platforms,
provider data stores, EHR reporting databases with Clarity/Caboodle-style structures, lab and
pharmacy feeds, and a long tail of partner flat files.

**Inventory every source with:** owner, business domain, format (X12, HL7v2, FHIR, delimited,
fixed-width, database), volume, refresh cadence, arrival window, transport, retention requirement,
PHI classification, and the downstream consumers.

**Then profile the data itself, not the documentation.** This check list was built up over
fourteen programs, and grows after every one:

| Profile check                                          | Why it matters                                                                            |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| Null and blank rates per column                        | Columns the model treats as mandatory and the data does not                               |
| Cardinality and value distribution                     | Hidden enumerations, codes used outside the documented set                                |
| Key uniqueness and referential integrity               | Whether the documented primary key is actually unique                                     |
| Date ranges and future-dated records                   | Service dates in 2097, nulls encoded as 1900-01-01                                        |
| Duplicate detection on business keys                   | Claim restatements, member re-enrollment, provider duplicates                             |
| Late-arriving and restated records                     | Claims adjustments arriving 18 months later; this drives your SCD and reprocessing design |
| Code-set version drift                                 | ICD-10 and CPT changes across the history; a single mapping will not hold                 |
| Encoding, delimiter and line-ending variance           | Flat files that break on one partner's export                                             |
| Volume trend over 24 months                            | Capacity sizing and whether growth is being absorbed                                      |
| Row-count reconciliation against source control totals | Whether the legacy ingest was already losing rows                                         |

That last one has paid for itself repeatedly. Twice the legacy platform turned out to be silently
dropping records — which meant the new platform's "wrong" numbers during reconciliation were the
correct ones. The first time surfaced during parallel run and had to be explained under cutover
pressure. The second time surfaced in profiling, in week three, with no pressure at all. That
difference is why row-count reconciliation against source control totals belongs on the Phase 1 list
and not the Phase 5 one.

**Recover the legacy logic.** Refactor workloads need the business rules out of the old
code. The working order: read the code; extract the rules into a plain-language rule register;
have the domain owner confirm each rule; flag the rules nobody can explain. The rules nobody can
explain are either dead code or the most important thing in the system. Both outcomes are worth
knowing.

---

## The canonical model decision

The question: do you land everything on an enterprise canonical model, or do you keep source-shaped
silver layers and canonicalize only at the gold layer?

| Approach                                                                                                         | Fits when                                                                                                                                        | Cost                                                                                  |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| **Canonicalize early** — map every source into a canonical model at silver                                       | Many sources with overlapping entities (several claims systems, multiple enrollment feeds); strong central governance; consolidation is the goal | High upfront mapping cost; every new source needs a mapping; model changes ripple     |
| **Canonicalize late** — silver stays source-shaped and conformed, gold is canonical per data product             | Sources are heterogeneous, domains move at different speeds, onboarding speed matters                                                            | Logic repeats across gold products unless you are disciplined about shared transforms |
| **Hybrid** — canonical for the shared core (member, provider, claim, encounter), source-shaped for the long tail | Most real healthcare estates                                                                                                                     | Requires a clear rule for what belongs in the core                                    |

The hybrid wins most of the time, and it is the design decision in this document that most often
needs defending — usually to an enterprise architect who wants one canonical model and a steering
committee that wants onboarding speed. It is worth defending. The shared core entities — member,
provider, claim, encounter, and the terminology dimensions — are where conflicting definitions do
real damage, so canonicalize those and govern them hard. The long tail of partner feeds and
domain-specific extracts does not justify the mapping cost, and forcing it is what makes onboarding
take ten weeks.

**What actually got onboarding from 10 weeks to 2** was not the model choice on its own. It was
three things together: a hybrid model with a small, stable canonical core; a declarative,
metadata-driven ingestion framework so a new source is a configuration plus a mapping rather than
new code; and the ETKL approach — Extract, Transform, Knowledge, Learn — using LLMs and semantic
intelligence to propose schema mappings from source profiles and existing mappings, with a human
approving each one. The mapping proposal is the slow part of onboarding. Automating the proposal and
keeping the approval manual is where the time went.

Design decisions to close here, in writing:

- Grain and keys for every core entity. Surrogate keys, and how they survive reload.
- SCD strategy per dimension. Type 2 on member eligibility and provider affiliation is almost always
  required; be explicit about effective-dating and the as-of query pattern.
- Late-arriving and restated-fact handling. Claims adjustments are not an edge case in payer data.
- Terminology version management. One place, versioned, with an as-of lookup.
- Partition and clustering strategy, driven by the actual query predicates from the legacy query
  log.
- PHI classification and masking at column level, enforced in the catalog.

---

## Wave planning

Sequencing is by domain, and within that by risk. These calls get made in the
design phase, in writing, with the domain owners in the room — not because consensus is required but
because a wave order nobody has agreed to gets renegotiated in week six.

> **Pattern — modernization waves:** the estate moves in sequenced, bounded waves rather than a
> big-bang cutover, each wave small enough to build, reconcile and cut over before the next begins.

The first wave's job is not value. It is to prove the whole path works end to end.

**Wave 0 — thin slice.** One source, one transform chain, one consumer, through every layer of the
new platform including governance, CI/CD, monitoring and reconciliation tooling. Pick something
with a real business consumer but low blast radius. Wave 0 exists to find the integration problems
while they are cheap, and it has never failed to find several.

**Then sequence the real waves on four factors:**

| Factor             | Favours going early                                   | Favours going late                                                                       |
| ------------------ | ----------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| **Business value** | Domain is on the critical path for a stated objective | Nice-to-have reporting                                                                   |
| **Risk**           | Low regulatory exposure, tolerant consumers           | Regulatory submissions (HEDIS, Stars, risk adjustment, state reporting), financial close |
| **Dependency**     | Few upstream dependencies, self-contained             | Depends on core dimensions not yet migrated                                              |
| **Readiness**      | Logic documented, owner engaged, data profiled clean  | Undocumented logic, absent owner, dirty data                                             |

The order that holds up in payer estates, defended to more than one steering committee that wanted
the visible workload first: **core dimensions first** (member, provider, terminology), then **claims
and encounters**, then **enrollment and eligibility**, then **clinical and quality measures**, then
**finance and actuarial**, with **regulatory submission workloads last**. Regulatory goes last not
because it is unimportant but because its reconciliation tolerance is effectively zero, and every
lesson from the earlier waves should land before it is touched. Moving a quality-measure wave
earlier for political reasons, once, cost more in reconciliation effort than the goodwill was worth.

Keep waves to 6–12 weeks of build. Longer waves accumulate unmerged change and the parallel run
becomes unmanageable. At most two waves in build concurrently, and never two waves in parallel run
on overlapping data — a variance cannot be attributed, and an unattributable variance stops a
cutover.

```mermaid
gantt
  title Wave plan with parallel-run overlap, single domain-set example
  dateFormat YYYY-MM-DD
  axisFormat %b
  section Foundation
  Landing zone, lakehouse, CI/CD, recon harness :f1, 2026-01-05, 8w
  section Wave 0 thin slice
  Build                      :w0b, 2026-02-02, 4w
  Parallel run and reconcile :w0p, 2026-03-02, 3w
  Cutover                    :milestone, w0c, 2026-03-23, 0d
  section Wave 1 core dimensions
  Build                      :w1b, 2026-03-02, 10w
  Parallel run and reconcile :w1p, 2026-05-11, 6w
  Cutover                    :milestone, w1c, 2026-06-22, 0d
  section Wave 2 claims and encounters
  Build                      :w2b, 2026-05-11, 12w
  Parallel run and reconcile :w2p, 2026-08-03, 8w
  Cutover                    :milestone, w2c, 2026-09-28, 0d
  section Wave 3 quality and regulatory
  Build                      :w3b, 2026-08-03, 12w
  Parallel run plus month-end close :w3p, 2026-10-26, 10w
  section Decommission
  Funded, scheduled, owned   :d1, 2026-07-06, 24w
```

Read the overlap, because it is the point of the chart: a wave is in parallel run while the next
wave is in build, both platforms are billing for the whole of that overlap, and decommissioning runs
as its own funded track rather than as whatever is left at the end.

<!--
> 🖼 **Figure 1 — A modernization moving through waves.** _(image to generate)_
>
> - **Type:** animation (GIF/MP4), 6 beats, ~18 seconds, looping
> - **Shows:** that waves overlap, that both platforms run and bill during every parallel run, and
>   that the legacy estate only shrinks at decommission — not at cutover.
> - **Contains:** a fixed stage with the legacy estate as a block on the left and the lakehouse as a
>   block on the right, a cost strip along the bottom showing the two platforms' spend side by side,
>   and a wave rail across the top. Beat 1: foundation builds on the right, legacy at full size.
>   Beat 2: wave 0 flows left to right and enters parallel run — both blocks lit, cost strip shows
>   both bills, caption "both platforms billing". Beat 3: wave 0 cuts over; a slice of the legacy
>   block turns grey and is labelled "read-only, not retired"; wave 1 starts building. Beat 4: wave
>   1 in parallel run while wave 2 builds — two active lanes at once, caption "at most two waves in
>   build". Beat 5: decommission fires on the grey slices; they disappear and the cost strip's
>   legacy bar drops in a visible step, caption "the saving is in the shutdown". Beat 6: regulatory
>   wave enters parallel run with a longer bar labelled "a full reporting period plus month-end
>   close".
> - **Style:** clean enterprise motion graphic, flat vector, muted blue and grey tones with one
>   accent for the active wave, calm easing, legible at 1600px wide, light background, no vendor
>   logos.
> - **File:** `images/modernization-waves.gif`
> - **Size:** 1600×900
-->

---

## Parallel run and reconciliation

**This is where modernizations fail.** It is the section to keep if the rest were deleted, and the
place where an architect's own time goes on a program.

The governing principle: for every workload refactored, the new platform must produce the same
answer as the old one, and every difference must be explained and accepted by a named business owner
before cutover. Not "mostly matched." Explained. The first version of the three-grain
reconciliation harness was written by hand, on a program where spreadsheet reconciliation had
already collapsed in week three, then handed to the team to productise and reuse. It is now the
first thing built on a modernization, in Phase 3, alongside the foundation.

> **Pattern — parallel-run reconciliation:** old and new platforms run on identical inputs through
> parallel run, and no consumer cuts over until every variance is reconciled within an agreed
> tolerance against the frozen legacy reference.

### Set it up properly

Three set-up decisions, each a lesson learned the hard way:

1. **Freeze the legacy as the reference.** No logic changes to the legacy platform during parallel
   run. If the business needs a change, apply it to both, in the same window, documented. Unmanaged
   legacy drift is the fastest way to make reconciliation unanswerable.
2. **Run both on the same inputs.** Same source files, same cut-off timestamps, same as-of date. If
   the legacy ingests at 02:00 and the new platform at 02:30 and a late file lands at 02:15, a week
   goes to chasing a variance that is not a defect.
3. **Decide the comparison grain before you start.** A first serious reconciliation that compared
   report-level totals only, signed off clean, and then a month-end close surfaced two offsetting
   errors that cancelled at the total. Compare at three grains, every cycle.

### The three-grain comparison

| Grain         | What you compare                                                                               | Catches                                                                      |
| ------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **Row**       | Row-level hash or column-by-column compare on a keyed sample (or in full where volume allows)  | Transformation defects, type and precision differences, truncation, encoding |
| **Aggregate** | Measure totals by every reporting dimension — month, line of business, plan, provider, measure | Join fan-out, filter differences, double counting, missing partitions        |
| **Report**    | The actual output a consumer sees, run from both platforms                                     | Semantic-layer and presentation-layer differences, rounding, formatting      |

Row-level alone misses semantic drift. Report-level alone hides offsetting errors that cancel at the
total. All three, every cycle — that is not belt-and-braces, it is the minimum that holds up.

<!--
> 🖼 **Figure 2 — The reconciliation dashboard.** _(image to generate)_
>
> - **Type:** dashboard mock
> - **Shows:** that reconciliation is a continuously running, business-visible control with a
>   tolerance and a triaged variance register, not a spreadsheet exercise at the end of a wave.
> - **Contains:** a single dashboard screen titled "Wave 2 — claims and encounters, parallel run
>   cycle 18". Top row of four stat tiles: "Cycles clean in a row: 2 of 3 required"; "Row-grain
>   match: 99.998%"; "Aggregate-grain breaches: 3"; "Open variance items: 7". Middle: a three-row
>   strip labelled Row / Aggregate / Report, each with a 20-cycle pass-fail sparkline of coloured
>   squares, and the agreed tolerance printed on each row ("zero variance", "counts exact",
>   "explained variance only"). Right: a donut of the variance register by class — defect (new),
>   defect (legacy), intentional, timing, precision/type, non-deterministic — with counts. Bottom: a
>   table of five open variances with columns Variance ID, Measure, Grain, Class, Owner, Age in
>   days, one row highlighted as "defect (legacy) — business owner notified". Clear banner:
>   "Synthetic illustrative data."
> - **Style:** clean enterprise observability dashboard, flat vector, muted blue and grey tones with
>   one warm accent for breaches, legible at 1600px wide, light background, no vendor logos, no
>   client or system names.
> - **File:** `images/reconciliation-dashboard-mock.png`
> - **Size:** 1600×900
-->

### Tolerance

Set tolerance per workload, in writing, with the named business owner, before parallel run starts.
Retrofitting tolerance to the variance you happen to get is how credibility dies — a request that
arrives under cutover pressure and has to be refused.

| Workload class                            | Typical tolerance                                                                  |
| ----------------------------------------- | ---------------------------------------------------------------------------------- |
| Financial, payment, regulatory submission | Zero variance. Every cent and every record explained.                              |
| Operational reporting                     | Exact on counts and keys; small, explained variance acceptable on derived measures |
| Quality measures (HEDIS, Stars)           | Zero on numerator/denominator membership; the measure logic is certified           |
| Risk adjustment (HCC)                     | Zero on captured conditions and risk score inputs                                  |
| Exploratory analytics, ML features        | Distribution-level equivalence is enough; document the test                        |

### Variance triage

Every variance goes into a register and gets classified. Nothing gets waved through — not even under
date pressure, which is the only situation in which the rule matters.

| Class                 | Meaning                                                                               | Action                                                                                                    |
| --------------------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Defect (new)**      | The new platform is wrong                                                             | Fix, re-run, re-compare                                                                                   |
| **Defect (legacy)**   | The legacy platform was wrong — dropped rows, a stale mapping, a bug                  | Document, get business acceptance that the new number is correct, and tell the consumers _before_ cutover |
| **Intentional**       | A definition was deliberately changed                                                 | Must trace to an approved change request with an owner. If it does not, it is a defect.                   |
| **Timing**            | Different input cut-off or late arrival                                               | Fix the run alignment, not the code                                                                       |
| **Precision / type**  | Decimal scale, float vs decimal, rounding, date-time zone                             | Fix the target types; this is a real defect class, not noise                                              |
| **Non-deterministic** | Legacy used an unordered operation, a `ROWNUM`, or a tie-break that was never defined | Define the deterministic rule, get it approved, document the change                                       |

Run reconciliation **automatically, every cycle, with a dashboard the business can see.** Manual
reconciliation in spreadsheets does not survive week three; it fails at exactly that
point. Build the harness in Phase 3, alongside the foundation. Treating it as a Phase 5 activity is
the most common sequencing error in this playbook and the one most often needing correction on other
people's plans.

### Exit criteria for parallel run

- N consecutive clean cycles within tolerance. **Three** for operational workloads and **a
  full reporting period plus a month-end close** for financial and regulatory ones. The threshold
  started at one clean cycle and was raised after a cycle that passed cleanly and the next one did
  not.
- Variance register fully triaged, with zero open items in the defect classes.
- Named business owner sign-off per data product, recorded.
- Consumers notified of every accepted difference, with the reason, before cutover.

The hardest conversation in any modernization is the legacy-defect one: telling a business owner
that the number they have reported for six years was wrong. It is a conversation the architect
should not delegate. Have it early, have it with evidence, and have it before cutover.
Discovering it after cutover turns a platform win into a credibility loss, and the credibility is
harder to get back than the platform was to build.

---

## Cutover and decommissioning

### Cutover

Cut over by consumer, not all at once, in this order: internal analysts, then operational
reporting, then external and regulatory consumers. The sequence buys a forgiving audience first.

> **Pattern — strangler-fig:** consumers are redirected to the new platform one at a time while the
> legacy stays read-only behind them, so the old estate is strangled gradually rather than replaced
> in a single risky switch.

The checklist to sign off before a cutover proceeds:

- [ ] Parallel run exit criteria met and signed
- [ ] Consumers inventoried from query logs and report telemetry — not from the documented list,
      which is always incomplete
- [ ] Every consumer has a redirect path tested: connection strings, semantic-layer bindings,
      scheduled extracts, API endpoints, downstream partner feeds
- [ ] Access and entitlements mapped and granted in the new platform, verified by a sample of real
      users
- [ ] Monitoring and alerting live on the new path, with named on-call
- [ ] Legacy set to read-only on cutover, not deleted
- [ ] Rollback tested, not just written
- [ ] Hypercare window staffed, with a daily reconciliation run continuing through it

Keep the legacy read-only and keep running the reconciliation for at least one full reporting period
after cutover. The variance you did not catch shows up at month-end close.

### Decommissioning

Decommissioning is where the savings are, and it is the phase that gets dropped when the team moves
to the next wave. When it slips, the consequence is concrete: two platforms running and
a business case whose hard savings have not arrived, defended in a quarterly review. Without
decommissioning, the result is a second platform, not a replacement. Fund it as a named phase
with an owner and a date, and track the released spend against the business case line by line.

| Step                   | Detail                                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Confirm zero consumers | 30+ days of query logs showing no access, plus a written confirmation per owner                                                             |
| Stop the jobs          | Disable, do not delete, for 30 days                                                                                                         |
| Archive                | Export to cheap object storage in an open format (Parquet), with the schema, and **test a restore**. An untested archive is not an archive. |
| Retention mapping      | Healthcare retention requirements are long. Map each archived dataset to its requirement and record it.                                     |
| Release the spend      | Decommission the compute, release licences, cancel support contracts. Record the saving against the business case.                          |
| Record the decision    | An ADR per retired system: what it did, where the function went, where the archive is.                                                      |

The **30% infrastructure cost reduction while absorbing 3x data volume growth** came from
decommissioning and storage re-tiering as much as from the new platform's efficiency. That is the
most useful fact about modernization economics: the savings are in the shutdown, not the build.

---

## The legacy flat-file and SFTP problem

Every healthcare modernization hits this. Partners, clients and internal legacy
systems send delimited or fixed-width files over SFTP, on schedules that are approximate, with
formats that change without notice. Trying to modernize it away is a long detour before the obvious
conclusion: the partners will not change. Contain it instead.

The problems, specifically: arrival is unreliable (late, early, twice, or not at all, and zero-byte
files look like success); format drifts silently (a column added, a delimiter changed, an encoding
switched); many partners send no record count or checksum, so a truncated transfer is undetectable;
restated files arrive with yesterday's filename; and credentials, IP allowlists and SFTP endpoints
live on a server nobody owns.

The pattern that works:

```mermaid
flowchart LR
  P[Partner SFTP] --> L[Managed transfer<br/>to landing zone]
  L --> Q[Quarantine + validate<br/>name, size, encoding, schema, control totals]
  Q -->|pass| R[Raw immutable<br/>partitioned by receipt date + file id]
  Q -->|fail| A[Alert with owner<br/>+ reject folder]
  R --> B[Bronze<br/>idempotent load, dedup on file hash]
  B --> S[Silver<br/>conformed]
```

The controls that go in every time, several of which exist because of a specific production incident:

- **Land raw and immutable, partitioned by receipt timestamp and a file identity.** Never overwrite.
  You will need to reproduce what arrived, not what you parsed.
- **Idempotent ingestion keyed on file hash plus business key.** A re-sent file must not
  double-count. The arrival-contract and idempotency checks were written by hand on the first
  program that needed them, and this single control prevents the most common production incident in
  file-based ingestion.
- **Quarantine before load.** Validate filename pattern, non-zero size, encoding, column count,
  header/trailer, and control totals where available. Reject loudly with a named owner, not
  silently.
- **An expected-arrival calendar with absence alerting.** A file that never arrives is invisible
  unless you are watching for it. Missing-data incidents are harder to detect than bad-data ones.
- **Schema contract per feed with drift detection.** Fail the load on an unexpected change rather
  than inferring; infer-and-continue is how a changed column silently becomes nulls downstream.
- **Derive your own control totals** and reconcile them to the source system where one exists.
- **A standard onboarding template** so a new feed is configuration, not a project. This, plus the
  metadata-driven ingestion framework and the ETKL mapping proposals, is where **10 weeks became
  2**.

Longer term, give partners a better option: FHIR R4 bulk endpoints, Delta Share or Fabric external
data sharing for those who can consume them. Some will. Most will not, and the file path has to be
excellent regardless.

---

## Rollback plan

Write the rollback before the cutover and test it. A rollback plan that has not been executed in
a lower environment is a document, not a plan, and documents are plentiful.

| Scenario                                          | Trigger                                         | Rollback action                                                                      | Max time to recover |
| ------------------------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------ | ------------------- |
| New platform produces wrong numbers after cutover | Reconciliation breach or a consumer escalation  | Re-point consumers to the legacy read-only copy; resume legacy jobs                  | 4 hours             |
| New platform unavailable                          | Availability SLO breach                         | Failover to legacy; legacy jobs resume from last good watermark                      | 4 hours             |
| Bad transform deployed                            | CI gate missed, data test failure in production | Revert the code release; reprocess affected partitions from raw                      | 2 hours             |
| Source file corrupted and loaded                  | Quality rule breach                             | Quarantine the file, roll back the affected partitions via Delta time travel, reload | 2 hours             |
| Entitlement misconfiguration exposes data         | Access review or alert                          | Revoke at the group level, audit access logs, report per HIPAA obligations           | Immediate           |

What makes rollback actually possible, and the decision not worth reversing: **keep the legacy
running read-only, with its jobs disabled but restorable, for one full reporting period after
cutover.** That is the whole strategy in one line. Decommissioning early to claim the saving a
quarter sooner is a false economy, and a request to do it should be declined. Alongside it: immutable
raw and versioned tables, so Delta time travel makes partition-level rollback routine; watermarks
rather than wall-clock scheduling, so resuming the legacy picks up cleanly; and a named
decision-maker with a written trigger threshold, because under pressure the argument is about
whether to roll back, not how.

---

## Risk register

This register goes into a modernization pre-populated, rather than built from a blank page in week
one. Every entry is a thing that has happened on a program run or reviewed, and the owner column is
the one most teams leave empty.

| #   | Risk                                                         | Likelihood | Impact | Mitigation                                                                                                                            | Owner                 |
| --- | ------------------------------------------------------------ | ---------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| 1   | Reconciliation variance cannot be explained; cutover slips   | High       | High   | Automated three-grain reconciliation from Phase 3; tolerance agreed upfront; variance register triaged weekly                         | Delivery lead         |
| 2   | Legacy logic undocumented, original authors gone             | High       | High   | Rule register extracted in Phase 1 with domain-owner confirmation; rehost-then-refactor for the worst cases                           | Data architect        |
| 3   | Legacy platform defect found during parallel run             | Medium     | High   | Profile source control totals in Phase 1; escalate to the business owner immediately with evidence                                    | Domain owner          |
| 4   | Read-only access to source and legacy delayed                | High       | Medium | Request on day one in writing with a named approver; treat as a go/no-go for Phase 1                                                  | Program manager       |
| 5   | Source data quality worse than documented                    | High       | Medium | Full profiling in Phase 1; quality rules in-pipeline from wave 0; remediate upstream where possible                                   | Data engineering lead |
| 6   | Partner file format changes mid-programme                    | Medium     | Medium | Schema contracts with drift detection and fail-fast; quarantine pattern                                                               | Platform lead         |
| 7   | Scope creep — rebuild requests arrive inside a refactor wave | High       | High   | Pattern decision recorded per workload; change requests go to the next wave, not this one                                             | Delivery lead         |
| 8   | Decommissioning deferred; two platforms run indefinitely     | High       | High   | Decommissioning funded as a named phase with an owner and a date; savings tracked in the business case                                | Program sponsor       |
| 9   | Consumer inventory incomplete; a report breaks at cutover    | Medium     | High   | Build the consumer list from query logs and report telemetry, not from documentation                                                  | BI lead               |
| 10  | Regulatory submission workload migrated too early            | Medium     | High   | Sequence regulatory last; zero-tolerance reconciliation; certify the measure logic                                                    | Compliance partner    |
| 11  | Team capacity consumed by legacy support during migration    | High       | Medium | Ring-fence the migration team; separate run and change capacity explicitly                                                            | Engineering manager   |
| 12  | Cost overruns from un-tuned compute on the new platform      | Medium     | Medium | Tagging and showback from Phase 3; cluster policies; review cost per wave, not at the end                                             | FinOps partner        |
| 13  | PHI exposure during migration or testing                     | Low        | Severe | Masking and column-level classification enforced in the catalog; no production data in lower environments; access through groups only | Security lead         |
| 14  | Business sign-off stalls because no owner is named           | Medium     | High   | Named data-product owner per wave, agreed in Phase 2, with sign-off as a wave exit criterion                                          | Program sponsor       |

---

## Outcomes this playbook has produced

| Measure                                    | Before          | After                                      |
| ------------------------------------------ | --------------- | ------------------------------------------ |
| New-client data onboarding                 | 10 weeks        | 2 weeks                                    |
| Analytics latency (30TB claims + clinical) | 6 hours         | 30 minutes                                 |
| Solution design and development cycle time | Baseline        | −40%                                       |
| Platform infrastructure cost               | Baseline        | −30% while absorbing 3x data volume growth |
| Manual reconciliation effort               | 140 hours/month | Eliminated                                 |

---

## How to use this asset

|                |                                                                                                                                                                                                    |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Input**      | Source inventory, legacy platform access, a measured baseline, named domain owners, a target architecture                                                                                          |
| **Output**     | Wave plan, pattern decision per workload, reconciliation harness and tolerance agreement, cutover and rollback runbooks, decommissioning schedule                                                  |
| **Duration**   | 9–18 months for a multi-domain payer estate; 4–6 months for a single-domain modernization                                                                                                          |
| **Pairs with** | [`assessment-framework.md`](assessment-framework.md), [`data-governance-operating-model.md`](data-governance-operating-model.md), [`../04-ReferenceArchitectures/`](../04-ReferenceArchitectures/) |

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
