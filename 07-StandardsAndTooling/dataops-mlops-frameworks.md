# Frameworks: Adopt Three, Borrow From Six, Skim The Rest

**There are more data and AI frameworks than any organisation can implement, and the ones that look
most comprehensive are usually the ones to borrow from rather than adopt. A framework earns
adoption only when it changes what people do on a Tuesday.**

**Challenge** — There are more data and AI frameworks than any organisation can implement, and the hard part is deciding which few to adopt rather than borrow from or skim.

**Industry problem** — Maturity assessments routinely cite six frameworks where a working practice runs on two or three, so effort scatters across reference libraries instead of landing on the few that change behaviour.

**Approach** — Built one control set on NIST AI RMF, ISO/IEC 42001, HTI-1 and HIPAA and mapped it four ways, then gave each framework an explicit adopt / borrow / skim verdict drawn from direct practice.

**Standard pattern** — Control-set mapping to NIST AI RMF, ISO/IEC 42001, HTI-1 and HIPAA, paired with a framework adopt / borrow / skim discipline.

**Outcome** — That single mapped implementation cut AI approval time from 12 weeks to 3 and carried 25+ generative AI use cases to production (career outcome).

Every maturity assessment handed over cited six frameworks. Every practice that actually
worked ran on two or three, used precisely, with the rest supplying vocabulary.

These calls are owned here, not surveyed. Built the Data Governance Office and its operating model,
built the Responsible AI governance framework that became the approval path for the AI portfolio,
chaired the design review and solution approval boards that enforce the engineering standards, and
designed the 40-person operating model those standards run through. The posture is TOGAF-aligned
rather than TOGAF-compliant, and that distinction is itself one of the calls in this file. So this
is not a survey. It is a working reference: what each framework is, who publishes it, what it is
genuinely good for, what it does not cover, and how it was used or adapted. It ends with an adopt /
borrow / skim verdict on each one, naming which were formally adopted — owner assigned, measured —
and which were only borrowed from.

The result, in practice: the governance framework built on NIST AI RMF, ISO/IEC 42001, HTI-1 and
HIPAA — one implementation producing evidence for several audits — cut AI approval time from **12
weeks to 3** and carried **25+ generative AI use cases** to production. The Data Governance Office
stood up on a borrowed DAMA structure took data quality from **68% to 91%** at a **98% regulatory
audit pass rate** across **12 domains**.

> **Provenance.** These are career outcomes. The framework descriptions here are independent
> reference material drawn from the published standards. No client systems, proprietary code, or
> PHI.

The mapping below is the whole trick, and it is the reason the approval time fell. The approach was
not four governance programmes but one control set mapped four ways.

```mermaid
flowchart LR
    subgraph S["What was adopted"]
      N["NIST AI RMF<br/>Govern · Map · Measure · Manage"]
      I["ISO/IEC 42001<br/>management system clauses"]
      H["HTI-1 Predictive DSI<br/>31 source attributes"]
      P["HIPAA Security Rule<br/>safeguards"]
    end

    N --> C["One control set:<br/>intake · risk tier · evals ·<br/>model card · approval record ·<br/>monitoring"]
    I --> C
    H --> C
    P --> C

    C --> A1["Internal audit"]
    C --> A2["Client governance board"]
    C --> A3["Regulatory audit"]
    C --> A4["Certification readiness"]

    style C fill:#1b5e20,color:#ffffff
```

NIST supplied the structure. ISO supplied the evidence shape. HTI-1 supplied the disclosure schema.
HIPAA supplied the safeguards. Four frameworks, one implementation, one set of artifacts collected
once — which is why approvals went from twelve weeks to three rather than from twelve to fourteen.

> **Pattern — control-set mapping:** One control set built once and mapped to NIST AI RMF, ISO/IEC
> 42001, HTI-1 and HIPAA produces evidence for several audits from a single implementation.

## Data management and governance

### DAMA-DMBOK2

**What and who.** The Data Management Body of Knowledge, 2nd edition, published by DAMA
International (2017). Eleven knowledge areas arranged around data governance at the centre:
architecture, modeling and design, storage and operations, security, integration and
interoperability, document and content management, reference and master data, data warehousing and
BI, metadata, and data quality.

**Good for.** A complete checklist of the capabilities a data function needs, and a shared
vocabulary that stops a governance programme from being whatever the loudest stakeholder thinks it
is. It is the best available map of the territory.

**Does not cover.** How to do any of it. DMBOK is descriptive, not prescriptive — no sequencing, no
maturity scoring, no cloud-era specifics, nothing on ML or LLM data. It is a reference, not a plan.

**How it was used.** As the capability inventory for standing up a Data Governance Office, and
nothing more. The knowledge areas served as a gap assessment grid; the four with the worst gaps —
data quality, metadata, reference and master data, and security — set the operating model, and the
rest were left aside. Attempting all eleven would have produced a document instead of a function.

### EDM Council DCAM

**What and who.** The Data Management Capability Assessment Model, from the EDM Council. Capability
components with scored maturity levels and defined evidence for each level, originating in financial
services.

**Good for.** Scoring. Unlike DMBOK it is built to be assessed against, so it produces a baseline, a
target and a defensible delta — which is what you need to get a governance programme funded.

**Does not cover.** Domain specifics. It carries financial-services DNA, so healthcare concerns like
HIPAA minimum necessary, HEDIS measure certification or risk adjustment data integrity need to be
added as local extensions.

**How it was used.** Borrowed the scoring discipline rather than the model. A healthcare-specific
maturity rubric was built on DCAM's structure — defined levels, required evidence per level,
independent assessment — because an executive conversation about an unfunded gap needs a number and
an artifact, not an opinion.

### CMMI Data Management Maturity model

**What and who.** The DMM model, published by the CMMI Institute (now part of ISACA) in 2014. Six
categories — data management strategy, data governance, data quality, platform and architecture,
data operations, supporting processes — across five maturity levels.

**Good for.** Organisations already fluent in CMMI, where the five-level language travels without
explanation.

**Does not cover.** Anything built after roughly 2014. It predates the lakehouse, data mesh,
streaming-first architectures and all of modern ML, and has seen little visible investment since.

**How it was used.** Read once, level definitions borrowed, nothing adopted. Treat it as a
historical reference.

### ISO/IEC 11179 and ISO/IEC 38505

**What and who.** ISO/IEC 11179 is the multi-part standard for metadata registries — how to specify
and register data element definitions so they are unambiguous across systems. ISO/IEC 38505-1
applies the ISO/IEC 38500 IT governance model (evaluate, direct, monitor) specifically to data,
giving boards an accountability framework.

**Good for.** 11179 is genuinely useful if you are building a canonical data dictionary that has to
survive multiple systems and vendors — it is the discipline behind a data element having one
definition, one permissible value set and one owner. 38505 is useful for framing data governance to
a board in language they already use for IT governance.

**Does not cover.** 11179 says nothing about physical implementation or lineage. 38505 is governance
framing with no operational content.

**How it was used.** 11179's discipline shows up in the data element definitions behind data
contracts — name, definition, data type, permissible values, steward — even though the standard was
never cited in a design review. 38505 was used once, to structure a board-level data accountability
discussion.

### FAIR data principles

**What and who.** Findable, Accessible, Interoperable, Reusable. Published by Wilkinson et al. in
_Scientific Data_ (2016) and carried forward by the GO FAIR initiative. Originated in scholarly and
life-sciences data sharing.

**Good for.** The clearest short articulation of what makes data usable by someone who did not
create it. "Findable" means persistent identifiers and rich metadata. "Interoperable" means shared
vocabularies — in healthcare that maps directly onto SNOMED, LOINC, ICD-10 and FHIR. Four words you
can hold in your head, which is worth more than most hundred-page frameworks.

**Does not cover.** Access control and consent. FAIR says "accessible under clearly defined
conditions," and in a HIPAA estate those conditions are the hard part. FAIR is also silent on
quality — findable, accessible, interoperable and wrong is possible.

**How it was used.** As the acceptance criteria for a data product in the data products marketplace.
A product was not publishable until it had a persistent identifier, published metadata, standard
code systems on its clinical fields and documented access conditions. FAIR gave that checklist a
name people remembered.

## DataOps

### The DataOps Manifesto

**What and who.** Eighteen principles published at dataopsmanifesto.org, modelled on the Agile
Manifesto, applying lean and DevOps thinking to analytics: ship continuously, value working
analytics, embrace change, monitor quality and performance, treat analytics as code, orchestrate
everything, reduce heroism, reflect and improve.

**Good for.** Shifting the conversation from "data projects" to "a data product pipeline that is
always running." The principles that do the most work in practice are _analytics is code_,
_orchestrate everything_ and _reduce heroism_ — that last one is the honest diagnosis of most data
teams, where delivery depends on three people who know which pipeline to restart.

**Does not cover.** Implementation, tooling or measurement. There is no DataOps maturity model in
the manifesto and no metrics.

**How it was used.** As the framing for an engineering standards practice: everything in version
control, every pipeline deployed through CI/CD, no manual production changes, quality checks as
code. Cutting failed-load incidents **70%** and holding pipeline reliability at **99%** across **4M
claims records per day** came from applying those three principles, not from new tooling.

### DataOps maturity models

**What and who.** No canonical publisher. Multiple vendor and consultancy models exist, typically
five levels from manual and ad hoc, through version-controlled and orchestrated, to automated
testing and continuous delivery, to self-service and fully observable.

**Good for.** A quick shared read on where a team actually is. Useful in a roadmap conversation.

**Does not cover.** Comparability. Because every model is different, a level 3 in one is a level 2
in another, and a vendor model always places the gap where their product sits.

**How it was used.** A custom five-level model with explicit evidence per level — version control,
automated tests, deployment automation, observability, self-service — was written and used to
assess teams quarterly. The value was entirely in the conversation it structured, not in the score.

### Data contracts and data SLOs

**What and who.** Community practice rather than a single standard. The Open Data Contract Standard
is the most developed specification attempt. A contract specifies schema, semantics, quality
expectations, freshness, ownership and a versioning and deprecation policy. Data SLOs borrow SRE
practice: define service level indicators (freshness, completeness, validity), set objectives, and
treat the gap as an error budget.

**Good for.** Stopping silent breakage, which is the dominant failure mode in a distributed data
estate. A contract makes a producer's obligation explicit and enforceable in CI, so a breaking
change fails a build instead of a dashboard. SLOs make quality negotiable with numbers instead of
adjectives.

**Does not cover.** Organisational will. A contract only works if someone is accountable for
breaking it, which means data product ownership has to exist first.

**How it was used.** Data contracts and delivery SLAs were the mechanism that made domain ownership
real across **12 domains**. Each data product published a contract; breaking changes required a
version bump and a deprecation window; freshness and completeness SLOs were monitored and reported.
This is the single highest-return, lowest-glamour practice in this file. It is also the one most
often skipped because it has no product to buy.

### Write-Audit-Publish

**What and who.** An engineering pattern, popularised at Netflix. Write data to a staging location,
run quality audits against it, and publish to the consumer-visible location only if the audits pass.

**Good for.** Preventing bad data from ever being visible, rather than detecting it afterwards. In
regulated reporting that distinction matters — a dashboard that was briefly wrong is a finding. Open
table formats make WAP cheap: branching, staged commits and atomic metadata swaps give you the
publish step almost for free.

**Does not cover.** What to do when audits fail repeatedly, or how to backfill. You still need
replay and reconciliation design.

**How it was used.** Standard practice on the silver-to-gold transition in every lakehouse designed.
Gold-layer tables feeding regulatory reporting were never written to directly.

### The medallion architecture as a DataOps convention

**What and who.** Databricks' naming convention for a layered lakehouse: bronze, silver, gold.

**Good for.** It is underrated as a _process_ convention rather than a storage one. Because the
layers have agreed meanings, you can standardise idempotent ingestion at bronze, quality gates at
silver, and semantic ownership at gold. New engineers know where their work belongs on day one. That
consistency is worth more than the layering itself.

**Does not cover.** It is a convention, not a standard. "Silver" means different things in different
shops unless you write down what it means in yours.

**How it was used.** The layer contracts were written explicitly into the engineering standards:
bronze is append-only and source-faithful with no business logic; silver is deduplicated, conformed
and quality-gated; gold is modeled, owned and contract-published. That written definition cut a
recurring design-review argument to zero.

### Data reliability engineering

**What and who.** Not a published framework — an idea borrowed wholesale from Google's SRE practice
and applied to data. Error budgets, SLIs and SLOs, blameless postmortems, toil reduction, and the
principle that reliability is a feature you invest in rather than a state you achieve.

**Good for.** Making reliability a budgeted engineering concern rather than an on-call burden. The
error budget concept is the most useful import: it gives a team explicit permission to ship until
the budget is spent, and explicit obligation to stop when it is.

**Does not cover.** The data-specific failure modes. SRE assumes a service you can health-check.
Data failures are often silent and semantic — a correct-looking pipeline loading the wrong vintage
of a reference table. You need freshness, volume, schema and distribution checks that SRE does not
describe.

**How it was used.** Error budgets per data product against freshness and completeness SLOs, with
blameless incident reviews. This is what moved reliability from heroics to engineering.

## MLOps and LLMOps

### Google's MLOps maturity levels and Rules of Machine Learning

**What and who.** Google Cloud's "MLOps: Continuous delivery and automation pipelines in machine
learning" defines three levels: level 0, manual process; level 1, ML pipeline automation with
continuous training; level 2, CI/CD pipeline automation. Separately, Martin Zinkevich's _Rules of
Machine Learning_ gives 43 engineering rules from Google's production experience.

**Good for.** The maturity levels are the clearest short description of what "doing MLOps" actually
means, and they are honest that level 0 is where most teams are. The Rules are better than most ML
textbooks on the things that break in production: ship a simple model with good infrastructure
before a complex model; measure before you optimise; watch for training-serving skew; do not
over-engineer the first version.

**Does not cover.** Governance, risk, fairness or regulatory evidence. Both are engineering
documents. Neither says anything about LLMs.

**How it was used.** The three levels set ModelOps targets per use case — low-risk, low-churn models
stay at level 1, models with drift exposure go to level 2. Rule 1, "don't be afraid to launch a
product without machine learning," has killed more bad AI use cases at intake than any risk
framework.

### Microsoft's MLOps maturity model

**What and who.** A five-stage model (0 through 4) in Azure Architecture Center, from no MLOps
through repeatable training, automated deployment, automated retraining, to full automation with
monitored retraining.

**Good for.** Five levels give you finer roadmap granularity than Google's three, and it is explicit
about the people, process and technology changes at each stage — which is what an organisational
roadmap needs.

**Does not cover.** Platform neutrality, in practice. It assumes Azure ML shapes.

**How it was used.** As the stage definitions in a platform roadmap, mapped onto whichever cloud the
workstream was on.

### Databricks MLOps and the Big Book of MLOps

**What and who.** Databricks' reference architecture and guidance, built around MLflow, Unity
Catalog and workspace-per-environment deployment, with a strong opinion: promote code, not models,
across environments.

**Good for.** It is the most concrete, implementable MLOps reference available, because it comes
with real architecture rather than a diagram of boxes. The deploy-code-not-models stance is correct
and non-obvious: retraining in each environment with that environment's data gives you a
reproducible pipeline instead of an artifact you cannot rebuild.

**Does not cover.** Anything off-platform, and the governance and risk layer.

**How it was used.** As the base architecture for ModelOps on the lakehouse, adapted to add the
Responsible AI gates — model cards, fairness evaluation, approval records — that the reference
architecture does not include. The platform reference supplied CI/CD, drift monitoring and automated
evaluation; sustaining a **98% quality SLA** across production models at **6,000 active users** and
**35K conversations per month** needed both halves.

### CRISP-DM and its ML successors

**What and who.** The Cross-Industry Standard Process for Data Mining, developed by an industry
consortium in the late 1990s. Six phases: business understanding, data understanding, data
preparation, modeling, evaluation, deployment. CRISP-ML(Q) is the modern successor, adding quality
assurance and a monitoring-and-maintenance phase.

**Good for.** CRISP-DM's first phase is still the most valuable thing in it. "Business
understanding" before data understanding is the step teams skip, and skipping it is why models get
built that nobody deploys. It is also useful shared language with non-engineering stakeholders.

**Does not cover.** Everything after deployment. CRISP-DM treats deployment as the last phase of a
project, which is exactly the wrong mental model for a production ML system. Its waterfall shape is
also a poor fit for iterative work.

**How it was used.** The intake and framing discipline only. The use-case intake template is
recognisably CRISP-DM's business understanding phase with risk tiering and feasibility scoring
added. Beyond intake, CD4ML takes over.

### CD4ML — Continuous Delivery for Machine Learning

**What and who.** Thoughtworks' articulation of ML delivery as a continuous delivery problem, with
three versioned axes — code, data and model — and the full pipeline from data ingestion through
automated testing, deployment and monitoring.

**Good for.** It is the correct mental model. Naming the three independently versioned axes is the
insight: your reproducibility story has to cover all three, and most teams version only code. It
also makes explicit that ML needs its own testing types, not just unit tests.

**Does not cover.** Prescriptive tooling or governance. It is a practice description.

**How it was used.** The three-axis versioning requirement went straight into the engineering
standards: no model promoted without a pinned code commit, a pinned data version and a registered
model artifact. LLM work added two more axes — prompt version and retrieval index version —
because without them a regression is unattributable.

### The ML Test Score

**What and who.** "The ML Test Score: A Rubric for ML Production Readiness and Technical Debt
Reduction," Breck et al. (Google, 2017). Twenty-eight specific tests across four areas: features and
data, model development, ML infrastructure, and monitoring, each scored.

**Good for.** It is the most actionable production-readiness artifact in this file, because it is
concrete. "Test that all input features have a defined distribution and that distribution is
monitored." "Test that the model is not worse than a simple baseline." A reviewer can check these; a
reviewer cannot check "has good MLOps practice."

**Does not cover.** Fairness, explainability, regulatory evidence and LLM-specific concerns. It also
predates generative AI entirely.

**How it was used.** Adapted into the production-readiness gate in the approval path, with healthcare
and LLM additions: fairness evaluation across demographic cohorts, clinician review where a decision
affects care, prompt-injection testing, retrieval groundedness and citation checks, and cost per
request against a budget. The rubric structure — specific, checkable tests with a score — is what
carried over.

### Model cards and datasheets for datasets

**What and who.** Model Cards for Model Reporting, Mitchell et al. (2019). Datasheets for Datasets,
Gebru et al. (2018). Two documentation standards: one describes a model's intended use, performance
disaggregated across groups, and limitations; the other describes a dataset's motivation,
composition, collection process and recommended uses.

**Good for.** Model cards are the most widely adopted AI documentation standard and the single
artifact that most reliably forces honest conversation about a model's limits, because disaggregated
performance reporting is hard to fudge. Datasheets are less adopted and arguably more valuable in
healthcare, where the dataset's collection context — which populations, which lines of business,
which years, which coding practices — determines whether a model generalises at all.

**Does not cover.** Enforcement. Both are templates. A model card nobody reads before approval is
documentation theatre.

**How it was used.** The model card is a required artifact at the approval gate, not a post-hoc
write-up, and it must include cohort-disaggregated performance. Making it a gate artifact is what
turned it from documentation into a control. Templates and worked examples are in
[`../01-ResponsibleAI/`](../01-ResponsibleAI/).

### How LLMOps differs

There is no published framework for this yet, so this table was written from practice. It was needed
because teams kept arriving with LLM systems governed on MLOps assumptions, and the gaps were always
in the same places.

| Dimension        | Classical MLOps                       | LLMOps                                                                                                                |
| ---------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Primary artifact | A trained model you own               | A prompt, a retrieval index and a third-party model you do not own                                                    |
| Versioning axes  | Code, data, model                     | Code, data, model, **prompt, retrieval index, tool definitions**                                                      |
| Change trigger   | Retraining                            | Prompt edit, index refresh, vendor model deprecation                                                                  |
| Testing          | Held-out metrics                      | LLM-as-judge and rubric evals, groundedness, citation accuracy, red-team suites, **trajectory evaluation** for agents |
| Quality gate     | Threshold on a metric                 | **Eval suite as a release gate in CI**, with regression detection on a curated set                                    |
| Drift            | Data and concept drift in your inputs | All of that, plus **the vendor changing the model underneath you**                                                    |
| Cost             | Training cost, amortised              | **Per-request cost as a first-class SLO**, variable per request and per model                                         |
| Latency          | Usually stable                        | Highly variable, especially with agents and tool calls                                                                |
| Failure mode     | Degraded accuracy                     | Confident fabrication, prompt injection, data leakage through context                                                 |

Three consequences drive the design. **Eval-as-gate:** no prompt or index change ships without
passing a curated eval suite in CI, because prompt changes are deceptively cheap to make and have no
compile-time safety. **Cost as an SLO:** token budgets per use case, model tiering and routing, and
per-use-case unit cost reporting, treated as an availability-class obligation rather than a finance
report — that discipline cut AI platform run-rate cost **40%, roughly $400K annually**, and the
detail is in [`../06-AIFinOps/`](../06-AIFinOps/). **Vendor model lifecycle:** a deprecation plan
and a re-evaluation trigger for every production use case, because the model under an application
will be retired on someone else's schedule.

## AI governance and risk

### NIST AI RMF and the Generative AI Profile

**What and who.** The AI Risk Management Framework 1.0, published by NIST in January 2023.
Voluntary, organised into four functions — Govern, Map, Measure, Manage — with categories and
subcategories, plus a companion Playbook. The Generative AI Profile (NIST AI 600-1, July 2024) adds
a cross-sectoral profile for generative AI risks.

**Good for.** It is the best-structured AI governance framework available and the one US regulators
and auditors recognise. The Govern/Map/Measure/Manage split maps cleanly onto an approval path:
Govern is your policy and board, Map is intake and risk tiering, Measure is evaluation, Manage is
monitoring and response. The GenAI Profile's risk taxonomy — confabulation, data privacy, harmful
bias, information integrity, value chain and component integration — is a usable intake checklist.

**Does not cover.** It is deliberately non-prescriptive: no controls, no thresholds, no evidence
requirements, nothing certifiable. You cannot be audited against it, and you cannot hand it to an
engineer as a specification.

**How it was used.** As the backbone of the Responsible AI governance framework. The four functions
became the structure; the GenAI Profile risk categories became the intake questionnaire. Each
function was then mapped to concrete controls, artifacts and owners, because the framework stops
exactly where implementation starts. That mapping is what produced a single control set generating
evidence for several audits at once, and it is why approvals went from **12 weeks to 3**.

### ISO/IEC 42001 and ISO/IEC 23894

**What and who.** ISO/IEC 42001:2023 specifies requirements for an AI management system (AIMS) and
is **certifiable** — the AI equivalent of ISO/IEC 27001, with the same management-system shape:
scope, policy, roles, risk assessment, controls, internal audit, management review, continual
improvement. ISO/IEC 23894:2023 is guidance on AI risk management, aligned to ISO 31000, and is not
certifiable.

**Good for.** 42001 is the answer when a client, partner or board asks for independent evidence that
your AI governance is real. Certifiability is the whole point — NIST AI RMF gives you a good
framework but no certificate. It also forces the unglamorous management-system mechanics (internal
audit, management review) that keep a framework from decaying into a document.

**Does not cover.** Technical specifics. 42001 tells you to have a risk process; it does not tell
you how to test a model for bias. It also carries real audit and surveillance cost.

**How it was used.** Structured the AI management system to 42001's clauses so that certification
would be a documentation exercise rather than a rebuild, with NIST AI RMF for the operational
framing. Pairing them is the recommended pattern: **NIST for structure, ISO for evidence.** 23894
was read once and borrowed from.

### The EU AI Act, and why a US payer still cares

**What and who.** Regulation (EU) 2024/1689. Risk-based: unacceptable-risk practices prohibited;
high-risk systems subject to conformity assessment, risk management, data governance, technical
documentation, logging, human oversight and accuracy obligations; limited-risk systems subject to
transparency duties; minimal-risk largely unregulated. Separate obligations for general-purpose AI
models. Obligations phase in over several years.

**Good for.** It is the most detailed articulation anywhere of what a regulator thinks a high-risk
AI system must document. Even with no EU exposure, the high-risk Annex requirements are an excellent
specification for what "adequately documented" means.

**Does not cover.** US healthcare specifics. HIPAA, HTI-1, state insurance regulation and CMS
programme rules are all outside it.

**Why a US payer cares anyway.** Three reasons, in order of likelihood. Your vendors are
multinational and will standardise their AI documentation on the strictest regime they face, so you
will receive EU-shaped artifacts. Your parent, reinsurer or partner may have EU exposure that flows
down contractually. And US state AI legislation and NAIC model bulletins are visibly borrowing the
risk-tiering structure, so building to it now is cheaper than retrofitting.

**How it was used.** Benchmarked the risk tiering against the Act's classes to check that nothing
tiered as low risk would be high risk under the Act. Two use cases moved up a tier as a result.
That is the right use of a regulation one is not subject to.

### HTI-1, Predictive DSI and FAVES

**What and who.** The ONC (now ASTP/ONC) Health Data, Technology, and Interoperability final rule,
HTI-1, finalised in late 2023 and published in January 2024. Its decision support intervention (DSI)
certification criterion requires certified health IT to disclose a defined set of **31 source
attributes** for each Predictive DSI — covering the intervention's purpose, development details,
training data, fairness assessment, validation, performance, maintenance and update process — and to
have risk management practices for them. FAVES is the associated quality principle: Fair,
Appropriate, Valid, Effective and Safe.

**Good for.** This is the most directly applicable AI transparency requirement in US healthcare, and
the 31 source attributes are effectively a mandated model card with a specified schema. If you are
building predictive models that touch certified health IT, this is not optional guidance.

**Does not cover.** It applies to certified health IT developers and the DSI criterion, not to every
AI system a payer or provider runs. Generative AI is only partially addressed. A payer running a
model outside certified health IT is not directly in scope.

**How it was used.** Aligned the model card template to the 31 source attributes even for use cases
outside the certification scope. The reasoning was simple: it is the clearest regulator-authored
statement of what must be disclosed about a predictive model in healthcare, it will be the baseline
expectation, and matching it costs nothing extra when done from the start. FAVES became the
plain-language framing for non-technical stakeholders, where NIST's vocabulary did not travel.

### OWASP Top 10 for LLM Applications and MITRE ATLAS

**What and who.** The OWASP Top 10 for LLM Applications (OWASP GenAI Security Project) lists the
most critical LLM application risks — prompt injection, sensitive information disclosure, supply
chain, data and model poisoning, improper output handling, excessive agency, system prompt leakage,
vector and embedding weaknesses, misinformation, and unbounded consumption. MITRE ATLAS is a
knowledge base of adversarial tactics and techniques against AI systems, structured like MITRE
ATT&CK.

**Good for.** OWASP is the security checklist for an LLM application review and the most useful
single page for a team shipping its first RAG system. **Excessive agency** and **vector and
embedding weaknesses** are the two that most consistently show up as real findings in review —
the first because agents get write access nobody scoped, the second because vector indexes inherit
no row-level security. ATLAS is for threat modeling and red-team planning, and its value is making
AI-specific attacks legible to a security team that already speaks ATT&CK.

**Does not cover.** OWASP is a risk list, not a control framework or a test suite. ATLAS catalogues
techniques without prescribing defences.

**How it was used.** OWASP's list is a required section in the security review for every LLM use
case, with a documented mitigation per applicable item. ATLAS structured the red-team exercises.
Both are security artifacts that slot into the Measure function of the NIST framing. The implemented
controls are in [`../01-ResponsibleAI/`](../01-ResponsibleAI/).

## Architecture and delivery

### TOGAF and the ADM

**What and who.** The Open Group Architecture Framework, currently TOGAF 10. Its core is the
Architecture Development Method: a preliminary phase, phases A through H (vision, business,
information systems, technology, opportunities and solutions, migration planning, implementation
governance, change management), and continuous requirements management.

**Good for.** Governance structure. TOGAF's genuine contribution is the architecture repository, the
architecture board, the compliance review process and the idea of building blocks reused across
solutions. If you need to explain to an enterprise why an architecture function exists and what it
produces, TOGAF has done that work.

**Does not cover.** Speed, and anything cloud-native. The full ADM applied literally produces more
documentation than decisions, and a strict reading does not fit iterative product delivery.

**How it was used.** TOGAF-aligned, not TOGAF-compliant, and deliberately so. What was taken: the
architecture repository, the review board, the building-block pattern and the compliance review
process. What was left: the full ADM cycle and the deliverable set. That combination is what let a
catalog of standards, patterns and reference designs cut solution design and development cycle time
**40%** — reuse is a TOGAF idea, executed at the speed of a product team.

### The C4 model

**What and who.** Simon Brown's diagramming model: four nested levels — system context, container,
component, code — with explicit notation rules.

**Good for.** Making architecture diagrams that different audiences can actually read, because the
level sets the audience. Context diagrams are for executives; container diagrams are for engineers.
It also ends the "what does this box mean" problem that kills most architecture diagrams, and it is
diff-friendly when written as code.

**Does not cover.** Deployment topology, data flow semantics and sequence. You still need deployment
diagrams and sequence diagrams.

**How it was used.** The standard for every published reference architecture, which is why
[`../04-ReferenceArchitectures/`](../04-ReferenceArchitectures/) is organised in C4 levels. One
added rule: every reference architecture must have a context diagram that fits on one slide.
Architectures nobody can explain in one picture do not get approved.

### Architecture decision records

**What and who.** A lightweight convention from Michael Nygard (2011): a short, immutable, numbered
document per significant decision — context, decision, status, consequences — stored in version
control next to the code.

**Good for.** Preserving the _why_, which is the thing that evaporates fastest and costs the most to
lose. ADRs also make deviation from a standard a cheap, legitimate, reviewable act rather than a
negotiation, which is what keeps a standards catalog from being bypassed.

**Does not cover.** Nothing much. It is the highest-value-per-effort practice in this file.

**How it was used.** Every design review decision and every documented deviation from a pattern
produces an ADR. The catalog of ADRs became a more useful onboarding artifact than the architecture
documentation, because new architects learn the reasoning instead of the conclusions.

### The cloud Well-Architected frameworks and their lenses

**What and who.** AWS Well-Architected (six pillars: operational excellence, security, reliability,
performance efficiency, cost optimisation, sustainability) with domain lenses including Data
Analytics, Machine Learning and Generative AI. The Azure Well-Architected Framework (five pillars:
reliability, security, cost optimisation, operational excellence, performance efficiency) with
service guides and workload guidance. The Google Cloud Architecture Framework, similarly structured.

**Good for.** Structured review questions a solution architect can be held to, and the lenses are
genuinely useful — the ML and generative AI lenses cover the operational concerns most AI designs
omit. They are also free, maintained, and specific to the platform you are actually on.

**Does not cover.** Vendor neutrality, and regulatory specifics. Each framework recommends its own
services, and none of them covers HIPAA.

**How it was used.** The pillars are the section headings of the design review checklist, kept
identical across clouds so that a review feels the same regardless of platform, with
platform-specific guidance underneath and a sixth section added for regulatory and privacy controls.
Consistent review structure across a multi-cloud estate is how designs stay comparable.

### Team Topologies

**What and who.** Skelton and Pais (2019). Four team types — stream-aligned, enabling,
complicated-subsystem, platform — and three interaction modes: collaboration, X-as-a-Service, and
facilitating.

**Good for.** It is the missing half of data mesh. Mesh says domains should own data products but
says little about team design; Team Topologies supplies exactly that, and the _platform team
provides X-as-a-Service to stream-aligned teams_ shape is precisely what a self-serve data platform
is. The cognitive load argument is also the best available answer to "why can't this team own one
more thing."

**Does not cover.** Data-specific concerns, and it is a book rather than a framework with artifacts.

**How it was used.** Designed a 40-person organisation across four teams and three geographies on
these lines: a platform team providing the lakehouse and governance as a service, stream-aligned
domain teams building data products on it, and a small enabling team for architecture and standards.
The interaction modes were the useful part — naming X-as-a-Service as the default stopped the
platform team being pulled into every delivery, which is the failure mode that turns a platform team
back into a central bottleneck. **90% voluntary retention** across that period, with **20 hires and
5 promotions** to senior and lead architect.

### DORA metrics and SPACE

**What and who.** DORA's four key metrics — deployment frequency, lead time for changes, change
failure rate, and failed deployment recovery time — from the DevOps Research and Assessment
programme, now at Google Cloud, published annually. SPACE (Forsgren et al., 2021) is a framework for
developer productivity across five dimensions: satisfaction and wellbeing, performance, activity,
communication and collaboration, efficiency and flow.

**Good for.** DORA's four metrics are the only engineering throughput measures that survive
executive scrutiny, because two are speed and two are stability, so neither can be gamed without
damaging another. SPACE's contribution is the explicit warning against single-metric productivity
measurement, which is what every leadership team reaches for first.

**Does not cover.** DORA was built for software delivery, and the mapping to data pipelines and ML
models needs thought — "deployment" for a model means something different, and change failure rate
for a data pipeline needs a definition of failure. Neither covers quality of outcome, only delivery.

**How it was used.** DORA's four metrics as the engineering scorecard, adapted for data and ML:
deployment frequency per pipeline and per model, lead time from merge to production, change failure
rate including data quality incidents, and time to restore a failed load. SPACE's multi-dimensional
caution is why the agentic coding adoption programme was measured on **throughput up 45%** _and_
**defect escape rate down 30%** together. Reporting throughput alone would have been misleading, and
a leadership team that sees only throughput will optimise for it.

### The FinOps Foundation Framework and FOCUS

**What and who.** The FinOps Foundation (under the Linux Foundation) publishes the FinOps Framework:
domains and capabilities covering understanding usage and cost, quantifying business value,
optimising usage and rate, and managing the FinOps practice, across an inform/optimise/operate
lifecycle. FOCUS — the FinOps Open Cost and Usage Specification — is an open specification for
billing data, so multi-cloud cost data has one schema.

**Good for.** The Framework gives cloud cost management an operating model with named capabilities
rather than a dashboard, and the inform/optimise/operate cycle is the right sequencing — you cannot
optimise what you have not allocated. FOCUS solves a real and annoying problem: three clouds with
three incompatible billing schemas.

**Does not cover.** AI-specific unit economics. Tokens, context length, model tiering, GPU
utilisation, cache hit rates and cost-per-resolved-conversation are not in the framework, and they
are where AI spend actually goes.

**How it was used.** The inform/optimise/operate cycle as the FinOps operating model, with FOCUS as
the target schema for multi-cloud cost normalisation, extended with AI-specific unit metrics — cost
per conversation, cost per document processed, cost per claim scored — because an executive cannot
govern a token count but can govern a cost per transaction. That extension is the substance of
[`../06-AIFinOps/`](../06-AIFinOps/), and it is how AI platform run-rate cost came down **40%**.

## Security and assurance

Security controls and access management for a HIPAA-regulated estate run through these five, because
the Security Rule obligation gets implemented through them — the Security Rule itself specifies
safeguards rather than controls. Somebody has to translate, and that somebody is the architect.

| Framework                                         | Publisher                     | What it is                                                                                                                                        | Relationship to the HIPAA Security Rule                                                                                                                                                                                                                                          |
| ------------------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **HITRUST CSF**                                   | HITRUST                       | A certifiable control framework that harmonises HIPAA, NIST, ISO, PCI and others into one prescriptive, scoped control set with assessment levels | The closest thing to a HIPAA certification, and widely accepted as evidence in healthcare procurement. HHS approves no HIPAA certification, so HITRUST is the market's substitute. Expensive and genuinely demanding.                                                            |
| **SOC 2 Type II**                                 | AICPA Trust Services Criteria | An attestation over a period of time on security, and optionally availability, confidentiality, processing integrity and privacy                  | The default third-party assurance artifact for a vendor review. **Insist on Type II, not Type I** — Type I is a point-in-time design opinion, Type II tests operating effectiveness over months. Read the exceptions section, which is where the information is.                 |
| **NIST Cybersecurity Framework 2.0**              | NIST                          | Six functions — Govern, Identify, Protect, Detect, Respond, Recover — as an outcome-based organising structure                                    | The best framework for _communicating_ security posture to a board, and for structuring a programme. Outcomes, not controls, so it needs 800-53 or CIS underneath it. HHS has published HIPAA Security Rule crosswalks to the CSF.                                               |
| **NIST SP 800-53 Rev. 5**                         | NIST                          | A comprehensive control catalogue across 20 control families with baselines                                                                       | The control library you draw from when the Security Rule says "implement technical safeguards" and you need specifics. Also the basis of FedRAMP, so it is unavoidable for federal-adjacent work. Too large to adopt wholesale.                                                  |
| **CIS Benchmarks and Critical Security Controls** | Center for Internet Security  | Platform-specific hardening configurations, plus a prioritised set of critical controls organised in implementation groups                        | The most immediately actionable of the five. Benchmarks are the technical baseline for your cloud and Kubernetes configuration and can be enforced as policy-as-code; the Critical Security Controls give you a defensible prioritisation when you cannot do everything at once. |

**How they were used.** One control set, mapped many ways. The HIPAA Security Rule safeguards were
implemented as concrete controls drawn from 800-53 and CIS Benchmarks, structured for reporting
under the NIST CSF functions, with SOC 2 and HITRUST as the external evidence. The reason to do it
this way is that evidence collected once satisfies several obligations — the same mechanism that got
AI approvals from 12 weeks to 3, applied to security. Teams that maintain separate control sets per
audit spend most of their effort on reconciliation.

## The verdict: adopt, borrow, or skim

This table is a verdict, not a consensus. **Adopt** means formally commit, assign an owner, and
measure against it. **Borrow** means take specific structures or artifacts and leave the rest.
**Skim** means read it once to recognise the vocabulary, then move on.

Three of these did almost all the work in practice, and they are the three to adopt first
anywhere: **data contracts and delivery SLOs**, which are what made domain ownership real across
twelve domains; **architecture decision records**, on every design review decision and every
documented deviation; and **NIST AI RMF**, as the backbone of the Responsible AI framework and the
approval path. Beyond those three, four more were formally adopted — **ISO/IEC 42001** as the
management-system shape, so certification would be a documentation exercise rather than a rebuild;
**DORA metrics** as the engineering scorecard; **C4** as the required format for every published
reference architecture; and **HTI-1's 31 source attributes** as the model card schema, even for use
cases outside the certification scope. On the security side, **CIS Benchmarks** and an external
assurance artifact — **HITRUST CSF or SOC 2 Type II** — are adopted too, because the market requires
the evidence. Each of those nine has an owner and a measurement. Everything else in the table below
was borrowed from or skimmed, and labelled so rather than listed as adopted.

> **Pattern — framework adopt / borrow / skim:** Each framework gets an explicit verdict — adopt
> (owner and measurement), borrow (take a structure, leave the rest), or skim (recognise the
> vocabulary) — so attention lands on the few that change behaviour.

<!--
> 🖼 **Figure 1 — The framework landscape, positioned by domain and by my verdict.** _(image to
> generate)_
>
> - **Type:** diagram
> - **Shows:** that the thirty-plus frameworks in this file cluster by domain, and that only a
>   handful are worth formally adopting — so a practice can see at a glance where to spend its
>   attention.
> - **Contains:** A landscape grid. Six labelled columns by domain, left to right: "Data management
>   and governance", "DataOps", "MLOps and LLMOps", "AI governance and risk", "Architecture and
>   delivery", "Security and assurance". Four labelled rows, top to bottom, by verdict: "Adopt",
>   "Borrow", "Skim", "Skip". Each framework is a small chip placed at its column-and-row
>   intersection, labelled with its short name. Adopt row: Data contracts + SLOs (DataOps); NIST AI
>   RMF, ISO/IEC 42001, HTI-1 Predictive DSI (AI governance); ADRs, C4, DORA metrics (Architecture
>   and delivery); HITRUST CSF or SOC 2 Type II, CIS Benchmarks (Security). Borrow row: DAMA-DMBOK2,
>   EDM Council DCAM, FAIR principles (Data management); DataOps Manifesto, Write-Audit-Publish
>   (DataOps); Google MLOps levels + Rules of ML, Databricks MLOps reference, CD4ML, ML Test Score,
>   Model cards and datasheets (MLOps); OWASP Top 10 for LLM Apps, MITRE ATLAS, EU AI Act (AI
>   governance); TOGAF ADM, Cloud Well-Architected, Team Topologies, FinOps Framework + FOCUS
>   (Architecture and delivery); NIST CSF 2.0, NIST SP 800-53 (Security). Skim row: ISO/IEC 11179,
>   ISO/IEC 38505, CMMI DMM (Data management); CRISP-DM, Microsoft MLOps maturity model (MLOps);
>   ISO/IEC 23894 (AI governance); SPACE (Architecture and delivery). Skip row: DataOps maturity
>   models (DataOps); Data fabric vendor frameworks (Data management). Row backgrounds tint by
>   verdict: deep green for Adopt, light blue for Borrow, pale grey for Skim, faint red for Skip.
>   Caption under the grid: "Nine adopted. The rest supply vocabulary."
> - **Style:** clean enterprise reference poster, flat vector, muted blue and grey tones with a
>   single green for the Adopt row, small clear type, legible at 1600px wide, light background, no
>   vendor logos.
> - **File:** `images/framework-landscape-verdicts.png`
> - **Size:** 1600×900

When an image is ready, the spec block above is replaced with:
`<p align="center"><img src="images/framework-landscape-verdicts.png" alt="The framework landscape positioned by domain and verdict" width="900"></p>`
-->

| Framework                         | Publisher                      | Domain                     | Call                                      | Why                                                                                                                                      |
| --------------------------------- | ------------------------------ | -------------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| NIST AI RMF + GenAI Profile       | NIST                           | AI governance              | **Adopt**                                 | Best structure available, regulator-recognised, maps directly to an approval path                                                        |
| ISO/IEC 42001                     | ISO/IEC                        | AI management system       | **Adopt** if you need external evidence   | Certifiable. The only one here that produces a certificate for AI governance                                                             |
| Data contracts and data SLOs      | Community / ODCS               | DataOps                    | **Adopt**                                 | Highest return, lowest cost, the thing that actually stops silent breakage                                                               |
| Architecture decision records     | Nygard convention              | Architecture               | **Adopt**                                 | Near-zero cost, preserves the reasoning, makes deviation legitimate                                                                      |
| DORA metrics                      | DORA / Google Cloud            | Delivery measurement       | **Adopt**                                 | Only throughput measure that survives executive scrutiny; balanced by design                                                             |
| HITRUST CSF or SOC 2 Type II      | HITRUST / AICPA                | Security assurance         | **Adopt** one                             | Market requires external evidence; which one is a commercial decision                                                                    |
| C4 model                          | Simon Brown                    | Architecture documentation | **Adopt**                                 | Cheap, immediately improves communication, audience-appropriate by construction                                                          |
| CIS Benchmarks                    | CIS                            | Security configuration     | **Adopt**                                 | Directly actionable, enforceable as policy-as-code                                                                                       |
| HTI-1 Predictive DSI and FAVES    | ASTP/ONC                       | Healthcare AI transparency | **Adopt** if in scope, **borrow** if not  | A mandated model card schema; match it either way, it costs nothing extra up front                                                       |
| DAMA-DMBOK2                       | DAMA International             | Data management            | **Borrow**                                | Excellent capability inventory, no plan. Use as a gap grid                                                                               |
| EDM Council DCAM                  | EDM Council                    | Data management maturity   | **Borrow**                                | Take the scoring discipline, build your own domain rubric                                                                                |
| DataOps Manifesto                 | dataopsmanifesto.org           | DataOps                    | **Borrow**                                | Three principles do the work: analytics as code, orchestrate everything, reduce heroism                                                  |
| Write-Audit-Publish               | Netflix-origin pattern         | DataOps                    | **Borrow**                                | Adopt as an engineering standard on the gold layer; too small to call a framework                                                        |
| Google MLOps levels + Rules of ML | Google                         | MLOps                      | **Borrow**                                | Levels set per-use-case targets; Rules are the best production ML advice available                                                       |
| Databricks MLOps reference        | Databricks                     | MLOps                      | **Borrow**                                | Most implementable architecture; add the governance layer yourself                                                                       |
| CD4ML                             | Thoughtworks                   | ML delivery                | **Borrow**                                | The three-axis versioning insight; extend to prompts and indexes for LLMs                                                                |
| ML Test Score                     | Google (Breck et al.)          | ML production readiness    | **Borrow**                                | Turn the 28 tests into your readiness gate, add fairness, LLM and cost checks                                                            |
| Model cards and datasheets        | Mitchell et al. / Gebru et al. | AI documentation           | **Borrow**, enforce as a gate             | Valuable only if required before approval, not written afterwards                                                                        |
| Team Topologies                   | Skelton and Pais               | Organisation design        | **Borrow**                                | The missing half of data mesh; interaction modes are the useful part                                                                     |
| FinOps Framework and FOCUS        | FinOps Foundation              | Cost management            | **Borrow**                                | Good operating model and schema; AI unit economics you add yourself                                                                      |
| TOGAF ADM                         | The Open Group                 | Enterprise architecture    | **Borrow**                                | Take the repository, board, building blocks and compliance review. Not the full ADM                                                      |
| Cloud Well-Architected frameworks | AWS / Microsoft / Google       | Solution review            | **Borrow**                                | Pillars as review headings; the ML and GenAI lenses are genuinely good                                                                   |
| NIST CSF 2.0 and SP 800-53        | NIST                           | Security                   | **Borrow**                                | CSF for board communication, 800-53 as the control library. Neither adopted whole                                                        |
| OWASP Top 10 for LLM Apps         | OWASP                          | LLM security               | **Borrow**, as a required review section  | A risk list, not a control framework, but the right risk list                                                                            |
| MITRE ATLAS                       | MITRE                          | AI threat modeling         | **Borrow** for red-teaming                | Makes AI attacks legible to a security team that speaks ATT&CK                                                                           |
| FAIR principles                   | Wilkinson et al. / GO FAIR     | Data sharing               | **Borrow**                                | Four words that work as data product acceptance criteria                                                                                 |
| EU AI Act                         | European Union                 | AI regulation              | **Borrow** as a benchmark if not in scope | Best available specification of what a regulator expects documented                                                                      |
| Microsoft MLOps maturity model    | Microsoft                      | MLOps                      | **Skim**                                  | Five levels are finer-grained than Google's three; otherwise the same content                                                            |
| ISO/IEC 23894                     | ISO/IEC                        | AI risk management         | **Skim**                                  | Sound guidance, superseded in practice by RMF for structure and 42001 for evidence                                                       |
| CRISP-DM                          | Industry consortium            | Data mining process        | **Skim**, keep phase one                  | Business understanding before data understanding still matters. The rest is waterfall                                                    |
| SPACE                             | Forsgren et al.                | Developer productivity     | **Skim**                                  | Read for the warning against single-metric measurement, then use DORA plus one qualitative signal                                        |
| ISO/IEC 11179                     | ISO/IEC                        | Metadata registries        | **Skim**                                  | The discipline matters, the standard document rarely gets opened twice                                                                   |
| ISO/IEC 38505                     | ISO/IEC                        | Data governance            | **Skim**                                  | Useful board framing, no operational content                                                                                             |
| CMMI Data Management Maturity     | CMMI Institute / ISACA         | Data maturity              | **Skim**                                  | Dated and largely dormant. Historical reference                                                                                          |
| Data fabric vendor frameworks     | Various vendors                | Data integration           | **Skip**                                  | An analyst category. Build the underlying capabilities instead. See [`modern-architecture-patterns.md`](modern-architecture-patterns.md) |
| DataOps maturity models           | Various vendors                | DataOps maturity           | **Skip**, write your own                  | Not comparable across publishers, and vendor models place the gap at their product                                                       |

Two closing observations. **The frameworks worth adopting are the cheap ones.** ADRs, data contracts
and DORA metrics cost almost nothing and changed behaviour across the teams within a quarter. The
expensive, comprehensive ones — DMBOK, TOGAF, 800-53 — are reference libraries, and treating a
library as a programme is the most common way an architecture practice loses credibility. That
failure is a familiar one, and a close call more than once.

**And a framework adopted but not measured is a framework skimmed.** The test is whether a design
review has ever failed on it. Reviews have failed on data contracts, on a missing ADR, on the C4
context diagram, and on the model card and fairness evaluation at the AI approval gate. None has
ever failed on DMBOK or TOGAF — so those were borrowed, and labelled so rather than listed as
adopted.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
