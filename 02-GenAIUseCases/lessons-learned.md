# What Actually Decided Outcomes Across 25+ GenAI Capabilities

**Almost nothing that decided success in this portfolio was a model decision. It was retrieval
quality, eval discipline, source-system access, and whether a clinician trusted the output enough to
click into it.**

This is the file worth reading before starting. It covers what worked, what did not, and the calls
that went wrong early and were corrected. The numbers quoted here are career outcomes from delivery
with client teams. The judgments are drawn from that work.

> **Provenance.** These are career outcomes delivered with teams at client organizations. Clients
> are anonymous by design. Nothing here reproduces client systems, proprietary code, or PHI.

The seat these lessons come from: ownership of the enterprise AI investment portfolio for three
payer and provider organizations, direction of a 40-person global organization through four
direct-report leads on a $12M annual budget, and the chair of the design-review and Responsible AI
approval boards that every one of these capabilities passed through. That role meant sitting in the
design reviews, writing parts of the early code, hiring and promoting the leads who ran the delivery
teams, and reporting portfolio performance and risk posture to the executive committee every
quarter. What follows is what the next person taking that seat should know.

## The short version

| Lesson                                                                         | Where it showed up                                                                                               |
| ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| Retrieval quality, not model choice, decides most outcomes                     | Criteria chunking in [prior auth](prior-authorization.md) moved determination agreement more than any model swap |
| The eval set is the product                                                    | 1,200 dual-adjudicated prior auth cases; coder-adjudicated HCC gold set                                          |
| Clinician trust comes from citations and abstention, not accuracy claims       | Nurse adoption rose when the system started saying "insufficient evidence"                                       |
| Unstructured-to-structured beats chat for ROI                                  | Prior auth, HCC evidence linking, HEDIS supplemental data                                                        |
| Pilots die on integration and change management, not model quality             | Three nameable pilots that worked and never shipped                                                              |
| Source-system access and permissions are the hardest part of a payer programme | ACL-aware retrieval in [assistants](enterprise-ai-assistants.md); 10-week waits for read access                  |
| Measure against a real pre-AI baseline or the number means nothing             | 25% deflection survived audit because the baseline was topic-matched                                             |
| Cost discipline has to start at design, not after the invoice                  | 40% run-rate reduction, roughly $400K a year                                                                     |
| Governance done once, tiered properly, is an accelerator                       | Approval time 12 weeks to 3                                                                                      |

## Retrieval quality, not model choice, decides most outcomes

The most common question asked is which model. It is nearly always the wrong question.

In [prior authorization](prior-authorization.md), the change that moved criteria determination
agreement most was chunking medical policy on criteria boundaries instead of token windows. Second
was adding BM25 alongside dense retrieval, because a policy lookup is half exact-identifier match
and half clinical paraphrase. Third was pinning policy version to date of service. Model selection
was somewhere below all of those, and the gap was not close.

This generalizes. If retrieval hands the model the wrong passage, no model saves you; it just writes
a more fluent wrong answer. If retrieval hands it the right passage, a mid-tier model usually
suffices — which is also what made model tiering viable and took **AI platform run-rate cost down
40%, roughly $400K a year**.

The uncomfortable corollary: most of the work is unglamorous. Document classification. OCR quality
on faxed scans. Chunking strategy. Metadata. Version pinning. Deduplication. Teams would rather
evaluate models, because that feels like AI work and produces a slide.

**What to do differently.** Budget retrieval engineering as its own workstream with its own
eval, from day one, instead of treating it as plumbing underneath the model work.

## The eval set is the product

The highest-value artifact in the prior auth programme was not the system. It was 1,200 historical
cases, stratified by service line and complexity, each adjudicated by two clinical reviewers with a
third resolving disagreement. It took weeks of expensive clinical time, the spend had to be defended
to a sponsor before it had bought anything, and it was the best money the programme spent.

Without it you cannot tell improvement from drift, you cannot defend a claim to a medical director,
and you cannot ship a model change safely. With it, every release is a measured decision.

Three rules now treated as non-negotiable.

**Freeze it before the build.** An eval written after the system describes what the system does. One
team built, then wrote an eval, then reported 94% agreement, and the number meant nothing because
the eval had been shaped by the implementation.

**Measure inter-rater agreement on your own gold set.** On the HCC work, certified coders disagreed
with each other more than anyone expected. That was uncomfortable and essential: it set a realistic
ceiling and stopped the programme chasing an accuracy target no human panel could hit.

**Never report one headline number.** Report per-criterion agreement, abstention calibration,
citation accuracy, and cohort-differential behaviour separately. An aggregate accuracy figure in a
clinical workflow hides the failure modes that matter and invites exactly the wrong comparison.

## Clinician trust is earned through citations and abstention, not accuracy claims

An accuracy number has never once changed a clinician's mind. Not in a design review, not in a
steering committee.

What changed minds was two behaviours. First, every assertion resolves to the exact text that
supports it — the policy clause, the progress note span, the lab result with its date. Nurses did
not click through most of the time. They clicked when an answer surprised them, and knowing they
could is what made the rest usable. Second, the system says "insufficient evidence" and means it.

Abstention was the harder sell internally. Engineers see a declined answer as a miss and want to
drive coverage up. Clinicians see it as the system being honest about its limits, and once they
learned it would decline, they started trusting the cases where it spoke. The programme deliberately
traded coverage for precision and it was the right trade every time.

The corollary on the compliance side: lead with auditability, not throughput. The initial reaction
to an AI prior auth project was alarm, reasonably. What turned compliance into the strongest ally
was demonstrating that the system produces a better evidence trail than a nurse working from a PDF
and her own notes.

## Unstructured-to-structured beats chat for ROI

Every programme in view started with a chat interface, because chat demos beautifully to an
executive audience. The returns are mostly somewhere else.

The money is in taking a document and producing a structured, cited, reviewable object that attaches
to a transaction with a cycle time and a cost per touch. Prior auth criteria worksheets. HCC
evidence packets. HEDIS supplemental data facts extracted from faxed results. FWA case narratives.
Each one plugs into a workflow that already has a queue, an owner, an SLA and a per-unit cost, so
the business case computes itself and the measurement is unambiguous.

Chat has real value — 6,000 users and 25% deflection is not nothing — but it took longer to measure
honestly and the value is diffuse. If only one thing can be funded, fund the one with a cycle time.

**The sharpest version of this lesson:** a GenAI capability embedded in an existing system of
record, where the user does not experience it as "using AI", outperforms a standalone tool with
better underlying quality. Adoption is a function of friction, and a new tab is friction.

## Pilots die on integration and change management, not model quality

Three pilots demonstrated genuine capability and never reached production. None failed on model
performance.

One failed because the output needed to land in the utilization management system and the vendor's
integration path required a release cycle nobody had budgeted. One failed because the team that
would use it was mid-reorganization and had no capacity to change how they worked. One failed
because the business owner who sponsored it left and nobody inherited the metric.

What changed as a result:

- **No pilot starts without an identified integration path and a named owner of the target
  workflow.** Not a sponsor of the pilot, the owner of the workflow it changes.
- **Every pilot has a kill date.** A pilot with no decision date becomes a permanent cost centre and
  a permanent excuse.
- **The training, the workflow redesign and the quality-monitoring runbook are deliverables**, in
  the plan, with effort attached. Treating change management as something that happens after go-live
  is how good systems go unused.
- **Build into the system of record, not beside it.** Covered above, and it is the single best
  predictor of adoption there is.

## The hardest part of a payer GenAI programme is source access and permissions

The schedule risk in these programmes is almost never modelling. It is getting a service principal
with read access to the clinical document store, with the right data classification, through the
right security review, with the right HIPAA agreements, from a team that has forty other requests.

Ten weeks have gone to access provisioning on a build that took six. Plan for it, start it before
the kick-off, and track it as the critical path it actually is. Raising it directly with the
client's security leadership at programme start is what moves it, because a delivery lead chasing it
from inside a project plan does not.

Permissions are harder than access, and the [assistant work](enterprise-ai-assistants.md) is where
this bit hardest. A retrieval system that does not respect source ACLs is a data leak with a
friendly interface. The requirements are: authorization evaluated at query time against the caller,
filtering inside the search rather than after it, ACL freshness as a monitored SLO, and deletion
that propagates to embeddings and derived summaries. Retrofitting any of that is close to a rewrite,
which is why the authorization filter had to live in one shared retrieval service rather than in
each application.

A related call worth making again: exclude sensitive content by classification at ingestion, not
merely by permissioning it. If the ACL filter ever fails, PHI and HR case files should not be in the
index to leak.

## Measure against a real pre-AI baseline or the number means nothing

The 25% ticket deflection figure survived scrutiny because of how it was measured: ticket volume by
category for the same population in the same seasonal window before launch, minus conversations
followed by a ticket from the same user on the same topic within 48 hours, with units not yet live
acting as a comparison group during a staged rollout.

That follow-up correction alone cut the raw number materially. The naive measurement — conversations
divided by historical ticket volume — would have produced something two to three times larger and
indefensible.

Same discipline on turnaround. The 5-day to 24-hour figure is a median on comparable service-line
mix, and p90 was reported alongside it, because a good median with a terrible tail is still a
patient waiting and still an appeal in the making.

Three habits worth stealing:

- **Require a baseline at intake.** No baseline, no funding. An improvement claim without a
  pre-measured baseline is unfalsifiable, which is the same as worthless.
- **Report the tail, not just the median.** The tail is what generates complaints, appeals and
  regulatory attention.
- **Say what the number does not mean.** A deflected ticket is not a solved problem. Some users got
  a wrong answer and acted on it; some gave up without filing, which looks identical to deflection
  in the data and is its opposite. Stating that up front is what makes the rest of your numbers
  credible.

## Governance done once, tiered properly, is an accelerator

The framework described below was built here and is applied by the board chaired here, and the
counterintuitive result from the whole programme is this: adding formal Responsible AI governance
made delivery faster, not slower. **Approval time went from roughly 12 weeks to 3**, and **25+
capabilities** reached production under it.

The mechanism is simple. Before, every use case was treated as maximally risky and each team rebuilt
the same controls while a committee asked the same questions from scratch. After, use cases were
tiered on day one across decision impact, data sensitivity and autonomy. Low-tier work ran against
pre-approved patterns. High-tier work got full board review, clinical validation and enhanced
monitoring, and that scrutiny was available because it was not being wasted on the low-tier work.
Evidence was reused across use cases, and one implementation produced artifacts for several audits
at once because controls mapped to NIST AI RMF, ISO/IEC 42001, HTI-1 and HIPAA together.

The framework is in [`../01-ResponsibleAI/`](../01-ResponsibleAI/).

## What went wrong

**The value lived in better process, not AI, more than first assumed.** In prior auth, Da Vinci
CRD stops unnecessary authorization requests and DTR stops incomplete ones. Those are standards
work, not AI, and they removed volume that AI would otherwise have been reviewing. The AI work was
initially scoped as the whole answer. The combination produced the result; the AI alone would have
produced a faster version of a process that should have been smaller.

**An aggregate accuracy number ran too long before being broken out.** It hid a service line where
performance was materially worse. Per-stratum reporting from the start would have caught it in weeks
instead of months.

**More content was expected to make the assistant better.** It made it worse. Near-duplicate and
superseded documents competed for the same queries, and answers degraded as the corpus grew. The fix
was supersession metadata, deduplication and recency weighting — and removing content. Nobody plans
for this and everybody hits it.

**The baseline process was not instrumented deeply enough before design.** The prior auth programme
went in expecting to speed up clinical review and found most of the 5 days sitting in the
pend-and-reask loop. The eventual fix, making the system name the exact missing criterion in the
provider's language, was cheap and high-impact, and could have been the starting point.

**The first use case was staffed too thin on domain expertise.** Mostly engineers, with a clinical
informaticist part time. The engineering was good and the extraction targets were subtly wrong for
weeks, because nobody on the team read charts for a living. A domain specialist now sits on the team
full time from day one, as a staffing condition, not a preference.

**Cost was treated as a post-launch concern on the first use case.** It is a design concern. Model
tiering by step rather than by request, token budgeting, caching, and per-use-case unit-cost
reporting should be in the first architecture, not the optimization pass. Retrofitting them after a
finance conversation is more work than building them in.

## Starting a payer GenAI programme tomorrow

1. **Fund the governed semantic layer and the data access work first.** Not AI, and it will be
   underfunded for exactly that reason. Everything downstream gets cheaper.
2. **Stand up tiered governance before the first use case**, not after the first scare.
3. **Pick one unstructured-to-structured use case with a cycle time** and an executive who owns the
   metric. Prior auth, FWA, or supplemental clinical data.
4. **Build the eval set before the system**, with the domain experts who will judge the output.
5. **Build the shared retrieval service with ACL enforcement and hybrid search once**, for everyone.
6. **Instrument the pre-AI baseline** before changing anything.
7. **Design the human-in-the-loop workflow with the people who are in the loop.** They will tell you
   where abstention belongs, and they are right.
8. **Put cost per unit of work on the same dashboard as quality** from the first week.

As a sequence rather than a list, with the dependencies that make the order matter:

```mermaid
gantt
    title Sequencing a payer GenAI programme, relative order not a committed schedule
    dateFormat YYYY-MM-DD
    axisFormat %b
    todayMarker off
    section Foundations, not AI projects
    Governed semantic layer and source access :done, f1, 2024-01-01, 180d
    Tiered Responsible AI governance          :done, f2, 2024-01-01, 90d
    section First capability
    Instrument the pre-AI baseline            :b1, 2024-02-01, 60d
    Frozen eval set, built with domain experts :b2, 2024-03-01, 60d
    One use case with a cycle time            :crit, b3, 2024-04-01, 150d
    section Shared platform
    Retrieval service, ACL and hybrid search  :p1, 2024-04-01, 120d
    Unit cost beside the quality SLA          :p2, 2024-04-01, 120d
    section Only on a named use case
    Graph, with a named ontology owner        :g1, 2024-10-01, 120d
```

The bars are relative sequence, not a schedule. What the picture is for is the two things that start
before anything else and get funded as data work rather than as AI.

## Related

- [Prior authorization](prior-authorization.md)
- [Fraud, waste and abuse](fraud-waste-abuse.md)
- [Risk adjustment and HCC](risk-adjustment-and-hcc.md)
- [HEDIS and CMS Stars](hedis-and-stars-quality.md)
- [Enterprise AI assistants](enterprise-ai-assistants.md)
- [RAG or GraphRAG, and when to use neither](rag-vs-graphrag.md)
- [Responsible AI governance framework](../01-ResponsibleAI/)

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
