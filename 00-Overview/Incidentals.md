# How to Read This Repository

**Conventions, labelling rules, and the questions readers actually ask. Start here if you want to
know what the numbers mean, what you may reuse, and why there is no client code in here.**

A portfolio repository has a credibility problem by default. It mixes outcomes the author cannot
show you with artifacts the author can, and most do not tell you which is which. Every page here is
single-authored, so only one person can say which numbers came out of programs that were led and
which are illustrative — and they are labelled rather than left to guesswork. These are the
conventions the repository follows, so each page can be judged on the right terms;
[`../docs/data-provenance.md`](../docs/data-provenance.md) carries the full statement.

## How the repository is organised

```mermaid
flowchart LR
  O["00-Overview<br/>summary layer, one page per topic"]
  O --> G["01 Responsible AI<br/>07 Standards and tooling"]
  O --> A["02 GenAI use cases<br/>03 Projects"]
  O --> R["04 Reference architectures<br/>05 Platform engineering"]
  O --> E["06 AI FinOps<br/>08 Frameworks and playbooks"]
  O --> W["09 Thought leadership"]
  G & A & R & E & W --> X["10-exports<br/>generated from the Markdown, never edited"]
```

The numbering runs `00` to `10` and reads as a sequence, not a ranking. `00-Overview/` is the
summary layer: one short page per topic, each sitting above a deep folder. `01` through `09` are the
content folders, ordered roughly from governance through use cases, builds, architecture,
engineering, economics, standards, advisory instruments and written perspective. Each carries a
`README.md` landing page with the position, the headline outcome and an index into its other files.
Read the `00-Overview/` page for the argument and the folder README for the detail.

## Career outcomes versus reference implementations

Two kinds of content sit side by side, and they are labelled differently on purpose.

| Kind                         | What it is                                                                                                                                | How it is labelled                                                                                                                                  |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Career outcome**           | A result delivered in a professional role with a team, at a client organization. "Approval time 12 weeks to 3." "Run-rate cost down 40%." | Bold numbers in the body, always under a `> **Provenance.**` blockquote stating they are career outcomes and not reproducible from this repository. |
| **Reference implementation** | Architecture, framework, pattern or code written from scratch for this repository.                                                        | Stated as independent work on synthetic data and public standards. No outcome claim attached.                                                       |
| **Illustrative figure**      | A number used to make a model concrete — a cost model, a scoring weight, a tolerance threshold.                                           | Labelled illustrative at the point of use. Never presented as a measured result.                                                                    |

A career outcome is evidence about the author. A reference implementation is evidence about the
work. Please do not read either as the other.

## The rules this repository follows

- **Synthetic data only.** Everything runnable or illustrative is built on public standards and
  synthetic data — HL7 FHIR R4, the Da Vinci implementation guides, CMS rules, EDI/X12, and
  [Synthea](https://synthetichealth.github.io/synthea/) for patient data. No PHI, anywhere.
- **No client or employer is named.** Clients appear as anonymous descriptors: "a 3M-member
  healthcare payer", "a national health plan with a 2M+ member base", "an academic medical center".
  Employers are "the current role" or "a prior role". The work can be described without naming who
  paid for it, and naming them is not the author's to do.
- **No proprietary code and no client architecture.** Nothing here is a copy of a system built for
  someone else. The designs were written for this repository.
- **Nothing here is clinically validated.** No page in this repository is validated for clinical
  decision support, and nothing in it touches a real patient record.

## Documentation conventions

- **C4 for architecture.** Context and container levels almost always, component level only where
  the internals carry a reviewable decision, code level essentially never. Sequence diagrams where
  ordering is the control.
- **ADRs for decisions.** An architecture decision record is required for every costly-to-reverse
  decision, with the alternatives considered, the trade-off accepted, and a "revisit when"
  condition. Superseded decisions are marked superseded, not edited away.
- **Mermaid for diagrams.** Diagrams are Mermaid code blocks so they render natively on GitHub, stay
  diffable in review, and can be corrected in a pull request. A few images exist where a Mermaid
  diagram could not carry the layout.
- **Markdown is the source of truth.** Anything in `10-exports/` is generated from the Markdown, not
  maintained alongside it. If the two disagree, the Markdown is right.

## Licensing

Code and code samples are free to use under the [MIT License](../LICENSE). Written content — essays,
frameworks, playbooks, rubrics and diagrams — is © Kshitij Gajjar; reuse with attribution is
welcome.

## FAQ

**Are these real numbers?** Yes, and they are career outcomes from programs led with teams, not
results reproducible from this repository. They are stated as deltas and ranges because that is how
they were measured and reported. Every page citing one says so in a provenance blockquote.

**Can this be reused?** Yes. Code under MIT, written material with attribution. Adapt the thresholds,
keep the structure: the maturity criteria, tolerance levels and SLA tiers reflect healthcare estates
at a particular scale and should be re-set against your own context first.

**Why is there no runnable code for the client work?** It is not the author's to publish, and a
sanitised copy of a client system is worse than an honest reference design. What is here instead is
the architecture, the rationale and the trade-offs, plus independent builds on synthetic data.

**How current is the tooling guidance?** The patterns and frameworks age slowly. The vendor and
compliance landscape in
[`../07-StandardsAndTooling/hipaa-hitech-tooling-landscape.md`](../07-StandardsAndTooling/hipaa-hitech-tooling-landscape.md)
ages quickly, so every claim there is dated and sourced. Verify BAA scope and service eligibility
against current vendor documentation first. That page is architectural guidance, not legal advice.

---

_Part of [Healthcare Cloud, Data & AI](README.md). Built on synthetic data and public standards.
Independent perspectives and work, not those of any employer or client._
