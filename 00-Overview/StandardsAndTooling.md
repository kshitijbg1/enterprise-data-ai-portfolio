# No Tool Is HIPAA Compliant on Its Own

**The cloud provider signs a BAA and lists eligible services. The configuration, the access model
and the controls are yours. "Approved" is a statement about a use pattern, never about a product.**

I own the architecture standards, the pattern catalog and the tool approval path across Azure, AWS
and GCP. I wrote the catalog, I chair the board that applies it, and I have had to tell a programme
six weeks in that the service at the centre of its design was not eligible under the plan we had
actually bought. That is why the BAA and eligibility questions sit at the top of my checklist rather
than at the end of it.

This is the single most common error I see in an architecture review. A team arrives with a vendor
page that says "HIPAA compliant" and treats the question as settled. It is not. Under the shared
responsibility model the provider is accountable for the security _of_ the cloud and you are
accountable for security _in_ it — the private endpoints, the key management, the grant model, the
logging, the retention, the de-identification, and whether the service is on the eligible list for
the plan you actually bought. A BAA is a contract about handling PHI, not a certificate that your
deployment is safe.

```mermaid
flowchart TB
  subgraph P["Provider side of the BAA - security OF the cloud"]
    P1["Physical, host and hypervisor security"]
    P2["The eligible-services list for your plan"]
  end
  subgraph Y["Your side of the BAA - security IN the cloud"]
    Y1["Private endpoints and network isolation"]
    Y2["Key management, grant model, least privilege"]
    Y3["Logging, retention, de-identification"]
    Y4["The scoped use pattern that 'approved' actually means"]
  end
  P -.->|the line most reviews get wrong| Y
```

The second error is procedural. Architecture practices fail in two ways: they approve everything and
the estate sprawls, or they approve nothing and the business routes around them. I have run a board
at both ends. What fixed it was writing the catalog of patterns, frameworks and approved tools down,
so the board argues about fit instead of re-arguing first principles every time. Nobody should have
to rediscover whether a lakehouse or a warehouse fits this workload, whether the vendor will sign a
BAA, or which maturity model the roadmap is being measured against. That rediscovery is a tax, and
it compounds.

This folder is the reference I keep so it does not happen. It sits behind the designs in
[`../04-ReferenceArchitectures/`](../04-ReferenceArchitectures/) and the practice in
[`../05-AIPlatformEngineering/`](../05-AIPlatformEngineering/). Those folders show what I built;
this one shows what I built it against.

> **Provenance.** This is architectural guidance, not legal or compliance advice, and it is not a
> substitute for your own counsel, privacy office or security review. Everything here is independent
> reference material built from public standards and vendor documentation, with no client systems,
> proprietary code, or PHI. Vendor compliance claims are dated and sourced — verify them against
> current vendor documentation before relying on them. See
> [`../docs/data-provenance.md`](../docs/data-provenance.md).

## Three decisions, three owners

Pattern selection, framework adoption and tool approval get treated as one conversation. They are
not. A pattern is chosen per workstream by the solution architect and ratified in a two-hour review.
A framework is adopted per practice by the head of architecture with the CDO, takes a quarter to
adopt and a year to show up in behaviour. A tool approval is gated by a legal artifact you do not
control, needs security, privacy and procurement, and has to start earliest — which is why teams
always start it last.

Three rules I enforce. **Patterns are defaults, not mandates**; deviate, but write the ADR, and a
deviation that repeats becomes the new default. **Frameworks are borrowed, not implemented whole**;
nobody has ever finished DAMA-DMBOK, so take the knowledge areas you have a gap in and leave the
rest as vocabulary. **Tool approval is scoped to a use pattern**, so "approved" means "approved for
de-identified batch inference inside the private endpoint". The scope is the control.

## What is in this folder

- [Modern architecture patterns](../07-StandardsAndTooling/modern-architecture-patterns.md) — my
  pattern catalog: eighteen patterns with when to pick each, when it is the wrong call, and the
  operational cost it carries. Includes a routing decision tree.
- [HIPAA and HITECH tooling landscape](../07-StandardsAndTooling/hipaa-hitech-tooling-landscape.md)
  — what the rules actually govern, the review-board checklist I use, and a sourced landscape of
  clouds, data platforms, LLM services, governance, orchestration and vector stores with each
  vendor's BAA posture stated in accurate terms.
- [DataOps and MLOps frameworks](../07-StandardsAndTooling/dataops-mlops-frameworks.md) —
  DAMA-DMBOK2, DCAM, MLOps and LLMOps maturity models, NIST AI RMF, ISO/IEC 42001, HTI-1, OWASP LLM
  Top 10, TOGAF, C4, DORA, SPACE and FinOps, each marked adopt, borrow from, or skim.
- [Folder README](../07-StandardsAndTooling/README.md) — the decision ownership table and how to
  read the catalog.

The question that kills most tool approvals is whether customer data is used for model training. I
now ask it on day one, because I have asked it in week six.

---

_Part of [Healthcare Cloud, Data & AI](README.md). Built on synthetic data and public standards. My
own perspectives and independent work, not those of any employer or client._
