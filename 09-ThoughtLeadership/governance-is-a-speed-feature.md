# Governance Is a Speed Feature

**In regulated healthcare, good AI governance makes you faster. Bad governance makes you slower. The
problem is that almost every governance program I have seen is the second kind, which is why the
first kind sounds like a lie.**

I want to defend a claim that most engineers do not believe and most compliance teams cannot prove:
the governance layer is the reason AI ships, not the reason it does not. In my current role, AI
approval time moved from roughly **12 weeks to 3**, and **25+ generative AI use cases** reached
production under a single standard. The governance framework was not the tax we paid to get there.
It was the mechanism.

I am not arguing this from the outside. I own the enterprise AI investment portfolio in a
HIPAA-regulated payer and provider estate, I built the Responsible AI governance framework that
became the approval path for every use case on it, and I chair the design review and solution
approval board that applies it. Every quarter I report what that portfolio approved, rejected and is
carrying as risk to an executive committee and a client governance board. So 12 weeks to 3 is not a
benchmark I read somewhere. It is a commitment I had to make in public and then be measured against.

> **Provenance.** These are career outcomes from programs I led in HIPAA-regulated payer and
> provider environments. Nothing here reproduces client systems, proprietary code, or PHI.

## The counter-argument deserves to go first

Governance genuinely does slow things down. I know that because the first version I ran was the slow
kind, and I built it.

The failure mode is specific, and I can describe it from the inside because it was mine. A
governance program is stood up as a review committee. The committee meets biweekly. It has no
service-level commitment, because a committee that commits to a turnaround can be held to it, and
nobody wants that. Submissions are freeform documents, so every reviewer reads a different artifact
and asks different questions. There is no tiering, so a marketing copy assistant and an automated
utilization-management denial get the same scrutiny — which in practice means the assistant gets too
much and the denial gets too little, because the committee is tired by item seven. Decisions are not
written down as precedent, so use case eleven re-argues what use case four already settled.

That is not a governance program. That is a queue with a conscience. If this is what governance
means in your organization, then every engineer who tells you governance is slowing them down is
right, and you should stop arguing with them.

For most of a year, I was the queue. Submissions waited on a board I chaired, and the board met when
the calendar allowed. Engineering leads were not wrong to route around me, and some of them did.
What changed my mind was not an argument about oversight. It was finding out how much AI work was
already running outside the path I thought I was protecting, which I come back to below. I rebuilt
the function with a published SLA, a risk tier assigned before anyone booked a meeting, and a small
set of patterns the board had already approved as a class. The approval curve bent from there.

The interesting question is whether the slowness is intrinsic to oversight or an artifact of how
oversight was built. I think it is the second, and I think so because I have run both versions. Here
is the evidence I have.

## Gate versus paved road

The single distinction that matters is whether governance is a checkpoint you pass or a path you
walk.

|                       | Governance as a gate                | Governance as a paved road                                |
| --------------------- | ----------------------------------- | --------------------------------------------------------- |
| Default posture       | Everything is reviewed from scratch | Known-good patterns are pre-approved                      |
| What the team submits | A document arguing for an exception | A declaration of which pattern they used                  |
| Reviewer's job        | Find problems                       | Confirm the pattern fits, and route the parts that do not |
| Turnaround            | Unbounded, committee-paced          | Committed SLA by risk tier                                |
| Evidence              | Produced by hand, per use case      | Emitted by the platform as a side effect of running       |
| Effect of volume      | Gets slower                         | Gets faster, because precedent accumulates                |
| Incentive it creates  | Route around it                     | Use it, because it is the fastest path                    |

The last row is the whole argument. A gate creates an incentive to avoid the gate. A paved road
creates an incentive to stay on it. You do not get compliance by making non-compliance forbidden.
You get compliance by making compliance the cheapest option available.

> 🖼 **Figure 1 — Gate versus paved road.** _(image to generate)_
>
> - **Type:** illustration
> - **Shows:** why a pre-approved path gets faster as volume grows while a review gate gets slower.
> - **Contains:** two horizontal lanes on one canvas. Top lane, labelled "Governance as a gate":
>   five identical use-case cards backed up behind a single closed barrier marked "Review committee
>   — no SLA"; a dashed side-path labelled "shadow AI" curves around the barrier to a cloud icon
>   marked "ungoverned"; a small inset line chart shows approval time rising as the use-case count
>   rises. Bottom lane, labelled "Governance as a paved road": the same five cards moving along a
>   marked road through three open checkpoints labelled "Tier at intake", "Pattern attestation",
>   "Automated eval gate"; the road widens after each card passes, captioned "precedent
>   accumulates"; an inset line chart shows approval time falling from 12 weeks to 3 as the count
>   rises to 25.
> - **Style:** clean enterprise architecture illustration, flat vector, muted blue and grey tones
>   with one accent colour for the shadow path, light background, legible at 1600px wide, no vendor
>   logos.
> - **File:** `images/gate-versus-paved-road.png`
> - **Size:** 1600×900

## The three mechanisms that produced the speedup

### 1. Risk tiering on day one

I tier every use case at intake against three factors I chose: decision impact, data sensitivity,
and autonomy. The tier sets the depth of review and the SLA, and it is assigned before anybody
schedules a meeting. Picking three factors rather than a longer scorecard was deliberate — an intake
form that takes an hour to fill in does not get filled in honestly.

```mermaid
flowchart LR
    A[Intake] --> B{Tier}
    B -->|Low: internal, no PHI,<br/>human decides| C[Pattern attestation<br/>+ automated evals]
    B -->|Medium: PHI, assistive,<br/>human decides| D[Architecture review<br/>+ fairness testing]
    B -->|High: member-affecting<br/>decision or autonomy| E[Full board review<br/>+ validation<br/>+ enhanced monitoring]
    C --> F[Production]
    D --> F
    E --> F
    F --> G[Live monitoring<br/>drift, quality, cost]
```

Most of my portfolio is not high risk. The long tail is retrieval over internal documents,
summarization of material a human then reads, and classification that routes work rather than
deciding it. Treating that tail like an automated denial is not caution, it is a failure to allocate
attention — and I learned that from the wrong direction. The first genuinely high-risk case I put in
front of my own board got a fraction of the scrutiny it deserved, because the board had spent itself
on items that should never have reached it.

Tiering is not a way to do less governance. It is a way to spend your governance budget where the
risk is.

### 2. Pre-approved patterns

The second mechanism is the one engineers underrate, and it is the one I would keep if I could keep
only one. A pattern is a reference design — retrieval architecture, grounding and citation
requirements, PHI handling, logging schema, evaluation suite, human-review interface, rollback path
— that has already been through full review and been approved as a class. I wrote the first few
myself, out of the use cases that had already shipped, because a pattern library written in the
abstract describes systems nobody has built.

When a team builds on an approved pattern, the review question changes from _is this safe_ to _is
this the pattern_. That is a dramatically cheaper question. It can be answered by an architect in a
design review rather than by a board in a cycle. For a low-tier use case it can largely be answered
by automation: does the service emit the required logs, is it bound to the right catalog grants,
does it pass the eval suite.

This is also where the compounding happens, and it is why I sequenced the portfolio the way I did.
The fourth use case paid the cost of getting a pattern approved. Use cases five through twenty-five
inherited it. The approval curve bent not because my board got more permissive but because the
surface area under review got smaller each time.

The constraint is real: pattern reuse means architectural uniformity, and some teams will have a
genuinely better idea that does not fit. The answer is not to forbid the better idea. It is to make
the exception path explicit, slower by design, and to fold the result back into the pattern library
when it wins. An exception that gets used three times is a pattern you have not written down yet.

### 3. Automated evaluation gates

Evidence produced by hand is evidence produced late. I had been collecting it by hand, use case by
use case, and it was the single largest line in my approval time. So I moved it into the build:
groundedness and citation checks on retrieval, fairness tests across cohorts for anything that
touches member decisions, PHI-leakage checks, regression suites on prompt and model changes, and
cost-per-call budgets. A failing gate blocks the deploy the same way a failing unit test does.

Two things follow. First, the audit artifact is a build output, not a document someone writes under
deadline. We sustained a **98% quality SLA** across production models this way, and the same
instrumentation carried the audit trail. Second, and more important culturally, the gate is
impersonal. The pipeline said no. There is no reviewer to negotiate with, no relationship to spend,
no escalation that resolves it. Engineers accept automated gates in a way they never accept
committees, because an automated gate is reproducible and they can run it themselves before they
ask.

## Shadow AI: slow approval does not stop adoption

Here is the part I would most want a skeptical CIO to sit with, because it is the part that changed
how I do the job.

Your approval SLA does not determine whether AI gets used in your organization. It determines
whether you can see it.

Every clinician, analyst and engineer has a browser and a corporate card. If the sanctioned path to
using a model takes twelve weeks and the unsanctioned path takes four minutes, work moves to the
unsanctioned path. Not out of malice — out of a deadline. The summarization that would have gone
through your retrieval platform with PHI controls, logging, citation enforcement and an eval suite
instead goes through a consumer tool with none of those things, and you find out during an incident.

This inverts the usual framing. A slow governance function does not reduce your risk exposure. It
converts _governed_ risk into _ungoverned_ risk, and it destroys your ability to measure either. The
organization with 25 reviewed use cases in production and a three-week SLA has a smaller risk
surface than the organization with four approved use cases and an unknown number of unapproved ones,
even though only one of them can produce a tidy list for the auditor.

I found this out the ordinary way. While my board worked a queue, teams with deadlines were already
using models through paths I had no visibility into, and none of them were being obstructive. I had
made the sanctioned path the slowest one available. That is what turned governance, for me, from a
policy problem into a platform problem: enforcement belongs in the catalog, the gateway and the CI
pipeline, not in a standard that asks people to behave.

So the honest test of a governance program is not how many things it stopped. It is what share of
the organization's actual AI usage runs inside it. If you cannot estimate that number, that is the
finding.

## What this position costs

I do not want to pretend this is free, because the parts that cost something are the parts people
skip, and then they conclude the argument was wrong.

**You have to fund governance as a product team, not as a committee.** Pattern libraries, eval
harnesses, intake tooling, logging schemas and catalog policy are engineering deliverables with a
backlog and an owner. If your governance function has no engineers, it will only ever produce
meetings.

**You have to publish an SLA and miss it visibly.** The SLA is what converts governance from a
political body into a service. It also means that when you are late, it is your failure rather than
the requester's impatience. Most governance leaders will not accept that trade. I did, and I have
reported a missed three-week SLA to an executive committee more than once. It is the price of being
treated as infrastructure, and paying it in public is what made engineering teams stop treating my
board as weather.

**You have to say no in public, with a reason, and keep the reason on file.** A program that never
rejects anything is not fast, it is decorative. The three-week SLA is credible only because some
things were stopped and the organization knows why. Precedent is the asset; an unwritten rejection
produces none.

**You have to accept uniformity.** Pre-approved patterns mean most teams build the same way. That is
a real loss of local optimization, and senior engineers will feel it. The trade is that the
organization gets a shared control surface and a shared audit story. I think it is worth it. I also
think anyone who claims there is no trade is selling something.

**And you have to tier honestly, which means putting your name on the low tier.** Tiering only
creates speed if low-risk use cases genuinely move fast. The moment one of them causes an incident,
the institutional reflex is to re-review everything. I have been in that room, with my signature on
the tier that let the thing through, under pressure to suspend the whole fast path. Holding the
boundary — fixing the specific control that failed and leaving the tier where it was — is the
hardest part of the job, and it is where most programs quietly revert to being a gate.

## The claim, restated

Governance is not the opposite of velocity. Unstructured governance is. The structure — tier the
risk, pre-approve the patterns, automate the evidence, commit to a turnaround — is what let one
standard carry 25+ use cases to production instead of one standard carrying four and an unknown
number running in the dark.

If your governance program cannot state its SLA, cannot name its approved patterns, and cannot
estimate what fraction of your organization's AI usage it actually covers, then it is not protecting
you. It is slowing down the half of your AI adoption you happen to know about.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. My own perspectives and independent work, not those of any employer or client._
