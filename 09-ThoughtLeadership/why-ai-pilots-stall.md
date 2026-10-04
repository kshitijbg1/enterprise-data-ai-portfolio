# Healthcare AI Pilots Fail for Organizational Reasons That Look Technical

**When a healthcare AI pilot dies, the post-mortem almost always blames accuracy, data quality or
model limitations. In my experience the real cause was usually decided before any code was written,
and it was never technical.**

I have sat in a lot of rooms where a working model was declared not good enough. Sometimes that was
true. More often the model was fine and the organization had no path to put it anywhere. The
technical explanation survives because it is comfortable: it blames a vendor, a model generation, or
the state of the art, none of which anybody in the room is accountable for. The organizational
explanation blames the room.

I have been the person in that room with the decision. I own the enterprise AI investment portfolio
for a payer and provider estate: I evaluate and sequence candidate use cases against value,
feasibility, risk and regulatory readiness, and 25+ have reached production under that process.
Which also means I have killed candidates, deferred candidates, and kept candidates alive longer
than I should have. The six causes below are not a survey of the market. They are what I screen for
when I decide what to fund, and I built that screen because at least two of them had already caught
me.

> **Provenance.** These are career outcomes from programs I led in HIPAA-regulated payer and
> provider environments. Nothing here reproduces client systems, proprietary code, or PHI.

## The six causes I screen for

### 1. No named production owner

The pilot has a sponsor and a data science team. It does not have the name of the person who will
carry the pager, own the budget line, field the clinician complaints and sign off on the next model
version in eighteen months.

This is not a staffing detail. It is the difference between a demo and a system. A production owner
changes the pilot's design from the first week, because they ask different questions: what happens
when the source feed is late, who retrains this, what does the fallback look like, who answers when
a reviewer disagrees with the output. A pilot without that voice gets built to a specification
nobody has to live with.

The tell: ask who owns this in production and watch whether anyone answers with a name rather than a
team.

### 2. No integration budget

The pilot is funded as a pilot. Nobody funded the work that comes after: the workflow surface the
output appears in, the identity and permission plumbing, the source-system connectors, the
monitoring, the training, the change management. That work is typically a large multiple of the
pilot cost and it lands in a different budget cycle, owned by a different leader, who was not in the
room when the pilot was approved.

So a successful pilot produces a request for money that nobody planned for, at a time of year when
there is none. The pilot does not get killed. It gets deferred, which is the same thing with better
manners.

This is the one I got wrong myself. I funded a pilot on its merits, it worked, and I had made no
claim on integration money in the following year's plan. I now negotiate both in the same
conversation with the same leader, and I would rather lose the pilot there than win it and find the
ceiling twelve months later.

### 3. No pre-AI baseline

This one is fatal and it is almost always self-inflicted. The pilot starts without measuring what
the current process does. Nobody captured the baseline turnaround time, the baseline reviewer time
per case, the baseline false-positive rate, the baseline overturn rate, the baseline cost per
transaction.

Without a baseline, the value of the pilot cannot be proved. Not "is hard to prove" — cannot.
Whatever number the pilot produces, somebody senior will say the process was already doing roughly
that, and they cannot be contradicted. The pilot then argues about model metrics, because model
metrics are the only numbers anyone has, and model metrics do not persuade a finance committee.

Measure the baseline before you build anything. It takes two weeks and it is the highest-return work
in the entire program. If the current process is unmeasured, that is your first deliverable, not an
inconvenience on the way to the interesting part.

I treat a missing baseline as a blocking condition at intake now. A sponsor who arrives with an
approved idea leaves with a measurement assignment, which is not popular. I made it blocking after
watching a working system lose its funding argument to one sentence from a finance lead, with no
number on my side to answer it.

### 4. Source-system access and permissions underestimated

The model needs claims history, eligibility, provider data, clinical notes, prior authorization
records, maybe an EHR reporting layer. Each one has an owner, an access-request process, a security
review, a PHI justification and a schedule. In a payer or provider estate, those are rarely the same
process twice.

Pilots routinely plan weeks for this and spend months. Worse, the pilot gets an extract — a one-time
file, hand-pulled, with a quality that no production feed will ever match. The pilot performs well
on the extract and then degrades on the real feed, and the degradation is diagnosed as a model
problem when it is a data-contract problem.

If your pilot is running on a hand-pulled extract, you are not piloting the system. You are piloting
a best case that will not recur.

### 5. Clinician workflow not redesigned

The output exists. It appears somewhere the clinician or reviewer does not already look, or it
appears in their queue as one more thing to read without removing anything.

AI that adds a step is rejected, correctly. The value only materializes when the workflow is
redesigned around the output: the reviewer's screen changes, the queue order changes, the
documentation burden drops, the handoff shortens. That is service design work involving the people
who do the job, and it is slow, political and unglamorous. Programs that skip it ship a model and
measure adoption of zero.

### 6. The pilot was optimized for a demo, not a queue

A demo handles the interesting case. A queue handles the boring, malformed, duplicate, out-of-scope,
mis-keyed and adversarial cases, at volume, at 2am, when the upstream feed arrived truncated.

Demo-optimized pilots have no abstention behavior, no routing for the cases the model should not
touch, no idempotency, no backpressure and no answer for the inputs that do not parse. Those
properties are not polish added later; they determine the architecture. A system built for a queue
looks different from the first design review.

I have approved a design that failed this test. It read well because every question I asked was
about the decision logic and none were about what arrives in the queue. It met real traffic, hit
malformed and out-of-scope submissions it had no route for, and the degradation was written up as a
model problem for weeks before anyone looked at the inputs. Abstention and malformed-input behaviour
are standing questions in the design reviews I chair now.

Taken together, the six are an attrition map. Pilots do not usually die at the model; they die at
the handoffs on either side of it.

```mermaid
flowchart LR
    A[Use case<br/>proposed] --> B[Pilot funded]
    B --> C[Model works]
    C --> D[Integration<br/>funded]
    D --> E[Workflow<br/>redesigned]
    E --> F[Production,<br/>named owner]
    B -.->|no baseline:<br/>value unprovable| X1[Stalls]
    C -.->|feeds and access<br/>underestimated| X2[Stalls]
    D -.->|no budget line,<br/>no owner| X3[Stalls]
    E -.->|adds a step for<br/>the reviewer| X4[Rejected]
```

## What shipping looks like instead

The three programs I directed that reached production had all six handled before the model work
started. Technically they had nothing else in common — they spanned LLM, RAG and GraphRAG
architectures over quite different data. The organizational preconditions were the constant.

**Prior authorization.** Turnaround moved from **5 days to 24 hours across 400K annual requests**.
What made it work was not the model. The baseline was measured first. I required the utilization
management team to name the person who would own the production outcome before design started. I had
the X12 278 and clinical-criteria data paths run as integration projects with their own schedule and
their own leads, rather than as tasks inside the AI workstream. And the reviewer screen was
redesigned so that approving a clean case took one action and disagreeing took one action. The
model's job was narrow: assemble the evidence, cite it, and decline to answer when the criteria were
not met in the record.

**Fraud, waste and abuse.** False positives fell **22%** and recoveries rose to **$4M annually**.
The thing that mattered here was the unit of value, and changing it was the decision I made that
moved the number. Investigators do not want more alerts, they want fewer bad alerts, because their
constraint is investigation hours. So I had the team optimize against
investigator-hours-per-recovered-dollar — a workflow metric, not a model metric. A graph
representation of provider, member and billing relationships helped, but it helped because the
metric pointed at the right problem.

**Enterprise AI assistants.** **6,000 active users, 35K conversations per month, 25% ticket
deflection** at a **98% quality SLA**. Deflection is the number that made this fundable, and it is
only measurable because I held the launch until the pre-AI ticket volume and resolution mix were
measured. That was an unpopular three weeks. Without it the assistant would have been a popular tool
with no provable value, which is a tool that loses its budget in year two.

The pattern: in each case the provable business metric existed before the model did, somebody's name
was on the production outcome, and the workflow changed.

## The diagnostic I run at intake

This is the screen I apply to candidate use cases before they get funded, assembled out of the ones
that got away from me. Go through it honestly. Any answer in the right column is a stall risk, and
three or more means the pilot is unlikely to reach production regardless of how well the model
performs.

| Question                                                                      | Healthy answer                                 | Stall signal                              |
| ----------------------------------------------------------------------------- | ---------------------------------------------- | ----------------------------------------- |
| Who owns this in production?                                                  | A named person, who knows it                   | A team name, or the AI group              |
| What is the pre-AI baseline for the metric you will be judged on?             | A measured number with a date                  | "We can estimate it later"                |
| Who funds integration, and from which budget?                                 | Named leader, named budget line                | "That is the next phase"                  |
| Where does the output appear?                                                 | Inside an existing screen, replacing something | A new dashboard or portal                 |
| What does the reviewer stop doing?                                            | A specific removed step                        | Nothing; it is additive                   |
| How does data get in?                                                         | A production feed with a contract and an SLA   | A hand-pulled extract                     |
| How many source systems, and is access granted?                               | Counted, with approvals in hand                | Counted optimistically, approvals pending |
| What does the system do when it should not answer?                            | Abstains and routes, by design                 | Answers anyway, with a low score          |
| What is the cost per transaction?                                             | A number                                       | Unknown                                   |
| What share of real inputs are malformed or out of scope?                      | Measured on production-like data               | Not examined                              |
| What is the decision criterion for scaling, agreed in writing, before launch? | Written, with a threshold                      | "We will see how it goes"                 |

Two of these deserve special weight. If you have no baseline, stop and get one. If you cannot name
the production owner, you do not have a pilot, you have a study.

## The uncomfortable conclusion

The honest counter-argument is that some pilots should fail, and organizational friction is a crude
but functional filter: the use cases that cannot attract an owner, a budget and a workflow change
probably were not worth much. There is something to that. I have killed pilots for exactly that
reason and been right. I have also kept one alive for two extra quarters because its sponsor was
senior and persuasive, and it never produced a measurable outcome. The filter was telling me
something and I overrode it.

But crude filters fail in both directions, and this one fails expensively. It kills the valuable use
case whose owner happened to be reorganized, and it protects the well-sponsored use case with no
measurable value, because sponsorship and value are different things. Running the filter
deliberately is much better than letting it run by accident — which means doing the organizational
work up front, as selection criteria, rather than discovering it as attrition twelve months in.

Which leads somewhere most AI leaders do not want to go. If you are accountable for an AI portfolio,
most of your job is not technical. It is securing named owners, forcing baselines, negotiating
integration money a year ahead, and redesigning other people's workflows with their consent. The
model work is the part that is already solved well enough. If you spend your attention there because
it is the part you are good at, your pilots will keep dying of causes that get written up as
technical.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. My own perspectives and independent work, not those of any employer or client._
