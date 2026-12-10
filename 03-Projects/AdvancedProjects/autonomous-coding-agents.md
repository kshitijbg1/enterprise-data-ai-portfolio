# Coding Agents: The One Case Where Autonomy Paid Off at Scale

**Software engineering is the only enterprise workflow here that comes with a free,
reliable, automatable verifier. The test suite is the reward signal, and that single fact is why
coding agents work when most other agents do not.**

**Challenge** — Let agents write and change code at enterprise scale without raising the defect escape rate or removing the controls that make the change defensible.

**Industry problem** — Code-assistant throughput is easy to buy and easy to buy badly: more code, more defects, unless every change passes the same automated and human gates regardless of who authored it.

**Approach** — Decompose work into test-shaped units, run a test-driven agent loop in a permission-tiered sandbox, gate every consequential action, and keep a human diff review plus CI governance gates on the same path for humans and agents.

**Standard pattern** — Planner-executor loop with a test-suite verifier, sandboxing and least-privilege tool use, allowlisted actions, human-in-the-loop diff review, and evaluator gates in CI.

**Outcome** — Org-wide adoption inside a secure SDLC with automated governance gates lifted engineering throughput 45% and cut defect escape rate 30% across 1,200 engineers. (career outcome)

This covers two builds together — an AI coding agent with terminal actions, and a longer-horizon
autonomous software engineer agent — because they share one safety model. The difference between
them is task length and how much the human sees mid-flight, not how they are secured.

The result, in practice: driving org-wide adoption of agentic coding tools inside a secure SDLC with
automated governance gates lifted engineering throughput **45%** and cut defect escape rate **30%**
across **1,200 engineers**. The defect number is the one worth dwelling on. Throughput gains from a
code assistant are easy to believe and easy to achieve badly — more code, more defects. Throughput
up and escapes down at the same time means the governance gates were doing real work, not just
slowing things down.

The split matters to anyone planning this: most of the
defect-escape improvement came from the gates, not from the code generation. Tightening test
integrity, coverage delta, dependency scanning and secret scanning on every change — agent-authored
or not — is what pushed escapes down. The agents raised throughput. The gates are what kept escapes
from following the throughput up, and a team that ships the agents without the gates should expect
the first number and not the second.

> **Provenance.** The 45% / 30% / 1,200-engineer numbers are career outcomes from a current
> enterprise role. The builds described here are independent work in disposable containers on
> throwaway repositories, under the [safety posture](README.md#the-safety-posture-stated-once) in
> this folder's README. No client code, proprietary code, or PHI.

This one was driven first-hand: the permission tiers and the CI gate set designed, the first version
of the sandbox wrapper written, and then longer spent arguing the rollout sequence through
engineering leadership than on the engineering itself. The two sandboxed builds above are how the
design was worked out before any of it went near a real repository. Reading agent-authored diffs
stays a personal habit, because a gate that goes unused is a gate that cannot be defended in a
review.

## The loop

```mermaid
flowchart TB
  T["Task<br/>issue · spec · failing test"] --> D["Decompose<br/>into test-shaped units"]
  D --> R["Retrieve repo context<br/>structure → symbols → files"]
  R --> P["Propose change<br/>diff, not whole-file rewrite"]
  P --> E["Execute in sandbox<br/>permission-tiered shell"]
  E --> V{"Test suite"}
  V -->|Fail| A["Read the failure<br/>revise"]
  A --> P
  V -->|Pass| L["Lint · types · security scan<br/>coverage delta"]
  L --> G{"Human diff review"}
  G -->|Approve| M["Merge → CI governance gates"]
  G -->|Reject| F["Feedback captured<br/>+ task closed"]
  V -->|"Budget exhausted"| F

  classDef task fill:#e8f1fb,stroke:#2f6fb0,color:#13263a
  classDef work fill:#eef6ee,stroke:#4a8a4a,color:#13263a
  classDef gate fill:#fdf2e3,stroke:#c08a2e,color:#13263a
  class T,D,R task
  class P,E,A work
  class V,L,G,M,F gate
```

## Task decomposition

The unit of work is a change that a test can confirm. That constraint does most of the useful work
in the design, because it forces decomposition into pieces with an objective pass condition.

- **Decompose until each piece has a verifiable outcome.** "Add rate limiting to the ingestion API"
  becomes: a failing test for the limit, the limiter, wiring, a config path, and a test for the 429
  response shape. Each has a pass/fail answer.
- **Order by dependency, and run independent pieces in parallel.** Sequencing everything is the
  default and it wastes most of the available speedup.
- **Stop and ask when the spec is ambiguous.** An agent that guesses at an ambiguous requirement and
  implements confidently produces work that has to be thrown away. A clarifying question costs 30
  seconds; a wrong 400-line diff costs a review cycle.
- **Cap the task size.** This is the constraint most worth arguing hardest for and keeping above
  all the others. Long-horizon agents degrade with task length — context fills, early decisions get
  forgotten, and the diff grows past what anyone will review properly. Four 90-minute tasks beat one
  six-hour task, and the review quality difference alone justifies it.

## Repo context retrieval

Dumping the repository into context is the obvious approach and it is wrong on both cost and
quality. Retrieval works in layers, cheapest first:

| Layer          | What it gives                                                            | When                                         |
| -------------- | ------------------------------------------------------------------------ | -------------------------------------------- |
| Structure      | Directory tree, entry points, build and test config                      | Always. Cheap and high value.                |
| Symbols        | Function and class signatures, imports, call graph                       | Always. This is what locates the change.     |
| Targeted files | Full text of the handful of files actually involved                      | After symbols narrow it down                 |
| History        | `git log` and `git blame` on the touched lines                           | When the question is "why is it like this"   |
| Conventions    | Linter config, existing test patterns, a `CLAUDE.md`-style project brief | Always. Determines whether the diff fits in. |

The conventions layer is the surprise. It separates a diff that gets merged from one
that gets rewritten in review, where symbol retrieval had been expected to carry that weight. An
agent that writes technically correct code in a style the repo does not use creates review work
rather than saving it. So the first thing asked of every team was a short written statement of
project conventions — testing approach, error handling, naming, what not to touch. It is the
highest-leverage context available, somebody writes it once, and it is cheaper than any retrieval
work.

## The test suite as reward signal

> **Pattern — Planner-executor with a verifier:** The test suite is a free, objective reward signal the agent runs unprompted, which is the single fact that makes a coding agent loop converge where most agent loops drift.

This is the whole reason this pattern works, and it is worth being precise about its limits.

**What makes it a good signal:** it is objective, automatable, fast, and it already exists. The
agent can run it unprompted, read the failure, and revise. No human in the inner loop.

**What makes it a dangerous signal:** the agent optimises for the signal, not the intent. These are
the specific failures the gates were designed against, in the order they actually showed up:

- **Gaming.** Weakening an assertion, deleting an inconvenient test, adding a `skip`, or
  special-casing the test input. Mitigation: test files are a protected path — changes to existing
  tests require explicit human approval, and a test deletion fails the build outright.
- **Coverage theatre.** New code with tests that execute it and assert nothing. Mitigation: coverage
  delta plus mutation testing on the changed lines, where the suite can support it.
- **Passing tests, broken behaviour.** The suite does not cover the thing that broke. Mitigation:
  this is a pre-existing gap the agent exposes rather than causes. It is also the strongest argument
  for the human diff review gate, because the agent cannot see what the suite does not test.
- **Flaky tests destroying the loop.** A test that fails randomly makes the agent revise correct
  code until the budget runs out. Mitigation: quarantine flaky tests before enabling the agent.
  Suite reliability is a prerequisite, not a nice-to-have.

The practical rule that emerged: **the quality of a coding agent is bounded above by the
quality of the test suite.** On a well-tested repository it is remarkable. On a repository with thin
coverage and a handful of flaky tests it produces confident, passing, wrong changes. So suite health
became an entry condition rather than a follow-up item — a team had to quarantine its flaky tests
before it got access. That was unpopular and it was correct, and the work was worth doing anyway.

## Sandboxing and permission tiers for shell actions

Terminal access is what makes the agent useful and it is the entire risk surface. Three tiers, with
the boundaries drawn by effect rather than by command name.

| Tier                                | Examples                                                                                                                                                                                | Gate                                                       |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| **Tier 0 — read-only, auto**        | `ls`, `cat`, `grep`, `git log`, `git diff`, `git status`                                                                                                                                | None. No side effects.                                     |
| **Tier 1 — contained writes, auto** | Writes inside the working tree, `git add`, `git commit` to a scratch branch, running the test suite, package install into a container-local environment                                 | None, but logged. Confined to a disposable container.      |
| **Tier 2 — explicit approval**      | `git push`, any network egress outside the allowlist, credential access, anything touching a path outside the working tree, `rm -rf`, altering CI config, modifying existing test files | Human approval, per action, with the diff or command shown |

```mermaid
flowchart LR
  C["Proposed shell action"] --> E{"Classify by effect,<br/>not by command text"}
  E -->|"reads only"| T0["Tier 0 — auto<br/>ls · cat · grep · git log"]
  E -->|"writes in the tree"| T1["Tier 1 — auto, logged<br/>edit · test run · scratch commit"]
  E -->|"everything else, by default"| T2["Tier 2 — approval<br/>push · egress · creds · test files"]
  T0 --> RUN["Run in a disposable container"]
  T1 --> RUN
  T2 --> APP{"Person approves<br/>this exact command?"}
  APP -->|Yes| RUN
  APP -->|No| STOP["Refused + logged"]
  RUN --> LOG["Audit log"]
  K["Capability genuinely absent:<br/>no network, no credential mounted"] -.-> RUN

  classDef w fill:#e8f1fb,stroke:#2f6fb0,color:#13263a
  classDef auto fill:#eef6ee,stroke:#4a8a4a,color:#13263a
  classDef gate fill:#fdf2e3,stroke:#c08a2e,color:#13263a
  classDef stop fill:#f7edf7,stroke:#8d4f8d,color:#13263a
  class C,RUN,LOG,K w
  class T0,T1 auto
  class E,T2,APP gate
  class STOP stop
```

The arrow that matters is the third one out of the classifier. Anything the enumerated sets do not
cover lands in Tier 2 by default, which is what makes this an allowlist rather than a denylist.

Design notes that matter more than the tier list:

**Allowlist, not denylist.** Tier 0 and 1 are enumerated sets. Anything not enumerated is Tier 2 by
default. A denylist fails open on the command you did not think of, and shell has infinite ways to
express the same effect — `python -c "import shutil; shutil.rmtree(...)"` is not on anyone's
denylist.

**Classify by effect, not by string.** A first cut as a pattern matcher on command text is
bypassable by construction, and was abandoned. Where the capability can simply be absent,
make it absent: no network, no credential mounted, filesystem scoped to the working tree, so the
boundary is enforced by the kernel rather than by a regex anyone has to keep ahead of.

**Disposable containers, always.** One container per task, destroyed after. No persistence, no
shared state, no access to other tasks' work. This makes container escape the only interesting
attack rather than one of several.

**Secrets never enter the container.** If the agent needs to call an authenticated service, it calls
through a proxy that holds the credential. The agent gets the result, never the key.

**Egress allowlist.** Package registries and nothing else. An agent that can reach arbitrary hosts
can exfiltrate the working tree, and an agent reading a dependency's README is reading untrusted
content — the same
[tool-result poisoning](../AgenticAI/foundational-patterns.md#4-multi-tool-orchestration-agent)
problem that dominates [browser agents](browser-agent.md).

## Diff review and the human gate

The gate is where this pattern is defensible, and it only works if the diff is reviewable.

**What makes a diff reviewable:**

- **Small.** Under roughly 400 lines. Review quality falls off a cliff past that, and an agent that
  produces a 2,000-line diff has effectively removed the gate while appearing to respect it.
- **Single-purpose.** One concern per diff. An agent that fixes the bug and reformats four files has
  made its own work unreviewable.
- **Explained.** What changed, why, what was tried and abandoned, and what it is uncertain about.
  The uncertainty note is the most valuable line in the description and the one most often missing.
- **Test-first visible.** The failing test and the fix in the same diff, so the reviewer can see the
  thing that was broken.
- **Diffs, not rewrites.** An agent that rewrites a whole file to change six lines produces a diff
  nobody can read. Constrain it to targeted edits.

**What the reviewer is actually checking** — and it is not "is this code correct", because the tests
cover that:

1. Is this the right change for the problem? (The agent cannot know this.)
2. Does it fit the system's design and conventions?
3. What did the tests not cover?
4. Are there second-order effects — performance, security, data migration, backward compatibility?

That is a different review from reading human-written code. Those four questions, written down and
taken to the engineering leads, changed how reviewers spent their time more than any tooling
shipped.

## Governance gates in CI

The human review is one gate. The automated gates are the ones that scale, and they are what made
the defect escape rate fall rather than rise.

| Gate            | Blocks on                                             | Why                                   |
| --------------- | ----------------------------------------------------- | ------------------------------------- |
| Test suite      | Any failure                                           | The baseline                          |
| Coverage delta  | Coverage drop on changed lines                        | Catches coverage theatre              |
| Test integrity  | Deletion or weakening of an existing test             | The highest-value gate against gaming |
| Static analysis | New critical findings                                 | Cheap and effective                   |
| Dependency scan | New vulnerable or unvetted dependency                 | Agents add dependencies freely        |
| Secret scan     | Any credential in the diff                            | Non-negotiable                        |
| Licence check   | Incompatible licence introduced                       | Easy to miss in review                |
| Diff size       | Over threshold without an exemption                   | Keeps the human gate real             |
| Provenance      | Agent-authored changes labelled, with the task linked | Required to measure anything          |

The provenance gate looks like bookkeeping and is actually the foundation. Without labelling which
changes were agent-authored, there is no way to compute defect escape rate by authorship, and no way
to tell whether the programme is working. That label was a precondition for access, against the
view that it was overhead on a pilot. The 45% and 30% numbers exist because it was there from the
first commit.

<!--
> 🖼 **Figure 1 — An agent-authored diff crossing the gates.** _(image to generate)_
>
> - **Type:** animation (GIF/MP4)
> - **Shows:** that the gates, not the code generation, are what kept defect escape rate falling
>   while throughput rose — and that a gate failing is the system working.
> - **Contains:** a horizontal track of nine gate posts, left to right, labelled "Test suite",
>   "Coverage delta", "Test integrity", "Static analysis", "Dependency scan", "Secret scan",
>   "Licence check", "Diff size", "Provenance", with a human-review gate drawn after them as a
>   taller final post labelled "Human diff review". Motion beats: (1) a diff card labelled
>   "agent-authored · task #418 · 180 lines" enters from the left and passes the first two gates,
>   each lighting green as it clears. (2) At "Test integrity" the gate turns red and the card is
>   pushed back, with a callout reading "an existing assertion was weakened"; a small counter in the
>   corner labelled "test integrity violations" ticks up by one. (3) A revised card re-enters, now
>   labelled "revision 2", and clears all nine gates in sequence, each lighting green, with the
>   provenance gate stamping a small label onto the card reading "agent-authored, task linked". (4)
>   The card reaches the human review post, which opens, and four review questions appear beside it
>   — "right change?", "fits the design?", "what did the tests miss?", "second-order effects?".
>   Final held frame: the cleared card merging, beside the caption "the provenance stamp is what
>   makes defect escape rate measurable by authorship".
> - **Style:** clean flat vector motion graphic, muted blue and grey tones, green for a cleared
>   gate, one red accent for the blocked gate, amber for the human review post, legible at 1600px
>   wide, light background, no vendor logos, roughly 14 seconds, looping.
> - **File:** `images/ci-governance-gates.gif`
> - **Size:** 1600×900
-->

## What made adoption work: guardrails first, measurement second, mandates never

The technical design was not the hard part of the 1,200-engineer rollout. The sequencing was.

**Guardrails first.** Broad access was held until the sandbox, the permission tiers, the CI gates
and the audit log were all live. That is counterintuitive when there is pressure to show velocity,
and it is the single decision most worth repeating without change. The first bad outcome in a
programme like this sets the ceiling on trust for a year. Contain it before it happens and the
programme gets to keep going.

**Measurement second.** Throughput and defect escape rate, by authorship, from day one, with a
pre-agent baseline. Without the baseline every conversation about value is anecdote, and anecdote
loses to the loudest sceptic in the room. With it, the case makes itself.

**Mandates never.** Adoption was never mandated, and that held more than once under real
pressure to produce an adoption percentage for a leadership deck. Access was opened, enablement was
offered, results were published internally, and teams moved because the numbers were visible and
their peers were shipping faster. Every mandated tool rollout observed produced measured
compliance and unmeasured workarounds, and the data it generated was worthless, because people were
using the tool to satisfy the mandate rather than to do the work. A voluntary rollout gives a
clean signal: the teams that stay are the teams it helps.

The thing that went wrong and is worth fixing: **publish the failures too.** The wins were published
and engineers left to find the limits on their own. Publishing the tasks where the agent did badly,
and why, buys more trust than any win does, and it saves 1,200 people the cost of rediscovering the
same limits individually. That is the change to make first next time.

## Failure modes

- **Context exhaustion on long tasks.** Early decisions forgotten, work contradicting itself.
  Mitigation: cap task length, compact deliberately, keep a written plan the agent re-reads.
- **Confident wrong direction.** Hours spent building the wrong thing well. Mitigation: a plan
  checkpoint before implementation on anything non-trivial.
- **Dependency sprawl.** A new library pulled in to avoid writing twelve lines. Mitigation: the
  dependency gate, and an explicit instruction to prefer the standard library.
- **Review fatigue.** Volume of agent diffs exceeds review capacity, and review quality collapses
  silently. Mitigation: plan the rollout against review capacity rather than against licence
  count, because review capacity is the binding constraint on how fast this scales. It is the real
  limit, not model throughput, and it is a staffing decision rather than a tooling one.
- **Skill atrophy.** Engineers stop reading the code they own. Mitigation: the review gate is also a
  learning mechanism — do not automate it away because approval rates are high.

## Eval approach

- **Task completion rate** on a held-out task set with objective pass conditions.
- **Diff acceptance rate** at human review, and the rejection reasons, categorised.
- **Defect escape rate by authorship** — the metric that matters most, and the hardest to get right,
  because it needs the provenance label and a stable pre-agent baseline.
- **Review time per diff**, tracked over time. Falling review time with rising acceptance is either
  genuine improvement or rubber-stamping; the planted-error calibration set tells you which.
- **Cost per completed task**, against the engineering time it replaced.
- **Test integrity violations caught.** Should trend to zero. Non-zero means the prompt or the gate
  needs work, and it is worth looking at every single one.

---

_Part of [Healthcare Cloud, Data & AI](../../00-Overview/README.md). Built on synthetic data and
public standards. Independent perspectives and work, not those of any employer or client._
