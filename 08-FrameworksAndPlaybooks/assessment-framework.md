# Current-State Assessment: Find the Real Estate, Not the Documented One

**Every assessment has two subjects: the architecture the client describes and the architecture that
is actually running. The gap between them is the finding. Everything else is inventory.**

**Challenge** — The architecture a client describes and the one actually running are never the same,
and the gap between them is the finding.

**Industry problem** — Assessments default to interviews and stale diagrams, so they document the
estate a client believes it has rather than the one that is running, and recommend against the wrong
picture.

**Approach** — Evidence is front-loaded over interviews, the running estate is read directly, and
every contradiction between the stated and the actual state is treated as the finding.

**Standard pattern** — An evidence-over-interview assessment that reconciles as-is against to-be,
scoring the gap from system output rather than from stated intent.

**Outcome** — The method backed $6M of won pursuits and cut solution design and development cycle
time 40% (career outcome).

This is a working method, run on payer, provider and life sciences estates, and it sits inside a
fully owned pre-sales cycle — discovery, executive solution workshops, the target-state advisory and
the statement of work that follows. It backed **$6M** of won pursuits, and it is also the front end
of the delivery it then has to make good on, which is a useful discipline: an oversold assessment
becomes a roadmap that cannot be delivered.

The structure barely changes between engagements. What changes is where the gap sits. In one
engagement the documented nightly batch was real, but three domains had quietly added hand-run
intraday extracts to work around it — which meant the latency problem behind the engagement was not
a platform problem, it was a trust problem. That did not surface in an architecture diagram. It
surfaced from asking an analyst how she actually got Monday's numbers.

The method front-loads evidence deliberately, and that is a change from earlier practice.
Interviews give you intent, pain and politics. System output gives you truth. Early engagements
weighted interviews too heavily and produced a target state against a described estate rather than a
running one. Now the two are read against each other and the contradictions are the finding.

> **Pattern — evidence-over-interview:** Interviews capture intent; system output captures truth, so
> every claim is confirmed or contradicted against the running estate before it reaches the report.

> **Provenance.** These are career outcomes and a career-developed method. The assessment and
> reference-architecture practice it belongs to cut solution design and development cycle time by
> **40%** and supported portfolio growth from **$14M to $25M+** in 12 months. No client findings,
> reports, or system details are reproduced here.

---

## The shape of it

```mermaid
flowchart LR
  A[Mobilize<br/>scope, access, stakeholder map] --> B[Discover<br/>interviews + artifacts<br/>intent, pain, politics]
  B --> C[Technical discovery<br/>read the running estate<br/>truth]
  C --> D[Validate<br/>stated vs actual]
  D --> E[Synthesize<br/>findings to themes<br/>to recommendations]
  E --> F[Deliver<br/>report, target state,<br/>roadmap, business case]
  C -.->|contradictions| B
  D -.->|reopen| C
  F -.->|score and re-score| G[Maturity model]
```

The dotted lines matter. Technical discovery will contradict the interviews, and that sends the work
back for a second conversation. Budget for it explicitly. An assessment with no reopened
interviews has not looked hard enough, and the team hears that before the start.

---

## Stakeholder map: who to interview and what for

This is the standard stakeholder set. Book 8–15 interviews for a mid-size estate and 20+ for a
multi-business-unit payer. Below 8 you are assessing one person's view — a report published on that
basis once had to be revised.

| Role                                                                                | Why they matter                | What only they can tell you                                                                      | Length      |
| ----------------------------------------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------ | ----------- |
| CIO / CDO / CTO                                                                     | Owns the mandate and the money | The actual business objective, what the board has been promised, what is politically untouchable | 45 min      |
| VP Data / Analytics                                                                 | Owns delivery                  | Where the roadmap is blocked, which commitments are at risk                                      | 60 min      |
| Enterprise / data architect                                                         | Knows the design intent        | Why things are the way they are, which decisions were forced                                     | 90 min      |
| Platform / infrastructure lead                                                      | Owns the cloud estate          | Landing zone reality, identity, network, what is still on-prem                                   | 60 min      |
| Data engineering lead                                                               | Owns the pipelines             | Which jobs break, what is hand-run, where the undocumented work lives                            | 90 min      |
| Data governance / stewardship lead                                                  | Owns the policy                | What is enforced vs published, audit history, open findings                                      | 60 min      |
| Security / privacy / compliance officer                                             | Owns the HIPAA posture         | PHI flow boundaries, BAAs, access review cadence, last audit outcome                             | 60 min      |
| BI / reporting lead                                                                 | Owns the consumption layer     | Metric definition conflicts, dashboard sprawl, who actually uses what                            | 60 min      |
| Data science / AI lead                                                              | Owns the models                | Model inventory, what is in production vs claimed, retraining reality                            | 60 min      |
| Business domain owners (claims, member, provider, clinical, quality/HEDIS, finance) | Own the outcome                | Whether the data is trusted, what they do when it is not                                         | 45 min each |
| Two or three working analysts                                                       | Do the work                    | The workarounds. The single highest-signal interview in the set.                                 | 45 min      |
| FinOps / finance partner                                                            | Owns the bill                  | Cost attribution, budget pressure, what triggered the engagement                                 | 45 min      |
| Vendor / partner managers                                                           | Own the contracts              | License commitments, renewal dates, what you cannot change                                       | 30 min      |

Two practices earned their place. First, interview the working analysts last and weight them
highest — by then there is enough context to recognize a workaround when it is described as normal.
Second, ask every single person the same closing question: _"If you could change one thing about how
data works here, what would it be?"_ The clustering in those answers has been the real finding more
often than anything a CIO says in the first meeting.

---

## The question set, by domain

These questions are phrased to elicit specifics rather than positions. There are around
forty-five, and no single engagement gets through all of them. The ones below in bold have
consistently surfaced the real problem, and they earn protected time over anything else in the list.

Three answers that have earned distrust, every time:

- **"Yes, that is all automated."** Ask who runs it when it fails, and on whose laptop. Hand-run
  work is almost never described as hand-run.
- **"That is in the catalog."** Ask them to open it and show you the owner field. One catalog
  described as populated turned out to have ownership on under a fifth of production tables.
- **"We are fairly mature on governance."** Maturity claims are self-assessed against an unstated
  scale. This is exactly why the observable criteria in
  [`data-ai-maturity-model.md`](data-ai-maturity-model.md) exist.

### Business and strategy

- **What decision are you unable to make today because of data?**
- **What triggered this assessment, and what happens if nothing changes in 12 months?**
- What has already been promised to the board or to a regulator, with what date?
- **Which of the last three data or AI initiatives did not land, and what stopped them?**
- How is data and platform work funded — per project, or as a standing budget?
- Who can say no to an architecture decision, and when was the last time they did?

### Cloud foundation

- Walk through how a new environment gets created. Who does it, with what tooling?
- What percentage of the estate is deployed from code today? Point to the repository.
- How are data services reached — public endpoints, private endpoints, or both?
- How do applications authenticate to data stores? Are there long-lived keys anywhere?
- What is still on-premises, and what keeps it there — technical constraint, licensing or contract?
- Which cloud is primary, and was that a decision or an accumulation?

### Data platform and pipelines

- How many production pipelines are there? Who keeps that list?
- What is the slowest-moving critical data feed, and why is it slow?
- **Which jobs have to be run by hand, and how often does that happen?**
- If an upstream file arrives twice, what happens? If it arrives late? If a column is added?
- Where is the oldest piece of ETL still in production, and what does it do?
- How is orchestration handled, and is it one tool or several?
- What is your batch window, and how close to the edge are you?

### Data governance and quality

- **Who owns the member table? Name a person. Now point to where that is recorded.**
- How is a quality problem detected today — by a check, or by a business user?
- What are your quality dimensions, and what are the thresholds?
- **Can you produce the lineage for one certified measure, end to end?**
- How is production data access granted, and how is it reviewed?
- When was your last regulatory audit, what were the findings, and are they closed?

### Interoperability

- Which X12 transaction sets do you handle, and how are they parsed and validated?
- How many trading partners send flat files over SFTP, and what is the onboarding path?
- Is there a FHIR R4 endpoint in production? Against which Da Vinci IGs?
- Where do your terminology mappings live — ICD-10, CPT, HCPCS, SNOMED, LOINC — and who versions
  them?
- How long does it take to onboard a new client's or partner's data, start to usable?
- What happens when a source system changes a format without telling you?

### Analytics, BI and AI

- **Pick one KPI. How many places is it defined, and do they agree?**
- How are HEDIS and Stars measures computed, and are they certified?
- How many dashboards exist? How many were opened last month?
- What models are in production right now? Who owns each one?
- How does a model get retrained, and when did that last happen?
- What is the intake path for a new AI use case, and how long does approval take?

### Operating model and cost

- Draw the team structure. Who owns platform, who owns domains?
- How does work get into the backlog, and who prioritizes it?
- What is your cloud run-rate, and can you attribute it by domain?
- What is the attrition picture on the data and platform teams?
- **Where is the team spending time that it should not be?**

The reason those seven carry the most weight: each one asks for a demonstration rather than a
position. "Point to where that is recorded" cannot be answered with an intention.

---

## Artifacts to request

All of these are requested in writing in week one, and the response pattern is itself a finding. An
estate that can produce a pipeline inventory in two days is structurally different from one that
takes three weeks to assemble it, and the report now says so.

| Artifact                                                                    | What you learn from it                                  |
| --------------------------------------------------------------------------- | ------------------------------------------------------- |
| Current-state architecture diagrams (all of them, including the stale ones) | Design intent, and how long since anyone updated it     |
| Target-state architecture and roadmap                                       | Whether a plan exists and whether it is funded          |
| Pipeline / job inventory with schedules and owners                          | True scope, orphaned jobs, hand-run work                |
| Source system inventory with volumes, formats, refresh and contacts         | Integration surface, legacy exposure                    |
| Data dictionaries and data models                                           | Modeling discipline, naming consistency, SCD handling   |
| Catalog export (tables, owners, tags, classifications)                      | Governance reality vs the governance charter            |
| Lineage sample for two certified measures                                   | Whether lineage is captured or reconstructed on request |
| Data quality rule set and current scores by domain                          | Measurement maturity, coverage gaps                     |
| Incident / change history for 12 months                                     | Reliability truth, failure classes, MTTR                |
| Cloud cost reports, 12 months, by tag and service                           | Attribution maturity, growth trajectory, waste          |
| Licensing and vendor contracts with renewal dates                           | Constraints on the recommendation                       |
| Governance charters, council minutes, RACI                                  | Whether governance meets and whether it decides         |
| Audit reports and open findings (HIPAA, regulatory, SOC)                    | Non-negotiable priorities                               |
| Access control model and last access review                                 | HIPAA posture, standing privilege risk                  |
| Model inventory and model cards                                             | AI maturity, Responsible AI gap                         |
| Report / dashboard usage telemetry                                          | Consumption reality, retirement candidates              |
| Org chart with roles and locations                                          | Capacity, single points of failure, delivery model      |
| SLAs and data contracts with downstream consumers                           | What you are committed to                               |

---

## Technical discovery activities

This is where the assessment earns its fee, and it is the part not to delegate or compress. The
running estate is read directly, with read-only access, inside the client's own environment, and no
data ever moves out.

| Activity                    | Method                                                                   | What it exposes                                              |
| --------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------ |
| Table and volume profiling  | Catalog and information-schema queries; row counts, sizes, last-modified | Dead tables, duplicate datasets, true data gravity           |
| Freshness audit             | Max timestamp per critical table vs claimed SLA                          | The gap between the stated and actual latency                |
| Pipeline dependency mapping | Orchestration metadata plus code scan                                    | Hidden coupling, critical path, single points of failure     |
| Code review sample          | Read 5–10 representative pipelines end to end                            | Idempotency, error handling, hard-coded logic, test coverage |
| Query log analysis          | Warehouse/lakehouse query history over 30 days                           | Who actually consumes what, hot paths, cost drivers          |
| Access review               | Group and grant enumeration; direct-to-user grants                       | Standing privilege, HIPAA exposure, orphaned access          |
| Cost decomposition          | Cost reports joined to tags and workload telemetry                       | Untagged spend, idle compute, storage tier waste             |
| Reliability analysis        | 12 months of job run history: failure rate, retry, MTTR                  | Which failures are routine and have been normalized          |
| Schema drift check          | Compare documented schema to live schema                                 | Documentation decay, undeclared changes                      |
| Duplicate-logic scan        | Grep for repeated business rules across repos                            | Redundancy cost, metric definition conflicts                 |
| Shadow IT sweep             | Look for extracts to file shares, personal databases, Access/Excel       | Where the real reporting happens                             |

Guardrails held to without exception: read-only credentials only, no PHI leaves the environment,
every query logged and shared with the client, and nothing run against production during a
batch window without the platform lead in the room. The last one exists because load added to a
batch window once cost a day of credibility that did not need spending.

---

## Spotting the gap between stated and actual state

The gap is the deliverable. These are the most reliable tells, each one built from a case where it
turned out to be true.

> **Pattern — as-is vs to-be gap:** The finding is the delta between the documented estate and the
> running one; the report scores the as-is from evidence and sets the to-be against it.

| Tell                                                          | What it usually means                                          |
| ------------------------------------------------------------- | -------------------------------------------------------------- |
| The architecture diagram has no date or author                | Nobody owns the design; expect several undocumented flows      |
| A pipeline inventory takes more than a week to produce        | There is no single source of truth for the estate              |
| Analysts describe a manual step as "just how we do it"        | A platform gap has been absorbed as labor cost                 |
| Freshness audit contradicts the published SLA                 | The SLA is aspirational and probably unmonitored               |
| Query logs show heavy use of a table nobody claims to own     | A shadow data product; governance Level 2 at best              |
| Direct-to-user grants in production                           | Access reviews are not real, whatever the policy says          |
| Failure rate is high but nobody is alarmed                    | Failures have been normalized; MTTR is a person, not a process |
| Untagged cloud spend above ~15%                               | FinOps is reporting, not practice                              |
| The model inventory and the running endpoints disagree        | No ModelOps path; models deployed outside the process          |
| Extracts to Excel on a schedule                               | The semantic layer is not trusted or not sufficient            |
| Two teams compute the same measure differently                | No governed semantic layer, regardless of what the tool claims |
| Governance council minutes record discussion but no decisions | Governance is advisory; it will not change behavior            |

The discipline applied to the work itself: for every claim in the interview record, name the
artifact or system output that confirms or contradicts it. Claims with neither go into the report as
"asserted, not verified." That phrase has proven its worth more than once, including in a readout
where a stated capability turned out not to exist and the report had already flagged it as
unverifiable.

<!--
> 🖼 **Figure 1 — Documented estate versus running estate.** _(image to generate)_
>
> - **Type:** illustration (side-by-side comparison diagram)
> - **Shows:** that the finding in an assessment is the gap between the architecture a client
>   describes and the one that is actually running — and that the gap is found in system output, not
>   interviews.
> - **Contains:** two panels of the same estate, side by side. Left panel headed "As documented": a
>   tidy left-to-right flow — sources → nightly batch ETL → enterprise warehouse → three marts →
>   governed BI layer — all solid lines, with chips reading "nightly batch, 02:00", "ownership in
>   catalog", "SLA: 6 hours". Right panel headed "As running": the same flow, plus dashed red
>   additions — two hand-run intraday extracts bypassing the warehouse, an Excel/file-share cluster
>   hanging off a mart, a direct-to-user grant arrow into the warehouse, and an orphaned table
>   nobody claims. Annotate each dashed addition with the evidence that exposed it: "freshness
>   audit", "query logs", "grant enumeration", "shadow IT sweep". A centre spine labelled "the gap
>   is the finding".
> - **Style:** clean enterprise architecture diagram, flat vector, muted blue and grey tones for the
>   documented panel and a single muted red for the undocumented additions, legible at 1600px wide,
>   light background, no vendor logos, no client names.
> - **File:** `images/stated-vs-actual-estate.png`
> - **Size:** 1600×900
-->

---

## Findings to recommendations

Most assessments fail here, not in discovery, and early ones here were no exception. They produce
sixty observations and no decision. This is the six-step compression used now.

**Step 1 — Write each finding in one line with evidence.** Format: _observation, evidence, business
impact._ If you cannot state the business impact, it is an observation, not a finding. Cut it.

**Step 2 — Cluster into themes.** Sixty findings collapse to five or six themes. Themes are where
recommendations attach; individual findings are the evidence underneath.

**Step 3 — Score each theme on impact and effort.**

| Impact | Definition                                                                     |
| ------ | ------------------------------------------------------------------------------ |
| High   | Blocks a stated business objective, a regulatory commitment, or a revenue path |
| Medium | Costs measurable money or time, but work continues                             |
| Low    | Technical debt with no current business consequence                            |

| Effort | Definition                                                |
| ------ | --------------------------------------------------------- |
| Low    | Under 4 weeks, existing team, no new spend                |
| Medium | One quarter, some new capability or tooling               |
| High   | Multi-quarter program, new funding, organizational change |

**Step 4 — Sequence, do not just rank.** Some recommendations are prerequisites. Governance
enforcement needs a catalog. Chargeback needs tagging. Draw the dependencies before you order the
roadmap, or you will hand the client a plan that cannot be executed in the order written.

**Step 5 — Name an owner and a first step for each.** A recommendation without a named owner is a
wish. The first step should be achievable in two weeks.

**Step 6 — Tie each theme to a number.** Baseline it now, because nobody will accept the improvement
claim later without it. See [`business-case-and-roi.md`](business-case-and-roi.md) — baselining is
the single most skipped step in this entire method.

---

## Deliverable structure

What gets handed over, in this order:

1. **Executive summary — two pages maximum.** The business objective, the three things blocking it,
   what it costs to stay put, the recommendation, what it costs and returns. An executive who reads
   only this should be able to make the funding decision.
2. **Current-state assessment.** Maturity scores by dimension with evidence, per
   [`data-ai-maturity-model.md`](data-ai-maturity-model.md). Architecture as-is, drawn from what is
   actually running, not from the client's diagram.
3. **Findings.** Clustered by theme, each with evidence and business impact. Stated-vs-actual gaps
   called out explicitly.
4. **Target state.** Reference architecture, the principles behind it, and the decisions that are
   open versus closed. See [`../04-ReferenceArchitectures/`](../04-ReferenceArchitectures/).
5. **Roadmap.** Waves with dependencies, durations and prerequisites. Not a Gantt of wishes.
6. **Business case.** Cost model, benefit model, payback, sensitivity. See
   [`business-case-and-roi.md`](business-case-and-roi.md).
7. **Risks and dependencies.** Including the ones that are about the client's organization, said
   plainly. If the governance council does not decide things, the roadmap will not land, and the
   report should say so.
8. **Appendices.** Interview log, artifact register, query log, evidence for every score. This is
   what makes the rest defensible.

Two things always included, and the two things clients mention back: a **"what could not be
verified"** section, and a **90-day plan** that starts before any funding decision is made. The
first buys credibility — volunteering the limits of your own work is disarming in a readout. The
second buys momentum, and it is why some of these engagements turned into delivery.

---

## Typical 4–6 week timeline

```mermaid
gantt
  title Current-state assessment, week 1 to week 6
  dateFormat YYYY-MM-DD
  axisFormat %b %d
  section Mobilize
  Scope, access, stakeholder map   :a1, 2026-01-05, 1w
  Artifact request issued          :milestone, m1, 2026-01-05, 0d
  Read-only access granted        :milestone, m0, 2026-01-09, 0d
  section Discover
  Stakeholder interviews           :b1, 2026-01-12, 2w
  Artifact review                  :b2, 2026-01-12, 2w
  section Technical
  Read-only estate discovery       :c1, 2026-01-19, 2w
  Profiling, cost, reliability     :c2, 2026-01-19, 2w
  section Validate
  Stated vs actual reconciliation  :d1, 2026-01-26, 1w
  Follow-up interviews             :d2, 2026-01-26, 1w
  Draft findings readout           :milestone, m2, 2026-02-02, 0d
  section Synthesize
  Themes, target state, roadmap    :e1, 2026-02-02, 1w
  Business case                    :e2, 2026-02-02, 1w
  section Deliver
  Report and executive readout     :f1, 2026-02-09, 1w
  Final readout                    :milestone, m3, 2026-02-16, 0d
```

| Week          | Focus                        | Exit criteria                                                                            |
| ------------- | ---------------------------- | ---------------------------------------------------------------------------------------- |
| 1             | Mobilize                     | Scope signed, read-only access granted, stakeholder map agreed, artifact request issued  |
| 2             | Discovery wave 1             | Half the interviews done, architecture and inventory artifacts in hand                   |
| 3             | Discovery wave 2 + technical | Remaining interviews done, profiling and cost analysis complete                          |
| 4             | Validate                     | Stated-vs-actual reconciled, follow-ups closed, draft findings reviewed with the sponsor |
| 5             | Synthesize                   | Themes scored and sequenced, target state drafted, business case built                   |
| 6 (if needed) | Deliver                      | Report final, executive readout delivered, 90-day plan accepted                          |

Where it stretches: multi-business-unit payers (add a week per additional BU), estates with no
pipeline inventory (add a week), and access delays. **Access is the number one schedule risk,
treated as a go/no-go rather than a dependency.** Read-only credentials requested on day one, in
writing, with a named approver. Two weeks of a five-week assessment lost to a credentials ticket,
more than once, is the only reason that rule exists.

Where it compresses: if the client already has a credible current-state architecture and inventory,
weeks 2 and 3 collapse into one. Verify before believing it, every time, because the cost of being
wrong about that lands in week five.

---

## How to use this asset

|                |                                                                                                                                                                            |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Input**      | Executive sponsor, a stated business objective, read-only estate access, the artifact list above                                                                           |
| **Output**     | Scored current state with evidence, clustered findings, target-state architecture, sequenced roadmap, business case, 90-day plan                                           |
| **Duration**   | 4–6 weeks; 6–8 for multi-business-unit estates                                                                                                                             |
| **Pairs with** | [`data-ai-maturity-model.md`](data-ai-maturity-model.md), [`modernization-playbook.md`](modernization-playbook.md), [`business-case-and-roi.md`](business-case-and-roi.md) |

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
