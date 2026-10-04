# Kubernetes Is the Right Answer for an AI Platform, and the Wrong Answer for One Use Case

**Running your own Kubernetes AI platform buys you tenant isolation, private networking, cost
control and a single telemetry plane. It costs you a platform team. Below a certain scale that trade
is bad, and I will say where the line is.**

I designed this runtime and directed its delivery. I set the Terraform module structure every
environment is built from, wrote the first version of the gateway's routing and token-budget
configuration myself before handing it to the platform team to productise, and chaired the
architecture review board that had to approve any hosted model before it touched a PHI workload. It
ran across three enterprise accounts with separate data, separate contracts and separate risk
postures. My four leads owned the node pools, the data plane, the pipelines and the SDLC gates. I
owned the design, the budget and the decision to build it at all.

The honest version first, because the pattern matters more than the technology. A managed inference
endpoint is faster to stand up, cheaper to operate, and good enough for most single use cases. What
it does not give you is one gateway for every model call, one place to enforce tenant isolation, one
cost attribution stream, and a serving layer inside your own private network with your own identity
model. Once you have a portfolio of AI capabilities in a regulated estate, those four things stop
being nice and become the reason the platform exists. That is the argument I made to fund this, and
it is the only argument I would make.

The platform served **6,000 active users** and **35K conversations per month** at a **98% quality
SLA**, on Kubernetes with **Terraform-managed infrastructure as code**, inside a HIPAA-regulated
environment.

> **Provenance.** These are career outcomes from platform and delivery work I led. The architecture
> below is written generically as reference material, with no client systems or configuration.

## The runtime shape

```mermaid
flowchart TB
    subgraph EDGE["Private ingress"]
        WAF["WAF and private endpoint"]
        GW["AI gateway<br/>auth, tenant identity, routing,<br/>quotas, token budgets, logging"]
    end

    subgraph CPU["CPU node pools — general"]
        ORCH["Orchestration and agent runtime"]
        RET["Retrieval service"]
        GRD["Guardrails: PHI redaction,<br/>injection filter, output policy"]
        EMB["Embedding workers"]
    end

    subgraph GPUPOOL["GPU node pools — tainted, autoscaled"]
        SRV["Model servers<br/>batching, KV cache, concurrency limits"]
    end

    subgraph DATA["Data and state"]
        VEC["Vector indexes"]
        GRAPH["Graph store for GraphRAG"]
        CACHE["Response and prompt cache"]
        LAKE["Lakehouse: Delta, Unity Catalog"]
    end

    subgraph EXT["External model providers"]
        HOSTED["Hosted frontier models<br/>via private link"]
    end

    WAF --> GW
    GW --> ORCH
    ORCH --> GRD
    ORCH --> RET
    RET --> VEC
    RET --> GRAPH
    ORCH --> CACHE
    ORCH --> SRV
    GW --> HOSTED
    EMB --> VEC
    LAKE --> EMB
    GW -.->|"traces, tokens, cost"| OBS["Observability pipeline"]
    SRV -.-> OBS
```

Two of my decisions in that picture are worth calling out, because both were contested.

**I made the gateway the only way in, including for hosted models.** Every model call — self-hosted
or provider-hosted — goes through it, which is what makes auth, tenant identity, quota enforcement,
token budgeting, redaction and full request logging possible without asking ten application teams to
implement them. One team routed around it early and called a provider SDK directly. No alert found
it; a cost review did, as a gap nobody could explain, and the requests behind that gap had no traces
at all. After that I held the provider keys centrally, which is what actually enforces the rule.

**I put guardrails in the request path, not beside it.** PHI detection and redaction,
prompt-injection filtering and output policy run synchronously. They add latency and the application
teams pushed back on exactly that. I held the line: in a HIPAA estate the latency is not optional,
and the alternative on offer — retrofitting it into flows already tuned without it — meant re-tuning
every use case.

## GPU node pools and scheduling

These are the scheduling rules I enforce at design review. Each one is in the list because the
absence of it cost us something.

- **Separate node pools per accelerator class**, tainted so nothing but inference lands on them. A
  CPU-bound sidecar scheduled onto a GPU node is the most expensive misplacement in the cluster.
- **One model server per GPU for latency-sensitive paths.** Multi-model packing improves utilisation
  and introduces noisy-neighbour latency variance. For interactive assistants, predictable p95 beats
  utilisation. For batch scoring, pack aggressively.
- **Time-slicing and MIG for small models and dev workloads.** Fractional GPU is right for embedding
  workers and experimentation and wrong for production interactive serving.
- **Priority classes with preemption.** Interactive traffic preempts batch. Without this, a large
  overnight scoring job will hold capacity through the morning peak.
- **Node pools per tenant tier where isolation requires it.** Namespace isolation is enough for most
  multi-tenancy. Where a contract or a risk assessment requires physical separation, it is a node
  pool, not a namespace, and the cost of that decision should be visible in the tenant's showback.
- **Pin accelerator and driver versions in Terraform.** A driver or runtime upgrade can change
  numerical behaviour. Treat it as a change requiring the full eval suite.

## Autoscaling for bursty inference traffic

Inference traffic is not web traffic. The assistant workload was strongly diurnal with sharp
intra-day spikes, and that breaks naive autoscaling in two ways: GPU nodes take minutes to join a
cluster, and model weights take minutes more to load. By the time capacity arrives, the burst is
over and users have had a bad experience.

I got the first version wrong, and the fix is the decision I would most want another architect to
copy. **I moved the autoscaler onto queue wait time instead of GPU utilisation.** We started on
utilisation because that is the metric every dashboard puts in front of you, and it was the wrong
signal: it is a lagging indicator and it saturates at 100% long before latency is acceptable, so the
autoscaler sat calm while the queue grew and users waited. Queue depth and queue wait are what the
user feels, and once we scaled on those the morning peak stopped generating complaints. Starting
again, I would instrument queue wait on day one and keep utilisation off the scaling path entirely.

The rest of what I changed, roughly in order:

- **Keep a warm floor sized to the diurnal baseline.** Scaling from zero is not viable for
  interactive serving. I set the floor deliberately as a cost decision, review it monthly, and
  attribute it to the use cases that need it — otherwise it becomes invisible platform overhead that
  nobody will ever defend.
- **Pre-warm on schedule ahead of known peaks.** The traffic shape was predictable to the hour, so I
  stopped trying to react to it. Scheduled scale-up ahead of the morning peak removed most
  cold-start pain and cost less than holding peak capacity all day.
- **Overprovision by a fixed number of pods, not a percentage.** Low-priority placeholder pods hold
  node capacity and get preempted instantly by real traffic. This converts a node-provisioning wait
  into a pod-scheduling wait.
- **Cache model weights on the node and use a fast image strategy.** Pulling multi-gigabyte weights
  on every scale-up event dominates cold start. Node-local weight cache plus pre-pulled images cut
  it substantially.
- **Separate the scaling behaviour of CPU and GPU tiers.** Orchestration, retrieval and guardrails
  scale in seconds and should scale aggressively. GPU serving scales in minutes and should scale
  conservatively with a warm floor. One HPA policy for both gets both wrong.
- **Shed load gracefully at the ceiling.** When capacity is exhausted, queue with a published
  deadline and return an honest "busy, try again" rather than a timeout. For clinical workflows,
  route to the human fallback path. I treat degrading predictably as a feature and I review it in
  design the same way I review the happy path.

> 🖼 **Figure 1 — Why queue wait beat GPU utilisation as the scaling signal.** _(image to generate)_
>
> - **Type:** diagram (line chart, illustrative synthetic data — label it as such on the figure)
> - **Shows:** that GPU utilisation saturates and goes quiet while queue wait — the thing users feel
>   — is still climbing, which is why the scaling signal had to change.
> - **Contains:** one chart, x-axis a single day 00:00 to 24:00, with a clear morning peak and a
>   smaller afternoon peak. Three series on two y-axes: "GPU utilisation %" (left axis, rising to a
>   flat ceiling at 100% through both peaks), "Queue wait p95, seconds" (right axis, spiking sharply
>   during each peak well after utilisation has flattened), and "Served GPU replicas" (left axis,
>   step function). Two vertical bands annotated: "utilisation flat — autoscaler quiet" and "queue
>   wait climbing — users waiting". A dashed horizontal line on the right axis labelled "latency
>   budget". Below the chart, a thin strip showing the scheduled pre-warm window starting before the
>   morning peak. Caption: "Illustrative shape, not production data."
> - **Style:** clean analytical chart, flat vector, muted blue and grey tones with one accent colour
>   for queue wait, legible at 1600px wide, light background, no vendor logos.
> - **File:** `images/queue-wait-vs-gpu-utilisation.png`
> - **Size:** 1600×900

> 🖼 **Figure 2 — Anatomy of a GPU cold start, and where each mitigation lands.** _(image to
> generate)_
>
> - **Type:** diagram
> - **Shows:** that most of a GPU scale-up delay is node provisioning, image pull and weight
>   loading, and which platform control removes each segment.
> - **Contains:** two stacked horizontal timeline bars, proportional, left to right. Top bar "Naive
>   scale-up" segmented into: node provision → image pull → model weight load → server warmup →
>   first token served. Bottom bar "With platform controls", visibly much shorter, with the removed
>   segments shown as faded ghosts. Callout labels pointing at each removed segment, in order:
>   "overprovisioned placeholder pods — node already there", "pre-pulled images", "node-local weight
>   cache", "warm floor — no cold start at baseline", "scheduled pre-warm — capacity arrives before
>   the burst". No absolute times on the axis, only relative proportions, with a note "relative
>   durations, illustrative".
> - **Style:** clean enterprise diagram, flat vector, muted blue and grey tones with one accent
>   colour for the removed segments, legible at 1600px wide, light background, no vendor logos.
> - **File:** `images/gpu-cold-start-anatomy.png`
> - **Size:** 1600×900

When an image is ready, it replaces its whole spec block with
`<p align="center"><img src="images/gpu-cold-start-anatomy.png" alt="Anatomy of a GPU cold start" width="900"></p>`.

Cost side of all of this is in
[infrastructure cost optimization](../06-AIFinOps/infrastructure-cost-optimization.md). The warm
floor and the overprovisioned headroom are the two largest controllable costs in the runtime, and I
treat them as quality decisions as much as cost decisions — which is why I will not let them be cut
in a cost review without a latency number next to the saving.

## Model-serving patterns

This is the selection table I use in design review. It is not a ranking — the portfolio ran four of
these six at once, and the routing between them is the interesting part.

| Pattern                                    | Use it for                                         | Trade-off                                                             |
| ------------------------------------------ | -------------------------------------------------- | --------------------------------------------------------------------- |
| Dedicated endpoint per model, one GPU each | Latency-sensitive interactive serving              | Best p95, worst utilisation                                           |
| Multi-model server with dynamic loading    | Many low-traffic models                            | Good utilisation, cold-load latency on first hit                      |
| Continuous batching                        | Any throughput-sensitive LLM serving               | Large throughput gain for modest p50 cost. Default on                 |
| Offline batch inference                    | Chart abstraction, bulk claim screening, backfills | Cheapest per token by far. Not interactive                            |
| Hosted provider via gateway                | Frontier-capability tasks, spiky low volume        | No capacity to manage, per-token cost, data-residency review required |
| Hybrid tiering                             | The portfolio default                              | Routing complexity, and it is where the savings are                   |

Continuous batching is the highest-value setting most teams leave off, and we were one of them for
longer than I would like. It groups concurrent requests at the token level rather than the request
level, lifting throughput severalfold on interactive traffic for a small p50 cost. Turning it on
bought more headroom than the next node pool would have. Set per-request concurrency limits
alongside it, or one long generation starves the batch — we learned that sequence in the wrong
order.

Hybrid tiering is the real answer for a portfolio, and it is the subject of
[token budgeting and model tiering](../06-AIFinOps/token-budgeting-and-model-tiering.md). I made the
platform's job there a narrow one: make the routing decision cheap to express and safe to change.
Routing policy that needs an application deploy is routing policy nobody will tune.

## Gateway and routing layer

The gateway is the most important component in the platform and the easiest to under-build. I know
because I under-built the first one. This is the list of responsibilities I settled on, and I would
now put all of them in place before onboarding a second use case:

- **Authentication and tenant identity.** Workload identity for services, user identity propagated
  from the calling application. Every request carries a resolved tenant ID that cannot be set by the
  caller.
- **Routing.** Task class to model tier, with per-tenant overrides and a confidence-based escalation
  path.
- **Quotas and token budgets.** Per use case, per tenant, per user. Soft caps warn, hard caps stop.
- **Guardrail invocation.** Redaction in, policy scan out, consistently, for every path.
- **Caching.** Prompt-prefix and full-response caching with tenant-scoped keys. Tenant scoping is a
  correctness and compliance requirement, not an optimisation detail.
- **Request logging and telemetry.** The full trace — prompt hash, retrieved document IDs, model ID,
  bundle version, tokens, latency, cost — emitted once, here.
- **Provider failover.** A hosted provider outage should degrade the platform to a lower tier, not
  take it down. Define the fallback per task class, and test it.
- **Kill switches.** Disable a tool, a tenant, a model, or a use case in under a minute without a
  deploy.

The mistake I made was building the gateway as a thin proxy and leaving routing in application code.
Routing policy changes weekly; application deploys do not, and in a regulated estate they change
even more slowly. Moving routing into gateway configuration was the single change that made model
tiering possible at all, and the cost savings in [AI FinOps](../06-AIFinOps/README.md) depend on it.

## Multi-tenancy and namespace isolation

Three enterprise accounts with separate data, separate contracts and separate risk postures. This is
the model I set, and the one line in it I will not trade for utilisation is physical separation of
the retrieval index:

- **Namespace per tenant per environment**, with resource quotas and limit ranges so one tenant
  cannot starve another.
- **Default-deny NetworkPolicy**, with explicit allows. Tenant namespaces cannot reach each other,
  only shared platform services.
- **Separate storage accounts and separate vector indexes per tenant.** Not row-level filtering in a
  shared index. Filtering is one bug away from cross-tenant leakage, and in a HIPAA estate that bug
  is a reportable event. Physical separation of the index is the control I insist on.
- **Tenant ID asserted at every boundary**, including on each retrieved span before it enters a
  prompt. Defence in depth, because this is the failure that ends programmes.
- **Shared GPU capacity by default, dedicated node pools by exception**, with the cost of the
  exception shown in that tenant's showback so the choice is informed.
- **Tenant-scoped cache keys.** A shared cache without tenant scoping is a cross-tenant data leak
  wearing a performance optimisation as a disguise.

## Secrets and identity

- **No long-lived credentials anywhere.** Workload identity federation from the Kubernetes service
  account to the cloud identity, so pods get short-lived tokens from the platform. No secrets in
  manifests, images, or environment variables.
- **Managed identities for all data access.** Databricks, storage and warehouse access is granted to
  an identity, not a key. Unity Catalog enforces the data-side grants.
- **Provider API keys in a managed vault, held only by the gateway.** Application teams never see a
  model provider key. This is also what keeps every call routed through the gateway.
- **Automated rotation, and rotation tested.** An untested rotation path is a future outage.
- **Secret scanning in CI, blocking.** Covered in
  [`secure-sdlc-and-governance-gates.md`](secure-sdlc-and-governance-gates.md).

## Private networking in a HIPAA-regulated estate

- **No public endpoints.** Private endpoints for storage, warehouse, vault, registry and model
  providers. The cluster API server is private, reached through a bastion or a managed access path.
- **Egress is default-deny with an explicit allow list.** I insisted on this before the first
  agentic workload shipped, and it is the control I would fight hardest to keep. An agentic workload
  with tool access and unrestricted egress is an exfiltration path: an agent that can reach an
  arbitrary URL can move data to it, and nothing in the model's behaviour will tell you it did.
- **Private link to hosted model providers** where available, with a documented data-handling review
  covering retention, training-use and residency. I made this a hard condition at the architecture
  review board: no hosted model reached a PHI-touching workload without that review signed. It
  delayed two use cases and I would do it again.
- **TLS everywhere, including in-cluster**, via a service mesh or per-service certificates.
- **Audit logging to an immutable store**, covering model calls, data access and administrative
  actions. This is what produces evidence for a HIPAA audit, and it is the same stream the
  [Responsible AI](../00-Overview/ResponsibleAI.md) controls rely on.

## Terraform-managed infrastructure as code

Everything: networking, clusters, node pools, identities, policies, storage, warehouse objects,
monitoring rules, and the gateway configuration. I set the module structure and the standards below,
and the standards are the reason environment parity held across three accounts and four
environments.

- **Environment parity by module, not by copy.** Dev, test, stage and prod are the same modules with
  different variable sets. Divergent environments make stage a useless signal.
- **No console changes in any environment, including dev.** Drift detection runs on a schedule and
  reports. A console fix during an incident is acceptable; it must be reconciled into code within a
  day and that reconciliation is a tracked task.
- **Policy-as-code in the plan stage.** No public IPs, no unencrypted storage, no permissive network
  rules, mandatory tagging. A plan that violates policy fails before apply, which is what makes the
  cost-allocation tagging in [cost governance](../06-AIFinOps/cost-governance-model.md) reliable
  rather than aspirational.
- **State isolated per environment with locking.** Shared state across environments is how a dev
  change takes down prod.
- **Cluster upgrades are a tested path, not an event.** Surge upgrades on CPU pools, blue-green on
  GPU pools because draining a GPU node mid-generation is a user-visible failure.
- **Bicep where the estate was Azure-native and the team was Azure-skilled.** Terraform where
  multi-cloud consistency mattered more. I do not argue for one tool; I argue for one tool per
  estate, chosen and then held.

## Reliability engineering at 6,000 users

What actually kept it up, in rough order of contribution as I would rank it now — which is not the
order I would have given at the start, because I badly underrated the first item:

1. **Graceful degradation by design.** Retrieval unavailable means an honest "I cannot ground an
   answer right now" plus a route to a human, not a hallucinated answer. Primary model unavailable
   means fall back a tier and log the degradation. The platform has far more partial-failure states
   than a conventional service, and I now make every team enumerate theirs and define a behaviour
   for each before the design review passes. The states we settled on are below.
2. **Queue-based load shedding with published deadlines.** Predictable slowness beats unpredictable
   timeouts, and for clinical workflows the fallback path has to be real.
3. **SLOs per use case with error budgets.** Availability, latency and quality. Quality is in there
   as a first-class SLO, and burning its budget stopped feature work.
4. **Blue-green on the serving tier.** Bundle promotion never drains in place. Rollback is a routing
   change, as described in [`llmops-and-modelops.md`](llmops-and-modelops.md).
5. **Capacity planning from token telemetry.** Tokens per hour per use case, projected forward, is
   the only input that makes GPU capacity planning anything other than guesswork.
6. **Game days on the failure modes that matter.** Provider outage, index corruption, GPU pool
   exhaustion, expired credential. Each one found something the runbook had wrong.

### The degradation states I require every use case to define

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> DegradedTier: primary model unavailable
    Healthy --> Ungrounded: retrieval or index unavailable
    Healthy --> Shedding: capacity ceiling, queue past deadline
    Healthy --> FailClosed: guardrail or policy service unavailable

    DegradedTier --> Healthy: provider restored
    Ungrounded --> Healthy: index restored
    Shedding --> Healthy: capacity caught up
    FailClosed --> Healthy: policy service restored

    Ungrounded --> FailClosed: grounding floor breached on a clinical workflow

    DegradedTier: Degraded tier<br/>serve from a lower tier,<br/>log the degradation,<br/>SLO clock keeps running
    Ungrounded: Honest refusal<br/>cannot ground this now<br/>+ route to a human
    Shedding: Load shed<br/>queue with a published deadline,<br/>honest busy response
    FailClosed: Fail closed<br/>no model call at all,<br/>human path only
```

The rule behind the diagram is the one I enforce: no failure state is allowed to answer confidently.
Falling back to a human path is always available, and for clinical-adjacent workflows it is the only
acceptable terminal state. A use case that cannot name its states does not pass my design review.

## When managed endpoints beat running your own platform

This is the recommendation I give most often, and it is usually "do not build this yet". I built the
platform, and I still tell most organisations asking me about it that they are not ready. The test
below is the one I apply, and I apply it to my own programmes first.

**Use managed endpoints when:** you have one to three use cases; traffic is low or spiky; your data
classification permits a hosted provider; you do not need per-tenant physical isolation; you do not
have at least three engineers who can own a platform; or you are still proving value. Standing up
Kubernetes before you have proven the use case is how AI programmes spend a year building a platform
for capabilities that get cancelled.

**Build the platform when:** you have a portfolio — five or more production use cases — and the
duplicated effort across teams is now the bottleneck; you need one gateway for governance and
telemetry because audit demands it; private networking and tenant isolation are contractual; GPU
economics favour owned capacity at your utilisation; or you need routing and tiering across
self-hosted and hosted models to control cost, which is where the 40% run-rate reduction came from.

**The hybrid is almost always right, and it is what I ran.** Own the gateway, the orchestration, the
retrieval layer and the telemetry. Serve small and high-volume models on your own GPUs where the
economics work. Route to hosted frontier models through the gateway for the hardest task classes.
You get the control where control matters and avoid operating capacity you cannot keep busy.

**The cost nobody budgets for:** a Kubernetes AI platform needs a team that owns upgrades, drivers,
capacity, security patching and on-call. That is real headcount, permanently, and it came out of a
budget I own. If the platform does not save more than it costs across the portfolio, managed
endpoints are the correct answer and choosing them is good engineering, not a compromise.

**Would I build it again?** At the portfolio size we reached, yes — the gateway and the single
telemetry plane are what made the quality SLA defensible and the 40% run-rate reduction findable,
and nothing else on offer gave me either. At the size we started, no. We began the runtime while the
portfolio was two capabilities deep, and for a quarter the platform was ahead of its demand. I would
run it as gateway first, Kubernetes later: the gateway buys the governance and the telemetry, the
cluster only buys the unit economics. Almost everything I value here came from the gateway, the
registry and the evaluation plane, and none of those need Kubernetes.

## Where this connects

- [LLMOps and ModelOps](llmops-and-modelops.md) — how bundles get onto this runtime.
- [Observability and monitoring](observability-and-monitoring.md) — the telemetry this emits.
- [Secure SDLC and governance gates](secure-sdlc-and-governance-gates.md) — the gates in the path.
- [Infrastructure cost optimization](../06-AIFinOps/infrastructure-cost-optimization.md) — what this
  runtime costs and how it was cut.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. My own perspectives and independent work, not those of any employer or client._
