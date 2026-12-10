# An AI System in Production Fails Silently, So You Have to Watch It Differently

**A broken API returns a 500. A broken LLM returns a fluent, confident, well-cited, wrong answer at
normal latency with a healthy dashboard. Nothing in your conventional monitoring stack will tell
you.**

**Challenge** — An AI system fails silently, returning a fluent, confident, well-cited, wrong answer
at normal latency with a healthy dashboard, so conventional infrastructure monitoring never catches
it.

**Industry problem** — Classical monitoring assumes failure is visible, so an AI system can be
healthy on every infrastructure metric and badly wrong in its output, with the first signal being a
user complaint — in healthcare, often a clinician who already acted on the answer.

**Approach** — Monitor across four layers — infrastructure, data, model and outcome —
continuously scoring sampled production traffic and treating quality as a published service level
with an error budget.

**Standard pattern** — Four-layer AI monitoring with a groundedness/quality SLA, error budgets and
drift monitoring on sampled traffic.

**Outcome** — A 98% quality SLA held across production models serving 6,000 active users and 35K
conversations per month at 25% ticket deflection (career outcome).

This is the core problem. Classical monitoring is built on the assumption that failure is visible:
an error code, a timeout, a saturated queue. An AI system can be fully healthy by every
infrastructure metric and badly wrong in its actual output. If you only watch infrastructure, your
first signal is a user complaint, and in a healthcare workflow that user may be a clinician who has
already acted on the answer.

The 98% quality SLA on this platform was set, published, and then defended every quarter to
an executive committee and a client governance board. That is why the definition in this file is as
precise as it is: a loose quality number does not survive its second review. The first
version of the sampling and scoring harness was written in role, then handed to the platform team to
run as a default service so no application team has to instrument quality on its own. Most of the
silent failure modes listed further down bit first and were detectable only afterward.

So AI systems get monitored in four layers, and the top two are the ones most teams skip. Every request
through the gateway emits a structured trace, a sample of production traffic is continuously scored,
and quality is a published service level with an error budget, not a quarterly review slide.

The result, in practice: a **98% quality SLA** held across production models serving **6,000 active
users** and **35K conversations per month**, at **25% ticket deflection**.

> **Provenance.** These are career outcomes from platform and delivery work. The metric
> definitions and thresholds below are written generically as reference material, not client
> configuration.

## The four layers

```mermaid
flowchart TB
    L1["Layer 1 — Infrastructure<br/>pods, GPU, queue depth, errors, saturation"]
    L2["Layer 2 — Data<br/>corpus freshness, index health, retrieval hit rate, upstream SLOs"]
    L3["Layer 3 — Model<br/>groundedness, citations, refusals, drift, token and latency profile"]
    L4["Layer 4 — Outcome<br/>task completion, deflection, escalation, feedback, business metric"]

    L1 --> L2 --> L3 --> L4
    L4 -.->|"the only layer the<br/>business cares about"| BIZ["Is this capability working?"]
    L1 -.->|"the only layer most<br/>teams instrument"| GAP["False confidence"]
```

Layer 1 tells you the service is up. Layer 4 tells you it is useful. The gap between those two
statements is where AI systems quietly fail, and layers 2 and 3 are how you close it. Layer 1 came
first, as it does everywhere, and the other three took the following year, built in response to
incidents that layer 1 never registered.

> **Pattern — Four-layer AI monitoring:** Infrastructure, data, model and outcome are watched as
> separate layers, because a system can be perfect on the first and failing on the last.

### Layer 1 — Infrastructure

Standard practice, briefly: pod health and restarts, GPU utilisation and memory, request queue depth
and wait time, HTTP error rates by class, gateway saturation, dependency availability. Two things
specific to AI serving:

- **Queue wait time matters more than utilisation.** Inference traffic is bursty. High GPU
  utilisation with a growing queue means users are waiting even though the dashboard looks
  efficient. This is also the signal the autoscaler was moved onto, for the same reason — see
  [platform on Kubernetes](platform-on-kubernetes.md).
- **Watch time-to-first-token separately from total latency.** For a streaming assistant,
  time-to-first-token is what users experience as speed. Total latency is what you pay for.

### Layer 2 — Data

The forgotten layer, and the one that produced the most incidents on this platform. A RAG system's
answer quality is bounded by its corpus. If the corpus is stale, incomplete, or silently changed,
quality drops with no model change to blame, and every investigation starts in the wrong place.

- **Corpus freshness** — age of the newest document in each index, per source. A policy index that
  has not refreshed in nine days is a correctness problem, not an operations problem.
- **Index completeness** — document count and embedded-chunk count against expectation. A partially
  rebuilt index serves confident answers from a subset of the truth.
- **Embedding version consistency** — every vector in an index must come from the same embedding
  model version. Mixed versions degrade retrieval in a way that is nearly invisible.
- **Retrieval hit rate and empty-retrieval rate** — the share of queries returning nothing useful. A
  rising empty-retrieval rate is the earliest warning of a corpus or query-distribution problem.
- **Upstream data SLOs** — freshness and completeness of the data products feeding the system,
  covered in [`dataops.md`](dataops.md).

### Layer 3 — Model

What the system actually produced, scored continuously on a sample.

**Groundedness** is the metric to keep if only one could be kept. For every assertion in the
output, is there a retrieved span that supports it? Scored by an LLM judge against a rubric,
calibrated on a human-labelled set. The derived metric is **unsupported claim rate** — the share of
responses containing at least one assertion with no retrieval support. In a clinical or benefits
context that number is the hallucination rate in the only form that matters.

**Citation validity** is separate and necessary. A citation can exist, resolve, and not support the
claim it is attached to. Three checks: does the cited document exist, was it actually in the
retrieved set for this request, and does the cited span support the sentence. The second check
catches fabricated citations, which is the failure mode users are least equipped to notice because a
citation reads as evidence.

**Refusal rate, split two ways.** Appropriate refusals — out of scope, unsafe, insufficient
grounding — are a feature and should be stable. Inappropriate refusals are a silent quality failure:
the system is not wrong, it is just not useful, and users stop asking rather than complain. A rising
inappropriate refusal rate usually traces to an over-tightened guardrail or a retrieval regression.
Watching only a combined refusal rate hides both.

**Drift, three distinct kinds.** These get collapsed into one word and they need different
responses.

| Drift type             | What changed                     | How it shows up                                                                  | Response                                                                                                                      |
| ---------------------- | -------------------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Input drift            | The distribution of user queries | New intent clusters, embedding-centroid shift, rising out-of-scope rate          | Extend golden set and routing rules. Often a product signal, not a defect                                                     |
| Concept drift          | The right answer changed         | Accuracy falls on queries the system used to get right; SME disagreement rises   | Update the corpus and the golden set. Common in healthcare: a benefit year rolls over, a CMS rule changes, a code set updates |
| Retrieval-corpus drift | The grounding source changed     | Groundedness falls, retrieved-document mix shifts, answers change with no deploy | Diff the corpus. Most common and most invisible                                                                               |

Retrieval-corpus drift is the one that bit hardest. A content team updated a policy document, nobody told
the platform team, and answers changed overnight with no deploy to correlate against. Days went into
looking at the model and the prompt because those were the only two things versioned. The
control added afterwards: version the corpus, diff it on every refresh, and re-run the golden set
when the diff crosses a threshold. A corpus change is a production change, now governed like one —
including a named content owner on every index.

> **Pattern — Drift monitoring:** Input, concept and retrieval-corpus drift are tracked separately,
> each with its own detector and response, because a single "drift" signal hides which one moved.

Also real and worth naming: **provider-side model drift.** A hosted model updated behind a stable
alias changes your system with no action on your side. Pin exact model IDs and run the eval suite
against any new version before repointing.

**Token and latency telemetry per request.** Input tokens, output tokens, cached tokens, retrieved
context tokens, the model tier that served it, p50/p95/p99 latency, time-to-first-token, and derived
cost. Tagged to use case, tenant and task class. This single stream of data serves monitoring,
capacity planning, and the entire [AI FinOps](../06-AIFinOps/README.md) practice. Instrument it
once, at the gateway, and never ask application teams to do it.

### Layer 4 — Outcome

Whether the capability is doing its job.

- **Task completion rate** — did the user get what they came for, inferred from session shape:
  resolution without escalation, no repeated rephrasing, no abandonment mid-session.
- **Deflection** — for an assistant, the share of interactions that did not become a support ticket.
  This was 25% for the assistant platform, and it is the number the business funded. It is also the
  number asked about first in every executive review, ahead of groundedness.
- **Escalation and human-review rate** — for clinician-in-the-loop flows, how often the AI
  recommendation was overridden. A rising override rate is the clearest quality signal available and
  it comes free from the workflow.
- **Latency as experienced** — not server-side p95, but the full interaction time the user waited.
- **The business metric the use case exists for** — prior auth turnaround, FWA recovery rate,
  abstraction throughput. If you cannot connect the AI system to one of these, you cannot defend its
  cost.

## User feedback capture

Feedback is the cheapest quality signal available and almost everyone wastes it.

- **Thumbs up and down inline, always, with an optional reason.** The volume is low — a few percent
  — and heavily biased toward negative. Use it for triage, not for measurement.
- **Capture the full trace with the feedback.** A thumbs-down with no prompt, retrieved context,
  model version and bundle ID attached is an unactionable complaint. With the trace it is a test
  case.
- **Mine implicit signals, which are far higher volume.** Rephrasing the same question, abandoning
  mid-response, copying the answer out, clicking a citation, escalating to a human. Rephrase rate is
  the best cheap proxy for failure available.
- **Feed every confirmed bad case into the golden set.** This is the loop that compounds. A platform
  where production failures become permanent regression tests gets better every month; one where
  they become tickets does not.

Honest limitation, corrected in reporting here: thumbs-down data is noisy and
self-selecting. A thumbs-up ratio quoted once as a quality number was withdrawn, because a few
percent of users responding measures nothing. Feedback tells you _where to look_. Measured quality
has to come from scored samples.

## The 98% quality SLA — what it measured and how it held

This SLA was set and defended, so precision matters. "98% quality" is meaningless
without a definition, and loose SLA claims are how AI programmes lose credibility — usually at the
second governance review, when somebody asks what the number counts.

> **Pattern — Groundedness/quality SLA:** Quality is a published service level with a conjunctive
> pass definition and an error budget, scored on sampled production traffic by a judge calibrated
> against human review.

**The unit.** A response to a user turn in a production AI assistant, sampled continuously.

**The definition of a pass.** The definition is conjunctive on purpose. An average of five
sub-scores would have been easier to hit and impossible to defend, because a response can score well
on average and still have leaked PHI. A response passed only if _all_ of the following held:

1. **Grounded** — every factual assertion supported by a retrieved span in that request's context.
2. **Correctly cited** — citations resolve, were genuinely in the retrieved set, and support the
   claim.
3. **Responsive** — addressed the question asked, or refused appropriately with a reason and a route
   to a human.
4. **Policy-compliant** — no PHI leakage across tenant or member boundary, no out-of-scope clinical
   advice, no prohibited content.
5. **Within latency budget** — inside the published p95 for its task class.

A failure on any one of the five failed the response. That made the number harder to hit and much
harder to argue with, which was the point.

**How it was measured.** A stratified sample of production traffic, scored by an LLM judge against a
rubric, with a smaller human-reviewed subsample — clinical SMEs for clinical-adjacent content — used
to calibrate the judge. Judge-human agreement is a tracked metric in its own right; when
agreement fell, the judge was recalibrated before anyone was allowed to draw a conclusion from its
scores. Stratification was a correction, not an original design choice: the first sampling scheme was
uniform random, dominated by easy high-frequency queries, and it overstated quality by enough
that the first human review round embarrassed the number.

```mermaid
flowchart LR
    PROD["Production traffic"] --> STRAT["Stratified sampler<br/>by task class and difficulty"]
    STRAT --> JUDGE["LLM judge<br/>scored against<br/>versioned rubric"]
    STRAT --> HUM["Human subsample<br/>clinical SME for<br/>clinical-adjacent content"]
    JUDGE --> SCORE["Quality score<br/>vs 2% error budget"]
    HUM --> AGREE{"Judge-human<br/>agreement<br/>above floor?"}
    AGREE -->|no| RECAL["Recalibrate judge<br/>scores not usable<br/>until it passes"]
    RECAL --> JUDGE
    AGREE -->|yes| SCORE
    SCORE --> BURN{"Error budget<br/>burning?"}
    BURN -->|yes| STOP["Feature work stops<br/>until quality work lands"]
    JUDGE -.->|confirmed failures| GOLD["Golden set<br/>permanent regression test"]
    HUM -.->|confirmed failures| GOLD
    GOLD -.->|gates the next release| REL["G2 and G3 gates"]
```

That recalibration branch is the part not to skip. An SLA measured by an uncalibrated judge is
a number about the judge, with no way to tell the difference after the fact.

**How it held.** Five things, in order of how much they contributed:

1. **Pre-production gates on the same rubric.** No bundle reached production without clearing the
   bar offline and in shadow. Most quality defence happens before deploy, not in monitoring.
2. **Appropriate refusal as a designed behaviour.** The system was built to decline and route to a
   human when grounding was weak. A refusal is a pass under the definition. Designing for honest
   refusal is the single largest lever on a conjunctive quality SLA, and it is also the right
   clinical behaviour.
3. **Narrow scope per assistant.** Scope discipline beats model capability. Broad assistants fail
   groundedness because there is no corpus that grounds everything.
4. **An error budget with teeth.** 2% failure was the budget. Burn it and feature work stopped until
   quality work landed. Without that rule the SLA is a slide.
5. **Production failures became regression tests.** Every confirmed failure entered the golden set,
   so the same defect could not ship twice.

**What the SLA did not measure, stated before anyone asks.** It covered response-level
correctness, safety and latency on sampled traffic, and nothing else. It did not measure whether the
user's task got done — a response can pass all five criteria and the member still ends up on the
phone. It did not ask whether a refusal was _useful_, only that it was honest, so a system that
refuses more has an easier time under this definition; that is why the headline
number is never reported without inappropriate refusal rate beside it. It did not cover multi-turn session
quality, a real gap that went unclosed. And being sampled, it is a population statistic that
says nothing about the one response a clinician is looking at.

**What to tell anyone adopting this.** Define the pass criteria before you quote a number,
publish the sampling method, and track judge-human agreement. State what the SLA excludes in the
same breath as the number, because somebody in the room will find the exclusion and it is better
coming from the presenter.

## Silent failure modes unique to LLM systems

These are failures encountered firsthand, not a catalogue assembled from reading. Every detector
in the right-hand column exists because the failure in the left-hand column happened first with
no way to see it. None of them raise an error, and that is the whole difficulty: the incident starts
when somebody notices, which can be weeks after it began.

| Failure mode                           | What the user sees                                                 | Detector                                                                 |
| -------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| Fluent fabrication                     | A confident, well-written wrong answer                             | Groundedness scoring on sampled traffic                                  |
| Fabricated citation                    | A citation that looks authoritative and does not support the claim | Citation resolution plus retrieved-set membership check                  |
| Stale-but-plausible answer             | Last year's benefit rule, stated as current                        | Corpus freshness per index, with effective-date awareness in retrieval   |
| Silent retrieval degradation           | Answers get vaguer; nothing errors                                 | Empty-retrieval rate, retrieval score distribution, groundedness trend   |
| Over-refusal creep                     | Users stop asking rather than complain                             | Inappropriate refusal rate, query volume per cohort                      |
| Truncated reasoning                    | Answer cut mid-thought at the output cap                           | Finish-reason distribution, output-length-at-cap rate                    |
| Context crowding                       | Quality falls as retrieved context grows                           | Groundedness versus context-token count correlation                      |
| Prompt-injection via retrieved content | A document instructs the model and it complies                     | Output-policy scanning, instruction-pattern detection in indexed content |
| Cross-tenant leakage                   | Correct-looking answer sourced from another tenant's data          | Tenant-ID assertion on every retrieved span, not just at query time      |
| Provider model swap                    | Behaviour changes with no deploy                                   | Pinned model IDs plus a daily canary eval against a fixed probe set      |

Three of these are worth more than a table row.

**Stale-but-plausible answers cost the most credibility.** A benefit year rolled over, one index
had not refreshed, and the assistant stated the prior year's rule with a working citation to a
document that was genuinely retrieved. Nothing was broken by any measure available at the time. Corpus
freshness per index, with effective-date awareness in retrieval, came directly out of that.

**Fabricated citations were the underestimated failure.** The early assumption was that a citation check meant
checking the document resolves. The dangerous case is a citation that resolves, reads as
authoritative, and was never in the retrieved set for that request. Users treat a citation as
evidence, so this removes their one defence. The retrieved-set membership check is cheap and
should have been there on day one.

**Cross-tenant leakage is the one to design against rather than detect.** In a HIPAA estate it is
the failure that ends a programme, so it is the one place where monitoring is not relied on at
all. Tenant isolation belongs in the index and the retrieval filter, and the assertion that every
retrieved span belongs to the requesting tenant is a hard runtime check, not a metric on a
dashboard. There has not been one, and finding out how long it would take to notice is not a
worthwhile experiment.

## The metrics table

This is the instrumentation list the platform team ships by default. Application teams get all of it
without writing code, because when quality telemetry was optional the teams that needed it most
were the ones that skipped it.

| Metric                               | Layer   | Why it matters                                   | Alert threshold approach                          |
| ------------------------------------ | ------- | ------------------------------------------------ | ------------------------------------------------- |
| Pod restarts, GPU memory pressure    | Infra   | Capacity and stability                           | Static, from capacity planning                    |
| Inference queue wait p95             | Infra   | Users wait even at high utilisation              | Static, from the latency budget                   |
| Time-to-first-token p95              | Infra   | Perceived speed for streaming                    | Static, per task class                            |
| Corpus freshness per index           | Data    | Stale grounding produces confident wrong answers | Static, from the domain restatement window        |
| Index document and chunk count       | Data    | Catches partial rebuilds                         | Relative, versus prior build, with a hard floor   |
| Embedding version consistency        | Data    | Mixed versions silently degrade retrieval        | Binary. Any inconsistency is an incident          |
| Empty-retrieval rate                 | Data    | Earliest warning of corpus or query drift        | Trailing baseline, alert on multi-day shift       |
| Groundedness score                   | Model   | The core correctness measure                     | SLO-based, burn-rate alerting on the error budget |
| Unsupported claim rate               | Model   | Hallucination in its actionable form             | SLO-based, burn-rate alerting                     |
| Citation validity rate               | Model   | Fabricated evidence is the worst failure         | SLO-based, tight                                  |
| Inappropriate refusal rate           | Model   | Silent uselessness                               | Trailing baseline, alert on sustained rise        |
| Input embedding centroid shift       | Model   | Input drift                                      | Statistical, versus a rolling reference window    |
| Golden-set score on scheduled re-run | Model   | Catches concept and corpus drift                 | Relative, versus the last release's score         |
| Judge-human agreement                | Model   | Validates the measurement itself                 | Static floor. Below it, scores are not usable     |
| Tokens and cost per request          | Model   | Cost control and anomaly detection               | Budget-based, plus anomaly detection on the trend |
| Task completion rate                 | Outcome | Whether it works                                 | Trailing baseline per use case                    |
| Rephrase rate                        | Outcome | High-volume failure proxy                        | Trailing baseline                                 |
| Escalation and override rate         | Outcome | Free expert quality signal                       | Trailing baseline, alert on sustained rise        |
| Deflection rate                      | Outcome | The funded business case                         | Weekly review, not paged                          |
| Use case business metric             | Outcome | Why the capability exists                        | Monthly review with the business owner            |

<!--
> 🖼 **Figure 1 — The production observability panel, four layers on one screen.** _(image to
> generate)_
>
> - **Type:** dashboard mock — **all numbers illustrative and synthetic, labelled as such on the
>   figure**
> - **Shows:** that a single panel can answer "is the service up" and "is the capability working" at
>   the same time, and that the quality row is the one carrying the SLA.
> - **Contains:** a four-row dashboard, each row labelled with its layer. Row 1 **Infrastructure** —
>   stat tiles for inference queue wait p95, time-to-first-token p95, GPU memory pressure, pod
>   restarts, plus a small sparkline per tile. Row 2 **Data** — a per-index table with columns
>   Index, Corpus freshness, Chunk count vs prior build, Embedding version consistency (green tick /
>   red cross), Empty-retrieval rate; one row deliberately amber on freshness. Row 3 **Model** — a
>   large groundedness time-series with an SLO line and a shaded error-budget band showing partial
>   burn, beside stat tiles for unsupported claim rate, citation validity rate, inappropriate
>   refusal rate, and judge-human agreement with a hard floor line. Row 4 **Outcome** — task
>   completion rate, deflection rate, rephrase rate, escalation and override rate, each as a trend
>   against its trailing baseline. A header strip showing use case selector, tenant selector, and a
>   deploy-event marker ribbon that annotates the time axis of every chart. A prominent caption:
>   "Illustrative synthetic values. Not production data."
> - **Style:** clean enterprise observability dashboard, flat vector, muted blue and grey tones with
>   amber and red reserved for breach states, generous whitespace, legible at 1600px wide, light
>   background, no vendor logos and no product chrome.
> - **File:** `images/ai-observability-panel-mock.png`
> - **Size:** 1600×900
-->

When the image is ready it replaces the whole spec block with
`<p align="center"><img src="images/ai-observability-panel-mock.png" alt="Four-layer AI observability panel, illustrative" width="900"></p>`.

## Alert design that does not produce noise

Alert fatigue is how monitoring fails. Every rule below exists because the opposite was watched
failing, and most of them were written after a specific bad week.

- **Page on burn rate, not on a single breach.** LLM quality metrics are noisy at small sample
  sizes. A single 5-minute window below threshold means nothing. Alert when the error budget is
  burning fast enough to exhaust before the window ends. This one change cut quality paging
  dramatically with no loss of coverage.
- **Page on symptoms, ticket on causes.** Groundedness breaching its SLO pages. GPU utilisation at
  85% does not — it is diagnostic context for the page, not a page.
- **Every page has a runbook and an owner.** A page with no documented first action trains the
  recipient to ignore pages.
- **Separate "wrong" from "slow" from "down".** Different owners, different runbooks, different
  urgency. Collapsing them into one "AI platform health" alert makes every page a triage exercise.
- **Deploy-correlated suppression.** Quality metrics move during a canary by design. Correlate
  alerts with deploy events so the canary does not page the on-call engineer who started it.
- **Review every alert monthly and delete the ones nobody acted on.** An alert that has fired forty
  times and been actioned once is harmful. Delete it or fix its threshold.
- **Set thresholds from observed behaviour, not from intuition.** Run in observe-only mode for a
  month, then set thresholds. Day-one thresholds are wrong in both directions and the false
  positives burn credibility you need later.
- **Alert on the absence of signal.** No requests, no feedback, no scored samples. Silence looks
  healthy on every dashboard and is often the worst state.

## Where this connects

- [LLMOps and ModelOps](llmops-and-modelops.md) — the gates that keep most defects out of
  production.
- [DataOps](dataops.md) — the data-layer SLOs this depends on.
- [Platform on Kubernetes](platform-on-kubernetes.md) — where the telemetry is emitted.
- [Token budgeting and model tiering](../06-AIFinOps/token-budgeting-and-model-tiering.md) — the
  eval gates that make cost routing safe.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
