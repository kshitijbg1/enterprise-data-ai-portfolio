# The Gap Between a Working Model and a Production AI Capability Is a Platform Problem

**A model that answers well in a notebook is about 20% of the work. The rest is the pipeline that
ships it, the runtime that serves it, the telemetry that proves it still works, and the gates that
keep it inside policy.**

This platform, and the team that built it — platform, DataOps and ModelOps teams reporting through
four leads — were organized around a single architectural decision: the four-plane split described
below. The model gateway's routing and token-accounting code was baselined before it became a
product, and it remains under active code review. The platform carries the assistant estate, the
payer GenAI use cases and production data pipeline(s) on the same paved road.

The lesson behind it was learned the expensive way. The first pilot was impressive, so next few got
funded — and each team was left to build its own retrieval layer, prompt store, evaluation script
and way of getting a secret into a container. A quater in the game the result was multiple half-baked platforms, no
shared telemetry, and no answer to a simple question from the executive committee: was use case four
better or worse than it was last quater?

The response was to rebuild it as a product with internal customers. Application teams get a paved
road — register a model, version a prompt, wire a retrieval index, run an eval suite, deploy behind
a gateway, and see their own latency, cost and quality numbers without writing instrumentation.
Teams that need to leave the paved road may, and they own the consequences. The platform is held to
one rule: the governed path has to be the fastest path, because the moment it adds two weeks teams
route around it and the telemetry that made governance possible is lost.

The result, in practice: enterprise AI assistants at **6,000 active users** and **35K conversations
per month**, holding a **98% quality SLA** across production models. On the data side, **50+
production pipelines**, **30TB+** under governed management, and data quality from **68% to 91%**.
Agentic coding tools went org-wide to **1,200 engineers** inside a secure SDLC with automated
governance gates, lifting engineering throughput **45%** and cutting defect escape **30%**.

> **Provenance.** These are career outcomes from platform and delivery work.
> Everything runnable or illustrative in this folder is independent reference material built on
> synthetic data and public standards, with no client systems, proprietary code, or PHI. See
> [`../docs/data-provenance.md`](../docs/data-provenance.md).

## Four planes, and the loop between them

The platform separates concerns into four planes: a control plane (registry, policy gates, IaC,
gateway), a data plane (ingestion, retrieval indexes, context store, lineage in Unity Catalog), an
evaluation plane (golden sets, offline eval in CI, online sampling, human review) and an
observability plane (infra and cost telemetry, quality and drift signals, request traces, user
feedback). Platforms brought in for rescue have typically mixed two of these, which is why they
could not be changed safely.

```mermaid
flowchart LR
  CP["Control plane<br/>registry · policy gates · IaC · gateway"]
  DP["Data plane<br/>ingestion · retrieval · context · lineage"]
  RT["Runtime<br/>gateway-fronted serving on Kubernetes"]
  OB["Observability plane<br/>cost · traces · drift · feedback"]
  EV["Evaluation plane<br/>golden sets · CI eval · human review"]
  CP --> RT
  DP --> RT
  RT --> OB
  OB --> EV
  EV --> CP
```

The loop on the right is the non-negotiable part. A platform without runtime → observability →
evaluation → control plane closed is not a platform. It is a deployment script with good intentions.

## What the platform owes its teams

This is the contract the platform is held to. Registered artifacts addressable by version. An
automated promotion path with no manual push to production. One gateway for every model call,
carrying auth, tenant identity, routing, rate limits, token budgets and full request logging.
Retrieval as a service, so teams are not running their own vector stores. PHI detection, output
filtering and human-in-the-loop routing as configuration. Cost attribution on every request, which
is where this hands off to [AI FinOps](AIFinOps.md).

## What is in this folder

- [LLMOps and ModelOps](../05-AIPlatformEngineering/llmops-and-modelops.md) — versioning the whole
  system, not just the weights: promotion gates, MLflow registry, canary and shadow, rollback.
- [DataOps](../05-AIPlatformEngineering/dataops.md) — pipeline standards, data quality testing,
  freshness SLOs, on-call for data, and the ETKL framework.
- [Observability and monitoring](../05-AIPlatformEngineering/observability-and-monitoring.md) — the
  four layers to watch, how drift actually shows up, and how the 98% quality SLA was measured.
- [Platform on Kubernetes](../05-AIPlatformEngineering/platform-on-kubernetes.md) — GPU scheduling,
  bursty autoscaling, serving patterns, multi-tenancy, private networking, Terraform IaC.
- [Secure SDLC and governance gates](../05-AIPlatformEngineering/secure-sdlc-and-governance-gates.md)
  — how agentic coding reached 1,200 engineers, and how throughput was measured honestly.
- [Folder README](../05-AIPlatformEngineering/README.md) — the full four-plane model and what would
  be done differently.

---

_Part of [Healthcare Cloud, Data & AI](README.md). Built on synthetic data and public standards.
Independent perspectives and work, not those of any employer or client._
