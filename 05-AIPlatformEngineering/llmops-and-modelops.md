# The Whole System Is the Artifact, Not the Model Weights

**In classical MLOps you version a model. In an LLM system the model is often the one thing you did
not train. What you version is the prompt, the retrieval corpus, the chunking and embedding config,
the tool definitions, the guardrail policy, the routing rules, and the model pointer — together, as
one release.**

**Challenge** — In an LLM system the model is often the one thing you did not train, yet teams
version the weights and lose track of the prompt, retrieval, config, tools and policy that actually
move the output.

**Industry problem** — A "model update" is usually a prompt or retrieval change the registry never
recorded, so quality moves with nothing versioned to explain it and no way to reconstruct what was
running last week.

**Approach** — Define a system release as an immutable, fully versioned bundle that reaches
production only by promoting through four automated gates.

**Standard pattern** — An immutable, versioned release bundle promoted through MLOps/LLMOps CI-CD
gates.

**Outcome** — 25+ GenAI use cases reached production on one promotion path and approval time fell
from roughly 12 weeks to 3 (career outcome).

This is the single biggest practical difference, and the one most teams get wrong. A team ships a
"model update" that is really a prompt change. Quality moves. The model registry shows no new
version. Nobody can reconstruct what was running last Tuesday. A week can disappear into
that question.

The fix is boring and it works. A system release is defined as an immutable bundle. Every
element that can change the output sits inside the bundle and carries a version. Nothing reaches
production except by promoting a bundle through automated gates.

This promotion path was designed and run in role. The first version of the bundle manifest and
the evaluation runner were written and handed to the platform team to productise, and the gate
definitions hardened through the design review board. All 25+ GenAI capabilities that reached
production came through these four gates, with sign-off on each one touching clinical or
benefits logic. Cutting approval from roughly 12 weeks to 3 was the objective going in, and it turned
out to be almost entirely a matter of converting review checklists into CI checks.

The result, in practice: **25+ GenAI use cases** reached production on one promotion path, approval
time fell from roughly **12 weeks to 3**, and AI assistants held a **98% quality SLA** at **35K
conversations per month**.

> **Provenance.** These are career outcomes from platform and delivery work. The pipeline
> sketches below are independent illustrations, not client code.

## What goes in the bundle

This is the settled manifest. The right-hand column matters as much as the left: an artifact
that is "versioned" but lives somewhere a person can edit at runtime is not versioned.

| Artifact                      | Why it must be versioned                                                      | Where it lives                     |
| ----------------------------- | ----------------------------------------------------------------------------- | ---------------------------------- |
| Model pointer                 | A provider's "latest" alias changes under you. Pin the exact model ID.        | Registry entry                     |
| System prompt and templates   | The highest-frequency change and the highest-impact one.                      | Git, rendered into the bundle      |
| Retrieval corpus snapshot ID  | Same question, different corpus, different answer. Silent quality change.     | Index version, Delta table version |
| Chunking and embedding config | Change the embedding model and every stored vector is now wrong.              | Config file in Git                 |
| Retrieval parameters          | `k`, reranker, filters, hybrid weights. Directly moves groundedness and cost. | Config file in Git                 |
| Tool and function definitions | For agentic flows, the tool surface is part of the behaviour.                 | Git, schema-validated              |
| Guardrail policy              | PHI redaction rules, refusal policy, output filters.                          | Policy-as-code, versioned          |
| Routing rules                 | Which tier handles which task class. Changes cost and quality at once.        | Config file in Git                 |
| Eval suite version            | You cannot compare two releases scored by two different rubrics.              | Git, tagged with the bundle        |

One rule enforces all of it: **if changing it can change the output, it is in the bundle and it has
a version.** A console-edited prompt is an unversioned production change, treated as an
incident, not a convenience.

> **Pattern — Immutable versioned release bundle:** The whole system — model pointer, prompt, corpus,
> config, tools, policy, eval suite — ships as one versioned artifact, so every production change is
> addressable and reconstructable.

## The promotion path

```mermaid
flowchart LR
    DEV["dev<br/>free experimentation<br/>synthetic data only"]
    TEST["test<br/>automated gates<br/>golden set scoring"]
    STAGE["stage<br/>prod-shaped data<br/>shadow traffic"]
    PROD["prod<br/>canary then full<br/>live monitoring"]

    DEV -->|"G1 unit, schema,<br/>secret scan"| TEST
    TEST -->|"G2 eval bar,<br/>safety, cost"| STAGE
    STAGE -->|"G3 shadow delta,<br/>latency, human review"| PROD
    PROD -->|"G4 canary health"| FULL["100% traffic"]
    FULL -.->|"SLO breach or<br/>drift alarm"| RB["Rollback to<br/>previous bundle<br/>held warm"]
    RB -.-> PROD

    TEST -.->|"eval regression"| BACK["Blocked<br/>back to dev<br/>failure enters golden set"]
    STAGE -.->|"shadow delta<br/>or SME reject"| BACK
    PROD -.->|"canary abort"| BACK
    BACK -.-> DEV
```

The blocked path on the right is as much the design as the forward path. A gate that only ever
passes is not a gate, and a blocked bundle that does not leave a regression test behind is a wasted
failure.

### What each gate actually checks

The gate boundaries are drawn on cost, not on org structure: cheap checks run on every commit,
expensive ones only on a release tag, and the one irreducibly human check sits as late as possible
so it is spent on a candidate that has already survived everything automatable.

**G1 — dev to test.** Cheap and fast, runs on every commit. Unit tests, prompt template renders
without missing variables, tool schemas validate, config schema validates, secret scanning, no PHI
in fixtures. Target under five minutes or developers stop running it locally.

**G2 — test to stage.** The real quality gate. Runs the full eval suite against the golden set: task
accuracy against labelled answers, groundedness (every assertion traceable to a retrieved span),
citation validity, refusal appropriateness on out-of-scope and unsafe prompts, bias and fairness
checks on synthetic cohorts, and projected cost per request against the use case budget. A
regression on any dimension fails the gate. This is the gate that turned governance from a meeting
into a build step, and it is where most of the 12-weeks-to-3 came from. Approval time did not fall
by shortening the review; it fell by having almost nothing left to review by the time a
human looked.

**G3 — stage to prod.** Shadow the candidate against live traffic without serving its output.
Compare candidate and incumbent on groundedness, refusal rate, latency p95, and token cost. Human
review of a stratified sample, including the cases where candidate and incumbent disagree — those
are the highest-information samples you will ever get. For clinical-adjacent use cases this review
is a clinician, not an engineer.

**G4 — canary.** 5% of traffic, then 25%, then 100%, each step held long enough to collect a
statistically useful sample. Automatic rollback on quality or latency breach.

> **Pattern — Promotion gates:** Each environment transition is an automated gate — cheap checks on
> every commit, the full eval bar on a release tag, shadow and human review before prod, canary
> before full traffic — so nothing is promoted on judgment alone.

## MLflow as the spine

MLflow earns its place for two things, and its scope is deliberately kept to those two. An early
version of this platform used MLflow for serving as well, and that coupled the release path to a
tool chosen for experiment tracking. Unpicking it was a quarter of platform work better not spent.

**Experiment tracking.** Every eval run is an MLflow run. Parameters are the bundle contents: model
ID, prompt hash, corpus version, retrieval `k`, temperature. Metrics are the eval scores. This makes
"why is release 14 worse than release 12" a query instead of an archaeology project. Being able to
diff two runs on a single changed parameter is what turns prompt engineering from folklore into
engineering.

**The model registry as the promotion ledger.** The registered entity is the system bundle, not the
weights. Stage transitions in the registry are the record of what is live where, and the registry
webhook is what triggers deployment. Nothing deploys except by a stage transition, so the registry
and reality cannot drift apart.

What MLflow is _not_ used for: serving. In a Kubernetes platform the serving layer belongs to the
gateway and the runtime, discussed in [`platform-on-kubernetes.md`](platform-on-kubernetes.md).

## Prompt and configuration versioning

Prompts live in Git as templates with named variables, never as strings in application code and
never as rows in a table that someone can edit in a UI. Taking the editable table away from a
team that liked it took one argument, still the right one: a prompt you can edit in a UI is
a production change with no reviewer, no diff and no rollback. The build renders templates, hashes
them, and records the hash in the bundle. Three mandatory practices, each of which paid for
itself:

- **A prompt change must be reviewed by someone who did not write it.** Prompts are where
  domain judgment lives, not engineering judgment. In healthcare that reviewer is often a clinical
  SME, and getting their time on the standing review rota was an organisational negotiation, not a
  technical one.
- **Golden-set scores are attached to the pull request.** The reviewer sees the quality delta before
  approving, not after deploying.
- **Prompt diffs are reviewed as prose, not as code.** Reviewers read the rendered prompt. A diff of
  a Jinja template hides meaning.

Configuration follows the same path: retrieval parameters, routing thresholds, guardrail settings
and token budgets are all files in Git, applied by CI, never edited live. The exceptions are
operational kill switches — disable a tool, force a tier, block a tenant — which must be runtime
toggles because you need them in under a minute. Those are logged as change events and reconciled
back into Git within a day.

## Canary and shadow for AI systems

Canary and shadow deployment both exist in classical software, but what you compare is different.

**Shadow** is the one AI systems need more, and it was added late. Send real production
traffic to the candidate, discard its output, score both. You get a quality comparison on the real
distribution before any user sees the candidate. For a RAG system this is the only honest way to
find out that a new chunking strategy is excellent on the golden set and poor on the long tail of
real questions — which is exactly what happened here, and it is why shadow is now a gate rather
than an option. Shadow doubles inference cost for its window, so it is scoped: a sampled slice, not
all traffic, weighted toward the task classes the change targets.

**Canary** then validates under real user interaction, which shadow cannot: follow-up turns,
abandonment, thumbs-down, escalation to a human. The metrics that matter at canary are behavioural,
not just score-based.

A caution on both: LLM quality signals are noisy, so a 5% canary on a low-volume use case can take
days to say anything. For those, weight shadow more heavily and lean on the human review sample
rather than pretending a 40-request canary is evidence.

## Rollback design

Rollback is a platform capability, not a procedure in a runbook. The platform team is held to three
requirements, and the first is paid for out of the platform budget rather than negotiated per use
case:

1. **The previous bundle stays warm.** Not "redeployable" — warm. For GPU-backed serving that means
   capacity is reserved for the duration of the canary. It costs money. It is cheaper than a long
   outage in a clinical workflow.
2. **Rollback is one action and it is automated.** Breach a quality or latency SLO and the gateway
   shifts routing back. No human in the critical path.
3. **Data-side changes need their own rollback.** This is an easy trap. Rolling back a
   prompt is instant; rolling back an embedding model means rebuilding the index, discovered
   mid-incident with no previous index to return to. So index rebuilds are now additive by
   standard: build the new index alongside the old, cut over by pointer, keep the old index for the
   full canary window. Never rebuild in place. The duplicate storage is cheap next to the
   alternative.

## How this differs from classical MLOps

| Dimension        | Classical MLOps                             | LLMOps                                                           |
| ---------------- | ------------------------------------------- | ---------------------------------------------------------------- |
| Primary artifact | Trained weights                             | A bundle: model pointer, prompt, corpus, config, tools, policy   |
| Retraining       | The main loop                               | Often never. You change prompts, retrieval and routing instead   |
| Evaluation       | Deterministic metrics against a holdout set | Rubric and judge scoring, groundedness, non-deterministic output |
| Ground truth     | Usually labelled                            | Often has to be constructed with SME effort; expensive           |
| Failure mode     | Accuracy decays measurably                  | Fluent, confident, wrong. No error raised                        |
| Drift            | Input and concept drift                     | Plus corpus drift and provider-side model change                 |
| Cost profile     | Training-heavy, cheap inference             | Negligible training, inference dominates and scales with tokens  |
| Rollback         | Swap model version                          | Swap bundle; index changes need additive rebuild                 |
| Latency          | Milliseconds, stable                        | Seconds, variable, dependent on output length                    |

The practical consequence, and the hardest thing to argue for in a funding conversation:
in classical MLOps the pipeline is built around training, and in LLMOps it is built around
evaluation. That is where the engineering investment goes, and it is a harder case to make because
there is no model artifact at the end of it to point at.

## A workflow sketch

Illustrative, not production code. It shows the gate structure, not a complete implementation.

```yaml
name: ai-system-release

on:
  pull_request:
    paths: ["prompts/**", "config/**", "src/**", "evals/**"]
  push:
    tags: ["bundle-v*"]

jobs:
  gate-1-fast-checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Validate config and tool schemas
        run: python -m platform.validate --config config/ --tools tools/
      - name: Render prompt templates
        run: python -m platform.prompts render --strict --out build/prompts/
      - name: Unit tests
        run: pytest tests/unit -q
      - name: Secret scan and PHI check on fixtures
        run: |
          gitleaks detect --no-git --redact
          python -m platform.phi_scan tests/fixtures/

  gate-2-evaluation:
    needs: gate-1-fast-checks
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Assemble bundle
        id: bundle
        run: python -m platform.bundle build --out build/bundle.json
      # Scores the candidate bundle against the versioned golden set and
      # compares to the incumbent production bundle. Fails on regression.
      - name: Run evaluation suite
        run: |
          python -m platform.eval run \
            --bundle build/bundle.json \
            --suite evals/suite-v7.yaml \
            --baseline registry://assistant/Production \
            --mlflow-experiment ai-assistant-eval
      - name: Enforce thresholds
        run: |
          python -m platform.eval assert \
            --min-task-accuracy 0.92 \
            --min-groundedness 0.95 \
            --max-unsupported-claim-rate 0.02 \
            --max-latency-p95-ms 4000 \
            --max-cost-per-request-usd 0.040 \
            --no-regression-vs-baseline
      - name: Fairness checks on synthetic cohorts
        run: python -m platform.fairness run --cohorts evals/cohorts/
      - name: Register bundle
        if: startsWith(github.ref, 'refs/tags/bundle-v')
        run: python -m platform.registry register --bundle build/bundle.json --stage Staging

  gate-3-shadow:
    needs: gate-2-evaluation
    if: startsWith(github.ref, 'refs/tags/bundle-v')
    runs-on: ubuntu-latest
    steps:
      - name: Enable shadow traffic at 10 percent for 24h
        run: python -m platform.deploy shadow --bundle ${{ github.ref_name }} --pct 10 --hours 24
      - name: Compare shadow against incumbent
        run: python -m platform.eval shadow-report --fail-on-regression
      # Human review is a required environment approval, not a script.

  gate-4-canary:
    needs: gate-3-shadow
    environment: production
    runs-on: ubuntu-latest
    steps:
      - name: Progressive canary with auto-rollback
        run: |
          python -m platform.deploy canary \
            --bundle ${{ github.ref_name }} \
            --steps 5,25,100 \
            --hold-minutes 60 \
            --abort-on "groundedness<0.94,latency_p95_ms>4500,thumbs_down_rate>0.06"
```

Two things to notice, both deliberate. The expensive gates run only on a release tag, so
pull-request feedback stays fast — with the eval suite on every commit, developers stopped
opening pull requests until the work was finished, which cost more in review quality than the fast
feedback was worth. And the human review at G3 is a GitHub environment approval rather than a
meeting minute, so the approval is recorded against the exact bundle hash. That record is what an
auditor asks for, and producing it on demand is much of why governance stopped being the slow part.

<!--
> 🖼 **Figure 1 — A bundle moving through the four gates.** _(animation to generate)_
>
> - **Type:** animation (GIF/MP4), roughly 12–16 seconds, looping
> - **Shows:** that what gets promoted is a whole bundle rather than a model, and that a gate either
>   passes it forward or sends it back with a regression test attached.
> - **Contains:** four labelled columns left to right — **dev**, **test**, **stage**, **prod** —
>   with a gate between each pair, labelled G1 (unit, schema, secret scan), G2 (eval bar, safety,
>   cost), G3 (shadow delta, latency, human review), G4 (canary 5 → 25 → 100%). The travelling
>   object is a stacked card labelled "bundle v14" whose visible layers read: model pointer, system
>   prompt, corpus snapshot, chunking and embedding config, retrieval params, tool definitions,
>   guardrail policy, routing rules, eval suite version. Motion beats, in order: (1) bundle v14
>   forms in dev as the layers stack onto each other; (2) it passes G1, the gate flashes green, a
>   "<5 min" badge appears; (3) at G2 the gate flashes red, a small panel shows "groundedness 0.93
>   vs bar 0.95 — regression", the bundle slides back to dev, and a small tag labelled "new
>   golden-set case" drops into a tray marked "golden set"; (4) bundle v15 forms, clears G1 and G2
>   green; (5) at G3 a shadow lane appears beneath prod showing live traffic copied to the candidate
>   with its output discarded, then a human-approval stamp lands and the gate turns green; (6) at G4
>   the prod traffic bar fills 5% → 25% → 100% in steps, while a faded "bundle v13 held warm" card
>   stays visible beside prod throughout; (7) hold on the final frame with v15 at 100% and v13 still
>   warm.
> - **Style:** clean flat-vector enterprise motion graphic, muted blue and grey tones, green and red
>   reserved for gate states, no vendor logos, legible at 1600px wide, light background, no sound.
> - **File:** `images/bundle-promotion-through-gates.gif`
> - **Size:** 1600×900
-->

When the animation is ready it replaces the whole spec block with
`<p align="center"><img src="images/bundle-promotion-through-gates.gif" alt="A bundle promoting through four gates" width="900"></p>`.

## Lessons learned

**The eval suite is the hardest thing to build and the thing that makes everything else possible.**
It was underestimated here and paid for in rework. Golden sets need clinical and benefits SME time, and
SME time is not an engineering problem you can staff your way out of — it is a budget line and a
calendar negotiation with people who have a day job. Budget for it explicitly, before the second use
case.

**Version the eval suite as carefully as the system.** Changing the rubric and the system in the
same release means you cannot tell which moved the number. One change at a time.

**Automate the gate or lose the gate.** Running this as policy first — a documented
checklist and a review board — failed under delivery pressure: the checklist got skipped and the board
became a rubber stamp. What worked was enforcing the same content in the platform. Moving approval
from 12 weeks to 3 was almost entirely about turning review checklists into CI checks, and the
governance got stricter in the process, not looser.

**Provider model updates are an uncontrolled change to your production system.** Pin model IDs,
subscribe to deprecation notices, and run the full eval suite against a new model version before
anyone repoints anything.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
