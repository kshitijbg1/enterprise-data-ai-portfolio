# A Reference Architecture Earns Its Keep by Making Approvals Faster

**Not by being comprehensive. A reference architecture is a decision already made, with the
rationale attached, so the design review can be about what is genuinely new.**

I am both the author and the approver of these. I wrote the lakehouse, landing zone and
interoperability references, drew the C4 diagrams, and chair the design review and solution approval
board that measures every programme against them across Azure, AWS and GCP. My four leads carry them
into their teams; I sign the variance requests. They are the distilled residue of 14+
modernizations, not a target-state drawing.

Most architecture practices produce diagrams nobody builds from. The diagram describes a system
after it shipped, the reasoning behind it lives in one person's memory, and the next programme
starts from a blank page and relitigates the same five questions: canonical model or FHIR-native,
one governance plane or per-engine permissions, Terraform or Bicep, when a graph earns its cost, how
much autonomy an agent gets. Each round costs weeks and lands somewhere slightly different, so
nothing is reusable.

I run it the other way round. The reference is written before it is needed, carries its trade-offs
in the same document as the diagram, and is the thing a design review reviews _against_. The
architect's job in review becomes narrow and useful: show where this solution follows the reference,
show where it deviates, justify the deviation. A solution that is 90% reference gets a one-hour
conformance check. A solution designed from scratch gets three weeks, because every security, HIPAA,
cost and operability question is open again.

The result, in practice: reference architectures and modernization accelerators cut solution design
and development cycle time **40%**. Analytics latency went from **6 hours to 30 minutes across
30TB** of claims and clinical data. An earlier platform unified **22 source systems** for a
**3M-member** payer, and the same designs were reused across **14+ modernizations** rather than
rediscovered.

> **Provenance.** These are career outcomes. Everything in this folder is independent reference work
> built on public standards and synthetic data, with no client systems, proprietary code, or PHI.
> See [`../docs/data-provenance.md`](../docs/data-provenance.md).

## How I use the C4 levels

I draw context and container diagrams almost always. Component diagrams only where the internals
carry a decision worth reviewing — a permission filter that must run before reranking, an
orchestrator's failure handling, an identity resolution flow. Code-level diagrams essentially never;
the code is the truth and it changes weekly. Sequence diagrams more than C4 strictly calls for,
because in some designs the ordering _is_ the control.

## Deviation is normal, and I made it cheap

My first version of this practice was mandatory, and teams simply routed around it — I had
consistency on paper and no visibility in the estate. So I made deviation a one-page variance
request to the board: what is being deviated from, what is being done instead, which constraint
forces it, what it costs operationally, the blast radius, and whether it is time-boxed. I approve
performance and source-constrained deviations readily. I do not approve deviations in the governance
plane, the identity model or PHI handling, because those are regulatory floors, not design choices.
When the same deviation arrives three times I treat the reference as wrong and update it with a new
ADR.

## The stack, and what sits on what

> 🖼 **Figure 1 — The seven references as a stack.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** that these are not seven independent designs — each one assumes the one beneath it,
>   so a programme that skips a layer pays for it in the layer above.
> - **Contains:** a layered poster, bottom to top. Layer 1 (widest, base): "Multi-cloud landing
>   zone" with chips for tenancy, network, identity, secrets, keys, logging, Terraform/Bicep. Layer
>   2: "Healthcare lakehouse" with chips for bronze/silver/gold medallion, Delta Lake, Unity
>   Catalog, Snowflake. Layer 3 splits into two side-by-side blocks of equal width: "Healthcare
>   interoperability" (FHIR R4 facade, HL7v2, EDI/X12, terminology, MPI) and "Data mesh and data
>   products" (domain ownership, data contracts, delivery SLAs, marketplace). Layer 4: "RAG and
>   GraphRAG platform" (hybrid retrieval, rerank, knowledge graph, citation enforcement,
>   permission-aware retrieval). Layer 5 (narrowest, top): "Agentic AI platform" (control plane /
>   data plane split, tool registry, approval workflow, budget enforcement). Down the right-hand
>   edge, a full-height vertical bar labelled "ADRs + variance requests" with a small arrow touching
>   every layer. A short caption reads "each layer assumes the one below it is already governed".
> - **Style:** clean enterprise architecture poster, flat vector, muted blue and grey tones, one
>   accent colour for the ADR bar, legible at 1600px wide, light background, no vendor logos.
> - **File:** `images/reference-architecture-stack.png`
> - **Size:** 1600×900

## What is in this folder

- [Healthcare lakehouse](../04-ReferenceArchitectures/healthcare-lakehouse.md) — the medallion core
  on Databricks, Delta Lake and Unity Catalog, with Snowflake where it fits.
- [Multi-cloud landing zone](../04-ReferenceArchitectures/multi-cloud-landing-zone.md) — tenancy,
  network, identity, secrets, keys and logging as platform properties, in Terraform and Bicep.
- [Data mesh and data products](../04-ReferenceArchitectures/data-mesh-and-data-products.md) —
  domain ownership, data contracts, delivery SLAs and a products marketplace.
- [Healthcare interoperability](../04-ReferenceArchitectures/healthcare-interoperability.md) — a
  FHIR facade over a governed lakehouse, with HL7v2, EDI/X12, terminology and MPI.
- [RAG and GraphRAG platform](../04-ReferenceArchitectures/rag-and-graphrag-platform.md) — hybrid
  retrieval, reranking, knowledge graph, citation enforcement, permission-aware retrieval.
- [Agentic AI platform](../04-ReferenceArchitectures/agentic-ai-platform.md) — control and data
  plane split, tool registry, approval workflow, budget enforcement.
- [ADR template](../04-ReferenceArchitectures/adr-template.md) — the decision record format, with a
  "revisit when" field so a 2022 trade-off is not defended in 2026.
- [Folder README](../04-ReferenceArchitectures/README.md) — the review and approval path, and the
  environment handoff criteria.

---

_Part of [Healthcare Cloud, Data & AI](README.md). Built on synthetic data and public standards. My
own perspectives and independent work, not those of any employer or client._
