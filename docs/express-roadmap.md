# FinOps Express — proposed delivery roadmap

2026-12-18. Owner-directed planning after the Cine Toaster use case. This
is a proposed minimum native delivery, not authorization to start or an
accepted ABI/deployment/persistence decision. It is a slice of the
[research roadmap](research-roadmap.md); it does not replace F0–F8 or gate
existing Sapience KITTY/Voice, Inference, Agents, Passarela or Flow Express.

## Deliverable

A bounded, independently usable economic control capability that can track
costs by project and activity, associate arbitrary domain deliverables and
optional organizational dimensions, quote expenses, reserve budget under
concurrency, settle/reconcile usage and produce auditable summaries. Native
consumers can use it directly; economic control of a goal or workflow does
not have to pass through Inference. Demonstrate through a standalone native
reference harness using synthetic Cine Toaster-like production records, not
a port of Cine Toaster or a requirement to run its complete stack.

[Reference case and allocation model](reference-cine-toaster.md) supplies
the domain scenarios. [FX0 authority review](research/financial-authority.md)
defines the questions to resolve before production implementation.

| Gate | Deliverable | Minimum exit evidence | Research anchors |
|---|---|---|---|
| FX0 | Authority, failure and persistence design | Compare native alternatives, project/activity and orthogonal allocation semantics, scopes and control modes; review cost/footprint and owner-select prototype, not frozen ABI | F1–F3/F8 |
| FX1 | Metering and attribution | Stable project/activity/deliverable/workload/attempt and event IDs; optional BU/cost center, typed units, missing tags, duplicate and retry, direct vs shared charges; no hardcoded film vocabulary | F1/F6 |
| FX2 | Rates and quotes | Explicit currency/precision and validity, reference/provider-scoped rates, token/time/media/local arbitrary meters, stale/unknown price, quote bound and provenance; offline fixtures | F2 |
| FX3 | Budget and admission | Project cap and optional activity/goal/delegated scope; atomically test all applicable constraints; two concurrent independent native consumers, insufficient/unknown budget, no double-reservation, absent authority failure | F3 |
| FX4 | Settlement and recovery | Recover reservation/exposure after abnormal consumer exit and authority restart in selected durable mode; actual charge, late/partial/cancel, adjustment, idempotency, overrun and unallocated shared cost; no claim of supplier hard cap | F3/F7 |
| FX5 | Inference integration slice | Native authorized cost-aware admission and usage events; simple explicit candidates with synthetic rates; direct local without FinOps still works; disabled/required failure, matched overhead; do not require full catalog autorouting | F4/F8 |
| FX6 | Passarela integration slice | Catalog identity/price reference and acquisition quote/reservation example, independent of Inference; synthetic recommendation only; no purchase, deletion, remote discovery or new cyclic dependency | F5 |
| FX7 | Agents and Flow consumer slice | Direct economic scope/query/reserve by agent or workflow, propagate to leaf operations without re-reserving parent capacity; nested delegation, independently billable mock tool, workflow/mission outcome and no dependency cycle | F6 |
| FX8 | Administration and integrated demonstration | Minimal native CLI or another approved native administration surface, project/activity/BU/deliverable totals, budget and exposure, direct/shared attribution evidence; cross-component negative tests and overhead; no mandatory GUI or paid call | F7/F8 |

FX0 must be reviewed before implementation. FX1–4 constitute the independent
core checkpoint; FX5–8 integrate progressively only with evidenced and
authorized consumer contracts. A reference harness may stand in for unready
consumers for experiments, but never counts as actual native integration
qualification. Track separately the independent core and every real
integration. Native hosted x86-64 first, independent m68k/big-endian
qualification as available; record blockers and do not overstate coverage.

## Required semantics

- Work-centered accounting: project and activity are first-class, deliverable
  association and organizational dimensions independent. A project can span
  multiple BUs; single-user mode requires no enterprise setup.
- Distinguish scope used for financial authorization from dimensions used
  for analysis/chargeback. Classification does not grant spending authority.
- Currency/meter/amount IDs with checked fixed precision; never assume
  unknown costs zero or silently convert currency.
- One chargeable attempt, one origin event, possibly multiple allocated
  rows. Preserve rejected work and adjustments, avoid double counting
  summaries, repeated telemetry delivery or shared infrastructure.
- No cross-library lock-held calls or startup dependencies. If policy
  requires a financial authority and it cannot open/respond, fail
  explicitly; direct independent local operation remains available.
- A reservation is not a supplier hard cap; uncertain external charges
  survive cancellation/restart and are reconciled or visibly unresolved.
- No provider connection, real expenditure or automated provisioning for
  the Express qualification unless separately approved.

## Deferred

Advanced forecasts, learned quality routing, automatic multi-provider invoice
connectors, FOCUS export compliance, autonomous capacity purchasing or
artifact lifecycle actions, complex rate plans, ERP-style chargeback posting,
multi-host distributed budget consensus, full graphical dashboards and
domain-specific production UX. Design extension compatibility now without
implementing speculative frameworks. No new dependency required for
existing Sapience Express deliveries.


## Concrete follow-on: RunPod Express

[Joint RX0–RX8 proposal](https://github.com/JJDSNT/aros-sapience/blob/main/docs/runpod-express-roadmap.md) will exercise FX1–FX5 slices using real
provider price references, scoped project/activity authorization, reservation,
usage and time-bucketed billing reconciliation, including output-based public
Model APIs and worker-time Serverless billing. This is not a requirement
for the independent FX1–FX4 checkpoint or a provider connection authorized
by FinOps Express. RX4–RX7 must use qualified applicable controls; manual
budget or mock evidence does not qualify integrated paid admission.
FX0 authority and persistence decisions remain open. No change to existing
priorities or authorization to spend.
