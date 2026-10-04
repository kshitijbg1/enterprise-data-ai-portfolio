# The Gap Between a Working Model and a Production AI Capability Is a Platform Problem

**A model that answers well in a notebook is maybe 20% of the work. The other 80% is the platform:
the pipeline that ships it, the runtime that serves it, the telemetry that tells you it is still
working, and the gates that keep it inside policy.**

I own the architecture and the delivery for the platform this folder describes. I set the reference
design, chaired the design reviews that approved every capability onto it, and directed platform
delivery on Kubernetes with Terraform-managed infrastructure as code and ModelOps/LLMOps pipelines
with CI/CD automation, drift monitoring and automated evaluation. The platform team sits inside the
40-person organisation I run through four leads across three geographies, serving three payer and
provider accounts. On the data side I own the engineering quality standards and the environment
handoff criteria that pipelines have to clear before they are allowed into production.

I have watched the half-platform failure from the inside, and it follows a script. The pilot is
impressive, so the organization funds ten more. Each team builds its own retrieval layer, its own
prompt store, its own evaluation script, its own way of getting a secret into a container. Six
months later there are ten half-platforms, no shared telemetry, and nobody can answer a simple
question: is use case four better or worse than it was last Tuesday? That question is what made me
stop funding pilots and build a platform.

So I decided to run the platform as a product with internal customers, not as a service that
application teams file tickets against. The ticket model had made my team the bottleneck on every
use case, and it gave application teams no reason to stay on the governed path. A product model
gives them a paved road: a way to register a model, version a prompt, wire a retrieval index, run an
evaluation suite, deploy behind a gateway, and see their own latency, cost and quality numbers.
Teams that need to leave the paved road may, but they own the consequences. The rule I hold the
platform team to is that the governed path has to be the fastest path. If it is not, governance is a
tax and engineers will route around it, and then I lose the telemetry that makes governance possible
at all.

The result, in practice: enterprise AI assistants scaled to **6,000 active users** and **35K
conversations per month** at **25% ticket deflection**, holding a **98% quality SLA** across
production models. On the data side, **50+ production pipelines**, **30TB+ under governed
management**, data quality from **68% to 91%**, and analytics latency from **6 hours to 30
minutes**. Agentic coding tools went org-wide to **1,200 engineers** inside a secure SDLC, lifting
engineering throughput **45%** and cutting defect escape rate **30%**.

> **Provenance.** These are career outcomes from platform and delivery work I led. Everything
> runnable or illustrative in this folder is independent reference material built on synthetic data
> and public standards, with no client systems, proprietary code, or PHI.

## What is in this folder

| File                                                                         | What it covers                                                                                                                                            |
| ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`llmops-and-modelops.md`](llmops-and-modelops.md)                           | The delivery pipeline for AI systems. Versioning the whole system, not just the weights. Promotion gates, MLflow registry, canary and shadow, rollback.   |
| [`dataops.md`](dataops.md)                                                   | The operational discipline underneath. Pipeline standards, data quality testing, freshness SLOs, orchestration, on-call for data, and the ETKL framework. |
| [`observability-and-monitoring.md`](observability-and-monitoring.md)         | What you watch in a production AI system across four layers, how drift actually shows up, and how the 98% quality SLA was measured and held.              |
| [`platform-on-kubernetes.md`](platform-on-kubernetes.md)                     | The runtime. GPU scheduling, bursty autoscaling, serving patterns, gateway, multi-tenancy, private networking in a HIPAA estate, Terraform IaC.           |
| [`secure-sdlc-and-governance-gates.md`](secure-sdlc-and-governance-gates.md) | How agentic coding tools got adopted across 1,200 engineers with automated gates, and how throughput and defect escape were measured honestly.            |

## The four planes

I design AI platforms as four planes with clear boundaries. I arrived at this split the hard way: my
first version put policy enforcement inside the runtime, so every governance change needed a serving
deploy and a change window. Mixing the planes is the most common cause of a platform that cannot be
changed safely.

```mermaid
flowchart TB
    subgraph CP["Control plane"]
        direction LR
        REG["Model and prompt registry"]
        POL["Policy and governance gates"]
        IAC["Terraform IaC and environments"]
        GW["Gateway: auth, routing, quotas"]
    end

    subgraph DP["Data plane"]
        direction LR
        ING["Ingestion and curation"]
        IDX["Retrieval indexes and graph"]
        FS["Feature and context store"]
        LIN["Lineage and Unity Catalog"]
    end

    subgraph EP["Evaluation plane"]
        direction LR
        GOLD["Golden sets and rubrics"]
        OFF["Offline eval in CI"]
        ONL["Online eval and sampling"]
        HIL["Human-in-the-loop review"]
    end

    subgraph OP["Observability plane"]
        direction LR
        INFRA["Infra and cost telemetry"]
        QUAL["Quality and drift signals"]
        TRACE["Request traces and tokens"]
        FB["User feedback capture"]
    end

    CP -->|"deploys and governs"| RT["Runtime: serving, orchestration, agents"]
    DP -->|"grounds"| RT
    RT -->|"emits"| OP
    RT -->|"sampled into"| EP
    EP -->|"gates promotion"| CP
    OP -->|"triggers rollback and alerts"| CP
```

Read the arrows, not the boxes. The loop that matters is runtime to observability to evaluation back
to the control plane. A platform without that loop closed is not a platform. It is a deployment
script with good intentions. Closing that loop is the thing I check first when I review someone
else's AI platform, and it is the thing that is most often missing.

> 🖼 **Figure 1 — The four-plane AI platform.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** that a production AI platform is four separate planes crossed by one runtime, held
>   together by a single closed feedback loop.
> - **Contains:** four stacked horizontal bands, top to bottom — **Control plane** (model and prompt
>   registry; policy and governance gates; Terraform IaC and environments; gateway: auth, routing,
>   quotas), **Data plane** (ingestion and curation; retrieval indexes and graph; feature and
>   context store; lineage and Unity Catalog), **Evaluation plane** (golden sets and rubrics;
>   offline eval in CI; online eval and sampling; human-in-the-loop review), **Observability plane**
>   (infra and cost telemetry; quality and drift signals; request traces and tokens; user feedback
>   capture). One vertical column labelled "Runtime — serving, orchestration, agents" crosses all
>   four bands. Arrows, labelled: control plane → runtime "deploys and governs"; data plane →
>   runtime "grounds"; runtime → observability "emits"; runtime → evaluation "sampled into";
>   evaluation → control plane "gates promotion"; observability → control plane "triggers rollback".
>   The last two arrows drawn heavier than the rest, with a small caption "the loop that makes it a
>   platform".
> - **Style:** clean enterprise architecture poster, flat vector, muted blue and grey tones with one
>   accent colour reserved for the feedback loop, legible at 1600px wide, light background, no
>   vendor logos.
> - **File:** `images/four-plane-ai-platform.png`
> - **Size:** 1600×900

When an image in this folder is ready, it replaces its whole spec block with
`<p align="center"><img src="images/four-plane-ai-platform.png" alt="The four planes of an AI platform" width="900"></p>`.

## What the platform offers as a product

These are the capabilities I hold my platform team accountable for, and the list I use when I review
another organisation's platform. If an application team has to build any of them itself, the
platform has a gap and the gap is mine, not theirs.

- **Registered artifacts.** One place to register a model, a prompt version, a retrieval index
  version, and the config that binds them. Everything deployed is addressable by a version.
- **A promotion path.** Dev to test to stage to prod with automated gates. No manual promotion into
  production, ever.
- **An evaluation harness.** Golden sets, rubrics, groundedness and safety checks that run in CI and
  again on production samples.
- **A gateway.** One ingress for every model call. Auth, tenant identity, routing, rate limits,
  token budgets, prompt-injection filtering, and full request logging.
- **Retrieval as a service.** Index build, refresh, chunking standards, embedding version pinning,
  and corpus-change detection. Teams should not be running their own vector stores.
- **Observability by default.** Latency, tokens, cost, groundedness, refusal rate and feedback for
  every request, attributed to a use case and a tenant, with no instrumentation work by the
  application team.
- **Guardrails in the path.** PHI detection and redaction, output filtering, and human-in-the-loop
  routing available as configuration, not as code each team writes.
- **Cost attribution.** Every request tagged to a use case. This is where the platform hands off to
  [AI FinOps](../06-AIFinOps/README.md).

## What I would do differently

Three honest lessons.

**I sequenced the evaluation plane wrong.** We had a working assistant in production before we had a
golden set with real clinical review behind it, because I chose to fund a second use case ahead of
the eval harness. Catching up cost more than building it early would have, and it cost clinical SME
time I had not budgeted. Build the evaluation plane before the second use case, not after the fifth.

**Do not let the paved road get slower than the dirt road.** The moment the governed path added two
weeks, teams routed around it and I lost the telemetry that makes governance possible at all. That
is why I insisted the gates be automated rather than scheduled as reviews — a review is advice, a
failing build is a decision.

**Treat prompts and retrieval configs as production code from day one.** I changed my mind about
this after a quality drop with no corresponding deploy to point at. The change was a prompt someone
had edited in a console, and finding it took a week. A prompt edited outside version control is an
unversioned production change, and I now treat it as an incident.

## Where this connects

- [AI FinOps](../06-AIFinOps/README.md) — the economics of running this platform.
- [Responsible AI](../00-Overview/ResponsibleAI.md) — the governance gates that the promotion path
  enforces.
- [Reference Architectures](../04-ReferenceArchitectures/) — the C4 views of the runtime.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. My own perspectives and independent work, not those of any employer or client._
