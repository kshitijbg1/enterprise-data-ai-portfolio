# No Tool Is HIPAA Compliant. Deployments Are.

**A vendor can sign a business associate agreement and still leave you non-compliant, because the
BAA covers the vendor's obligations, not your configuration. "Is this tool HIPAA compliant" is the
wrong question. "Is this tool HIPAA-eligible, in scope under a signed BAA, and deployed with the
controls the Security Rule requires" is the question an architecture review board should ask.**

**Challenge** — "Is this tool HIPAA compliant" is the wrong question, because a signed BAA covers the vendor's obligations, not the configuration and controls that actually keep a deployment compliant.

**Industry problem** — Teams build for weeks against an AI service, arrive at review with a vendor "HIPAA compliant" badge, and discover the specific API is out of BAA scope or the data path leaks PHI — the single most expensive and most avoidable failure in regulated AI delivery.

**Approach** — Set out what really governs the choice, the hard-gate checklist the review board applies, a vendor landscape with each claim marked verified or unverified, and the architecture patterns made mandatory.

**Standard pattern** — HIPAA shared-responsibility and BAA-scope discipline, the eligible-service-versus-compliant-deployment distinction, and defense-in-depth mandatory architecture defaults.

**Outcome** — A reusable approval reference and ten mandatory architecture defaults that keep a HIPAA deployment compliant regardless of which tool wins (reference design).

The sentence in the title is the thing most often explained to delivery teams, to vendors in a
sales meeting, and to sponsors who had already been shown a compliance badge. Owning security
controls and access management for a HIPAA-regulated multi-cloud estate, and chairing the board that
approves or refuses the tools that touch it, makes the position a constant refrain: the provider
signs a BAA and offers eligible services, and the configuration and the controls are the customer's.
Nobody can sell anyone out of that second half.

The failure that shows up most often is a team that has spent six weeks building against an AI
service, arriving at review with a vendor marketing page that says "HIPAA compliant," and
discovering that the specific API they used is excluded from the vendor's BAA, or that prompts are
retained for abuse monitoring, or that the trace data they are shipping to an observability vendor
is PHI and that vendor has no BAA. That work has to be sent back. It is the most expensive
conversation in this whole discipline and it is entirely avoidable.

This file is the reference that prevents it, verified against primary sources rather than citing
a summary. It covers what actually governs the choice, the checklist the board applies before
approval, the landscape with each vendor's posture stated in accurate terms and each claim marked
verified or unverified, and the architecture patterns made mandatory because they keep a deployment
compliant regardless of which tool wins.

> **Provenance.** Independent reference material. No client systems, proprietary code, or PHI. The
> compliance statements below were checked against primary vendor and regulator documentation on
> **2026-10-04** and are cited. **Eligibility lists and BAA scopes change, sometimes monthly. Verify
> against the vendor's current BAA and HIPAA-eligible service list before you rely on any line in
> this file.**
>
> **This is architectural guidance, not legal advice.** The privacy officer and counsel own the
> compliance determination; the architecture that makes it achievable is what this file owns.

## What actually governs the choice

### The three rules

HIPAA is not one rule. Three parts of it shape architecture decisions differently.

| Rule                         | What it governs                                                                                                                         | What it means for architecture                                                                                                                  |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Privacy Rule**             | Permitted uses and disclosures of PHI; the minimum necessary standard; individual rights (access, amendment, accounting of disclosures) | Drives purpose limitation, de-identification, column and row-level access policy, and the ability to produce a record of what was disclosed     |
| **Security Rule**            | Administrative, physical and technical safeguards for electronic PHI, split into required and addressable implementation specifications | Drives encryption, access control, audit controls, integrity controls, transmission security, and the risk analysis that justifies your choices |
| **Breach Notification Rule** | What you must do when unsecured PHI is compromised                                                                                      | Drives logging you can actually investigate with, and contractual flow-down so a subprocessor's incident reaches you in time                    |

"Addressable" does not mean optional. It means either implementing it or documenting why an
equivalent alternative is reasonable and appropriate. That reading has needed correcting in a review
more than once, because a board that treats addressable as optional generates audit findings — and
the board here is the architect.

### What HITECH changed

The HITECH Act (2009, enacted as part of ARRA) is the reason a business associate cares about this
and not just its customer. Four changes matter to an architect:

1. **Business associate direct liability.** Before HITECH, a business associate's obligations ran
   through its contract with the covered entity. HITECH made business associates directly liable for
   compliance with the Security Rule and with specified Privacy Rule provisions, enforceable by OCR
   whether or not a BAA has been executed. If you build platforms for payers and providers, you are
   a business associate, and your platform is directly in scope.
2. **The Breach Notification Rule.** HITECH created the breach notification requirement for
   unsecured PHI. Notification must be made without unreasonable delay and no later than 60 calendar
   days from discovery; a business associate must notify the covered entity within that same outer
   limit with enough detail for the covered entity to meet its own obligations.
3. **Tiered civil money penalties.** HITECH created penalty tiers that scale with culpability, from
   "did not know and would not have known with reasonable diligence" up to "willful neglect, not
   corrected," with per-violation and annual-cap amounts that are adjusted for inflation. The
   practical effect is that _knowing_ about a gap and not fixing it is the expensive category, which
   is why an architecture board's written findings matter.
4. **Subcontractor flow-down and the audit program.** Subcontractors that create, receive, maintain
   or transmit PHI on behalf of a business associate are themselves business associates and need
   their own BAAs. HITECH also directed OCR to conduct periodic compliance audits. Every link in
   your tool chain is a link in your BAA chain.

Sources:
[HHS on business associates](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/index.html),
[Microsoft's HIPAA/HITECH overview](https://learn.microsoft.com/en-us/compliance/regulatory/offering-hipaa-hitech).

### The BAA is the gating artifact

No BAA, no PHI. That is the first hard gate in the approval path, and it is the one architects
most often discover last because it is not a technical artifact and nobody on the engineering side
owns it. Three things that need explaining repeatedly:

- **A signed BAA does not make you compliant.** Microsoft states this plainly in its own HIPAA
  documentation: offering a BAA helps support your compliance, but "using Microsoft services doesn't
  on its own achieve HIPAA compliance." Every major provider says a version of this. Believe them.
- **There is no HIPAA certification.** HHS approves no certification standard for demonstrating
  HIPAA compliance. Any vendor claiming to be "HIPAA certified" is describing something else,
  usually HITRUST CSF certification, which is useful evidence but is not a HIPAA certification. That
  conversation has come up with vendors who genuinely believed otherwise.
- **Hyperscalers will not sign your BAA.** They offer their own, standardised, non-negotiable form.
  Microsoft says so explicitly. One procurement plan assumed a negotiation that was never going to
  happen and lost weeks to it. Plan for the standard form.

### Eligible service versus compliant deployment

This distinction is the single most useful thing on this page, and it is the one most often drawn on
a whiteboard.

```mermaid
flowchart LR
    A["Vendor signs a BAA"] --> B["Service appears on the<br/>vendor's HIPAA-eligible list"]
    B --> C["You configure it to the<br/>Security Rule"]
    C --> D["Compliant deployment"]

    A -.->|"missing"| X["PHI must not touch it"]
    B -.->|"service not on the list"| X
    C -.->|"public endpoint, no CMK,<br/>no audit log, no retention control"| Y["Eligible service,<br/>non-compliant deployment"]

    style D fill:#1b5e20,color:#ffffff
    style X fill:#7f1d1d,color:#ffffff
    style Y fill:#7c2d12,color:#ffffff
```

AWS states the point exactly: the listed services are "eligible to create, receive, process,
maintain, or transmit electronic protected health information," and "customers still must configure
these services consistent with HIPAA requirements," because "customers are responsible for ensuring
their own HIPAA compliance when using any AWS service"
([AWS HIPAA Eligible Services Reference](https://aws.amazon.com/compliance/hipaa-eligible-services-reference/)).
Google Cloud says "you are responsible for evaluating your own HIPAA compliance"
([Google Cloud HIPAA](https://docs.cloud.google.com/docs/security/compliance/hipaa)).

Under the shared responsibility model, the provider is accountable for the security _of_ the cloud.
The customer is accountable for security _in_ it: identity, network exposure, encryption key
ownership, retention, logging, and the data chosen to send. Nearly every HIPAA incident reviewed in
a cloud estate was a customer-side configuration or data-handling failure, not a provider failure.
That is why the control set and the access model stay owned by the architect rather than delegated
to a platform team's defaults.

> **Pattern — HIPAA shared-responsibility:** The BAA covers security _of_ the cloud; identity, keys,
> network exposure, retention and the data sent stay the customer's to configure and evidence.

<!--
> 🖼 **Figure 1 — Where the BAA stops and my controls start.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** that a signed BAA covers the provider's side of a hard line, and everything on the
>   customer side of that line is the architect's to design, configure and evidence.
> - **Contains:** A wide two-column split with a thick vertical divider labelled "the BAA line".
>   Left column, headed "Provider, under the BAA — security _of_ the cloud": stacked tiles for
>   Physical data centre security, Host and hypervisor hardening, Network backbone, Service
>   availability, Provider-side personnel and audit, Platform certifications (ISO 27001, SOC 2,
>   HITRUST, FedRAMP). Right column, headed "Customer, mine to own — security _in_ the cloud":
>   stacked tiles for Identity and least privilege, Network exposure and private endpoints,
>   Encryption key ownership (CMK / BYOK / HYOK), Data classification and minimum necessary,
>   De-identification at the boundary, Retention and deletion configuration, Audit logging and SIEM
>   export, Subprocessor flow-down, Which services you actually use from the eligible list, What
>   data you choose to send. Across the bottom, one full-width band in a warning tone reading
>   "Everything above this band can be correct and the deployment still non-compliant if the right
>   column is wrong." A small footnote-style caption bottom-right: "Eligible service ≠ compliant
>   deployment."
> - **Style:** clean enterprise architecture diagram, flat vector, muted blue and grey tones with
>   one amber accent for the warning band, legible at 1600px wide, light background, no vendor
>   logos.
> - **File:** `images/hipaa-shared-responsibility-line.png`
> - **Size:** 1600×900

When an image is ready, the spec block above is replaced with:
`<p align="center"><img src="images/hipaa-shared-responsibility-line.png" alt="Where the BAA stops and the customer's controls start" width="900"></p>`
-->

One more trap worth stating: **services in preview are usually excluded.** Google Cloud instructs
customers not to use pre-GA offerings with PHI unless explicitly noted. Databricks excludes preview
features from HIPAA workspaces except for a specifically listed set. The attractive new feature in
a design is frequently the one that is not covered; more than once a feature has come out of a
design at review stage after the team had already built against it.

## The checklist the review board applies

This is the checklist the architecture review board applies before any AI or automation tool is
approved for a HIPAA estate. Built out of the approvals that went wrong, it makes items 1–3 hard
gates rather than findings: fail one and the review stops, because each of those three has cost a
team weeks of work discovered late. The rest are scoped findings — they shape the approval rather
than block it. Take it and run it as it stands.

> **Pattern — hard-gate review:** Items 1–3 (BAA, in-scope service list, training-data terms) are
> pass/fail gates that stop the review; everything else is a scoped finding that shapes it.

| #   | Control question                                                      | What a pass looks like                                                                                                                      | Why it matters                                                                   |
| --- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| 1   | **Will the vendor sign a BAA?**                                       | Executed BAA, or the vendor's standard form accepted by counsel                                                                             | Hard gate. No BAA, no PHI.                                                       |
| 2   | **Which specific services, APIs and features are in scope under it?** | A named list, checked against the design, including every API the code calls                                                                | The most common failure. BAAs cover named services, not products.                |
| 3   | **Is customer data used to train the vendor's models?**               | Contractual commitment that it is not, without needing opt-out                                                                              | Hard gate, and the question that kills most AI tool approvals. Ask it first.     |
| 4   | **Where is data processed and stored?**                               | Named region or geography, with processing location pinned, not just storage                                                                | Residency commitments often cover storage at rest but not processing.            |
| 5   | **Encryption at rest and in transit, and who owns the keys?**         | TLS 1.2+ in transit; AES-256 at rest; CMK/BYOK where the data is sensitive, HYOK where you need cryptographic shredding                     | Key ownership is what makes deletion provable.                                   |
| 6   | **Private network connectivity?**                                     | Private endpoints or private service connect; public endpoints disabled; egress restricted to an allowlist                                  | A public endpoint with good auth is still an internet-reachable PHI store.       |
| 7   | **Identity and least privilege**                                      | Enterprise SSO, SCIM, managed identities over static keys, role and attribute-based access, no shared service accounts for user-scoped data | Retrieval systems must enforce the _end user's_ entitlements, not the app's.     |
| 8   | **Audit logging and log retention**                                   | Immutable access and admin logs, exportable to your SIEM, retained to your policy                                                           | You cannot meet breach notification timelines with logs you do not have.         |
| 9   | **Data retention and deletion guarantees**                            | Documented retention period, zero-retention option where available, contractual deletion with a timeline                                    | "We delete on request" is not a retention control.                               |
| 10  | **Subprocessor disclosure and flow-down**                             | Published subprocessor list, notice of change, BAA obligations flowed down                                                                  | Subcontractors handling PHI are business associates too.                         |
| 11  | **De-identification support**                                         | Can the pipeline de-identify to Safe Harbor or Expert Determination before the tool sees data?                                              | De-identified data is out of scope. This is the cheapest control there is.       |
| 12  | **Minimum necessary enforcement**                                     | Field-level projection, row filters, purpose-scoped views, prompt construction that sends only required fields                              | The Privacy Rule's minimum necessary standard applies to prompts too.            |
| 13  | **Third-party assurance evidence**                                    | SOC 2 Type II report (not just Type I), HITRUST CSF certification where available, ISO/IEC 27001                                            | Evidence, not certification. There is no HIPAA certificate.                      |
| 14  | **FedRAMP, where relevant**                                           | FedRAMP Moderate or High authorization, or a GovCloud/Government region                                                                     | Matters for Medicare, Medicaid and federal-adjacent work, not commercial payers. |
| 15  | **Incident response and breach notification obligations**             | Contractual notification window that lets you meet 60 days, named contact, defined severity model                                           | Your clock starts at discovery, including discovery by your vendor.              |
| 16  | **Exit and portability**                                              | Export format, deletion certification, cost and elapsed time to leave                                                                       | Approve nothing you cannot unwind.                                               |

### De-identification, the control relied on hardest

Under 45 CFR §164.514, there are exactly two ways to de-identify PHI:

- **Safe Harbor (§164.514(b)(2)).** Remove or generalise the 18 specified identifier categories —
  names, geographic subdivisions smaller than a state, all date elements more specific than year,
  contact details, SSNs, MRNs, health plan beneficiary numbers, account numbers, certificate and
  licence numbers, vehicle and device identifiers, URLs, IPs, biometrics, full-face photographs, and
  any other unique identifying number or code — _and_ have no actual knowledge that the remaining
  information could identify the individual. Mechanical, auditable, and lossy: dates to year alone
  destroys most longitudinal clinical analysis.
- **Expert Determination (§164.514(b)(1)).** A qualified statistical or scientific expert applies
  accepted principles and documents that the risk of re-identification is very small. More
  analytically useful, and it needs a named expert, a written determination and periodic review. OCR
  published guidance on both methods on 26 November 2012
  ([HHS de-identification guidance](https://www.hhs.gov/sites/default/files/ocr/privacy/hipaa/understanding/coveredentities/De-identification/hhs_deid_guidance.pdf)).

Properly de-identified data is not PHI, so it is outside HIPAA's scope and outside the BAA
requirement. That is why de-identification at the boundary is a mandatory default rather than an
option: it is the single control that unlocks the widest tool choice and makes every downstream
approval cheaper. It is also why "we tokenized the member ID" draws a push-back — that is not
de-identification. A limited data set is still PHI, and so is a dataset with full dates of service.

## The landscape

**How to read these tables.** The "posture" column states what the vendor publicly commits to, not a
compliance verdict. Each line was checked against primary documentation, and marked honestly where
it was not, because a landscape that implies more certainty than it has is worse than no landscape.
Evidence markers:

- **[V]** — checked against primary vendor or regulator documentation on 2026-10-04, source linked.
- **[C]** — confirm with the vendor. Not verified in this pass, or the answer depends on
  edition, region or contract. Treat as unknown until it is in writing.

### Cloud foundations

| Service                                  | Used for                                           | Posture (as of 2026-10-04)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |     |
| ---------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| **Microsoft Azure** and Azure Government | Core platform, storage, compute, network, identity | BAA is available by default through the Microsoft Online Services Data Protection Addendum to customers that are covered entities or business associates. In-scope platforms include Azure and Azure Government, Azure DevOps Services, Dynamics 365, Office 365, Power Automate, Power Apps, Power BI, Intune and Windows 365. Microsoft states a BAA alone does not achieve HIPAA compliance, and will not accept a customer's own BAA form. BAA-covered services are audited for ISO/IEC 27001 and HITRUST CSF; Azure and Azure Government hold FedRAMP authorization. | [V] |
| **Amazon Web Services**                  | Core platform                                      | Self-serve BAA accepted through AWS Artifact in the console; must be in place before PHI touches any service. AWS publishes a HIPAA Eligible Services Reference (the version checked here was last updated 3 September 2026) listing well over 150 services. Services not on the list must not be used with PHI even with a signed BAA.                                                                                                                                                                                                                                      | [V] |
| **Google Cloud**                         | Core platform                                      | The Google Cloud BAA covers Google Cloud's entire infrastructure — all regions, zones, network paths and points of presence — plus a published list of covered products (the list checked here showed a last-updated date of 2025-09-17). Pre-GA offerings must not be used with PHI unless explicitly noted. Google states the customer is responsible for evaluating its own HIPAA compliance.                                                                                                                                                                             | [V] |

Practical note from running three of these at once: a multi-cloud estate needs a BAA per
provider, and the eligibility lists do not line up. A pattern approved on Azure turned out to use
a GCP service that was not on Google's covered products list. That is why the reference
architectures here are written per-platform rather than once, and why consistency across platforms
is treated as something to design deliberately rather than assume.

Sources:
[Microsoft HIPAA/HITECH](https://learn.microsoft.com/en-us/compliance/regulatory/offering-hipaa-hitech),
[AWS HIPAA eligible services](https://aws.amazon.com/compliance/hipaa-eligible-services-reference/),
[Google Cloud HIPAA](https://docs.cloud.google.com/docs/security/compliance/hipaa).

### Data platforms

| Platform                    | Used for                                                                  | Posture (as of 2026-10-04)                                                                                                                                                                                                                                                                                                                                                                                                                                                        |                                   |
| --------------------------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| **Databricks**              | Lakehouse, Spark, Unity Catalog, MLflow, SQL warehousing                  | Requires an active BAA with Databricks _and_ with the underlying cloud provider. HIPAA controls require enabling the **compliance security profile** with the HIPAA standard, which adds monitoring agents, a hardened compute image and (on AWS) enforces Nitro instance types. HIPAA support is region-limited — the AWS documentation lists 17 regions including us-gov-west-1. Preview features are generally not permitted for PHI except for a specifically enumerated set. | [V]                               |
| **Snowflake**               | Cloud data warehouse, secure data sharing                                 | PHI requires **Business Critical edition or higher**, which Snowflake describes as supporting "PHI data that must comply with HIPAA and HITRUST CSF regulations," and a signed BAA must be in place before any PHI is stored.                                                                                                                                                                                                                                                     | [V]                               |
| **Microsoft Fabric**        | Unified analytics (OneLake, warehouse, lakehouse, Power BI, Data Factory) | Microsoft has added Fabric to its HIPAA BAA coverage and publishes Fabric compliance offerings including HIPAA BAA, ISO/IEC 27001, 27017, 27018 and 27701. Per-experience behaviour (especially preview features and Copilot in Fabric) should be checked individually.                                                                                                                                                                                                           | [V] / [C] on specific experiences |
| **Google BigQuery**         | Serverless warehouse                                                      | BigQuery is on Google Cloud's covered products list, as is Gemini in BigQuery.                                                                                                                                                                                                                                                                                                                                                                                                    | [V]                               |
| **Azure Synapse Analytics** | Warehouse, Spark, pipelines                                               | Covered as an Azure service under the Microsoft BAA. New investment has shifted to Fabric; treat Synapse as a supported estate rather than a target state.                                                                                                                                                                                                                                                                                                                        | [V] on BAA scope                  |

### Managed LLM and AI services

This is where approvals actually get stuck. Read the data-handling terms, not the compliance page.

| Service                                                      | Used for                                                                                                   | Posture (as of 2026-10-04)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |                                                            |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| **Azure OpenAI / Models sold by Azure in Microsoft Foundry** | Managed frontier models, embeddings, fine-tuning, Responses and Assistants APIs                            | Covered as an Azure service under the Microsoft BAA. Microsoft states prompts, completions, embeddings and training data are not available to other customers or to OpenAI, are not used by model providers to improve their models, and are not used to train foundation models without your permission. Models are stateless; prompts and completions are not stored in the model. **Abuse monitoring is the control to understand:** by default a sample of flagged prompts and completions may be stored for human review, within your geography and logically separated by resource. Managed customers may apply for **modified abuse monitoring**, which removes that storage and human review; you can verify it is off by checking for `ContentLogging: false` on the resource. Note also that **Global and DataZone deployment types change where processing occurs** — data at rest stays in your geography, but inference may run anywhere in the geography or data zone. For PHI, pin a regional deployment and get modified abuse monitoring approved. | [V]                                                        |
| **Amazon Bedrock**                                           | Managed access to multiple model families, including Anthropic Claude, with Guardrails and Knowledge Bases | Amazon Bedrock appears on the AWS HIPAA Eligible Services Reference, so it may process PHI under an executed AWS BAA with appropriate configuration. Inference runs within AWS.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | [V]                                                        |
| **Google Vertex AI / Gemini Enterprise Agent Platform**      | Managed models, embeddings, vector search, pipelines                                                       | **Check the current product name against Google's covered products list.** The list retrieved on 2026-10-04 did not contain a line item literally named "Vertex AI"; it did include Gemini Enterprise, Gemini Enterprise Agent Platform, Generative AI on Agent Platform, Agent Search on Gemini Enterprise Agent Platform, AI Platform Training and Prediction, Colab Enterprise, Gemini in BigQuery and Gemini Code Assist. Google's 2026 renaming means legacy names in your design documents may not map to list entries. Resolve the exact entry with Google before approval.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | [V] on list contents, [C] on your specific product mapping |
| **Anthropic Claude, first-party API**                        | Direct API access to Claude models                                                                         | Anthropic offers a BAA covering **Claude Enterprise** (in HIPAA-ready configurations) and the **first-party Claude API**. On the API, covered surfaces include the Messages API, Token Counting, Models, Org Management and Compliance APIs. **Explicitly not covered:** Claude Free, Pro, Max and Team plans, and the Batch API, Files API, Skills API, Code Execution, Computer Use and Web Fetch. Covered models require 30-day data retention and are **not** available with zero data retention enabled. That is a real trade, and it is treated as one: BAA coverage and a 30-day retention window, or zero retention and no BAA coverage. That choice is not left to be made implicitly in a configuration file — it goes in the decision record with a named approver. Claude Code is covered only with ZDR enabled on qualifying accounts. MCP integrations, Enterprise Search and Claude in Chrome involve third-party data flows outside BAA coverage. The organisation's Primary Owner signs the BAA and must have HIPAA mode activated.                    | [V]                                                        |
| **Anthropic Claude via Bedrock or Vertex**                   | Same models, hyperscaler-managed                                                                           | The inference path sits inside your cloud account and is covered by that cloud provider's BAA and eligibility list rather than by an Anthropic BAA. This is often the shorter procurement path when you already hold the cloud BAA.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | [V] on Bedrock eligibility, [C] on Vertex product mapping  |

Sources:
[Azure OpenAI data, privacy and security](https://learn.microsoft.com/en-us/azure/ai-foundry/responsible-ai/openai/data-privacy),
[Anthropic BAA coverage](https://privacy.claude.com/en/articles/8114513-business-associate-agreements-baa-for-commercial-customers),
[Anthropic covered models under a BAA](https://support.claude.com/en/articles/15455031-covered-models-under-a-business-associate-agreement-baa).

### Healthcare-specific AI and interoperability

| Service                                                                                                | Used for                                                                                   | Posture (as of 2026-10-04)                                                                                                                                                                                                                          |                                                       |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| **Azure Health Data Services** (FHIR service, DICOM service, MedTech service)                          | FHIR R4 persistence and APIs, HL7v2 and device ingestion, DICOM                            | Covered as an Azure service under the Microsoft BAA. Deploy with private endpoints, managed identity and CMK.                                                                                                                                       | [V] on Azure BAA scope, [C] on service-specific notes |
| **AWS HealthLake**                                                                                     | FHIR-native data store with integrated NLP over clinical text                              | On the AWS HIPAA Eligible Services Reference.                                                                                                                                                                                                       | [V]                                                   |
| **AWS Comprehend Medical**                                                                             | Entity, PHI and relationship extraction from clinical text; ICD-10-CM and RxNorm inference | On the AWS HIPAA Eligible Services Reference. Its PHI detection capability is also directly useful as a de-identification component.                                                                                                                | [V]                                                   |
| **AWS Transcribe Medical / HealthScribe**                                                              | Clinical speech to text, clinical documentation                                            | Amazon Transcribe, including HealthScribe, is on the AWS HIPAA Eligible Services Reference.                                                                                                                                                         | [V]                                                   |
| **Google Cloud Healthcare API**                                                                        | FHIR, HL7v2 and DICOM stores with de-identification operations                             | On Google Cloud's covered products list. Its built-in de-identification for FHIR and DICOM is a first-class tool, not an afterthought.                                                                                                              | [V]                                                   |
| **Google Healthcare Data Engine**                                                                      | Harmonisation and longitudinal patient records                                             | On Google Cloud's covered products list.                                                                                                                                                                                                            | [V]                                                   |
| **Google Healthcare Natural Language API**                                                             | Medical entity extraction                                                                  | No list entry appears under this exact name; the list includes Cloud Natural Language API. Confirm the current product name and its list status with Google.                                                                                  | [C]                                                   |
| **HL7 integration engines** (Mirth Connect-style, NextGen Connect, Rhapsody, Cloverleaf, InterSystems) | HL7v2 routing, transformation, ADT and ORU feeds, X12 handling                             | Posture depends entirely on deployment: self-hosted in your own HIPAA-eligible infrastructure needs no vendor BAA for the engine, because no vendor processes PHI. Vendor-hosted or managed editions do. Confirm per product and per hosting model. | [C]                                                   |

### ML and ModelOps tooling

| Tool                                                          | Used for                                                      | Posture (as of 2026-10-04)                                                                                                                                                                                                                                                                         |                                                |
| ------------------------------------------------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| **MLflow** (open source)                                      | Experiment tracking, model registry, model packaging          | Open source, self-hosted or hosted inside Databricks. No vendor BAA question if you host it; the control is where it runs and what you log. **Do not log PHI into experiment parameters, artifacts or sample inputs** — tracking stores are routinely under-secured relative to the data platform. | [V] on OSS nature, [C] on any managed offering |
| **Azure Machine Learning**                                    | Training, pipelines, managed endpoints, registries            | Covered as an Azure service under the Microsoft BAA. Deploy with managed VNet, private endpoints and CMK.                                                                                                                                                                                          | [V] on Azure BAA scope                         |
| **Amazon SageMaker AI**                                       | Training, pipelines, endpoints, feature store, model registry | On the AWS HIPAA Eligible Services Reference.                                                                                                                                                                                                                                                      | [V]                                            |
| **Vertex AI Pipelines / AI Platform Training and Prediction** | Managed ML pipelines and serving                              | "AI Platform Training and Prediction" and Colab Enterprise appear on Google's covered products list. Resolve current Vertex product names against the list.                                                                                                                                        | [V] / [C]                                      |
| **Kubeflow**                                                  | Kubernetes-native ML orchestration                            | Open source on your own cluster. Posture follows the cluster: your EKS/AKS/GKE is the HIPAA-eligible service, and Kubeflow is your workload. Node isolation, secrets handling and namespace-level RBAC are yours to get right.                                                                     | [V] on OSS nature                              |

### Data quality, catalog and governance

| Tool                           | Used for                                                                            | Posture (as of 2026-10-04)                                                                                                                                                                                                                                                               |                                |
| ------------------------------ | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| **Unity Catalog** (Databricks) | Central governance, fine-grained access control, lineage, data and AI asset catalog | Part of Databricks; posture follows the Databricks BAA and compliance security profile. This is the enforcement point relied on most — fine-grained access control plus end-to-end lineage is what turns a written policy into a control.                                                | [V] on Databricks requirements |
| **Microsoft Purview**          | Catalog, classification, sensitivity labels, DLP, data map                          | Covered as a Microsoft in-scope service; the Microsoft Purview portal appears in Microsoft's in-scope service lists. Confirm scope for the specific Purview capability you are deploying.                                                                                                | [V] / [C] per capability       |
| **Collibra**                   | Enterprise data governance, policy, stewardship workflow                            | Enterprise governance platforms commonly offer BAAs, but Collibra's current posture was not verified in this pass. Confirm BAA availability and whether the deployment holds PHI at all — a catalog that stores only metadata has a materially smaller footprint than one that profiles data values. | [C]                            |
| **Alation**                    | Catalog, data discovery, stewardship                                                | Same as above. Confirm BAA and whether profiling or sample-value capture is enabled; sample values are the PHI risk in a catalog.                                                                                                                                                        | [C]                            |
| **Great Expectations**         | Declarative data quality validation                                                 | Open source. No vendor BAA question when self-hosted. Watch validation result stores and data docs: failed-expectation output can contain example row values, which is PHI.                                                                                                              | [V] on OSS nature              |
| **Soda**                       | Data quality checks and monitoring                                                  | Open source core with a commercial cloud offering. Confirm BAA for the cloud product and whether check results carry sample values.                                                                                                                                                      | [C]                            |
| **Monte Carlo**                | Data observability, incident detection, lineage                                     | SaaS. Confirm BAA availability and, importantly, whether the agent-based or query-based deployment model keeps data values in your environment. Metadata-only monitoring is far easier to approve.                                                                                       | [C]                            |
| **dbt tests**                  | Transformation-layer assertions, contracts, documentation                           | dbt Core is open source and runs in your platform. For dbt Cloud, confirm BAA. Tests themselves execute in your warehouse, which is the right place for them.                                                                                                                            | [C] on dbt Cloud               |

The pattern that emerged after enough of these reviews: **for governance and quality tooling, the
approval question is almost always "does this tool see values or only metadata?"** A metadata-only
deployment is a quick approval and gets granted. Value profiling, sample capture and query-result
caching turn a catalog into a PHI processor, and all three are now asked about by default, because a
vendor will not volunteer that their profiler stores sample rows.

### Orchestration

| Tool                             | Used for                                                   | Posture (as of 2026-10-04)                                                                                                                                                                                                                                   |                        |
| -------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------- |
| **Apache Airflow** (self-hosted) | DAG-based orchestration                                    | Open source; posture follows your infrastructure.                                                                                                                                                                                                            | [V] on OSS nature      |
| **Amazon MWAA**                  | Managed Airflow                                            | On the AWS HIPAA Eligible Services Reference.                                                                                                                                                                                                                | [V]                    |
| **Azure Data Factory**           | Pipeline orchestration, integration runtime, copy activity | Covered as an Azure service under the Microsoft BAA. Use a managed VNet integration runtime and private endpoints; the default public integration runtime is the usual finding.                                                                              | [V] on Azure BAA scope |
| **Google Cloud Composer**        | Managed Airflow                                            | Confirm the current covered-products entry.                                                                                                                                                                                                                  | [C]                    |
| **Dagster**                      | Asset-oriented orchestration                               | Dagster Open Source self-hosts. For Dagster+ confirm BAA.                                                                                                                                                                                                    | [C] on Dagster+        |
| **Prefect**                      | Workflow orchestration with hybrid execution               | Prefect's hybrid model keeps execution and data in your infrastructure while the control plane is hosted, which is a genuinely helpful shape for regulated work. Confirm BAA and confirm that logs and parameters shipped to the control plane carry no PHI. | [C]                    |

Orchestrators are a chronically overlooked PHI surface — easy to overlook until someone goes
looking. **Task logs, retry payloads, XCom values and failure notifications routinely contain
record-level data.** If an orchestrator's control plane is hosted elsewhere, the log redaction
policy is a compliance control, not hygiene, and it gets reviewed as one.

### Streaming and integration

| Tool                                                           | Used for                                           | Posture (as of 2026-10-04)                                                                                                                                                                       |                        |
| -------------------------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------- |
| **Apache Kafka** (self-managed)                                | Event log, CDC sink, stream processing backbone    | Open source; posture follows your infrastructure.                                                                                                                                                | [V] on OSS nature      |
| **Confluent Cloud and Confluent Platform**                     | Managed Kafka, Connect, ksqlDB, Schema Registry    | Confluent states it will execute a BAA for Confluent Cloud and Confluent Platform in support of protected health data, and that the BAA must be executed before transmitting HIPAA-related data. | [V]                    |
| **Azure Event Hubs**                                           | Managed event ingestion, Kafka-protocol compatible | Covered as an Azure service under the Microsoft BAA.                                                                                                                                             | [V] on Azure BAA scope |
| **Amazon Kinesis** (Data Streams, Firehose) and **Amazon MSK** | Managed streaming and managed Kafka                | All on the AWS HIPAA Eligible Services Reference.                                                                                                                                                | [V]                    |
| **Google Pub/Sub**                                             | Managed messaging                                  | Confirm the current covered-products entry.                                                                                                                                                      | [C]                    |

### Intelligent document processing and unstructured data

| Tool                                                 | Used for                                           | Posture (as of 2026-10-04)                                                                                                                                 |                                          |
| ---------------------------------------------------- | -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| **Azure AI Document Intelligence**                   | OCR, layout, prebuilt and custom extraction models | Covered as an Azure service under the Microsoft BAA. Verify retention behaviour for analysed documents and whether custom model training data is retained. | [V] on Azure BAA scope, [C] on retention |
| **Amazon Textract**                                  | OCR, forms, tables, queries                        | On the AWS HIPAA Eligible Services Reference.                                                                                                              | [V]                                      |
| **Google Document AI** and **Document AI Warehouse** | OCR, specialised processors, document store        | Both appear on Google Cloud's covered products list.                                                                                                       | [V]                                      |

IDP is where PHI arrives in its least structured and most sensitive form: faxed clinical notes,
authorization requests, appeal letters, medical records with handwriting. Two decisions here.
First, the OCR intermediate is treated as PHI alongside the extracted output, because it is, and the
intermediate is the one teams forget to encrypt and expire. Second, de-identification goes at the
extraction step rather than downstream, because the document is already being rewritten — detect and
redact there and every system after it gets a cheaper approval.

### RPA and workflow automation

| Tool                         | Used for                                                           | Posture (as of 2026-10-04)                                                                                                                                                                                                                                                   |                                       |
| ---------------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| **UiPath**                   | Attended and unattended RPA, document understanding, orchestration | UiPath publishes a Business Associate Agreement and will execute one. Confirm which products and hosting models (Automation Cloud versus self-hosted Orchestrator) are in scope for your contract.                                                                           | [V] on BAA existence, [C] on scope    |
| **Automation Anywhere**      | Cloud-native RPA, document automation, AI agents                   | Automation Anywhere will sign a BAA. Confirm scope and hosting model.                                                                                                                                                                                                        | [V] on BAA availability, [C] on scope |
| **Microsoft Power Automate** | Low-code workflow automation, desktop flows                        | The Power Automate cloud service appears on Microsoft's HIPAA in-scope service list, standalone or as part of an Office 365 or Dynamics 365 plan.                                                                                                                            | [V]                                   |
| **Camunda**                  | BPMN and DMN process orchestration, decision automation            | Camunda 7 and 8 can be self-hosted, in which case posture follows your infrastructure. For Camunda SaaS, confirm BAA. BPMN and DMN are a strong fit for the deterministic parts of utilization management and claims adjudication — the parts that should _not_ be an agent. | [C] on SaaS                           |

The RPA-specific risk is credentials and screenshots. Unattended bots hold application credentials
and frequently capture screen images for error diagnosis, and those screenshots contain PHI. The bot
credential store and the screenshot retention policy went onto the in-scope control list after a
diagnostic screenshot folder turned up that nobody had classified.

### Agentic and AI developer tooling

| Tool                                     | Used for                                    | Posture (as of 2026-10-04)                                                                                                                                                                                                                                                         |                      |
| ---------------------------------------- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| **Claude Code and agentic coding tools** | Agentic software engineering in the SDLC    | Anthropic's BAA documentation states Claude Code features are covered **only with zero data retention enabled** on qualifying accounts. The cleaner architectural position, though, is that a coding assistant should never see PHI at all — it operates on source code and tests. | [V]                  |
| **GitHub Copilot / Copilot Enterprise**  | Code completion, chat, PR summarisation     | **GitHub Copilot is not on Microsoft's HIPAA in-scope service list**, and GitHub's data protection terms restrict submitting protected health information. Do not plan on BAA coverage here. The approvable deployment is one where the tool never touches PHI.                    | [V]                  |
| **Microsoft 365 Copilot / Copilot Chat** | Productivity assistance over tenant content | Microsoft Copilot and Microsoft Copilot Chat appear in Microsoft's Office 365 in-scope service lists. Scope varies by plan and environment (Commercial, GCC, GCC High), so check against your tenant.                                                                              | [V] / [C] per tenant |

**The reframe, now enforced.** Teams kept bringing a coding assistant and asking for a BAA for it.
That stopped. The position the board now applies is that developer tooling gets approved on a
different basis entirely: it is in scope for the secure SDLC, not for PHI handling. What makes it
approvable is the control set written around it — synthetic and de-identified fixtures only in
development, no production data in lower environments, secret scanning and PHI pattern detection in
pre-commit and CI, mandatory human review on every agent-authored pull request, provenance
labelling of generated code, dependency and licence scanning, and automated governance gates in the
pipeline rather than a manual checkpoint. The gates sit in CI rather than in a review checklist,
because a checklist is advice and a failing build is a decision.

> That control set is what took agentic coding from pilot to org-wide. The adoption ran inside a
> secure SDLC with automated governance gates, and engineering throughput went up **45%** while
> defect escape rate came down **30%**, across **1,200 engineers enabled** firm-wide. The gates were
> not friction added to the rollout — they were the reason the rollout was approvable at all.
> "Engineers may use an AI agent" would not get approved. "Agents operate in an environment that
> structurally cannot contain PHI, and every change they author passes the same gates a human's
> would" did.

### Observability and evaluation for AI

**This is the most commonly missed risk in the whole file, so read it even if you skip the rest.**

Prompts are PHI. Retrieved context is PHI. Tool call arguments and results are PHI. Model outputs
about a member are PHI. Every one of those lands in the LLM tracing platform, in full, by default.
A team that carefully put its inference behind a private endpoint and then shipped traces to a SaaS
observability vendor with no BAA has created exactly the exposure it was trying to prevent, and it
will not show up in a network review because the egress is from the application tier and looks like
telemetry. That pattern surfaced by tracing egress rather than by reading a design document, and it
is the reason egress allowlisting is now a mandatory default in these standards rather than a
recommendation.

<!--
> 🖼 **Figure 2 — The PHI surfaces nobody put in the design document.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** that PHI leaves the governed platform through operational side channels, not through
>   the main data path everyone reviews, and that these are the surfaces an architect has to go
>   looking for.
> - **Contains:** Centre of the canvas: a shaded rounded rectangle labelled "Governed platform —
>   private endpoints, CMK, row and column policies, audit" containing three small tiles: Lakehouse,
>   Inference endpoint, Retrieval index. Radiating outward from it, six arrows to six boxes placed
>   around the edge, each outlined in amber and tagged with the data that actually flows there: "LLM
>   trace store — prompts, retrieved context, tool arguments and results"; "Orchestrator control
>   plane — task logs, retry payloads, XCom values, failure alerts"; "RPA diagnostics — screen
>   captures, bot credential store"; "Catalog and data-quality tooling — profiled sample values,
>   failed-expectation examples"; "Vector index — chunk text and metadata, with weaker default
>   access control"; "Eval and CI corpus — curated real cases copied into test fixtures". Each arrow
>   is labelled "looks like telemetry", "looks like logging", "looks like diagnostics", "looks like
>   metadata", "looks like an index", "looks like a test". Bottom-left legend box: "Each of these
>   needs a BAA or self-hosting, redaction at the boundary, and a retention policy."
> - **Style:** clean enterprise architecture diagram, flat vector, muted blue and grey tones for the
>   governed platform with amber outlines on the six side channels, legible at 1600px wide, light
>   background, no vendor logos.
> - **File:** `images/phi-side-channels.png`
> - **Size:** 1600×900
-->

| Tool                                                         | Used for                                   | Posture (as of 2026-10-04)                                                                                                                                                                                                   |                                                          |
| ------------------------------------------------------------ | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| **Langfuse**                                                 | LLM tracing, evaluation, prompt management | Langfuse offers a HIPAA cloud data region (AWS us-west-2, Oregon) with a BAA available on eligible plans (Pro or higher), and publishes its BAA. Self-hosting is also available, which removes the vendor question entirely. | [V]                                                      |
| **LangSmith**                                                | Tracing, evaluation, dataset management    | LangSmith makes a BAA available on its Enterprise plan, with self-hosted and hybrid deployment options. Confirm current terms and which plan you are on.                                                                     | [V] on Enterprise BAA availability, [C] on current terms |
| **Azure AI Foundry observability and evaluations**           | Tracing and evaluation inside Azure        | Covered as an Azure service under the Microsoft BAA; keeps trace data in your tenant and geography. For an Azure-centric estate this is usually the fastest approval path.                                                   | [V] on Azure BAA scope                                   |
| **Arize, Weights & Biases, Braintrust, Phoenix and similar** | Tracing, evaluation, experiment tracking   | Confirm BAA availability, data residency and whether a self-hosted or in-VPC option exists. Several of these offer self-hosting, which is the cleanest answer.                                                               | [C]                                                      |

Four required controls, in priority order:

1. **Get the BAA, or self-host the tracing stack.** Treat the observability vendor as a business
   associate, because that is what it is. Self-hosting has won over a procurement cycle more
   than once, and it was the faster path both times.
2. **Redact before export, not after.** Run PHI detection on prompts, context and outputs at the
   trace emission point. Store a hashed or tokenized reference, not the value.
3. **Separate the eval corpus from production traces.** Build eval sets from de-identified or
   synthetic cases so the evaluation pipeline and CI do not become PHI systems. All the
   evaluation harnesses in [`../01-ResponsibleAI/`](../01-ResponsibleAI/) are built this way.
4. **Set trace retention to the shortest window that still supports debugging** and enforce it.
   Thirty days of traces you can defend beats a year of traces you cannot.

### Vector stores and search

| Tool                                                                                  | Used for                                                | Posture (as of 2026-10-04)                                                                                                                                                                                |                                                       |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| **Pinecone**                                                                          | Managed vector database                                 | Pinecone states it is HIPAA compliant and will sign a BAA; it does not accept redlines to its BAA form.                                                                                                   | [V]                                                   |
| **Azure AI Search**                                                                   | Vector, keyword and hybrid search with semantic ranking | Covered as an Azure service under the Microsoft BAA. Private endpoints and CMK are supported.                                                                                                             | [V] on Azure BAA scope                                |
| **Amazon OpenSearch Service**                                                         | Vector and lexical search                               | On the AWS HIPAA Eligible Services Reference.                                                                                                                                                             | [V]                                                   |
| **Databricks Vector Search**                                                          | Vector index governed by Unity Catalog                  | Part of Databricks; posture follows the Databricks BAA and compliance security profile, and verify the feature's status under the HIPAA profile for your region.                                          | [V] on Databricks requirements, [C] on feature status |
| **pgvector on a managed Postgres** (Azure Database for PostgreSQL, Amazon RDS/Aurora) | Vector search inside an existing relational store       | The managed Postgres service is the thing that needs to be HIPAA-eligible, and RDS, Aurora and Azure Database for PostgreSQL are. Often the right answer: no new vendor, no new BAA, no new network path. | [V] on AWS listing, [C] on Azure specifics            |
| **Qdrant, Weaviate, Milvus, Chroma**                                                  | Open-source vector databases, self-hosted or managed    | Self-hosted posture follows your infrastructure. For the managed clouds, confirm BAA per vendor.                                                                                                          | [C] on managed offerings                              |

The architectural point made in every retrieval review: **a vector index is a PHI store with
weaker default access control than the warehouse.** It is held to the same bar — row-level and
column-level entitlement enforcement, the same encryption and key ownership, the same audit logging,
the same retention policy. Metadata filtering must carry the user's entitlements, not the
application's, or the retrieval layer becomes an access-control bypass with a chat interface in
front of it.

## The ten mandatory defaults

Tool choice changes. These do not. These ten are the mandatory defaults in the architecture
standards owned here, and a deviation from any of them needs an ADR and a named approver — usually
the chair. Several of them are here because something went wrong first.

> **Pattern — mandatory architecture defaults:** Ten defense-in-depth controls are the default
> build; any deviation costs an ADR and a named approver, so compliance survives whichever tool wins.

```mermaid
flowchart TB
    subgraph Z1["Boundary"]
      A["Source systems:<br/>claims, clinical, EHR, member"] --> B["Ingestion with<br/>field-level classification"]
      B --> C{"Does the consumer<br/>need identified data?"}
      C -->|"No"| D["De-identify at the boundary:<br/>Safe Harbor or Expert Determination"]
      C -->|"Yes, with justification"| E["Tokenize direct identifiers,<br/>keep a re-identification vault"]
    end
    subgraph Z2["Governed platform, private network only"]
      D --> F["Lakehouse / warehouse<br/>CMK, private endpoints, no public access"]
      E --> F
      F --> G["Policy enforcement:<br/>row and column policies,<br/>purpose-scoped views,<br/>minimum necessary projection"]
    end
    subgraph Z3["AI serving"]
      G --> H["Prompt construction:<br/>only required fields,<br/>PHI minimised"]
      H --> I["Inference on a HIPAA-eligible<br/>service, regional deployment,<br/>zero or minimal retention"]
      I --> J["Redaction at the trace boundary"]
      J --> K["Observability and eval store<br/>under BAA or self-hosted"]
    end
    G --> L["Immutable audit trail:<br/>who, what, when, why,<br/>exported to SIEM"]
    I --> L
    K --> L
```

1. **Private endpoints only, and no public endpoints.** Every data and AI service reachable only
   over private connectivity, with public network access disabled at the resource level and enforced
   by policy (Azure Policy, SCPs, organisation policy constraints), not by convention. If it can be
   turned on by a developer, it will be.
2. **Egress allowlisting.** Default-deny outbound from every compute environment that touches PHI,
   with an explicit allowlist of approved endpoints. This is the control that catches the
   unapproved-SaaS and shipped-traces-to-a-vendor failure modes. Most estates are missing it.
   Adding it is what surfaced the trace-egress problem above.
3. **De-identification at the boundary.** De-identify as early as the use case allows, and make the
   identified path the exception that needs justification. Every downstream approval gets cheaper.
   Model development in particular should default to de-identified or synthetic data.
4. **Tokenization with a separated vault.** Where you need referential integrity across datasets but
   not identity, tokenize direct identifiers and hold the mapping in a separately controlled vault
   with its own access path and audit. Analysts get joins without identity.
5. **PHI minimisation in prompts and logs.** Treat the prompt as a disclosure subject to the minimum
   necessary standard. Send the fields the task needs, not the record. Redact at the logging and
   tracing boundary. Make PHI pattern detection a CI check on prompt templates, so the control is
   enforced at build time rather than discovered in an audit.
6. **Zero-retention or minimum-retention inference.** Configure the shortest retention the vendor
   offers and verify it in the resource configuration rather than trusting the contract — Azure's
   `ContentLogging: false` check is a good model for this. Where zero retention conflicts with BAA
   coverage, as it does for Anthropic's covered models, make that trade explicitly and record the
   decision.
7. **Tenant and workload isolation.** Separate subscriptions or accounts per environment, separate
   workspaces or catalogs per data domain, no shared compute between PHI and non-PHI workloads, and
   no production data in lower environments. Ever. The exception request for "just this once to
   reproduce a bug" is the most common path to an incident.
8. **Identity-propagated access, not service-account access.** Retrieval, agents and BI must enforce
   the end user's entitlements. A service account with broad read access behind a chat interface is
   an access-control bypass with a friendly UI.
9. **Comprehensive, immutable audit trails.** Who accessed what, when, for what purpose, across
   data, model and retrieval layers, written to append-only storage, exported to the SIEM, retained
   to policy. Breach notification has a 60-day clock; forensic reconstruction is not optional, and
   you cannot add logging retroactively.
10. **Flow-down and re-review.** BAA obligations flow down to every subprocessor. Re-review every
    approved tool at contract renewal and whenever the vendor changes its data-handling terms, and
    subscribe to the eligibility lists. The approval you granted in 2024 was granted against terms
    that may no longer exist.

## Using this file

Bring it to a review in the order given here. Hard gates first: BAA, in-scope service list,
training-data terms. Then the configuration checklist. Then the ten defaults above as the design
standard. A tool that fails a hard gate is not a design problem to solve — it is a different tool,
and getting that answer in week one instead of week six is the reason this file exists at all.

And verify the lines above before citing them. They were accurate on 2026-10-04 against the
sources linked. Eligibility lists, covered-product names and BAA scopes change, and the vendor's
current documentation beats anything here.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
