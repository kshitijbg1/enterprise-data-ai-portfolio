# Agents Are a Tool, Not a Strategy

**Most of the production AI value I have shipped in healthcare came from constrained extraction and
grounded retrieval, not from autonomous agents. This folder is where I work out the exception: the
narrow set of problems where letting a model choose its own next step genuinely beats a pipeline.**

The honest version of the last three years looks like this. The prior authorization workflow I
designed, which cut turnaround from 5 days to 24 hours, was a tightly scoped extraction and rules
pipeline with a clinician in the loop. The fraud, waste and abuse work that cut false positives 22%
was supervised learning plus a graph. The assistants I directed, now serving 6,000 users, are
retrieval with hard grounding rules. None of those are agents. They are pipelines with an LLM in one
or two steps, and that is why they passed review and stayed up.

So where do agents earn their cost? When the sequence of steps cannot be known in advance, when the
task has a cheap and reliable verifier, and when a wrong answer is caught before it reaches anyone.
That is a real set, and it is smaller than the market claims. The one place it paid at scale for me
was software engineering, where the test suite is the verifier and code review is the gate.

The result, in practice: driving org-wide adoption of agentic coding tools inside a secure SDLC with
automated governance gates lifted engineering throughput **45%** and cut defect escape rate **30%**
across **1,200 engineers**. That worked because the reward signal was already there. Most enterprise
workflows do not have one, and that absence is the real blocker, not model capability.

> **Provenance.** The 45% / 30% / 1,200-engineer numbers are career outcomes from my current role.
> Everything in this folder is independent work: pattern sketches and reference builds on synthetic
> data and public standards, with no client systems, proprietary code, or PHI.

I am an architect and engineering leader twenty years in, and I still write code. The builds in this
folder are mine rather than client work: I designed each one, wrote it, and ran it, because I wanted
to know where agent autonomy genuinely pays before I let it near a regulated estate. My day job is
architecture strategy and the solution-approval path for a 40-person organisation across three payer
and provider estates, and I chair the design reviews that agentic proposals have to pass. It is hard
to chair that review honestly without having built the thing.

> 🖼 **Figure 1 — Pipeline with an LLM step, versus an agent.** _(image to generate)_
>
> - **Type:** illustration
> - **Shows:** why almost all of the production value I have shipped came from constrained
>   pipelines, and the narrow shape where an agent loop is the right answer instead.
> - **Contains:** two stacked panels on one canvas. Top panel, titled "What shipped": a
>   left-to-right pipeline of five fixed stages — "Ingest: X12 + clinical note", "Constrained
>   extraction (LLM)", "Deterministic policy match", "Human gate", "Decision" — with only the second
>   stage tinted to mark it as the model step, and a caption strip beneath reading "step sequence
>   known in advance · testable · auditable". Bottom panel, titled "What an agent is for": a closed
>   loop of three nodes — "Reason", "Act", "Observe" — inside a dashed box labelled "step budget",
>   with one arrow leaving the loop into a gate labelled "Verifier" and two exits from that gate,
>   "Accepted" and "Rejected, retry". Caption strip beneath reading "step sequence unknown · cheap
>   reliable verifier · error caught before anyone sees it". Between the two panels, a single
>   divider line carrying the words "the difference is the verifier, not the model".
> - **Style:** clean enterprise architecture diagram, flat vector, muted blue and grey tones with
>   one amber accent for the gates, legible at 1600px wide, light background, no vendor logos, no
>   photographs.
> - **File:** `images/pipeline-versus-agent.png`
> - **Size:** 1600×900

## How I use this folder

These are pattern-demonstration builds I did myself, not client engagements. Each write-up says
whether I built the pattern, what surprised me when I did, and whether I would put it in production.
Each one answers five questions in the same order, because that is the order the design review I
chair asks them in:

1. What problem does this pattern actually solve?
2. What does the design look like, concretely?
3. How does it fail, and how do you see the failure?
4. How do you evaluate it before it ships?
5. What does it look like applied to a healthcare problem on synthetic data?

One of the ten patterns I built and then rejected — multi-agent debate. That write-up is more useful
than the ones where the pattern worked, so I left the verdict in rather than quietly dropping the
section.

I keep framework talk generic on purpose. The pattern is the durable part; the SDK is not. Where a
build runs on Claude, I default to the current generation (`claude-opus-5` for reasoning and
planning, `claude-sonnet-5` for the high-volume worker path) rather than pinning to whatever was
current when the code was written. Model IDs age badly. Patterns do not.

## What is in this folder

| Area                                                                           | What it covers                                                                                                           | Read it for                                                      |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| [Agentic AI patterns](AgenticAI/README.md)                                     | Ten foundational agent patterns, how they compose, and when each is the wrong choice                                     | Picking a pattern for a real workflow                            |
| [Foundational patterns](AgenticAI/foundational-patterns.md)                    | Structured output, RAG with citation grounding, ReAct planning, multi-tool orchestration, memory, human-in-loop approval | The six patterns that cover most production work                 |
| [Advanced patterns](AgenticAI/advanced-patterns.md)                            | Cost-aware routing, event-triggered automation, multi-agent debate, self-reflection with auto-eval                       | Scaling cost and quality past the first use case                 |
| [Advanced builds](AdvancedProjects/README.md)                                  | Four sandboxed research builds and the safety posture they share                                                         | How to let an agent take real actions without regretting it      |
| [Multi-agent research system](AdvancedProjects/multi-agent-research-system.md) | Orchestrator plus specialist researchers, source-grounded synthesis, per-claim verification                              | Fan-out research, and why verification beats more researchers    |
| [Autonomous coding agents](AdvancedProjects/autonomous-coding-agents.md)       | Test-driven agent loops, shell sandboxing, permission tiers, diff review, CI governance gates                            | The one agent class that paid off at enterprise scale            |
| [Browser agent](AdvancedProjects/browser-agent.md)                             | DOM vs vision grounding, action-space design, and the prompt-injection problem                                           | Why reading the open web is the hardest safety problem in agents |

## The decision I actually apply

Before I approve an agentic design, it has to clear four things. Three of the four are usually fine.
The fourth is where most proposals die.

| Test          | Question                                                                              | Common failure                                       |
| ------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Complexity    | Is the step sequence genuinely unknown ahead of time?                                 | It is knowable. Write the pipeline.                  |
| Value         | Does the outcome justify 10-100x the token cost and 10x the latency of a single call? | A $0.02 answer wrapped in a $2.00 loop               |
| Viability     | Is the model actually good at this task shape?                                        | Agent used to paper over a bad retrieval index       |
| Cost of error | Is there a verifier, a reviewer, or a rollback?                                       | **No verifier. This is the one that kills designs.** |

The same four tests, drawn as the path a proposal actually takes through my review:

```mermaid
flowchart TB
  P["Agentic design<br/>proposed to me"] --> C{"Complexity<br/>is the step sequence<br/>genuinely unknown?"}
  C -->|"No, it is knowable"| W1["Write the pipeline"]
  C -->|Yes| V{"Value<br/>worth 10-100x tokens<br/>and 10x latency?"}
  V -->|No| W2["One call, or batch it"]
  V -->|Yes| M{"Viability<br/>is the model good<br/>at this task shape?"}
  M -->|No| W3["Fix retrieval first"]
  M -->|Yes| E{"Cost of error<br/>verifier, reviewer<br/>or rollback?"}
  E -->|"No verifier"| X["Rejected: unbounded generator<br/>in front of production"]
  E -->|Yes| A["Approved, with budgets,<br/>gates and an audit trail"]

  classDef q fill:#e8f1fb,stroke:#2f6fb0,color:#13263a
  classDef alt fill:#fdf2e3,stroke:#c08a2e,color:#13263a
  classDef kill fill:#f7edf7,stroke:#8d4f8d,color:#13263a
  classDef ok fill:#eef6ee,stroke:#4a8a4a,color:#13263a
  class P,C,V,M,E q
  class W1,W2,W3 alt
  class X kill
  class A ok
```

The three amber boxes are not rejections. They are the better answer, and most proposals that reach
me belong in one of them.

If there is no verifier, you do not have an agent. You have an unbounded generator in front of a
production system. In a HIPAA-regulated environment that is not a technical preference, it is a
control failure, and it will not get through a Responsible AI review. See
[Responsible AI governance](../00-Overview/ResponsibleAI.md) for the review path those designs have
to pass.

## What the patterns here are not

- **Not benchmarks.** None of these numbers are claims about model quality.
- **Not production code.** Sandboxed builds on synthetic data. Credentials are least-privilege,
  actions are allowlisted, spend is capped.
- **Not clinical tools.** Nothing here is validated for clinical decision support, and nothing here
  touches a real patient record.
- **Not investment advice.** The research build works public market data for one reason: it is a
  convenient domain with messy sources and real disagreement between them.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. My own perspectives and independent work, not those of any employer or client._
