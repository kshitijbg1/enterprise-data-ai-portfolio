# "Human in the Loop" Is a Slogan Until You Specify the Interface

**Almost every healthcare AI governance document promises human oversight. Almost none specify what
the human sees, how long they have, or what happens when they disagree. Without those
three things, the human in the loop is a liability shield, not a control.**

"Clinician in the loop" is the phrase that gets an AI use case through a review board. It should not
be, because as written it is unfalsifiable. A reviewer who clicks approve on 340 cases in an
afternoon is in the loop. A reviewer who sees a recommendation and a confidence score but not the
evidence is in the loop. A reviewer whose disagreement routes into a queue nobody reads is in the
loop. All three of those satisfy the governance language and none of them is oversight.

The design question is not whether a human reviews. It is what the review _is_.

That question has had to be answered for real systems. Delivery of the domain-tuned LLM,
RAG and GraphRAG platforms behind prior authorization, utilization management, HCC risk adjustment
and fraud, waste and abuse investigation in a HIPAA-regulated payer estate ran under direct
leadership — all of them with clinician-in-the-loop review. The interface decisions described below
were made and signed off through the approval board, including explaining to clinical leadership why
the design deliberately slowed their reviewers down on some cases.

> **Provenance.** These are career outcomes from programs led in HIPAA-regulated payer and
> provider environments, spanning prior authorization, utilization management, risk adjustment and
> fraud, waste and abuse investigation. Nothing here reproduces client systems, proprietary code, or
> PHI.

## Automation bias is the default outcome, not the failure case

Start from the honest premise. A reviewer presented with a confident recommendation, under time
pressure, with a queue behind them, will agree with it most of the time. This is well documented in
aviation and clinical decision support, and it is not a character flaw. It is what rational behavior
looks like when the system has been right for the last two hundred cases and the cost of
independently re-deriving the answer is high.

So rubber-stamping is the equilibrium the design has to fight, not an abuse that can be prohibited in
policy. That was not taken on faith. The review telemetry was instrumented — time on case,
whether a cited source was opened, disagreement rate per reviewer over time — and the shape it
produced is why this essay is about the interface rather than about reviewer training. Two things
follow.

First, high agreement rates are not evidence that oversight is working. They are ambiguous between
"the model is good" and "the review is theater," and those two readings have opposite implications.
A separate measurement is needed to tell them apart, covered below.

Second, the interface has to make disagreement cheap and agreement at least slightly effortful on
the cases that matter. That is an uncomfortable design goal — it means deliberately adding friction
— and it is why most implementations do not do it.

## What the human sees: evidence beats confidence

The most consequential interface decision is what goes in front of the reviewer.

> **Pattern — Human-in-the-loop:** Oversight is real only when the reviewer sees checkable evidence — the cited source passage, and the criteria with no supporting evidence — rather than a confidence score they can only defer to.

A confidence score is close to useless for oversight. It is a single number on an uncalibrated
scale, it does not tell the reviewer _why_, and it cannot be checked. A reviewer who sees 0.91 has
no way to disagree with 0.91. In practice the score gets treated as a traffic light: high means
approve, low means look harder. That is not review, it is deference with extra steps.

An early version of one of these interfaces shipped a confidence score — a mistake. It
was the easiest thing to surface and it tested well in demonstrations, because a number next to a
recommendation looks like rigour. What the telemetry showed was deference, so it was removed and
replaced with evidence. That reversal is the single most useful design decision in this
area.

Citations are checkable. If the system says the criterion is met and links to the specific clinical
note passage, lab value, claim line or policy paragraph that establishes it, the reviewer can do the
only thing that constitutes real oversight: look at the source and form an independent view. The
interaction changes from _do I trust this model_ to _does this document say what the system claims
it says_. The second question a clinician can answer in fifteen seconds. The first one they cannot
answer at all.

|                                  | Confidence score        | Grounded citation                                         |
| -------------------------------- | ----------------------- | --------------------------------------------------------- |
| Reviewer can verify it           | No                      | Yes, by reading the source                                |
| Failure mode it exposes          | None                    | Fabrication, stale data, wrong patient, misread criterion |
| Reviewer's mental model          | Trust the model         | Check the claim                                           |
| What it does under time pressure | Becomes a traffic light | Becomes a shortcut to the right page                      |
| Audit value                      | Low                     | High — the evidence is the record                         |

Citation design matters as much as the decision to cite. Deep-linking to the exact passage rather
than the document, showing the retrieved text inline rather than behind a click, ordering evidence
by the criterion it supports rather than by retrieval score, and marking which criteria have _no_
supporting evidence — that last one is the highest-value element and the most commonly omitted. A
reviewer needs to see the gap, not just the support.

In the prior authorization work, this was the design center. The system's job was scoped narrowly —
assemble the clinical evidence against the applicable criteria, cite each element to its source, and
state plainly which criteria were not evidenced in the record — with the determination kept out of
it. Turnaround moved from **5 days to 24 hours across 400K annual requests** — and the mechanism was
not that a model decided faster. It was that the reviewer stopped spending most of their time
hunting through a chart for facts, and spent it judging assembled facts instead. The human did not
get removed from the loop. The human got moved to the part of the loop where human judgment is
actually scarce.

<!--
> 🖼 **Figure 1 — Two reviewer screens: rubber stamp and real oversight.** _(image to generate)_
>
> - **Type:** dashboard mock — synthetic data only, labelled illustrative
> - **Shows:** that the same decision can be presented in a way that permits verification or in a
>   way that only permits deference.
> - **Contains:** two side-by-side interface mocks of a prior authorization review screen, both for
>   a synthetic member. Left panel, titled "Rubber stamp": a request header, a large recommendation
>   chip reading "APPROVE", a confidence meter at 0.91, a one-line summary, and two buttons
>   "Approve" / "Deny"; a footer stat reads "median time on case: 8s". Right panel, titled
>   "Reviewable": the same header, then a criteria checklist where each criterion shows its status
>   and an inline quoted passage with document name, date of service and provider type — three
>   criteria marked "evidenced" with the quoted text visible, one marked **"no supporting evidence
>   in record"** and highlighted; below it an "Abstained — routed to senior review" banner on a
>   second example; action row reads "Agree" / "Disagree — one click, reason captured"; footer stat
>   reads "median time on case: 95s · source-open rate 71% — illustrative". A caption strip across
>   the bottom reads "Same model. Different control."
> - **Style:** clean flat UI mock, muted blue and grey tones, one accent colour for the
>   missing-evidence highlight, no real names, no PHI, no vendor logos, legible at 1600px wide,
>   marked "illustrative — synthetic data".
> - **File:** `images/reviewer-screen-rubber-stamp-vs-reviewable.png`
> - **Size:** 1600×900
-->

## Abstention is a first-class behaviour

Most systems are built so that they always produce an answer. This is a mistake, and in regulated
workflows it is an expensive one.

A system that must answer will answer on the cases where the record is incomplete, the patient is
mismatched, the policy version is ambiguous or the presentation is unusual. Those are precisely the
cases where a wrong answer causes harm and where a confident-sounding wrong answer causes the most
harm, because it is the case where the reviewer most needs to be thinking independently and is
instead being anchored.

Abstention took an argument to get in. It reads, to an operational sponsor, like a system
declining to do the job it was funded for. The case for it, worth making again, is that an
abstention is a cheap outcome and a confident wrong answer is an expensive one, and that the
abstention rate turned out to be the most useful upstream data alarm available. It has to be designed
in, which means:

- It is a legitimate output of the model, not an error condition.
- It has its own route — to a senior reviewer, a different queue, or back to the requester for more
  documentation — and that route has an SLA.
- It is measured and reported, because the abstention rate is a leading indicator of data problems
  upstream. A rising abstention rate on a stable model usually means a feed changed.
- It is _rewarded_. If the team's dashboard shows coverage and automation rate, abstention looks
  like failure and will be optimized away. Report abstention next to the error rate it prevents.

The behaviour to aim for is a system that says "I cannot establish this from the record" more
readily than a human would, because its cost of saying so is near zero and its cost of being wrong
is borne by someone else.

## Auto-approve and auto-deny are not symmetric

This is the point most often argued with people who think of this as a threshold-tuning problem.

In utilization management, the two directions of an automated decision have completely different
risk profiles, and treating them as a single decision with a cutoff is a category error.

|                                | Auto-approve                      | Auto-deny                                            |
| ------------------------------ | --------------------------------- | ---------------------------------------------------- |
| Who is harmed by an error      | The payer, financially            | The member, clinically and financially               |
| Reversibility                  | High — recoverable downstream     | Low — appeal burden falls on the member and provider |
| Who notices the error          | Internal audit, eventually        | The member, who may not appeal                       |
| Regulatory exposure            | Moderate                          | Severe, and increasingly specific                    |
| Appropriate automation posture | Automate clean cases aggressively | Do not automate the adverse determination            |

This is the line set and held as approver: automate the approval of cases where the
criteria are clearly met and evidenced, and never automate an adverse determination. It is a
standing condition on any utilization management use case that comes to the board, and it has been
used to decline a design that would have met its business case.

A denial should require a licensed human to look at the evidence, including the evidence the system
says is missing, and own the decision with their credential attached. The system can prepare the
denial — assemble the criteria, cite what is present, state what is absent, draft the rationale —
but the determination is a human act.

This is not merely a compliance stance, though regulators are converging on it. It is a design
stance, and it has a pleasant property: it is also where the operational value is. Most volume in a
prior auth queue is clean. Clearing clean cases fast is what collapses turnaround time. The denials
are a small fraction of volume and a large fraction of risk. Automating the first and not the second
captures almost all the speed at almost none of the exposure.

An objection worth taking seriously: if approvals are automated and denials are not, reviewer
attention concentrates entirely on adverse cases, and that population is harder, more emotionally
costly, and more prone to burnout than a mixed queue. That is real. It argues for staffing and
rotation design alongside the automation, not against the asymmetry.

## Review time budgets

If you do not state how long a review is expected to take, you have not specified the control.

The number is a design input, not an observation. It determines how much evidence you can present,
how it must be ordered, how many criteria can be shown, and whether the reviewer can be expected to
open a source document at all. A review budget of twenty seconds and a review budget of four minutes
produce different systems. Designing for four and staffing for twenty gives you rubber-stamping, and
then the rubber-stamping gets blamed on the reviewers.

So: state the budget per case type. Derive the queue volume and staffing from it. Then measure
actual time-on-case and treat a large gap as a system defect. If reviewers are spending eight
seconds on a case you budgeted ninety for, oversight has quietly stopped and your governance
artifact still says it is happening.

In the risk adjustment work — HCC coding, where the model surfaces candidate conditions with
supporting documentation — the budget was an explicit design input, and it shaped everything
downstream. The work started by sitting with coders. A coder reviewing candidate HCCs needs the
specific document passage, the date of service, the provider type and whether the condition meets
documentation requirements for the encounter. Present that and the review is fast and real. Present
a code and a score and the coder either ignores the tool or accepts everything, and both of those
outcomes are worse than not building it.

## Measuring whether oversight is real

Agreement rate tells you nothing on its own. These are the measurements that do.

- **Disagreement rate, trended, by reviewer.** Not to police reviewers, but because a reviewer whose
  disagreement rate collapses to zero over time is showing you automation bias in progress. A
  healthy system has a stable, non-trivial disagreement rate.
- **Time on case distribution, not the mean.** The mean hides the pile at the floor. The shape of
  the left tail is the rubber-stamping signal.
- **Source-open rate.** What fraction of reviews involved opening at least one cited source. If it
  is near zero, the citations are decoration.
- **Blind re-review on a sample.** Route a random sample of auto-approved and reviewer-approved
  cases to a second reviewer without showing the model output or the first decision. The
  disagreement rate on that sample is the closest thing you have to a true error rate, and it is the
  only measurement that distinguishes "model is good" from "review is theater."
- **Overturn rate on appeal, split by whether the decision was model-assisted.** This is the
  downstream truth and it is often available in systems you already have.
- **Abstention rate and what happened to abstained cases.** Including how long they sat.
- **Reviewer-reported friction.** Ask the reviewers what the tool makes hard. They know, and they
  are rarely asked, because the tool's sponsor does not want the answer.

The blind re-review is the one most organizations skip and the one most worth keeping if only one
survives. It belongs as a standing sample rather than an audit exercise, and the capacity it
consumes has to be protected in every planning cycle. It is the measurement that corrected a
threshold set too loosely, and it costs a few percent of review throughput to have an error rate
that can be defended rather than asserted.

In the FWA work a related discipline drove the result: the team optimized
against investigator hours rather than alert volume. False positives fell **22%** and recoveries
rose to **$4M annually**. That happened because the measurement was anchored to what the human in
the loop actually experiences — their time — rather than to the model's output.

## What this position costs

Specifying the interface properly is more expensive than asserting oversight, and the cost lands in
places that are hard to defend in a budget review.

You spend engineering effort on citation plumbing and evidence layout rather than on model quality.
You hold back automation in the direction where automation would save the most money. You
deliberately add friction. You spend review capacity on blind re-review that produces no throughput.
And you generate a number — the true error rate — that your organization may prefer not to have,
because once it exists somebody has to own it. Better to hold a number that can be defended than an
assertion that cannot.

The alternative is cheaper right up until the audit, the regulator, or the member who was denied by
a system that technically had a human in the loop. At that point the question will not be whether
your policy promised oversight. It will be whether you can show, from logs, what the reviewer saw,
how long they had, and what would have happened if they had disagreed.

If you cannot answer those three questions about your own system today, you do not have a human in
the loop. You have a human near it.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
