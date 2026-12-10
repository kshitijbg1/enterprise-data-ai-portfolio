# Healthcare Interoperability: FHIR at the Edge, Canonical in the Middle

**FHIR is an excellent interface and a poor analytical store. X12 is an excellent settlement format
and a terrible data model. The architecture that works keeps both at the boundary and runs a
canonical model in between.**

**Challenge** — Inbound data arrives in four or five incompatible paradigms — X12, HL7v2, flat files, FHIR — each with its own identifiers, code systems and idea of what a date means.

**Industry problem** — Standardising on any one wire format either buries analytics in deeply nested resources or loses the fields only another format carries, so payers and providers run perpetual reconciliation instead of one source of truth.

**Approach** — Keep FHIR and X12 as interface shapes at the boundary and run a canonical relational model in the lakehouse that analysts and models work against.

**Standard pattern** — FHIR facade and canonical model: EDI X12 and FHIR at the edge, a canonical relational store in the middle, with a terminology service and master patient index underneath.

**Outcome** — FHIR-based interoperability pipelines lifted reporting accuracy 25% and eliminated 140 hours a month of manual reconciliation across 22 source systems for a 3M-member payer (career outcome).

Every payer and provider has the same shape of problem. Inbound data arrives in
four or five incompatible paradigms: X12 transaction sets for claims and eligibility, HL7v2 messages
from clinical systems, flat files over SFTP from everything old, FHIR resources from newer partners
and from the CMS mandates. Each one has its own identifiers, its own code systems, its own idea of
what a date means. Teams that try to standardize on one of them — usually FHIR, because it is the
one with a mandate behind it — end up either writing analytical queries against deeply nested
resources or losing information that only X12 can carry.

The pattern that holds is a canonical relational model in the lakehouse, with FHIR and X12 as
interface shapes on the way in and on the way out. Analysts and models work against the canonical
layer. External partners and regulators get FHIR. Trading partners get X12. The translation is a
maintained asset, not an incident.

> **Pattern — FHIR facade over a canonical model:** Standards live at the boundary — FHIR for
> partners and regulators, X12 for trading partners — while a canonical relational model is the one
> analytical source of truth in between.

The result, in practice: enterprise data models, standardized integration patterns and FHIR-based
interoperability pipelines lifted reporting accuracy **25%** and eliminated **140 hours per month**
of manual reconciliation, on a platform unifying **22 source systems** and **30TB** of claims and
clinical data for a **3M-member** payer.

> **Provenance.** These are career outcomes. Everything runnable in this repository is an
> independent reference implementation on synthetic data and public standards, with no client
> systems, proprietary code, or PHI.

Building these pipelines predates FHIR as a mandate — clinical and interoperability data
repositories early on, then the enterprise data models and FHIR-based integration patterns for a
3M-member payer, with ownership of the design and a 20-person team run through five releases. The
canonical-versus-FHIR-native call was made on that platform, written up as the ADR that is now the
enterprise standard, and defended in design review roughly once a quarter. The terminology service
and the MPI design below are the two things worth building first — a lesson from two programs where
they were built last.

<!--
> 🖼 **Figure 1 — FHIR at the edge, canonical in the middle.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** the whole thesis of this document in one picture — that standards belong at the
>   boundaries and a canonical relational model belongs in between, so neither format has to do a
>   job it is bad at.
> - **Contains:** three vertical bands. **Left, "Inbound edge":** five format chips — _X12 (837,
>   835, 834, 270/271, 278)_, _HL7v2 (ADT, ORU, ORM, SIU, DFT)_, _Flat file / SFTP from EHR
>   reporting models_, _FHIR R4 from partners and CMS exchange_, _Reference and terminology_ — each
>   feeding a thin _parse and retain raw_ strip. **Centre, "Canonical relational model":** a wide
>   panel of ten entity boxes in two rows — member, enrollment span, claim header, claim line,
>   provider, encounter, diagnosis, procedure, observation, authorization — with two badges on the
>   panel edge: _bi-temporal — current truth and as-filed truth_, and _no information loss from
>   X12_. Two service boxes docked to this band's left edge and feeding into it: _Terminology
>   service — version aware by service date_, and _Identity resolution — member MPI and provider at
>   the arrangement grain_. **Right, "Outbound edge":** five projection chips — _FHIR facade
>   (Patient Access, Provider Access, PDex)_, _Bulk FHIR export_, _X12 outbound (835, 834, 271, 278
>   response)_, _Regulatory submissions_, _Partner sharing_ — with one _consent filter, per request,
>   per purpose of use_ gate drawn across all five. A full-width strip underneath: _Bronze retains
>   every raw file and message — remap and replay, never re-request_.
> - **Style:** clean enterprise architecture poster, flat vector, muted blue tones for the centre
>   band and a lighter grey-blue for the two edge bands so the centre clearly reads as the source of
>   truth, legible at 1600px wide, light background, no vendor logos, no PHI.
> - **File:** `images/interop-edge-and-canonical.png`
> - **Size:** 1600×900
-->

---

## C4 Level 1 — interoperability in context

```mermaid
graph TB
    subgraph External["External parties"]
        PROVIDER["Providers and clearinghouses<br/>837, 270, 278"]
        EHRSYS["EHR systems<br/>HL7v2, FHIR R4, flat extracts"]
        LAB["Labs and pharmacy<br/>HL7v2 ORU, NCPDP"]
        MEMBER["Members and member apps<br/>Patient Access API"]
        PAYER2["Other payers<br/>Payer-to-Payer exchange"]
        CMS["CMS and regulators<br/>encounters, quality submissions"]
        VENDOR["Third-party apps<br/>SMART on FHIR"]
    end

    INTEROP["Interoperability platform<br/>ingest, translate, govern, expose"]

    LAKE["Governed lakehouse<br/>canonical model<br/>bronze / silver / gold"]

    subgraph Internal["Internal consumers"]
        OPS["Operational systems<br/>prior auth, care management,<br/>member services"]
        ANALYTICS["Analytics and BI"]
        QUAL["Quality and risk<br/>HEDIS, Stars, HCC"]
        AI["AI platform<br/>RAG, GraphRAG, agents"]
    end

    PROVIDER <--> INTEROP
    EHRSYS --> INTEROP
    LAB --> INTEROP
    MEMBER <--> INTEROP
    PAYER2 <--> INTEROP
    INTEROP --> CMS
    VENDOR <--> INTEROP

    INTEROP <--> LAKE
    LAKE --> ANALYTICS
    LAKE --> QUAL
    LAKE --> AI
    LAKE --> OPS
    INTEROP --> OPS
```

---

## C4 Level 2 — container diagram

```mermaid
graph TB
    subgraph EDGE["Interoperability edge"]
        SFTPGW["SFTP gateway<br/>arrival contract, checksum,<br/>PGP decrypt, quarantine"]
        X12GW["X12 gateway<br/>ISA/GS/ST envelope parse,<br/>997/999 acknowledgement,<br/>TA1 on envelope errors"]
        HL7GW["HL7v2 interface engine<br/>MLLP listener, ACK/NACK,<br/>message type routing"]
        FHIRIN["FHIR ingest endpoint<br/>validate against profiles,<br/>bulk import NDJSON"]
        APIGW["API gateway<br/>OAuth 2.0, SMART scopes,<br/>rate limit, consent check"]
    end

    subgraph TRANS["Translation and enrichment"]
        PARSE["Parsers<br/>X12 segment, HL7v2 ER7,<br/>fixed-width, FHIR JSON"]
        MAP["Canonical mapper<br/>declarative source-to-canonical maps,<br/>versioned per feed"]
        TERM["Terminology service<br/>code validation, crosswalks,<br/>value set expansion,<br/>version-aware by service date"]
        MPI["Identity resolution<br/>member MPI + provider master,<br/>deterministic then probabilistic,<br/>stewardship queue"]
        CONSENT["Consent service<br/>scope, purpose of use,<br/>sensitive data segmentation"]
    end

    subgraph LAKE["Governed lakehouse"]
        BRZ["Bronze<br/>parsed source-shaped history<br/>raw segments retained"]
        SLV["Silver<br/>canonical model<br/>member, claim, encounter,<br/>provider, authorization, observation"]
        GLD["Gold<br/>measure and reporting marts"]
    end

    subgraph EXPOSE["Exposure tier"]
        FHIRSRV["FHIR facade<br/>R4 resources projected from canonical<br/>search params, _include, paging"]
        BULK["Bulk FHIR export<br/>asynchronous, group-scoped,<br/>NDJSON to signed storage"]
        X12OUT["X12 outbound<br/>835, 834, 271, 278 response"]
        SUB["Regulatory submissions<br/>encounters, quality, Stars"]
        SHARE["Partner data sharing<br/>Delta Share"]
    end

    AUDIT["Audit and provenance store<br/>every exchange, every access"]

    SFTPGW --> PARSE
    X12GW --> PARSE
    HL7GW --> PARSE
    FHIRIN --> PARSE
    APIGW --> FHIRSRV
    APIGW --> BULK

    PARSE --> BRZ
    BRZ --> MAP
    MAP --> SLV
    TERM --> MAP
    MPI --> MAP
    SLV --> GLD

    SLV --> FHIRSRV
    SLV --> X12OUT
    GLD --> SUB
    SLV --> BULK
    GLD --> SHARE

    CONSENT -.->|"filters every read"| FHIRSRV
    CONSENT -.-> BULK
    EDGE --> AUDIT
    EXPOSE --> AUDIT
```

---

## The canonical model, and why not FHIR-native

This is the decision defended most often — it has come back to the review board every year since —
so here is the reasoning in full.

**What FHIR is good at.** A well-specified, widely implemented interface. Profiles and
implementation guides give you a shared contract with external parties. The mandates require it.
Resource-level granularity suits transactional exchange: fetch one patient's conditions, post one
observation.

**What FHIR is bad at.** Analytics. A `Claim` resource with nested line items, `Coverage` references
and contained extensions is slow and painful to query at 30TB. Computing a HEDIS denominator across
three million members in FHIR means either exploding deeply nested arrays on every query or
maintaining a flattened copy — at which point you have a canonical model and are pretending you do
not. FHIR also has no native concept of bi-temporality, which healthcare analytics requires: a claim
adjusted in August changes what January looks like, and you need both the current truth and the
truth as filed.

**What X12 is good at.** Settlement. It carries exactly the fields the transaction needs, with
trading-partner-specific companion guides, and it is what the industry actually runs claims on.

**What X12 is bad at.** Being a data model. Nothing about looping segments, qualifier-dependent
field meanings and composite elements survives contact with an analyst.

So the choice was a canonical relational model in silver, with FHIR and X12 as projections and as
ingestion shapes. That call was made knowing it would be unpopular with the team that wanted
FHIR-native, and they were consulted in the ADR rather than around. The canonical entities below are
the ones defined for it.

| Canonical entity                 | Fed by                             | Projected out as                                      |
| -------------------------------- | ---------------------------------- | ----------------------------------------------------- |
| `member`                         | 834, member master, MPI            | FHIR `Patient`, `Coverage`; 271 response              |
| `enrollment_span`                | 834, eligibility files             | FHIR `Coverage`; 271 benefit detail                   |
| `claim_header` / `claim_line`    | 837I, 837P, 837D, 835              | FHIR `Claim`, `ClaimResponse`, `ExplanationOfBenefit` |
| `provider` / `provider_location` | credentialing, roster files, NPPES | FHIR `Practitioner`, `Organization`, `Location`       |
| `encounter`                      | HL7v2 ADT, EHR extracts, 837       | FHIR `Encounter`                                      |
| `diagnosis` / `procedure`        | 837, HL7v2, EHR extracts           | FHIR `Condition`, `Procedure`                         |
| `observation`                    | HL7v2 ORU, lab extracts            | FHIR `Observation`, `DiagnosticReport`                |
| `medication`                     | NCPDP, pharmacy claims, EHR        | FHIR `MedicationRequest`, `MedicationDispense`        |
| `authorization`                  | 278, UM system                     | FHIR `Claim` with use=preauthorization, Da Vinci PAS  |
| `remittance`                     | 835                                | FHIR `PaymentReconciliation`                          |

The canonical layer keeps what FHIR drops and what X12 buries. Bronze retains the original raw
segments and messages, so when a mapping turns out to be wrong you re-derive instead of
re-requesting.

---

## X12 processing: the transaction sets and what each one costs you

```mermaid
flowchart TD
    IN["Inbound file<br/>SFTP or AS2"] --> ENV["Envelope validation<br/>ISA / GS / ST structure"]
    ENV -->|"envelope invalid"| TA1["TA1 rejection<br/>return to trading partner"]
    ENV --> SYN["Syntax validation<br/>segment order, element types"]
    SYN -->|"syntax errors"| ACK999["999 with error detail<br/>per transaction set"]
    SYN --> BIZ["Business validation<br/>companion guide rules,<br/>member and provider existence"]
    BIZ -->|"business rejection"| RESP["Transaction-level response<br/>277CA, 824, or 835 denial"]
    BIZ --> CANON["Map to canonical<br/>loop and segment to entity"]
    CANON --> TERMV["Terminology validation<br/>code set active on service date"]
    TERMV --> ID["Identity resolution<br/>member and provider to enterprise id"]
    ID --> SLV["Silver canonical tables"]
    IN --> RAW["Raw file retained<br/>immutable, dated"]
    RAW -.->|"replay source"| CANON
```

| Set             | What it is                                             | Where the difficulty actually is                                                                                                                                                                                                         |
| --------------- | ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **837** (I/P/D) | Claim submission — institutional, professional, dental | Loop hierarchy is deep and the same data element means different things by qualifier. Institutional and professional differ enough to need separate maps. Companion guides vary per trading partner, so the map is per-feed, not global. |
| **835**         | Remittance advice                                      | Reconciling 835 back to the originating 837 line. Claim and line identifiers do not always survive the round trip, and adjustment reason codes carry the real story in CARC/RARC pairs.                                                  |
| **834**         | Enrollment and maintenance                             | Retroactivity. A January enrollment change arriving in April must restate January without destroying what you previously reported. Full-file versus change-file reconciliation is the recurring failure.                                 |
| **270/271**     | Eligibility inquiry and response                       | Real-time latency budget, usually a few seconds. The 271 has to assemble benefit detail from a canonical model that was designed for analytics. This is where a serving cache earns its place.                                           |
| **278**         | Prior authorization request and response               | Modelling the clinical attachment and the review state machine. Maps to Da Vinci PAS on the FHIR side, and that mapping is the least mature of the set.                                                                                  |

Two rules learned the expensive way.

**Acknowledge at the right layer.** TA1 for envelope problems, 999 for syntax, and a business
response for business rejections. An early X12 gateway shipped a single "rejected" message
because it was simpler, and trading partner support became a standing meeting — the partner could
not tell whether to fix the file or fix the data. It was rebuilt layered.

**Keep the raw segments in bronze.** Companion guide interpretations get revised. A partner
clarified a field eighteen months after it had been mapped, and because the raw segments were there
the fix was a remap and replay instead of a resend of two years of 837s. That is the second time
replay has paid for the storage, and it is why raw retention became a standard rather than a
per-feed choice.

---

## HL7v2 and the clinical side

```mermaid
flowchart LR
    MLLP["MLLP listener<br/>per sending facility"] --> ACK{"Parse and validate"}
    ACK -->|"accept"| AA["ACK AA<br/>application accept"]
    ACK -->|"reject"| AR["ACK AR / AE<br/>with error segment"]
    AA --> ROUTE["Route by message type"]
    ROUTE --> ADT["ADT<br/>admit, discharge, transfer<br/>to encounter"]
    ROUTE --> ORU["ORU<br/>observation result<br/>to observation"]
    ROUTE --> ORM["ORM / OMG<br/>orders"]
    ROUTE --> SIU["SIU<br/>scheduling"]
    ROUTE --> DFT["DFT<br/>detail financial transaction"]
    ADT --> CANON["Canonical mapper"]
    ORU --> LOINCM["LOINC mapping<br/>local code to standard"]
    LOINCM --> CANON
    ORM --> CANON
    SIU --> CANON
    DFT --> CANON
    CANON --> SLV["Silver canonical"]
```

HL7v2 is not actually standardized in the way its name suggests. Every sending facility has local
Z-segments, local code sets and a local interpretation of optional fields. One attempt to build a
single generic map was abandoned: the engineering reality is that each interface is its own mapping
asset with its own test corpus, so the platform's job became making the next interface fast rather
than pretending one map fits all.

The highest-value piece of work in HL7v2 ingestion is **local-to-LOINC mapping for lab results**,
and it is easy to see too late. A sending facility's local lab code for hemoglobin A1c will not match
the next facility's. Until both map to the same LOINC code, a diabetes measure cannot be computed
across the population — which is how a quality program discovered its numbers were wrong rather than
late. This is unglamorous mapping work, it needs a named owner, and it determines whether quality
analytics are real.

### Modernizing EHR reporting models and legacy flat-file connectivity

A large share of clinical data still arrives as scheduled extracts from EHR reporting databases —
typically a normalized transactional-shaped reporting store plus a dimensional warehouse layer built
on top of it, landed as flat files over SFTP on a nightly schedule. These are well-built structures
and they were designed for on-premises reporting, not for a cloud lakehouse serving models and
self-service analytics.

This is the modernization pattern used here, assembled from the 14+ modernizations led:

| Legacy state                                        | Target state                                                                                       | What makes it work                                                                                                                                                                       |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Nightly full-table flat-file extracts over SFTP     | Incremental extracts with a reliable watermark, or CDC where the source permits                    | Arrival contract per feed: filename pattern, cadence, record count tolerance, checksum. Enforced before parsing.                                                                         |
| Reports built directly on the EHR dimensional layer | Dimensional layer mapped into the canonical model, measures rebuilt in the governed semantic layer | Mapping the vendor's dimensional grain to canonical entities, and documenting where their definition differs from the enterprise definition. That difference is the real migration risk. |
| Per-report extract logic                            | One ingestion of the reporting model, many governed products on top                                | Stops the proliferation of near-duplicate extracts that each embed slightly different filters.                                                                                           |
| Hand-managed SFTP credentials and scripts           | Managed gateway with key rotation, PGP handling, quarantine and alerting                           | Removes the single-person dependency that these integrations always accumulate.                                                                                                          |
| No history beyond the current extract               | Bronze retains every extract, dated and immutable                                                  | Makes restatement and replay possible, which is what regulatory reporting needs.                                                                                                         |

The hardest part is not technical, and it is the part most often underestimated. The vendor's
dimensional layer carries measure definitions the organization has reported on for years, and they
will not always match the enterprise definition being standardized on. Reconciling the two numbers,
deciding which is right and getting business sign-off is the critical path, and it is a business
decision to escalate rather than an engineering one to make. Discovery time for it is now budgeted
explicitly, after a case that surfaced in user acceptance testing and cost a release.

---

## FHIR facade over a governed lakehouse

```mermaid
sequenceDiagram
    participant APP as Client app<br/>SMART on FHIR
    participant GW as API gateway
    participant AUTHZ as Authorization<br/>scopes + consent
    participant FAC as FHIR facade
    participant CACHE as Serving cache
    participant LH as Lakehouse<br/>canonical silver
    participant AUD as Audit store

    APP->>GW: GET /Patient/{id}/Condition<br/>Bearer token
    GW->>AUTHZ: validate token, scopes,<br/>purpose of use
    AUTHZ->>AUTHZ: consent check:<br/>does this member permit<br/>this scope to this client?
    AUTHZ-->>GW: permitted scope set<br/>+ sensitive-category exclusions
    GW->>FAC: authorized request
    FAC->>CACHE: lookup projection
    alt cache hit and fresh
        CACHE-->>FAC: Condition resources
    else miss or stale
        FAC->>LH: query canonical diagnosis<br/>filtered by member + scope
        LH-->>FAC: canonical rows
        FAC->>FAC: project to FHIR R4<br/>apply US Core profile
        FAC->>CACHE: populate
    end
    FAC->>AUD: log: who, what, which member,<br/>which scope, when
    FAC-->>APP: FHIR Bundle with provenance
```

The facade keeps the lakehouse as the single source of truth, with no second operational FHIR store
to reconcile against it. The accepted trade is latency: projecting FHIR resources from relational
canonical tables at request time is slower than reading a native FHIR store, so the read-through
serving cache was in the design from the start rather than added as an optimization later.

When a real FHIR server beats a facade: if the workload is genuinely transactional — external
parties writing resources, `$submit-data` operations, subscriptions with low-latency notification.
Facades handle read-heavy exposure well and write-heavy exchange poorly. On most payer programs the
mandated APIs are read-heavy, which is why the facade wins.

### Bulk FHIR export

```mermaid
flowchart LR
    REQ["POST /Group/{id}/$export<br/>_type, _since, _typeFilter"] --> KICK["Kick-off<br/>202 Accepted + status URL"]
    KICK --> JOB["Async job<br/>Spark over canonical tables"]
    JOB --> CONS["Consent and scope filter<br/>per member in the group"]
    CONS --> PROJ["Project to FHIR NDJSON<br/>one file per resource type"]
    PROJ --> SIGN["Write to signed URLs<br/>time-limited, per-request"]
    SIGN --> POLL["Status endpoint returns manifest<br/>when complete"]
    JOB --> AUD["Audit: requester, group,<br/>resource types, member count"]
```

Bulk export is the operation the lakehouse is genuinely better at than a transactional FHIR server.
Exporting a hundred thousand members' resources is a Spark job over partitioned tables, which is
exactly what the platform is built for. The parts that need care are consent filtering per member
inside the group, and the time-limited signed URLs — a bulk export manifest that stays valid
indefinitely is a data breach waiting for a misplaced link.

---

## Terminology services: the layer everyone skips

Healthcare data platforms do not fail on compute. They lose credibility over code systems — twice
observed directly, one of those first-hand.

```mermaid
graph LR
    subgraph TERMSVC["Terminology service"]
        CS["Code systems<br/>ICD-10-CM, ICD-10-PCS,<br/>CPT, HCPCS, SNOMED CT,<br/>LOINC, NDC, RxNorm"]
        VER["Version registry<br/>effective dates per release"]
        VS["Value sets<br/>measure-specific,<br/>versioned and dated"]
        XW["Crosswalks<br/>ICD-9 to ICD-10,<br/>local to LOINC,<br/>NDC to RxNorm"]
        EXP["Expansion API<br/>value set to code list<br/>as of a date"]
        VAL["Validation API<br/>is this code valid<br/>for this service date?"]
    end
    FEEDS["Ingestion pipelines"] --> VAL
    MEASURES["Measure logic<br/>HEDIS, Stars, HCC"] --> EXP
    MAPPERS["Canonical mappers"] --> XW
    CS --> VER --> VS
    VS --> EXP
    CS --> VAL
```

Four requirements treated as mandatory in any design approved here:

**Version awareness by service date.** ICD-10-CM updates annually in October. A code valid for a
2024 service date may not exist for 2022. Validating against "current" codes silently rejects
historical data or, worse, accepts a code that meant something different then. Validation takes a
date parameter.

Drawn against time, it is obvious why. Any claim, measure or audit question lands on a vertical line
somewhere in here, and the only correct code set is the bar that line crosses:

```mermaid
gantt
    title Code set and value set effectivity (illustrative shape, not actual release dates)
    dateFormat YYYY-MM-DD
    axisFormat %Y
    section ICD-10-CM
    FY2023 code set        :2022-10-01, 2023-09-30
    FY2024 code set        :2023-10-01, 2024-09-30
    FY2025 code set        :2024-10-01, 2025-09-30
    section Measure value sets
    MY2023 value sets      :2023-01-01, 2023-12-31
    MY2024 value sets      :2024-01-01, 2024-12-31
    MY2025 value sets      :2025-01-01, 2025-12-31
    section Retroactive work
    Claim adjusted late    :2024-08-01, 2024-08-31
    Rate filed, must repro :2024-06-01, 2024-12-31
```

The two bottom bars are the reason this cannot be solved by keeping the code lists current. A claim
adjusted in August still has a 2023 service date, and a rate filed in June must be reproducible in
December against the value set version that was in force at filing. Both need the past, on demand.

**Value sets are versioned and dated.** A HEDIS measure's value set for measurement year 2024 is not
the 2025 one. If you cannot reproduce a filed rate using the value set version in force at filing
time, you cannot defend it in an audit. Value sets go in the catalog with effective dates, same as
any other data.

**Crosswalks are owned, not inherited.** Local lab code to LOINC, NDC to RxNorm, legacy ICD-9 data
to ICD-10. These mappings embed clinical judgment. They need a named owner, a review cadence, and
version history.

**Validation severity is tiered.** An invalid member identifier is a hard failure. An unmappable
local lab code is a soft failure that flags and continues, because holding the entire clinical feed
for one unmapped code is worse than publishing with a known gap. The gap goes on the scorecard.

---

## Identity resolution and the MPI

```mermaid
flowchart TD
    IN["Inbound record<br/>with source identifiers"] --> DET["Deterministic pass<br/>exact match on<br/>SSN+DOB, member id + plan,<br/>MRN + facility, NPI"]
    DET -->|"single match"| LINK["Link to enterprise id"]
    DET -->|"no match"| PROB["Probabilistic pass<br/>weighted comparison:<br/>name, DOB, sex, address,<br/>phone, partial identifiers"]
    PROB -->|"score above auto-link"| LINK
    PROB -->|"score in review band"| QUEUE["Stewardship queue<br/>human review,<br/>decision recorded as a rule"]
    PROB -->|"score below threshold"| NEW["Create new enterprise id"]
    DET -->|"multiple matches"| QUEUE
    QUEUE --> LINK
    QUEUE --> NEW
    LINK --> SURV["Survivorship<br/>best-value per attribute<br/>by source trust + recency"]
    SURV --> GOLDEN["Enterprise member record<br/>with full link history"]
    GOLDEN --> UNMERGE["Unmerge capability<br/>every link reversible"]
```

The design choices here, and ones worth making again:

**Deterministic first, and prefer it.** A deterministic match is explainable to a steward, to a
clinician and to an auditor. Probabilistic matching is necessary for the residual, and its decisions
are harder to defend.

**A review band, not a single threshold.** Fully automated probabilistic linkage is unacceptable in
healthcare. A false merge joins two people's clinical histories, and the downstream harm — a
medication list that includes someone else's allergies — is not a data quality ticket. The review
band is where the risk gets absorbed by a human.

**Every link is reversible.** Wrong merges will happen. The architecture has to support unmerge with
full propagation to everything derived from the merged record. The cost of getting this wrong is
known precisely: the first MPI built here assumed merges were final, and retrofitting reversible
linkage was close to a rebuild of the identity layer.

**Stewardship decisions become rules.** A steward resolving the same class of ambiguity for the
fortieth time is a missed automation. Their decisions feed back into the deterministic rule set.

Provider identity is a separate and in some ways nastier problem: one clinician has an individual
NPI, practices at several locations under several organizational NPIs, with different taxonomy codes
and contract terms per arrangement. An early approach used one record per practitioner because it
was simpler, and collapsing the arrangements destroyed exactly the information network adequacy and
contract analytics depend on. Provider identity is now resolved at the
practitioner-location-arrangement grain from the start, and a design that does not is not approved.
The digital twin work that improved network adequacy forecasting accuracy **15%** was only possible
on the finer grain.

---

## Consent and sensitive data

Consent is enforced as an access-time filter, not an ingestion-time one. Ingest what is permitted to
ingest; filter what is permitted to disclose, per request, per purpose of use. The reasoning is
simple and it settles the argument every time it comes up: consent changes, and data already
ingested does not retroactively un-ingest.

| Concern                      | How it is handled                                                                                                                                                        |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Patient Access authorization | SMART on FHIR scopes, member-granted, revocable; revocation effective on the next request                                                                                |
| Purpose of use               | Carried in the token and logged; treatment, payment, operations and research get different scope sets                                                                    |
| Sensitive categories         | Behavioural health, substance use disorder, HIV, reproductive health and genetic data tagged in the catalog and excluded from a disclosure unless specifically consented |
| Minimum necessary            | Column masks and row filters in the catalog, so the restriction applies to every engine, not just the API                                                                |
| Adolescent and proxy access  | Policy-driven, age-aware and jurisdiction-aware, evaluated at request time                                                                                               |
| Audit                        | Every disclosure recorded with requester, member, scope, purpose and timestamp                                                                                           |

Sensitive-category segmentation is the part that most often gets deferred — deferred and regretted
here. It is genuinely hard: a substance use disorder diagnosis can appear in a diagnosis
code, a medication, a lab result, a facility type, and free text in a clinical note. Tagging only
the diagnosis field leaves the information disclosed by four other paths. Getting this right
requires tagging at the canonical attribute level and treating any derived product as inheriting the
tag.

---

## CMS rules and Da Vinci implementation guides

| Requirement                 | What it mandates                                                                               | Architectural consequence                                                                                                         |
| --------------------------- | ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Patient Access API**      | Members can retrieve claims, encounters, clinical data and formulary through a third-party app | FHIR facade, SMART on FHIR authorization, member-facing consent and revocation                                                    |
| **Provider Directory API**  | Public, unauthenticated provider directory                                                     | Separate unauthenticated path with its own cache and rate limiting; no PHI in this path at all                                    |
| **Payer-to-Payer exchange** | On member request, send their data to their new payer                                          | Bulk export scoped to one member, plus an inbound path that reconciles another payer's data into your canonical model via the MPI |
| **Provider Access API**     | Providers can retrieve data for their attributed patients                                      | Attribution logic as a governed data product; authorization keyed on the attribution relationship, which changes monthly          |
| **Prior Authorization API** | Electronic prior auth with decision and documentation requirements                             | Da Vinci PAS/CRD/DTR over the UM system; 278 and FHIR must agree, which is the real integration work                              |
| **Da Vinci CRD**            | Coverage requirements surfaced in the provider workflow                                        | Rules exposed as a decision service callable from an EHR at the point of order                                                    |
| **Da Vinci DTR**            | Documentation templates and automated completion from the record                               | Questionnaire resources plus a mapping from canonical clinical data to prefill answers                                            |
| **Da Vinci PAS**            | Prior auth request and response as FHIR                                                        | FHIR-to-X12-278 translation in both directions, including the review state machine                                                |
| **Da Vinci PDex**           | Payer data exchange, member and provider access                                                | Overlaps Patient Access; one projection layer serves both                                                                         |

A practical note on sequencing, and this is the advice now given in every discovery workshop. Teams
start with the Patient Access API because it is the most visible, and one program did exactly that
before the lesson landed. The set that generates the most engineering value is prior authorization,
because it forces the canonical model, the terminology service and the UM integration to be correct,
and it is the one with a measurable operational outcome. Prior authorization turnaround moving from
**5 days to 24 hours** across **400K annual requests** came from that work combined with the AI
platform, not from the API alone.

<!--
> 🖼 **Figure 2 — A prior authorization request crossing the platform.** _(animation to generate)_
>
> - **Type:** animation (GIF/MP4)
> - **Shows:** where the five days actually went, and which steps the platform removed — the value
>   is in seeing the request wait, then not wait.
> - **Contains:** a single horizontal track with the request drawn as a moving token, and an elapsed
>   clock in the top right that advances with it. Seven stations along the track: (1) _Provider
>   submits — X12 278 or Da Vinci PAS_; (2) _Envelope and syntax validation — TA1 / 999_; (3) _Map
>   to canonical — authorization entity_; (4) _Terminology validation — code set active on the
>   service date_; (5) _Identity resolution — member and provider to enterprise id_; (6) _Retrieve
>   criteria and member history — policy in force on the date of service, prior auths, claims_; (7)
>   _Clinical reviewer decision — batched, with evidence and citations shown_; then _Response — 278
>   response and PAS_. Run it twice. **Pass one, labelled "Before":** the token stalls visibly at
>   stations 6 and 7 — fanned-out manual lookup icons at 6, a one-at-a-time review queue at 7 — and
>   the clock reaches _5 days_. **Pass two, labelled "After":** stations 1 to 6 complete in a quick
>   continuous sweep, station 7 shows a batch of items with two flagged for attention, and the clock
>   stops at _24 hours_. Hold the final frame with both clocks side by side and a caption _400K
>   requests a year_. Motion beats: roughly 2 seconds per station in pass one with two long holds, 1
>   second per station in pass two, 3-second hold on the final frame, then loop.
> - **Style:** clean flat vector motion graphic, muted blue tones with one amber accent for the
>   stall points and one green accent for the decision, large legible labels, light background, no
>   vendor logos, no PHI, no real names; synthetic content only.
> - **File:** `images/prior-auth-request-traversal.gif`
> - **Size:** 1600×600
-->

---

## Design decisions and trade-offs

Each row is a call made on this architecture, and what was accepted in exchange.

| #   | Decision                  | Options considered                                               | What was chosen and why                                                                                                                                                  | What it costs                                                                                                         |
| --- | ------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| 1   | Storage model             | FHIR-native document store, canonical relational, both           | **Canonical relational in silver, FHIR as a projection.** Analytics at 30TB on nested resources does not work, and FHIR has no bi-temporality.                           | A mapping layer in both directions, versioned and tested. See the worked ADR in [`adr-template.md`](adr-template.md). |
| 2   | FHIR exposure             | Full FHIR server, facade over the lakehouse                      | **Facade.** No second source of truth to reconcile; bulk export is a Spark job, which the platform is good at.                                                           | Higher read latency, mitigated by a serving cache. A genuinely write-heavy workload would need a real server.         |
| 3   | X12 mapping               | One global map per transaction set, map per trading partner feed | **Per feed, from shared building blocks.** Companion guides differ materially; a global map encodes one partner's assumptions.                                           | More maps to maintain. Managed with a shared segment library and per-feed overrides.                                  |
| 4   | Raw retention             | Parse and discard, retain raw                                    | **Retain raw files and messages in bronze, immutably.** Companion guide reinterpretation is routine; replay is the only sane answer.                                     | Storage cost, and a PHI retention obligation on raw data. Both planned for explicitly.                                |
| 5   | Acknowledgement strategy  | Single rejection message, layered TA1/999/business               | **Layered.** A partner needs to know whether to fix the file or the data.                                                                                                | More implementation work on the edge. Cuts trading partner support load substantially.                                |
| 6   | Terminology               | Hard-code code lists in pipelines, central terminology service   | **Central service, version aware by service date.** Code lists embedded in pipeline code drift and cannot be audited.                                                    | A service to build and own. This is the highest-ROI component in the whole architecture.                              |
| 7   | Identity resolution       | Deterministic only, fully probabilistic, hybrid with stewardship | **Hybrid with a human review band.** A false clinical merge is a patient safety issue, not a data issue.                                                                 | Ongoing stewardship capacity. Non-negotiable in these designs.                                                        |
| 8   | Consent enforcement point | Filter at ingestion, filter at access                            | **At access, per request, with purpose of use.** Consent changes; ingested data does not retroactively un-ingest.                                                        | Every read path must consult consent, including bulk export and partner sharing.                                      |
| 9   | HL7v2 ingestion           | Direct to canonical, through bronze                              | **Through bronze with raw message retained.** Facility-local Z-segments and code sets get reinterpreted often.                                                           | An extra hop and more storage. Pays for itself the first time a facility changes an interface without notice.         |
| 10  | Legacy SFTP feeds         | Replace immediately, wrap and modernize incrementally            | **Wrap first with a managed gateway and arrival contracts, replace opportunistically.** The source systems are often out of your control and out of the program's scope. | Legacy feeds persist longer than anyone wants. Honest: some of them will outlive the program.                         |

---

## Lessons learned

**Build the terminology service in the first sprint.** On two programs it arrived late and the
pipelines built before it had code lists embedded in transformation code. Extracting them afterwards
touched every pipeline.

**Model provider identity at the arrangement grain from the start.** An early build used one record
per practitioner because it was simpler, and it was rebuilt when network adequacy analysis needed
practitioner-at-location-under-contract. That rebuild touched the canonical model and every
downstream product.

**Reconcile the EHR dimensional layer's measure definitions early.** Discovering in UAT that the
vendor's definition of an encounter differs from the enterprise definition costs a release. It is a
two-week discovery task if you do it up front.

**Treat unmerge as a day-one requirement.** The first MPI built here assumed merges were effectively
permanent. Adding reversible linkage with full downstream propagation afterwards cost several times
what designing for it would have. It is now the first thing checked in an identity design.

---

## Related

- [`healthcare-lakehouse.md`](healthcare-lakehouse.md) — the canonical model and the medallion
  layers
- [`data-mesh-and-data-products.md`](data-mesh-and-data-products.md) — how terminology and MPI are
  owned as products
- [`rag-and-graphrag-platform.md`](rag-and-graphrag-platform.md) — the AI platform reading this
  canonical data
- [`adr-template.md`](adr-template.md) — the canonical-versus-FHIR-native decision, written up in
  full

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
