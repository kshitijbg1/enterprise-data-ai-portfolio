# Data & Provenance Statement

**Nothing in this repository contains client data, proprietary code, or protected health
information. Everything runnable or illustrative is built on public standards and synthetic data.**

This repository is a portfolio of architecture, engineering practice, and written perspective. It is
not a copy of any system I have built for an employer or a client. This page states exactly what is
in here and where it came from, so a reader can judge it on the right terms.

---

## The three kinds of content in this repository

| Kind                                     | What it is                                                                          | Provenance                                                                                                                                                                          |
| ---------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Reference architectures and patterns** | Independent reference designs, written from scratch for this repository.            | My own work. Built on public standards and vendor-documented platform capabilities. No client architecture is reproduced.                                                           |
| **Frameworks, playbooks, and templates** | Assessment frameworks, maturity models, rubrics, and operating models.              | My own intellectual property, generalised from practice. Where a public framework informed them (NIST AI RMF, ISO/IEC 42001, DAMA-DMBOK, TOGAF, the FinOps Framework), it is cited. |
| **Outcome metrics**                      | Numbers such as "approval time cut from 12 weeks to 3" or "run-rate cost down 40%". | **Career outcomes.** These describe results delivered in professional roles. They are not reproducible from anything in this repository and are not presented as such.              |

Outcome metrics are always labelled. Where a figure appears, it is either drawn from my professional
record and marked as a career outcome, or it is arithmetic for illustration and marked as
illustrative. I do not blend the two.

## Synthetic data only

Any data, schema, record, or example that looks like healthcare data in this repository is
synthetic. Where sample data is used, it comes from:

- **[Synthea](https://synthetichealth.github.io/synthea/)** — open-source synthetic patient
  generator producing realistic but entirely fictional patient records.
- **Hand-authored synthetic records** — written for a specific example, following the structure of
  the relevant standard.

No record in this repository describes a real person. No de-identified client extract is used, in
any form, including aggregates.

## Public standards used

All healthcare domain content is built against published, publicly available standards:

| Standard                                                          | Publisher                                        | Used for                                                                                                        |
| ----------------------------------------------------------------- | ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| HL7 FHIR R4                                                       | HL7 International                                | Clinical and administrative data models, API patterns                                                           |
| HL7 v2.x                                                          | HL7 International                                | Legacy clinical messaging patterns                                                                              |
| Da Vinci implementation guides (PAS, CRD, DTR, and related)       | HL7 Da Vinci Project                             | Prior authorization and payer-provider exchange patterns                                                        |
| EDI X12 (837, 835, 834, 270/271, 278)                             | ASC X12                                          | Claims, remittance, enrollment, eligibility, prior authorization transactions                                   |
| ICD-10-CM/PCS, CPT, HCPCS, SNOMED CT, LOINC, RxNorm               | CMS, AMA, SNOMED International, Regenstrief, NLM | Terminology and code system patterns                                                                            |
| CMS rules and program requirements                                | Centers for Medicare & Medicaid Services         | Interoperability and Prior Authorization requirements, Stars program structure, risk adjustment model structure |
| HEDIS measure structure                                           | NCQA                                             | Quality measure computation patterns                                                                            |
| NIST AI RMF, ISO/IEC 42001, HTI-1 (Predictive DSI / FAVES), HIPAA | NIST, ISO/IEC, ONC/ASTP, HHS                     | Responsible AI control design and regulatory mapping                                                            |

Where a standard requires a licence for its full content (for example CPT, or NCQA's certified HEDIS
measure logic), this repository describes the pattern and references the standard. It does not
reproduce licensed content.

## What is deliberately not here

- No client or employer names, anywhere. Organisations are described by type and scale ("a 3M-member
  healthcare payer", "an academic medical center").
- No proprietary source code, configuration, or infrastructure definitions from any engagement.
- No architecture diagram that depicts a specific client estate.
- No PHI, no de-identified PHI, no PII.
- No internal documents, contracts, statements of work, or commercial terms.
- No vendor-confidential material shared under NDA.

## On the vendor and tooling content

[`07-StandardsAndTooling/`](../07-StandardsAndTooling/) discusses commercial platforms and their
compliance posture. That content is compiled from publicly available vendor documentation and
published compliance programmes. It is architectural guidance, not legal advice, and compliance
programmes change — verify current Business Associate Agreement scope and HIPAA-eligible service
lists with the vendor before relying on any of it for a real design decision.

## Independence

This repository reflects my own perspectives and independent work. It does not represent the views,
positions, or intellectual property of any current or former employer or client.

If you believe any content here crosses a line, please reach out via
[LinkedIn](https://www.linkedin.com/in/kshitijgajjar/) and I will address it.

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. My own perspectives and independent work, not those of any employer or client._
