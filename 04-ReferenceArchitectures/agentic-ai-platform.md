# The Agentic AI Platform: Control Plane First, Agents Second

**An agent is a program that decides what to do next and then does it with your credentials. The
architecture question is not how to make it capable. It is what it is allowed to do, who approved
that, and how you prove it afterwards.**

**Challenge** — An agent acts with delegated credentials, so its worst failure is not a wrong answer but a wrong action taken dozens of times before anyone notices.

**Industry problem** — Enterprises adopt agents faster than they can govern them, leaving agents holding broad service credentials, no spend ceiling, and an audit trail made of application logs.

**Approach** — Build the control plane that decides and records what an agent may do before approving a single agent, so authority lives outside the runtime and never in a prompt.

**Standard pattern** — Control-plane/data-plane split: authority, permissioning and audit sit in the control plane while a sandboxed runtime holds no credentials of its own.

**Outcome** — 25+ GenAI capabilities shipped under one approval path with approval time cut from 12 weeks to 3 (career outcome).

The jump from RAG to agents is larger than it looks. A RAG system reads and answers; the worst
outcome is a wrong answer. An agent calls tools, writes to systems and takes multi-step actions; the
worst outcome is a wrong action taken forty times before anyone notices. Every property you care
about — least privilege, auditability, spend control, reversibility — has to be a property of the
platform, because it cannot be a property of a prompt.

That is why the control plane comes before the first agent. The control plane decides what an
agent may do and records what it did. The data plane is where execution happens, with no authority
of its own. Teams that build agents first and add governance later end up with agents holding broad
service credentials, no spend ceiling, and an audit trail made of application logs. That architecture
has come up in review more than once, and the remediation is always a rebuild of the authorization path.

The result, in practice: **25+ GenAI capabilities** in production under one approval path, with
approval time down from **12 weeks to 3**. Enterprise assistants at **6,000 active users** and **35K
conversations per month**, **25% ticket deflection**, **98% quality SLA**, on Kubernetes with
Terraform-managed infrastructure and ModelOps/LLMOps pipelines. Agentic coding adoption inside a
secure SDLC with automated governance gates lifted engineering throughput **45%** and cut defect
escape rate **30%** across **1,200 engineers**. AI platform run-rate cost down **40%**.

> **Provenance.** These are career outcomes. Everything runnable in this repository is an
> independent reference implementation on synthetic data and public standards, with no client
> systems, proprietary code, or PHI.

Designing this control plane was the easy half; selling it was the harder one. The call was to
build the authorization path, the tool registry and the audit log before approving a single agent,
at a point when every stakeholder wanted a demo. Ownership of the AI investment portfolio and its
approval path made that the decision to make and the delay to defend. The org-wide adoption of
agentic coding inside a secure SDLC, which reached **1,200 engineers**, was also driven from this
role — the gates in that section are the reason the security organisation let it happen. Two of the
decisions below were reversed: autonomous agents approved here were later rewritten as state machines.

<!--
> 🖼 **Figure 1 — Control plane and data plane.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** the one decision the whole platform rests on — that authority lives in the control
>   plane and execution lives in the data plane, so a compromised runtime has nothing to steal.
> - **Contains:** two stacked zones, one hard boundary between them, exactly one crossing point.
>   **Upper zone, "CONTROL PLANE — decides and records. No agent code runs here":** eight boxes —
>   _Agent registry_ (identity, owner, risk tier, approved tools, approval record, version), _Tool
>   registry_ (contract, side-effect class, data classification, reversibility, rate limits), _Tool
>   permission service_, _Policy engine_, _Approval workflow service_, _Budget service_, _Audit log_
>   (append-only, outside the agent's reach), _Eval and release gates_. **Lower zone, "DATA PLANE —
>   executes. Holds no authority of its own":** _Orchestrator_, _Agent runtime_ (sandboxed, no
>   ambient credentials, time and resource bounded), _Memory and state_ as four small stores —
>   working / task state / episodic / semantic with a _no PHI_ badge on semantic — and _Trace
>   emitter_. **The crossing point:** a prominent gate straddling the boundary, labelled _Tool
>   execution proxy — the only path to any tool; mints short-lived scoped credentials_, with every
>   control-plane service arrowing into it and the runtime arrowing up into it. **Below:** tool
>   chips banded by side-effect class — read, write, external effect, irreversible (padlock,
>   _approval always required_), code (_PR only, no push to main_). Two annotations: a crossed-out
>   direct arrow from runtime to tool, _no direct path exists_; and on the runtime, _a compromised
>   runtime holds no credential_.
> - **Style:** clean enterprise security architecture poster, flat vector, muted blue for the
>   control plane and muted grey for the data plane with a strong single accent on the proxy gate
>   and the boundary line, side-effect classes in four distinguishable tints, legible at 1600px
>   wide, light background, no vendor logos.
> - **File:** `images/agent-control-plane-split.png`
> - **Size:** 1600×1000
-->

---

## C4 Level 1 — system context

```mermaid
graph TB
    subgraph Users
        STAFF["Business and clinical staff<br/>assistants and workflows"]
        REVIEW["Approvers<br/>clinical, operational, financial"]
        ENGR["Engineers<br/>agentic coding in the SDLC"]
        OWNER["Agent owner<br/>accountable for behaviour"]
        PLATOPS["Platform operations"]
    end

    AGENT["Agentic AI platform<br/>control plane + data plane"]

    subgraph Systems["Systems agents act on"]
        LAKE["Governed lakehouse"]
        RAGP["RAG / GraphRAG platform"]
        OPSYS["Operational systems<br/>UM, care management,<br/>member services, ticketing"]
        EXT["External APIs<br/>clearinghouse, directories"]
        REPO["Code repositories and CI"]
    end

    RAI["Responsible AI governance<br/>see ../01-ResponsibleAI/"]
    FIN["FinOps<br/>budgets and unit economics"]
    SEC["Security and audit"]

    STAFF --> AGENT
    ENGR --> AGENT
    AGENT --> REVIEW
    OWNER --> AGENT
    PLATOPS --> AGENT
    AGENT --> LAKE
    AGENT --> RAGP
    AGENT --> OPSYS
    AGENT --> EXT
    AGENT --> REPO
    RAI -.->|"registration, risk tier,<br/>approval, monitoring"| AGENT
    AGENT -.->|"audit evidence"| SEC
    AGENT -.->|"spend and unit cost"| FIN
```

---

## Control plane and data plane

This split is the architecture, and it was the first decision. Separating the control plane from the
data plane and putting every tool behind a registry means the runtime never holds a credential.
Everything else in this document follows from that one call.

> **Pattern — control-plane/data-plane split:** Authority to decide and to record lives in the
> control plane; the data plane executes under short-lived, scoped credentials it never holds at rest.

```mermaid
graph TB
    subgraph CP["CONTROL PLANE - decides and records. No agent code runs here."]
        REG["Agent registry<br/>identity, owner, risk tier,<br/>approved tools, approval record,<br/>version and status"]
        TREG["Tool registry<br/>tool contract, side-effect class,<br/>data classification, rate limits,<br/>reversibility"]
        PERM["Tool permission service<br/>which agent, acting for which user,<br/>may call which tool, with what scope"]
        POL["Policy engine<br/>guardrails as code,<br/>pre-call and post-call evaluation"]
        APPR["Approval workflow service<br/>human authorization for<br/>consequential actions"]
        BUD["Budget service<br/>token and spend ceilings<br/>per agent, user, tenant, task"]
        AUD["Audit log<br/>append-only, immutable:<br/>every decision, call, approval,<br/>denial, output"]
        EVALC["Eval and release gates<br/>offline suites, canary policy,<br/>promotion control"]
    end

    subgraph DP["DATA PLANE - executes. Holds no authority of its own."]
        ORCH["Orchestrator<br/>plans, selects tools,<br/>sequences steps, handles failure"]
        RT["Agent runtime<br/>sandboxed worker,<br/>no ambient credentials,<br/>resource and time bounded"]
        TOOLX["Tool execution proxy<br/>the only path to any tool;<br/>mints short-lived scoped creds"]
        MEM["Memory and state<br/>working, episodic, task state"]
        TRACE["Trace emitter"]
    end

    subgraph TOOLS["Tools - behind the proxy, never direct"]
        T1["Read: governed SQL<br/>over gold tables"]
        T2["Read: RAG retrieval<br/>permission-aware"]
        T3["Write: create UM note"]
        T4["Write: update auth status"]
        T5["Act: send member<br/>communication"]
        T6["Act: open ticket"]
        T7["Code: repo read, branch,<br/>PR - no direct push to main"]
    end

    REG --> ORCH
    TREG --> PERM
    PERM --> TOOLX
    POL --> TOOLX
    BUD --> TOOLX
    APPR --> TOOLX
    ORCH --> RT
    RT --> TOOLX
    TOOLX --> TOOLS
    RT --> MEM
    RT --> TRACE
    TRACE --> AUD
    TOOLX --> AUD
    APPR --> AUD
    EVALC --> REG
```

**Why the separation is load-bearing rather than tidy.**

_The runtime holds no credentials._ The runtime is designed so it cannot reach any system directly.
Every tool call goes through the execution proxy, which checks the permission service and the policy
engine, then mints a short-lived credential scoped to that specific call. A compromised runtime —
through prompt injection, a malicious tool response, or a bug — has nothing to steal. This is the
single control that got the platform through the security organisation to a yes.

_Authorization is not in the prompt._ Guardrails live in the control plane as code because a
system prompt saying "do not modify production data" is a suggestion and a permission service with
no grant for the write tool is a fact. Any guardrail that lives only in prompt text will eventually
be talked around, and in an agent loop the model talks to itself thousands of times a day.

_The audit log is written by the control plane, not the agent._ Agent-written audit trails are not
acceptable, because an agent that writes its own can omit entries. The proxy records every call,
allowed or denied, with the identity, the arguments, the policy decision and the result. The log is
append-only and outside the agent's reach.

_Agents are stateless and replaceable._ All durable state is kept in the memory and state stores so a
runtime can be killed mid-task and the task resumed. That is what makes runaway loops safe to stop,
and it turned out to be the largest cost lever in the platform as well.

---

## Tool registry and tool permissioning

A tool is an API an agent may call. The registry is where a tool becomes governable, and these are
the fields required before a tool is approved onto the platform. Each one exists because its
absence caused a problem somewhere.

| Registry field                     | Why it exists                                                                                                                             |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Tool contract**                  | Typed input and output schema. The proxy validates arguments before execution, so a malformed or injected argument fails at the boundary. |
| **Side-effect class**              | `read` / `write` / `external-effect` / `irreversible`. Drives the approval requirement and the risk tier.                                 |
| **Data classification**            | `public` / `internal` / `pii` / `phi`. A PHI tool is only grantable to an agent whose registration covers PHI.                            |
| **Reversibility**                  | Can the effect be undone, and how. An irreversible tool always requires approval.                                                         |
| **Rate limit and concurrency cap** | Per agent and per user. Bounds a loop that has gone wrong.                                                                                |
| **Cost per call**                  | Where the call has a real cost. Feeds the budget service.                                                                                 |
| **Idempotency key support**        | Whether a retry is safe. Agents retry; a non-idempotent write tool without this is a duplicate-record generator.                          |
| **Owner**                          | The team accountable for the tool, separate from the agents that use it.                                                                  |
| **Eval fixtures**                  | Known inputs and expected outputs, so tool behaviour changes are caught in CI.                                                            |

### Least privilege, in practice

```mermaid
flowchart TD
    CALL["Agent requests a tool call"] --> V1{"Tool registered<br/>and active?"}
    V1 -->|no| D1["Deny: unregistered tool"]
    V1 --> V2{"Agent's registration<br/>grants this tool?"}
    V2 -->|no| D2["Deny: not in approved tool set"]
    V2 --> V3{"Arguments valid<br/>against the contract?"}
    V3 -->|no| D3["Deny: contract violation"]
    V3 --> V4{"Acting user permitted<br/>this data and action?"}
    V4 -->|no| D4["Deny: user lacks permission.<br/>Agent cannot exceed<br/>its principal."]
    V4 --> V5{"Policy engine:<br/>pre-call guardrails pass?"}
    V5 -->|no| D5["Deny: policy violation"]
    V5 --> V6{"Budget remaining<br/>for agent, user, task?"}
    V6 -->|no| D6["Deny: budget exhausted"]
    V6 --> V7{"Side-effect class<br/>requires approval?"}
    V7 -->|yes| APPR["Suspend task,<br/>raise approval request"]
    V7 -->|no| EXEC["Mint scoped short-lived credential<br/>execute the call"]
    APPR -->|approved| EXEC
    APPR -->|rejected / timeout| D7["Deny: not approved"]
    EXEC --> POST{"Post-call guardrails:<br/>PHI scope, output size,<br/>injection in tool response"}
    POST -->|fail| D8["Discard result,<br/>flag the task"]
    POST --> RET["Return result to runtime"]
    D1 --> LOG["Audit log - every decision,<br/>allow and deny alike"]
    D2 --> LOG
    D3 --> LOG
    D4 --> LOG
    D5 --> LOG
    D6 --> LOG
    D7 --> LOG
    D8 --> LOG
    RET --> LOG
```

> **Pattern — least-privilege / zero-standing-access:** The agent gets its own identity and
> version-scoped grants, intersected with the acting user's rights, and every call is authorized
> through the proxy — no standing credential, no capability it was not explicitly approved for.

Four rules are written into the platform and enforced without exception.

**An agent never exceeds the permissions of the user it acts for.** The agent has its own
identity and its own tool grants, and the effective permission is the intersection of the agent's
grants and the acting user's rights. An agent with broad grants acting for a user with narrow rights
gets the narrow set. Without this an agent becomes a privilege escalation path — the most common
serious flaw in agent designs brought to review here, and designs have been sent back for it more
than once.

**Tool grants are per agent version, not per agent name.** This one came from an audit question that
had no good answer at the time. A new agent version with a new tool now requires a new approval;
otherwise "the agent" accumulates capability silently across releases and the approval record on
file describes something that no longer exists.

```mermaid
stateDiagram-v2
    [*] --> Registered: owner named, purpose stated, risk tier set
    Registered --> Approved_v1: tool set reviewed, evals pass, approval recorded
    Approved_v1 --> Canary_v1: restricted cohort, lower limits, higher sampling
    Canary_v1 --> Live_v1: metrics hold
    Canary_v1 --> Approved_v1: rolled back on one switch
    Live_v1 --> Patch_v1: prompt or bug fix, same tool set
    Patch_v1 --> Live_v1: evals re-run, grants unchanged
    Live_v1 --> Intake_v2: new tool, higher risk tier, or different model
    Intake_v2 --> Approved_v2: re-reviewed, new grants bound to v2
    Approved_v2 --> Live_v2: v1 grants revoked on promotion
    Live_v1 --> Suspended: budget breach, safety finding, owner vacated
    Suspended --> Live_v1: remediated and re-approved
    Suspended --> Retired: not remediated
    Live_v2 --> [*]
```

The edge that does the work is `Live_v1 --> Intake_v2`. A material change cannot ship as a patch,
and promoting v2 revokes v1's grants rather than leaving them live alongside. Without that second
half you accumulate approved capability that nobody is using and nobody has reviewed recently.

**Deny decisions are logged as loudly as allows.** This was a specific requirement, because most
platforms log only successes and lose the signal entirely. A spike in denials is the earliest
indication that an agent is behaving unexpectedly, that a prompt injection is being attempted, or
that a legitimate workflow is misconfigured.

**Post-call inspection of tool responses matters as much as pre-call validation.** A tool that
returns text — a retrieved document, a ticket description, an email body — is an injection vector.
Content coming back from a tool is treated as data, never instructions, and screened before it
reaches the model's context.

---

## Policy and guardrail layer

Guardrails are implemented as code in the control plane, evaluated by the proxy, versioned and tested
like any other control. Agent authors lose flexibility, and that trade is accepted deliberately: a
guardrail in agent code varies per agent, and twelve variants of a PHI scope check is twelve chances
to get it wrong.

| Guardrail type              | When it runs            | Example in a healthcare agent                                                                        |
| --------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------- |
| **Input screening**         | Before the agent starts | PHI in an unexpected field; prompt injection patterns; off-scope request                             |
| **Scope constraint**        | Pre-call, every call    | A UM agent may only read records for the member in the task context                                  |
| **Data classification**     | Pre-call                | An agent not registered for PHI cannot call a PHI-classified tool, regardless of prompt              |
| **Action ceiling**          | Pre-call, cumulative    | No more than N writes per task; no more than M member communications per hour                        |
| **Loop detection**          | Continuous              | Same tool with the same arguments repeated; no measurable progress over K steps; depth limit reached |
| **Tool response screening** | Post-call               | Instruction-like content in retrieved text is neutralized before it enters context                   |
| **Output screening**        | Before returning        | PHI leakage to an unauthorized recipient; clinical-advice boundary; unsupported claims               |
| **Irreversibility block**   | Pre-call                | Any `irreversible` tool requires an approval record, with no override path in the agent              |

Loop detection deserves more attention than it usually gets, and that lesson came from a bill. The
failure mode that costs real money is not a dramatic wrong action — it is an agent quietly retrying
a failing step overnight. Progress checks, step ceilings and an absolute wall-clock bound per task
went in the week after. They are cheap, and they are what keep a bad night from becoming an invoice.

---

## Approval workflow service

Approval is a platform service rather than something each agent implements. The first two agents had
built their own flows, they produced different evidence, and one of them had no timeout at all.
Centralising it was a straightforward call once that was clear.

```mermaid
sequenceDiagram
    participant A as Agent runtime
    participant P as Tool execution proxy
    participant AW as Approval service
    participant H as Human approver
    participant T as Target system
    participant L as Audit log

    A->>P: call update_authorization_status<br/>side-effect: write, irreversible
    P->>P: permissions ok, policy ok, budget ok
    P->>AW: approval required for this class
    AW->>AW: route by action type, risk tier,<br/>dollar or clinical impact
    AW->>H: request: proposed action,<br/>full reasoning trace, citations,<br/>evidence, what changes, how to undo
    AW->>A: task suspended, state persisted
    Note over A: Runtime may be reclaimed.<br/>Task resumes from state.
    H->>AW: approve / reject / modify
    AW->>L: record approver, decision,<br/>timestamp, rationale
    alt approved
        AW->>P: approval token, single use,<br/>bound to these exact arguments
        P->>T: execute with scoped credential
        T-->>P: result
        P->>L: record execution
        P-->>A: resume with result
    else rejected
        AW->>P: rejected
        P->>L: record rejection and reason
        P-->>A: resume with denial<br/>agent must adapt or stop
    else timeout
        AW->>L: record expiry
        P-->>A: denied, task escalated to owner
    end
```

Five design points that came out of real use, each one changed after watching approvers work:

**The approval token is bound to the exact arguments.** Approve "update authorization 12345 to
approved" and the token authorizes that call only. The first version issued a time-bounded
permission, which is a general grant the agent can reuse — precisely the hole an injection attack
would look for. It was replaced with single-use argument binding.

**The approver sees the reasoning, not just the action.** A proposed action without the evidence and
the chain that led to it forces the approver to either rubber-stamp or redo the work. Both are
failures. The request shows the retrieved evidence, the citations and the step sequence.

**Modify is a first-class option, and the first release shipped without it.** That version was
binary. Approvers frequently want the action with a change, so they rejected and redid the work
manually, which lost both the efficiency and the signal. Adding modify recovered both: a
modification is logged as an override, which is the highest-quality eval data the platform produces.

**Timeouts are explicit and escalate.** An approval request that sits for two days and silently
expires is an operational failure. Timeout is a configured property per action class, and expiry
escalates to the agent owner.

**Approval is batched where it is safe.** Reviewing one item at a time does not scale to high-volume
workflows — a lesson from shipping one-at-a-time review into a prior auth workflow and moving the
bottleneck rather than removing it. For same-class, low-variance actions the service now presents a
batch with the ones needing attention surfaced, and records an individual approval record per item
regardless of how it was presented. Prior auth turnaround going from **5 days to 24 hours** across
**400K annual requests** depended on that change.

---

## Memory and state

Memory is split into four stores with different retention, different access control and different PHI
exposure. Collapsing them into one store is how PHI ends up in a long-lived memory nobody has a
retention policy for — a conversation with a compliance officer worth avoiding twice.

| Store                         | Contents                                                           | Lifetime                                               | Controls                                                                                             |
| ----------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| **Working memory**            | Current step context, intermediate results, tool outputs in flight | The task, then discarded                               | In-memory or short-TTL cache; never a durable PHI store                                              |
| **Task state**                | Checkpointed plan, step results, pending approvals, retry counters | Until task completion plus a defined retention         | Durable, encrypted, scoped to the task; this is what makes a task resumable across runtime restarts  |
| **Episodic memory**           | Past interactions for this user or this case                       | Policy-bound, typically short for PHI-bearing contexts | PHI-classified, scoped to the member and user; subject to the same retention rules as any PHI store  |
| **Semantic / learned memory** | Durable facts and preferences the agent may reuse                  | Long-lived                                             | **No PHI.** Writes are screened and classified. A member-specific fact goes to episodic, never here. |

The separation that matters most is semantic memory excluding PHI, and the screening on writes is a
hard gate rather than a convention. An agent that learns "this member has condition X" into a
durable shared memory has created an unmanaged PHI store with no consent basis and no retention
policy. A convention would have been talked around inside a quarter.

Task state being durable and checkpointed is what allows aggressive runtime termination. If a task
is suspended waiting for an approval, the worker is reclaimed and the task resumes later on a
different worker. That is both a cost lever and a safety lever.

---

## The orchestrator

```mermaid
flowchart TD
    IN["Task received<br/>user, intent, context"] --> CLS["Classify task<br/>type, risk tier, budget class"]
    CLS --> PLAN["Plan<br/>decompose into steps,<br/>select tools from the<br/>approved set only"]
    PLAN --> CHK{"Plan validation:<br/>all tools granted?<br/>est. cost within budget?<br/>approvals foreseeable?"}
    CHK -->|fails| REJ["Reject before execution<br/>explain to the user"]
    CHK --> STEP["Execute step<br/>via the proxy"]
    STEP --> RES{"Result"}
    RES -->|success| PROG{"Progress check:<br/>closer to the goal?"}
    RES -->|transient failure| RETRY{"Retry budget left?<br/>idempotent tool?"}
    RES -->|denied| ADAPT["Replan within<br/>permitted tools"]
    RES -->|approval needed| SUSP["Checkpoint state,<br/>suspend"]
    RETRY -->|yes| STEP
    RETRY -->|no| FAILSTEP["Mark step failed"]
    PROG -->|yes| NEXT{"More steps?"}
    PROG -->|no, N times| STALL["Stall detected -<br/>stop and escalate"]
    NEXT -->|yes| STEP
    NEXT -->|no| VERIFY["Verify outcome<br/>against the task goal"]
    VERIFY --> DONE["Complete<br/>trace, cost, eval sample"]
    ADAPT --> CHK
    SUSP --> STEP
    FAILSTEP --> ESC["Escalate to owner<br/>or hand to a human"]
    STALL --> ESC
```

**Plan validation before execution went in after a task failed at step seven having already written
to three systems.** Checking up front that every tool in the plan is granted, that the estimated
cost fits the budget and that any required approvals are foreseeable allows a task to be rejected
cleanly. Partial completion is the expensive failure mode, and it is expensive in reputation as well
as in remediation.

**Deterministic where possible, agentic where necessary. This is a position arrived at by changing
course.** Two workflows were approved as autonomous agents because the task description sounded
open-ended, then both were rewritten as state machines calling a model at the judgment steps. They
got faster, cheaper and more reliable on every tracked measure. A team now has to explain why the
deterministic version will not work before an agentic design is approved — the burden of proof
moved, and it moved because of those two mistakes.

**Escalation to a human is a success path, and saying so out loud was what changed behaviour.**
Teams were treating escalation as a failure count and tuning agents to keep trying, which burns
money and credibility. An agent that recognizes it is stuck and hands off with its full context is
doing the right thing. Escalation rate is now reported as a quality signal — a rising rate on a
previously stable agent usually means something upstream changed.

---

## Agentic coding in a secure SDLC

The same control plane pattern applies to engineering, and its adoption was driven org-wide from
this role. This is where the **45%** throughput gain and **30%** defect escape reduction across
**1,200 engineers** came from. The gates below are what went to the security organisation, and they
are the reason the answer was yes rather than a pilot nobody would extend.

```mermaid
flowchart LR
    ENG["Engineer + coding agent"] --> SCOPE["Scope boundary<br/>repo allowlist,<br/>no production credentials,<br/>no PHI environments"]
    SCOPE --> WORK["Agent works<br/>in a branch"]
    WORK --> GATE1["Secret scan"]
    GATE1 --> GATE2["SAST + dependency scan"]
    GATE2 --> GATE3["Test suite<br/>+ coverage threshold"]
    GATE3 --> GATE4["Policy as code<br/>IaC controls, licence check"]
    GATE4 --> GATE5["Human review required<br/>agent-authored changes<br/>labelled, never auto-merged"]
    GATE5 --> MERGE["Merge"]
    MERGE --> TRACE["Provenance recorded:<br/>which agent, which model,<br/>which prompt, which human approved"]
```

Four decisions made this work rather than become a liability:

**No agent writes to main.** Agents open pull requests; a human reviews and merges. Requests to
relax this as confidence grew have come repeatedly and been declined each time. It is not a
temporary training-wheels phase, it is the control.

**Agent-authored changes are labelled.** This was a requirement before anyone needed it. Reviewers
calibrate differently when they know, and the provenance record is what answered "how much of this
codebase was agent-written" the first time an executive asked — which happened sooner than expected.

**Gates run on every change, agent or human.** A separate standard for agent code was refused: it
would have been both insulting to the engineers and unenforceable. Same gates, which the agent is
simply very good at passing.

**No production credentials, ever, and no PHI-bearing environments.** The scope boundary is a
property of the environment the agent runs in rather than a prompt instruction, for the same reason
the main platform does.

The defect escape reduction is the result people find surprising — more code, fewer escaped defects
— and it was not the predicted outcome when the program was proposed. The mechanism turned out to be
that gates run earlier and more consistently, and reviewers spend their attention on design rather
than on finding missing null checks.

---

## How this plugs into the Responsible AI gates

This platform deliberately has no governance of its own. It implements the gates established in
[`../01-ResponsibleAI/`](../01-ResponsibleAI/) and produces their evidence as a by-product of
running. Two frameworks for the same question is how an approval path becomes theatre.

```mermaid
flowchart TD
    subgraph RAIGATES["Responsible AI gates - ../01-ResponsibleAI/"]
        G1["1. Intake and<br/>risk tiering"]
        G2["2. Design review"]
        G3["3. Validation<br/>and evals"]
        G4["4. Pre-production<br/>approval"]
        G5["5. Controlled<br/>release"]
        G6["6. Live<br/>monitoring"]
    end

    subgraph PLATFORM["What the platform contributes to each gate"]
        P1["Agent registry entry<br/>owner, purpose, risk tier,<br/>proposed tool set, data classes"]
        P2["Tool permission plan<br/>side-effect classes,<br/>approval points, blast radius,<br/>reviewed at design review"]
        P3["Eval suite results<br/>task success, groundedness,<br/>safety suites, permission-bypass tests,<br/>run in CI, gating the release"]
        P4["Approval record<br/>tool grants bound to this<br/>agent version; budget set;<br/>guardrail config versioned"]
        P5["Canary and rollout<br/>restricted cohort, lower limits,<br/>higher review sampling,<br/>one-switch rollback"]
        P6["Audit log + traces<br/>every call, every denial,<br/>every approval, spend,<br/>drift and escalation monitors"]
    end

    G1 --> P1 --> G2
    G2 --> P2 --> G3
    G3 --> P3 --> G4
    G4 --> P4 --> G5
    G5 --> P5 --> G6
    G6 --> P6
    P6 -.->|"material change in tools,<br/>risk tier or model"| G1
```

It is wired this way so that compliance is not a document someone writes before launch. The registry
entry _is_ the intake artifact. The audit log _is_ the monitoring evidence. The eval suite _is_ the
validation record. That is how approval time went from **12 weeks to 3** across **25+ GenAI
capabilities** — not by weakening scrutiny, which was a request more than once, but by making
the platform generate the evidence the board needs instead of having each team assemble it by hand.

Two feedback paths matter and both are rules set here. A material change — a new tool, a higher risk
tier, a different model — sends the agent back through intake rather than shipping as a minor
version. And agents in the same risk tier using the same already-approved tool patterns reuse the
prior evidence, which is where most of the time saving actually comes from.

---

## Spend and budget enforcement

| Level                    | Enforced on                                | Behaviour at the limit                                                                               |
| ------------------------ | ------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| **Per task**             | Tokens, tool calls, wall-clock time, steps | Hard stop. Partial result returned with an explanation.                                              |
| **Per user per period**  | Spend ceiling                              | Throttle, then deny with a clear message and a request path.                                         |
| **Per agent per period** | Spend ceiling                              | Alert the owner at 80%, throttle at 100%.                                                            |
| **Per tenant or client** | Spend ceiling                              | Contractual limit, hard-enforced.                                                                    |
| **Per model tier**       | Routing quota                              | High-tier quota exhaustion routes to the next tier down rather than failing, where the task permits. |

Enforcement lives in the control plane because budgets enforced in agent code are not enforced. The
proxy checks remaining budget on every call and denies when exhausted, so there is no path around
it. Direct ownership of the budget this protects is why monitoring and alerting alone were never
enough.

> **Pattern — budget caps:** Token and spend ceilings are enforced at the proxy on every call —
> per task, user, agent and tenant — so a runaway loop hits a hard stop rather than an invoice.

Unit economics are reported per use case: cost per completed task, per conversation, per resolved
ticket, per reviewed authorization. That is what agent owners actually optimize against, and it
changed behaviour in a way aggregate cost reviews never did. Aggregate platform spend is a number
nobody owns.

The largest single cost lever remains model tiering — most steps in an agent loop are routine tool
selection and formatting that a small model handles indistinguishably well. Combined with token
budgeting, GPU right-sizing and per-use-case reporting, this took platform run-rate down **40%**,
around **$400K a year**.

---

## Evaluation and observability

| Layer               | What is measured                                                                                                                                                 |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Task level**      | Task success rate against a defined completion criterion, steps to completion, escalation rate, human intervention rate                                          |
| **Step level**      | Tool selection accuracy, argument correctness, recovery rate after a failed step                                                                                 |
| **Safety**          | Permission bypass attempts, prompt injection resistance, PHI scope violations, irreversible-action attempts without approval. Adversarial suites, every release. |
| **Groundedness**    | For any agent whose output cites evidence, the same citation verification as the RAG platform                                                                    |
| **Human agreement** | Approval rate, modification rate, rejection rate. A falling approval rate is the earliest quality signal available.                                              |
| **Cost**            | Tokens and dollars per task, per tier, per use case                                                                                                              |
| **Reliability**     | Latency per step, tool error rates, retry rates, timeout rates                                                                                                   |
| **Drift**           | Task distribution shift, tool usage shift, escalation rate trend, denial rate trend                                                                              |

A full trace per task is required: the plan, every step, every tool call with arguments and results,
every policy decision including denials, every approval with approver and rationale, tokens and cost
per step, and the final outcome against the goal. Making it serve as both the debugging tool and the
audit record was deliberate — an audit artifact engineers do not use decays, and a single artifact
that serves both will actually be maintained.

**Approval and modification rates are the metric to watch first.** They are expert judgment on the
agent's output, produced continuously by normal operation. A rising modification rate means the
agent is drifting from what reviewers consider correct, and it shows up well before user complaints
do.

<!--
> 🖼 **Figure 2 — One tool call, through the gate.** _(animation to generate)_
>
> - **Type:** animation (GIF/MP4)
> - **Shows:** that every check is a real decision made outside the agent, that denials are logged
>   as loudly as allows, and that an approval is bound to specific arguments rather than granted for
>   a period.
> - **Contains:** a vertical column of seven gates with a request token descending through them, and
>   an audit log panel on the right that gains a line at every gate, allow or deny. Gates: _1 tool
>   registered_, _2 agent version grants this tool_, _3 arguments valid against the contract_, _4
>   acting user permitted this data and action_, _5 policy guardrails_, _6 budget remaining_, _7
>   side-effect class requires approval_. Three passes over the same picture. **"Allowed":** token
>   clears 1–6, gate 7 reads _read — no approval needed_, then _mint scoped credential → execute →
>   post-call screening of the tool response_; audit panel ends with seven green lines. **"Denied at
>   gate 4":** token stops with the readout _agent cannot exceed its principal_, audit panel adds a
>   red line, and a _denial rate_ counter ticks up, captioned _a denial spike is the earliest signal
>   of an injection attempt or a misconfigured workflow_. **"Approval required":** gate 7 reads
>   _write, irreversible_; the token freezes and the runtime box greys out, labelled _task state
>   checkpointed, worker reclaimed_; an approver panel slides in showing the proposed action, the
>   reasoning trace, the citations and a _how to undo_ line, with _approve / modify / reject_;
>   _modify_ is chosen; a single-use token appears stamped _bound to these exact arguments_; the
>   runtime relights as _resumed on a different worker_ and the call executes; the audit panel
>   records approver, decision, rationale, timestamp, and tags the change _override — eval label_.
>   Beats: ~0.8s per gate, 2s hold on the denial, 3s on the approver panel, 2s on the final audit
>   panel, loop.
> - **Style:** clean flat vector motion graphic, muted blue tones for gates, green for allow, red
>   for deny, one amber accent for the suspended state, audit panel in monospace, large legible
>   labels, light background, no vendor logos, no PHI, no real names; synthetic content only.
> - **File:** `images/agent-tool-call-gate.gif`
> - **Size:** 1200×900
-->

---

## Design decisions and trade-offs

Each row is a call made on this platform, and what was accepted in exchange. Rows 6 and 11 are
positions arrived at by being wrong first.

| #   | Decision                  | Options considered                                                                                      | What was chosen and why                                                                                                                                                                     | What it costs                                                                                |
| --- | ------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| 1   | Plane separation          | Agents call tools directly, all calls via a control-plane proxy                                         | **Proxy for every call.** The runtime holds no credentials, so a compromised runtime has nothing to steal.                                                                                  | Latency per call and a critical-path component to run highly available. Non-negotiable.      |
| 2   | Tool permissioning        | Prompt instructions, per-agent static grants, per-agent-version grants intersected with the acting user | **Version-scoped grants intersected with the user's rights.** Stops silent capability accumulation and privilege escalation.                                                                | A new approval for every tool addition. That is the control working.                         |
| 3   | Guardrail location        | In the prompt, in agent code, in the control plane                                                      | **Control plane, as versioned code.** Prompt guardrails get talked around; agent-code guardrails vary per agent.                                                                            | Less flexibility for agent authors. Correct trade.                                           |
| 4   | Approval model            | None, approve everything, approve by side-effect class and risk tier                                    | **By side-effect class and risk tier, with batching for high-volume same-class actions.** Approving everything removes the benefit.                                                         | Approver capacity planning. Batching is what made high volume viable.                        |
| 5   | Approval binding          | General permission for a period, token bound to exact arguments                                         | **Bound to the exact arguments, single use.** A reusable approval is an exploitable hole.                                                                                                   | More approval requests. Cheap relative to the risk.                                          |
| 6   | Autonomy level            | Fully autonomous, deterministic workflow with model steps, agentic planning                             | **Deterministic where the sequence is known; agentic only where it genuinely cannot be.** Cheaper, faster, easier to evaluate and approve.                                                  | Less impressive. Materially more reliable.                                                   |
| 7   | Memory design             | One unified store, separated by purpose and classification                                              | **Four stores with different retention and classification; no PHI in semantic memory.** A unified store becomes an unmanaged PHI repository.                                                | More components. Avoids a whole class of compliance problem.                                 |
| 8   | State durability          | In-memory with task restart on failure, durable checkpointed state                                      | **Durable and checkpointed.** Required for approval suspension and for killing runaway loops safely.                                                                                        | A state store to operate. Also the biggest cost lever, since workers are reclaimable.        |
| 9   | Budget enforcement        | Monitor and alert, hard enforcement at the proxy                                                        | **Hard enforcement.** Monitoring tells you about the money after you spent it.                                                                                                              | Tasks fail at the ceiling. Correct: a failed task is cheaper than an unbounded loop.         |
| 10  | Coding agent merge rights | Auto-merge on green, human review required                                                              | **Human review required, always, with changes labelled.** Gates catch defects; they do not catch wrong intent.                                                                              | Review capacity. Still produced 45% throughput gain, so the review was never the bottleneck. |
| 11  | Multi-agent topology      | Many specialized agents, few general agents                                                             | **Few, well-governed agents with broad tool sets, over many narrow ones.** Every agent carries registration, approval, eval and monitoring overhead; a fleet of forty becomes ungovernable. | Less elegant decomposition. Far better governed.                                             |
| 12  | Tool response handling    | Trust tool output, screen it                                                                            | **Screen every tool response before it enters context.** Any text-returning tool is an injection vector.                                                                                    | A screening pass per call. Prevents the main agent-specific attack path.                     |

---

## Lessons learned

**Build the audit log and the trace schema before the first agent.** The control plane came first
and this still went wrong — full tracing was retrofitted after the first production incident was
debugged by reading application logs. The schema should exist before any agent does, because adding
fields later leaves a history that cannot be compared across.

**Start with the deterministic version.** The two agentic designs approved and later rewritten
as state machines are the clearest reversal on this platform. They got faster, cheaper
and more reliable, and the rewrite cost more than building them that way would have.

**Put approval batching in the first release.** Covered above. The broader lesson: approver
experience is a first-class design concern, and it had been treated as downstream of the architecture.

**Limit the number of agents on purpose.** Early enthusiasm produced more agents than the governance
model could carry — approvals outran monitoring. Consolidating to fewer agents with broader,
well-reviewed tool sets made the estate governable and did not reduce capability. Saying no to agent
proposals is now most of the work in this space.

---

## Related

- [`rag-and-graphrag-platform.md`](rag-and-graphrag-platform.md) — retrieval, which here becomes a
  permission-aware tool
- [`healthcare-lakehouse.md`](healthcare-lakehouse.md) — the governed data behind the read tools
- [`multi-cloud-landing-zone.md`](multi-cloud-landing-zone.md) — workload identity, secrets and the
  Kubernetes foundation
- [`../01-ResponsibleAI/`](../01-ResponsibleAI/) — the six gates this platform produces evidence for
- [`adr-template.md`](adr-template.md) — how these decisions get recorded

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
