# Reference Architectures: Decide Once, Reuse Everywhere

**A reference architecture is not documentation. It is a decision already made, with the rationale
attached, so the next team does not have to make it again — and so the design review can be about
what is genuinely new.**

Most architecture practices produce diagrams nobody builds from. The diagram describes a system
after it shipped, the decisions behind it live in one person's memory, and the next program starts
from a blank page and relitigates the same five questions: canonical model or FHIR-native, one
governance plane or per-engine permissions, Terraform or Bicep, when a graph earns its cost, how
much autonomy an agent gets. Each round costs weeks and arrives at a slightly different answer, so
nothing is reusable.

This practice runs the other way round. A reference architecture is written before it is needed,
carries its decision rationale and its trade-offs in the same document, and is the thing a design
review reviews _against_. The architect's job in review becomes narrow and useful: show where this
solution follows the reference, show where it deviates, and justify the deviation. That is a
one-hour conversation instead of a three-week discovery.

The result, in practice: reference architectures and modernization accelerators cut solution design
and development cycle time **40%**, which is most of how a portfolio grew from **$14M to $25M+** in
12 months. New-client data onboarding went from **10 weeks to 2**. Across **14+ modernizations** the
same designs were reused rather than rediscovered.

> **Provenance.** These are career outcomes. Everything in this folder is independent reference work
> built on public standards and synthetic data, with no client systems, proprietary code, or PHI.

Ownership of this practice is direct. The current role sets the architecture standards, patterns and
reference designs for a large-scale multi-cloud data and platform program across Azure, AWS and GCP,
with approver authority on the path that takes a solution from intake to build. Authored the seven
references below, chairs the weekly design review that holds solutions against them, and grants or
refuses every variance. The organisation behind them is 40 engineers and architects across 4
teams and 3 geographies, run through 4 direct-report leads on a **$12M** annual budget, serving
three payer and provider organisations. Reporting to the executive committee and the client
governance board on this portfolio runs quarterly.

<!--
> 🖼 **Figure 1 — The reference architecture stack.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** that the seven references in this folder are one stack, not seven unrelated documents
>   — each layer depends on the one beneath it and the governance plane cuts across all of them.
> - **Contains:** five horizontal bands, bottom to top: (1) _Multi-cloud landing zone_ — identity,
>   network, keys, logging, IaC, delivery; (2) _Healthcare lakehouse_ — landing, bronze, silver,
>   gold; (3) _Data mesh and data products_ — 12 domain columns feeding a marketplace strip; (4)
>   _RAG and GraphRAG_ — retrieval, graph, citations, evals; (5) _Agentic AI platform_ — control
>   plane over data plane. A full-height column on the left labelled _Interoperability — FHIR,
>   HL7v2, X12, terminology, MPI_ feeding bands 2 and 3. A full-height column on the right labelled
>   _Governance — one catalog, one grant model, one audit path_ touching every band. A thin footer
>   strip labelled _ADRs — the rationale behind every box above_. Small callout on the right edge:
>   "design review and approval gate" with an arrow into bands 2 through 5.
> - **Style:** clean enterprise architecture poster, flat vector, muted blue and grey tones with one
>   accent colour for the governance column, generous whitespace, legible at 1600px wide, light
>   background, no vendor logos.
> - **File:** `images/reference-architecture-stack.png`
> - **Size:** 1600×900
-->

_When an image in this folder is ready, it replaces its spec block with:_
`<p align="center"><img src="images/name.png" alt="..." width="900"></p>`

---

## What is in this folder

| Architecture                                                       | Cloud           | Pattern                                                                                                  | Primary use                                                                                                           |
| ------------------------------------------------------------------ | --------------- | -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| [`healthcare-lakehouse.md`](healthcare-lakehouse.md)               | Azure, AWS      | Medallion lakehouse — Databricks, Delta Lake, Unity Catalog; Snowflake where it fits                     | The core data platform. Claims, clinical, member and provider data unified for BI, regulatory reporting and ML.       |
| [`multi-cloud-landing-zone.md`](multi-cloud-landing-zone.md)       | Azure, AWS, GCP | Landing zone — tenancy, network, identity, secrets, keys, logging, Terraform and Bicep, GitHub Actions   | The foundation everything deploys onto. HIPAA-relevant controls as properties of the platform.                        |
| [`data-mesh-and-data-products.md`](data-mesh-and-data-products.md) | Azure           | Data mesh and data-as-a-product with a products marketplace                                              | The operating model above the platform. Domain ownership, data contracts, delivery SLAs, federated governance.        |
| [`healthcare-interoperability.md`](healthcare-interoperability.md) | Azure, AWS      | FHIR facade over a governed lakehouse; HL7v2, EDI/X12, terminology, MPI                                  | Standards-based exchange. CMS Interoperability rules, Da Vinci IGs, legacy flat-file and EHR reporting modernization. |
| [`rag-and-graphrag-platform.md`](rag-and-graphrag-platform.md)     | Azure, AWS      | Hybrid retrieval, reranking, knowledge graph, citation enforcement, permission-aware retrieval           | Production RAG and GraphRAG. Prior auth, UM, risk adjustment, HEDIS/Stars, enterprise assistants.                     |
| [`agentic-ai-platform.md`](agentic-ai-platform.md)                 | Azure, AWS      | Control plane / data plane split, tool registry and permissioning, approval workflow, budget enforcement | Running agents in an enterprise under least privilege, with an audit trail and a spend ceiling.                       |
| [`payer-provider-network-digital-twin.md`](payer-provider-network-digital-twin.md) | Azure, AWS      | Network digital twin — governed data foundation, behavioural + deterministic simulation, constrained optimization, GenAI scenario copilot | Simulating and optimizing the provider network — adequacy, access, quality (HEDIS/Stars) and total cost — before a contract or a filing. |
| [`adr-template.md`](adr-template.md)                               | —               | Architecture decision records                                                                            | The standard ADR format, how ADRs drive design review, and two worked examples on real decisions.                     |

How they fit together:

```mermaid
graph TB
    LZ["Multi-cloud landing zone<br/>identity, network, keys,<br/>logging, IaC, delivery"]
    LAKE["Healthcare lakehouse<br/>medallion, Unity Catalog,<br/>canonical model, gold marts"]
    INTEROP["Interoperability<br/>FHIR, HL7v2, X12,<br/>terminology, MPI"]
    MESH["Data mesh and data products<br/>domain ownership, contracts,<br/>SLAs, marketplace"]
    RAG["RAG and GraphRAG<br/>retrieval, graph,<br/>citations, evals"]
    AGENT["Agentic AI platform<br/>control plane, tools,<br/>approvals, budgets"]
    RAI["Responsible AI gates<br/>../01-ResponsibleAI/"]
    ADR["ADRs<br/>the rationale behind<br/>every box above"]

    LZ --> LAKE
    INTEROP --> LAKE
    LAKE --> MESH
    LAKE --> RAG
    MESH --> RAG
    RAG --> AGENT
    LZ --> AGENT
    RAI -.->|"approval and monitoring<br/>obligations"| RAG
    RAI -.-> AGENT
    ADR -.-> LZ
    ADR -.-> LAKE
    ADR -.-> INTEROP
    ADR -.-> MESH
    ADR -.-> RAG
    ADR -.-> AGENT
```

---

## What a reference architecture is for

Three things, in order of how much they are worth.

**Faster approvals.** This is the big one and it is not obvious until you have run the board. When a
solution follows an approved reference, the review covers only the deviations. The reference has
already absorbed the security review, the HIPAA control mapping, the cost model and the operability
questions. A solution that is 90% reference gets a one-hour review. A solution designed from scratch
gets three weeks, because every one of those questions is open again. The 40% cut in solution design
and development cycle time is mostly this.

**Consistency that survives staff turnover.** An estate where every program made its own
foundational choices cannot be operated by one platform team, cannot be audited once, and cannot
absorb a departure. Consistency is not an aesthetic preference; it is what makes an estate
supportable at 40 engineers across 3 geographies.

**Reuse that is real, not aspirational.** Reuse only happens when the reusable thing is better than
what a team would build in the time they have. A reference architecture backed by Terraform modules,
a pipeline scaffold and a working ingestion framework gets used. A reference architecture that is
only a diagram gets ignored, politely.

What a reference architecture is **not**: a description of a system that exists, a vendor
architecture diagram, or a mandate without an escape hatch. All three fail for the same reason —
they do not help the person who has a deadline.

---

## The C4 levels in use, and why not all of them

C4 gives four levels. The first three earn their place selectively; the fourth almost never does.

| Level             | What it shows                                                                 | When to draw it                                                                                                                                                                                                                                                       |
| ----------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1 — Context**   | The system, its users, and the systems it talks to                            | **Almost always.** It is the cheapest diagram to draw and the one that surfaces missing scope. More design review disagreements are resolved at level 1 than anywhere else, because they turn out to be scope disagreements, not design disagreements.                |
| **2 — Container** | The deployable and runtime pieces inside the system, and how they communicate | **Almost always.** This is the working diagram. It is what gets reviewed, what the security team reads, and what the build is organized around. If only one diagram is drawn, it is this.                                                                              |
| **3 — Component** | The internals of one container                                                | **Selectively.** Only where the internals carry a decision worth reviewing — a permission filter that must run pre-ranking, an orchestrator's failure handling, an identity resolution flow. Drawing level 3 for every container produces documentation nobody reads. |
| **4 — Code**      | Classes and relationships                                                     | **Essentially never.** The code is the truth and it changes weekly. A level 4 diagram is stale before the sprint ends. Generate it from code if you need it.                                                                                                          |

Sequence diagrams appear here more than C4 strictly calls for, because some decisions are only
legible as a flow: a private endpoint resolution path, an approval suspension and resume, a
permission filter applied before reranking. A box diagram cannot show ordering, and in those cases
ordering _is_ the control.

**The rule the practice holds to: do not force all three levels for every architecture.** A level-3
diagram drawn out of completeness is a maintenance liability. Draw the level that carries a
decision. Skip the rest.

---

## How a reference design moves through review and approval

```mermaid
flowchart TD
    INTAKE["Intake<br/>business need, constraints,<br/>volumes, regulatory scope"] --> TRIAGE{"Does an approved<br/>reference cover this?"}
    TRIAGE -->|"yes, fully"| FAST["Fast path<br/>conformance check only<br/>~1 hour"]
    TRIAGE -->|"yes, with deviations"| DEV["Variance request<br/>per deviation"]
    TRIAGE -->|"no reference exists"| NEW["Full design review<br/>and a candidate<br/>new reference"]

    DEV --> DR["Design review board<br/>architecture, security,<br/>platform, domain lead"]
    NEW --> DR
    FAST --> BUILD

    DR --> ADRG["ADRs drafted for every<br/>costly-to-reverse decision"]
    ADRG --> DRD{"Review outcome"}
    DRD -->|"approved"| THRESH{"Cost, risk or<br/>enterprise impact<br/>above threshold?"}
    DRD -->|"conditions"| COND["Specific conditions to meet,<br/>re-review scheduled"]
    DRD -->|"rejected"| BACK["Back to design<br/>with written reasons"]
    COND --> DR
    BACK --> DR

    THRESH -->|"yes"| SAB["Solution approval board<br/>funding, risk acceptance,<br/>portfolio fit, delivery capacity"]
    THRESH -->|"no"| BUILD
    SAB --> BUILD["Build<br/>against the reference<br/>and the ADRs"]

    BUILD --> HAND["Environment handoff<br/>criteria met: IaC, evals,<br/>runbooks, monitoring, cost tags"]
    HAND --> PROD["Production"]
    PROD --> FEED["Feedback<br/>what the reference got wrong"]
    FEED -->|"pattern recurs<br/>across programs"| UPDATE["Reference updated,<br/>new ADR, old one superseded"]
    UPDATE -.-> TRIAGE
```

**The two boards are separated deliberately, because conflating them wastes everybody's time.**

_Design review_ asks: is this technically sound, does it follow the reference, are the deviations
justified, are the decisions recorded, is it operable and secure. Chaired directly. Membership is
architecture, security, platform engineering and the owning domain lead. It meets weekly and runs on
pre-reads.

_Solution approval_ asks: fund this or not, accept the residual risk or not, does it fit the
portfolio, is there capacity. The seat here sits alongside the budget owner — on this program the
two are the same person. It meets less often and does not re-run the technical review; it reads the
design review's outcome. Splitting the two boards was a deliberate call, prompted by watching one
board try to do both and spend an hour on funding while the security question went unasked.

**The pre-read rule is what makes review work, and it is the rule enforced hardest.** Material
circulates 48 hours ahead, ADRs included. No pre-read, no slot — reviews on senior people have been
rescheduled for this. It was unpopular for about a month and then became the thing people valued
most, because reviews stopped being presentations and became decisions.

**The feedback loop at the bottom is the part most practices skip.** A reference architecture that
never changes is being ignored, not followed. When the same deviation is requested by three
programs, the reference is wrong and gets updated — with a new ADR, and the old decision marked
superseded rather than edited away.

### Environment handoff criteria

A design is not done when it is approved. It is done when it meets the handoff criteria set here,
which are the same for every program and which will hold a go-live:

- Infrastructure defined in code, deployed through the pipeline, drift detection on
- Data quality SLOs declared in the contract and enforced in the pipeline
- Monitoring and alerting routed to the owning team's on-call, not to the platform team
- Runbooks for the top failure modes, written by the people who will be paged
- Cost tags applied and unit-cost reporting live
- For AI workloads: eval suite in CI, risk tier registered, approval record on file
- Named owner, published in the catalog

---

## When a team is allowed to deviate

Deviation is normal and has to be easy, or teams stop asking and just do it quietly. A reference
architecture that cannot be deviated from becomes a thing people route around, and then you have
neither consistency nor visibility.

**The variance request** is a one-page form, authored here and still in use. It goes to design
review with the solution, and these are the fields a team fills in:

| Field                                    | What it must say                                                                                                                                                                                                                        |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Which reference, which element**       | Precisely what is being deviated from. Not "the lakehouse reference" — "the silver layer canonical model, for this one feed".                                                                                                           |
| **What you are doing instead**           | The alternative, concretely.                                                                                                                                                                                                            |
| **Why the reference does not work here** | A constraint, not a preference. A contractual isolation clause, a volume profile the reference was not sized for, a regulatory requirement, a source system that cannot do CDC. "The team is more familiar with X" is not a constraint. |
| **What it costs**                        | Operational burden, non-standard tooling, loss of reuse, extra support load. Named honestly.                                                                                                                                            |
| **Blast radius**                         | Who else is affected. A deviation inside one pipeline is cheap. A deviation in the governance plane or the identity model is not.                                                                                                       |
| **Duration**                             | Permanent, or time-boxed with a convergence plan and a date. Most variances should be time-boxed.                                                                                                                                       |
| **Owner**                                | Who carries the operational cost of being non-standard.                                                                                                                                                                                 |

This is the test applied when the request reaches the board:

```mermaid
flowchart TD
    V["Variance request<br/>at design review"] --> PLANE{"Does it touch the<br/>governance plane, the identity<br/>model, or PHI handling?"}
    PLANE -->|yes| NO1["Refused.<br/>Regulatory floor or<br/>estate-wide join key.<br/>No exceptions."]
    PLANE -->|no| CONS{"Is the reason a constraint<br/>or a preference?"}
    CONS -->|"preference"| NO2["Refused.<br/>Nothing breaks if they<br/>follow the reference."]
    CONS -->|"constraint"| EV{"Is there evidence?<br/>volumes, contract clause,<br/>source limitation"}
    EV -->|no| BACK["Back for evidence.<br/>Not a rejection."]
    EV -->|yes| BLAST{"Blast radius<br/>beyond one pipeline?"}
    BLAST -->|yes| TIME["Approved time-boxed<br/>convergence plan + date<br/>+ named owner"]
    BLAST -->|no| PERM["Approved<br/>recorded in the<br/>variance log"]
    TIME --> LOG["Quarterly variance review"]
    PERM --> LOG
    LOG -->|"same deviation from<br/>three programs"| FIX["My reference is wrong.<br/>Update it, new ADR."]
```

**What gets approved readily.** Performance-driven deviations with evidence — a materialized gold
table instead of row filters for a latency-critical read. Source-constrained deviations — a
flat-file feed because the source system genuinely cannot do CDC. Time-boxed deviations with a real
convergence plan.

**What gets refused.** Deviations in the governance plane — one catalog, one grant model, one audit
path, no exceptions. Deviations in the identity model, including the member and provider MPI;
federated identity resolution breaks the ability to join products, which destroys the value of the
whole estate. Deviations in PHI handling and private connectivity, which are regulatory floors, not
design choices. And convenience deviations dressed as constraints, which is the most common category
and the easiest to spot: the question is what breaks if they follow the reference, and a convenience
deviation has no answer.

A minority of requests get refused, and the reason is written down every time. The regrettable ones
are the early cases where a governance-plane exception went through to keep a date — they came back
as audit findings, and unwinding them took longer than the delay would have cost.

**Variances are tracked and the log is read quarterly.** An untracked variance becomes permanent by
accident. A quarterly read surfaces two useful things: which time-boxed variances are quietly
becoming permanent, and which deviation keeps recurring — because that one means the reference is
wrong, not the team.

---

## How these are kept from going stale

The failure mode of an architecture practice is a library of beautiful documents describing a
platform that changed eighteen months ago. Four habits:

**Every reference carries its decision table.** The trade-offs are in the same document as the
diagram. A reader can tell what was considered and rejected, which is what makes the document
reviewable rather than merely readable.

**Every reference says what it would do differently.** A reference architecture with no stated
regrets is either new or dishonest. The "Lessons learned" section is the part senior
engineers read first, and it is where most of the transferable knowledge actually is.

**References are backed by something executable.** Terraform modules, a pipeline scaffold, an
ingestion framework, an eval harness. The accelerators are what make the reference the fastest path,
and the fastest path is the one teams take.

**ADRs have a "revisit when" field.** Stated conditions for reopening a decision. This is what stops
a 2022 trade-off being defended in 2026 because nobody remembered it was a trade-off. See
[`adr-template.md`](adr-template.md).

---

## Related

- [`../00-Overview/README.md`](../00-Overview/README.md) — the repository and how the layers fit
  together
- [`../01-ResponsibleAI/`](../01-ResponsibleAI/) — the governance gates the AI architectures produce
  evidence for
- [`../03-Projects/`](../03-Projects/) — where these patterns were applied

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
