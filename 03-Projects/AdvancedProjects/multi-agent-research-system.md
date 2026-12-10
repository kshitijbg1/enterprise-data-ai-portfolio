# Multi-Agent Investment Research: The Hard Part Is Verification

**An orchestrator fanning out to specialist researchers is easy to build and easy to make look
impressive. The thing that decides whether it is useful is a verification pass on every claim, and
adding more researchers makes that problem worse, not better.**

**Challenge** — Make a fan-out research system trustworthy, where the synthesis step cannot tell a well-sourced claim from a well-phrased one.

**Industry problem** — Adding researchers scales the volume of claims, not the share that are actually supported, so an impressive-looking report can rest on fabricated citations and wrong numbers no reader can see.

**Approach** — Produce a claim list with source and span, verify every claim independently against the cited source, record dropped claims as dropped, and surface genuine disagreement instead of resolving it silently.

**Standard pattern** — Orchestrator-worker fan-out, a shared source cache, evaluator-optimizer verification, model tiering across roles, and structured output.

**Outcome** — Deterministic checks catch fabricated citations and number mismatches for free, the marginal budget buys verification over more researchers, and the structure transfers directly to clinical evidence synthesis. (reference design)

**This is a research and learning build on public data. It is not investment advice, it produces no
recommendations to act on, and it is not connected to any brokerage, account or trading
system.**

Investment research is a near-ideal test bed for multi-agent synthesis: the
sources are numerous and messy, they genuinely disagree, the numbers are checkable against filings,
and the failure mode — a confident claim with no basis — is obvious once you look for it. The same
structure applies directly to the healthcare research problems that matter here, which is where it
goes in the end.

> **Provenance.** Independent research build on public filings and public market data. No client
> systems, proprietary code, or PHI. It runs read-only, under the
> [safety posture](README.md#the-safety-posture-stated-once) in this folder's README. Nothing here
> is investment advice.

All of it was built first-hand — orchestrator, specialist researchers, shared cache and verifier —
and the verifier is the part written by hand and then rewritten twice. The first version checked
whether a claim looked sourced. The second checked whether the cited span existed. Only the third
checked whether the span actually supported the claim, and that is the one that started dropping
claims. A non-healthcare domain was chosen on purpose: somewhere being wrong would not matter, with
numbers checkable against a filing.

## The architecture

```mermaid
flowchart TB
  Q["Research question<br/>+ scope + budget"] --> O["Orchestrator<br/>decompose · allocate · dedupe"]
  O --> R1["Researcher:<br/>filings"]
  O --> R2["Researcher:<br/>market data"]
  O --> R3["Researcher:<br/>news + public commentary"]
  O --> R4["Researcher:<br/>industry context"]

  R1 --> C["Shared source cache<br/>fetch once, reuse"]
  R2 --> C
  R3 --> C
  R4 --> C

  C --> S["Synthesis<br/>claims + citations + disagreements"]
  S --> V["Verification pass<br/>per claim, independent"]
  V --> X{"Claim verdict"}
  X -->|Supported| OUT["Report:<br/>claim + source + confidence"]
  X -->|Unsupported| D["Dropped, and recorded<br/>as dropped"]
  X -->|Contested| CF["Surfaced as disagreement,<br/>both sides cited"]

  classDef orch fill:#e8f1fb,stroke:#2f6fb0,color:#13263a
  classDef work fill:#eef6ee,stroke:#4a8a4a,color:#13263a
  classDef ver fill:#fdf2e3,stroke:#c08a2e,color:#13263a
  class Q,O orch
  class R1,R2,R3,R4,C,S work
  class V,X,OUT,D,CF ver
```

**The orchestrator** decomposes the question into sub-questions, assigns each to a specialist, and —
the part that is easy to skip — deduplicates overlapping work before it dispatches. Without dedupe,
four researchers independently fetch the same annual report and you pay four times for one document.

**Specialist researchers** differ by source domain and by the questions they are good at, not by
personality. A researcher here is a scope plus a tool set plus an output schema, and nothing
else. An early version gave them "roles" in a prompt without giving them different evidence, and it
bought nothing — the same mistake that makes
[multi-agent debate](../AgenticAI/advanced-patterns.md#3-multi-agent-debate-system) disappointing.

**Synthesis** produces a claim list, not prose. That inversion is deliberate. Each claim
carries its supporting source, a span or locator into that source, and the researcher that produced
it. Prose is generated from the verified claim list at the very end, so every sentence in the final
report traces to a claim that passed verification. Write the prose first and you have a document
nobody can check.

> **Pattern — Evaluator-optimizer verification:** An independent pass checks each claim against its cited source — source exists, span exists verbatim, number matches, span entails — so fabricated citations and wrong numbers are caught deterministically and for free.

## Why verification matters more than more researchers

This is the central finding, and it took time to accept.

The intuitive scaling move is to add researchers: more sources, more coverage, better report. What
actually happens is that each researcher produces a plausible claim set, and the synthesis step
cannot tell a well-sourced claim from a well-phrased one. More researchers means more claims, and
the share of claims that are actually supported does not improve. You have scaled volume, not
quality, and you now pay more for a report that is harder to check.

A verification pass changes the shape of the problem. Each claim is checked independently, against
the source it cites, by a step that did not produce it:

```python
def verify(claim, sources):
    # 1. Does the cited source exist and is it reachable?
    src = sources.get(claim.source_id)
    if src is None:
        return Verdict.UNSUPPORTED, "cited source not in the fetched set"

    # 2. Does the cited span exist verbatim in that source?
    if claim.span and claim.span.text not in src.text:
        return Verdict.UNSUPPORTED, "fabricated citation"

    # 3. For a numeric claim, does the number match the source exactly?
    if claim.is_numeric and not matches_number(claim.value, src, claim.span):
        return Verdict.UNSUPPORTED, "number does not match source"

    # 4. Does the span actually support the claim? (entailment — the expensive check)
    if not entails(claim.text, claim.span.text):
        return Verdict.UNSUPPORTED, "span does not support claim"

    # 5. Does any other verified claim contradict it?
    conflicts = find_contradictions(claim, verified_claims)
    return (Verdict.CONTESTED, conflicts) if conflicts else (Verdict.SUPPORTED, None)
```

```mermaid
flowchart LR
  CL["Claim<br/>+ cited source + span"] --> C1{"Source in the<br/>fetched set?"}
  C1 -->|No| UN["UNSUPPORTED<br/>dropped, and recorded as dropped"]
  C1 -->|Yes| C2{"Span exists<br/>verbatim?"}
  C2 -->|No| UN
  C2 -->|Yes| C3{"Number matches<br/>the source exactly?"}
  C3 -->|No| UN
  C3 -->|Yes| C4{"Span entails<br/>the claim?<br/>the one model call"}
  C4 -->|No| UN
  C4 -->|Yes| C5{"Contradicted by<br/>a verified claim?"}
  C5 -->|Yes| CT["CONTESTED<br/>both sides cited"]
  C5 -->|No| SU["SUPPORTED<br/>into the report"]

  classDef free fill:#eef6ee,stroke:#4a8a4a,color:#13263a
  classDef paid fill:#fdf2e3,stroke:#c08a2e,color:#13263a
  classDef bad fill:#f7edf7,stroke:#8d4f8d,color:#13263a
  classDef good fill:#e8f1fb,stroke:#2f6fb0,color:#13263a
  class C1,C2,C3 free
  class C4,C5 paid
  class UN bad
  class CL,CT,SU good
```

Checks 1 through 3 — the green ones — are deterministic and nearly free, and they catch the failures
that matter most: fabricated citations and wrong numbers. Only check 4 needs a model, and it runs on
a short pair of texts rather than a full context, so it is cheap per claim.

Two design consequences fall out of this:

**Dropped claims are recorded as dropped.** The report shows what was removed and why. An analyst
reading "3 claims dropped: 2 fabricated citations, 1 number mismatch" learns something real about
how much to trust the rest. Silently discarding them hides the system's error rate from the only
person who can act on it.

**Verification is where marginal budget should go.** Given a fixed token budget, verifying the
claims of three researchers beats running six unverified. The quality curve is
much steeper on the verification side, and this is the single most useful lesson from the
build.

<!--
> 🖼 **Figure 1 — The same research question, with and without the verification pass.** _(image to
> generate)_
>
> - **Type:** illustration
> - **Shows:** the central finding of this build — that adding researchers scales volume, and only
>   verification scales quality.
> - **Contains:** two report mock-ups side by side, same question at the top of both, clearly
>   watermarked "Illustrative — no measured values". Left panel, headed "Six researchers, no
>   verification": a long dense claim list, every claim carrying a confident-looking source label,
>   with four claims annotated in the margin to show what is wrong with them — "cited source was
>   never fetched", "span does not appear in that document", "figure differs from the filing", "two
>   claims contradict each other" — and none of those annotations visible in the report body itself.
>   A footer strip reading "more claims, same share supported, harder to check". Right panel, headed
>   "Three researchers, verification pass": a shorter claim list where each surviving claim shows
>   its source and a span locator, one claim marked "contested" with both values and both sources
>   shown, and a small bordered box at the bottom headed "Dropped and recorded" listing the removed
>   claims with their reasons. A footer strip reading "fewer claims, every one checkable, the error
>   rate visible to the reader". Between the panels, a vertical divider carrying the words "I would
>   spend the marginal budget on the right-hand side".
> - **Style:** clean flat vector document mock, muted blue and grey tones, amber for the margin
>   annotations and one accent for the contested claim, legible at 1600px wide, light background, no
>   vendor logos, no real company names or tickers.
> - **File:** `images/verification-versus-fanout.png`
> - **Size:** 1600×1000
-->

## Disagreement handling

Sources disagree constantly, and most systems resolve that silently by picking whichever one the
synthesiser read last. That is the worst available behaviour, because the disagreement is often the
most informative thing in the data.

Four categories, each handled differently:

| Type             | Example                                                              | Handling                                                 |
| ---------------- | -------------------------------------------------------------------- | -------------------------------------------------------- |
| **Definitional** | Two sources measure "revenue" differently                            | Normalise if you can, state the definition if you cannot |
| **Temporal**     | A figure from different periods                                      | Resolve by date; always carry an as-of                   |
| **Factual**      | Two sources state different values for the same measure, same period | Rank by source authority, show both, flag it             |
| **Interpretive** | Same facts, opposite conclusions                                     | Never resolve. Present both with their reasoning.        |

The rule that settled out: resolve definitional and temporal conflicts automatically, surface
factual conflicts with both values and a source ranking, and never auto-resolve interpretive ones. A system
that collapses genuine interpretive disagreement into a single confident narrative is actively
misleading, and it is also exactly what makes a demo look good.

## Cost control in a fan-out

Fan-out multiplies cost in two directions at once — researchers times their own tool-use loops — and
it is easy to build something that costs 50x a single query without noticing.

**Shared source cache.** This was added after the first few runs, when the cost per run made no sense
against the amount of material actually being read. One fetch per source, keyed on a canonical URL
plus content hash, shared across all researchers for the life of the run and persisted across runs
with a TTL per source class. Filings never change, so cache them indefinitely; market data has a
short TTL; news sits in between. This is the single biggest cost lever in the build, because source
overlap between researchers is high — they are researching the same company.

**Hard per-researcher budgets.** Each researcher gets a step cap, a token cap and a spend cap. One
researcher failing to converge cannot consume the run's whole budget.

**Model tiering across the roles.** The orchestrator and the synthesis step need the strongest
reasoning available, so they run on the top tier. Researchers are mostly retrieval and extraction
and run fine a tier down. Verification checks 1-3 are code, not model calls, and check 4 is a short
pairwise judgment that runs on a cheap tier. Applied properly this is most of the cost of the run,
and it follows the same logic as the
[cost-aware router](../AgenticAI/advanced-patterns.md#1-cost-aware-agent-router).

**Breadth before depth.** A shallow pass across all sub-questions, then depth only where the shallow
pass found something. Depth-first on every branch is how a research agent spends a large budget
thoroughly researching an irrelevant sub-question.

**Progressive disclosure of sources.** A researcher gets source summaries first and fetches full
text only for the ones it needs. Dumping every full document into context is both the most expensive
and the least effective option, because of what long contexts do to attention.

## Failure modes

| Failure                                 | What it looks like                                    | Mitigation                                                                                     |
| --------------------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Fabricated citation                     | A real-looking source that does not contain the claim | Deterministic span existence check. Catches it every time.                                     |
| Number drift                            | A figure subtly wrong after passing through synthesis | Numeric claims verified against the source, not against the synthesiser's text                 |
| Correlated researchers                  | All four read the same three sources and agree        | Enforce distinct source domains per researcher; measure source overlap                         |
| Synthesis flattening                    | Nuance and caveats lost in the summary step           | Generate prose from the verified claim list only; never let synthesis introduce new claims     |
| Stale sources                           | Cached data used past its useful life                 | TTL by source class; as-of dates on every claim in the output                                  |
| Confident conclusion from thin evidence | Three weak claims presented as a finding              | Confidence derived from verified source count and quality, computed in code, not self-reported |
| Budget exhaustion mid-run               | Partial research presented as complete                | Structured partial result stating which sub-questions were not covered                         |

## Eval approach

- **Claim support rate** — of claims in the final report, what share pass independent verification?
  The headline metric. Run it as a holdout even after verification is in-line, so you measure the
  verifier too.
- **Fabricated citation rate.** Must be zero. It is deterministically checkable, so there is no
  excuse.
- **Numeric accuracy** against the source filing, exact match.
- **Disagreement recall** — on questions with known conflicting sources, did the system surface the
  conflict or silently resolve it?
- **Source overlap between researchers.** High overlap means the fan-out is redundant and you are
  paying for correlated work.
- **Cost per verified claim.** The metric that makes the fan-out-vs-verification tradeoff visible,
  and the one to put on the dashboard.

## Where this goes in healthcare

The structure transfers directly, with the verification pass intact:

- **Clinical evidence synthesis** across public literature, public clinical criteria, and CMS
  coverage determinations — where "does the cited passage support this claim" is exactly the check
  you need, and where an unsupported claim is a safety issue rather than a bad trade.
- **Policy and regulatory change monitoring** across published CMS rules, state Medicaid bulletins
  and public payer policy, where the disagreement handling matters most: a national determination
  and a plan policy that conflict is a finding, not noise.
- **Provider network research** across public directories, licensure data and quality reporting,
  where source conflict is the normal state and resolving it silently produces a directory that is
  confidently wrong.

In every one of those, the verification pass ships before the second researcher.
That is the one recommendation to carry out of this build unchanged, and in a clinical evidence
setting it belongs as a condition of approval rather than a suggestion.

---

_Part of [Healthcare Cloud, Data & AI](../../00-Overview/README.md). Built on synthetic data and
public standards. Independent perspectives and work, not those of any employer or client._
