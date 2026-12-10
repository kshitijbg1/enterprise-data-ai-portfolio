# Operating Model and Org Design for a 40-Person Global Data and AI Organization

**An operating model is a set of answers to four questions: who owns what, how work gets in, how
decisions get made, and how quality gets held. Most organizations have answers to one or two of
them, which is why delivery feels unpredictable.**

**Challenge** — Most organizations answer only one or two of the four operating-model questions —
ownership, intake, decisions, quality — which is why delivery feels unpredictable.

**Industry problem** — A pooled team and an advisory architecture function leave no owner for any
single SLA and a standard that loses to the delivery date every time the two conflict.

**Approach** — Run a platform, domain and enablement topology with owned boundaries, manage through
four leads, give the architecture board real decision rights, hold one intake path, and publish a
career ladder.

**Standard pattern** — A platform / domain / enablement operating-model topology with an architecture
review board, a single intake funnel and a published career ladder.

**Outcome** — The 40-person organization delivers 96% on-time at 38% margin with 90% voluntary
retention (career outcome).

This operating model was designed and is run first-hand. **40** engineers and architects across
**4** teams and **3** geographies, through **4** direct-report leads, on a **$12M** annual budget
against a **$25M+** delivery portfolio for **3** enterprise accounts. The role owns the P&L, the
demand intake and prioritisation, the hiring bar, the career ladder written for it, and the
architecture review board it chairs. It took **20** engineers over three years, promoted **5** into
senior and lead architect roles, and held **90%** voluntary retention in a market actively
recruiting the same people.

So this is not a reference model. It is a working one, including the parts that went wrong first.
What follows: the topology and why these boundaries, how to manage through leads rather than around
them, how the review board holds standards when it has real decision rights, and the delivery
mechanics behind **96%** on-time delivery at **38%** margin.

> **Provenance.** These are career outcomes. The organization: **40** engineers and architects,
> **4** teams, **3** geographies, **4** direct reports, **$12M** annual budget, **$25M+** delivery
> portfolio. Delivery: **96%** on-time delivery, **38%** delivery margin, **82%** utilization.
> People: **90%** voluntary retention, **20** hires over three years, **5** promotions into senior
> and lead architect roles. No client organizations, names, or internal documents are reproduced
> here.

---

## Team topology and why

The model settled on three team types, each with a different relationship to the business. Getting
the boundaries right was most of the work; the rest was staffing. It began as a single pooled team
and moved off it deliberately, for the reasons below.

```mermaid
flowchart TD
  subgraph Enablement
    A[Architecture and Standards<br/>patterns, reference designs, review board]
    G[Governance and Quality<br/>catalog, controls, quality framework]
  end
  subgraph Platform
    P[Data and AI Platform<br/>lakehouse, orchestration, CI/CD, ModelOps, FinOps]
  end
  subgraph Domain
    D1[Domain Team — Claims and Encounters]
    D2[Domain Team — Member and Provider]
    D3[Domain Team — Clinical, Quality and AI]
  end
  A -.->|can block a design| P
  A -.->|can block a design| D1
  A -.->|can block a design| D2
  A -.->|can block a design| D3
  P -->|golden paths, self-service| D1
  P -->|golden paths, self-service| D2
  P -->|golden paths, self-service| D3
  G -.->|controls in platform| P
  ME[Org lead<br/>4 direct reports, P and L,<br/>intake, hiring bar, board chair] --> A
  ME --> G
  ME --> P
  ME --> D1
  ME --> D2
  ME --> D3
```

| Team type      | Owns                                                                                                                           | Measured on                                                                                               | Does not do                                                                                                                          |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| **Platform**   | The lakehouse, orchestration, landing zone, CI/CD, ModelOps/LLMOps, observability, cost telemetry. Golden paths and templates. | Platform reliability and SLOs, adoption of golden paths, unit cost, time-to-first-pipeline for a new team | Build domain data products. The moment platform builds domain pipelines, it becomes the bottleneck and stops improving the platform. |
| **Domain**     | Data products for their business domain, end to end: ingestion, transformation, quality rules, contracts, consumers.           | Data product SLAs, quality score, consumer satisfaction, delivery commitments                             | Build their own infrastructure or diverge from platform patterns without an approved exception                                       |
| **Enablement** | Architecture standards, patterns, reference designs, the review board, governance controls, engineering standards              | Design cycle time, pattern reuse, standards conformance, audit outcomes                                   | Own delivery of specific workstreams. Enablement that takes delivery accountability stops being able to say no.                      |

**Why this split and not a single pooled team.** A pooled model came first. It looks efficient on a
staffing plan and it failed in practice for two reasons. First, context: healthcare domain knowledge
— claims adjudication, HCC risk adjustment, HEDIS measure logic, eligibility rules — takes months to
build and is destroyed by rotation. Domain-aligned teams compound it. Second, accountability: when
everyone can work on everything, nobody owns the SLA. No straight answer was available on who owned
a late data product, which is the moment the split became necessary. Domain teams with named data
products and published contracts have an owner for every number.

**Why a separate platform team.** Because the alternative is every domain team solving ingestion,
orchestration, CI/CD and monitoring separately, four times, differently — which is what was
happening. The platform team's product is the domain teams' productivity, and the team is measured
that way: if a new domain team cannot get a pipeline to production in days on golden paths, the
platform team has not delivered its product. That framing was contentious internally and it is the
single change that most improved platform behaviour.

**Why enablement is separate from both.** Architecture standards have to be set by people who are
not accountable for this quarter's delivery date, or the standard loses every time it conflicts with
the date. An architect who also carried delivery proved the point — the standard lost every time.
That independence is the whole point. The function is also kept small on purpose — an architecture
team large enough to produce documents nobody reads is too large.

**How it sizes at 40 people:** platform 8–10, domain teams 7–9 each, enablement 4–6, with leadership
overlaid. The ratio that matters more than the headcount: domain capacity should be roughly 2.5–3x
platform capacity. Below 2x, the platform is over-invested relative to delivered outcomes. Above 4x,
the domains are building their own infrastructure and the platform is not keeping up.

> **Pattern — operating-model topology:** The platform / domain / enablement split with explicit
> interaction modes is the Team Topologies shape, with the platform team's product defined as the
> domain teams' throughput.

---

## Managing through leads

Four direct-report leads, each owning a team. Forty people is well past the point where managing
individuals and still doing the rest of the job — the P&L, the pursuits, the executive and client
governance relationships — is possible. What had to change:

**Owned, not delegated:**

- Architecture decisions that set a precedent across teams
- Budget allocation and the investment case
- Executive and client governance relationships
- Promotion and hiring bar decisions
- The operating model itself
- Anything that is going to go wrong in public

**What the leads own completely:**

- Their team's delivery commitments and how they meet them
- Day-to-day technical decisions inside approved patterns
- Their team's staffing shape, within an agreed capacity envelope
- Performance conversations and development plans for their people
- Their team's quality and reliability metrics

**The management rhythm:**

| Rhythm                    | Cadence           | Content                                                                                                  |
| ------------------------- | ----------------- | -------------------------------------------------------------------------------------------------------- |
| Lead 1:1                  | Weekly, 45 min    | Their agenda first. Delivery risk, people, decisions needing escalation.                                 |
| Leads forum               | Weekly, 60 min    | Cross-team dependencies, capacity conflicts, standards questions, escalations                            |
| Portfolio review          | Bi-weekly         | Delivery status against commitments, margin, utilization, risk register                                  |
| Skip-levels               | Rotating, monthly | Two or three engineers, no lead present, no agenda. Where you learn what the status report does not say. |
| Architecture review board | Weekly            | Designs and solution approvals                                                                           |
| Quarterly planning        | Quarterly         | Demand, capacity, priorities, roadmap re-plan                                                            |
| All-hands                 | Monthly           | Context: where the business is going, what changed, what is coming                                       |

Two lessons, both learned the hard way. **Do not route around a lead**, even when it is faster.
Answering engineers' questions directly for a while — because the answers were obvious — produced a
bottleneck within a month and two leads who had stopped making decisions. Redirecting every time,
even when it costs a day, is the fix.

And **skip-levels are not optional at this scale.** The information that reaches the top through four
leads is filtered by four people's judgement about what is worth escalating. Skip-levels surface the
problems nobody thought were big enough to raise. Every significant retention risk caught early was
caught in a skip-level — and the ones missed were missed in a month when the skip-levels slid.

---

## Architecture review board and engineering standards

The board has a chair and real decision rights: it can block a design from proceeding. Without that
it is a consulting service teams use when convenient, and standards decay — which is what the first
version of it was.

> **Pattern — architecture review board:** A board with real decision rights, tiered review and
> ADR-recorded outcomes is the TOGAF governance pattern, with conformance to a published pattern
> standing in for a review.

### How the board runs

| Element              | Detail                                                                                                                                                               |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Cadence**          | Weekly, 90 minutes, with an out-of-band path for urgent decisions within 48 hours                                                                                    |
| **Membership**       | Chair (the head of architecture or the lead architect), domain architects, platform lead, security and privacy, a rotating senior engineer                           |
| **What comes to it** | New solution designs, pattern deviations, cross-domain data model changes, new technology introductions, anything touching PHI boundaries or external data sharing   |
| **What does not**    | Work that conforms to an approved pattern. That is the point of patterns — conformance means no review.                                                              |
| **Required input**   | A design document against a standard template: context, decision drivers, options considered, recommendation, trade-offs, non-functional requirements, cost estimate |
| **Outputs**          | Approved / approved with conditions / rework / rejected. Recorded, with the reasoning, as an ADR.                                                                    |
| **Service level**    | A design submitted by Wednesday gets a decision Friday. Predictability is what keeps teams using the board instead of avoiding it.                                   |

### What makes it work rather than slow things down

**Patterns are the throughput mechanism.** The board's most valuable output is not its decisions on
individual designs. It is the set of reference designs and patterns it produced so that most work
could proceed without a decision at all. Cutting solution design and development cycle time **40%**
came mostly from this: a new workstream starts from an approved reference architecture and an
accelerator rather than from a blank page. Review volume is tracked as a leading indicator — it
should fall as pattern coverage grows, and where it did not, the patterns were not good enough and
got reworked.

**Tiered review.** Low-risk, pattern-conformant work gets a lightweight check. Novel or high-impact
designs get full review. Treating every design equally is how review boards become queues.

**Decisions are recorded with reasoning.** ADRs, in the repository, with the options rejected and
why. This has two effects: the same question does not get re-litigated every six months, and new
architects can learn the estate's logic without a tour of everyone's memory. See
[`../04-ReferenceArchitectures/`](../04-ReferenceArchitectures/).

**Standards are enforced in CI, not in review.** Standards moved into CI after review-time standards
checking was seen to consume the judgement time the board existed for. Naming conventions, test
coverage thresholds, IaC-only infrastructure, no long-lived keys, catalog ownership required for
promotion, environment handoff criteria — all automated gates. Review time is for design judgement;
machines should be catching the standards violations. This is the same lesson as
[`data-governance-operating-model.md`](data-governance-operating-model.md): enforcement in the
platform works, enforcement by document does not.

**The chair has to say no sometimes, in public.** A board that has never rejected anything has no
authority and everyone knows it. The chair has rejected designs from teams under date pressure,
including one from an architect on the chair's own team, and that first real rejection is what
established that the board mattered. It is the least comfortable part of the role and it is not
delegable.

---

## The career ladder

This ladder was written, published, and applied consistently — which matters more than the specific
wording. It exists because exit interviews kept surfacing the same thing: not money, but not knowing
what progression required, or believing it was arbitrary. Unanswerable, that question is the top
attrition driver for strong mid-level engineers. These are the levels and the evidence people are
held to.

> **Pattern — career ladder:** A dual-track ladder with evidence-of-readiness criteria, used for both
> promotion and external hiring, so the bar means the same thing in every geography.

| Level                          | Scope                                                 | Decision rights                                                                          | Evidence of readiness                                                                                                                                                      |
| ------------------------------ | ----------------------------------------------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Engineer**                   | A story or component, within a defined pattern        | Implementation choices inside the design                                                 | Delivers assigned work to standard without rework. Writes tests. Code review participation is substantive.                                                                 |
| **Senior Engineer**            | A feature or pipeline end to end; a source onboarding | Design within an approved pattern; local technical trade-offs                            | Owns a non-trivial component in production. Debugs production issues independently. Reviews others' code with judgement, not just style. Mentors one engineer.             |
| **Lead Engineer**              | A workstream and 3–5 engineers; a data product        | Technical approach for the workstream; task sequencing; estimates they stand behind      | Delivered a workstream to commitment. Estimates were accurate. Grew someone. Raised and managed a real risk before it hit.                                                 |
| **Architect**                  | A domain or platform area across workstreams          | Solution design for the domain; pattern selection; non-functional targets                | Authored designs that passed the board with minor change. Made a trade-off under constraint and documented it. Influenced a decision outside their own team.               |
| **Senior Architect**           | Multiple domains, or a platform; sets patterns        | Pattern definition; technology selection within strategy; approves designs in their area | Patterns they authored are reused by other teams. Has said no to a stakeholder and made it stick. Owns a cross-cutting non-functional outcome such as reliability or cost. |
| **Lead / Principal Architect** | The estate; architecture strategy                     | Architecture strategy; standards; board chair; technology introduction                   | Owns an enterprise-level outcome. Trusted by executives without a translator. Has changed the direction of a program on architectural grounds. Develops other architects.  |
| **Engineering Manager / Lead** | A team of 7–10 and its delivery                       | Team shape and staffing within envelope; delivery approach; performance and development  | Delivered a team's commitments. Hired and retained. Handled a performance problem properly. Their people would work for them again.                                        |

How to use it. These practices matter as much as the table, and each is a position that has had to
be held under pressure:

- **Promotion is recognition of operating at a level, not a reward for tenure or a retention
  response.** A request to promote to stop someone leaving has been declined more than once; it
  produces a person in a role they are not ready for and a visible precedent that pressure works.
- **Evidence over advocacy.** The evidence column exists so the conversation is about demonstrated
  work, not about who argues best for their report. Leads bring evidence; the group calibrates.
- **Calibrate across teams.** Four leads drifted on the bar inside two cycles. Calibrating together,
  with evidence on the table, is the only thing that keeps a level meaning the same thing in every
  geography.
- **Two tracks, genuinely.** The architect track and the management track are peers in scope and
  compensation. If management is the only way up, the best engineers leave and mediocre managers
  accumulate.
- **Say no with a plan.** "Not yet, and here are the two things to demonstrate" is a usable answer.
  "Not yet" alone is an attrition event.

Five promotions into senior and lead architect roles came out of this over three years, alongside 20
hires. The ladder is also the hiring rubric — same levels, same evidence — so an external hire and
an internal promotion mean the same thing, and an engineer can see what the person hired above them
was held to.

<!--
> 🖼 **Figure 1 — The career ladder, both tracks.** _(image to generate)_
>
> - **Type:** diagram (progression visual)
> - **Shows:** that the architect track and the management track are genuine peers in scope, and
>   that each level is defined by demonstrated scope and decision rights rather than by tenure.
> - **Contains:** a left-to-right progression with a shared trunk and a fork. Trunk: "Engineer" →
>   "Senior Engineer" → "Lead Engineer". Fork upward into the architect track: "Architect" → "Senior
>   Architect" → "Lead / Principal Architect". Fork downward into the management track: "Engineering
>   Manager / Lead". Draw the two tracks at equal visual weight and height, with a connecting
>   bracket labelled "peers in scope and compensation" and a thin arrow showing movement between
>   them. Under each node, two short lines: _Scope_ and _Decision rights_, taken from the table
>   above (e.g. Senior Architect — "Scope: multiple domains or a platform"; "Rights: pattern
>   definition, approves designs in their area"). Along the bottom, a thin band labelled "Evidence
>   of readiness, not tenure" with three example chips: "patterns reused by other teams", "has said
>   no to a stakeholder and made it stick", "grew someone". Right edge: two outcome chips — "20
>   hires over three years", "5 promoted to senior and lead architect".
> - **Style:** clean enterprise org diagram, flat vector, muted blue and grey tones with one accent
>   colour on the fork, legible at 1600px wide, light background, no vendor logos, no real names.
> - **File:** `images/career-ladder-two-tracks.png`
> - **Size:** 1600×900
-->

---

## Onshore / offshore delivery model

Three geographies, which is a real advantage and a real cost. What the model settled on, after
trying the split-task approach and abandoning it:

| Principle                                                     | Detail                                                                                                                                                                                                                                                                  |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Whole capabilities, not split tasks**                       | A team owns a domain or a platform area wherever it sits. Splitting a single workstream across time zones by task multiplies coordination cost and dissolves ownership.                                                                                                 |
| **Architecture and client-facing roles near the client**      | Discovery, executive workshops, design reviews with business stakeholders, and solution approvals need presence and timezone overlap.                                                                                                                                   |
| **Deep engineering capability offshore, with full ownership** | Not "execution capacity." Offshore teams own data products, run on-call for them, and are represented on the architecture board. Treating offshore as implementation-only caps the capability you can build and is the fastest way to lose your strongest people there. |
| **Four hours of real overlap, protected**                     | One window where everyone is available. Standups, reviews and decisions happen in it. Outside it, asynchronous and documented.                                                                                                                                          |
| **Written-first decision culture**                            | Design docs, ADRs, recorded decisions. In a three-geography organization, a decision that only exists in a conversation did not happen for two-thirds of the organization.                                                                                              |
| **Follow-the-sun only for incident response**                 | Deliberately designed, with handoff runbooks. Never as a way to compress a delivery schedule.                                                                                                                                                                           |
| **Rotation and travel budget**                                | People meet in person periodically. It is a line item, and it pays back in trust and in retention.                                                                                                                                                                      |

The honest trade-off: a distributed organization is slower per decision and more capable per dollar.
The first is managed with written decisions and protected overlap. The attempt to take the cost
benefit without paying the communication cost produces neither.

---

## Capacity and staffing planning

Capacity is the constraint the whole operating model has to respect, and the budget owner is
accountable for it. It is planned visibly, because every prioritization conversation held without a
capacity model became a negotiation with no facts.

**The model, kept simple enough that it actually gets maintained:**

| Element                    | Approach                                                                                                                                                                            |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Capacity unit**          | Person-weeks by team and by skill, net of leave, training and on-call                                                                                                               |
| **Run vs change split**    | Explicit and ring-fenced per team. Typically 20–30% run. Unring-fenced run work consumes change capacity and the delivery date slips without anyone deciding.                       |
| **Utilization target**     | 82% on billable delivery. Planning for higher leaves no room for incident response, hiring, or improvement, and every surprise becomes a slip.                                      |
| **Bench and ramp**         | A deliberate small bench for pursuit support and surge. New hires are planned at ~50% productivity for the first quarter in a healthcare domain; the domain learning curve is real. |
| **Skill supply**           | Tracked separately from headcount. Ten engineers with no Spark depth is not ten engineers of lakehouse capacity.                                                                    |
| **Pipeline-linked hiring** | Hiring plan tied to the pursuit pipeline with probability weighting. Hiring on a signed contract only means you are always a quarter late.                                          |
| **Attrition assumption**   | Plan for it explicitly rather than treating each departure as a surprise                                                                                                            |

**Reviewed quarterly against demand, with the gap treated as a decision rather than a problem to
absorb.** Four levers when demand exceeds capacity: hire, partner, descope, or move the date. Pick
one openly. A gap once absorbed by hoping sent utilization into the mid-nineties and on-time
delivery and retention fell together — which is how they turned out to be the same number.

---

## Demand intake and prioritization

One way in, owned centrally. Multiple intake paths are how shadow backlogs form and how commitments
get made that capacity cannot meet — three inherited intake paths, with two closed, removed more
unplanned work than any efficiency measure.

```mermaid
flowchart LR
  R[Request<br/>business, product, client, internal] --> I[Intake<br/>standard template]
  I --> Q[Qualify<br/>owner? outcome? baseline? sponsor?]
  Q -->|incomplete| B[Back to requester]
  Q -->|qualified| S[Size<br/>architecture + lead estimate]
  S --> P[Prioritize<br/>quarterly forum vs capacity]
  P -->|funded| W[Into a team's roadmap<br/>with a commitment]
  P -->|not now| BL[Visible backlog<br/>with the reason]
  P -.->|capacity gap| LV[Four levers<br/>hire, partner, descope, move the date]
```

**The intake template requires:** a named business owner, the outcome and the metric it moves, the
current baseline, the consumers, the dependency on other domains, and the regulatory or compliance
angle. A request without a named owner and a measurable outcome does not get sized. That single rule
removed a surprising amount of work from the queue, and almost none of it came back.

**Prioritization forum:** quarterly, with product and business stakeholders in the room together and
capacity on the same page as demand. It runs as one meeting because the trade-offs are between
stakeholders and they should make them in front of each other. Prioritizing privately and publishing
the result — the earlier approach — put every trade-off on one desk and left every stakeholder
believing theirs was the one deprioritized unfairly.

**Within the quarter, teams control their own sequencing.** Re-prioritizing mid-quarter happens, but
it is an explicit swap against a named item, with the displaced item's owner informed. Silent
reprioritization is how on-time delivery metrics stop meaning anything.

**Keep the not-now backlog visible, with reasons.** Stakeholders accept not being first far better
than they accept not knowing where they stand.

---

## Delivery governance

The mechanics behind **96%** on-time delivery, **38%** margin and **82%** utilization. None of it is
exotic. All of it is applied consistently, which is the hard part and where the attention goes.

| Practice                                          | Detail                                                                                                                                                                    |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Commit to ranges early, dates late**            | Early estimates are ranges. A date is committed only after design is approved and dependencies are confirmed. Committing a date at the idea stage is choosing to miss it. |
| **Estimate with the people who will do the work** | Lead-and-team estimates, not a manager's number. Then track estimate accuracy per team as a metric and discuss it without blame; it improves fast when it is visible.     |
| **Explicit dependency register**                  | Cross-team and client-side dependencies named with owners and dates. The majority of slips trace to a client-side dependency nobody had assigned an owner.                |
| **Entry and exit criteria per phase**             | Including documented environment handoff criteria. "Done" has a definition and it includes tests, monitoring, documentation and an owner.                                 |
| **Weekly delivery review**                        | Status against commitment, risk register, blockers needing escalation. Fifteen minutes per workstream, same format, no narrative.                                         |
| **Red means help, not punishment**                | A workstream that goes red gets capacity and attention. Teams that get punished for red status report green until the week before the date, and then you have no options. |
| **Margin reviewed monthly, by workstream**        | Margin erodes through unbilled scope creep and effort overrun, both of which are visible early if anyone is looking. Monthly, not quarterly.                              |
| **Quality gates in CI**                           | Tests, data tests, IaC validation, security scanning, catalog ownership checks. Quality that depends on discipline under deadline pressure is not a control.              |
| **Post-mortems on misses and on wins**            | Blameless, written, with one or two actions that actually get done. More value comes from examining the ones that went well than teams expect.                            |
| **Hypercare as a funded phase**                   | Every production launch has a staffed hypercare window. Unfunded hypercare is paid for out of the next workstream's schedule.                                             |

The non-obvious one, and the most useful lesson about delivery: **96% on-time is a function of how
you commit, more than how you execute.** A pass back through the misses showed most had been
committed badly — before design, before dependencies were known, under pressure in a meeting. Fixing
commitment discipline moved the number more than any execution improvement did.

---

## Lessons on retention in a competitive market

Ninety percent voluntary retention across three years, in a market actively recruiting healthcare
data and AI engineers. The ordering matters: compensation had to be competitive, that is table
stakes rather than a strategy, and below market nothing else on this list helped. What made the
difference above that line:

**Interesting problems beat compensation at the margin, but only at the margin.** Engineers stayed
for work that was technically substantial — 30TB estates, real-time claims pipelines, production
GenAI under regulatory constraint. That is a genuine advantage of healthcare data work and it should
be used deliberately in how work is allocated, not left to chance.

**The career ladder was the single biggest structural factor.** Before it was documented, the common
exit reason in the exit interviews was not money — it was not knowing what progression required, or
believing it was arbitrary. A published ladder with evidence criteria, used consistently and
calibrated across leads, converts a vague anxiety into a plan.

**People leave managers.** Four leads means four retention outcomes, and they were not the same.
Investing in the leads' people skills — not their technical skills, which were already strong — had
more retention effect than any direct intervention. One weak lead can cost three good engineers
before the pattern is visible, which is the best argument for skip-levels.

**Promote from within, visibly.** Five promotions into senior and lead architect roles did more for
retention than the five people promoted. Everyone else saw that the ladder was real. One external
hire into a role an internal candidate was ready for undoes a lot of that, so if you must do it,
explain it honestly to the person who was passed over.

**Growth needs to be funded, not encouraged.** Certifications, conference attendance, time for
learning inside the work week. Encouragement without time is a message that learning is something
you do on your own evenings.

**Rotation, carefully.** Deep domain context is valuable and rotating people destroys it. But four
years on the same claims pipeline is also an exit risk. Rotation is allowed at domain boundaries, at
a measured pace, with the context loss treated as a real cost to be planned for.

**Protect people from thrash.** The most common complaint from strong engineers was not workload. It
was re-prioritization — building something for two months and having it shelved. Stable quarterly
priorities are a retention mechanism, which is a large part of why the prioritization forum is
quarterly and mid-quarter changes require an explicit swap.

**Handle performance problems quickly.** Carrying a weak performer is read by everyone as a
statement about the bar. The strongest people notice first and some of them leave over it. This is
the hardest part of management; being too slow at it is where the delay cost the most.

**Exit interviews, done by someone they will be honest with.** Not the department head, and not
their lead — the person running the org is the wrong one to collect that data. The patterns across
them were worth more than any engagement survey.

One thing worth doing differently: build the ladder in year one rather than year two. Almost
everything above depends on it, and the attrition before it existed was avoidable.

---

## How to use this asset

|                |                                                                                                                                                                                                    |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Input**      | Current org chart and team boundaries, delivery and quality metrics, attrition and utilization data, demand pipeline, capacity model                                                               |
| **Output**     | Team topology with owned boundaries, management rhythm, architecture board charter, published career ladder, capacity model, intake and prioritization process, delivery governance cadence        |
| **Duration**   | 4–6 weeks to design; 2–3 quarters for metrics to move                                                                                                                                              |
| **Pairs with** | [`data-governance-operating-model.md`](data-governance-operating-model.md), [`assessment-framework.md`](assessment-framework.md), [`../04-ReferenceArchitectures/`](../04-ReferenceArchitectures/) |

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
