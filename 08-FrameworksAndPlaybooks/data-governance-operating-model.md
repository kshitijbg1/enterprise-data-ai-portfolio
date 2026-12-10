# The Data Governance Office: Governance That Runs in the Platform

**Governance adopted as policy fails. Governance enforced in the platform works. Everything in this
document follows from that one sentence.**

**Challenge** — Governance adopted as policy documents gets ignored, because the compliant path is
longer than the one around it.

**Industry problem** — Charters, standards and stewardship models circulate as guidance, and an
engineer under delivery pressure takes the shorter path around them, so compliance decays.

**Approach** — Move each policy into a platform control — ownership required to promote, access
through groups, quality rules that can fail a load, lineage captured automatically — with a logged,
expiring exception path.

**Standard pattern** — Policy-as-platform-control over a federated governance operating model, with
data contracts as the enforced interface between a producing domain and its consumers.

**Outcome** — The Data Governance Office built across 12 domains raised data quality from 68% to
91% at a 98% regulatory audit pass rate (career outcome).

Built the Data Governance Office and its operating model across 12 domains for payer and provider
organizations: wrote the charter, negotiated the domain boundaries, secured twelve named stewards
with committed time, chaired the council, and led the platform and governance engineering team that
turned each policy into a control. Reporting the quality scorecard upward every month is why the
numbers in this document are honest ones.

The first version was a council, a charter, a stewardship model and a set of standards. All of it
well written, all of it agreed, and about 20% of it followed. That design did not work. Documents do
not change behaviour when the engineer's shortest path goes around them.

The version that worked was the same operating model with the controls moved into the platform —
the one decision that changed the outcome: ownership recorded in Unity Catalog and required before a
table could be promoted, access granted only through groups bound to catalog-level grants, quality
rules executing in-pipeline with the authority to fail a load, and lineage captured automatically
rather than reconstructed for an auditor. The council still met. But the council's decisions became
platform configuration, not circulated guidance.

> **Pattern — policy-as-platform-control:** every governance policy becomes a default enforced at the
> point of work — a CI gate, a pipeline rule, a catalog grant — rather than guidance circulated for
> voluntary compliance.

> **Provenance.** These are career outcomes. The Data Governance Office and operating model
> established across **12 domains** raised enterprise data quality from **68% to 91%** and achieved
> a **98% regulatory audit pass rate**, with HIPAA controls, fine-grained access control and
> end-to-end lineage enforced through Unity Catalog. No client policies, data, or audit material are
> reproduced here.

---

## Org design: who decides what

Three bodies and one role type. The test of any governance org is not whether it meets. It is
whether a decision made in it changes what happens in the platform within a sprint.

```mermaid
flowchart TD
  C[Data Governance Council<br/>exec sponsor + domain leaders<br/>+ security/privacy + platform] -->|policy, classification,<br/>thresholds, exceptions| DS[Domain Data Stewards<br/>one per domain, 12 domains]
  C -->|decides what the policy is| P[Platform / Governance Engineering<br/>decides how it is enforced]
  DS -->|definitions, rules,<br/>access accountability| DO[Data Product Owners<br/>contract, SLA, quality score]
  P -->|controls in Unity Catalog,<br/>pipelines, CI gates| DO
  DO -->|contract + SLA| E[Domain Engineering Teams]
  P -->|golden paths, blocking gates| E
  E -.->|exception request,<br/>logged and expiring| C
```

The one edge that matters most is the dashed one. An exception path that is available, logged and
expiring is what keeps the rest of the arrows real.

> **Pattern — federated governance:** the council sets enterprise policy centrally while domains own
> definitions, access accountability and quality for their data, so standards stay consistent without
> a central team becoming the bottleneck for every decision.

### Data Governance Council

**Decides:** enterprise data policy, classification scheme, quality dimensions and thresholds,
domain boundaries and ownership, exception approvals, the remediation priority order, and the
investment case for governance tooling.

**Membership:** an executive sponsor with budget authority, the 12 domain leaders (or their
delegates), security and privacy, compliance, and the platform lead. Chair sits with the governance
lead.

**Cadence:** monthly, 90 minutes, with a standing agenda: quality scorecard, open audit findings,
exception requests, remediation progress, and one domain deep-dive.

**What makes it real, and the mechanism that matters most here:** the council owns an
_exception register_ and _exceptions expire_. A team that needs to ship a table without a declared
owner can get a 30-day exception, logged, with a named approver and an expiry date. At expiry the
platform blocks promotion. That one mechanism moved compliance further than the entire first-version
charter did, because it made the policy path the path of least resistance.

**What kills it:** minutes that record discussion and no decisions. A simple test settles it — if
three consecutive meetings produce no decision that changes platform configuration, the council has
become a status meeting and needs restructuring.

### Domain data stewards

One per domain — member, provider, claims, encounters, enrollment and eligibility, clinical,
pharmacy, quality and HEDIS, risk adjustment, finance, network, and reference/terminology.

**Decides:** the business definition of every entity and measure in the domain, data quality rules
and thresholds for the domain, who may access which classification of data, acceptance of data
contracts the domain publishes, and whether a quality incident is a defect or an accepted condition.

**Does not decide:** platform technology, enterprise classification scheme, or cross-domain
definitions — those escalate to the council.

The steward is a business role, not a technical one, and it needs to be part of someone's actual job
with time allocated. Stewardship added to a full workload as a title is the most common reason
governance programs stall. Require a named steward with 20% of their time committed, in writing,
before a domain enters the model.

### Platform / governance engineering team

**Decides:** how a policy is implemented. Catalog structure, grant model, quality framework
mechanics, lineage capture, CI gates, scanning and reporting.

**Owns:** the controls themselves. When the council decides "every production table has an
accountable owner," this team's job is to make an unowned table unable to reach production. That
translation from policy to control is the whole value of the team.

### Data product owners

Per curated data product. Owns the product's contract, its SLA, its roadmap, its quality score, and
its consumers. Accountable for the product the way a product manager is accountable — including for
retiring it.

---

## RACI

| Activity                                            | Council | Domain steward | Platform/gov eng | Data product owner | Domain eng team | Security & privacy |
| --------------------------------------------------- | ------- | -------------- | ---------------- | ------------------ | --------------- | ------------------ |
| Set enterprise data policy                          | **A/R** | C              | C                | I                  | I               | C                  |
| Define domain entity and measure definitions        | A       | **R**          | I                | C                  | I               | I                  |
| Classify data (PHI, PII, confidential, public)      | A       | **R**          | C                | C                  | I               | **C**              |
| Implement classification and masking in the catalog | I       | C              | **R**            | I                  | C               | A                  |
| Define data quality rules and thresholds            | A       | **R**          | C                | C                  | C               | I                  |
| Implement quality rules in-pipeline                 | I       | C              | **R**            | C                  | **R**           | I                  |
| Approve a data contract                             | A       | **R**          | C                | **R**              | C               | I                  |
| Grant production data access                        | I       | **A**          | **R**            | I                  | I               | C                  |
| Conduct access reviews                              | I       | **A**          | **R**            | I                  | I               | **C**              |
| Triage a quality incident                           | I       | **A**          | C                | **R**              | **R**           | I                  |
| Remediate a quality defect at source                | I       | A              | C                | C                  | **R**           | I                  |
| Approve a policy exception                          | **A/R** | C              | C                | I                  | I               | C                  |
| Produce audit evidence                              | A       | C              | **R**            | C                  | I               | **A**              |
| Decide master data survivorship rules               | A       | **R**          | C                | C                  | I               | I                  |
| Retire a data product                               | A       | C              | C                | **R**              | I               | I                  |

R = responsible, A = accountable, C = consulted, I = informed.

The deliberate choice: access **grants** are executed by platform engineering but **accountable to
the domain steward**. Platform engineers should not be deciding who may see claims data, and
stewards should not be running grant scripts. Separating the decision from the execution is also
what makes the access review defensible to an auditor.

---

## The data quality framework

### Dimensions

Six dimensions, each with a measurable definition. The list stays short on purpose — inherited
frameworks with twelve dimensions and no scores are common, because nobody could operationalize them.

| Dimension        | Definition                                                | Example measure in a payer estate                                                  |
| ---------------- | --------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| **Completeness** | Required fields are populated; expected records arrived   | % of claims with a populated provider NPI; files received vs expected per calendar |
| **Validity**     | Values conform to format, type, range and code set        | Diagnosis codes valid in the ICD-10 version effective on the service date          |
| **Consistency**  | The same fact agrees across systems and layers            | Member count in the enrollment product vs the claims product for the same month    |
| **Accuracy**     | Values match an authoritative source                      | Provider demographics against the credentialing system of record                   |
| **Timeliness**   | Data arrives and is available within the committed window | % of cycles where the gold claims product is ready by 06:00                        |
| **Uniqueness**   | No unintended duplication at the declared grain           | Duplicate claim lines on the business key after restatement handling               |

### Measurement and scoring

Rules execute **in the pipeline**, not in a separate scanning job that runs later and reports to
nobody. Each rule has: a domain, a dimension, a target table and column, a threshold, a severity,
and an owner.

| Severity       | Behaviour on breach                                                                                                 |
| -------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Blocking**   | Fail the load. The bad data does not reach silver or gold. Alert the domain engineering team and the product owner. |
| **Warning**    | Load proceeds, record is flagged, a quality event is written, product owner notified                                |
| **Monitoring** | Score recorded only; feeds the trend, no alert                                                                      |

The scoring is deliberately simple, so it survives contact with a steering committee:

- Each rule yields a pass rate for the cycle.
- Rules are weighted by severity — blocking 3, warning 2, monitoring 1 — and by whether the column
  is on a critical data element list.
- A domain score is the weighted mean of its rule pass rates.
- The enterprise score is the mean of domain scores, unweighted, published monthly.

Two non-negotiables. **Publish the coverage alongside the score.** A 95% quality score over 40
rules on a 900-table estate is not a quality score, it is a sample. Coverage — the share of critical
data elements with at least one rule — is the more honest number early on. And **never let the score
be computed by the team that owns the data.** Platform engineering computes it; the domain owns
improving it.

### Remediation workflow

```mermaid
flowchart LR
  D[Rule breach detected<br/>in-pipeline] --> T[Quality event raised<br/>auto-ticketed to domain]
  T --> TR[Triage by steward<br/>defect / accepted condition / rule wrong]
  TR -->|rule wrong| RR[Fix the rule<br/>council notified]
  TR -->|accepted| AC[Accept with expiry<br/>logged in exception register]
  TR -->|defect| RC[Root cause:<br/>source / pipeline / definition]
  RC -->|source| US[Upstream fix<br/>with source system owner]
  RC -->|pipeline| PF[Pipeline fix<br/>reprocess affected partitions]
  RC -->|definition| DF[Definition correction<br/>steward + consumers notified]
  US --> V[Verify next cycle<br/>score updated]
  PF --> V
  DF --> V
```

Triage service levels, because an untriaged quality backlog is the normal failure mode:
blocking breaches triaged same day, warnings within three business days, and a standing weekly
review of anything older than two weeks.

<!--
> 🖼 **Figure 1 — Policy-enforced versus platform-enforced governance.** _(image to generate)_
>
> - **Type:** diagram (before/after comparison with decision rights)
> - **Shows:** the same operating model in both panels, and that what changed the outcome was moving
>   each policy into a control at the point of work — not changing the org chart.
> - **Contains:** two panels side by side over a shared org spine. The spine, drawn once across the
>   bottom of both: Council → 12 Domain Stewards → Platform / Governance Engineering → Data Product
>   Owners → Domain Engineering Teams, each box carrying a one-line decision right ("decides
>   policy", "decides definitions and who may access", "decides how it is enforced", "owns contract
>   and SLA", "builds"). Left panel headed "Governance as policy — ~20% followed": a charter
>   document icon with dashed advisory arrows to the teams; chips reading "ownership in a
>   spreadsheet", "quality rules in a scanning job", "access granted per person", "lineage drawn by
>   hand", "audit evidence assembled at audit time". Right panel headed "Governance in the platform
>   — 91% quality, 98% audit pass": the same five chips replaced by solid enforcement gates —
>   "ownership required to promote (CI gate)", "quality rules in-pipeline, can fail a load", "access
>   via groups bound to catalog grants", "lineage captured from execution metadata", "audit evidence
>   generated daily". A single bridging element between the panels: "exception path — logged,
>   approved, expiring".
> - **Style:** clean enterprise architecture diagram, flat vector, muted greys for the policy panel
>   and muted blue tones with one accent for the enforced panel, legible at 1600px wide, light
>   background, no vendor logos, no client names.
> - **File:** `images/governance-policy-vs-platform.png`
> - **Size:** 1600×900
-->

### How 68% became 91% — the mechanism

The number is the outcome. The mechanism was five moves, in this order, and the order mattered more
than any individual step.

**1. Measure before fixing, and publish it.** The 68% was not a known figure before the rules
existed — it was the first honest measurement. Publishing a bad number per domain, with names against
it, created the pressure that funded everything after. Roughly the first 8 points came simply from
things that got fixed once someone could see them.

**2. Concentrate on critical data elements.** Covering 900 tables was never the goal. Identifying the
critical data elements per domain — the fields that feed payment, regulatory submissions, quality
measures and risk adjustment — and getting rule coverage to near 100% on those came first. About 140
elements across 12 domains. Quality score movement tracks rule coverage on the things that matter,
not total rule count.

**3. Move rules in-pipeline with blocking authority.** This was the step change. When a rule could
fail a load, bad data stopped propagating into gold and the fix had to happen at the point of entry.
Before this, rules reported; after it, rules prevented. The majority of the remaining gain came from
here.

**4. Fix upstream, not in the pipeline.** Every defect got a root cause. Where the cause was a
source system — a free-text field used for a coded value, a missing validation at data entry, a
partner feed without control totals — the fix went to the source system owner with the evidence.
Pipeline-level patches fix the symptom and make the next change harder. This is slow, political work
and it is where durable improvement comes from.

**5. Make the score matter to someone's objectives.** Domain quality scores went into the domain
leaders' quarterly reviews, alongside delivery metrics. That is not a technical control and it was
not optional. Quality that nobody is measured on returns to its previous level within two quarters.

What did not work, honestly: a central data quality team owning remediation for all domains. It
became a queue, it had no authority over source systems, and domains stopped caring because someone
else was accountable. Reversing it fixed it. The central team owns the framework and the
measurement; the domains own their score.

---

## Data contracts and delivery SLAs

A data contract is the interface between a producing domain and its consumers. It is a published,
versioned artifact that sits in the repository next to the pipeline code and is checked in CI.

> **Pattern — data contracts:** a producer's schema, semantics, quality guarantees and change policy
> are a versioned, CI-checked artifact, so a breaking change fails a build instead of a downstream
> consumer's dashboard.

What each contract specifies:

| Element                            | Detail                                                                                               |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Schema**                         | Columns, types, nullability, and the declared grain                                                  |
| **Semantics**                      | The business definition of each field and measure, with a link to the steward's definition of record |
| **Classification**                 | PHI / PII / confidential / internal per column, driving masking and access                           |
| **Quality guarantees**             | The rules and thresholds the producer commits to, by dimension                                       |
| **Freshness and availability SLA** | When the product is ready, how often, and the availability target                                    |
| **Change policy**                  | Notice period for a breaking change, deprecation window, versioning scheme                           |
| **Lineage**                        | Upstream sources and the transformation chain                                                        |
| **Owner and support**              | Named product owner, escalation path, on-call route                                                  |
| **Consumers**                      | Registered downstream consumers, so a change can be communicated                                     |

Delivery SLA structure that has held up:

| Tier   | Example products                           | Freshness                         | Availability | Breaking-change notice |
| ------ | ------------------------------------------ | --------------------------------- | ------------ | ---------------------- |
| Tier 1 | Claims, member eligibility, payment        | 30 minutes to 4 hours per product | 99.5%        | 90 days                |
| Tier 2 | Quality measures, risk adjustment, network | Daily by 06:00                    | 99%          | 60 days                |
| Tier 3 | Exploratory, analytical extracts           | Best effort, published            | 95%          | 30 days                |

Two rules were added after the first version of the contract template became paperwork. **Breaking
changes fail CI** — a schema change against a published contract without a version bump and a notice
record does not merge. And **consumer registration is mandatory** — you cannot consume a tier 1
product without registering, because without the consumer list the notice period is meaningless.

---

## Metadata and catalog practice

The catalog is the control plane, not a documentation site. If it is only a search tool, it will go
stale within a quarter.

What that means in practice:

- **Unity Catalog as the single governance layer** across workspaces: one place for the metastore,
  grants, classification, and lineage. Three-level namespace used deliberately — catalog per
  environment and sensitivity boundary, schema per domain and medallion layer, consistent object
  naming.
- **Ownership is a required attribute.** A table without a recorded accountable owner cannot be
  promoted to a production catalog. Enforced by a CI check, not a convention.
- **Classification tags drive behaviour.** PHI and PII tags at column level bind to masking and
  row-level filtering, so the classification is not advisory — it changes what a user sees.
- **Lineage is captured, not documented.** Column-level lineage from the platform's own execution
  metadata. Hand-drawn lineage diagrams are wrong within weeks and are useless as audit evidence.
- **Business glossary links to the technical asset.** The steward's definition of "active member" is
  linked to the actual columns that implement it. Unlinked glossaries are abandoned glossaries.
- **Certification state is visible.** Certified, in-development, deprecated. Consumers need to know
  which of the four similar-looking tables is the one to use. Deprecation with a date is what
  actually gets the other three retired.
- **Staleness detection.** A monthly report of production tables with no owner, no description, no
  classification, or no access in 90 days. The last category is a retirement candidate list.

---

## Master data management

Full MDM programs in healthcare have a poor record — long, expensive, and often overtaken by events.
Scoping one the wide way tends to end that way. The narrower approach ships sooner: master the
entities where conflicting records cause measurable harm, and leave the rest conformed but
unmastered.

In a payer estate that means three entities: **member**, **provider**, and
**organization/facility**.

| Decision                  | What to settle                                                                                                                                                                                                                   |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scope**                 | Which entities get mastered. Resist expansion; each entity is a real program.                                                                                                                                                    |
| **Style**                 | Registry (golden ID, source records stay in place) vs consolidation (golden record materialized). Registry is the default for member and provider — far less invasive and sufficient for analytics and most operational use. |
| **Matching**              | Deterministic rules first (identifiers: member ID, NPI, tax ID), then probabilistic on demographics. Publish the match rules; do not treat them as a black box.                                                                  |
| **Survivorship**          | Per attribute, by source precedence and recency. Provider specialty from credentialing, address from the directory feed, and so on. Stewards decide this, not engineers.                                                         |
| **Stewardship queue**     | Human review for matches in the uncertain band. Size the queue before you go live — an unstaffed match queue stops the whole thing.                                                                                              |
| **Crosswalk persistence** | The source-ID-to-golden-ID crosswalk is itself a governed, versioned data product with full history. It is the most reused asset MDM produces.                                                                                   |
| **Feedback to source**    | Where possible, push confirmed corrections back to the source system. Otherwise the same duplicates return next cycle.                                                                                                           |

The honest position: match rates in healthcare provider data are hard. NPIs are reused across
locations, specialties conflict between sources, and directory data is stale by nature. Set
expectations on match rate and manual-review volume at the start, from direct profiling rather than
a vendor benchmark — a stewardship queue sized from a benchmark gets understaffed.

---

## Access management and HIPAA controls

The enforced principle: **access is granted to groups, bound to roles, derived from data
classification, and reviewed on a schedule.** No standing individual grants in production. Ever —
making that true has meant revoking a senior person's direct grant.

| Control                                | Implementation                                                                                                                                |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Minimum necessary**                  | Role-based group grants scoped to the narrowest catalog/schema that satisfies the job. Default deny.                                          |
| **Column-level protection**            | PHI and PII columns masked by classification tag; clear-text access is a separate, logged entitlement                                         |
| **Row-level filtering**                | Line-of-business, plan and region filters applied through catalog row filters, so one table serves many audiences safely                      |
| **No service accounts with passwords** | Managed identities and workload identity federation; no long-lived keys in pipelines or notebooks                                             |
| **Network isolation**                  | Private endpoints for data services; no public exposure of storage or warehouse endpoints                                                     |
| **Encryption**                         | At rest with customer-managed keys where required, in transit everywhere                                                                      |
| **Access reviews**                     | Quarterly per domain, steward-attested, evidence retained. Automated reports of unused access drive revocation.                               |
| **Joiner/mover/leaver**                | Group membership driven from the identity source; a role change removes access automatically. Manual deprovisioning does not happen reliably. |
| **Audit logging**                      | Query-level audit logs retained per policy, queryable, covering who accessed which classified data and when                                   |
| **Lower environments**                 | No production PHI in dev or test. Synthetic or de-identified data, with the de-identification method documented.                              |
| **Break-glass**                        | Time-boxed elevated access with approval and automatic expiry, fully logged and reviewed after every use                                      |
| **Business associate boundaries**      | Data sharing with partners through governed mechanisms (Delta Share, external data sharing) with the agreement recorded against the share     |

The control that auditors engage with most is **joiner/mover/leaver automation**, because it is the
one that fails silently everywhere. The second is **evidence of the access review actually
happening**, with an attestation and a date, not a policy saying it should.

---

## The audit evidence pack

A **98% regulatory audit pass rate** came down to one structural decision: evidence is
generated by the platform continuously, not assembled by people at audit time. Assembled evidence is
always incomplete, always late, and always produces findings about the gaps in the assembly.

What the pack contains, all produced from platform metadata:

| Evidence                                                         | Source                               | Refresh    |
| ---------------------------------------------------------------- | ------------------------------------ | ---------- |
| Data inventory with classification and ownership                 | Catalog export                       | Daily      |
| Access control matrix: group, grant, scope, members              | Catalog grants + identity provider   | Daily      |
| Access review attestations with reviewer and date                | Governance workflow                  | Quarterly  |
| Column-level lineage for every regulated measure                 | Platform lineage metadata            | Daily      |
| Data quality rule inventory, thresholds, and pass rates by cycle | Quality framework                    | Per cycle  |
| Quality incident log with triage, root cause and resolution      | Ticketing + quality events           | Continuous |
| Policy exception register with approvers and expiry dates        | Governance workflow                  | Continuous |
| Change history for pipelines and models                          | Source control + CI records          | Continuous |
| Audit log extracts for access to classified data                 | Platform audit logs                  | Continuous |
| Retention and disposal records                                   | Lifecycle policy + archive manifests | Monthly    |
| Council decision log                                             | Council minutes                      | Monthly    |
| Measure certification records (HEDIS, Stars)                     | Certification workflow               | Per cycle  |

A **mock audit runs twice a year** against the pack, with someone who did not build it asking
the questions. Every real finding taken was something the mock audit would have caught.

---

## The lesson

**Governance adopted as policy fails. Governance enforced in the platform works.**

The first version of this operating model had a charter, a council, a stewardship model, standards
documents and a training program. Compliance was partial and decayed. The reason is simple and not
about culture: the compliant path was longer than the non-compliant one. An engineer under delivery
pressure takes the shorter path, and should not be blamed for it.

What changed the outcome was moving each policy into a control with three properties: it is
**enforced at the point of work** (CI, pipeline, catalog), it is **the default path** so compliance
is easier than avoidance, and **the exception is available but visible and expiring**. Ownership
required for promotion. Quality rules that can fail a load. Access only through groups. Lineage
captured automatically. Contracts checked in CI.

Three corollaries. **Do not write a policy you cannot enforce** — an unenforceable policy teaches
people that policies are optional, which damages the enforceable ones. **Always provide the
exception path**, because a control with no exception path gets bypassed entirely, usually by
someone senior, and then the control is dead; a logged, expiring exception keeps the control intact
and gives you the backlog. And **governance needs a product roadmap** — controls are software, they
need a team, a backlog and releases. Governance treated as a documentation exercise produces
documentation.

---

## How to use this asset

|                |                                                                                                                                                                                                       |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Input**      | Domain boundaries, named stewards with committed time, catalog and platform access, current audit findings, critical data element list                                                                |
| **Output**     | Council charter and decision log, RACI, quality framework with in-pipeline rules and published scores, data contract template and SLA tiers, access model, continuously generated audit evidence pack |
| **Duration**   | 8–12 weeks to stand up; 2–3 quarters for quality scores to move materially                                                                                                                            |
| **Pairs with** | [`modernization-playbook.md`](modernization-playbook.md), [`data-ai-maturity-model.md`](data-ai-maturity-model.md), [`../01-ResponsibleAI/`](../01-ResponsibleAI/)                                    |

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
