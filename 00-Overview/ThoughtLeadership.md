# Perspectives From Running the Platforms, Not Observing the Market

**These essays discuss healthcare cloud, data and AI from a position of accountability for the
outcome. Every one takes a stance that has had to be defended with a budget behind it.**

None of these are observations. Each one is a position taken inside an operating organisation, with
a delivery date and a line in a $12M budget attached, and then defended to an executive committee
quarterly. Where the view has changed — most visibly on how much of the data foundation has to land
before AI work can start — the essay says so and says what changed it.

There is a lot of healthcare AI commentary and most of it is written from outside the work. It
describes what is possible, surveys the vendor landscape, and avoids saying anything that could turn
out to be wrong. That kind of commentary is useless when something has to ship. So these essays
argue specific claims, some of them unpopular, drawn from running multi-cloud data and AI platforms
in HIPAA-regulated payer and provider environments.

Each piece is written to be useful to a reader who disagrees. The strongest counter-argument gets
stated honestly rather than dismissed, and every essay ends with what the position actually costs. A
conclusion that costs nothing to hold is not a conclusion.

> **Provenance.** Outcomes cited across these essays are career outcomes from programs led by the
> author. They are not reproducible from this repository, and nothing here reproduces client
> systems, proprietary code, or PHI. See [`../docs/data-provenance.md`](../docs/data-provenance.md).

## The essays

<!--
> 🖼 **Figure 1 — The essay map.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** that the seven essays are one argument seen from seven angles, and what each position
>   costs the person who adopts it.
> - **Contains:** a hub-and-spoke map. Centre hub: "Governance is a speed feature". Six spokes
>   radiating out, each a rounded card with the essay title on the first line and its claim on the
>   second — "Why AI pilots stall / organizational causes written up as technical ones";
>   "Clinician-in-the-loop design / a slogan until you specify the interface"; "Data foundation
>   before AI / sequence by dependency, parallelise the rest"; "Multi-cloud reality / an
>   inheritance, not a strategy"; "AI cost is a design decision / unit cost is set in architecture";
>   "Agentic AI in regulated industries / autonomy earned per action, not per system". Each card
>   carries a small grey footer line reading "what it costs", left blank for the caption to fill.
> - **Style:** clean editorial diagram, flat vector, muted blue and grey tones, one accent colour
>   for the hub, generous whitespace, legible at 1600px wide, light background, no vendor logos.
> - **File:** `images/essay-map.png`
> - **Size:** 1600×900
-->

- [Governance is a speed feature](../09-ThoughtLeadership/governance-is-a-speed-feature.md) — good
  AI governance makes you faster; the slow governance everyone complains about is a committee
  without an SLA, not oversight as such.
- [Why AI pilots stall](../09-ThoughtLeadership/why-ai-pilots-stall.md) — healthcare AI pilots die
  of organizational causes that get written up as technical ones.
- [Clinician-in-the-loop design](../09-ThoughtLeadership/clinician-in-the-loop-design.md) — "human
  in the loop" is a slogan until you specify what the reviewer sees, how long they have, and what
  happens when they disagree.
- [Data foundation before AI](../09-ThoughtLeadership/data-foundation-before-ai.md) — most AI
  programs are blocked on data governance, but "foundation first" is also how they stall for two
  years. Sequence by dependency and parallelise the rest.
- [Multi-cloud reality](../09-ThoughtLeadership/multi-cloud-reality.md) — multi-cloud is an
  inheritance, not a strategy. Standardize identity, IaC and the governance plane; do not try to
  abstract the managed data services.
- [AI cost is a design decision](../09-ThoughtLeadership/ai-cost-is-a-design-decision.md) — unit
  cost is set in architecture, not procurement, and a team that cannot state its cost per
  transaction is not managing cost.
- [Agentic AI in regulated industries](../09-ThoughtLeadership/agentic-ai-in-regulated-industries.md)
  — autonomy should be earned per action, not granted per system. Much of today's agent enthusiasm
  will not survive contact with an audit.
- [Folder README](../09-ThoughtLeadership/README.md) — the full index, the speaking topics, and the
  reuse terms.

## Book in progress

**AI Governance in Healthcare: Patterns That Protect.** The argument is the first essay extended:
the apparatus healthcare organizations build to control AI risk is usually the thing preventing them
from managing it. The chapters are patterns rather than principles — risk tiering that holds up
under pressure, pre-approved architectures, evaluation gates that run in CI, human-review interfaces
that produce real oversight, audit evidence as a build output, and the control-to-regulation
crosswalk across NIST AI RMF, ISO/IEC 42001, HTI-1 and HIPAA. Written for the person who has to get
an AI use case into production in a regulated environment and defend it afterwards. In progress.

## Speaking and recognition

Engagement with industry forums includes **AHIP**, the **Databricks Data + AI Summit** and
**Snowflake Summit**, alongside work with healthcare technology leaders on cloud and data
modernization, enterprise architecture, responsible AI adoption and production-scale AI. Speaking
and advisory topics cover Responsible AI governance that ships, healthcare lakehouse and data mesh
architecture, clinician-in-the-loop design, AI FinOps and unit economics, agentic AI under HIPAA
constraints, and multi-cloud architecture governance.

**Marquis Who's Who (2025)** — AI and machine learning work published. **Marquis Who's Who (2024)**
— recognized as a distinguished technology leader in AI and machine learning.

---

_Part of [Healthcare Cloud, Data & AI](README.md). Built on synthetic data and public standards.
Independent perspectives and work, not those of any employer or client._
