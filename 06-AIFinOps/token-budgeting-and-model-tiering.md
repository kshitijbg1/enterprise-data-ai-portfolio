# Most Enterprise AI Spend Goes to Routing Easy Questions to Expensive Models

**The default architecture for a new AI capability is one model for everything, and the model chosen
is the most capable one available, because that is what passed the first demo. That single decision
is usually the largest controllable cost in the platform.**

**Challenge** — Routing every task, including the high-volume mechanical ones, to the most capable
model is usually the largest controllable cost in an AI platform.

**Industry problem** — The default for a new capability is one model for everything, and the most
capable one, because that is what passed the first demo — so classification, extraction and "what is
my deductible" all run on the frontier tier.

**Approach** — Measure the real task distribution, define task classes with an evaluation bar
each, and route every class to the cheapest model that clears its bar, escalating on low confidence
and excluding clinical paths from downward routing by policy.

**Standard pattern** — Model tiering and routing with per-class token budgets, confidence escalation
and quality-gated downward routing.

**Outcome** — Token budgeting, tiering and routing were the two largest contributors to AI platform
run-rate cost down 40%, roughly $400K annually, with the 98% quality SLA held throughout (career
outcome).

It is an understandable default, and a commonly shipped one. You do not know the task distribution yet,
the strongest model makes the prototype work, and nobody wants to be the person who routed a
clinical question to a cheap model. So everything goes to the top tier, including classification,
extraction, routing, formatting and the large share of questions that are "what is my deductible".

The fix had three parts, and they only work together. Measure the real task
distribution from production traffic rather than guessing at it. Define task classes with an
evaluation bar for each, with clinical and operational SMEs labelling the golden sets. Then write
the routing policy: each class goes to the cheapest model that clears its bar, and escalates when
confidence is low. That third part carries the one non-negotiable rule: **downward routing happens
only when the eval gate still passes.** A cheaper system that is wrong more often has not
saved money. It has moved the cost onto the clinician reviewing the output.

This policy is owned work. The task-class taxonomy was designed, the first classifier and its evaluation
harness built before handing it to the platform team, and the design review where every routing
change is approved was chaired directly. The judgement call most worth defending is the one that gives up savings:
clinical paths are excluded from downward routing entirely, by policy rather than by configuration,
so no cost pressure can reach them. That decision is the reason the rest of the
optimisation was allowed to be aggressive.

The result, in practice: **token budgeting, model tiering and routing** were the two largest
contributors to **AI platform run-rate cost down 40%, roughly $400K annually**, with the **98%
quality SLA** held throughout.

> **Provenance.** The outcome above is a career outcome. Thresholds and figures in the tables below
> are illustrative reference values, not client configuration.

## Token budgeting

A budget is not a report. It has a number, an owner, and something that happens when you hit it. The
first token budgets here were reports. They changed nothing for a quarter, and they only started changing
behaviour once caps that actually fire were attached.

> **Pattern — Token budgets:** Per use case, per tenant and per session, with soft caps that warn
> and mitigate and a hard cap whose behaviour is a product decision made in advance.

### Three levels, three purposes

| Level                    | What it protects against                                                     | Typical enforcement                                                        |
| ------------------------ | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Per use case             | A capability quietly becoming the largest line on the bill                   | Monthly token and cost budget, tracked weekly against the unit-cost target |
| Per tenant               | One account consuming capacity that another is paying for                    | Monthly allocation, rate limit, and priority class under contention        |
| Per user and per session | Runaway loops, abuse, and the long-tail power user who costs 400x the median | Session token cap, daily per-user cap, request rate limit                  |

Per-session caps matter more than they sound. In assistant traffic the cost distribution has a long
tail: a small number of sessions with very large contexts and long generations consume a
disproportionate share. A session cap costs almost nobody anything and removes the tail.

### Soft caps and hard caps

**Soft cap at 70% of budget.** Alert the owning team. Nothing changes for users. The purpose is lead
time to act.

**Soft cap at 90%.** Alert plus automatic mitigations that users barely notice: tighten the response
cache TTL, reduce retrieval `k` within the range the eval gate permits, cap output length to the
task class's p95 rather than its maximum, and shift any batch or non-interactive work to off-peak.
These are reversible and they buy days.

**Hard cap at 100%.** Something has to happen, and the something is a product decision made in
advance, not an engineering decision made at 2am.

### What happens at the hard cap

Per use case, decided at design time with the use-case owner, and written into the
configuration rather than left to whoever is on call. The options:

| Behaviour                     | Appropriate for                              | What the user sees                                        |
| ----------------------------- | -------------------------------------------- | --------------------------------------------------------- |
| Degrade a tier                | Internal assistants, summarisation, drafting | A slightly less polished answer. Usually unnoticed        |
| Queue and defer               | Batch screening, abstraction, backfills      | Work completes later. No user impact                      |
| Route to the human path       | Clinical and benefits decisions              | The pre-AI workflow, which still exists                   |
| Refuse with an honest message | Exploratory and low-stakes tools             | "Budget exhausted for this period." Clear, not mysterious |
| Breach the cap and alert      | A use case where stopping causes harm        | Nothing. The platform pays and the owner is paged         |

Three rules apply here.

**Never silently degrade quality on a clinical path.** A prior authorization recommendation produced
by a lower tier because a budget ran out, with no indication, is a patient-safety issue, not a cost
decision. Those use cases get "route to human" or "breach and alert", and the choice is documented.

**Never fail silently.** An unexplained error teaches users the system is unreliable and they stop
using it. The honest message costs nothing and preserves trust.

**Caps apply to non-production first and hardest.** Dev and test traffic on production model tiers
was real, material waste. Hard caps there are uncontroversial and immediate.

## Model tiering

Match model capability to task class. The work is in defining the classes honestly, not in picking
models.

### The task classes

This is the policy as written here. Note where the volume sits and where the policy refuses to go.

```mermaid
flowchart TB
    IN["Incoming request"] --> CLS["Classifier, tier 0<br/>runs on 100% of traffic<br/>cost must round to zero"]
    CLS --> T1["Class A<br/>mechanical<br/>highest volume"]
    CLS --> T2["Class B<br/>retrieval and synthesis<br/>most assistant volume"]
    CLS --> T3["Class C<br/>reasoning<br/>low volume"]
    CLS --> T4["Class D<br/>clinical, high stakes<br/>no downward routing"]

    T1 --> M1["Tier 1<br/>small model, often a parser"]
    T2 --> M2["Tier 2<br/>mid model"]
    T3 --> M3["Tier 3<br/>frontier model"]
    T4 --> M3

    M1 -.->|"low confidence"| M2
    M2 -.->|"low confidence or<br/>weak grounding"| M3
    M3 -.->|"low confidence or<br/>policy trigger"| HUMAN["Human review"]
    T4 --> HUMAN
```

> **Pattern — Model tiering / routing:** A near-free tier-0 classifier routes each task class to the
> cheapest model that clears its eval bar, escalating up on low confidence.

### The tiering table

| Task class                             | Examples                                                                                                                       | Tier | Model class                                                                | Cost posture                                                 | Eval bar                                                                                                                                          |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ---- | -------------------------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Class 0 — Routing**                  | Intent classification, task-class detection, language detection, safety pre-screen                                             | 0    | Smallest available model, or a fine-tuned classifier, or rules             | Negligible. Must be, since it runs on 100% of traffic        | Routing accuracy ≥ 97%; false-negative rate on the escalate decision ≤ 1%                                                                         |
| **Class A — Mechanical**               | Format conversion, field extraction from structured text, deterministic mapping, entity normalisation, template filling        | 1    | Small model. Often no model at all — a parser is cheaper and more reliable | Lowest. High volume, so this is where volume savings live    | Exact-match accuracy ≥ 99% on the golden set. Deterministic tasks must be deterministic                                                           |
| **Class B — Retrieval and synthesis**  | Answering from a known corpus, policy and benefit lookup, document summarisation, citation-grounded Q&A                        | 2    | Mid-capability model                                                       | The workhorse. Most assistant volume lands here              | Groundedness ≥ 0.95; unsupported claim rate ≤ 2%; citation validity ≥ 0.98; task accuracy ≥ 0.92                                                  |
| **Class C — Reasoning**                | Multi-step analysis, conflicting-criteria reconciliation, complex code generation, multi-document comparison, agentic planning | 3    | Frontier model                                                             | Highest per request, lowest volume. Accept the cost          | Task accuracy ≥ 0.90 on SME-labelled hard cases; reasoning-trace validity reviewed by SME                                                         |
| **Class D — Clinical and high stakes** | Prior authorization recommendation, medical necessity reasoning, risk adjustment coding support, FWA determination support     | 3    | Frontier model, always. No downward routing permitted                      | Cost is not the constraint. Correctness and auditability are | Class C bar, plus mandatory human-in-the-loop, plus full audit trail, plus fairness testing on synthetic cohorts, plus Responsible AI tier review |

The two most valuable rows are the cheapest ones. **Class 0 and Class A are where the volume is**,
and the first measurement of the traffic found both being served by a frontier model. The single largest
saving in the programme was not a clever optimisation. It was discovering how much of the traffic
was mechanical, a measurement that should have been taken a year earlier.

<!--
> 🖼 **Figure 1 — Tier mix before and after the routing policy.** _(image to generate)_
>
> - **Type:** diagram (chart mock)
> - **Shows:** that most of the saving came from moving mechanical traffic off the frontier tier,
>   not from reducing volume.
> - **Contains:** two stacked horizontal bars of equal total length, labelled "Before" and "After",
>   each segmented by model tier (tier 0 classifier, tier 1 small, tier 2 mid, tier 3 frontier) with
>   a distinct shade per tier and the task class named inside each segment; the Before bar almost
>   entirely tier 3; the After bar dominated by tier 0 and tier 1 with a thin tier 3 segment; below
>   each bar a small "cost per 1,000 requests" figure marked illustrative; a locked-padlock marker
>   on the small Class D portion of both bars with the label "excluded from downward routing by
>   policy"; a short legend noting that total request volume is identical in both bars.
> - **Style:** clean enterprise chart mock, flat vector, muted blue and grey tones with a single
>   accent for the frontier tier, legible at 1600px wide, light background, no vendor logos, all
>   figures visibly synthetic.
> - **File:** `images/tier-mix-before-after.png`
> - **Size:** 1600×900
-->

**Class D has no cost lever, and that is a deliberate decision rather than a limitation.** Downward
routing on clinical paths is prohibited by policy, not by configuration, so no cost pressure
can reach it and no engineer can tune it down under budget pressure at the end of a month. A request
to make it a tunable parameter with an approval step was refused, because in a HIPAA-regulated
estate making clinical inference cost-optimisable is a governance failure waiting for an incident
report, and the [Responsible AI](../00-Overview/ResponsibleAI.md) risk tiering is what classifies a
use case into it.

### How the classes get defined

Not from a whiteboard. From the traffic. The first labelling exercise ran with two SMEs
over a fortnight, and the distribution came back more mechanical than anyone on the team had
predicted.

1. **Sample a month of production requests** and have SMEs label a stratified sample by what the
   task actually requires. The distribution is always more mechanical than the team expects.
2. **For each class, build a golden set** from real traffic, labelled by SMEs, including the hard
   cases and the known failure modes.
3. **Score every available model tier against every class's golden set.** This is the table that
   makes routing decisions objective. It is also the artifact that lets you re-evaluate in three
   months when a new model lands.
4. **Set the eval bar from what the workflow needs, not from what a model achieves.** The bar is a
   requirement. If no cheap tier clears it, the class stays expensive and that is the correct
   answer.
5. **Re-run the whole matrix quarterly.** Model capability at a given price point moves fast.
   Tiering decisions go stale and the staleness costs money in both directions.

## Routing

Classify, then route to the cheapest model that passes the bar, then escalate on low confidence.

### The classifier

The first version of this was built in role, because it decides what everything else costs. Tier 0 runs
on every request, so it must be nearly free and fast: a small model or a fine-tuned classifier,
under 100ms, with a cost per call that rounds to nothing against the request it is routing.

Its most important property is **asymmetric error tolerance.** Misrouting a Class C request down to
tier 2 produces a bad answer. Misrouting a Class A request up to tier 3 costs a fraction of a cent.
So the classifier is tuned to be conservative: when uncertain, route up. The target is a false-negative
rate on the escalate decision under 1%, accepting a higher rate of unnecessary escalation as the
price. A classifier tuned for overall accuracy rather than asymmetric cost will quietly degrade
quality on the cases that matter most.

### Escalation on low confidence

Routing down is only safe with a reliable escalation path, so the escalation path was built before
the routing was turned on. These are the signals to escalate on:

- **Weak retrieval.** Low top-k relevance scores, or empty retrieval. If the grounding is thin, a
  bigger model will not fix it — escalate to a different retrieval strategy first, then to a higher
  tier, then to a human.
- **Low groundedness on the produced answer.** Run a cheap groundedness check on the tier-2 output.
  If it fails, re-run at tier 3. You pay for two calls on the escalated fraction, which is far
  cheaper than paying tier 3 on everything.
- **Self-reported uncertainty, used carefully.** Models are unreliable at estimating their own
  confidence. Useful as one signal among several, never alone.
- **Task-class ambiguity.** Classifier confidence below threshold routes up.
- **Explicit user request.** Let users ask for a more thorough answer. They are often right, the
  volume is low, and it builds trust in the system.

The economics of escalation are worth stating plainly. If 88% of Class B traffic resolves at tier 2
and 12% escalates to tier 3, you pay tier 2 on everything plus tier 3 on 12%. Against routing
everything to tier 3, that is a large saving even with the double-pay on escalations. The break-even
is roughly where the escalation rate approaches the tier-cost ratio, and if your escalation rate is
above 40% the class is misdefined — split it.

### Guardrails on routing

- **Routing rules are versioned configuration in Git**, applied by CI, never edited live. A
  routing change is a quality change, and treating it as an operational setting is how a cost
  decision becomes a silent quality decision. It travels as part of the system bundle described in
  [LLMOps and ModelOps](../05-AIPlatformEngineering/llmops-and-modelops.md).
- **Every routing change goes through the eval gate** for every class it touches. That review,
  chaired directly, has held changes that would have saved money. The gate is what makes cost work safe
  to do aggressively everywhere else.
- **The tier that served each request is logged**, so quality can be analysed per tier. Without this
  you cannot tell whether a quality dip came from routing or from something else.
- **Tier distribution is monitored as a metric.** A drift in the mix changes both cost and quality
  and is often the first sign that input distribution has shifted.
- **Class D is excluded from routing policy entirely.** Policy, not configuration.

## Prompt and context optimisation

The second-largest lever, and the one with the best effort-to-return ratio because most of it does
not touch quality at all.

### Prompt caching

Most enterprise prompts have a large stable prefix — system instructions, few-shot examples, policy
text, tool definitions — and a small variable suffix. Provider prompt caching charges a fraction for
cached prefix tokens.

- **Order the prompt stable-to-variable.** Static content first, retrieved context next, user query
  last. A prompt that interleaves them defeats caching entirely, and this is the most common
  mistake.
- **Keep the prefix genuinely stable.** A timestamp or a session ID in the system prompt invalidates
  the cache on every request. A single injected variable can eliminate the entire benefit.
- **Measure the cache hit rate and alert on it dropping.** A prompt change that breaks caching looks
  like a cost spike with no volume change, which is exactly what anomaly detection should catch.

Separately, **response caching** for repeated queries. Assistant traffic repeats heavily — the same
twenty benefit questions are a large share of volume. Semantic caching with a tight similarity
threshold extends the hit rate, but tighten it conservatively: a near-miss served from cache is a
wrong answer, and in a benefits context a wrong answer about coverage has consequences. The
threshold here was set tighter than the hit rate justified after shadow testing surfaced a near-miss on a
coverage question, a trade worth repeating. Cache keys are tenant-scoped, always, treated as a
compliance control rather than an optimisation detail.

### Context pruning

Context is the largest variable cost in a RAG system, and more context is not monotonically better.

- **Tune retrieval `k` against the eval gate with a cost term in the objective.** Teams tune `k` for
  maximum recall because recall has no cost term in their evaluation. Adding one changes that. Groundedness
  almost always plateaus well before the `k` that teams default to, and the tokens past the plateau
  are pure waste.
- **Rerank then truncate.** Retrieve broadly, rerank with a cheap cross-encoder, send only the top
  spans. The reranker call costs far less than the context tokens it removes.
- **Send spans, not documents.** Chunk and retrieve at a granularity that lets you send the relevant
  paragraph rather than the whole policy document.
- **Deduplicate.** Overlapping chunks from the same source are common after a corpus refresh and are
  paid for twice.
- **Trim conversation history.** Summarise older turns rather than resending them verbatim. In long
  assistant sessions history dominates the context budget.
- **Drop retrieval when it is not needed.** Class A tasks often need no retrieval at all. Running
  retrieval unconditionally because the framework does it by default is pure waste.

There is a quality argument for pruning too, not just a cost one: beyond a point, more context
degrades answers. The groundedness-versus-context-tokens correlation in
[observability and monitoring](../05-AIPlatformEngineering/observability-and-monitoring.md) usually
shows a peak, and running past it costs money to get worse answers.

### Output length limits

Output tokens cost several times input tokens with most providers, and output length is the
parameter teams never set.

- **Set `max_tokens` per task class from the observed p95**, not from the model's maximum. A
  classification task that can emit 4,000 tokens will occasionally emit 4,000 tokens.
- **Ask for structured output.** JSON with a schema is shorter and more useful than prose, and it
  eliminates the preamble.
- **Instruct for brevity and verify it.** "Answer in at most three sentences" works and is
  measurable.
- **Watch the finish-reason distribution.** A rising rate of length-capped completions means the cap
  is too tight and users are getting truncated answers, which is a quality failure disguised as a
  cost saving.

### Batching

- **Continuous batching on self-hosted serving.** Covered in
  [the Kubernetes runtime](../05-AIPlatformEngineering/platform-on-kubernetes.md). Large throughput
  gain for a small p50 cost. On by default.
- **Provider batch APIs for anything non-interactive.** Substantially cheaper per token with a
  latency trade-off measured in hours. Chart abstraction, bulk claim screening, corpus embedding and
  evaluation runs all belong here. Moving evaluation runs to batch was a saving nobody objected to.
- **Classify work as interactive or deferred at design time.** The default assumption that
  everything is interactive is expensive and usually wrong. Ask the business what latency the
  workflow actually needs, not what latency would be nice.

## The quality guardrail, stated plainly

Every lever on this page is subject to one enforced rule: **the evaluation gate for the
task class must still pass.** Not "mostly pass". Not "pass on average". Pass, on the versioned
golden set, with no regression against the incumbent, measured by the gates in
[LLMOps and ModelOps](../05-AIPlatformEngineering/llmops-and-modelops.md).

How that is enforced in practice:

- A routing, tiering, caching, `k`, or output-limit change is a system bundle change and runs the
  full eval suite.
- Shadow traffic compares the cheaper configuration against the incumbent on real distribution
  before any user sees it.
- The weekly unit-cost report shows quality next to cost, so a saving bought with quality is visible
  in the same row as the saving.
- A quality regression triggers automatic rollback. Cost does not.

This rigidity has a reason that is as much political as technical. The 40% reduction was
defensible in front of an executive committee because the 98% quality SLA held through it. A cost
programme that degrades quality gets reversed, and it takes the trust in the whole FinOps practice
with it. Better to bank a smaller saving that can be defended.

<!--
> 🖼 **Figure 2 — One request, classified and routed, with the cost ticking.** _(image to generate)_
>
> - **Type:** animation (GIF/MP4)
> - **Shows:** how a single request is classified, routed to a model tier, and sometimes escalated,
>   and what each hop adds to its cost.
> - **Contains:** a left-to-right lane diagram with five stations — Request, Classifier (tier 0),
>   Tier 1, Tier 2, Tier 3, and a separate Human review lane; a running cost counter in the top
>   right that increments as the request moves; beat 1, a benefits question enters, the classifier
>   lights up and the counter ticks a fraction of a cent, the request routes to tier 1 and resolves,
>   final cost shown; beat 2, the same diagram with a policy question, routed to tier 2, a
>   groundedness check fails, the escalation arrow to tier 3 animates, the counter adds the second
>   call and the frame labels it "double pay on the escalated fraction"; beat 3, a prior
>   authorization request enters, routes straight to tier 3, and a padlocked gate blocks the
>   downward arrows with the caption "Class D: no downward routing", ending in the Human review
>   lane; a persistent footer reading "Illustrative. Eval gate must pass before any downward route."
> - **Style:** clean enterprise flow animation, flat vector, muted blue and grey tones with one
>   accent for the active path and amber for the escalation, legible at 1600px wide, light
>   background, no vendor logos, 3 beats, roughly 4 seconds each, loops.
> - **File:** `images/request-routing-cost-animation.gif`
> - **Size:** 1600×900
-->

## Lessons learned

**Measure the task distribution before designing the tiers.** Every team involved
overestimated how hard their traffic is. The data is the argument.

**The classifier is the highest-leverage and highest-risk component.** It runs on everything. Tune
it asymmetrically, evaluate it as carefully as the models it routes to, and monitor its output
distribution.

**Caching is the cheapest win and the most fragile.** Large immediate return, and one careless
prompt edit undoes it. Monitor the hit rate as a first-class metric.

**Say no to downward routing somewhere, and say it early.** Carving out an explicit class where cost
is not a consideration is what made aggressive optimisation everywhere else both politically and
clinically acceptable. The carve-out came before the first routing change shipped, not in response to a
challenge, and that sequencing mattered. Without it, every optimisation conversation
turns into a safety argument.

**Re-run the tiering matrix quarterly.** Capability at a price point moves fast. A tiering decision
made a year ago is leaving money on the table or quality on the table, and you will not know which
until you re-measure.

## Where this connects

- [Unit economics](unit-economics.md) — the metric these levers move.
- [Infrastructure cost optimization](infrastructure-cost-optimization.md) — the capacity side.
- [Cost governance model](cost-governance-model.md) — budget ownership and enforcement.
- [LLMOps and ModelOps](../05-AIPlatformEngineering/llmops-and-modelops.md) — the eval gates that
  make all of this safe.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
