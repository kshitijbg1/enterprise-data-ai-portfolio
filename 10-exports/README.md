# Exports

**Share-ready versions of the material in this repository, for people who will not browse a Git
repository.**

Most of the people I need to convince read a PDF in a meeting, not Markdown on GitHub. So I keep the
exported forms of folders `01` through `09` here — the same material I wrote, packaged for a
different reading context, and generated rather than maintained twice.

```mermaid
flowchart LR
  M["Markdown in 01-09<br/>the source of truth"] --> B["Built on demand<br/>no binaries committed"]
  B --> P["Dated pack<br/>provenance statement attached"]
  P --> R["Forwarded and read<br/>without the repository"]
```

## What goes here

| Export | Source | Audience |
|---|---|---|
| Responsible AI governance framework pack | [`../01-ResponsibleAI/`](../01-ResponsibleAI/) | Risk, compliance, and clinical governance leaders |
| Reference architecture set | [`../04-ReferenceArchitectures/`](../04-ReferenceArchitectures/) | Architecture review boards, technical due diligence |
| Assessment and maturity instruments | [`../08-FrameworksAndPlaybooks/`](../08-FrameworksAndPlaybooks/) | CIO/CDO advisory conversations |
| HIPAA/HITECH tooling evaluation checklist | [`../07-StandardsAndTooling/`](../07-StandardsAndTooling/) | Security review and vendor approval |
| Collected essays | [`../09-ThoughtLeadership/`](../09-ThoughtLeadership/) | General and conference audiences |

## Four rules I enforce on every export

- **Markdown is the source of truth.** Exports are generated from it, never edited directly. If an
  export and its source disagree, the source wins and the export is stale.
- **Date every export.** I have had an undated framework pack of mine quoted back to me two years
  later as current.
- **Carry the provenance statement.** Every export includes the
  [data and provenance statement](../docs/data-provenance.md). The distinction between a career
  outcome and a reference implementation has to survive the export, because the export is what gets
  forwarded.
- **No client-identifying content, including in file names and document metadata.** Export tooling
  copies author, title, and comment fields — strip them.

## Status

I keep this folder intentionally empty of binaries. Building artifacts on demand rather than
committing them keeps the repository text-only and every version reviewable in a diff.

---

*Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public standards.
My own perspectives and independent work, not those of any employer or client.*
