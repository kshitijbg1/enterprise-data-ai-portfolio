# Agents Are a Tool, Not a Strategy

**Most of the production AI value I have shipped in healthcare came from constrained extraction and
grounded retrieval, not from autonomous agents. This folder maps where autonomy actually pays.**

Both halves of this are mine. I led the org-wide rollout of agentic coding inside a secure SDLC to
1,200 engineers, wrote the four-part test below that I now apply in every design review, and built
the reference agents in this folder myself — sandboxed, on synthetic data, on my own time. Writing
them is how I learned which of the patterns I was approving actually hold up.

The honest version of the last three years looks like this. The prior authorization workflow that
cut turnaround from 5 days to 24 hours was a tightly scoped extraction and rules pipeline with a
clinician in the loop. The fraud, waste and abuse model that cut false positives 22% was supervised
learning plus a graph. The assistants serving 6,000 users are retrieval with hard grounding rules.
None of those are agents. They are pipelines with an LLM in one or two steps, and that is precisely
why they passed review and stayed up.

So where do agents earn their cost? When the sequence of steps genuinely cannot be known in advance,
when the task has a cheap and reliable verifier, and when a wrong answer is caught before it reaches
anyone. That is a real set, and it is smaller than the market claims. The one place it paid at scale
for me was software engineering, where the test suite is the verifier and code review is the gate.

The result, in practice: driving org-wide adoption of agentic coding tools inside a secure SDLC with
automated governance gates lifted engineering throughput **45%** and cut defect escape rate **30%**
across **1,200 engineers**. That worked because the reward signal was already there. Most enterprise
workflows do not have one, and that absence is the real blocker — not model capability.

> **Provenance.** The 45% / 30% / 1,200-engineer numbers are career outcomes from my current role.
> Everything in this folder is independent work: pattern sketches and reference builds on synthetic
> data and public standards, with no client systems, proprietary code, or PHI. See
> [`../docs/data-provenance.md`](../docs/data-provenance.md).

## The four-part test I apply

```mermaid
flowchart TB
  G["My four-part test: complexity · value · viability · cost of error"]
  G --> F["Foundational patterns<br/>structured output · grounded RAG · ReAct · multi-tool · memory · human approval"]
  F --> A["Advanced patterns<br/>cost-aware routing · event triggers · multi-agent debate · self-reflection"]
  A --> B["Reference builds<br/>research system · coding agents · browser agent"]
  B --> V["Ships only with a verifier, a reviewer or a rollback"]
```

Before I approve an agentic design it has to clear four questions. **Complexity:** is the step
sequence genuinely unknown ahead of time, or is it knowable and you should just write the pipeline?
**Value:** does the outcome justify 10-100x the token cost and 10x the latency of a single call, or
is it a $0.02 answer wrapped in a $2.00 loop? **Viability:** is the model actually good at this task
shape, or is the agent papering over a bad retrieval index? **Cost of error:** is there a verifier,
a reviewer, or a rollback?

Three of the four are usually fine. The fourth is where I kill proposals, including two of my own.
With no verifier you do not have an agent — you have an unbounded generator in front of a production
system, which in a HIPAA-regulated estate is a control failure, not a design preference.

## What these builds are not

Not benchmarks, and none of the numbers are claims about model quality. Not production code — I
built them sandboxed on synthetic data, with least-privilege credentials, allowlisted actions and
capped spend. Not clinical tools; nothing here is validated for clinical decision support. I keep
framework talk generic on purpose: the pattern is the durable part, the SDK is not.

## What is in this folder

- [Agentic AI patterns](../03-Projects/AgenticAI/README.md) — ten foundational agent patterns, how
  they compose, and when each is the wrong choice.
- [Foundational patterns](../03-Projects/AgenticAI/foundational-patterns.md) — structured output,
  grounded RAG, ReAct planning, multi-tool orchestration, memory, human-in-loop approval. The six
  that cover most production work.
- [Advanced patterns](../03-Projects/AgenticAI/advanced-patterns.md) — cost-aware routing,
  event-triggered automation, multi-agent debate, self-reflection with auto-eval.
- [Advanced builds](../03-Projects/AdvancedProjects/README.md) — sandboxed research builds and the
  safety posture they share.
- [Multi-agent research system](../03-Projects/AdvancedProjects/multi-agent-research-system.md) —
  orchestrator plus specialists, source-grounded synthesis, and why verification beats more agents.
- [Autonomous coding agents](../03-Projects/AdvancedProjects/autonomous-coding-agents.md) —
  test-driven agent loops, shell sandboxing, permission tiers, diff review, CI governance gates.
- [Browser agent](../03-Projects/AdvancedProjects/browser-agent.md) — DOM versus vision grounding,
  action-space design, and the prompt-injection problem.
- [Folder README](../03-Projects/README.md) — the full decision table and read-order guidance.

---

_Part of [Healthcare Cloud, Data & AI](README.md). Built on synthetic data and public standards. My
own perspectives and independent work, not those of any employer or client._
