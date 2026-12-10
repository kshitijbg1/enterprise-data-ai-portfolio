# Frameworks Turn One-Off Judgement Into Repeatable Advisory Work

**A senior architect's judgement does not scale. A framework does. These are the instruments built
so good decisions could be made the same way twice — by someone else, without the author in the
room.**

All seven were written from scratch and then had to survive other people's hands. They were used on
14+ modernizations and behind the pre-sales work that grew the portfolio, each one revised after it
failed somewhere real, and taught to the four leads who now run assessments and design reviews
unaided. The test applied to an instrument is simple: can a lead who was not personally trained on it
reach the same conclusion from it.

Early in the consulting work every engagement started from a blank page. A new assessment meant a
new question list, a new scoring approach, a new report structure. The work was good and it was
unrepeatable. Two architects assessing similar estates reached different conclusions through
different reasoning, and neither result was comparable to the other. That is tolerable for one
engagement and fatal for a portfolio.

So the judgement was written down as instruments. Rubrics with observable criteria instead of
adjectives. Question sets with the actual questions. Reconciliation strategies with tolerance
thresholds. Scoring rules two assessors can apply and land in the same place. A new workstream now
starts from an approved reference design and a tested playbook, and assessments became comparable
across clients and across time.

The result, in practice: the portfolio grew from **$14M to $25M+ (79% in 12 months)**, which is hard
when every pursuit is bespoke. Solution design and development cycle time fell **40%** across **14+
modernizations**. Data quality rose from **68% to 91%** across **12 domains** at a **98% regulatory
audit pass rate**, and new-client onboarding went from **10 weeks to 2**. The **40-person** org
these models describe runs at **90% retention**, **96% on-time delivery**, **38% margin**.

> **Provenance.** These are career outcomes and career-developed frameworks, applied across payer,
> provider and life sciences estates. No client systems, reports, assessments, or data are
> reproduced in this folder. See [`../docs/data-provenance.md`](../docs/data-provenance.md).

## They chain, and the order matters

```mermaid
flowchart LR
  A["Assessment<br/>4-6 weeks, real state"] --> M["Maturity model<br/>11 dimensions"]
  M --> B["Business case<br/>ROI + sensitivity"]
  B --> P1["Modernization playbook<br/>waves, reconciliation"]
  B --> P2["AI adoption playbook<br/>screen, sequence"]
  P1 --> G["Governance operating model<br/>enforced in platform"]
  P2 --> G
  G --> O["Operating model<br/>and org design"]
  O -.->|re-baseline each year| A
```

The assessment finds the real state. The maturity model locates the gap. The business case funds the
decision. The playbooks execute. The governance and operating models sustain it. Used in that order
they reinforce each other; used alone each one still stands. If you do not know your current state,
start with the assessment framework. If you know it and need to decide where to invest, start with
the maturity model. If the decision is made, go to the playbook.

Two caveats matter more than the instruments, both learned by getting them wrong. **Adapt the
thresholds, keep the structure** — the criteria, tolerance levels and SLA tiers reflect healthcare
payer and provider estates at a particular scale, so re-set the numbers against your own context.
And **nothing here substitutes for a measured baseline**: a modernization has twice been signed off
against a documented estate, and both times the running estate disagreed with the documentation.

## The honest sections are the useful ones

Each document says where the approach failed and why. Governance run as policy first failed; what
worked was enforcing it in the platform. These modernizations have failed at reconciliation, never
at migration. The AI pilots that were lost stalled for want of a production owner and an integration
budget, not for want of a model. A framework that only describes the happy path will not survive its
first real engagement.

## What is in this folder

- [Data and AI maturity model](../08-FrameworksAndPlaybooks/data-ai-maturity-model.md) — score an
  estate on 11 dimensions against observable criteria, weighted against the business goal.
- [Assessment framework](../08-FrameworksAndPlaybooks/assessment-framework.md) — the 4-6 week
  assessment that finds the gap between the documented estate and the running one.
- [Modernization playbook](../08-FrameworksAndPlaybooks/modernization-playbook.md) — wave planning,
  pattern choice per workload, and reconciliation treated as the thing that decides the outcome.
- [Data governance operating model](../08-FrameworksAndPlaybooks/data-governance-operating-model.md)
  — a Data Governance Office whose controls are enforced in the platform, not circulated as policy.
- [AI adoption playbook](../08-FrameworksAndPlaybooks/ai-adoption-playbook.md) — screening and
  sequencing a portfolio on value, feasibility, risk and regulatory readiness.
- [Operating model and org design](../08-FrameworksAndPlaybooks/operating-model-and-org-design.md) —
  team topology, architecture governance, career ladder, capacity, intake, delivery cadence.
- [Business case and ROI](../08-FrameworksAndPlaybooks/business-case-and-roi.md) — a case that
  survives a CFO, a sensitivity test, and quarter six.
- [Folder README](../08-FrameworksAndPlaybooks/README.md) — the full index with inputs, outputs and
  realistic durations for each instrument.

---

_Part of [Healthcare Cloud, Data & AI](README.md). Built on synthetic data and public standards.
Independent perspectives and work, not those of any employer or client._
