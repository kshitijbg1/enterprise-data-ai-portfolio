# Four Builds Where the Agent Takes Real Actions

**These are sandboxed research builds on synthetic and public data. Each one exists to answer the
same question from a different angle: what has to be true before you let a model act rather than
answer?**

The [foundational](../AgenticAI/foundational-patterns.md) and
[advanced](../AgenticAI/advanced-patterns.md) patterns are about producing good output. These four
are about taking actions — running a shell command, submitting a form, writing a file, calling an
external service. The moment an agent can act, the interesting engineering stops being prompt design
and starts being blast radius.

Only one of the four has a strong enterprise track record, and it is the coding one, for a specific
reason: software engineering has a cheap, reliable, automatable verifier. The test suite tells you
whether the agent succeeded, every time, for free. Almost no other enterprise workflow has that, and
building the verifier is usually harder than building the agent.

The result, in practice: driving org-wide adoption of agentic coding tools inside a secure SDLC with
automated governance gates lifted engineering throughput **45%** and cut defect escape rate **30%**
across **1,200 engineers**.

> **Provenance.** The 45% / 30% / 1,200-engineer numbers are career outcomes from my current role.
> Everything in this folder is independent work: research builds in sandboxed environments on
> synthetic data and public sources, with no client systems, proprietary code, or PHI. None of it
> has production write access to anything.

These four are mine end to end. I designed them, wrote the code, and ran them in disposable
containers, and nobody asked me to. I did it because I sign off on agentic designs for a 40-person
organisation across three payer and provider estates, and "what has to be true before you let a
model act" is not a question I wanted to answer from a vendor deck. The seven controls below are the
list I apply at work, written down and then applied to my own builds.

## What is here

| Build                                                         | What it explores                                                                              | The hard part                                     |
| ------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| [Multi-agent research system](multi-agent-research-system.md) | Orchestrator plus specialist researchers, source-grounded synthesis, disagreement handling    | Verification. Not fan-out — verification.         |
| [Autonomous coding agents](autonomous-coding-agents.md)       | Test-driven agent loops, shell sandboxing, permission tiers, diff review, CI governance gates | Making the test suite a trustworthy reward signal |
| [Browser agent](browser-agent.md)                             | DOM vs vision grounding, action-space design, navigation recovery                             | Prompt injection from untrusted page content      |

The coding write-up covers two of the four builds — the terminal-action coding agent and the
autonomous software engineer agent — because they share one safety model and separating them would
mean writing it twice.

## The safety posture, stated once

Every build in this folder runs under the same seven constraints. I wrote this list for work, for
agents with action capability in a regulated estate, and then held my own builds to it. It is not
aspirational. It is the reason these builds exist at all.

| Control                                         | What it means concretely                                                                                                                                                                                              |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Least-privilege credentials**                 | Dedicated service identity per build, scoped to the minimum resource set, read-only unless an action genuinely requires write. No shared or personal credentials. No long-lived keys where a short-lived token works. |
| **Allowlisted actions**                         | The agent can take only actions on an explicit allowlist. Not "blocked actions" — an allowlist. A denylist fails open on anything you did not think of, and you will not think of everything.                         |
| **No production write access without approval** | Writes to anything real go through a human gate. The agent proposes; a person commits. A read-only agent and a write-capable agent are different risk classes and deserve different reviews.                          |
| **Full action audit log**                       | Every action, its arguments, its result, and the reasoning that led to it, in an append-only log the agent cannot edit. Without the decision trace, a wrong outcome is unexplainable.                                 |
| **Spend caps**                                  | Hard per-task, per-day and per-build ceilings, enforced outside the agent's own code. The agent cannot raise its own cap. This is what turns a runaway loop into an alert instead of an invoice.                      |
| **Kill switch**                                 | A single control that stops all runs immediately, revokes the credential, and drains the queue. Tested, not assumed. An untested kill switch is a diagram.                                                            |
| **Isolation**                                   | Container or VM, no network except an allowlisted egress set, no mounted host filesystem beyond the working tree, no access to other projects' secrets.                                                               |

Drawn as a path, so it is clear which control stops what:

```mermaid
flowchart LR
  subgraph BOX["Isolation: disposable container · no host filesystem · no secrets mounted"]
    AG["Agent<br/>least-privilege identity"]
  end
  T["Task"] --> AG
  AG --> AL{"Action on the<br/>allowlist?"}
  AL -->|No| DEN["Refused + logged"]
  AL -->|Yes| EG{"Egress host<br/>allowlisted?"}
  EG -->|No| DEN
  EG -->|Yes| W{"Writes to<br/>anything real?"}
  W -->|Yes| HG["Human gate:<br/>agent proposes, a person commits"]
  W -->|No| EX["Execute"]
  HG --> EX
  EX --> AUD["Append-only audit log:<br/>action · args · result · reasoning"]
  SP["Spend cap and kill switch<br/>enforced outside the agent's code"] -.-> AG

  classDef w fill:#e8f1fb,stroke:#2f6fb0,color:#13263a
  classDef chk fill:#fdf2e3,stroke:#c08a2e,color:#13263a
  classDef stop fill:#f7edf7,stroke:#8d4f8d,color:#13263a
  classDef ok fill:#eef6ee,stroke:#4a8a4a,color:#13263a
  class T,AG,SP w
  class AL,EG,W,HG chk
  class DEN stop
  class EX,AUD ok
```

Note that the agent cannot raise its own cap and cannot reach its own kill switch. Both sit outside
the box, which is the only arrangement I find defensible.

Two things about this list that I would argue for in a design review:

**The allowlist is the load-bearing control.** Everything else limits damage after a mistake. The
allowlist limits what mistakes are possible. When a team tells me they have "guardrails" and it
turns out to be a denylist plus prompt instructions, they have neither.

**Read-only and write-capable are different products.** Not different configurations of one product
— different products, with different reviews, different approvals and different audit expectations.
Conflating them is how an agent built for research ends up submitting a form.

> 🖼 **Figure 1 — Blast radius, control by control.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** that each of the seven controls shrinks a different radius, and which one is doing
>   the load-bearing work.
> - **Contains:** concentric rings around a small centre labelled "the agent". Working outward, each
>   ring is a labelled band: "Allowlisted actions — limits what mistakes are possible", "Isolation —
>   container, no host filesystem, no other projects' secrets", "Least-privilege credentials — a
>   dedicated identity, read-only by default", "Egress allowlist — package registries and nothing
>   else", "Human gate — no production write without an approval", "Spend caps — enforced outside
>   the agent's code", "Kill switch — stops every run, revokes the credential, drains the queue".
>   The innermost ring, the allowlist, is drawn heaviest and carries a side note "this is the one
>   that limits what is possible; the rest limit damage after a mistake". Outside the rings, three
>   small arrows labelled "runaway loop", "prompt injection" and "wrong command" strike inward and
>   each stops at a named ring, with a one-word outcome beside it — "alert", "nothing", "logged". A
>   short legend distinguishes the two ring types: solid outline for "limits what is possible",
>   dashed for "limits damage afterwards".
> - **Style:** clean conceptual diagram, flat vector, muted blue and grey tones with one amber
>   accent on the allowlist ring, legible at 1600px wide, light background, no vendor logos.
> - **File:** `images/agent-blast-radius.png`
> - **Size:** 1600×1000

## What synthetic and sandboxed actually means here

- Healthcare examples use Synthea-generated members and public standards: HL7 FHIR R4, Da Vinci
  implementation guides, X12 transaction structures, CMS published rules, public code sets.
- The research build uses public filings and public market data. It is a learning build and it is
  **not investment advice**.
- The coding builds operate on throwaway repositories in disposable containers.
- The browser build is read-only against public pages, with form submission deliberately out of
  scope, because that is a different risk class.
- No build holds a credential to anything a real person depends on.

## What I learned that generalises

**The verifier is the architecture.** Every build in this folder is really a question about what
checks the output. Where the verifier is cheap and reliable — a test suite — agents work and the
economics are good. Where it is expensive or subjective — a research claim, a clinical judgment —
the agent is a drafting tool with a human gate, and the honest design reflects that rather than
hiding it behind autonomy.

**Guardrails first, measurement second, mandates never.** I set that sequence for the agentic coding
rollout across 1,200 engineers, and I was the one who refused to mandate the tooling when there was
pressure to show adoption numbers. Ship the sandbox and the governance gates before the capability,
so the first bad outcome is contained. Then measure throughput and defect escape so the case is
evidence rather than enthusiasm. Then let teams adopt it because it demonstrably works. Every
mandated rollout I have watched produced compliance theatre and no throughput.

**Autonomy is a cost, not a feature.** Each increment of autonomy buys some convenience and costs
some predictability, auditability and debuggability. In a regulated environment the second column is
expensive. Spend autonomy where it returns something, and be stingy everywhere else.

---

_Part of [Healthcare Cloud, Data & AI](../../00-Overview/README.md). Built on synthetic data and
public standards. My own perspectives and independent work, not those of any employer or client._
