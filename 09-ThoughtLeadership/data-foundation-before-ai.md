# Most AI Programs Are Blocked on Data Governance, Not on AI

**The organizations that fixed data governance first went faster later. That is the argument. The
complication is that "data foundation first" is also the single most effective way to stall an AI
program for two years — the more common outcome of the two.**

Both things are true, which is why this essay has to land on sequencing rather than on a slogan.

When an AI program is slow, the diagnosis is usually offered in AI terms: model quality, prompt
engineering, vector store choice, evaluation tooling. On inspection, the constraint is
almost always upstream. Nobody could say which of four member tables was authoritative. Access to
the claims domain took nine weeks per team because permissions were granted by ticket, not by
policy. Lineage existed in a diagram from 2021. The same HEDIS denominator was computed three ways
by three groups, and the AI use case needed a fourth.

None of that is an AI problem. All of it stops AI.

This argument comes from both chairs. One prior role built the Data Governance Office and its
operating model across 12 domains — the stewardship model, the data contracts and the HIPAA
controls, and running the program. A current role owns the AI portfolio that sits on top of that
kind of foundation, whose delivery dates a foundation program can quietly consume. Standing on both
sides is what moved the position off the slogan and onto sequencing.

> **Provenance.** These are career outcomes from programs led in HIPAA-regulated payer and
> provider environments. Nothing here reproduces client systems, proprietary code, or PHI.

## The sequence that worked

The outcomes of that governance program were:

- Data quality **68% → 91%**
- **98%** regulatory audit pass rate
- New-client data onboarding **10 weeks → 2 weeks**
- Analytics latency **6 hours → 30 minutes** across 30TB of claims and clinical data
- Self-service analytics and BI serving **2,000+ users** at 30-minute latency

What matters here is not the governance program as an achievement. It is the causal chain into the
AI work that followed, and it ran through three specific things.

### Unity Catalog as the enforcement point, not the documentation point

The decision that produced most of the leverage was unpopular at the time: making
the catalog the place where access is actually enforced rather than the place where data is
described. The stewardship community wanted a catalog they could curate. The program needed one the
query engine consulted.

A catalog used for documentation is a wiki with better search. People consult it, trust it
partially, and work around it when it is stale. A catalog used for enforcement cannot go stale,
because if the grant is not in the catalog the query does not run. Fine-grained access control, row
and column masking for PHI, and lineage all live at the same control point, and lineage becomes a
byproduct of execution rather than an artifact somebody maintains.

The consequence for AI was direct and larger than expected. When a retrieval use case needs to
read clinical notes and claims together, the question "is this service allowed to see this data, and
can I prove what it saw" has a one-line answer instead of a project. Permission scoping for an AI
workload becomes a policy change, not a negotiation. Every subsequent use case inherited that.

```mermaid
flowchart TD
    subgraph Before
        A1[AI use case] --> B1[Ticket to data owner]
        B1 --> C1[Security review]
        C1 --> D1[Bespoke extract]
        D1 --> E1[No lineage, no revocation path]
    end
    subgraph After
        A2[AI use case] --> B2[Catalog grant<br/>by policy and tier]
        B2 --> C2[Governed read<br/>masking applied]
        C2 --> D2[Lineage emitted<br/>as a side effect]
        D2 --> E2[Revocable, auditable,<br/>reusable by the next use case]
    end
```

### Data contracts made onboarding a repeatable engineering task

Onboarding fell from 10 weeks to 2 because the work stopped being discovery. A contract fixes
the schema, the semantics, the freshness SLA, the quality thresholds and the owner. New source, same
shape. The AI relevance is that a use case built on a contracted domain has a defined blast radius
when something upstream changes — the contract breaks, the pipeline fails loudly, and the model does
not silently degrade on changed semantics.

> **Pattern — Data contracts:** A contract that fixes schema, semantics, freshness and ownership gives an AI use case a defined blast radius when something upstream changes — the pipeline fails loudly instead of the model silently degrading.

Silent semantic drift is the failure mode that kills production AI in healthcare data, and it has a
scar here. A payer changes how a place-of-service code is populated, or an EHR upgrade
changes which flowsheet rows land in the reporting layer, and something that has been correct for a
year starts being wrong in a way no monitor catches, because the data is still well-formed.
Contracts and quality thresholds are the only practical defense.

### Latency turned analysis into a loop

Six hours to thirty minutes sounds like an analytics improvement. For AI it was a development
velocity improvement. At six hours, a data scientist tests one hypothesis per day. At thirty
minutes, they test a dozen. The same change let the self-service population grow to 2,000+ users,
and that mattered because the AI use cases worth building were identified by analysts who could
explore, not by an AI team brainstorming.

## Now the counter-argument, which is strong

"Data foundation first" is the most respectable way to say no for two years.

This happens to other people's programs and it has to be resisted inside one's own, even with that
program on the wrong side of the argument. The pattern is predictable. A data governance
program is approved on the promise of enabling AI. It has twelve domains, each with stewards to
recruit, a quality baseline to establish, contracts to negotiate and a catalog to populate. Each of
those is real work with real dependencies on people who have other jobs. Eighteen months in, the
program has produced a maturity model, a steering committee, some dashboards and no AI. The business
stops believing the link, and either the governance program loses funding or the AI work reappears
somewhere else without governance, which is worse.

There is a second, sharper objection. **Some AI use cases genuinely do not need a clean warehouse.**
That is not a concession, it is a structural fact about where the data lives.

| Use case shape                                                    | What it reads                                                               | Needs the governed warehouse?                                               |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Retrieval over policy documents, criteria, SOPs, provider manuals | Unstructured corpora                                                        | No. Needs document access control and versioning, not dimensional modelling |
| Call or chat summarization, ticket deflection                     | Transcripts, knowledge base                                                 | No. Needs PHI handling and retention policy                                 |
| Coding assistance, engineering productivity                       | Source repositories                                                         | No. Needs secure SDLC                                                       |
| Clinical note abstraction for a single encounter                  | One patient's documents                                                     | Mostly no. Needs provenance and access scoping                              |
| Prior authorization decision support                              | Clinical criteria + member clinical history + eligibility + prior decisions | Yes. Cross-domain joins on identity                                         |
| HCC risk adjustment candidate identification                      | Longitudinal claims + clinical documentation + prior year HCCs              | Yes. Longitudinal correctness is the product                                |
| FWA detection                                                     | Claims, provider, member, network relationships over time                   | Yes, strongly                                                               |
| HEDIS and Stars measurement                                       | Certified measure logic over complete claims and clinical supplemental data | Yes, and certification depends on it                                        |
| Network adequacy simulation                                       | Provider network, geography, utilization                                    | Yes                                                                         |

The dividing line is not structured versus unstructured. It is whether the use case requires a
**consistent entity resolution and a correct longitudinal history**. Anything that answers "what is
true about this member over time" needs the foundation, because the answer is assembled from many
systems and the assembly is the hard part. Anything that answers "what does this document say" does
not.

This is why the enterprise assistant work — **6,000 active users and 25% ticket deflection** —
ran on a different timeline from the prior authorization and risk adjustment work. They had different
data dependencies, so there was no reason to put them in the same queue, and sequencing them
separately is what let the first group ship while the second group's domains were still being
governed.

## The position: sequence by dependency, parallelise by default

Here is the actual practice, defensible to a CIO being sold either extreme. The shape,
illustratively:

```mermaid
gantt
    title Sequencing by dependency - illustrative shape only
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    section Enforcement point
    Catalog access policy masking lineage :a1, 2026-01-01, 90d
    section Domains pulled by use case
    Domains the first use cases need      :b1, 2026-02-01, 150d
    Next domains on demand                :b2, after b1, 150d
    section Shallow data dependency AI
    Document retrieval and deflection     :c1, 2026-02-01, 120d
    section Deep data dependency AI
    Prior auth and HCC build              :d1, after b1, 180d
```

**1. Do not run a data foundation program and an AI program as sequential phases.** Run them
concurrently, with the governance work pulled by named AI use cases rather than pushed by a domain
inventory.

**2. Govern the domains your committed use cases need, in that order.** Twelve domains eventually;
two domains now, because two domains are what the first three committed use cases touch. That
reordering is the single change most worth making first in any inherited program. Domain-by-domain
governance delivers value on a quarterly cadence and keeps the link to the business visible. A
program that must be 80% complete before anything works will never be 80% complete.

**3. Start with the AI use cases whose data dependency is shallow.** They ship in the first two
quarters, they fund the credibility of the program, and they build the platform muscles —
evaluation, monitoring, human review design, cost reporting — that the hard use cases will need.
Deflection and document retrieval are not the valuable use cases. They are the ones that let you
still be employed when you attempt the valuable ones.

**4. Treat the catalog and the access model as infrastructure, not as a governance deliverable.** Of
everything in the foundation program, the enforcement point is the piece with the shortest path to
AI value and it should be first. You can do access policy, masking and lineage long before you have
finished arguing about master data.

**5. Make data quality visible to the AI use case, not just to the data office.** A quality score of
91% at the domain level does not tell a model owner whether the twelve fields their use case depends
on are fit for purpose. Per-use-case quality assertions, run as tests, in the pipeline — otherwise
the AI team discovers the problem in production and the governance program's number keeps looking
fine.

**6. Never let a foundation program own an AI deadline, and never let an AI program bypass the
enforcement point.** Those are the two failure modes and they are symmetrical.

## What this position costs

It costs the clean story. A sequential plan is easy to present, easy to fund and easy to track. "We
are governing two domains because those are the ones the prior auth and HCC use cases need, and we
are shipping two document-retrieval use cases in parallel that do not need any of it" is a harder
slide, and it invites the question of why the other ten domains are not being done, which is a
question about your roadmap rather than your principles.

It also costs some rework. Use cases built before their domain was governed have to be moved onto
the governed path later. That cost is worth paying deliberately, more than once, as long
as the enforcement point was in place from the start — because retrofitting access control and
lineage into a running production AI service is genuinely expensive, while retrofitting a better
dimensional model is merely annoying.

That is the whole trade, stated as plainly as possible. Build the enforcement point early and treat
it as non-negotiable. Govern domains on demand from committed use cases. Let the use cases with
shallow data dependencies go first. And be suspicious of anyone — including yourself — who answers a
question about AI delivery with a two-year data roadmap.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
