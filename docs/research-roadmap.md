# Research roadmap

Status: investigative sequence only; not an Express roadmap or implementation
authorization. Coordinate with existing Inference R1/R3–R7 and Passarela
MM4–MM12 tracks without changing their acceptance criteria. No paid calls,
provisioning or native qualification at initialization.

| ID | Research objective | Evidence / exit question |
|---|---|---|
| F0 | Consolidate scope, prior art and component boundaries | This initial documentation and linked historical research; no runtime claim |
| F1 | Metering and attribution | Offline fixture for model/media/CPU/GPU/remote time and tool usage; stable event/attempt IDs, deduplication, parent rollup, missing units, privacy |
| F2 | Pricing and estimation | Fixtures for time-versioned account-specific rates, stale/missing price, currencies, cache tiers, credits, list vs actual provider charge and intermediary; checked decimal precision |
| F3 | Budget authority and reservation | Compare authority deployment/lifetime alternatives; concurrent hierarchical check/reserve, cancellation, late charge, overrun, idempotent settle and restart recovery; absent authority under strict vs independent policy |
| F4 | Outcome-aware routing | Compare direct vs catalog-driven candidate discovery; filter privacy/compatibility/capability/SLO; evaluate cost per accepted task and uncertainty; no unauthorized egress; optional OpenLibrary failure and nonrecursion |
| F5 | Hybrid economics and lifecycle feedback | Compare local CPU/GPU, remote infrastructure and APIs, marginal vs allocated cost, demand sensitivity, idle/storage and shared allocations; recommendations respect lease/ownership/confirmation |
| F6 | Agents, Flow and MCP integration | Scoped context propagation and independently billable tool operations; trace vs event IDs, retry/loss, delegated budget; no mandatory runtime dependency |
| F7 | Reconciliation, governance and reporting | Compare durable evidence and recovery models, source-corrected charges, incomplete settlement, privacy/permissions, showback, forecast error and possible FOCUS mapping |
| F8 | Native feasibility and packaging review | Compare bounded library/daemon/embedded alternatives, startup, task affinity, resource overhead and portable LE/BE records on actual AROS where available; submit ADR alternatives for owner review |

F1–F3 establish semantic and financial invariants; F4–F6 may use synthetic
fixtures in parallel, not depend on a frozen ABI. F7–F8 depend on earlier
findings. No policy enforcement, provider integration or production deployment
is authorized by this roadmap. Preserve the existing Sapience KITTY/Voice
Express sequence, Inference ISSUE-0029 and Passarela E7 conventional path.

## Existing exploratory evidence (from prior research)

- Sequential in-memory state transition desk check: 10/10 assertions, no
  threads, persistence, native AROS or real provider. Synthetic budget 1000:
  reserve A=700, reject B=500, retain A on uncertain cancel, settle A=400,
  reject duplicate settlement, remaining=600, reserve B=500, settle B=650,
  record remaining=-50, reject another 1. This models one interleaving; it
  does not prove concurrent atomicity or a hard supplier spending cap.
- Illustrative outcome economics: A USD 0.010/attempt and 55% success vs
  B USD 0.014 and 90% success; approximately USD 0.01818 vs 0.01556 per
  accepted task assuming comparable repeated independent attempts.
- Illustrative lifecycle crossover: USD 3 initial local cost, USD 0.002 vs
  USD 0.012 marginal per comparable successful request, crossover at 300.
  No measured hardware cost, tariff or benchmark claim.

See the [Inference section 14](https://github.com/JJDSNT/aros-inference/blob/main/docs/inference-routing-research.md#14-finops-control-and-outcome-economics--research-deepening-2026-12-18)
and [Passarela economic catalog note](https://github.com/JJDSNT/aros-modelhub/blob/main/docs/research/finops-model-catalog.md).
Reproduce these simple fixtures before extending; record actual executed
test commands, versions, configurations and failures in future evidence,
not merely expected outputs.

## Proposed Express slice

[FX0–FX8](express-roadmap.md) maps this research onto a candidate native delivery.
The [Cine Toaster reference](reference-cine-toaster.md) adds project/activity,
orthogonal deliverable and BU attribution, shared charge conservation and
rejected work. F1/F3/F6/F7/F8 must account for these dimensions, not impose
an organizational hierarchy. The new sequential allocation fixture passed
12/12 checks; data and limitations are linked in the reference.

## Next work

Continue [FX0 financial authority review](research/financial-authority.md) and F3 in detail: who holds the financial authority under concurrent
native applications, agents and workflows, how delegated contexts and
reservations survive process/library failure, and when persistence is
necessary. Compare native mechanisms before choosing library/daemon/schema.
Then reconcile F1/F2 record candidates with those invariants; no new Express
gates or schedule commitment.
