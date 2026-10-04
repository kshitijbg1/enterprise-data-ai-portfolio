# Standards, Patterns and Tooling: What an Architecture Board Actually Decides

**Architecture practices fail in two ways. They approve everything, and the estate sprawls. Or they
approve nothing, and the business routes around them. The fix is a catalog: a written set of
patterns, frameworks and approved tools, so the board argues about fit instead of re-arguing first
principles every time.**

I own architecture standards, patterns and reference designs as a core stakeholder and approver. I
chair the design reviews and solution approvals for a multi-cloud data and AI estate across Azure,
AWS and GCP, run the proof-of-concept and emerging-technology evaluations that feed them, and own
the security controls and access management on the HIPAA side. I run that practice through a
40-person organisation in four teams across three geographies, with four leads reporting to me. I am
the person who says yes or no to a tool, and I wrote the catalog I say it from.

Most of what slows a review board down is not hard technical judgment. It is that nobody wrote down
the choices. Every new workstream rediscovers whether a lakehouse or a warehouse fits, whether the
vendor will sign a BAA, and which maturity model the roadmap is being measured against. I was paying
that tax one review at a time, so I wrote the choices down.

This folder is that catalog. It sits behind the designs in
[`../04-ReferenceArchitectures/`](../04-ReferenceArchitectures/) and the engineering practice in
[`../05-AIPlatformEngineering/`](../05-AIPlatformEngineering/). Those folders show what I built.
This one shows the reference I built it against, and the reference I approve against.

The result, in practice: solution design and development cycle time fell **40%**, AI approvals went
from **12 weeks to 3**, and **25+ generative AI use cases** reached production against a single
standard.

> **Provenance.** These are career outcomes. Everything in this folder is independent reference
> material built on public standards and vendor documentation, with no client systems, proprietary
> code, or PHI. Vendor compliance claims are dated and sourced; verify them against current vendor
> documentation before you rely on them.

## Three decisions, three owners

The most common mistake I see is treating pattern selection, framework adoption and tool approval as
one conversation. They are not. They have different time horizons, different evidence, and different
people who should be allowed to say no. I separated them into three tracks after watching a single
review agenda try to settle all three in one sitting and settle none of them.

| Decision                   | What it means                                                     | Who owns it                                                      | Horizon                             | Evidence it needs                                            |
| -------------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------- | ----------------------------------- | ------------------------------------------------------------ |
| **Patterns are chosen**    | Which architecture shape a specific solution takes                | Solution architect, ratified by the design review board          | Per workstream                      | Fit against workload profile, volume, latency, team capacity |
| **Frameworks are adopted** | Which standard the practice measures and documents itself against | Head of architecture, with the CDO or CIO                        | Per practice, revisited yearly      | Maturity gap, audit obligation, portfolio-wide consistency   |
| **Tools are approved**     | Which product may hold or process regulated data                  | Architecture review board plus security, privacy and procurement | Per product, re-reviewed on renewal | BAA scope, control evidence, data-handling terms, exit cost  |

In my own estate I sit in the second column on all three rows: I ratify the pattern, I own the
framework call with the CDO, and I chair the board that approves the tool. That concentration is
useful for consistency and dangerous for challenge, which is why the deviation route below is
written down and cheap to use.

A pattern can be chosen in a two-hour review. A framework takes a quarter to adopt and a year to
show up in behaviour. A tool approval in a HIPAA estate is gated by a legal artifact you do not
control, which is why it needs to start earliest and is the one teams always start last.

```mermaid
flowchart LR
    I["New workstream<br/>or capability request"] --> P["Pattern choice<br/>per workstream"]
    I --> F["Framework call<br/>per practice, yearly"]
    I --> T["Tool approval<br/>per product, on renewal"]

    P --> R["Design review<br/>I chair"]
    F --> R
    T --> B["BAA + security +<br/>privacy + procurement"]
    B --> R

    R --> Y["Approved as a default"]
    R --> D["Approved with an ADR<br/>recording the deviation"]
    R --> N["Refused, with the<br/>reason written down"]

    D -.->|"deviation repeats"| C["Catalog updated:<br/>the deviation is the new default"]

    style Y fill:#1b5e20,color:#ffffff
    style N fill:#7f1d1d,color:#ffffff
    style C fill:#1e3a5f,color:#ffffff
```

Three rules I enforce:

- **Patterns are defaults, not mandates.** A workstream may deviate. It must write an ADR saying
  why, and the ADR goes in the catalog. Deviations that repeat become the new default.
- **Frameworks are borrowed, not implemented whole.** Nobody has ever finished DAMA-DMBOK. You take
  the knowledge areas you have a gap in and leave the rest as vocabulary.
- **Tool approval is scoped to a use pattern, not to the product.** "Approved" means "approved for
  de-identified batch inference inside the private endpoint," not "approved." The scope is the
  control.

> 🖼 **Figure 1 — The two ways an architecture practice fails, and the fix.** _(image to generate)_
>
> - **Type:** illustration
> - **Shows:** the argument of this folder in one picture — that approving everything and approving
>   nothing fail in opposite directions, and a written catalog is what moves the conversation from
>   first principles to fit.
> - **Contains:** Three panels side by side, equal width, each with a heading and a simple schematic
>   beneath it. Panel 1, "Approve everything", muted red tint: a central review-board icon with a
>   rubber-stamp glyph, and a scattered spray of fifteen small unlike platform tiles radiating out
>   in different shapes and colours, with a caption "the estate sprawls — eight overlapping tools,
>   four catalogs, no exit plan". Panel 2, "Approve nothing", muted red tint: the same review-board
>   icon with a closed-gate glyph, and arrows curving _around_ the gate to a cluster of shadow tiles
>   labelled "unapproved SaaS", "personal cloud account", "spreadsheet", with a caption "the
>   business routes around you". Panel 3, "Write the catalog down", green tint: a bound-document
>   icon labelled "patterns · frameworks · approved tools", feeding a review-board icon, which feeds
>   a tidy grid of uniform tiles with a caption "the board argues about fit, not first principles",
>   plus a small side note "deviations get an ADR and feed back into the catalog". Thin divider
>   lines between panels.
> - **Style:** clean conceptual illustration, flat vector, muted blue and grey tones with restrained
>   red on the first two panels and green on the third, no photorealism, no people, legible at
>   1600px wide, light background, no vendor logos.
> - **File:** `images/architecture-practice-failure-modes.png`
> - **Size:** 1600×900

When an image is ready, the spec block above is replaced with:
`<p align="center"><img src="images/architecture-practice-failure-modes.png" alt="The two ways an architecture practice fails, and the fix" width="900"></p>`

## What is in this folder

| File                                                                     | What it covers                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`modern-architecture-patterns.md`](modern-architecture-patterns.md)     | The pattern catalog. Eighteen patterns I actually choose between, each with when to pick it, when it is the wrong call, and the operational cost it carries. Carries my adoption verdict on each — run in production, evaluated and refused, or adopted and regretted — plus the decision table and routing decision tree my board uses.                                                                                                                                 |
| [`hipaa-hitech-tooling-landscape.md`](hipaa-hitech-tooling-landscape.md) | The compliance-constrained tooling reference. What HIPAA and HITECH actually govern, the checklist my review board applies before any AI or automation tool is approved, and a sourced landscape of clouds, data platforms, LLM services, ModelOps, governance, orchestration, streaming, IDP, RPA, agentic developer tooling, AI observability and vector stores, with each vendor's BAA posture stated in accurate terms and each claim marked verified or unverified. |
| [`dataops-mlops-frameworks.md`](dataops-mlops-frameworks.md)             | The frameworks reference. DAMA-DMBOK2, DCAM, DataOps, MLOps and LLMOps maturity models, CRISP-DM, CD4ML, ML Test Score, NIST AI RMF, ISO/IEC 42001, HTI-1, OWASP LLM Top 10, TOGAF, C4, DORA, SPACE, FinOps and the security assurance set — each with what it covers, what it does not, how I used or adapted it, and my call on whether to adopt it, borrow from it, or skim it.                                                                                       |

## How to read it

If you are picking an architecture for a new platform, start with the decision tree in
[`modern-architecture-patterns.md`](modern-architecture-patterns.md).

If you are trying to get an AI tool through a review board in a covered entity or business associate
environment, start with the evaluation checklist in
[`hipaa-hitech-tooling-landscape.md`](hipaa-hitech-tooling-landscape.md). It is the checklist I
apply, and the question that kills most approvals is whether customer data is used for model
training. I learned to ask it on day one because I have watched a team find out in week six.

If you are standing up or maturing a practice, start with the adopt / borrow / skim table at the end
of [`dataops-mlops-frameworks.md`](dataops-mlops-frameworks.md). That table is my own call on each
framework, not a survey. Three frameworks adopted properly beat twelve referenced in a slide, and I
have been on both sides of that.

The implemented version of the governance frameworks lives in
[`../01-ResponsibleAI/`](../01-ResponsibleAI/). The cost frameworks are applied in
[`../06-AIFinOps/`](../06-AIFinOps/).

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. My own perspectives and independent work, not those of any employer or client._
