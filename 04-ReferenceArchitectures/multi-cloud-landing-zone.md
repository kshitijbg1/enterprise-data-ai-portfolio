# The Multi-Cloud Landing Zone: Consistency Where It Pays, Native Everywhere Else

**Multi-cloud is almost never a strategy. It is a consequence — of client estates, acquisitions, and
a vendor decision made three years before you arrived. The job is not to make three clouds look like
one. It is to make the same architecture reviewable, repeatable and auditable on all three.**

**Challenge** — Multi-cloud is rarely chosen; it arrives through acquisitions, client estates and vendor decisions, leaving the same architecture to be governed across three clouds.

**Industry problem** — Cloud-agnostic abstraction layers collapse to the lowest common denominator of three platforms and become bespoke frameworks nobody outside the team can maintain.

**Approach** — Rather than a cloud-agnostic abstraction layer, use one common reference architecture with cloud-native implementations — the same zones, control objectives, IaC and audit evidence on each cloud.

**Standard pattern** — Landing zone / cloud foundation: a common zone structure and control objectives per cloud, with least-privilege and zero-standing-access identity, infrastructure-as-code and policy-as-code.

**Outcome** — A payer data modernization delivered on GCP alongside Azure and AWS, with reference architectures cutting solution design and development cycle time 40% (career outcome).

The strategic case for multi-cloud gets made in a boardroom perhaps twice, and neither time does it
survive contact with the cost model. What actually turns up is this: the payer standardized on
Azure, then acquired a company running on AWS; a provider's research group bought BigQuery because a
genomics vendor required it; a new client arrived with a GCP estate and a signed contract that says
the data stays there. Nobody chose multi-cloud. It happened.

So the honest architecture is not a cloud-agnostic abstraction layer. Those fail — you end up with
the lowest common denominator of three platforms and a bespoke framework nobody outside your team
can maintain. The approach that works is a **common reference architecture with cloud-native
implementations**: the same zones, the same control objectives, the same IaC and CI/CD practice, the
same evidence for an auditor, implemented with each cloud's own primitives.

> **Pattern — landing zone / cloud foundation:** One reference architecture and one set of control
> objectives are standardised across clouds; each cloud's network, identity, keys and connectivity
> are expressed in its own native primitives.

The result, in practice: a payer data modernization delivered on **GCP** alongside **Azure** and
**AWS** estates, kept consistent by one reference architecture and a shared set of integration
patterns. Reference architectures and modernization accelerators cut solution design and development
cycle time **40%**, which is most of how a portfolio grew from **$14M to $25M+** in 12 months.

> **Provenance.** These are career outcomes. Everything runnable in this repository is an
> independent reference implementation on synthetic data and public standards, with no client
> systems, proprietary code, or PHI.

Multi-cloud was not a choice here; it was inherited, three times over, and then made governable.
Ownership covers the architecture standards and the reference design for a program running across
Azure, AWS and GCP, including the payer data modernization that landed on GCP while the Azure and
AWS estates carried on. The common zone structure and the control objectives below were designed
here; the much shorter list of things not to abstract was decided deliberately and against pressure.
The design review that holds every new zone against it is chaired from this role, and platform
engineering reports in through one of four leads.

<!--
> 🖼 **Figure 1 — One architecture, three clouds.** _(image to generate)_
>
> - **Type:** diagram
> - **Shows:** the central claim of this document — the same zone structure and the same control
>   objectives on all three clouds, implemented with each cloud's own primitives, under one shared
>   governance and review plane.
> - **Contains:** three equal columns headed _Azure_, _AWS_, _GCP_, each holding the same five boxes
>   in the same order and at the same height so equivalents line up across columns, with
>   cloud-native labels inside: **Tenancy** (management groups → subscriptions / Organizations → OUs
>   → accounts / org → folders → projects); **Network** (hub-and-spoke VNets / Transit Gateway +
>   VPCs / Shared VPC); **Private connectivity** (Private Endpoints + Private DNS / PrivateLink /
>   Private Service Connect); **Identity** (managed identities / IAM roles + OIDC / Workload
>   Identity Federation); **Keys and secrets** (Key Vault / KMS + Secrets Manager / Cloud KMS +
>   Secret Manager). One horizontal band spanning all three columns at the top: _Shared and
>   standardized — naming and tagging, Terraform practice, pipeline shape with policy gate, log
>   schema, design review, ADR format_. One spanning band at the bottom: _Central log and SIEM sink
>   → one audit answer_. Two short double-headed arrows between adjacent columns: _workload identity
>   federation — no keys exchanged_. Then a third band, visually distinct from the other two and
>   drawn across the middle of the three columns so it reads as a deliberate exclusion rather than a
>   gap, labelled _Never abstracted — expressed natively in each cloud: network implementation, IAM
>   model, managed service choice, key management, private connectivity mechanism_, with a short
>   line beneath it: _standardize the review, not the primitives_.
> - **Style:** clean enterprise architecture poster, flat vector, three muted column tints (blue,
>   grey, teal) with the two spanning bands in a single accent colour, strict grid alignment so
>   equivalent boxes sit at the same height, legible at 1600px wide, light background, no vendor
>   logos.
> - **File:** `images/landing-zone-three-clouds.png`
> - **Size:** 1600×900
-->

---

## C4 Level 1 — the landing zone in context

```mermaid
graph TB
    subgraph Actors
        PLAT["Platform engineering<br/>owns the zone"]
        DOMAIN["Domain teams<br/>deploy into it"]
        SEC["Security and compliance<br/>consumes the evidence"]
        AUD["Auditor<br/>HIPAA, SOC 2, client audit"]
    end

    LZ["Multi-cloud landing zone<br/>identity, network, encryption,<br/>logging, policy, IaC, delivery"]

    subgraph Clouds
        AZ["Azure<br/>management groups,<br/>subscriptions, VNets"]
        AWS["AWS<br/>Organizations, accounts, VPCs"]
        GCP["GCP<br/>org, folders, projects, VPCs"]
    end

    subgraph Shared["Shared services"]
        IDP["Enterprise identity provider<br/>SSO, groups, MFA"]
        GH["GitHub<br/>source of truth + Actions"]
        OBS["Central log and SIEM sink"]
        DNS["DNS and certificate authority"]
    end

    ONPREM["On-premises and client estates<br/>legacy warehouses, EHR, SFTP"]

    PLAT --> LZ
    DOMAIN --> LZ
    LZ --> AZ
    LZ --> AWS
    LZ --> GCP
    IDP --> LZ
    GH --> LZ
    LZ --> OBS
    DNS --> LZ
    ONPREM <-->|"private circuits + VPN"| LZ
    OBS --> SEC
    SEC --> AUD
```

---

## The eight control domains

These eight questions were written down after the third landing zone review went differently from
the first two for no good reason. Every zone designed now answers the same eight. The answers differ
per cloud; the questions never do, and that is the whole trick — it is what makes a design review on
GCP take the same hour as one on Azure, with the same reviewers.

| #   | Domain                    | Control objective                                                     | Azure                                              | AWS                                                      | GCP                                             |
| --- | ------------------------- | --------------------------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------------- | ----------------------------------------------- |
| 1   | **Tenancy and topology**  | Blast radius bounded; cost attributable; environments isolated        | Management groups → subscriptions                  | Organizations → OUs → accounts                           | Organization → folders → projects               |
| 2   | **Network segmentation**  | No flat networks; workload tiers separated; egress controlled         | Hub-and-spoke VNets, NSGs, Azure Firewall          | Transit Gateway, VPCs, security groups, Network Firewall | Shared VPC, firewall rules, Cloud NAT           |
| 3   | **Private connectivity**  | No PHI over the public internet, ever                                 | Private Endpoints + Private DNS zones              | VPC Endpoints / PrivateLink                              | Private Service Connect + Private Google Access |
| 4   | **Identity**              | No long-lived secrets for workloads                                   | Managed identities, Entra ID groups                | IAM roles, IRSA, OIDC federation                         | Workload Identity Federation, service accounts  |
| 5   | **Secrets**               | Centrally stored, rotated, access audited                             | Key Vault                                          | Secrets Manager / Parameter Store                        | Secret Manager                                  |
| 6   | **Encryption and keys**   | At rest and in transit; customer-managed keys where contracts require | Key Vault CMK, double encryption                   | KMS CMK, S3 bucket keys                                  | Cloud KMS CMEK                                  |
| 7   | **Logging and audit**     | Immutable, centralized, retained to policy                            | Activity log + Diagnostic settings → Log Analytics | CloudTrail + Config → S3 + Security Hub                  | Cloud Audit Logs → log sink + BigQuery          |
| 8   | **Policy and guardrails** | Non-compliant resources blocked at deploy, not found in review        | Azure Policy, deny assignments                     | SCPs, Config rules                                       | Organization Policy, constraints                |

---

## C4 Level 2 — container view of one cloud's zone

The topology is the same shape on each cloud. This is the Azure naming; swap in accounts or projects
and the diagram holds.

```mermaid
graph TB
    subgraph MGMT["Management and governance zone"]
        POLICY["Policy engine<br/>deny non-compliant resources<br/>at deployment time"]
        LOGS["Central log workspace<br/>immutable, retention to policy"]
        COST["Cost management<br/>tags, budgets, showback"]
        BACKUP["Backup and recovery vault"]
    end

    subgraph IDENT["Identity zone"]
        IDP["Enterprise IdP<br/>SSO + MFA + conditional access"]
        GRP["Group model<br/>role, environment, domain"]
        WIF["Workload identity federation<br/>GitHub OIDC - no stored cloud keys"]
        MI["Managed identities<br/>per workload, least privilege"]
    end

    subgraph CONN["Connectivity hub"]
        FW["Egress firewall<br/>FQDN allowlist, TLS inspection"]
        DNSZ["Private DNS zones<br/>resolve PaaS to private IPs"]
        ER["Private circuit to on-prem<br/>ExpressRoute / Direct Connect / Interconnect"]
        BAST["Bastion / session manager<br/>no public SSH or RDP"]
    end

    subgraph PLATZ["Platform zone"]
        DATA["Data platform<br/>lakehouse workspaces, storage"]
        K8S["Kubernetes<br/>AI and application workloads"]
        VAULT["Secrets store<br/>per environment"]
        KEYS["Key management<br/>CMK per data classification"]
        REG["Container and artifact registry"]
    end

    subgraph LAND["Landing zones - per domain, per environment"]
        DEV["Dev"]
        TEST["Test"]
        PROD["Prod<br/>PHI-bearing"]
    end

    IDP --> GRP --> MI
    WIF --> PLATZ
    POLICY -.->|"governs"| PLATZ
    POLICY -.->|"governs"| LAND
    PLATZ --> LOGS
    LAND --> LOGS
    DNSZ --> PLATZ
    FW --> PLATZ
    ER --> CONN
    KEYS --> DATA
    VAULT --> K8S
    DATA --> LAND
```

---

## Private connectivity: the control that actually matters

If one thing has to be right in a HIPAA-regulated landing zone, it is this, and it is the control
worth holding a release for. Every managed data service must be reachable only over a private
endpoint, with its public endpoint disabled and DNS resolving the service name to a private address
inside the network. No PHI crosses the public internet, and no engineer can accidentally make it do
so, because the public path is removed rather than governed by a policy against using it.

```mermaid
sequenceDiagram
    participant W as Workload<br/>in private subnet
    participant D as Private DNS zone
    participant PE as Private endpoint
    participant S as Managed storage<br/>public access disabled
    participant L as Audit log

    W->>D: resolve storage account name
    D-->>W: private IP (10.x.x.x)
    W->>PE: TLS to private IP, managed identity token
    PE->>S: authorize via IAM, no key, no secret
    S->>L: record identity, object, action, time
    S-->>W: data over private path only
    Note over W,S: Public endpoint returns nothing.<br/>A misconfigured client fails closed.
```

Two details decide whether this works in practice.

**Private DNS is the hard part, not the endpoint.** Creating a private endpoint is one Terraform
resource. Making name resolution work consistently across hub-and-spoke networks, on-premises
resolvers, and a dozen spoke subscriptions is where the time goes. Private DNS zones are centralized
in the connectivity hub and every spoke links to them, with zone creation automated — because the
failure mode of a hand-managed zone is a workload that silently resolves to a public IP.

**Egress needs the same discipline as ingress.** Teams lock down inbound and leave outbound wide
open — a mistake made here too, on an early zone. A workload that can reach any internet host can
exfiltrate data and can pull an unvetted package into a PHI-bearing environment. Egress now routes
through a firewall with an FQDN allowlist. It is genuinely annoying for developers the first month —
every new package registry needs a request, and that complaint landed directly for several weeks —
and it is the control that most often turns an incident into a non-event.

---

## Identity: no long-lived credentials anywhere

The rule is simple to state and takes real work to hold: **no workload holds a credential a
human could copy.** It is non-negotiable rather than a target, because a credential policy with
exceptions is a credential inventory.

> **Pattern — zero-standing-access identity:** Workloads authenticate through workload identity
> federation and short-lived tokens, including across clouds, so there is no durable credential to
> rotate, leak or own.

| Flow                           | How it authenticates                                             | What is never stored                           |
| ------------------------------ | ---------------------------------------------------------------- | ---------------------------------------------- |
| CI/CD pipeline → cloud         | GitHub Actions OIDC token exchanged for a short-lived cloud role | No cloud access keys in GitHub secrets         |
| Workload → data platform       | Managed identity / service account, token issued at runtime      | No connection string with an embedded key      |
| Data platform → storage        | Managed identity with scoped role on the container               | No storage account key, no SAS token in config |
| Kubernetes pod → cloud service | Workload identity federation bound to the service account        | No mounted key file                            |
| Human → environment            | SSO with MFA, just-in-time elevation, time-boxed                 | No standing production admin                   |
| Cross-cloud service → service  | Workload identity federation between providers                   | No key pair exchanged between clouds           |

Cross-cloud federation is worth calling out because it is where multi-cloud estates usually cheat —
a thing found in review twice here. A job on Azure that needs to read an S3 bucket is the moment
someone creates an AWS access key and pastes it into Key Vault. It works, and now there is a
long-lived credential with no rotation story and no clear owner. That is refused: federation between
the two clouds takes a day longer to set up and removes the credential entirely.

This is the path required instead. Nothing durable is stored anywhere in it:

```mermaid
sequenceDiagram
    participant J as Job on cloud A<br/>managed identity
    participant A as Cloud A token service
    participant T as Cloud B trust policy<br/>federated identity
    participant S as Cloud B storage
    participant L as Audit log

    J->>A: request identity token<br/>for this workload
    A-->>J: short-lived signed token<br/>(issuer, subject, audience)
    J->>T: exchange token for a role
    T->>T: verify issuer and subject<br/>against the trust policy
    T-->>J: temporary scoped credential<br/>minutes, not months
    J->>S: read object with temporary credential
    S->>L: record identity, object, action, time
    S-->>J: data
    Note over J,S: No key is created, stored,<br/>rotated or owned.<br/>Nothing to leak and<br/>nothing to forget.
```

**Just-in-time elevation is what made standing admin removable, and it had to be built before the
access could be taken away.** The first attempt was the other order — remove standing production
roles, then sort out elevation — and the team quietly kept a break-glass role for six weeks because
elevation took a ticket and an hour. Production access cannot be taken from engineers without giving
them a fast self-service way to get it when a pipeline is down at 2am. The control is the approval
path and the time box, not the friction.

---

## Infrastructure as code: Terraform as the standard, Bicep where it earns it

Terraform is the standard. It is the only tool that covers all three clouds with one language,
one state model and one review process, which means a design review on an AWS module reads the same
as one on GCP. Bicep is permitted for Azure-only workloads where it is genuinely better: same-day
support for new Azure resource types, cleaner deployment stacks, and teams already deep in the Azure
tooling.

That exception was allowed after an attempt to forbid it failed. Teams ship Bicep anyway when the
Terraform provider lags a service they need by three months, and a standard people route around is
worse than one with a named exception. So the standard changed: the exception is legal, and the
choice must be recorded in an ADR rather than made per sprint.

| Layer                                                     | Tool                                                            | Lifecycle                                          | Who owns it                                    |
| --------------------------------------------------------- | --------------------------------------------------------------- | -------------------------------------------------- | ---------------------------------------------- |
| Org, tenancy, policy, guardrails                          | Terraform                                                       | Changes rarely, reviewed by the architecture board | Platform engineering                           |
| Connectivity hub, private DNS, firewall                   | Terraform                                                       | Changes rarely, change-controlled                  | Platform engineering                           |
| Landing zone vending                                      | Terraform modules                                               | Per new domain or environment                      | Platform engineering, self-service for domains |
| Platform services (data platform, Kubernetes, registries) | Terraform, or Bicep for Azure-only                              | Per release                                        | Platform engineering                           |
| Workload resources inside a landing zone                  | Terraform or Bicep, domain's choice from an approved module set | Per sprint                                         | Domain team                                    |
| Data platform objects (catalogs, grants, warehouses)      | Terraform provider                                              | Per release                                        | Platform + domain                              |

### Module strategy, and what is deliberately not abstracted

Modules are versioned, published to a private registry and consumed by tag. The design
intent is that a module encodes the compliant default — private endpoints on, public access off, CMK
attached, diagnostic settings wired, required tags enforced — so a team that uses the module is
compliant without reading the policy. That was the shift that made the standard adopted rather than
obeyed: teams stopped being asked to read controls and started getting the controls as the default
path.

```mermaid
flowchart LR
    subgraph Shared["Shared across clouds - genuinely portable"]
        TAG["Tagging and naming standard"]
        PIPE["Pipeline structure<br/>plan, policy check, approve, apply"]
        SEC["Secret handling convention"]
        LOGSTD["Log schema and retention policy"]
        REVIEW["Design review and approval path"]
        ADR["ADR format and decision log"]
    end
    subgraph Native["Cloud-native - never abstracted"]
        NET["Network implementation"]
        IAM["IAM model"]
        PAAS["Managed service choice"]
        KMS["Key management"]
        PEP["Private connectivity mechanism"]
    end
    Shared --> R["One reviewable architecture"]
    Native --> R
```

**What is deliberately not abstracted, and why.** This is the decision in this architecture that
took the most organisational effort, because "make it cloud-agnostic" sounds like good architecture
and arguing against it sounds like defeatism. The refusals are written down as a standard so that
the answer in review is a reference, not an opinion on the day.

_Network and IAM._ A wrapper module that tries to express "a network" across Azure NSGs, AWS
security groups and GCP firewall rules produces something that is worse than all three and that only
its author understands. Worse, it hides the thing a security reviewer needs to read. Each cloud's
network and IAM model gets expressed natively.

_Managed service selection._ Teams ask for a "cloud-agnostic data warehouse module" and the answer
is no. Choosing between Synapse, Redshift and BigQuery is an architecture decision with real
consequences, and it belongs in an ADR, not hidden behind a variable. Abstract it and none of them
get used well.

_Key management._ Key hierarchies, rotation and HSM backing differ enough between clouds that a
common abstraction would either be trivially thin or quietly wrong. This is a control an auditor
reads line by line; it must be legible in the native idiom.

_Kubernetes workload specs._ Kubernetes is already the portability layer. Putting a second
abstraction above it is the one place where multi-cloud teams reliably build something they later
have to delete.

What _is_ standardized is everything around the implementation: naming, tagging, the pipeline
shape, how secrets are referenced, the log schema, the review gate and the ADR format. That is the
whole list, and it is deliberately short. All of it is consistency that can be enforced without
fighting the platform, which is why it has survived three clouds and a change of team.

---

## Delivery: GitHub Actions and the policy gate

```mermaid
flowchart TD
    PR["Pull request<br/>on infrastructure code"] --> FMT["Format and lint"]
    FMT --> VAL["Validate + terraform plan<br/>against target environment"]
    VAL --> POL["Policy as code<br/>Checkov / tfsec / OPA<br/>CIS and HIPAA control set"]
    POL --> COST["Cost estimate on the diff<br/>posted to the PR"]
    COST --> SEC["Secret scan + dependency scan"]
    SEC --> REV{"Human review<br/>CODEOWNERS by zone"}
    REV -->|"approved"| MERGE["Merge to main"]
    MERGE --> DEPLOY_D["Apply to dev<br/>OIDC, no stored keys"]
    DEPLOY_D --> SMOKE["Smoke test<br/>private endpoint reachable,<br/>public path refused"]
    SMOKE --> DEPLOY_T["Apply to test"]
    DEPLOY_T --> GATE{"Change approval<br/>for PHI environments"}
    GATE -->|"approved"| DEPLOY_P["Apply to prod"]
    DEPLOY_P --> DRIFT["Scheduled drift detection<br/>plan on a timer, alert on diff"]
    POL -->|"control violation"| FAIL["Fail the build<br/>link the specific control"]
```

The policy gate is the part that changed behaviour, and putting it in CI rather than in a review
checklist was the most useful change to this pipeline. Before it, compliance was a quarterly
review that found forty findings and filed tickets nobody prioritized. After it, a public storage
account cannot be merged, and the engineer learns that in ninety seconds with a link to the control
it violated. A checklist is advice; a failing build is a decision. The ratio to track is the share
of findings caught pre-merge versus found in review — if it is not well above 90%, the gate is not
covering the controls that matter, and that is a platform problem, not a team one.

The smoke test that asserts the **public path is refused** is worth more than it looks, and it was
added after finding exactly that problem by hand. Plenty of deployments create a private endpoint
correctly and also leave public access enabled; the positive test passes and the control is not
there. Testing that the negative case fails is how it gets caught.

Drift detection on a timer catches the console change made during an incident and never backported.
Those are the changes that break the next deployment, usually on a Friday.

<!--
> 🖼 **Figure 2 — Compliance as a quarterly review versus compliance at the gate.** _(image to
> generate)_
>
> - **Type:** diagram
> - **Shows:** why moving the control from a review checklist into the build changed behaviour — the
>   same control, two very different feedback loops.
> - **Contains:** two horizontal swimlanes stacked vertically, each running left to right on the
>   same timeline. **Top lane, "Policy as a review":** engineer commits → merged → deployed → weeks
>   of elapsed time shown as a long gap → quarterly compliance review → a stack of forty finding
>   tickets → a backlog box labelled _not prioritized_ → a dashed arrow curving all the way back to
>   the engineer, labelled _feedback after ~1 quarter_. **Bottom lane, "Policy at the gate":**
>   engineer opens a pull request → format and plan → _policy as code: CIS and HIPAA control set_ →
>   a red stop marker labelled _build fails, with a link to the specific control_ → a short arrow
>   straight back to the engineer labelled _feedback in ~90 seconds_ → then a green path onward
>   through cost estimate, secret scan, human review by CODEOWNERS, apply, and a smoke test chip
>   reading _public path refused_. A single metric callout spanning both lanes on the right: _share
>   of findings caught pre-merge — the ratio I track, and it has to be well above 90%_.
> - **Style:** clean process comparison diagram, flat vector, muted grey for the top lane and muted
>   blue for the bottom lane with a single red stop marker and a single green path, timeline
>   proportions honest so the long gap reads as long, legible at 1600px wide, light background, no
>   vendor logos.
> - **File:** `images/policy-gate-before-after.png`
> - **Size:** 1600×900
-->

---

## HIPAA-relevant controls, and where they live

There is no separate compliance program here. The controls are properties of the landing
zone instead, so the evidence is produced by using the platform rather than assembled before an
audit. That choice is why a client security team's access question can be answered the same week
they ask it.

| HIPAA Security Rule area              | Where the control lives                                                     | Evidence produced automatically                                            |
| ------------------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Access control, unique identification | SSO + managed identities; no shared accounts                                | Identity provider logs, cloud IAM policy export                            |
| Audit controls                        | Platform audit log + catalog audit log → central sink, immutable, retained  | Query-level log of every PHI access with identity and timestamp            |
| Integrity                             | Delta Lake ACID, versioned storage, IaC-managed configuration               | Table history, storage version history, git history of every config change |
| Transmission security                 | TLS enforced, private endpoints, public access disabled by policy           | Policy compliance report, network configuration export                     |
| Encryption at rest                    | CMK per data classification, key rotation policy                            | Key vault audit log, resource encryption state                             |
| Minimum necessary                     | Row filters and column masks in the catalog, group-based grants             | Grant model export, masked-column inventory                                |
| Workforce clearance and termination   | IdP group membership driven by HR joiner-mover-leaver                       | Access review reports, deprovisioning log                                  |
| Contingency planning                  | Backup vaults, cross-region replication, documented RTO/RPO per tier        | Restore test results on a schedule                                         |
| Business associate boundaries         | Account or catalog isolation per client, Delta Share instead of data copies | Isolation topology, share audit log                                        |

Restore testing is the one organizations skip. A backup never restored is a hypothesis. Restores are
scheduled per data tier, and a failed restore test is treated as a production incident, because
that is what it is predicting.

---

## Design decisions and trade-offs

Each row is a call made and defended. The last column is what was accepted in exchange.

| #   | Decision               | Options considered                                                              | What was chosen and why                                                                                                                      | What it costs                                                                                                                                |
| --- | ---------------------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Multi-cloud posture    | Abstraction layer, pick-one-and-migrate, common architecture with native builds | **Common architecture, native implementations.** Abstractions fail; migrations rarely get funded.                                            | Three sets of platform expertise to maintain. Mitigated by standardizing the review, IaC practice and delivery pipeline, not the primitives. |
| 2   | IaC tool               | Terraform everywhere, cloud-native everywhere, Terraform plus Bicep exception   | **Terraform standard, Bicep allowed for Azure-only with an ADR.** Forbidding Bicep does not stop it; recording the choice does.              | Two toolchains in the Azure estate. Acceptable because the review gate is shared.                                                            |
| 3   | Tenancy granularity    | Subscription per environment, per domain, per domain-and-environment            | **Per domain and environment.** Clean cost attribution and a bounded blast radius; also the only clean way to meet client isolation clauses. | More subscriptions and accounts to vend. Solved with automated landing-zone vending.                                                         |
| 4   | Network topology       | Flat, hub-and-spoke, mesh                                                       | **Hub-and-spoke with a central egress firewall.** One place for egress policy, private DNS and the on-prem circuit.                          | The hub is a shared dependency. Deployed highly available and change-controlled like production.                                             |
| 5   | Credential model       | Stored secrets with rotation, workload identity federation                      | **Federation everywhere, including cross-cloud.** Removes the credential rather than managing it.                                            | Longer initial setup and real debugging effort on trust chains. Worth it: no rotation program and no leaked-key incident class.              |
| 6   | Compliance enforcement | Detect and remediate, prevent at deploy                                         | **Prevent at deploy, detect as backstop.** A blocked merge teaches; a quarterly finding does not.                                            | Developer friction in the first weeks and a real exception process. Exceptions are time-boxed and recorded.                                  |
| 7   | Secrets scope          | One central vault, vault per environment                                        | **Vault per environment, same structure.** A single vault makes dev a path to production secrets.                                            | More vaults. Low cost; large reduction in lateral movement risk.                                                                             |
| 8   | Logging destination    | Per-cloud native only, central SIEM, both                                       | **Both.** Native for operations, central sink for security and audit across clouds.                                                          | Log egress and storage cost. Managed with tiering: hot for 90 days, archive for the retention period.                                        |
| 9   | Landing zone vending   | Manual with a checklist, self-service pipeline                                  | **Self-service pipeline from versioned modules.** A compliant environment in hours, not a two-week ticket.                                   | Module maintenance burden and version migration work. This is the accelerator that cut design and build cycle time **40%**.                  |
| 10  | On-prem connectivity   | VPN, private circuit, both                                                      | **Private circuit for sustained data movement, VPN as failover.** Migration volumes make VPN throughput and cost untenable.                  | Circuit lead time measured in weeks. Order it in the first week of the program, not the month before go-live.                                |

---

## Lessons learned

**Private DNS first, everything else second.** On more than one program the first month of delivery
slipped because name resolution across hub, spokes and on-premises was an afterthought. It is a day
of design and a week of debugging if you leave it.

**Write the exception process before the policy gate goes live.** Turn on prevention without a
documented, fast exception path and the first legitimate blocker becomes an escalation to your
sponsor. A time-boxed exception with a named owner keeps the gate credible.

**Do not let the third cloud be a side project.** The GCP estate on one program was staffed as "the
Azure team will pick it up", and that call was wrong. It needed its own primary owner, because a
landing zone nobody owns drifts within a quarter and then nobody trusts it. A dedicated lead was
named for it — which should have happened at the start.

**Resist the agnostic data platform.** Twice teams have started building an abstraction over
cloud data services. Both times it was deleted within a year. Standardize the architecture and the
review; let each cloud be itself.

---

## Related

- [`healthcare-lakehouse.md`](healthcare-lakehouse.md) — the data platform that deploys onto this
  zone
- [`agentic-ai-platform.md`](agentic-ai-platform.md) — the control plane / data plane split applied
  to AI
- [`adr-template.md`](adr-template.md) — how the Terraform-versus-Bicep and tenancy decisions are
  recorded

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
