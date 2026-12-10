# Payer–Provider Network Digital Twin: Simulate the Network Before You Change It

**A network digital twin lets you test a contracting, steerage, or adequacy change against access,
quality and total cost of care _before_ you file it — instead of discovering the consequences a plan
year later in the Star rating and the medical loss ratio.**

**Challenge** — A payer network decision — adding or dropping a health system, changing
reimbursement, tiering, steering members — moves access, quality (HEDIS/Stars) and cost all at once,
and the real feedback loop is a year long.

**Industry problem** — Network strategy is set with a spreadsheet, a GIS map and institutional
memory, so the consequences of a contracting or steerage change surface a plan year later in the
Star rating and the medical loss ratio.

**Approach** — A digital twin of the payer–provider network: a governed data foundation, a
simulation engine (adequacy, demand, agent-based member and provider behaviour) and an optimization
layer, with GenAI used to design and explain scenarios — never to compute the numbers.

**Standard pattern** — Digital twin / simulation: a governed data foundation feeding deterministic
and agent-based simulation and a constrained-optimization layer, with a GenAI scenario copilot over
the top.

**Outcome** — What-if scenarios quantified in days instead of a plan year; adequacy gaps and the
cost-versus-quality trade-offs made explicit before a filing or a contract signature (reference
design).

> **Provenance.** This describes a capability designed and led directly; the career outcomes it
> produced are available to summarise but anonymous by design, so this page documents the
> architecture, the decisions and the trade-offs rather than client numbers. Everything illustrative
> here is built on public structures (CMS network-adequacy standards, X12 837/835/834, public
> provider directories) and synthetic data. No client systems, proprietary models, or PHI. See
> [`../docs/data-provenance.md`](../docs/data-provenance.md).

---

A static adequacy check tells you whether today's network meets a standard today. It cannot tell you
what happens to member access, Star measures and total cost if you drop a health system next year,
or whether a narrower high-value network saves money without failing a time-and-distance rule in
three rural counties. Those are the questions network strategy actually asks, and for a long time
they were answered with a spreadsheet, a GIS map and a lot of institutional memory. The
digital twin is the attempt to answer them with a model that can be calibrated and challenged.

## What a network digital twin actually is

It is three layers, and the discipline is in keeping them separate.

1. **A data foundation** — a governed, as-of-date picture of the network: providers and their
   locations, specialties, capacity and contract terms; members and their geography and risk;
   claims, referrals and utilization; quality results. This is the part that is 80% of the work and
   none of the glamour. Get the as-of-date logic wrong and every simulation downstream is wrong in a
   way nobody notices — the same slowly-changing-dimension problem called out in
   [`../05-AIPlatformEngineering/dataops.md`](../05-AIPlatformEngineering/dataops.md).

2. **A simulation engine** — the model that takes a proposed change and projects its effect on
   access, utilization, quality and cost, with the uncertainty attached.

3. **An optimization layer** — given objectives and constraints, it proposes network changes rather
   than only scoring the ones a human typed in.

GenAI sits on top as the interface, not the engine. It turns "what if cardiology moves to the
high-value tier in the metro market" into a configured scenario, and turns the twin's output back
into an explanation a steering committee can read. It never produces the numbers itself.

> **Pattern — digital twin / simulation:** A calibrated model of the real network simulates a change
> before it is made, so access, quality and cost move in the model instead of in the plan year.

## The decisions it answers

| Decision | What the twin simulates |
| --- | --- |
| **Network adequacy** | Time/distance and appointment-wait standards by county and specialty under a proposed network |
| **Add / drop a health system** | Member disruption, re-steered volume, leakage, access gaps, cost and quality shift |
| **Reimbursement / contract scenarios** | Unit-cost change versus utilization and steerage response |
| **Tiering & high-value networks** | Whether a narrower network holds adequacy while improving cost and quality |
| **Site-of-care shift** | Moving volume to lower-cost settings without breaking access or continuity |
| **Quality (HEDIS/Stars) impact** | How network composition changes gap-closure capacity and measure rates |
| **Continuity of care** | How many members lose an established provider, and where that is a regulatory problem |

The quality dimension is why this connects directly to
[`../02-GenAIUseCases/hedis-and-stars-quality.md`](../02-GenAIUseCases/hedis-and-stars-quality.md):
a network change that quietly removes the providers closing the most care gaps will show up in next
year's Stars rating, and the twin is where you see it first.

## C4 Level 1 — system context

```mermaid
flowchart LR
  subgraph SRC[Sources]
    CL[Claims & remittance<br/>X12 837 / 835]
    PRV[Provider directory,<br/>credentialing, contracts]
    ENR[Eligibility 834,<br/>member geography & risk]
    QUA[HEDIS / Stars,<br/>quality results]
    UTL[Referrals, authorizations,<br/>utilization]
    STD[Geocoding &<br/>CMS time/distance standards]
  end
  SRC --> TWIN[Payer–Provider Network<br/>Digital Twin]
  TWIN --> NS[Network strategy<br/>& provider contracting]
  TWIN --> ACT[Actuarial & finance<br/>cost / MLR]
  TWIN --> QT[Quality / Stars team]
  TWIN --> REG[Regulatory filing &<br/>adequacy attestation]
```

## C4 Level 2 — container diagram

```mermaid
flowchart TB
  subgraph DATA[Data foundation]
    LH[Governed lakehouse<br/>claims, utilization, cost]
    MDM[Provider MDM<br/>identity, location, capacity, contract]
    MG[Member geography<br/>& risk]
  end
  subgraph SIM[Simulation engine]
    ADQ[Adequacy calculator<br/>time/distance, wait times]
    DEM[Demand & utilization<br/>forecaster]
    ABM[Agent-based behaviour<br/>member choice, referral, leakage]
    MC[Monte Carlo<br/>uncertainty bands]
  end
  subgraph OPT[Optimization]
    SOLVE[Network composition solver<br/>objectives + constraints]
    PAR[Pareto frontier<br/>cost vs quality vs access]
  end
  COP[GenAI scenario copilot<br/>define & explain, never compute]
  GOV[Calibration & backtesting<br/>governance plane]

  DATA --> SIM
  SIM --> OPT
  OPT --> COP
  SIM --> COP
  GOV -.-> SIM
  GOV -.-> OPT
```

## The simulation engine is the hard part

There are two honest ways to simulate a network, and the mistake is to pretend the first is the
second.

**Deterministic adequacy** is a calculation: given a network and a member population, does every
county-and-specialty cell meet the time/distance and wait standard? This is reliable, auditable, and
what a filing needs. It is also not a prediction — it says nothing about what members will actually
do.

**Behavioural simulation** is a model of choice: which provider a member actually travels to, how
referrals flow, where volume leaks out of network, how a provider's capacity fills. This is built as
an agent-based model calibrated against observed claims, because the alternative — assuming members
use the nearest in-network provider — is wrong in exactly the markets where the decision is hard.
Monte Carlo runs carry the uncertainty, so the output is a band, not a false-precision point.

The rule enforced here: **a twin that has not been backtested is a confident fiction.** Before anyone
is allowed to make a decision on it, the model has to reproduce last year's actuals from the prior
year's network within a stated tolerance. The first version here was not backtested against held-out
years, it over-fit recent utilization, and it told a steering committee a steerage change was safe
when it was not. Backtesting against held-out plan years is now the first gate, not the last.

## The optimization layer is decision support, not an oracle

Given the simulator, optimization follows: find the network that minimizes total cost of care subject
to holding every adequacy constraint and not degrading priority Star measures. In practice it is
expressed as a constrained optimization — hard constraints for CMS adequacy and must-have anchor
institutions, soft objectives for cost, quality and member disruption — presenting the **Pareto
frontier** rather than a single "optimal" network. A single optimum hides the trade-off that the
business actually has to own: a little more cost for materially better access, or the reverse. The
job of the twin is to make that trade-off explicit and quantified, not to make the choice.

> **Pattern — constrained optimization / Pareto frontier:** Adequacy and anchor institutions are
> hard constraints; cost, quality and disruption are competing objectives, so the twin returns a
> frontier of trade-offs rather than one answer.

## Where GenAI fits, and where it does not

- **Scenario definition.** A strategist describes a scenario in plain language; the copilot turns it
  into a configured, parameterised run. Faster iteration, no analyst in the loop for every what-if.
- **Explanation.** The copilot narrates _why_ a scenario helped or hurt — which counties lost
  access, which measures moved — grounded in the twin's output, with the figures cited.
- **Agentic exploration.** A bounded agent can sweep a space of scenarios and surface the few worth
  a human's attention, under a spend and iteration budget like the one in
  [`agentic-ai-platform.md`](agentic-ai-platform.md).

The hard line: **the twin computes, the model explains.** Every number in a GenAI-written summary is
read back from the simulation output, never generated by the language model. A fabricated adequacy
number in a network filing is not a credibility problem, it is a regulatory one.

## Design decisions and trade-offs

| # | Decision | Choice | Trade-off |
| --- | --- | --- | --- |
| 1 | Deterministic vs behavioural | **Both, kept separate** — deterministic for filings, behavioural for decisions | Two models to maintain; one of them cannot be audited the way a filing wants |
| 2 | Member behaviour | **Agent-based, calibrated to claims** | Heavier to build and calibrate than a nearest-provider assumption |
| 3 | Optimization output | **Pareto frontier, not a single optimum** | Asks the business to own the trade-off instead of hiding it |
| 4 | GenAI role | **Interface and explanation only** | Gives up "ask the AI for the answer"; keeps the numbers defensible |
| 5 | Validation | **Backtest against held-out plan years before any decision** | Slows the first useful result by a cycle; prevents a confident wrong one |

## Lessons learned

- **Backtest first, demo second.** The pressure to show a slick scenario tool pulled calibration
  later than it should have been. The backtest is the product; the UI is packaging.
- **Put continuity-of-care in from day one.** The first version optimised cost and adequacy and
  treated member disruption as a report afterwards. Disruption is a regulatory and member-experience
  constraint, and it belongs in the objective, not the appendix.
- **Make quality a first-class objective, not a downstream check.** Wiring HEDIS/Stars gap-closure
  capacity into the simulation earlier would have caught a steerage proposal that looked good on cost
  and would have cost Star points.

## Related

- [HEDIS and Stars quality](../02-GenAIUseCases/hedis-and-stars-quality.md) — the quality measures a
  network change moves
- [Healthcare lakehouse](healthcare-lakehouse.md) — the governed data foundation underneath the twin
- [Data mesh and data products](data-mesh-and-data-products.md) — provider, member and claims as
  owned, contracted data products
- [Healthcare interoperability](healthcare-interoperability.md) — the X12 and provider-directory
  plumbing the twin reads from
- [DataOps](../05-AIPlatformEngineering/dataops.md) — the as-of-date discipline the simulation
  depends on

---

_Part of [Healthcare Cloud, Data & AI](../00-Overview/README.md). Built on synthetic data and public
standards. Independent perspectives and work, not those of any employer or client._
