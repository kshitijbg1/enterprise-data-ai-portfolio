# AI Unit Cost Is Set in Architecture, Not in Procurement

**The discount you negotiate moves your AI bill by single-digit percentages. The architecture
decides the order of magnitude. I cut AI platform run-rate cost 40% — roughly $400K a year — without
renegotiating anything.**

Every organization I have worked with treats AI cost as a sourcing problem first. Get a committed
spend discount, get a better rate card, move to reserved capacity. Those are worth doing and they
are not where the money is. The money is in how many tokens a transaction consumes, which model
serves it, whether a GPU sits idle, and whether anybody can state the cost of a single unit of work.

I carry the budget this argument is about. I own a $12M annual budget and the FinOps cost
accountability for a multi-cloud data and AI platform in a HIPAA-regulated payer and provider
estate, and I instituted the AI FinOps governance that produced the 40%: token budgeting, model
tiering and routing, GPU right-sizing, and per-use-case unit-cost reporting across AWS and Azure. I
also had to defend each of those four to engineering leads who had better things to build, which is
why the sections below are about what made them stick rather than only what they are.

> **Provenance.** These are career outcomes from programs I led in HIPAA-regulated payer and
> provider environments, across AWS and Azure. Nothing here reproduces client systems, proprietary
> code, or PHI.

## The only number that matters

Cost per unit of value. Cost per prior authorization processed. Cost per claim screened. Cost per
ticket deflected. Cost per note abstracted.

Total spend is a budget conversation. Unit cost is an engineering conversation, and it is the only
one that tells you whether to scale a use case up, hold it, or shut it down. A use case at $0.08 per
transaction against a manual baseline of $6 is a decision that makes itself. The same use case at
$4.10 per transaction is a research project with a production badge, and the team running it usually
does not know which one they have.

Here is the test I apply in my own portfolio reviews, and it is uncomfortable in most rooms: **ask a
team for the cost per transaction of their AI use case.** Not monthly spend. Cost per transaction,
with the denominator defined.

Most cannot answer. Some produce monthly spend divided by request count, which ignores the GPU
reservation, the vector store, the orchestration, the evaluation runs and the retry traffic. A few
have the number. In my experience the teams that have the number are, without exception, the teams
whose cost is under control — not because measurement is magic, but because the act of computing it
forces the architectural questions. You cannot compute cost per transaction without knowing your
token profile, your model mix and your idle capacity, and once you know those three things you can
see where the money goes.

A team that cannot state its unit cost is not managing cost. It is observing it.

## The four mechanisms that produced the 40%

### 1. Token budgeting

A token budget is a stated per-transaction allowance, enforced in code, with the behavior on
exhaustion designed rather than accidental. I introduced it as a platform requirement, not a
recommendation, after watching context creep eat a use case I had already approved on its unit
economics.

Without one, context grows monotonically. Someone adds three more retrieved chunks to fix a quality
complaint. Someone appends the full policy document because truncating it caused an error once.
Someone keeps the whole conversation in context because trimming it was harder. None of these are
unreasonable individually and together they triple the cost of a transaction over six months, with
no corresponding quality gain anybody measured.

What a budget actually looks like:

- A per-use-case ceiling on input and output tokens, asserted in the service, logged per call.
- Retrieval tuned for precision over recall, because every low-value chunk is paid for on every
  call. Reranking a smaller final context usually costs less than retrieving a larger one.
- Prompt caching for the stable prefix — system instructions, criteria, few-shot material — which in
  healthcare workloads is often the majority of input tokens and is identical across calls.
- Summarized or windowed conversation state rather than full history.
- Output caps with a structured format, because unconstrained generation is a cost line nobody
  reviews.
- A regression test that fails the build when the token profile grows beyond the budget. Treat it
  exactly like a latency regression.

That last point is the one that makes it durable, and I got there the slow way. My first version of
this was a dashboard and a monthly review, which is what I had and what was easy to stand up. It
decayed inside two quarters — the chart was accurate, everyone saw it, and the numbers kept rising,
because a chart is information and a failing build is a decision. Moving the budget into the
pipeline as a test is what made it hold.

### 2. Model tiering and routing

Running one capable model for everything is the most common cost architecture and the most
expensive. It is also where I started, because it is the simplest thing to get to production. The
fix I put in was to tier by task difficulty and route.

| Tier               | Workload shape                                                                                                 | Typical share of volume                  |
| ------------------ | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| Small / fast model | Classification, routing, extraction against a fixed schema, intent detection, formatting, deterministic checks | The majority of calls in most portfolios |
| Mid model          | Summarization, retrieval-grounded answering with citations, straightforward reasoning over assembled evidence  | Substantial                              |
| Frontier model     | Multi-step reasoning, ambiguous clinical criteria, adversarial or novel cases, anything escalated              | Small, and it should be                  |

Two design notes that decide whether this works.

**Route on observable features, not on vibes.** Input length, document type, whether the required
criteria were cleanly matched, whether retrieval returned high-confidence evidence, whether this
case was previously escalated. Routing logic that depends on an LLM call to decide which LLM to call
adds cost and a failure mode.

**Design the escalation path, and measure it.** Cheap-model-first with escalation on low confidence
or failed validation gets you most of the saving at most of the quality, but only if escalation
actually fires. Measure the escalation rate and the quality of post-escalation outcomes. If
escalation never fires you have mis-set the threshold and you are quietly shipping worse answers; if
it fires on half of traffic you have paid for two calls to do one job.

We sustained a **98% quality SLA** across production models through this, and I held the SLA as the
constraint rather than the cost target — which mattered, because the first question I was asked
about tiering was whether I was quietly degrading the product to make a budget number. Tiering did
not trade quality for cost. Done properly it trades _uniform_ spend for _targeted_ spend, and most
workloads do not need the frontier model for the same reason most queries do not need a full table
scan.

### 3. GPU right-sizing

Self-hosted inference on Kubernetes is where cost hides, because the bill is for capacity rather
than for calls, and capacity is provisioned for peak and paid for at trough.

What moved the number: measuring actual utilization rather than reading the allocation request;
consolidating low-traffic models onto shared capacity instead of giving each one a dedicated pool;
batching where latency tolerance allowed; scaling to zero for genuinely bursty internal workloads;
and matching accelerator class to the model rather than defaulting to the largest available. And the
least sophisticated finding in the whole exercise, which was mine to own: development and evaluation
clusters provisioned like production and never scaled down, on a platform whose cost I was
accountable for. Nobody had been asked to look, so nobody looked.

The structural point: if you self-host, your cost driver is utilization, not tokens. If you use a
managed API, your cost driver is tokens, not utilization. Teams routinely apply the wrong mental
model to their own deployment and optimize the thing that is not costing them anything.

### 4. Per-use-case unit-cost reporting

Everything above depends on this and it is mostly a tagging and attribution problem, which is why it
gets deferred. If I were doing the 40% again I would do this part first — I did it third, and the
two mechanisms before it were argued on anecdote until the attribution existed.

Every call carries a use case identifier. Shared infrastructure is allocated, not pooled into an
unattributable overhead line. Reports show cost per transaction by use case, trended, next to the
volume and the quality metric. The report goes to the use case owner, not only to the platform team,
because the platform team cannot fix a prompt and the use case owner cannot see the cost.

The behavioral effect was larger than the direct one, and it is the part I did not predict. When a
team sees their own unit cost weekly, they optimize it without being asked. When cost sits in a
central platform line, nobody owns it and the platform team — mine — is left arguing with eight
teams about other people's prompts. Routing the report to the use case owner did more for the
run-rate than any single optimization I made.

> 🖼 **Figure 1 — Per-use-case unit cost report.** _(image to generate)_
>
> - **Type:** dashboard mock — synthetic numbers only, labelled illustrative
> - **Shows:** that cost per unit of value, set beside the manual baseline and the quality metric,
>   is the view that makes a scale-or-stop decision obvious.
> - **Contains:** a single report page. Header: "AI unit economics — by use case · illustrative,
>   synthetic". A table with one row per use case (Prior auth decision support, Claim screening,
>   Ticket deflection, Note abstraction, HCC candidate identification) and columns: monthly volume,
>   cost per transaction, manual baseline cost per transaction, ratio, quality metric against SLA,
>   trend sparkline over 6 months. Two rows visually flagged — one green where unit cost is far
>   below baseline, one amber where unit cost is approaching baseline. Below the table, three
>   panels: a stacked bar of cost composition per transaction (model inference, retrieval, GPU
>   reservation, orchestration, evaluation runs, retries); a line chart of cost per transaction
>   trending down while volume trends up; a small tile row with two coverage figures, "Share of
>   spend attributed" and "Use cases with a stated unit cost", both shown near complete.
> - **Style:** clean enterprise FinOps report, flat vector, muted blue and grey tones with a single
>   amber and a single green accent, light background, legible at 1600px wide, no vendor logos,
>   watermark text "illustrative — synthetic data".
> - **File:** `images/per-use-case-unit-cost-report.png`
> - **Size:** 1600×900

## The counter-argument: model prices keep falling

This is the serious objection and it deserves a serious answer, because the premise is correct. Cost
per token has fallen dramatically and repeatedly, and capability at a given price point keeps
improving. If that continues, is optimization work wasted — overtaken by the next price cut before
it pays back?

No, for three reasons.

**Scope expands to fill the budget.** This is the most reliable pattern in the field. Price per
token halves, and within two quarters the same use cases consume more tokens: longer context, more
retrieved evidence, multi-step reasoning, self-critique passes, agentic loops that make eight calls
where one used to do. Net spend does not fall. I have sat through several of these price cuts
holding the budget, and I have never once seen one show up as a reduction in my AI bill. It shows up
as more consumption at the same bill, which is fine — if the additional consumption is buying
something. Unit-cost discipline is how you know whether it is.

**Falling prices make unit cost matter more, not less, because volume follows price.** The use cases
that are cost-prohibitive today become viable tomorrow, and they are higher-volume than today's. A
transaction at $0.40 at 10K/month is a rounding error. The same inefficiency at $0.04 and 2M/month
is a real line item, and the inefficiency is identical. Scale amplifies unit-cost mistakes faster
than price cuts erase them.

**And the discipline is a capability, not a one-time saving.** This is the part I would most want to
land. The $400K was not the point. The point is that a platform which can state its cost per
transaction per use case can answer the question that actually gates an AI portfolio: _can we afford
the next one?_ With per-use-case unit economics I can answer that in a week, with a number, in front
of the executive committee I report the portfolio to. Without them I would be escalating to a
committee that cannot evaluate the request, and the default answer in that situation is no.

Unit-cost discipline is what converts a fixed AI budget into a portfolio you can keep adding to. It
is a yes-machine, not a cost-cutting exercise. That framing is also the only one that survives
contact with a product team, because nobody optimizes enthusiastically for austerity and everybody
optimizes for shipping their next thing.

## Where I think cost optimization is genuinely the wrong priority

To be fair to the other side, there are cases where this is premature.

While a use case is proving value, optimize for learning speed. A pre-production use case spending
$3K a month is not a cost problem, it is a rounding error with a lesson attached, and making its
engineers think about token budgets before they know whether the thing works is false economy.

Where the human cost dwarfs the compute cost, which in healthcare is most of the time, a small
quality gain usually beats a large cost reduction. If a model change saves a clinician forty seconds
per case across a 400K-case annual volume, no amount of token optimization competes with that.
Always compare the AI unit cost to the baseline unit cost of the process it replaces, not to zero.

And if your total AI spend is under a few hundred thousand dollars a year, build the _measurement_
and skip the optimization. The attribution and reporting is what you will wish you had when the
spend is ten times larger; the tuning can wait until there is something worth tuning.

The thing not to do is what most organizations do, and what I did: skip the measurement because the
spend is small, then retrofit attribution across a portfolio of running production services at the
point where finance starts asking questions. Instrument early, optimize later. The instrumentation
is cheap exactly when it feels unnecessary.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. My own perspectives and independent work, not those of any employer or client._
