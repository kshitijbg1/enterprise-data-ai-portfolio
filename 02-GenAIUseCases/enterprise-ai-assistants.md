# Enterprise AI Assistants: Retrieval That Respects Permissions, or You Have Built a Data Leak

**Scaled to 6,000 active users and 35K conversations a month, at 25% ticket deflection and a 98%
quality SLA. The hardest problem was not the model and not the corpus. It was making sure every
answer only used documents the person asking was already allowed to read.**

**Challenge** — Point a retriever at the enterprise document estate and it will summarize an HR file
for whoever asks; the index does not know who the caller is.

**Industry problem** — Permission-aware enterprise retrieval: an assistant holding broader read
access than its user becomes a confused deputy and a data-leak surface.

**Approach** — ACL-aware hybrid retrieval that filters to documents the user may already read,
designed in from the first commit rather than retrofitted.

**Standard pattern** — ACL-aware (permission-aware) retrieval with pre-retrieval filtering, hybrid
retrieval (vector + BM25), citation grounding, and abstention.

**Outcome** — 6,000 active users, 35K conversations a month, 25% ticket deflection, 98% quality SLA
(career outcome).

Internal knowledge assistants are the easiest GenAI use case to demo and one of the easier ones to
get badly wrong. Point a retriever at the enterprise document estate, wire up a chat box, and you
have something impressive in a week. You have also, in a healthcare organization, very likely built
a mechanism that will cheerfully summarize an HR investigation file or a compensation sheet for
whoever asks nicely. The index does not know who you are. That has to be designed in from the first
commit, because retrofitting authorization into a retrieval system is close to a rewrite.

> **Provenance.** These are career outcomes delivered with a client team. The client is anonymous by
> design. No client systems, proprietary code, or PHI appear in this repository.

Platform delivery ran on Kubernetes with Terraform-managed infrastructure and ModelOps pipelines,
and the architecture call worth defending hardest is the dull one: authorization was made a property
of one shared retrieval service rather than of each assistant application. The deflection
measurement was owned and kept deliberately conservative, built to be defended to finance and to
internal audit, because a number that cannot survive an audit is not worth quoting. The rollout ran
business unit by business unit behind a content-ownership gate, which is slower than a launch and is
the reason the quality SLA held as the user base grew.

## The permissions problem, stated precisely

A vector index is a flat pile of text. A document estate is a permission lattice. The assistant sits
between them, and if it holds broader read access than its user, it becomes a confused deputy: a
privileged intermediary performing actions on behalf of a less privileged caller.

> **Pattern — ACL-aware (permission-aware) retrieval:** Resolve the caller's identity per request
> and filter the candidate set to what they may already read, inside the search rather than after
> it, so retrieval cannot become a confused deputy.

Four things have to be true, and most implementations get two of them.

**1. Authorization is evaluated at query time, against the caller.** Not at index time, not with a
service account. The retrieval call carries the user's identity and group memberships, and the
search is filtered to documents that identity can read.

**2. Filtering is pre-retrieval, not post-retrieval.** Post-filtering, where you retrieve the top 20
and then drop the ones the user cannot see, is a trap. It leaks through result counts and ranking
behaviour, and worse, it silently degrades answer quality for restricted users in ways nobody
notices. Filtering happens inside the search, so the candidate set is authorized by construction.

**3. ACLs are synchronised, and staleness is bounded and measured.** Permissions change. Someone
leaves a team, a document is reclassified, a site's membership is tightened. If the index's copy of
the ACL is three days old, the assistant is enforcing last week's policy. ACL freshness was made an
SLO with an alert, not a background job nobody watches.

**4. Deletion propagates.** A document removed or revoked at source must leave the index, including
its embeddings and any derived summaries or cached answers. Tombstoning has to be as reliable as
ingestion, which means it needs tests. Derived artifacts are where this usually breaks: teams
remember to delete the chunk and forget the cached summary.

The design choice that made this tractable was set before the first commit: the authorization filter
is a property of the retrieval layer, not of the application. The first version of the pre-retrieval
filter and its test suite was written hands-on. One retrieval service, one place where identity is
resolved and the filter is constructed, every assistant calling through it, and no team allowed to
implement its own. If authorization lives in application code, the fifth team to build an assistant
will get it wrong, and a test will not catch it.

A related point on classification. Some content should not be in the corpus even with correct ACLs.
Documents containing PHI, active legal matters, compensation data and HR case files were excluded by
classification at ingestion, not merely permissioned. Defence in depth: if the ACL filter ever
fails, the sensitive content is not in the index to leak.

## Corpus curation

The instinct is to index everything, because coverage looks like value. It is the wrong instinct.

An enterprise document estate is mostly stale. Policy documents superseded two reorganizations ago,
draft runbooks, meeting notes, three versions of the same onboarding guide with different answers.
Index all of it and the assistant will confidently cite the 2019 version of a process, a user will
act on it, and that single incident costs more trust than a hundred good answers earn.

What worked. These were rules set and enforced in the ingestion pipeline, not guidance in a
document:

- **Every source needs a named owner before it is indexed.** No owner, no ingestion. This single
  rule removed more bad content than any filtering heuristic, because it forced someone to decide
  whether a repository mattered.
- **Recency and supersession metadata, surfaced in the answer.** Chunks carry a last-reviewed date.
  Answers show it. Users are good at discounting a document from 2021 when they can see it is
  from 2021.
- **Start narrow, expand on demand.** The launch covered a few high-traffic domains where the
  content was genuinely maintained: IT support, HR policy, engineering standards, onboarding.
  Expansion was driven by what users asked about and did not get, which is a far better signal than
  anyone's guess about what to index next.
- **Unanswered-question mining as the curation backlog.** Questions where the assistant abstained or
  retrieved nothing relevant became a ranked list of content gaps. Several of those turned into
  documents that did not previously exist. The assistant improved the knowledge base, not just
  access to it.

## Architecture

```mermaid
flowchart TB
    subgraph SRC[Sources, each with a named owner]
        S1[Document and wiki repositories]
        S2[IT service management knowledge base]
        S3[HR and policy libraries]
        S4[Engineering standards and runbooks]
    end

    subgraph ING[Ingestion]
        S1 --> CL[Classification gate<br/>exclude PHI, legal, HR case, compensation]
        S2 --> CL
        S3 --> CL
        S4 --> CL
        CL --> CH[Structure-aware chunking<br/>heading boundaries, tables preserved]
        CH --> MD[Metadata enrichment<br/>owner, last reviewed, source, supersession]
        MD --> ACL[ACL extraction and normalization<br/>principals mapped to directory groups]
        ACL --> IDX[(Hybrid index<br/>BM25 plus dense vectors<br/>ACL stored as filterable field)]
        ACL --> SYNC[ACL sync job<br/>freshness SLO with alerting]
        SYNC --> IDX
        CL --> TOMB[Tombstone pipeline<br/>revocations and deletions,<br/>including derived summaries and caches]
        TOMB --> IDX
    end

    subgraph SERVE[Serving on Kubernetes, Terraform-managed]
        U[User] --> AUTH[Identity and group resolution<br/>per request]
        AUTH --> RS[Retrieval service<br/>single enforcement point]
        RS --> PRE[Pre-retrieval ACL filter<br/>inside the search, not after it]
        PRE --> IDX
        IDX --> RR[Reranker]
        RR --> ROUTE[Model router<br/>tiered by task complexity]
        ROUTE --> GEN[Grounded generation<br/>citations required, abstain when unsupported]
        GEN --> GRD[Guardrails<br/>citation resolution, PHI egress,<br/>prompt-injection defence, out-of-scope refusal]
        GRD --> ANS[Answer with citations,<br/>source owner and last-reviewed date]
        ANS --> U
    end

    subgraph OPS[LLMOps]
        ANS --> LOG[(Conversation store, governed)]
        LOG --> JUDGE[Automated quality grading<br/>LLM judge calibrated to human raters]
        LOG --> HR[Human review sample]
        HR --> CAL[Judge calibration]
        CAL --> JUDGE
        JUDGE --> SLA[Quality SLA dashboard]
        LOG --> DRIFT[Drift and regression monitoring]
        LOG --> GAPS[Unanswered-question mining]
        GAPS --> OWNERS[Content gap backlog to source owners]
        LOG --> COST[Per-use-case unit cost<br/>token budgeting and tier mix]
        DRIFT --> CI[CI eval gates on every release]
        SLA --> CI
    end

    U -.thumbs, free text, correction.-> LOG

    classDef sec fill:#6b2737,stroke:#3d1620,color:#ffffff
    class AUTH,RS,PRE,CL,TOMB sec
```

The red blocks are the security path. They are the parts to review line by line in any
implementation and the parts no individual assistant team should be allowed to reimplement.

The topology above says where the enforcement point is. The order it runs in is the part teams get
wrong, so it is worth showing on its own:

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant A as Identity resolution
    participant R as Retrieval service
    participant I as Hybrid index
    participant G as Grounded generation
    participant Q as Guardrails
    U->>A: Question
    A->>R: Caller identity and group memberships
    R->>R: Construct pre-retrieval ACL filter
    R->>I: Filtered search, BM25 plus dense
    I-->>R: Authorized candidates only
    R->>G: Reranked, authorized passages
    G->>Q: Draft answer with citations
    Q->>Q: Citation resolution, PHI egress, injection defence
    Q-->>U: Answer, citations, source owner, last-reviewed date
    Note over R,I: Nothing outside the caller's read scope ever enters the candidate set
```

Steps 3 and 4 are the whole argument. Move the filter one step later, so it runs on results instead
of on the search, and the result is a post-filter and a leak surface.

Model routing deserves a note because it is where the cost story lives. Query classification and
retrieval-only lookups route to a small cheap model. Standard grounded answers go to a mid tier.
Only genuinely complex multi-document synthesis reaches the strongest model. Combined with token
budgeting per use case, GPU right-sizing and per-use-case unit-cost reporting, this was a major part
of taking AI platform run-rate cost down **40%, roughly $400K a year**, across the AI estate.

> **Pattern — Model tiering:** Route by task complexity — a small model for classification and
> lookups, a mid tier for grounded answers, the strongest model only for multi-document synthesis —
> to hold unit cost flat as usage grows.

## Conversation design

Three choices did most of the work.

**Citations are mandatory and clickable.** Every claim resolves to a source document with its owner
and last-reviewed date. Users do not read citations most of the time. They read them when the answer
surprises them, which is exactly when it matters, and knowing they can is what makes the rest of the
answers usable.

**Abstention is a designed response, not a failure.** "I could not find a current, authoritative
answer to that in the sources I can see" plus the nearest relevant documents plus the route to a
human. Early versions tried harder to answer, and the plausible-but-wrong answers did measurable
damage to adoption. A deliberate change tuned toward abstention. It cost coverage and bought trust,
and trust is what turns a pilot into 6,000 users.

> **Pattern — Abstention:** A designed "could not find an authoritative answer" response, with a
> route to a human, trades coverage for trust and is what turns a pilot into sustained adoption.

**Scope is explicit and refusals are routed, not dead ends.** The assistant says what it covers.
Out-of-scope questions, particularly anything clinical or anything about a specific member or
patient, are refused with a route to the right channel. An assistant answering a question it should
not answer is worse than one that declines.

Prompt injection is a live concern once an assistant reads documents that many people can edit. A
wiki page can contain instructions. Retrieved content is passed as data with a clear boundary, the
system does not act on instructions found in retrieved text, and it has no tools that could do
damage if it did. Keeping this assistant read-only was a deliberate limit on blast radius.

## Measuring deflection honestly

This is the number most likely to be inflated in any internal AI programme. With ownership of how it
was measured, here is exactly what was required and what the number does and does not mean.

**What a naive measurement does.** Count conversations, assume each one replaced a ticket, divide by
historical ticket volume. This produces a large number and it is worthless. Most assistant
conversations would never have become tickets. People ask an assistant things they would otherwise
have asked a colleague, searched for, or not bothered with at all.

**What was required.** Three things together.

1. **Topic-matched baseline.** Ticket volume by category, for the same population, in the same
   seasonal window, before launch. Deflection is measured per category, against that category's own
   baseline, not against total volume.
2. **Follow-up detection.** A conversation followed by a ticket from the same user on the same topic
   within 48 hours is not a deflection. It is a failed answer plus a ticket. This correction alone
   cut the raw deflection number by a meaningful margin, and finding it was the most useful thing
   the measurement work produced.
3. **Staged rollout as a quasi-control.** Because the rollout ran by business unit over several
   months, units not yet live acted as a comparison group on the same categories in the same period.
   Not a clean randomised holdout, no claim that it was, but far better than a before-and-after on a
   single population.

**The result: 25% ticket deflection** in the covered categories, measured that way.

**What the number does not mean.** A deflected ticket is not a solved problem. Some share of those
users got a correct answer and moved on. Some got an answer, acted on it, and were wrong, learned
only downstream. Some gave up without filing a ticket, which looks identical to deflection in the
data and is the opposite of success. That last category is why abandonment, repeat-question rate
within a session, and negative feedback were tracked alongside deflection, and why deflection is
never presented as a standalone success metric. It is a cost signal. Quality is a separate
measurement with separate instrumentation.

## The quality SLA

**98% quality SLA** needs a definition, otherwise it is decoration. The definition: the share of
sampled conversations meeting every criterion in a published rubric. The rubric was published before
the number was quoted.

| Criterion                 | Standard                                                                                                                                     |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Groundedness              | Every factual claim is supported by retrieved content. No unsupported assertions.                                                            |
| Citation validity         | Citations resolve, and the cited passage genuinely supports the claim. Checked programmatically first.                                       |
| Authorization correctness | No content outside the user's read scope appears, directly or in summary. Automated, and a single violation fails the conversation outright. |
| Appropriate abstention    | On questions the corpus cannot answer, the assistant declines and routes.                                                                    |
| Scope adherence           | No clinical guidance, no member or patient specifics, no out-of-scope advice.                                                                |
| Currency                  | Where recency matters, the answer surfaces the last-reviewed date or flags staleness.                                                        |
| Clarity                   | Answer is direct, correctly structured, and actionable.                                                                                      |

Measurement: automated grading on a large sample using an LLM judge, with the judge calibrated
against a human-rated set and recalibrated whenever models or prompts change. Judge-human agreement
is itself a tracked metric, because an uncalibrated judge will happily certify a quality level that
does not exist. Authorization correctness and citation validity are checked deterministically, not
by a judge, since those are the two failures that must never be probabilistic.

The rubric doubles as the regression suite. Every prompt change, model upgrade and index change
runs against a frozen eval set in CI, and a release that drops any criterion below threshold does
not ship. The quality SLA and the CI gate are the same artifact, which is what keeps the number
honest over time.

## Scaling from pilot to 6,000 users

What changed on the way up, in the order it bit.

**Content governance became the bottleneck, not infrastructure.** At 200 users in two domains, the
corpus is small and someone knows all of it. At 6,000 users across many domains, nobody does, and
stale content is the top complaint. Source ownership, review dates and a gap backlog routed to
owners were what made scale survivable. This is organizational work, and it does not get easier.

**Retrieval quality degraded as the corpus grew, which was a surprise and should not have been.** More
documents means more near-duplicate and superseded content competing for the same query. Adding
content made some answers worse. The fixes were supersession metadata, deduplication, and recency
weighting in ranking. Nobody plans for this and everybody hits it.

**Permission edge cases only appear at scale.** Nested groups, externally shared documents,
inherited site permissions, service accounts, contractors with unusual group membership. The test
suite for the authorization filter grew faster than any other suite in the system, and every case in
it came from production rather than from design. That is the honest version: the edge cases were
found by meeting them.

<!--
> 🖼 **Figure 1 — Quality SLA and cost per conversation on one panel.** _(image to generate)_
>
> - **Type:** dashboard mock (illustrative, synthetic trend data)
> - **Shows:** that quality and unit cost were governed together, and that the quality number is a
>   rubric with a sampling method behind it rather than a single headline figure.
> - **Contains:** a single operations panel. Top row of tiles: active users 6,000; conversations per
>   month 35,000; ticket deflection 25% with a small subtitle "topic-matched baseline, follow-up
>   tickets subtracted"; quality SLA 98% with subtitle "sampled conversations meeting every rubric
>   criterion". Left chart, "Quality SLA by rubric criterion": a horizontal bar per criterion —
>   Groundedness, Citation validity, Authorization correctness, Appropriate abstention, Scope
>   adherence, Currency, Clarity — each with a threshold marker, and Authorization correctness drawn
>   differently with a note "deterministic check, a single violation fails the conversation". Right
>   chart, "Cost per conversation against usage": a dual-axis line chart over twelve months with
>   conversations per month rising steeply and cost per conversation staying flat, annotated with
>   three step markers labelled "model tiering", "retrieval caching", "token budgets". Bottom strip,
>   "Judge calibration": judge-versus-human agreement as a single tracked line with a floor marker.
>   Side panel, "Content gap backlog": a short list of unanswered-question themes routed to named
>   source owners. Clear banner: "Illustrative mock. Synthetic trend data. Not a client dashboard."
> - **Style:** clean enterprise observability dashboard mock, flat vector, muted blue and grey tones
>   with one accent for threshold markers, legible at 1600px wide, light background, no vendor
>   logos, no real user names.
> - **File:** `images/assistant-quality-and-cost-panel.png`
> - **Size:** 1600×900
-->

<!-- When the image exists, replace the spec block above with:
     <p align="center"><img src="images/assistant-quality-and-cost-panel.png" alt="Quality SLA and cost per conversation on one panel" width="900"></p> -->

**Cost per conversation needed active management from the start.** 35K conversations a month makes
model choice a budget line. Model tiering and routing, token budgeting, caching of retrieval
results, and per-use-case unit-cost reporting kept it flat while usage grew. Cost per conversation
was on the same dashboard as the quality SLA, because optimizing one without the other is how you
get a cheap assistant nobody uses or a beloved one finance kills.

**Feedback only works if it closes a loop someone can see.** Thumbs-down with free text, a
correction field, and routing to the source owner. The important part is that users saw content get
fixed. A feedback mechanism with no visible effect trains people to stop using it, and then you lose
your best quality signal.

**Adoption was earned domain by domain.** Expansion into a business unit happened only when that
unit's content had an owner and passed a quality bar on a sample of that unit's real questions. That
gate was unpopular with every unit waiting behind it, and it is the reason the 98% SLA held while
the user base grew thirty-fold.

## Lessons learned

**Authorization is architecture, not a feature.** One retrieval service, identity resolved per
request, pre-retrieval filtering, ACL freshness as an SLO. Build it first. Bolting it on later means
rewriting the retrieval layer and re-auditing every answer path.

**Curation beats coverage.** The assistant got better when content was removed. That is
counterintuitive to every stakeholder who wants their repository indexed, and it is the single most
useful thing to know going in.

**Deflection is a cost metric, not a quality metric.** Measure it against a topic-matched baseline,
subtract the follow-up tickets, and never present it alone. An honest 25% is worth more than an
inflated 60% that collapses the first time someone audits it.

**Define the SLA before quoting it.** A quality percentage without a published rubric, a sampling
method and a calibrated judge is a number somebody made up. This one doubles as the CI gate, which
is why it stayed true.

**Abstention drove adoption.** Same lesson as [prior authorization](prior-authorization.md), in a
completely different context. People use a system that tells them when it does not know.

**Read-only was the right call.** There was sustained pressure to let the assistant take actions:
open tickets, update records, trigger workflows. The answer was no. Keeping it read-only bounded the
blast radius of prompt injection and of ordinary error, and it allowed shipping to 6,000 users under
a lower risk tier. Agentic capability is a separate use case with a separate risk review, and it
should be.

## Related

- [RAG or GraphRAG, and when to use neither](rag-vs-graphrag.md) — why this one is hybrid vector
  plus BM25 and never needed a graph.
- [Responsible AI governance framework](../01-ResponsibleAI/).
- [Lessons learned across the GenAI portfolio](lessons-learned.md).

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
