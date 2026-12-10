# Multi-Cloud Is an Inheritance, Not a Strategy

**Almost nobody chose multi-cloud. They acquired it, merged into it, or let three business units buy
independently for four years. The job is not to justify it and not to undo it. The job is to make it
cheap to live with.**

The architecture standards here run across Azure, AWS and GCP in payer and provider
estates, including a payer data modernization led on GCP alongside existing Azure and AWS
footprints. The role chairs the design reviews and solution approvals that apply those standards, and
set the multi-cloud reference architecture and integration patterns that kept the designs consistent
and reusable across all three. That spread was not chosen. It arrived. What was chosen was which
parts of it to standardize and which parts to leave native — and that choice is the entire content
of multi-cloud architecture work. The two lists below are that standard, not a survey of options.

> **Provenance.** These are career outcomes from programs led in HIPAA-regulated payer and
> provider environments. Nothing here reproduces client systems, proprietary code, or PHI.

## The honest origin story

When a CIO presents multi-cloud as a strategy, the question worth asking is when the second cloud
arrived and why. The answers that actually come back:

- An acquisition came with a platform and a team, and consolidating it was a two-year project that
  nobody would fund against the alternative of leaving it alone.
- A business unit bought its own cloud because central IT's intake queue was six months long.
- A specific managed service was better on a specific cloud, a team used it, and it became
  load-bearing.
- A client or partner required their cloud for a shared data product or a data-residency obligation.
- Procurement wanted a credible second quote during a renewal, so a real workload was moved.

Only the last two are strategy, and the last one is strategy executed as architecture. The rest is
history. There is nothing wrong with history. There is something wrong with retroactively dressing
it up as a portability thesis, because that framing leads directly to the most expensive mistake
available: trying to abstract the clouds away.

## Standardize the control plane, not the data plane

This is the line held at the approval board, and it is the one claim in this essay to defend
hardest.

> **Pattern — Control-plane / data-plane split:** Standardize identity, IaC, the governance plane and integration contracts across clouds; leave the managed data services, runtimes and networking primitives native, because their value is in being specific.

| Standardize this                               | Why it pays                                                                                                                                                                                                                                                                                                                           |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identity and access model**                  | One way to express who can reach what. Federated identity, workload identity, no long-lived keys. This is the single highest-return standardization and it is also a compliance requirement rather than a preference.                                                                                                                 |
| **Infrastructure as code**                     | One language and one pipeline shape — Terraform across clouds, with cloud-native modules underneath. Not one module that deploys anywhere; one toolchain, one review path, one state discipline.                                                                                                                                      |
| **Governance plane**                           | Catalog, classification, lineage, data contracts, quality assertions, audit evidence. These are organizational concepts, not cloud concepts, and letting them fork is how you end up with three different answers to a regulator's question.                                                                                          |
| **Integration patterns**                       | How systems exchange data: file landing conventions, event schemas, X12 and FHIR handling, idempotent ingestion, late-arriving data, replay. Cross-cloud data movement is where most incidents live, so pattern reuse is directly operational.                                                                                        |
| **Reference architectures**                    | The named designs teams build from — healthcare lakehouse, landing zone, RAG platform, interoperability pipeline — expressed once, with per-cloud realizations. Written as the approved starting point rather than as guidance, which is what made solution design and development cycle time fall 40% across the portfolio. |
| **CI/CD and environment promotion**            | One release model, one set of governance gates, one definition of done. An engineer should be able to move between teams without relearning how to ship.                                                                                                                                                                              |
| **Observability, tagging and cost allocation** | You cannot run FinOps across three clouds without a single tagging taxonomy agreed before the spend happens.                                                                                                                                                                                                                          |
| **Security baselines**                         | Encryption, private networking posture, key management policy, PHI handling. Expressed as policy with per-cloud implementations.                                                                                                                                                                                                      |

And the list not to abstract, which is the harder half of the standard to defend in a design
review:

| Do not abstract this                      | Why abstraction loses                                                                                                                                                                                                                    |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Managed data services**                 | Databricks, Snowflake, BigQuery, Synapse, Fabric. The value you buy is the proprietary part — the optimizer, the catalog integration, the serverless behavior, the ecosystem. An abstraction that works on all of them keeps none of it. |
| **Streaming and orchestration internals** | Kafka semantics, Airflow operators, native event services. Standardize the _contract_ (schema, delivery guarantee, replay) and let the implementation be native.                                                                         |
| **Networking and security primitives**    | Private endpoints, service perimeters, and VPC constructs are genuinely different models. A unifying layer here produces a system nobody can reason about during an incident, which is exactly when you need to.                         |
| **ML and AI platform runtimes**           | Model serving, vector stores, GPU scheduling. Standardize the governance gates and the evaluation harness. Do not standardize the runtime.                                                                                               |
| **The data model, per cloud**             | Standardize the semantic definitions. Do not force one physical model across engines with different performance characteristics.                                                                                                         |

The underlying principle: **standardize the things whose value comes from being the same everywhere,
and leave native the things whose value comes from being specific.**

Identity has to be the same everywhere or it is not a control. A query optimizer has no value in
being the same everywhere; its value is in being good.

That split did not arrive cleanly. Early on, an internal abstraction over the data
platforms — one interface, three engines underneath — was backed on exactly the portability
reasoning this essay argues against. It worked, slowly, and the cost showed up in an unbudgeted
place: the layer needed its own maintainers, it lagged every vendor release, and engineers debugging
a production incident had to go through in-house code before they could reach the vendor's. Killing
it and keeping the contracts at the boundaries instead is where the two lists above come from.

```mermaid
flowchart TD
    subgraph Common["Common plane — one of each"]
        ID[Identity and access policy]
        GOV[Catalog, lineage, contracts, audit]
        IAC[Terraform toolchain and CI/CD]
        PAT[Integration patterns and reference architectures]
        FIN[Tagging, cost allocation, observability]
    end
    Common --> AZ[Azure realization<br/>ADLS Gen2, Databricks,<br/>Synapse, Fabric, Power BI]
    Common --> AW[AWS realization<br/>S3, Databricks,<br/>Snowflake, EKS]
    Common --> GC[GCP realization<br/>BigQuery, Cloud Storage,<br/>Dataproc]
    AZ --> X[Native services, native<br/>performance, native tooling]
    AW --> X
    GC --> X
```

## The cost of portability, stated specifically

"Keep it portable" sounds prudent and is usually a tax paid indefinitely against an event that never
happens. Here is what it costs, in the terms worth using when a steering committee asks.

**You give up the best 20% of every platform.** Lowest-common-denominator design means no Unity
Catalog-native governance, no BigQuery-specific optimization, no Fabric sharing model, no serverless
behaviors that differ across clouds. In practice that is where a large share of the performance and
operational simplicity lives.

**You build and own an abstraction layer.** It needs a team, a roadmap, upgrade testing against
three vendors' release cycles, and documentation. It is a product with no customers outside your
company. It is also the thing that will be blamed for every incident, fairly or not.

**You slow every team down by a layer of indirection.** Debugging goes through your abstraction
before it reaches the vendor's. Vendor support becomes harder because your usage pattern is unusual.

**You hire for a skill set that does not exist in the market.** Engineers know Databricks or
BigQuery. Nobody knows your abstraction, so every hire has a longer ramp, and the knowledge cannot
be replaced from outside.

**And the migration you were preserving optionality for still costs most of what it would have cost
anyway**, because the expensive parts of a platform migration are data movement, semantic
reconciliation, downstream consumer migration, re-validation of regulated reporting, and retraining
people. Portable compute code does not help with any of those. Across 14 or so modernizations,
portability has never meaningfully reduced the cost of an actual move. It has repeatedly reduced the
quality of the platform in the years before the move did not happen.

What _does_ reduce migration cost is open table formats and clean contracts at the boundaries: Delta
or Iceberg on object storage, declared schemas, documented semantics, no business logic trapped in a
proprietary orchestration DSL. That is cheap and worth doing. It is portability of the _data_, not
of the _platform_, and the two get conflated constantly.

## The counter-arguments worth taking seriously

**"Multi-cloud gives us negotiating leverage."** It can, but only in a specific form. Leverage comes
from a _credible, demonstrated_ ability to place the next workload elsewhere — not from running
everything twice. One real production footprint on a second cloud, with a team that knows it and a
reference architecture that works there, is enough to change a renewal conversation. Full workload
portability is not required and does not add leverage proportional to its cost. If your second cloud
exists only to create leverage, size it to that purpose and stop there.

**"Acquisitions will keep happening."** True in payer and provider markets, and this is the
strongest argument for the position in this essay — but notice it argues for a standardized
_governance and integration_ plane, not for abstraction. What makes an acquired platform cheap to
absorb is that you can extend identity to it, catalog it, apply your contracts and connect it to
your integration patterns in a quarter. Whether its Spark jobs are portable is almost irrelevant.

**"Data residency and resilience require it."** Residency is real: a workload has been placed
on a specific cloud here because a region there was the only compliant option. That is a legitimate
reason for a second cloud and it does not imply abstraction either — it implies the governance plane
must span clouds, which is the same conclusion. On resilience, more skepticism is warranted.
Cross-cloud active-active for a healthcare data platform is enormously expensive and the failure modes it
protects against are rarer than the failure modes it introduces. Most organizations asking for it
would get more availability for less money by fixing their single-cloud multi-region posture, their
dependency hygiene and their runbooks. If a regulator or a contract requires cross-cloud resilience,
scope it to the specific workload that needs it, not the estate.

**"Three clouds means three times the skills."** Partly true and it is the real cost of this
position. The mitigation is that the common plane is where most of the day-to-day work lives, so a
team's primary expertise is in the pattern rather than the cloud, with deep native expertise
concentrated in a smaller platform group per cloud. It is still more expensive than one cloud.
Anyone telling you otherwise is describing the abstraction fantasy.

## For a CIO who has inherited three clouds

Do not start with a consolidation program. It is the most expensive possible first move and it fails
politically before it fails technically.

Start by getting one identity model, one IaC toolchain, one governance plane and one set of
integration patterns across what you already have. That is the order to run it in, and it is mostly
organizational work that does not require moving data — which is what converts an accident into
something operable. The two tests that matter: can a team stand up a compliant environment on any of
the clouds from the same pipeline, and can an audit question be answered once instead of three times.

Then consolidate opportunistically. When a platform needs a major version upgrade, a contract comes
up for renewal, or a team is rebuilding anyway, that is when moving is cheap. Consolidation that
happens as a side effect of work you were doing anyway is nearly free. Consolidation as a program is
a line item with no business outcome attached, and it will be cut in the first bad quarter — after
you have spent half of it.

And resist the thing that will be proposed in the second month, which is a unified data platform
abstraction. It will be presented as the way to make multi-cloud manageable. Having built one: it is
the way to make multi-cloud permanent, slow and unstaffable.

Multi-cloud is a condition, like technical debt on a balance sheet. You manage conditions. You do
not redeem them, and you do not pretend you chose them.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
