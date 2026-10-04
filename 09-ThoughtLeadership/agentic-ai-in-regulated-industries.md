# Agent Autonomy Should Be Earned Per Action, Not Granted Per System

**The dominant mental model for agentic AI is the trusted employee: give the agent access, let it
work, review the output. In a HIPAA-regulated environment that model is wrong at the level of
architecture, and a lot of today's agent enthusiasm will not survive contact with an audit.**

The alternative is not "no agents." I drove one of the larger constrained-autonomy deployments I
know of — agentic coding tools adopted across **1,200 engineers**, with engineering throughput up
**45%** and defect escape rate down **30%** — inside a secure SDLC with automated governance gates I
helped specify. That worked. It worked specifically because autonomy was granted per action, with a
gate on each consequential one, rather than granted to the agent as a standing trust relationship.

I also sit on the other side of this. I am the person who has to approve agent autonomy onto a
HIPAA-regulated payer and provider platform, and I report the risk posture of what I approved to an
executive committee and a client governance board each quarter. So when I say a design will not
survive an audit, I mean I would have to be the one standing next to it. That is the position this
essay is written from, and it is why it is less permissive than most writing on the subject.

> **Provenance.** These are career outcomes from programs I led in HIPAA-regulated payer and
> provider environments. Nothing here reproduces client systems, proprietary code, or PHI.

## The trusted-agent model and why it fails

The trusted-agent model says: this agent is approved, it has a service identity, it holds the
permissions it needs for its job, it operates, and a human reviews its output. It is the shape of
nearly every agent design that has come to my board.

Every clause in that sentence is a problem in a regulated setting.

**"Permissions it needs for its job"** becomes the union of every permission any plausible task
might need, because nobody wants to field a ticket every time the agent hits a wall. That union is
granted permanently and exercised unpredictably. It is the opposite of least privilege, and it is
granted to a non-deterministic process whose next action is partly determined by text it read five
tool calls ago.

**"It operates"** means a loop whose intermediate steps are chosen at runtime. There is no
pre-approved execution path to review. The thing you approved was a capability, not a behavior.

**"A human reviews its output"** reviews the end state. By the time a human sees the output, the
writes have happened, the records have been read, the external calls have been made. Reviewing the
output of an agent that has already acted is not a control. It is a report.

And underneath all of it: **a standing permission is a standing risk, while a per-action permission
is a bounded one.** That is the whole argument.

```mermaid
flowchart LR
    subgraph T["System-level grant"]
        T1[Agent approved] --> T2[Standing permission set:<br/>union of all plausible needs]
        T2 --> T3[Unbounded loop,<br/>runtime-chosen steps]
        T3 --> T4[Human reviews<br/>the end state]
        T4 --> T5[Audit log:<br/>outcomes]
    end
    subgraph A["Action-level grant"]
        A1[Agent holds<br/>no authority] --> A2[Policy check<br/>per attempted action]
        A2 --> A3[Scoped to the<br/>task instance]
        A3 --> A4[Human decides<br/>before irreversible acts]
        A4 --> A5[Audit log:<br/>actions, attributed]
    end
```

## Action-level permissions

The model I argue for, and the one I require on my own platform, inverts the grant. The agent holds
no standing authority. Each action it attempts is evaluated against a policy at the moment of the
attempt, and the policy is attached to the _action_, not to the agent.

```mermaid
flowchart TD
    A[Agent proposes action] --> B[Policy evaluation<br/>action type · data scope · blast radius]
    B -->|Tier 0: read, non-PHI,<br/>reversible| C[Execute · log]
    B -->|Tier 1: read PHI,<br/>scoped| D[Execute within<br/>catalog grant · log · mask]
    B -->|Tier 2: write to<br/>internal system| E[Execute in sandbox<br/>· diff · automated gate]
    B -->|Tier 3: external effect,<br/>member-affecting, irreversible| F[Halt · human<br/>authorization required]
    C --> G[Attributed audit record:<br/>who, what, why, on whose behalf]
    D --> G
    E --> G
    F --> G
```

What this buys, concretely:

- **Permissions are scoped to the task instance**, not the agent. An agent working a prior auth case
  can read that member's records for the duration of that case. It cannot read the member table.
- **Blast radius is a first-class policy input.** Reversible and irreversible actions are not the
  same risk and should not pass the same check, regardless of which agent requested them.
- **The gate is on the action, so a compromised or confused agent is still bounded.** This matters
  more than any input-side defense, because input-side defenses are probabilistic and permission
  checks are not.
- **The audit record is per action, with attribution.** Not "the agent ran and here is the result."

This is more work than the trusted-agent model and it is less elegant. Engineers have told me so, in
design reviews, with a case I understood. It is also the only version I can defend in front of an
auditor, and I am the one who would have to.

## The risk surface, named honestly

### Tool permissions are the actual attack surface

A model that can only emit text is a bounded risk. A model that can call tools has exactly the risk
profile of those tools. Everything interesting about agent safety happens at the tool boundary, and
most agent frameworks make that boundary easy to widen and hard to inspect.

These are the five questions I ask per tool in a design review, and I ask them per tool rather than
per agent: what is the maximum damage a single call can do, is it reversible, does it touch PHI,
does it have an effect outside the organization, and can its arguments be constrained to a safe set
rather than validated loosely. A tool that takes a free-text query against a production database is
not the same object as a tool that takes a member ID and returns three named fields, even though
both are "a database tool."

### Prompt injection from untrusted content

In healthcare agent workflows, the agent reads content it did not author and nobody vetted: faxed
clinical documentation, provider portal submissions, appeal letters, call transcripts, attachments
on a prior auth request, vendor documents. Any of that can contain instructions.

I want to be blunt about the state of the art here: **prompt injection is not solved, and designing
as though it will be solved is negligent.** Mitigations help — separating instruction channels from
data channels, marking retrieved content as untrusted, constraining output formats, stripping
instruction- like text — and none of them are reliable enough to be a control you would present to a
regulator.

So the design assumption has to be that the agent will at some point attempt a hostile action. The
question is not whether that can be prevented but what happens when it is attempted. Under an
action-level permission model, the answer is that it hits a policy check it cannot pass, because the
check does not consult the agent's reasoning. Under a trusted-agent model, the answer is that it
succeeds, because the agent already had the permission.

That asymmetry is the strongest practical argument for per-action authorization and it is why I
think the architecture question is more important than the alignment question for enterprise
deployment.

### Compounding error over long loops

An agent with 95% per-step reliability over a twenty-step task is not 95% reliable. Errors compound,
and worse, they compound _silently_, because each step takes the previous step's output as given. By
step twelve the agent is reasoning confidently about a premise that was wrong at step four.

Design consequences: prefer short loops with checkpoints to long autonomous runs; validate against
ground truth at step boundaries rather than against the agent's own prior output; cap loop depth and
treat the cap as a safety parameter rather than a cost parameter; make the agent re-read state from
the system of record instead of trusting its own context. And instrument step count — a task that
usually takes four steps and is now taking nineteen is not being thorough, it is lost.

### Audit and attribution

Here is where most agent designs I have personally reviewed would fail an audit outright, and it has
nothing to do with AI safety in the abstract.

A HIPAA audit asks who accessed this record, when, and for what purpose. If the answer is a service
principal named `agent-prod`, that is not an answer. You need, per action: the agent identity, the
model and version, the prompt and tool-call provenance, the human or business process on whose
behalf the action was taken, the authorization that permitted it, the data actually returned, and
the decision it fed. Reconstructible after the fact, from logs, without the agent's cooperation.

This is a structured logging and identity-propagation problem. It is unglamorous, it is most of the
engineering work in a compliant agent platform, and it is almost always discovered late — after the
demo has been approved and the timeline has been set. I now ask for the audit record schema at the
first design review, before the architecture, because asking for it later has repeatedly meant
rebuilding the tool layer.

### Who is accountable for the decision

The question I have never heard answered well: when an agent's action affects a member, who is
accountable?

Not responsible in a diffuse organizational sense. Accountable — the named person whose judgment the
decision rests on. The vendor is not accountable. The model is not an agent in the legal sense. The
platform team that operated it did not make the clinical determination. The business owner who
commissioned the use case did not see this case.

The condition I apply is that for any member-affecting determination, a licensed human must be the
accountable party and must have had the real opportunity to decide — which means the architecture
has to leave a decision point for them, not a review of a completed action. If a design cannot name
the accountable human for a class of agent action, I do not approve the agent to take it. That is a
hard constraint and it rules out most of what is currently being marketed as autonomous healthcare
agents.

## The evidence that constrained autonomy scales

The agentic coding deployment is the most informative experience I have on this, because it is a
genuine large-scale agentic rollout where I drove the adoption and can say what made it work rather
than guess.

**1,200 engineers enabled. Throughput up 45%. Defect escape rate down 30%.** Note the second number
alongside the first. The usual fear about agentic coding is that velocity comes at the cost of
quality. It did not, and the reason is the gates rather than the agents.

The structure:

- Agents operate freely in the cheap, reversible, bounded space — reading the repository, writing
  code, running tests locally, drafting changes. No approval required, because the blast radius is a
  branch.
- Everything consequential passes an automated gate that does not care that an agent produced it:
  tests, static analysis, dependency and license policy, secret scanning, security review triggers,
  and human code review on the paths that require it.
- The gates are the same for humans and agents. This was the call I am most glad I made. A separate,
  stricter path for agent-authored code was proposed and it would have been routed around inside a
  month; a single path meant the governance applied uniformly and nobody had to classify the author.
- Irreversible actions — production deploys, schema migrations, credential changes — stayed behind
  human authorization regardless of origin.

The general lesson: **the thing that scaled was not agent capability, it was the quality of the
gates.** The organization's ability to absorb agent output was a function of how much it could
verify cheaply and automatically. Where verification was cheap, autonomy was safe and productive.
Where verification was expensive or impossible, autonomy was a liability no matter how good the
model was.

That gives a usable heuristic for any agentic use case in a regulated setting: **autonomy should be
proportional to the cheapness of verification.** Code has unusually cheap verification — tests,
types, linters, reproducible builds. A clinical determination does not. This is why agentic coding
scaled to 1,200 engineers in a year while autonomous clinical decisioning should not scale at all
yet, and it is a statement about verifiability rather than about risk appetite.

## What will not survive the audit

I would rather say this plainly than hedge it.

Much of what is currently demonstrated as agentic AI in healthcare is built on the trusted-agent
model, with broad standing permissions, unbounded loops, no per-action authorization, and audit logs
that record outcomes rather than actions. Those systems demo beautifully. They will not pass a
serious HIPAA audit, they will not survive a security incident review, and they will not withstand
the first regulatory inquiry into an adverse member outcome — because none of them can reconstruct
who authorized what and on whose behalf.

The honest counter-argument, which has been made to me directly and well, is that I am over-indexing
on worst cases, that per-action authorization adds latency and engineering cost that will make the
whole approach uncompetitive, and that organizations moving faster with looser controls will simply
win. I take the competitive point seriously; I do not think it holds. The cost of per-action policy
evaluation is small and falling. The cost of retrofitting it into a running production agent
platform, after an incident, with a regulator reading your logs, is not — and I would be the one
paying it.

So: build agents. Give them real autonomy in the space where verification is cheap and actions are
reversible. Gate every consequential action on a policy that does not consult the agent's reasoning.
Log per action with full attribution. Keep a named accountable human in front of every
member-affecting determination.

That is less exciting than what is being sold. It is also the version that is still running in three
years.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. My own perspectives and independent work, not those of any employer or client._
