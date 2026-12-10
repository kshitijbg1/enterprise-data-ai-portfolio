# Agentic Coding Tools Scale on Guardrails, Not on Mandates

**Agentic coding tools reached 1,200 engineers in a HIPAA-regulated engineering organization.
Engineering throughput went up 45% and defect escape rate went down 30%. It worked because the gates
were built before the enthusiasm.**

**Challenge** — Rolling out agentic coding tools across a regulated engineering organisation usually
yields unreviewed code, dependency sprawl, licence exposure and a throughput number nobody can
defend.

**Industry problem** — Leadership buys licences and announces a productivity target, so engineers
either ignore the tool or produce code nobody reviews carefully, and three months later dependency
count and licence exposure are up with no defensible gain.

**Approach** — Invert the order to guardrails first, measurement second and mandates never,
hardening the secure SDLC with fast automated gates before broad licensing.

**Standard pattern** — Secure SDLC with shift-left, fast automated gates and a guardrails-first
rollout.

**Outcome** — 1,200 engineers enabled, engineering throughput up 45% and defect escape rate down
30% (career outcome).

This was an owned programme. The call to spend the first quarter hardening the pipeline
instead of buying licences, ownership of the gate catalogue and the exception policy, and the defence
of both numbers above — including the parts that could not be attributed — to the executive committee
and the client governance board all sat in role. It reached 1,200 engineers firm-wide, far beyond
the 40-person organisation managed directly, so almost none of it could be carried by authority. It
had to be carried by platform defaults, published patterns, and gates that ran whether anyone was
watching or not.

The failure pattern here is well established. Leadership buys licences, announces a productivity
target, and engineers either ignore the tool or use it to produce code nobody reviews carefully.
Three months later you have a measurable rise in dependency count, some licence exposure nobody
tracked, and a throughput number that cannot be defended.

So the order was inverted, and the order is the whole strategy: **guardrails first, measurement
second, mandates never.** First, make the secure SDLC strong enough that AI-generated code is
subject to the same automated scrutiny as any other code — and strong enough that the scrutiny is
fast. Second, make the tooling available and measure what happens. Requests for an
adoption target came more than once and were declined every time. An engineer who adopts a tool because it makes their week
better will help you roll it out; an engineer told to hit an AI usage target will produce AI usage.

> **Pattern — Guardrails-first rollout:** The secure SDLC is hardened with fast automated gates
> before broad licensing, so generation capacity never lands on a pipeline too weak to catch what it
> produces.

The result, in practice: **1,200 engineers enabled**, engineering throughput **+45%**, defect escape
rate **-30%**.

> **Provenance.** These are career outcomes from an adoption programme. The gate catalogue
> below is written generically as reference material, not client configuration.

## The gate structure

Three rules governed the gates and held: automated, running on every change, and fast. The
third is the one that gets dropped and it is the one that decides whether the other two survive. A
gate that takes 40 minutes is a gate engineers learn to work around, and a gate that is worked
around is worse than no gate, because you believe it is protecting you.

```mermaid
flowchart LR
    DEV["Local<br/>pre-commit hooks"] --> PR["Pull request"]
    PR --> FAST["Fast gates &lt;5 min<br/>secrets, lint, unit tests,<br/>license check"]
    FAST --> DEEP["Deep gates &lt;20 min<br/>SAST, dependency scan,<br/>coverage, mutation sample,<br/>IaC policy"]
    DEEP --> HUMAN["Human review<br/>risk-weighted,<br/>AI-assisted change flagged"]
    HUMAN --> MERGE["Merge"]
    MERGE --> REL["Release gates<br/>SBOM, provenance,<br/>integration and eval suites"]
    REL --> PROD["Production"]
    FAST -.->|fail| DEV
    DEEP -.->|fail| DEV
```

> **Pattern — Shift-left secure SDLC:** Secrets, SAST, dependency, licence and IaC-policy checks run
> at pre-commit and pull request, so defects are caught where they are cheapest rather than at
> release.

### The gate catalogue

This is the catalogue built here, and the checklist still used when reviewing another organisation's
pipeline. The gates are mostly ordinary secure-SDLC practice; the right-hand column is why each one
needed revisiting once generation volume went up.

| Gate                              | What it blocks                                                                | Stage                             | Why it matters more with AI-assisted code                                                                                                                            |
| --------------------------------- | ----------------------------------------------------------------------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Secret scanning                   | Credentials, keys, tokens, connection strings                                 | Pre-commit and PR, blocking       | Models reproduce plausible-looking credentials from patterns, and sometimes real ones from context. Scan pre-commit, because a secret in history is a rotation event |
| SAST                              | Injection, unsafe deserialization, weak crypto, path traversal                | PR, blocking on high and critical | Generated code reflects training-data conventions, including older insecure idioms that were once common                                                             |
| Dependency and vulnerability scan | Known-vulnerable packages, and packages that do not exist                     | PR, blocking on high and critical | Models hallucinate package names. A non-existent import is a supply-chain hazard as well as a build failure                                                          |
| Licence compliance                | Copyleft and incompatible licences in a commercial product                    | PR, blocking                      | The most under-managed risk in AI-assisted development. A suggested snippet carries no licence metadata                                                              |
| Test coverage threshold           | Untested new code paths                                                       | PR, blocking on a delta threshold | Generated code arrives faster than tests do unless the gate insists                                                                                                  |
| Mutation testing sample           | Tests that execute code without asserting on it                               | PR on a sample, nightly in full   | Generated tests are the weakest generated artifact. They frequently assert that the code does what it does                                                           |
| IaC policy-as-code                | Public endpoints, unencrypted storage, permissive network rules, missing tags | PR, blocking                      | A plausible-looking Terraform block can open a network path in a HIPAA estate                                                                                        |
| PHI and synthetic-data check      | Real identifiers in fixtures, logs or test data                               | PR, blocking                      | Regulated-environment requirement, independent of AI                                                                                                                 |
| SBOM generation                   | Unknown dependency inventory                                                  | Release, blocking                 | You cannot respond to a disclosure for components you cannot enumerate                                                                                               |
| Build provenance and signing      | Unverifiable artifacts                                                        | Release, blocking                 | Signed provenance from a trusted builder is what makes the SBOM trustworthy                                                                                          |
| AI-assistance disclosure          | Unreviewed material AI contribution                                           | PR metadata, informational        | Powers risk-weighted review and honest measurement. Not a penalty                                                                                                    |

### Coverage and mutation thresholds, set honestly

Absolute coverage targets produce gaming — one team hit a reassuring repository
coverage number with tests that asserted nothing. These are the thresholds set instead:

- **Coverage on changed lines**, not on the repository. New and modified code must be covered at the
  team's threshold. Legacy code is not held hostage to a number nobody can move.
- **No decrease in overall coverage.** Simple, hard to argue with, and prevents the slow slide.
- **Mutation score on changed files, sampled.** Full mutation testing is too slow for a pull
  request, so sample on the PR and run the full suite nightly. Mutation score is the only gate that
  reliably catches assertion-free tests, and it is the gate that matters most when
  test code is AI-generated.
- **A documented, logged exception path.** This is the most argued-about rule. A gate with no
  exception path gets disabled under pressure, usually by someone senior at 11pm before a release.
  So it has a legitimate path: an exception requires a named approver and an expiry, and the
  exception log is reviewed monthly. Exceptions that recur stop being exceptions and become a backlog item
  to fix the gate.

### Review requirements for AI-assisted code

The settled rule, after stricter versions that engineers routed around. The first attempt
required a second reviewer on anything AI-assisted, which did two bad things at once: it created a
disincentive to disclose AI assistance, and it spent scarce review attention on trivial changes. It
was reversed.

**Review intensity is weighted by blast radius, not by authorship.** A change to a benefits
calculation, a data pipeline that feeds a regulatory submission, an authorization boundary, or
clinical logic gets deep review regardless of how it was written. A test helper does not get deep
review because an AI wrote it.

What was added specifically for AI-assisted changes:

- **The author attests they understand the code.** Not that they wrote it — that they can explain
  it. This is the single most useful thing introduced in the whole programme, and it is a
  sentence, not a system. It puts accountability on the engineer rather than on the tool, and it is
  self-enforcing in review because the first question a reviewer asks is "walk me through this".
- **New dependencies require explicit justification in the PR.** Dependency sprawl was the most
  visible negative effect, and this gate stopped it.
- **Large generated diffs get split.** A 2,000-line PR is not reviewable by anyone. Size limits are
  enforced by the gate, with a documented exception for genuine mechanical refactors.
- **Generated tests are reviewed as carefully as generated code.** This is where review attention
  drifts, and it is where the mutation gate earns its cost.

**Provenance and attribution.** Commits record AI assistance where the tooling supports it. This is
not for blame; it is for three practical reasons: honest measurement of the programme, the ability
to investigate a pattern if a defect class emerges, and an answer to the licence question if one is
ever asked. Making this informational rather than punitive is what kept disclosure rates honest.

## The adoption approach

Guardrails first. Measurement second. Never a mandate. The sequence is deliberate, and it is the
part most worth defending if someone wanted to compress it.

```mermaid
flowchart LR
    P1["Phase 1 — Guardrails<br/>one quarter<br/>harden the pipeline<br/>before broad licensing"]
    P2["Phase 2 — Learn<br/>volunteer cohort<br/>goal: find where<br/>the tool fails"]
    P3["Phase 3 — Scale<br/>open access<br/>+ published patterns<br/>no usage targets"]
    P4["Phase 4 — Measure<br/>team-level metrics<br/>published openly,<br/>including the flat ones"]

    P1 --> P2 --> P3 --> P4
    P4 -.->|"adjust gates<br/>and guidance"| P1

    P1 -.-> O1["Blocking gates:<br/>secrets, SAST, deps,<br/>licence, IaC policy,<br/>coverage on changed lines"]
    P2 -.-> O2["Pattern guidance:<br/>where it helps,<br/>where it hurts"]
    P3 -.-> O3["No individual<br/>usage reporting"]
    P4 -.-> O4["Defensible +45%<br/>and -30% with<br/>stated confounders"]
```

The dotted return arrow is not decoration. Phase 4 feeding back into phase 1 is how the exception
log and the pattern guidance turn into gate changes, and it is the phase most programmes skip once
the headline number exists.

**Phase 1 — gates before tools.** The pipeline was hardened before broad licensing. Secret scanning
pre-commit, SAST and dependency scanning blocking on high severity, licence checks, IaC
policy-as-code, coverage-on-changed-lines. This took a quarter, with two requests to shorten it, and
it was the right quarter to spend. Rolling out generation capacity onto a weak pipeline multiplies
whatever that pipeline already lets through.

**Phase 2 — a volunteer cohort, with real support.** A few hundred engineers across varied
codebases. A working channel staffed by people who could actually answer questions. The explicit
goal was to find out where the tool failed, not to prove it worked. What came out of it was more
valuable than the usage data: a set of patterns for where the tool helped a lot — tests for existing
code, boilerplate, migrations, unfamiliar-language work, code comprehension on legacy systems — and
where it hurt: complex domain logic, concurrency, anything requiring knowledge that only exists in
the business.

**Phase 3 — open access, with enablement.** Available to anyone who wanted it, with the patterns
from phase 2 published as internal guidance. No usage targets. No reporting of individual usage to
managers. That last decision was contested but held, and it was right: the moment
usage becomes a performance metric the data becomes worthless and the engineers become adversarial.
Every honest number in the section below depends on that call.

**Phase 4 — measure, publish, and keep adjusting.** Team-level metrics, published openly, including
the ones that did not improve. Honest reporting of a mixed result is what bought credibility for the
programme at the executive level.

What was deliberately avoided: setting an adoption target, tying usage to performance reviews, buying
a seat for every engineer on day one, or quoting a throughput number before the measurement could be
defended.

## How throughput and defect escape were measured

Specificity matters here because these are the two numbers most likely to be inflated in an AI
productivity claim, and an inflated number is worse than no number. The measurement
definition was written before the programme started, which is the only reason the caveats can be
stated rather than discovered under questioning.

**Engineering throughput, +45%.** Measured as completed story points per engineer per sprint,
normalised across teams, compared against a 6-month pre-adoption baseline per team. Each team is its
own control, which handles the fact that teams estimate differently.

The caveats stated every time it is quoted:

- **Story points are a soft unit.** Cross-checked against merged pull requests per engineer and
  cycle time from first commit to production, the direction agreed across all three. The
  magnitude is less certain than the direction.
- **The gain was not uniform.** Teams doing greenfield work and test backfill saw far more than
  teams doing complex domain logic. The 45% is an org-level aggregate and quoting it as a per-team
  expectation would be dishonest.
- **Other things changed in the window.** Pipeline improvements from phase 1 cut CI wait time, and
  that alone speeds delivery. The full 45% is not claimed as attributable to the coding tools.
  Volunteer-cohort teams versus not-yet-adopted teams gave a cleaner read than the headline, and it
  was still clearly positive.
- **Throughput is not value.** Shipping more of the wrong thing faster is not a win. Throughput is a
  capacity metric and it needs to be read next to the outcome metrics in
  [`observability-and-monitoring.md`](observability-and-monitoring.md).

**Defect escape rate, -30%.** Measured as defects found in production divided by total defects
found, over a rolling quarter, per team, against the same pre-adoption baseline. Escape _rate_
rather than defect count, because count moves with volume and tells you nothing.

The honest reading, and the one given in every executive review: most of this 30% came from the
gates, not from the code generation. Blocking SAST, dependency scanning, coverage-on-changed-lines
and mutation sampling catch defects before production regardless of who or what wrote the code. The
AI tooling contributed by making test backfill cheap enough that teams actually did it — the largest
single driver was coverage rising on previously untested legacy code, which nobody had been willing
to fund as a project.

Stated that way deliberately, because the easy version of this story is that the tools cut
defects 30%. They did not. An organisation with budget for only one of the two should buy the
pipeline. The two do reinforce each other, but the direction of the causation matters when someone
is deciding where the money goes.

<!--
> 🖼 **Figure 1 — The secure SDLC gate pipeline, with its time budget.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** that every gate is automated and the whole blocking path fits inside a time budget an
>   engineer will tolerate, and which gates block versus inform.
> - **Contains:** a horizontal pipeline, left to right, in five labelled stages with a time budget
>   printed under each: **Local / pre-commit** (seconds) — secret scanning, formatting; **Fast
>   gates** (under 5 min) — secrets, lint, unit tests, licence check, PHI and synthetic-data check;
>   **Deep gates** (under 20 min) — SAST, dependency and vulnerability scan, coverage on changed
>   lines, mutation sample, IaC policy-as-code; **Human review** (risk-weighted) — depth set by
>   blast radius, with a side note "author attests they understand the code"; **Release gates** —
>   SBOM, build provenance and signing, integration and eval suites. Each gate chip carries a small
>   badge: solid = blocking, outline = informational (AI-assistance disclosure is the only outline
>   one). A return arrow from Fast and Deep gates back to Local labelled "fail fast". A separate
>   small lane below, labelled "exception path", showing: named approver → expiry date → monthly log
>   review → recurring exception becomes a gate fix. A footer strip reading "nightly: full mutation
>   suite, full dependency inventory".
> - **Style:** clean enterprise pipeline diagram, flat vector, muted blue and grey tones with one
>   accent colour for blocking gates and amber for the exception lane, legible at 1600px wide, light
>   background, no vendor logos and no product names.
> - **File:** `images/secure-sdlc-gate-pipeline.png`
> - **Size:** 1600×900
-->

When the image is ready it replaces the whole spec block with
`<p align="center"><img src="images/secure-sdlc-gate-pipeline.png" alt="The secure SDLC gate pipeline and its time budget" width="900"></p>`.

## The risks, and the mitigations

The last column is a candid assessment, written as it would be given to a CIO rather than as it would
appear in a programme report. Three of these are not closed.

| Risk                               | How it shows up                                                        | Mitigation                                                                                                                  | Did it work                                                                               |
| ---------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Review fatigue                     | Volume of code to review rises; review quality falls silently          | PR size limits, risk-weighted review depth, mutation gate to catch weak tests                                               | Partly. Review capacity is a real constraint and the honest fix is fewer, smaller changes |
| Over-trust                         | Engineers accept plausible code in domains they do not know            | Author-understanding attestation, deep review on high-blast-radius areas, SME review on clinical and benefits logic         | Yes, mostly. Cultural, so it needs continuous reinforcement                               |
| Dependency sprawl                  | Dependency count climbs; a new library per feature                     | Justification required for new dependencies, SBOM diff reviewed at release, approved-library list for common needs          | Yes. This was the most visible early problem and the gate fixed it                        |
| Hallucinated packages              | An import for a package that does not exist, or a typosquat that does  | Dependency resolution against an internal registry mirror, blocking scan, no direct public-registry pulls                   | Yes. The registry mirror is the control that matters                                      |
| Licence and training-data exposure | Snippets resembling copyleft code, with no provenance                  | Enterprise tooling with filtering enabled and no training on proprietary code, licence scanning in CI, legal-reviewed policy | Managed, not eliminated. Residual risk is real and should be stated to legal, not hidden  |
| Secret leakage into prompts        | Engineers paste config with live credentials into a chat context       | Enterprise-tier tooling with retention controls, pre-commit secret scanning, explicit training on this specific behaviour   | Partly. Training helps; the scanning gate is what actually catches it                     |
| Skill atrophy                      | Junior engineers who can produce code but not debug it                 | Pairing kept in the workflow, design reviews that require explanation, AI-free debugging and design exercises in onboarding | Too early to judge honestly. The largest open concern here                               |
| Homogenised solutions              | Everything converges on the same patterns, including the mediocre ones | Architecture review board, design reviews on non-trivial work                                                               | Partly. Worth watching over a longer horizon than is available yet                        |

Two of these deserve more than a table row.

**Skill atrophy is the risk to raise with any CIO considering this, and it is the largest open
concern here.** The gates handle code quality. Nothing in the pipeline handles an engineer who has never
had to reason through a hard failure unassisted. AI-free debugging exercises went into onboarding
and pairing stayed in the workflow, and five promotions into senior and lead architect roles suggest
the development path still works. That is not evidence about the engineers who joined after the
tools arrived, and pretending otherwise would be dishonest.

**Licence and training-data exposure is managed, not solved.** Enterprise tooling with filtering
reduces it. Licence scanning catches declared licences in dependencies. Neither detects a generated
snippet that closely resembles copyleft source with no licence declaration attached. The right
posture is to state the residual risk to legal, keep the tooling at the enterprise tier with
filtering on, and not claim the problem is closed.

## What to tell another engineering leader

These are the five things to say when another leader asks how to run this, in the order they come.

**Spend the first quarter on the pipeline.** If your gates are weak, more code generation makes your
problem bigger. The gates are also where most of the measurable defect improvement comes from.

**Keep the gates under five minutes for the fast tier.** Slow gates get bypassed, and a bypassed
gate is worse than no gate because you believe it is protecting you.

**Do not mandate, and do not measure individuals.** Usage targets produce usage, not value. Publish
team-level data and let the tool earn adoption.

**Define your measurement before you start.** Pick the baseline, pick the metric, write down the
confounders you know about. A 45% claim with a documented method survives scrutiny. The same number
without one does not, and it damages everything else you say.

**Put accountability on the engineer, not on the tool.** "I understand this code and I stand behind
it" is the whole policy. Everything else is enforcement detail.

## Where this connects

- [LLMOps and ModelOps](llmops-and-modelops.md) — the same gate philosophy applied to AI system
  releases.
- [Platform on Kubernetes](platform-on-kubernetes.md) — the IaC and policy-as-code these gates
  enforce.
- [Responsible AI](../00-Overview/ResponsibleAI.md) — the governance framework these gates implement
  in CI.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
