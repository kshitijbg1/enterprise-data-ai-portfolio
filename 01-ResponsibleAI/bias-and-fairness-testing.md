# Fairness Testing in Healthcare AI, Without the Hand-Waving

**You cannot satisfy every fairness metric at once. The mathematics forbids it. So the governance
job is not "be fair" — it is to pick the right metric for the harm, set a floor, and document what
you traded away.**

**Challenge** — Fairness in healthcare AI cannot be reduced to one number, because satisfying one
fairness definition mathematically precludes others once group base rates differ.

**Industry problem** — algorithmic fairness measurement and bias mitigation under conflicting,
mutually exclusive fairness criteria.

**Approach** — One absolute subgroup performance floor is made mandatory on every allocating use
case; every other fairness metric is measured but non-gating; cohorts are pre-registered at intake
before any result exists.

**Standard pattern** — bias/fairness testing, subgroup performance floors, precision-vs-recall
trade-offs, pre-registration, human-in-the-loop (HITL) escalation.

**Outcome** — A defensible fairness gate running at G4 across the portfolio (reference design).

Most fairness sections in healthcare AI documents are a paragraph saying bias was considered. That
is not testable and it is not evidence. This file is the method actually run as the mandatory
fairness gate at G4 on an enterprise AI portfolio in a HIPAA-regulated payer environment: how
cohorts were built when the demographic data was incomplete, which metrics gated and which were only
monitored, the healthcare traps encountered, and the escalation ladder written for when a model
fails.

Two calls shaped all of it. First, one metric — an absolute subgroup performance floor — was made
mandatory on every use case that allocates anything, while every other fairness metric was left
measured but non-gating, because the impossibility results mean you cannot gate on all of them and
pretending otherwise produces a framework nobody can defend. Second, cohort definition moved from
evaluation to intake, so the cohorts are fixed before any result exists. The second change did more
for the credibility of the output than the first.

The hardest part is not statistical. It is that **fairness testing requires you to name the groups
you care about and the harm you are testing for**, before you see results. Teams resisted both,
understandably: naming the harm makes it real, and pre-registering the cohorts removes the option of
reporting whichever cut looks best. Pre-registration at intake is the control that matters, and it
was the one that took the most arguing for.

> **Provenance.** This is an independent write-up of the fairness testing approach built into a
> Responsible AI governance framework in a HIPAA-regulated payer environment. Any cohorts, metrics
> and figures used as examples here are synthetic or illustrative. No client data, client results,
> or PHI.

---

## Step 1 — Decide what harm you are testing for

The metric follows from the harm rather than from a list of best practices, and the harm is a
required field at intake. These are the four harms that covered the governed portfolio. They want
different tests.

> **Pattern — Bias/fairness testing:** Selecting a fairness metric from the named harm, rather than
> defaulting to demographic parity, is exactly what NIST AI RMF MEASURE 2.11 asks for — fairness
> evaluated against the specific harm, and the results documented.

| Harm                        | What goes wrong                                                                                                            | The question to test                                                             | Typical metric family                                              |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| **Allocation**              | A limited resource is distributed unevenly: outreach calls, care management enrollment, investigation capacity, nurse time | Does one group receive materially less of the resource than their need warrants? | Selection rate parity, coverage parity conditional on need         |
| **Quality of service**      | The system simply works worse for some people: lower accuracy, more refusals, worse answers                                | Does performance fall below a floor for any group?                               | Subgroup performance floors on the operating metric                |
| **Mis-calibration of risk** | A score means something different depending on group membership                                                            | Does a score of 0.7 mean the same probability for everyone?                      | Calibration within group, calibration slope and intercept by group |
| **Error asymmetry**         | Errors fall disproportionately on one group, in the direction that hurts                                                   | Are false negatives (or false positives) concentrated in one group?              | Equalized odds, equal opportunity, FNR/FPR gaps                    |

Requiring the harm in writing first prevents the most common failure, which is a team running
demographic parity on a system where parity is the wrong goal. A clinical risk model should **not**
flag the same proportion of every group, because the underlying rates differ, and forcing parity
there causes harm. One team had to be stopped from doing exactly that, and the conversation was
easier once the harm statement was on the intake form rather than an assertion made in a review.
Conversely, an outreach model absolutely should be tested for coverage parity, because outreach
capacity is a resource you are choosing how to spend.

---

## Step 2 — Build cohorts, honestly

### The data problem nobody mentions

The race and ethnicity data available was incomplete, inconsistently collected, and self-reported
where it existed at all. You cannot test for a disparity across a dimension you do not record. This
was the first real obstacle encountered and it has no clean answer, which is why it is the first
thing in this file rather than a footnote.

Three options, with the trade-offs weighed before deciding:

| Approach                                                                                                                                  | What it gives you                                                      | What it costs                                                                                                                                                                                        |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Test only on recorded attributes** (age, sex, language preference, geography, product line, dual-eligible status, LIS status, rurality) | Defensible, no inference, no new risk                                  | Misses the disparities most likely to matter. Proxies are weak.                                                                                                                                      |
| **Impute with a published method** (e.g. Bayesian surname and geocoding)                                                                  | Lets you test the dimension you care about across the whole population | You have now created an inferred sensitive attribute about real people. It has its own error profile, which itself varies by group, and the imputation's errors can manufacture or mask a disparity. |
| **Test on a recorded sub-population** where the attribute is reliably captured                                                            | Real attribute, no inference                                           | Sub-population is not representative; a pass does not generalize                                                                                                                                     |

The settled position: **recorded attributes always, imputation only as a governance-approved
monitoring measure, never as a feature, and never as the only evidence.** When imputation is used
for fairness monitoring, the decision, the method, the measured error profile, and the retention
rules go in the model card. Imputing a sensitive attribute in order to test for bias is itself a
privacy decision that needs a named approver. Several teams wanted to do it quietly as "just
analytics". That is the sort of thing that reads badly later.

Also useful and usually available: **proxies for structural disadvantage that are not themselves
sensitive attributes** — dual eligibility, low-income subsidy status, Medicaid line of business,
area deprivation index by ZIP, rurality, interpreter need, broadband availability. These are
recorded, actionable, and often closer to the mechanism of the disparity than race alone.

### Cohort construction on synthetic data

For the reference implementation in this repository, and for validating the harness itself,
synthetic data is used. That is not a compromise forced by the no-PHI rule; for harness validation
it is strictly better, because you control the ground truth and can therefore plant a disparity and
check whether your tests find it.

This is the five-step method settled on:

1. **Generate a base population** with Synthea for clinical realism, then layer synthetic claims,
   enrollment, and eligibility so the record structure matches what the model will see in production
   (X12-shaped claims, FHIR R4 resources, enrollment spans with gaps).
2. **Define cohorts on recorded fields only**, mirroring what production can actually do. If the
   production harness can only cut by language and dual status, the synthetic harness should too, or
   you are testing something you cannot run.
3. **Inject a known disparity.** This is the step skipped for a year and it is the most valuable
   one. Take a synthetic cohort and degrade its data the way reality degrades it: drop 30% of
   outpatient encounters for the low-access cohort, shorten documentation length, remove specialist
   visits, introduce enrollment churn. Then train and see whether your fairness harness detects the
   disparity you planted. (The 30% here is an illustrative figure for the method, not a measured
   one.)
4. **Validate the harness, not just the model.** A fairness test suite that cannot detect an
   injected disparity of known size is not evidence. Run it against the planted case and record its
   sensitivity: at what cohort size and effect size does it reliably fire? That number belongs in
   your threshold rationale.
5. **Record the smallest cell** and apply the suppression rule before anything is reported.

```mermaid
flowchart LR
    GEN["Synthetic base population<br/>Synthea + X12-shaped claims<br/>+ enrollment spans"] --> COH["Cohorts on recorded<br/>fields only"]
    COH --> INJ["Inject a known disparity<br/>drop encounters · shorten docs<br/>remove specialist visits"]
    INJ --> TRAIN["Train"]
    TRAIN --> RUN["Run the fairness harness"]
    RUN --> Q{"Did it find the<br/>disparity you planted?"}
    Q -->|"yes"| SENS["Record its sensitivity:<br/>effect size × cohort size<br/>goes in the threshold rationale"]
    Q -->|"no"| FIX["The harness is not evidence.<br/>Fix it before you trust a<br/>clean result on real data."]
    FIX --> INJ
    SENS --> USE(["Usable as a gate"])

    classDef plant fill:#f0ece4,stroke:#8a7a5a,color:#2a2418
    classDef bad fill:#f2e6e6,stroke:#8a5a5a,color:#2e1616
    class INJ,Q plant
    class FIX bad
```

Step 3 is now the one to insist on before accepting a fairness harness as evidence. It converts "we
ran fairness tests" into "we ran tests shown to find a disparity of this size at this cohort count",
and the second statement is the only one defensible to a board. A clean fairness report from an
unvalidated harness is not a pass; it is an absence of information.

---

## Step 3 — Pick the metrics

This is the selection table built and used at intake. The two right-hand columns are the ones that
matter, because every one of these metrics is correct somewhere and wrong somewhere else. Exactly
one gated per use case — the primary property, declared at intake — and the rest were measured.

| Metric                               | Definition, plainly                                                       | Use it when                                                                                                                                 | Do not use it when                                                                                               |
| ------------------------------------ | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Demographic (statistical) parity** | Selection rate is equal across groups                                     | The output allocates a resource and need is genuinely similar across groups, or policy requires equal allocation                            | Base rates legitimately differ. Forcing parity on a clinical risk score degrades care for the higher-need group. |
| **Equal opportunity**                | True positive rate is equal across groups                                 | Missing someone is the harm you care about: a missed care gap, an undetected rising-risk member                                             | The cost of false positives is also high and asymmetric across groups                                            |
| **Equalized odds**                   | TPR _and_ FPR both equal across groups                                    | Both error directions carry real cost, e.g. an FWA model where a false flag harms a provider and a miss costs recoveries                    | Base rates differ materially and the score is used as a probability. See the conflict below.                     |
| **Predictive parity / PPV balance**  | Among those flagged, the proportion who are true positives is equal       | Downstream capacity is allocated on the flag, and you need the flag to mean the same thing to the person acting on it                       | You also need equal FNR with differing base rates                                                                |
| **Calibration within group**         | Among those scored 0.7, 70% have the outcome, in every group              | The output is a probability consumed by a human or another model. For clinical and risk scores this is usually the most important property. | The score is only a ranking and is never read as a probability                                                   |
| **Subgroup performance floor**       | Each group's operating metric clears an absolute minimum                  | Always. This is the mandatory one.                                                                                                   | Never — but a floor alone does not catch allocation harms                                                        |
| **Counterfactual / flip test**       | Change only the sensitive attribute or its proxy; does the output change? | Sanity-checking an LLM system or a model with suspected proxy leakage                                                                       | As your only test; it probes the model, not the outcome distribution                                             |

### Subgroup performance floors, and why they are the mandatory one

Ratio-based fairness metrics have a failure mode that nobody likes to discuss, surfaced when a team
presented a passing ratio on a model that had got worse: you can satisfy a ratio by making the model
worse for the advantaged group. Equalizing at the bottom passes the test and helps nobody.

So the mandatory gate is an **absolute floor per cohort**, set from the clinical or operational
minimum the use case needs, plus a **relative gap ceiling** on top. Both have to hold. The floor
stops levelling-down; the gap ceiling stops a model that clears the floor everywhere while still
being visibly worse for one group. The gap ceiling was added second, after the floor alone passed a
model that did not sit right.

Setting the floor is a business and clinical decision, not a statistical one, so the use-case owner
derives it and is held to the derivation. For a worklist model it came from adjudication capacity:
below a certain PPV the investigators stop trusting the list, so that PPV is the floor for every
cohort. For an answer-quality metric it came from the error rate the service organization could
absorb. Deriving the floor from something real is what made it defensible every time a team asked
for it to be lowered.

### The conflicts are real, and you have to choose

This is where honest documentation beats a fairness dashboard.

> **Pattern — Precision-vs-recall trade-off:** Calibration, equalized odds and predictive parity
> cannot co-hold when group base rates differ; the governance move is to declare one primary
> property and record what was traded away, not to claim all of them at once.

- **Calibration and equalized odds cannot both hold when base rates differ**, except in degenerate
  cases (a perfect classifier, or equal base rates). This is the Kleinberg et al. and Chouldechova
  impossibility result, and it is not a tooling limitation you can engineer around. If the
  prevalence of the outcome genuinely differs between two groups, you must pick which property to
  preserve.
- **Predictive parity and equal false negative rates conflict** under differing base rates, for the
  same reason.
- **Demographic parity and calibration conflict** whenever need differs across groups.

The resolution: **the use case declares its primary fairness property at intake**, with a reason,
and that becomes the gate. The other metrics are measured and reported but do not gate. For clinical
and risk-scoring use cases the primary property was almost always calibration within group, because
a score that means different things for different people is a direct patient-safety problem. For
allocation use cases it was coverage parity conditional on need. For LLM quality it was the subgroup
performance floor.

Then — and this is the part that mattered in a board meeting — **the model card records which
property was chosen, which was given up, and who accepted that trade-off.** A governance framework
that pretends the conflict does not exist produces documents nobody can defend. One that names the
choice produces a decision somebody owns.

<!--
> 🖼 **Figure 1 — You can hold one corner, not three.** _(image to generate)_
>
> - **Type:** illustration
> - **Shows:** that the fairness metric conflicts are mathematical rather than a tooling gap, so the
>   governance act is choosing a corner and recording it — the picture I needed when an executive
>   asked for a single fairness score.
> - **Contains:** a triangle with one property at each vertex: "Calibration within group",
>   "Equalized odds (equal TPR and FPR)", "Predictive parity (equal PPV)". A band across the centre
>   of the triangle reading "When base rates differ between groups, at most one of these holds —
>   except for a perfect classifier". Each vertex carries a short caption naming when I chose it:
>   calibration → "clinical and risk scores read as probabilities"; equalized odds → "both error
>   directions carry real cost, e.g. FWA flags"; predictive parity → "downstream capacity is
>   allocated on the flag". Below the triangle, a separate horizontal bar standing apart from it,
>   labelled "Subgroup performance floor — absolute, per cohort" with the note "does not conflict
>   with any of the three; this is the one I made mandatory", and beside it a small paired bar
>   labelled "gap ceiling — stops passing by levelling down". A one-line footer: "Declare the
>   primary property at intake. Measure the rest. Record what you gave up and who accepted it."
> - **Style:** clean conceptual diagram, flat vector, muted blue and grey tones, one accent colour
>   used only on the mandatory floor bar, no 3D, no gradients, no icons of people. Legible at 1600px
>   wide, light background, no vendor logos, no client names.
> - **File:** `images/fairness-metric-conflicts.png`
> - **Size:** 1600×900

When the image exists, replace the block above with:
`<p align="center"><img src="images/fairness-metric-conflicts.png" alt="The fairness metric conflicts" width="900"></p>`
-->

---

## Step 4 — Know the healthcare-specific traps

These are the ones encountered, plus the published ones that controls were designed against before
hitting them. None of them are caught by a generic fairness library, which is the reason this
section exists: the tooling will tell you a metric is within tolerance while the mechanism
underneath is doing damage.

### Cost as a proxy for health need

The most important known failure in healthcare AI. A widely used commercial risk algorithm used
historical healthcare **cost** as the label for health **need**. Because less money had historically
been spent on Black patients at equal levels of illness, the algorithm systematically under-ranked
them. At the same risk score, Black patients were significantly sicker. Roughly half the disparity
persisted even after the label was changed, and Obermeyer et al. (Science, 2019) is required reading
for anyone building population health models.

**The general lesson is about label choice, not race.** Cost, utilization, prior authorization
approvals, prior investigations, and prior enrollment in a program are all _measures of what the
system did_, not measures of what the person needed. If your label is an artifact of access, your
model will reproduce the access pattern and call it risk. A proposed population-health model came
through the intake queue using a spend-based label, and the team had not thought of it as a fairness
question at all — they thought of it as the only label they had.

**The control:** question B7 at intake now asks what the label is and whether it is an outcome or a
decision. If the label is a decision somebody made, you are modelling the decision-maker, which is
treated as a Tier-raising fact. Where possible teams were pushed toward a clinical outcome —
avoidable admission, uncontrolled condition, gap in evidence-based care — rather than a spend or an
approval. Where that was not possible, it goes in the card and the disparity gets tested explicitly
rather than assumed away.

### Label bias in historical utilization

The same mechanism, broader. Models trained on historical claims learn who got care, not who needed
it. Members with transport barriers, no paid sick leave, language barriers, or no established
primary care relationship appear "low risk" because they appear rarely. Then the model deprioritizes
them, they appear even less, and the next training cycle is more confident.

**The control:** test on a need-anchored cohort, not a utilization-anchored one. Build a synthetic
or observed cohort where need is known independently of utilization, and check performance there. In
production the feedback loop itself became a monitored signal: is the share of outreach going to
previously-unengaged members falling over time? That trend line is the early warning, and it is
cheap. Nobody would have asked for it, because the aggregate quality rate looks fine the whole way
down.

### Race-corrected clinical algorithms baked into your inputs

A number of established clinical formulas applied race-based correction factors — kidney function
estimation (eGFR), lung function reference equations, the VBAC calculator, several risk scores — and
the field has been actively removing them, with eGFR race coefficients withdrawn by the NKF-ASN task
force in 2021. The problem for an AI platform is that **these corrections are already inside your
data**. If your source system computed a race-adjusted eGFR, your model inherits it as a feature
whether or not you include race, and your fairness test will not see it because race was never a
column in your model.

**The control:** audit derived clinical values in the feature set for embedded race or ethnicity
coefficients, document which ones are present, and prefer the race-free formulation where the source
system offers both. This is a data lineage question before it is a fairness question, and it is the
clearest return ever delivered by end-to-end lineage built on the data platform for an entirely
unrelated reason. Without lineage you cannot answer it at all.

### Proxy leakage

Remove race and the model finds ZIP code, surname frequency, preferred language, insurance product,
pharmacy chain, or the particular clinic that serves a neighborhood. "We do not use protected
attributes" is not a fairness claim; it is a statement about your column list.

**The control:** an adversarial probe. Train a small model to predict the sensitive attribute from
the production feature set. If it does well, your features carry the attribute and removal bought
you nothing. That recoverability figure became a reported number in the model card, because it is
far more informative than the declaration it replaced — and because once it is a number, the
conversation is about the features rather than about intent.

### Small cells and the suppression trap

Intersectional analysis is where disparities usually live and where your sample runs out. A cohort
of 11 members gives you a meaningless rate and, in a report, a re-identification risk.

**The control:** a fixed minimum cell size — n=30 for scoring and n=11 as the hard suppression floor
for anything reportable — plus a rule that an undersized cohort is **escalated, not dropped**. That
second half is the part that matters. The first harness dropped small cohorts silently and the
reports looked clean, which meant the framework was systematically ignoring the smallest groups:
exactly the ones most likely to be harmed. "Insufficient sample" is now a visible result with an
owner and a plan. Where cells are too small, aggregate over a longer window or pool across related
cohorts and say that you did.

### Base rate differences that are real versus artifactual

Some differences in outcome rates reflect genuine epidemiology. Some reflect differential access,
differential documentation, or differential coding intensity. Treating the second kind as real is
how you launder a disparity into a model. Distinguishing them is clinical work, and a data science
team that treated it as a statistics question produced a confidently wrong answer. That is why a
clinical SME with allocated hours became a requirement for Tier 1 fairness review rather than an
invitation.

### Fairness in LLM systems specifically

Classical fairness metrics assume a label and a prediction. A generative system has neither in the
usual sense, and the first attempt to apply the classical gate set to a retrieval assistant produced
nothing useful. This is the set of five tests built instead:

- **Quality parity.** Run the golden set cut by cohort-relevant characteristics: language, reading
  level, question complexity, dialect, name forms. Gate on a subgroup performance floor.
- **Refusal parity.** Measure whether the system refuses or hedges more for some phrasings or
  populations. Differential over-refusal is a real access harm and it is easy to miss, because
  refusals look like safety.
- **Counterfactual name and attribute swaps.** Change only the member's name or stated language in
  an otherwise identical question and diff the answers. Any substantive difference is a finding.
- **Representational harms in generated text.** Stereotyped or demeaning language, assumptions about
  compliance or capability. This needs human review on a sampled basis; automated scoring is weak
  here and claiming otherwise is overselling.
- **Retrieval equity.** If the corpus has better documentation for some plans, products, or
  languages than others, the system is worse for those members no matter how good the model is. Test
  retrieval hit rate by corpus segment. This was a more common root cause than model bias.

---

## Step 5 — What happens when a model fails a fairness gate

A gate with no defined consequence is a metric. This ladder did not exist the first time a model
failed, and the gap cost a fortnight and most of a working relationship.

> **Pattern — Human-in-the-loop (HITL) oversight:** When a model fails its floor, lowering autonomy
> and adding human review for the affected cohort is a defined rung on the escalation ladder, not an
> ad-hoc exception negotiated under deadline.

What happened: a worklist model cleared every other gate and missed its floor on one cohort. The
promotion was blocked. The delivery team's position was that the cohort was small, the miss was
inside the noise, and the release had a committed date — all three of which were partly true. The
sponsor escalated past the gate. With no written consequence to point at, the argument was about
judgement rather than about the system, which is the worst ground to fight on. The mechanism
eventually surfaced: one product line had a documentation gap that made its members look lower-risk,
so it was a data problem, and fixing the corpus took days rather than the re-training cycle everyone
had braced for. The model was never the problem.

So the ladder below was written, in rank order, and published before the next failure. It changed
the conversation from whether to ship to which rung the case was on. You work down it, and you do
not skip to the bottom because the bottom is cheap.

```mermaid
flowchart TD
    FAIL["Fairness gate fails<br/>(floor breach or gap ceiling breach)"] --> HOLD["Promotion blocked.<br/>Nothing ships while this is open."]

    HOLD --> DIAG["1. Diagnose the mechanism<br/>Is it the label, the features, the sample,<br/>the threshold, or the corpus?<br/>Owner: ML eng + clinical/domain SME"]

    DIAG --> Q1{"Is the cohort<br/>large enough to<br/>be a real signal?"}
    Q1 -->|"No, n below floor"| ESC["Escalate as 'insufficient evidence'.<br/>Expand the sample. Do NOT pass by default.<br/>Ship only with compensating monitoring<br/>and a named acceptance."]
    Q1 -->|"Yes"| L1

    L1["2. Fix the data<br/>Re-label away from a decision proxy,<br/>re-balance the sample, fix the corpus gap,<br/>remove an embedded race correction"]
    L1 --> RETEST1{"Retest"}
    RETEST1 -->|"Pass"| PASS["Gate closed.<br/>Record the mechanism and the fix in the card."]
    RETEST1 -->|"Fail"| L2

    L2["3. Fix the model<br/>Per-group calibration, threshold adjustment<br/>against an explicit objective,<br/>constrained training"]
    L2 --> RETEST2{"Retest"}
    RETEST2 -->|"Pass"| PASS
    RETEST2 -->|"Fail"| L3

    L3["4. Narrow the scope<br/>Deploy only on the population where<br/>the floor is met. State the exclusion<br/>in the model card."]
    L3 --> RETEST3{"Acceptable<br/>as scoped?"}
    RETEST3 -->|"Yes"| PASS
    RETEST3 -->|"No"| L4

    L4["5. Add or strengthen human review<br/>Lower autonomy for the affected cohort.<br/>Re-tier if autonomy changes."]
    L4 --> RETEST4{"Residual risk<br/>acceptable?"}
    RETEST4 -->|"Yes, accepted by<br/>a named owner at the board"| PASS
    RETEST4 -->|"No"| STOP["6. Do not deploy.<br/>Record the decision and why,<br/>so it is not re-proposed blind."]
```

Four things about this ladder in practice:

- **Step 1 is not optional and it is where the value is.** Most fairness failures investigated were
  data or corpus problems, not model problems: a missing document set for one product line, a label
  derived from an approval decision, a cohort under-represented because of an enrollment join. Going
  straight to threshold tuning hides the cause, and the cause usually affects more than fairness —
  in two cases the same defect was quietly degrading the model for everybody.
- **Per-group thresholds are legally and ethically loaded, and no engineer sets them unilaterally.**
  Setting a different decision threshold by protected group may be unlawful depending on
  jurisdiction and use. Every such request was routed to counsel. Per-group _calibration_ is a
  different and generally more defensible intervention than per-group _thresholds_, and
  distinguishing the two in writing saved a lot of circular argument.
- **Narrowing scope is underrated and took arguing for.** "This model is approved for the commercial
  population and not for Medicaid, because the floor could not be met there" is an honest, auditable,
  shippable answer, and it is far better than a model quietly deployed everywhere with a footnote.
  Teams read it as a loss. It is the step that let several use cases ship at all.
- **"Do not deploy" has to actually happen sometimes.** One use case was stopped at the bottom of
  this ladder, and that decision went to the board rather than being made quietly, because a visible
  rejection is what makes every subsequent approval mean something. If your framework has never
  produced a rejection, your gates are decorative, and everyone involved knows it.

---

## What the gate looks like in CI

Fairness moved out of notebooks and into the promotion pipeline as a job, because the notebook
version was run once per use case by whoever had time and could not be re-run six months later. The
thresholds, cohorts, and suppression rules are configuration in the repository, reviewed in pull
requests like any other code. See [`evaluation-gates.md`](evaluation-gates.md) for the full gate
config and the threshold-setting method.

If you build only one thing from this file, build this. It is the minimum viable version and it is
still worth far more than a fairness paragraph in a document:

- Cohorts defined in config, pre-registered at intake, not chosen after seeing results
- One absolute floor per cohort on the operating metric, derived from an operational minimum
- One gap ceiling across cohorts
- Smallest-cell count reported on every run, with undersized cohorts escalated rather than dropped
- Results written into the model card by the pipeline, not by a person
- Recomputed monthly in production, not only at release, because the population moves

---

## Lessons learned

- **Pre-register cohorts earlier.** For the first several use cases, fairness cohorts were chosen
  during evaluation. Even with good intent, that invites selecting the cut that passes. Moving
  cohort definition to intake, before any results exist, was the single biggest improvement in the
  credibility of the output.
- **Validate the harness before trusting it.** Fairness tests ran for months before anyone asked
  whether they could detect a deliberately planted disparity. For some cohort sizes they could not.
  That was an uncomfortable finding and it should have come first.
- **Budget clinical time explicitly.** Distinguishing a real base-rate difference from an
  artifactual one is clinical work. Treating it as a data science task produced confident wrong
  answers. Tier 1 fairness review now has a named clinical reviewer and allocated hours.
- **Stop promising a fairness dashboard.** Executives want one number. There is no one number, and
  the impossibility results mean there cannot be. What worked better was a per-use-case statement:
  this is the harm, this is the metric, this is the floor, this is what was given up, this person
  accepted it.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
