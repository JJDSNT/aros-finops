# AROS FinOps

**Native financial operations and workload economics for AROS Sapience.**

AROS FinOps is an independent research and architecture project for understanding,
governing and optimizing the cost of AI and related workloads across local,
remote and hybrid environments. It complements [AROS Sapience](https://github.com/JJDSNT/aros-sapience)
without becoming a mandatory runtime dependency.

## Scope

- **Metering:** attributable resource and service consumption across modalities.
- **Pricing:** versioned rates, units, account scope and provenance.
- **Cost allocation:** project and activity first, domain-defined deliverables, optional BU/cost center, application, agent, workflow, model and provider dimensions.
- **Budget management:** limits, estimates, reservations, settlement and recovery.
- **Forecasting:** demand, capacity, commitment and lifecycle scenarios.
- **Optimization:** quality- and SLO-constrained cost per useful outcome.
- **Reconciliation:** estimated, reported, billed and allocated costs.
- **Governance:** explicit authorization, privacy, auditability and uncertainty.

## Ecosystem

| Component | Responsibility |
|---|---|
| [Passarela](https://github.com/JJDSNT/aros-modelhub) | Model and artifact identity, lifecycle, placements, execution offers and candidate price references |
| [Inference](https://github.com/JJDSNT/aros-inference) | Compatibility, runtime admission, scheduling, execution, effective placement and usage evidence |
| AROS FinOps | Economic estimates, budget authority candidate, metering/attribution, reconciliation and lifecycle recommendations |
| [Agents](https://github.com/JJDSNT/aros-agents) / [Flow](https://github.com/JJDSNT/aros-flow) | Authorized goal and workflow scope, attribution and accepted outcome evidence |
| [MCP](https://github.com/JJDSNT/aros-mcp) | Tool/resource interoperability, including independently billable operations where evidenced |

In the proposed automatic routing scenario, Inference discovers candidates
through Passarela (or explicitly supplied references), evaluates technical and
policy constraints, consults FinOps for cost and authorized budget reservations
where required, executes on the selected eligible target, and reports usage.
FinOps can in turn recommend acquisition, retention or relocation to Passarela.
The supplier remains the authority for actual external charges.

## Project-centered economic control

The work is the primary cost object: project, activity and associated
workloads. Deliverables (such as scenes or shots in a film) and optional
business units/cost centers are independent dimensions, not a mandatory
organizational tree. Users and authorized agents/workflows may directly
query budget availability and reserve against a scoped project/activity
without going through Inference. [Cine Toaster](https://github.com/JJDSNT/cine_toaster)
provides a concrete reference case, not a runtime dependency.

## Documentation

- [Architecture and authority boundaries](docs/architecture.md)
- [Research roadmap and experiments](docs/research-roadmap.md)
- [FinOps Express — proposed delivery FX0–FX8](docs/express-roadmap.md)
- [Cine Toaster project/activity reference case](docs/reference-cine-toaster.md)
- [FX0 financial authority research](docs/research/financial-authority.md)
- [Research references and existing evidence](docs/references.md)
- [Project continuity](AI_context/current_state.md)

## Status

Research only, initialized 2026-12-18. No runtime, stable ABI, database schema,
service protocol, FOCUS compliance or native test qualification is claimed.
The packaging (library, daemon, embedded module or combination), persistence
and shared budget enforcement design remain open. Existing Sapience Express,
KITTY/Voice, Inference and Passarela delivery priorities are unchanged.
Direct local execution must continue to work without FinOps or Passarela.
