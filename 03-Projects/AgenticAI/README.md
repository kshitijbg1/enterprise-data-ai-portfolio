# Ten Patterns That Cover Almost Every Agent I Have Needed

**Agent design is not open-ended. Nearly every workflow I have built decomposes into a small set of
repeatable patterns, and the skill is picking the simplest one that holds, not stacking all of
them.**

Teams reach for "an agent" when what they need is structured output with a retry, or retrieval with
real citations. The cost of that mistake is not just tokens. It is a system you cannot test, cannot
explain to a reviewer, and cannot debug at 2am, because the failure is a model decision rather than
a code path. So I keep the pattern list short and the escalation deliberate: start at the base, add
a layer only when a specific failure forces you to.

The ten below are ordered by how much freedom you hand the model. The first two hand over almost
none. The last two hand over a lot and cost accordingly.

> **Provenance.** These are patterns distilled from production work in healthcare payer and provider
> environments, rewritten here as independent reference builds on synthetic data and public
> standards. No client systems, proprietary code, or PHI.

This list is not a survey. I built all ten, most of them as small sketches on synthetic data,
because I sit on the approval side of the table: I chair the design reviews where teams bring
agentic proposals, and I did not want to judge a pattern I had only read about. Nine I would approve
for production with conditions. One — multi-agent debate — I built, measured and rejected, and the
write-up says so rather than hiding it.

## How the patterns compose

Everything rests on two things: a response you can parse, and a tool call you can trust. Planning
and memory sit on top of those. Multi-agent and self-reflection sit on top of planning. If the base
layer is shaky, nothing above it works — a planner that cannot reliably emit a tool call just fails
more expensively.

```mermaid
flowchart BT
  subgraph base["Base layer — make the model's output mechanical"]
    SO["1 · Structured Output<br/>schema-constrained response"]
    TU["Typed Tool Use<br/>the base every tool pattern sits on"]
  end

  subgraph mid["Control layer — manage steps and state"]
    RAG["2 · RAG + Citation Grounding"]
    PLAN["3 · ReAct Planning<br/>loop budget + termination"]
    ORCH["4 · Multi-Tool Orchestration"]
    MEM["5 · Memory<br/>scratchpad / summary / long-term"]
  end

  subgraph gate["Governance layer — bound cost and risk"]
    HITL["6 · Human-in-Loop Approval"]
    ROUTE["7 · Cost-Aware Router"]
    EVENT["8 · Event-Triggered Automation"]
  end

  subgraph top["Quality layer — spend tokens to buy correctness"]
    REFLECT["10 · Self-Reflection<br/>+ auto-evaluation"]
    DEBATE["9 · Multi-Agent Debate<br/>built it, rejected it"]
  end

  SO --> RAG
  SO --> PLAN
  TU --> ORCH
  TU --> PLAN
  PLAN --> MEM
  ORCH --> MEM
  RAG --> REFLECT
  PLAN --> REFLECT
  MEM --> REFLECT
  REFLECT --> DEBATE
  PLAN --> HITL
  ORCH --> HITL
  SO --> ROUTE
  EVENT --> PLAN

  classDef b fill:#e8f1fb,stroke:#2f6fb0,color:#13263a
  classDef m fill:#eef6ee,stroke:#4a8a4a,color:#13263a
  classDef g fill:#fdf2e3,stroke:#c08a2e,color:#13263a
  classDef t fill:#f7edf7,stroke:#8d4f8d,color:#13263a
  class SO,TU b
  class RAG,PLAN,ORCH,MEM m
  class HITL,ROUTE,EVENT g
  class REFLECT,DEBATE t
```

Read the arrows as "depends on", not "calls". A debate system depends on self-reflection working,
which depends on planning, which depends on structured output. The governance layer is sideways
rather than on top because approval gates and spend caps wrap whatever is underneath them. The
numbers match the table below, so a pattern can be read in both directions: where it sits, and what
it is for.

> 🖼 **Figure 1 — The agent pattern stack.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** the same dependency stack as the Mermaid above, laid out as a single poster a reader
>   can take in at a glance and point at in a design review.
> - **Contains:** four horizontal bands, bottom to top, each band labelled on the left edge. Band 1,
>   "Base — make the output mechanical": two tiles, "1 Structured Output" and "Typed Tool Use". Band
>   2, "Control — manage steps and state": four tiles, "2 RAG + Citation Grounding", "3 ReAct
>   Planning", "4 Multi-Tool Orchestration", "5 Memory". Band 3, "Quality — spend tokens to buy
>   correctness": two tiles, "10 Self-Reflection + Auto-Eval" and "9 Multi-Agent Debate", the debate
>   tile drawn greyed out and struck through with a small side note "built it, measured it, rejected
>   it". Running up the right-hand side of all three bands, a vertical band labelled "Governance —
>   bounds everything underneath" holding three tiles, "6 Human-in-Loop Approval", "7 Cost-Aware
>   Router", "8 Event-Triggered Automation". Thin upward arrows from each tile to the tiles it
>   depends on. Along the left margin, a vertical axis arrow labelled at the bottom "least freedom
>   handed to the model, least cost" and at the top "most freedom, most cost".
> - **Style:** clean enterprise architecture poster, flat vector, muted blue for the base band
>   through to muted purple at the top, amber for the governance band, legible at 1600px wide, light
>   background, no vendor logos.
> - **File:** `images/agent-pattern-stack.png`
> - **Size:** 1600×1000

## The ten patterns

| #   | Pattern                                                                                                         | What it solves                                             | Use it when                                                               | Do not use it when                                                                            |
| --- | --------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| 1   | [Structured Output Agent](foundational-patterns.md#1-structured-output-agent)                                   | Free text is not callable by downstream code               | You need a typed object a service, a table, or a rules engine can consume | The consumer is a human reading prose                                                         |
| 2   | [RAG Agent with Citation Grounding](foundational-patterns.md#2-rag-agent-with-citation-grounding)               | Answers that sound right and are not traceable             | The answer must be defensible against a source document                   | The corpus is small enough to fit in context, or the question is reasoning rather than recall |
| 3   | [ReAct Planning Agent](foundational-patterns.md#3-react-planning-agent)                                         | Tasks whose step sequence is not knowable up front         | Branching depends on what earlier steps return                            | You can draw the DAG. Draw it and schedule it.                                                |
| 4   | [Multi-Tool Orchestration Agent](foundational-patterns.md#4-multi-tool-orchestration-agent)                     | One task needs several systems in an order the model picks | 3-15 well-typed tools across systems with no single owning service        | Two tools and a fixed order, or 60 tools where selection accuracy collapses                   |
| 5   | [Memory-Enabled Conversational Agent](foundational-patterns.md#5-memory-enabled-conversational-agent)           | Context that must survive a turn, a session, or a year     | Multi-turn work where earlier state changes the right answer              | Single-shot requests, or anywhere stale state is worse than no state                          |
| 6   | [Human-in-Loop Approval Agent](foundational-patterns.md#6-human-in-loop-approval-agent)                         | Actions with consequences the model should not own         | Clinical, financial, or member-facing effects                             | The reviewer has no real ability to say no — then it is theatre, not control                  |
| 7   | [Cost-Aware Agent Router](advanced-patterns.md#1-cost-aware-agent-router)                                       | Paying frontier prices for trivial requests                | Mixed traffic with a wide complexity spread and a per-class quality bar   | Low volume, or classes you cannot evaluate separately                                         |
| 8   | [Event-Triggered Automation Agent](advanced-patterns.md#2-event-triggered-automation-agent)                     | Work that should start on a signal, not a schedule         | Reacting to a claim, a document, a ticket, a webhook                      | The event fires at a rate you cannot afford or cannot idempotently dedupe                     |
| 9   | [Multi-Agent Debate System](advanced-patterns.md#3-multi-agent-debate-system)                                   | Single-pass answers that are confidently wrong             | Genuinely contested questions where the cost of error dwarfs 5-10x tokens | Almost always. Try self-reflection first.                                                     |
| 10  | [Self-Reflective Agent with Auto-Evaluation](advanced-patterns.md#4-self-reflective-agent-with-auto-evaluation) | No signal on whether the output was good                   | You have a rubric or a checkable property and a bounded retry budget      | The critic shares the generator's blind spot — then reflection just adds confidence           |

The last two columns are my verdict, not a survey of opinion. Where I landed after building them:
patterns 1 and 2 produced almost all of the production value I have shipped, and they get the least
attention. Pattern 6 decides whether anything ships at all in a regulated estate, and it is the one
most proposals arrive without. Pattern 3 I have turned down more often than I have approved, because
the team could draw the flowchart. Pattern 9 I would not approve today.

## Files in this folder

- **[foundational-patterns.md](foundational-patterns.md)** — patterns 1-6 in depth: problem, design,
  failure modes, eval approach, and a healthcare example on synthetic data for each.
- **[advanced-patterns.md](advanced-patterns.md)** — patterns 7-10 in depth, including the routing
  logic behind a 40% AI platform cost reduction and an honest account of when debate is waste.

## Three things I would tell a team starting here

**Build the base layer first and make it boring.** Schema-constrained output and typed tool results
are not the interesting part, and they are where the reliability comes from. An agent that gets the
right answer 95% of the time but emits unparseable JSON 3% of the time is a 92% agent.

**Budget the loop before you write it.** Every agentic pattern needs a step cap, a token cap, a
wall-clock cap, and a defined behaviour when it hits one. Hitting a cap should produce a structured
"I could not finish, here is how far I got", never a truncated answer that looks complete.

**Instrument the decisions, not just the outputs.** Log which tool was chosen and why, which
documents were retrieved, which memory was injected, which branch the planner took. When an agent is
wrong, the output tells you nothing. The decision trace tells you everything.

---

_Part of [Healthcare Cloud, Data & AI](../../00-Overview/README.md). Built on synthetic data and
public standards. My own perspectives and independent work, not those of any employer or client._
