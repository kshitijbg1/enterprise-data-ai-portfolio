# Four Patterns for When the First Use Case Works

**These four come after a pattern is in production and the problem has changed from "does it work"
to "what does it cost" and "how to know it is still right".**

**Challenge** — Control cost and quality on an AI platform once the first use case ships and the second and third land on the same gateway.

**Industry problem** — Mixed healthcare AI traffic sends trivial lookups and hard coverage determinations to the same model, spend grows faster than value, and generative quality drifts with no signal until a user complains.

**Approach** — Classify and route each request to the cheapest tier that passes its eval bar, trigger work on events rather than schedules, and stack deterministic-first critics with scheduled auto-evaluation; reserve debate for the rare genuinely contested case.

**Standard pattern** — Routing, cost and spend caps, event-triggered orchestration, evaluator-optimizer self-reflection, and multi-agent debate (built and rejected).

**Outcome** — Token budgeting, model tiering and routing, GPU right-sizing and per-use-case unit-cost reporting cut AI platform run-rate 40%, roughly $400K a year, with no change to the quality SLA. (career outcome)

The [six foundational patterns](foundational-patterns.md) get a capability live. Then the bill
arrives, the second and third use cases land on the same platform, and quality starts drifting
without anyone noticing. Cost-aware routing and event triggers address the first problem.
Self-reflection addresses the second. Multi-agent debate is mostly a distraction — a case made here
rather than skipped, because the thing was built and measured before that verdict was reached.

> **Provenance.** The AI FinOps outcome below is a career outcome from a current enterprise role. The
> builds and sketches here are independent reference work on synthetic data and public standards. No
> client systems, proprietary code, or PHI. Where a build runs on Claude the default is the current
> generation; the published Anthropic list prices quoted are as of October 2026 and will move.

Two of these four came out of a bill rather than a whiteboard. AI FinOps accountability for the
platform — the budget, the unit-cost reporting, and the quarterly number taken to the executive
committee — is where the router in section 1 comes from: run-rate was growing faster than the value
it bought. The routing sketch below worked the logic out, measured per request class, and the
measured version then went into the production gateway. Debate in section 3 is the opposite story:
built because it kept being proposed, measured against the alternative, and decided against. Both
verdicts are tested rather than assumed, which is the only reason to state them this plainly.

---

## 1. Cost-Aware Agent Router

### The problem

> **Pattern — Cost-aware routing:** A cheap classifier sends each request to the lowest tier that clears its eval bar, with escalation on low confidence and a hard spend cap ahead of everything.

The first platform shipped the default way: every request to the best model available. That is
correct for exactly one week — while the thing is being proven — and wrong forever after. A
"what is my copay" lookup and a complex multi-criteria coverage determination are not the same
workload, and paying frontier prices for the first one subsidises nothing.

The waste is structural, not incidental. In a mixed workload most requests are easy. Run all of a
mostly-simple traffic mix on the top tier and most of the spend buys capability nobody is using.
That is what the unit-cost report showed once there was a unit-cost report — a thing left invisible
for longer than it should have been.

The result, in practice: the AI FinOps governance instituted — token budgeting, model tiering and
routing, GPU right-sizing, and per-use-case unit-cost reporting across AWS and Azure — cut AI
platform run-rate cost **40%, roughly $400K a year**, with no change to the quality SLA. Routing was
the largest single lever in that, but the unit-cost reporting is what made any of it possible.
Arguing for a routing table, or defending the quality tradeoff to a business owner, is impossible
without per-use-case numbers in front of both parties.

### The design

The routing logic is four steps, and the order is the design.

**Step 1 — classify request complexity, cheaply.** A small, fast classifier assigns the request to a
complexity class — the cheapest model available, or a trained classifier where traffic
is stable enough. The rule: the classifier must be an order of magnitude cheaper than the
decision it is making, or the cost has moved rather than gone.

**Step 2 — route to the cheapest model that passes the eval bar for that class.** The routing
table is an output of measurement rather than an opinion; a first attempt by opinion was wrong.
Define a quality bar per class, run every candidate tier against that class's eval
set, route to the cheapest tier that clears the bar. Nobody picks a model and hopes.

**Step 3 — escalate on low confidence.** The router can be wrong, and running one without an
escalation path is not worth doing. A cheap tier that returns low confidence, fails output
validation, or abstains goes to the next tier up. Escalation is what makes the router safe to be
aggressive with, because the downside of a misroute becomes a retry rather than a bad answer. It is
not free — an escalation rate in the low teens is normal, and it belongs in the cost model from the
start.

**Step 4 — cap spend per use case.** A hard daily and monthly ceiling per use case. The cap sits at
the gateway rather than inside each use case's code, because a cap a team can edit is not a cap.
Each one needs a defined behaviour on breach: degrade to a cheaper tier, queue, or refuse with a
clear error. This is the only control that survives a bug in the retry logic, and it is what
turns a runaway loop into an alert instead of an invoice.

```mermaid
flowchart LR
  REQ["Request<br/>+ use case"] --> CAP{"Spend cap<br/>checked first"}
  CAP -->|Breached| DEG["Degrade · queue · refuse"]
  CAP -->|OK| CLS["Classify complexity<br/>cheapest model available"]
  CLS --> TBL["Routing table<br/>class to cheapest passing tier"]
  TBL --> T0["Tier 0<br/>lookup · summarize"]
  TBL --> T1["Tier 1<br/>extract · multi-hop"]
  TBL --> T2["Tier 2<br/>determination"]
  T0 --> CK{"Valid, and<br/>above the class bar?"}
  T1 --> CK
  T2 --> CK
  CK -->|No| ESC["Escalate one tier"]
  ESC --> CK
  CK -->|Yes| MET["Meter to use case<br/>and complexity class"]
  MET --> OUT["Response"]

  classDef io fill:#e8f1fb,stroke:#2f6fb0,color:#13263a
  classDef chk fill:#fdf2e3,stroke:#c08a2e,color:#13263a
  classDef tier fill:#eef6ee,stroke:#4a8a4a,color:#13263a
  classDef fin fill:#f7edf7,stroke:#8d4f8d,color:#13263a
  class REQ,CLS,TBL,OUT io
  class CAP,CK,ESC chk
  class T0,T1,T2 tier
  class DEG,MET fin
```

The cap sits ahead of the classifier on purpose. A request that cannot be paid for should not cost a
classifier call either.

```python
TIERS = [
    # Cheapest first. Thresholds come from per-class eval runs, not intuition.
    {"model": "claude-haiku-4-5", "in": 1.00, "out":  5.00},
    {"model": "claude-sonnet-5",  "in": 2.00, "out": 10.00},
    {"model": "claude-opus-5",    "in": 5.00, "out": 25.00},
]  # USD per million tokens, Anthropic list price as of Oct 2026

ROUTING = {                 # class -> cheapest tier index that passed that class's eval bar
    "lookup":          0,   # single-fact retrieval, closed answer set
    "summarize":       0,
    "extract":         1,   # schema-constrained extraction over clinical text
    "multi_hop":       1,
    "determination":   2,   # multi-criteria policy reasoning, cited
}

def route(request, use_case):
    if not budget.allows(use_case):                      # step 4 — hard cap, checked first
        return budget.degrade_or_refuse(use_case, request)

    cls = classify(request)                              # step 1 — cheap classifier
    tier = ROUTING[cls]                                  # step 2 — measured, not guessed

    while tier < len(TIERS):                             # step 3 — escalate, do not guess twice
        out = call(TIERS[tier]["model"], request)
        if out.valid and out.confidence >= BAR[cls]:
            meter.record(use_case, cls, tier, out.usage)  # unit-cost reporting is the whole point
            return out
        tier += 1
    return out.with_flag("escalation_exhausted")
```

**The levers, in order — and model choice is not first.** Tiering gets the attention. It was
not where most of the early saving came from:

| Lever                        | Typical effect                          | Why it comes first                                                                |
| ---------------------------- | --------------------------------------- | --------------------------------------------------------------------------------- |
| **Prompt caching**           | Large cut on repeated-prefix traffic    | No quality tradeoff at all. Pure win.                                             |
| **Input hygiene**            | Often 30-50% of input tokens            | Most prompts carry context nobody reads. Free.                                    |
| **Output hygiene**           | Direct, linear                          | Capping verbosity and using structured output cuts the expensive side of the bill |
| **Batch**                    | ~50% on anything not latency-sensitive  | Nightly HEDIS gap scoring does not need a synchronous call                        |
| **Effort / reasoning depth** | Significant within one model            | Cheaper than switching models, and it keeps one cache namespace                   |
| **Model tiering**            | Significant, but has a quality tradeoff | Do this after the free wins, with evals per class                                 |

Caching is model-scoped, so a cascade across three models forfeits cache reuse between them. That is
a real cost most routing analyses omit — this one included, until the cache hit rate dropped and the
cause surfaced. The top model at lower reasoning effort, with one cache namespace, has since beaten
a three-tier cascade outright. Measure that before building the cascade.

**Measure cost per completed task, not cost per call.** A cheap model that needs three more agent
steps, or that escalates 40% of the time, is not cheap. This single metric correction changes which
routing table wins more often than any other analysis here.

<!--
> 🖼 **Figure 1 — The same traffic, routed and unrouted.** _(image to generate)_
>
> - **Type:** animation (GIF/MP4)
> - **Shows:** where the money goes when every request is sent to the top model, and what changes
>   when each request is classified first and metered on the way out.
> - **Contains:** one stage, two phases. Phase 1, titled "Every request to the best model": a stream
>   of small request dots enters from the left, each dot tagged with its class — "lookup",
>   "summarize", "extract", "multi-hop", "determination" — and all of them flow into a single tall
>   tier marked "Tier 2". A spend bar at the bottom fills fast, and a side caption reads "most of
>   this buys capability nobody is using". Phase 2, titled "Classified, then routed": the same dot
>   stream enters, passes through a small gate labelled "cap", then a gate labelled "classify", and
>   fans out along three paths into three tiers drawn at different heights, "Tier 0", "Tier 1",
>   "Tier 2", with the bulk of the stream going to Tier 0 and only the "determination" dots reaching
>   Tier 2. One dot on the Tier 0 path turns amber and hops up one tier along an arrow labelled
>   "escalate", to show escalation is a normal cost rather than a fault. Each path carries a running
>   label "cost per completed task" rather than cost per call. The same spend bar fills visibly
>   slower. Final held frame: the two spend bars side by side with the caption "unit-cost reporting
>   first, then the routing table — illustrative shapes, not measured values".
> - **Style:** clean flat vector motion graphic, muted blue and grey tones with one amber accent for
>   the escalating request, legible at 1600px wide, light background, no vendor logos, roughly 14
>   seconds, looping.
> - **File:** `images/cost-aware-routing.gif`
> - **Size:** 1600×900
-->

### Failure modes

- **Classifier error compounding.** A misclassified request routes to a tier that cannot do the job.
  Escalation covers it if escalation exists; without escalation you have silently degraded quality
  on a slice of traffic you are not measuring.
- **Routing table drift.** Models change underneath you. A table measured in March is an assumption
  by September. Fix: re-run the per-class eval on every model or prompt change, and treat the table
  as a versioned artifact.
- **Cache invalidation by routing.** Sending similar traffic to different models destroys cache hit
  rates. Fix: route at the use-case level where you can, not per request.
- **Optimising the wrong thing.** Cutting 30% off a workload that is 2% of spend. Fix: unit-cost
  reporting per use case before any optimisation work.
- **Cap with no defined breach behaviour.** The cap fires and the feature returns a 500. Fix: decide
  degrade-vs-queue-vs-refuse per use case, up front.

### Eval approach

- **Per-class quality**, with the bar defined before routing is built. This is the gating artifact.
- **Escalation rate per class.** Rising escalation means the table is stale.
- **Cost per completed task**, by class and by use case, tracked over time.
- **Quality regression monitor** on the cheap tiers specifically. A shadow sample re-run on the top
  tier and compared, on a schedule.
- **Cap breach frequency.** Frequent breaches mean the cap is wrong or something is looping.

### Healthcare example

A member services and clinical assistant platform with five use cases on one gateway, which is the
shape this ran on. Benefit lookups and conversation summarisation go to the cheapest tier.
Schema-constrained extraction from clinical notes runs mid-tier. Coverage determinations with cited
criteria run on the top tier with no option to route down, because the output feeds a clinician
decision and quality there is not worth trading for cost at any ratio. Every call is metered to a use
case and a complexity class, and the weekly report shows cost per completed task per use case — that
report is what makes the conversation with a business owner possible at all, and it is the artifact
to build first. Nightly HEDIS care-gap scoring across the synthetic population goes through
batch, because nothing about it is latency-sensitive.

<!--
> 🖼 **Figure 2 — The weekly unit-cost report.** _(image to generate)_
>
> - **Type:** dashboard mock
> - **Shows:** the one artifact that makes a cost conversation with a business owner possible, and
>   the reason I build it before I build any routing.
> - **Contains:** a single report page, clearly watermarked "Illustrative — synthetic figures".
>   Header row with four tiles: "Spend this week", "Cost per completed task", "Escalation rate",
>   "Cap breaches". Main table, one row per use case — "Benefit lookup", "Conversation summary",
>   "Clinical note extraction", "Coverage determination", "HEDIS gap scoring (batch)" — with columns
>   "requests", "complexity class mix" shown as a small stacked bar per row, "tier mix", "cost per
>   completed task", "week-on-week change" shown as a small sparkline, and "cap headroom" shown as a
>   thin gauge. Beneath it, two small panels: a line chart titled "Cost per completed task over 12
>   weeks" with one line per use case and a step-change marked by a vertical annotation reading
>   "routing table v2", and a bar panel titled "Spend by lever" with bars for "prompt caching",
>   "input hygiene", "batch", "reasoning effort", "model tiering". No totals that imply a real
>   budget.
> - **Style:** clean enterprise dashboard mock, flat vector, muted blue and grey tones, generous
>   white space, legible at 1600px wide, light background, no vendor logos, no real currency totals.
> - **File:** `images/unit-cost-report-mock.png`
> - **Size:** 1600×1000
-->

See [AI FinOps](../../00-Overview/AIFinOps.md) for the governance model around this.

---

## 2. Event-Triggered Automation Agent

### The problem

Most enterprise AI work gets framed as a request-response interaction, because that is how demos
work. Most of the value shipped here is reactive: a claim lands, a document arrives, a lab result
posts, a provider record changes. Polling for those is wasteful and slow. A nightly batch is simple
and sometimes right, and has been the choice here more than once, but it puts a floor of hours on
anything time-sensitive.

### The design

The agent is the easy part. The event plumbing is where this pattern lives or dies, and it is where
the design review goes.

> **Pattern — Event-triggered orchestration:** A filter, idempotency on a business key, rate limiting, a dead-letter queue and a spend cap on the trigger are what separate a reactive agent from an event storm with an uncapped model behind it.

```mermaid
flowchart LR
  E["Event source<br/>Kafka · webhook · FHIR Subscription · file landing"] --> F{"Filter<br/>should this fire?"}
  F -->|No| X["Drop + count"]
  F -->|Yes| D{"Idempotency check<br/>seen this key?"}
  D -->|Seen| Y["Skip + count"]
  D -->|New| Q["Queue<br/>rate-limited, DLQ attached"]
  Q --> A["Agent run<br/>step + token + spend budget"]
  A --> R{"Outcome"}
  R -->|Success| S["Act or propose<br/>+ audit log"]
  R -->|Needs human| H["Review queue"]
  R -->|Failed| L["Retry with backoff<br/>then dead letter"]

  classDef io fill:#e8f1fb,stroke:#2f6fb0,color:#13263a
  classDef ctl fill:#fdf2e3,stroke:#c08a2e,color:#13263a
  classDef out fill:#eef6ee,stroke:#4a8a4a,color:#13263a
  class E,Q io
  class F,D,R,L ctl
  class S,H,X,Y out
```

**Five things no design ships without:**

1. **Idempotency on a business key**, not a message ID. The same claim will be delivered twice. This
   one has a scar: dedupe on the Kafka offset and the agent runs twice on the same claim
   and produces two contradictory outputs, which is worse than failing. Key on claim ID plus version.
2. **A filter before the queue.** Most events should not trigger an agent. Decide cheaply and
   deterministically, and count what was dropped — the drop rate is the earliest signal that the
   trigger is mis-specified, and it is the first number to ask for.
3. **Rate limiting with a defined backpressure behaviour.** A source system replaying a day of
   events is not a hypothetical. Decide now whether you shed, queue, or degrade.
4. **A dead letter queue someone actually reads.** An event-triggered agent fails silently by
   default, which is the worst property a system can have.
5. **A spend cap on the trigger itself.** An event storm with an uncapped agent behind it is the
   single most expensive failure mode in this entire document.

**Latency class drives the design.** It is the first question to ask of an event-driven proposal,
because it determines everything downstream and teams usually have not decided:

| Class          | Target  | Design                                                             |
| -------------- | ------- | ------------------------------------------------------------------ |
| Real-time      | Seconds | Synchronous, small model, tight budget, no agent loop if avoidable |
| Near-real-time | Minutes | Queue plus worker, agent loop with a step cap                      |
| Scheduled      | Hours   | Batch API, 50% cheaper, no reason not to                           |

Do not build a real-time agent for a near-real-time problem. The cost difference is large and the
value difference is usually zero. More designs get reclassified down a row than up one.

### Failure modes

- **Event storms.** A replay or a bad upstream deploy multiplies volume 1000x. Mitigation: rate
  limit, spend cap, circuit breaker.
- **Duplicate processing.** Covered above, and it is the most common real bug in this pattern.
- **Ordering assumptions.** The agent assumes event B arrives after event A. It does not.
  Mitigation: make each run read current state rather than trusting the event payload as the full
  picture.
- **Silent failure.** Nobody notices for three weeks. Mitigation: alarm on throughput falling, not
  just on errors rising. An agent that processes zero events is as broken as one that errors.
- **Trigger scope creep.** The filter loosens over time until the agent runs on everything.
  Mitigation: treat the filter as a reviewed artifact with an owner.

### Eval approach

- **Trigger precision and recall** against a labelled event set: did it fire when it should, and not
  when it should not?
- **Idempotency test** — deliver every event twice in a test harness and assert one outcome.
- **Replay test** — push a day of events in a minute and confirm the caps hold.
- **End-to-end latency distribution**, p50 and p95, against the stated class.
- **DLQ rate and age.** Non-zero age is a process failure, not a technical one.

### Healthcare example

Document intake on synthetic prior authorization attachments. A clinical document lands in storage;
the event fires; a filter checks document type and whether the related case is still open — most
documents drop here, because they relate to already-decided cases. Surviving events dedupe on
document hash plus case ID, then an agent extracts the clinical criteria addressed, matches them
against the open request's unmet criteria, and either advances the case or posts a structured note
to the clinician queue. Near-real-time class, minutes not seconds, with a step cap of six, a
per-case spend cap, and a dead letter queue reviewed daily. The surprise here is that the
filter, not the agent, is the thing that makes it work: getting the drop rate right is what keeps
the cost sane, and the filter predicate took more time than the extraction prompt.

---

## 3. Multi-Agent Debate System

### The problem

A single model pass can be confidently wrong in a way that is invisible from the output. Debate —
two or more agents arguing positions, with a judge resolving — is the proposed fix. The theory is
that errors are uncorrelated and the disagreement surfaces them.

### Be honest: this is usually not worth it

The uncomfortable part first, because every write-up of this pattern buries it. This is a
verdict tested rather than assumed. The appeals-review debate described at the end of this
section was built and run head to head against a single pass with self-reflection on the same task
set, and the debate version cost several times more without clearly winning. The pattern has been
turned down since on that basis, and would be again.

Debate costs 5-10x a single pass. The agents are usually the same model with different prompts,
which means their errors are substantially correlated — if the model has a blind spot, both debaters
share it, they agree enthusiastically, and you pay 8x for a more confident wrong answer. The judge
is also the same model, so it shares the blind spot too. And debate converges on the most
_persuasive_ position, not the most correct one, which is actively harmful when the correct answer
is "the evidence does not support a conclusion".

Before reaching for debate, work these in order. One of them has solved it every time so far:

1. **Better retrieval.** Most "the model was wrong" cases are "the model did not have the document".
2. **Self-reflection with an external check** (pattern 4 below) at roughly 2x cost instead of 8x.
3. **Structured criterion-by-criterion output** that forces the model to address each element
   separately, which gets most of debate's benefit for the price of a schema.
4. **A human reviewer** on the slice that matters. Often cheaper than 8x tokens and much better.

### When it does earn its cost

Three conditions, and all three have to hold. No candidate has ever cleared all three:

- **The question is genuinely contested** — reasonable experts disagree, and there is no retrievable
  ground truth. A coverage determination where the policy language is ambiguous qualifies. "What is
  this member's copay" does not.
- **The cost of a wrong answer dwarfs 10x tokens.** A decision with legal, clinical, or large
  financial consequence.
- **You can make the debaters genuinely different.** Different models, or — better — different
  _evidence sets_ and different roles. Two agents given the same evidence and the same model are not
  independent. One arguing from the plan policy and one arguing from the clinical literature are.

The independence requirement is the hard one and it is what makes or breaks the pattern. Without
real independence you are buying noise at 8x, and that is exactly what the measurement showed.

### The design

```mermaid
flowchart TB
  Q["Contested question<br/>+ evidence set"] --> A1["Advocate A<br/>evidence set 1, role 1"]
  Q --> A2["Advocate B<br/>evidence set 2, role 2"]
  A1 --> C["Cross-examination<br/>1-2 rounds, hard cap"]
  A2 --> C
  C --> J["Judge<br/>different model where possible"]
  J --> O{"Resolution"}
  O -->|"Clear winner"| R["Answer + the losing argument,<br/>preserved"]
  O -->|"Genuine tie"| U["Escalate to human<br/>with both cases stated"]

  classDef q fill:#e8f1fb,stroke:#2f6fb0,color:#13263a
  classDef dbt fill:#f7edf7,stroke:#8d4f8d,color:#13263a
  classDef res fill:#fdf2e3,stroke:#c08a2e,color:#13263a
  class Q q
  class A1,A2,C,J dbt
  class O,R,U res
```

Design notes that matter more than the topology, from building it:

- **Cap the rounds at one or two.** Quality does not improve past that; cost does.
- **Preserve the losing argument in the output.** This is the actual deliverable. A human reading
  "approved, and here is the strongest case against" is better informed than one reading "approved".
- **A tie must escalate, not resolve.** If the judge cannot separate them, that is the finding. A
  forced resolution throws away the only genuinely useful signal debate produces.
- **Use a different model for the judge** where you can, for whatever independence is available.

### Failure modes

- **Correlated errors.** The core failure. Same model, same blind spot, confident agreement.
- **Persuasion beats correctness.** The judge rewards rhetorical strength. Mitigation: make the
  judge score against explicit criteria with required citations, not against the argument as prose.
- **Cost explosion.** Rounds times agents times context growth. Mitigation: hard caps on both.
- **False confidence from consensus.** Two agents agreeing is reported as high confidence. It is not
  evidence of anything if they are not independent.
- **Debate used to dodge a decision.** Teams reach for it because they cannot define the quality
  bar. Define the bar instead.

### Eval approach

- **Debate vs single-pass, head to head**, on the same task set, with cost measured. If debate does
  not clearly win, do not ship it. This is the only eval that matters here and it is usually
  skipped.
- **Independence check** — correlation of errors between advocates. High correlation means the
  pattern is not doing what you think.
- **Tie rate.** Very low tie rates on genuinely contested questions mean the judge is forcing
  resolutions.
- **Cost per resolved question**, against a single pass plus human review as the baseline.

### Healthcare example

A synthetic appeals review study. An adverse determination is under appeal, the policy language is
ambiguous, and the clinical record is incomplete. One advocate argues from the plan's coverage
policy and claims history; the other argues from the submitted clinical record and public clinical
criteria. Each must cite spans. A judge scores against four stated criteria. The output is a
recommendation, the strongest counter-argument, and a confidence that escalates to a medical
director on a tie — which, on ambiguous policy language, is the common outcome and the honest one.

This was built to understand the pattern, not to put in front of a real appeal. For real
appeals the pattern that belongs there is
[human-in-loop approval](foundational-patterns.md#6-human-in-loop-approval-agent) with good evidence
presentation, and it costs a fraction as much. That judgement came from building both and
comparing them, which is the only sound way to reach it.

---

## 4. Self-Reflective Agent with Auto-Evaluation

### The problem

An agent produces an output and has no idea whether it is any good. In a pipeline a test catches
that. In a generative step there is nothing — the output ships at whatever quality it happened to
land on, and the first signal is a user complaint. That asymmetry is the reason to build
critics into the generative steps rather than around them.

### The design

> **Pattern — Evaluator-optimizer:** A critique-and-revise loop is only as good as the cheapest critic that can detect the failure that matters — deterministic checks first, an LLM judge last.

Reflection is a critique-and-revise loop, and its value is entirely determined by what the critic
can actually check. The hierarchy that ranks critics runs from "always worth it" to
"mostly theatre":

| Critic type                  | Example                                                                       | Reliability                             | Cost        |
| ---------------------------- | ----------------------------------------------------------------------------- | --------------------------------------- | ----------- |
| **Deterministic**            | Schema validation, citation spans exist, codes in a reference set, SQL parses | Highest. Use always.                    | Nearly free |
| **External tool**            | Test suite passes, query returns rows, totals reconcile                       | Very high                               | Low         |
| **Rubric-based LLM judge**   | Scored against explicit stated criteria                                       | Moderate; needs its own calibration     | Moderate    |
| **Open-ended self-critique** | "Review your answer and improve it"                                           | Low. Shares the generator's blind spot. | Moderate    |

The design rule falls straight out of that table: **use the cheapest
critic that can actually detect the failure you care about, and stack them in that order.**
Deterministic checks first, because they are free and they catch the embarrassing failures.
Open-ended self-critique last, and on most builds it never arrives.

```mermaid
flowchart LR
  GEN["Generated output"] --> D1{"Schema valid?"}
  D1 -->|No| RV["Revise<br/>critique must name a fix"]
  D1 -->|Yes| D2{"Citation spans<br/>exist verbatim?"}
  D2 -->|No| RV
  D2 -->|Yes| D3{"Codes in the<br/>reference set?"}
  D3 -->|No| RV
  D3 -->|Yes| J{"Rubric judge<br/>scored on stated criteria"}
  J -->|Findings| RV
  J -->|"No findings"| OK["Ship with evidence"]
  RV --> I{"Improved?"}
  I -->|Yes| D1
  I -->|No| FL["Ship flagged:<br/>unresolved, routed to a human"]

  classDef det fill:#eef6ee,stroke:#4a8a4a,color:#13263a
  classDef jud fill:#fdf2e3,stroke:#c08a2e,color:#13263a
  classDef w fill:#e8f1fb,stroke:#2f6fb0,color:#13263a
  classDef out fill:#f7edf7,stroke:#8d4f8d,color:#13263a
  class D1,D2,D3 det
  class J,I jud
  class GEN,RV w
  class OK,FL out
```

The three green checks are deterministic and nearly free, so they run first and they catch the
embarrassing failures. The judge runs only on what survives them.

```python
def reflect(task, max_rounds=2):
    out = generate(task)
    for _ in range(max_rounds):
        checks = [
            validate_schema(out),          # deterministic — free, non-negotiable
            verify_citations(out),         # deterministic — spans must exist verbatim
            validate_codes(out),           # deterministic — against a reference set
            run_rubric_judge(out, RUBRIC), # judged — only if the above pass
        ]
        failures = [c for c in checks if not c.ok]
        if not failures:
            return out.with_evidence(checks)
        revised = revise(out, failures)    # the critique must name a specific fix
        if not improved(revised, out, checks):
            break                          # reflection is not helping; stop paying for it
        out = revised
    return out.with_flag("unresolved", failures)
```

Three things in that loop are there for a reason:

- **The critique must be actionable.** "This could be clearer" produces a reworded answer with the
  same error. "Criterion 3 is asserted without a citation" produces a fix. Getting the second shape
  reliably needed the critic's output schema constrained.
- **Cap the rounds at two, and detect non-improvement.** The non-improvement check was added after
  a loop oscillated between two wrong answers until the budget stopped it. Reflection has
  sharply diminishing returns and no instinct for when to quit.
- **An unresolved output ships flagged, not silently.** The flag is the point: it is the signal that
  routes the item to a human.

**Auto-evaluation is the same machinery pointed at the fleet rather than the item**, and realising
that is what made the quality monitoring affordable. Run the critic offline over a sample of
production outputs, on a schedule, and the in-line gate becomes a drift detector — a prompt change,
a model update, a corpus that went stale, caught before a user reports it. The same rubric that
gates one output becomes a daily metric with a trend line, and that trend line is what goes to the
governance review.

### Failure modes

- **Shared blind spot.** The critic is the generator with a different prompt. It cannot see what the
  generator cannot see. Mitigation: deterministic and external checks carry the weight; treat the
  LLM judge as a secondary signal.
- **Reflection degrading output.** Revision makes it worse. It happens more than people expect.
  Mitigation: the non-improvement check, and never discard the original.
- **Uncalibrated judge.** The judge's scores are not validated against human judgment, so the metric
  drifts from quality. Mitigation: a human-labelled calibration set, re-measured periodically.
- **Cost doubling for nothing.** Reflection applied to a task with no checkable property.
  Mitigation: measure reflection-on vs reflection-off before shipping it.
- **Sycophantic self-approval.** Asked to critique itself, the model approves. Mitigation: require
  the critic to output specific findings against stated criteria, with "no findings" as an explicit
  and rarer branch.

### Eval approach

- **Reflection-on vs reflection-off**, same task set, quality and cost both measured. If the delta
  does not pay for the extra tokens, do not ship it.
- **Rounds to resolution** distribution. Mostly resolving at round 2 means something is wrong at
  round 1.
- **Degradation rate** — how often does revision make it worse?
- **Judge-to-human agreement** on a labelled calibration set. This is the number that tells you how
  much to trust your own quality monitor.
- **Auto-eval drift detection** — does the monitor catch a deliberately degraded prompt? Test it, or
  you have a dashboard rather than a control.

### Healthcare example

A HEDIS measure narrative generator on synthetic data. The agent produces a measure performance
narrative from computed rates. Deterministic critics check that every number in the narrative
matches the computed rate exactly, that every measure is referenced by its correct identifier, and
that denominators reconcile. A rubric judge then checks that stated causes are supported by the data
cited and that no causal claim exceeds the evidence. Two rounds maximum; unresolved items ship
flagged to an analyst. The same critics run nightly over a sample of outputs as a quality monitor,
and the number-matching check is the one that earns its keep — it is deterministic, it is free, and
a narrative with a wrong rate in it is the one failure that destroys credibility with a quality
team.

---

## What to build first

This is the order worth spending effort in, past the first use case, and it is the order it was
spent in on the platform:

1. **Unit-cost reporting per use case.** Not a pattern, a prerequisite. You cannot route or cap
   anything you are not metering.
2. **Deterministic critics on every generative output.** Cheapest quality win available.
3. **Caching and input hygiene**, before any model tiering.
4. **The routing table**, built from per-class evals.
5. **Auto-eval as a scheduled monitor**, so drift is a metric rather than an incident.

Debate is last, and on most platforms it never arrives. That is the right outcome.

---

_Part of [Healthcare Cloud, Data & AI](../../00-Overview/README.md). Built on synthetic data and
public standards. Independent perspectives and work, not those of any employer or client._
