# What I Got Wrong Building AI Governance

**The framework that worked is not the framework I designed. Most of what made the difference was
discovered by watching it fail in specific, repeatable ways.**

The published version of a governance framework always looks deliberate. This file is the honest
version: what I believed at the start, what happened, and what I would do differently.

I owned the enterprise AI investment portfolio this governed and chaired the board that approved
onto it, in a HIPAA-regulated payer environment, reporting quarterly to the executive committee and
a client governance board. That matters to how you read the rest of this file: most of these
mistakes were mine to make and mine to fix, and in several cases the obstacle was organisational
rather than technical — which meant I was both the person who had designed the problem and the
person with the authority to undo it. If you are standing up AI governance in a regulated healthcare
organization, the lessons below are the ones I would want someone to tell me before I started, and
several of them cost a quarter each to learn.

> **Provenance.** These are reflections on career experience in a HIPAA-regulated payer environment,
> written independently. No client names, systems, incidents, or PHI. Where an incident is described
> it is generalized to the mechanism.

---

## 1. Tiering is political before it is technical

**What I believed.** Risk tiering is an analytical exercise. Build a defensible rubric, apply it
consistently, and the output is uncontroversial.

**What happened.** The first few tiering decisions turned into negotiations. A Tier 1 label was read
as "your project is in trouble", a Tier 3 label as a win. Sponsors lobbied. One team restructured
their intake answers after seeing the rubric, and when I looked closely they had not changed the
system at all — they had reworded the autonomy answer. Another escalated to my leadership on the
grounds that the tier was "a judgement on the team".

**What fixed it.** Three changes, in order of how much they helped.

First, I stopped presenting tier as a risk verdict and started presenting it as a **service level**.
Tier 1 means the board's attention, a validation budget, clinical SME hours, and enhanced monitoring
paid for by the platform. That is resourcing, not punishment. Reframing it did more for adoption
than any control I wrote, and it is the single cheapest thing on this list.

Second, I published the **tier distribution** across the portfolio every quarter. Once teams could
see that most of the portfolio was Tier 2 and 3, Tier 1 stopped feeling like a scarlet letter and
started looking like what it is: the small set of use cases that touch care or coverage.

Third, I made the rubric **mechanical and short** — three factors, 1 to 4, with level definitions
you argue against rather than around. You cannot negotiate with arithmetic, but you can argue about
whether a reviewer really gets enough time to disagree, and that argument is the useful one.

**What I would do differently.** Socialize the rubric with sponsors _before_ applying it to anyone's
project, using hypothetical examples. I applied it first and explained it second. Doing that in the
other order would have saved a quarter of friction.

---

## 2. A governance board without an SLA becomes the bottleneck it was meant to fix

**What I believed.** The board was the solution, and I chartered and chaired it on that belief. Get
the right people in a room monthly, review the high-risk use cases, approve or don't. Clean.

**What happened.** The board became the queue. It met monthly. Miss the agenda cut-off and you wait
four weeks for a thirty-minute slot. The agenda filled with low-risk items because nobody had
defined what should bypass it, so a document summarizer sat behind a prior authorization system and
both waited. Teams started scheduling their work around the board calendar, which meant the board
calendar was now the roadmap. When I decomposed where the original twelve weeks went, board queue
time was the largest single block, and almost none of it was review effort. It was waiting.

**What fixed it.**

- **Delegated approval by tier.** Tier 2 approved by a named delegate. Tier 3 on a pattern
  attestation. Only Tier 1 reaches the board, which cut the agenda to the things that need five
  senior people in a room.
- **An SLA per gate, with a default outcome on breach.** This is the part that made it real. For
  Tier 3, a missed SLA auto-approves against the pattern. That is uncomfortable, and it is the only
  version of an SLA that binds the governance function rather than the delivery teams. If you are
  not willing to put a default outcome on your own gate, you do not have an SLA, you have an
  aspiration.
- **Fortnightly cadence with a published cut-off.** Halving the cycle time halved the average wait
  for free.
- **Parallel reviews.** Privacy and architecture read the same intake record concurrently. The
  hand-off was the delay, not the reading.

**What I would do differently.** Set the SLA and the default outcome in the charter, on day one,
before the board has a backlog. Adding an SLA to a board I chaired, when it was already behind, was
a much harder conversation than it needed to be, because it looked like criticism of senior people
who had done nothing wrong — they had simply been handed a process with no clock in it.

---

## 3. Model cards rot unless CI regenerates them

**What I believed.** A good template plus a documentation requirement at approval produces
maintained documentation.

**What happened.** The cards were excellent at launch. Then: three prompt revisions, a base model
minor version upgrade, a grounding corpus refresh, two threshold adjustments. Six months later I
audited the cards against the running systems and found eval numbers that no longer matched any run,
dependency versions that were two releases stale, and "known failure modes" sections that did not
include the failure mode we had actually hit in production.

A stale card is worse than no card, for two reasons. An auditor will read it and take it as a
statement of fact. And the next engineer will read it and trust it.

**What fixed it.** Splitting the card into computed and human sections, and giving CI ownership of
the computed ones. Eval results, fairness results, corpus hashes, dependency versions, and the
change log are overwritten by the promotion pipeline on every release. If an engineer hand-edits
them, the next build reverts the edit. The human sections — intended use, out-of-scope use, failure
modes, oversight design, rollback — carry a review date, and **an expired review date fails the
build**.

That last mechanism was unpopular for exactly one release cycle and then became invisible, which is
what a good control does.

Two supporting details mattered more than I expected. Storing the card in the service repository
rather than a governance portal meant it lived where the people who had to update it already were.
And **diffing the card in the pull request** turned it from a compliance chore into something
engineers actually read, because the governance surface changed in the same review as the code.

**What I would do differently.** Build the CI regeneration before writing the template. I wrote a
thorough template first and spent a year chasing updates manually. The template is the easy half.

---

## 4. "Human in the loop" is meaningless unless you specify four things

**What I believed.** Requiring a human in the loop for high-risk use cases was a meaningful control.

**What happened.** "Human in the loop" appeared on every intake form. It was true in every case and
informative in none. In one review I asked a straightforward follow-up — how long does the reviewer
have — and the answer, worked out on the whiteboard from the queue volume and the staffing, came to
well under a minute per item. That was not oversight. It was a rubber stamp with a job title, and
the governance framework had approved it because the box was ticked.

The deeper problem is **automation complacency**, which is well established outside healthcare and
entirely predictable inside it. A reviewer who sees a high-quality recommendation 95% of the time
stops reviewing and starts confirming. The better the model gets, the weaker the oversight becomes.
That is not a failure of the reviewer, it is a property of the design.

**What fixed it.** Oversight counts only when four things are specified:

1. **What the reviewer sees** — the output _and_ the evidence behind it, not just the conclusion.
2. **Who they are** — role and required qualification.
3. **How long they have** — a review time budget, derived from the actual queue volume and staffing.
4. **What happens when they disagree** — the mechanism, what gets logged, and who reads the log.

Then two monitoring controls on top, which turned out to matter more than the specification:

- **Override rate, with a target range.** Not a target of zero. An override rate near zero means
  nobody is really reviewing; an override rate near 50% means the model is not useful. Both are
  findings. The range is the signal.
- **Review dwell time.** If median review time falls over successive months while volume rises, your
  oversight is eroding whether or not anyone reports it.

The unexpected payoff: **structured disagree reasons became the best drift signal we had.** Better
than statistical monitors, because a clinician writing "policy criteria changed last month" tells
you the cause, not just that the distribution moved. If you build one thing from this file, build
the structured disagree path and read the logs weekly.

**What I would do differently.** Ask "how long does the reviewer have" at intake, in the first
meeting, every time. It is a short question that collapses a lot of vagueness, and I should have put
it on the form a year earlier than I did.

---

## 5. Shadow AI appears the moment approval is slow

**What I believed.** Policy and access controls would keep unapproved AI use contained.

**What happened.** They did not, and the mechanism is not malice. A team with a quarterly commitment
and a twelve-week approval path will find a way to make progress. Browser-based assistants on
personal accounts. Model API calls from a sandbox nobody classified as production. Code generated by
an unapproved tool and committed by hand. A spreadsheet of member-adjacent data pasted into a
consumer chat interface, by someone who genuinely did not understand why that was different from
using a search engine.

The pattern is consistent and it is diagnostic: **shadow AI volume is inversely proportional to
approval speed.** It is not a discipline problem. It is a demand signal pointing at your cycle time.

**What fixed it.**

- **Making the sanctioned path faster than the unsanctioned one.** This is the whole answer and
  everything else is secondary. Once a Tier 3 use case on a pre-approved pattern could clear in
  days, the incentive to route around governance mostly evaporated, because the sanctioned path also
  came with a supported platform, cost coverage, and someone to call.
- **An amnesty.** A defined window where teams could declare existing unapproved usage with no
  consequence and get help bringing it into compliance. We learned more about actual AI usage in
  that window than from any survey, and several of the declared use cases were genuinely good ideas
  that had simply started in the wrong place.
- **Egress and endpoint controls as a floor, not a strategy.** Blocking consumer model endpoints and
  DLP on paste are necessary. They are also an arms race you do not win, and treating them as the
  answer tells you nothing about why people are reaching for them.
- **A cheap, sanctioned general-purpose assistant.** A good share of shadow usage was people wanting
  to summarize a document or draft an email. Giving them an approved tool for that removed most of
  the volume and let governance focus on use cases that actually carried risk.

**What I would do differently.** Run the amnesty in month one rather than month twelve. I treated
shadow AI as a compliance problem to be found. It was a product problem to be understood, and the
teams doing it would have told me plainly if I had asked without consequences attached.

---

## 6. Evals are the real governance artifact; policy documents are not

**What I believed.** Governance is a documented standard, consistently applied. Write the standard,
train people on it, audit against it.

**What happened.** Every control that lived only in a document decayed within two release cycles.
Not through defiance — through ordinary entropy. The standard said evaluate for bias; teams did,
differently, once, in notebooks nobody could re-run. The standard said document failure modes; they
did, at launch. The standard said monitor for drift; the dashboard existed and nobody owned the
alert.

Meanwhile every control that **executed** held. A test that failed a build. A catalog grant that
denied a read. A flag that stopped a rollout. A card review date that blocked a promotion. Those did
not decay, because they were load-bearing in a system people used daily.

This is the lesson that changed how I spent the budget. **Policy tells you what should happen; a
gate decides what does happen.** If your framework cannot block a deployment, it is a
recommendation, and it will be treated as one the first time a quarterly commitment is at risk.

**What fixed it.** Moving the center of gravity from documents to the promotion pipeline. Eval gates
owned by engineering, thresholds set by governance, both in version control, reviewed in pull
requests. The policy document still exists — you need it for ISO 42001 and for the auditor — but it
is now a description of what the pipeline enforces rather than an instruction hoping to be followed.

The organizational consequence was the surprising part. Once the evals were engineering-owned,
governance stopped being an external body that slowed things down and became a function that set
thresholds and read results. The conversation changed from "governance is blocking us" to "we need
another week on evals", which is a much healthier argument to be having, and one where I was on the
same side of the table.

**What I would do differently.** Build three gates before writing the policy. Groundedness or
calibration, a PHI probe, and cost per unit. Those three executing in CI would have changed more
behavior in month one than the standard I actually wrote, and the standard would have been better
for being written about something real.

---

## Shorter lessons that still cost something

**Fairness cohorts must be pre-registered.** For the first several use cases, cohorts were chosen
during evaluation. Even with entirely good intent, that invites picking the cut that passes. Moving
cohort definition to intake, before results exist, was the biggest single improvement in the
credibility of the fairness output.

**Validate the harness, not just the model.** We ran fairness tests for months before I asked
whether they could detect a disparity we had planted deliberately. At some cohort sizes they could
not. That should have been the first thing I checked, not something I thought to check in year two.

**Half of "flaky" evals were real signals.** When engineers reported a gate as flaky, roughly half
the time the model was sitting on the threshold and oscillating across it with normal variance. The
gate was working. The model was marginal. Re-labelling those as flaky and quarantining them would
have shipped borderline systems with a governance sign-off.

**Measure your noise floor before you set a tolerance.** Run the unchanged system ten times, look at
the spread. It takes an afternoon and it prevents the most common way an eval suite loses its
authority: a tolerance narrower than the noise, a team that learns to re-run until green, and then
effectively no gate at all.

**Cost governance is safety governance.** I originally treated AI FinOps as a separate discipline.
It is not. Cost pressure is the most common driver of a quiet model downgrade, and a downgrade
changes the failure modes of a system that was approved on different evidence. A unit-cost gate in
CI stops that change arriving as a budget decision that never reaches governance.

**Independent eval authorship matters more than eval volume.** A golden set built by the engineer
who tuned the prompts measures agreement with that engineer. Getting benefits analysts and clinical
reviewers to author and adjudicate the set was slow, expensive, and the highest-value thing in the
whole evaluation program.

**Say no at least once, visibly.** We stopped one use case at the bottom of the fairness escalation
ladder. That decision is what made every subsequent approval mean something. A framework that has
never produced a rejection is understood by everyone to be decorative, and they are right.

**The crosswalk got more external use than the framework.** The control-to-regulation map was the
artifact risk, audit, legal, and client teams reached for, because it let them answer questions
without calling me. I built it as internal plumbing. It turned out to be the interface.

---

## If I were starting this on Monday

In order. The sequencing is the actual advice; the list is mostly obvious. What I actually did was
roughly steps 4, 5, 7, 6, 3, 2, 1 — and the cost of that ordering is most of this file.

```mermaid
flowchart LR
    S1["1 · Inventory<br/>what already runs<br/>+ run the amnesty"]
    S2["2 · Write two patterns<br/>not a policy"]
    S3["3 · Build three CI gates<br/>groundedness or calibration<br/>PHI probe · cost per unit"]
    S4["4 · Three-factor rubric<br/>socialise on hypotheticals"]
    S5["5 · Charter the board<br/>SLA + default outcome"]
    S6["6 · Model card<br/>with CI regeneration"]
    S7["7 · Then write the policy<br/>and the crosswalk"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7
    S7 -.->|"describes what you built,<br/>not what you hope for"| S3

    classDef early fill:#e8f0e8,stroke:#5a7a5a,color:#1a2a1a
    classDef late fill:#e8eef5,stroke:#4a6a8a,color:#12202e
    class S1,S2,S3 early
    class S4,S5,S6,S7 late
```

The green steps are the ones I did last and would now do first. That is the whole reordering.

1. **Inventory what is already running.** You cannot govern a portfolio you cannot see, and there is
   more running than you think. Run the amnesty here.
2. **Write two patterns, not a policy.** Pick your two most common architectures and get them
   approved with full evidence. This is what buys the cycle-time reduction, and I did it a year too
   late.
3. **Build three CI gates.** Groundedness or calibration, a PHI probe, cost per unit. Executing, not
   documented.
4. **Write the three-factor rubric and socialize it on hypotheticals** before applying it to
   anyone's project.
5. **Charter the board with an SLA and a default outcome on breach.** Day one, before it has a
   backlog.
6. **Ship the model card with CI regeneration from the first use case**, even if the template is
   rough. The regeneration is the hard part and it only gets harder.
7. **Then write the policy and the crosswalk**, describing what you have built. They will be
   shorter, truer, and far easier to defend than if you write them first.

The honest summary of two years: the parts of this framework that survived were the parts that
executed, were owned by the people doing the work, and made the fast path the compliant path.
Everything I built to be _comprehensive_ decayed. Everything I built to be _load-bearing_ held.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. My own perspectives and independent work, not those of any employer or client._
