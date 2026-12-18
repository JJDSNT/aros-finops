# Architecture — candidate authority and contracts

Status: initial research checkpoint, 2026-12-18; not accepted ABI or physical
component design. The architecture separates logical responsibility from
packaging and leverages native AROS interfaces rather than inventing a broker.

## Authority and communication

| Domain | Authority |
|---|---|
| Model identity, artifact placements, integrity, lease and acquisition | Passarela |
| Offer catalog and price references | Passarela, with provider/account-scoped source evidence |
| Live capability, compatibility, runtime admission and dispatch | Inference |
| Economic estimate, financial reservation, allocation and reconciliation | FinOps capability (exact deployment/persistence TBD) |
| External charge, actual tariff and invoice | Supplier/billing authority |
| Project/activity context, goal, workflow, task outcome and delegated scope | Agents, Flow or calling application |
| Tool operation/protocol | MCP or native provider |
| Spending/egress/provisioning authorization | Explicit authorized user/application policy; never inferred from catalog presence |

```mermaid
flowchart TD
    A["Applications / Agents / Flow"] -->|"Authorized task + constraints"| I["Inference"]
    I -->|"Catalog query / lease (optional)"| P["Passarela"]
    I -->|"Quote / reserve (when required)"| F["FinOps"]
    I -->|"Dispatch eligible target"| E["Local CPU/GPU or authorized remote provider"]
    E -->|"Result + usage evidence"| I
    I -->|"Meter / settle"| F
    A <-->|"Direct scoped budget query / reserve / outcome attribution"| F
    P -->|"Offer references / acquisition costs"| F
    F -->|"Lifecycle recommendations"| P
```

Arrows are functional interactions, not mandatory shared-library
dependencies. Native and HTTP inference entrypoints should share the same
authorized selection/admission semantics; HTTP is not required by native
consumers. Explicit local paths and already configured endpoints can bypass
catalog discovery under their applicable policy. Catalog-backed routing is
a proposed feature-specific dependency, not a new accepted Inference ADR.
Direct optional OpenLibrary is the candidate preferred for evaluation, not a
mandatory startup opening. NULL must yield a scoped dependency-unavailable
error, not a crash, hang, fabricated empty success or automatic remote/paid
fallback. Do not infer a specific cause from NULL alone.

The metadata/resolve/lease path must not call Inference; explicit Passarela
compatibility assessment must take resolved descriptors and use an Inference
direct assessment path that does not reenter Passarela. No mutual permanent
open references, lock-held cross-library calls or recursive admissions.
Hold refs/leases until all asynchronous reads quiesce and qualify
open/close/expunge under the existing ISSUE-0029 concern. FinOps should not
call a general routing API to estimate a request that is currently waiting
on it; share value snapshots and authorized evidence rather than create a
cycle. No artificial intermediary unless evidence warrants it.

## Automatic routing proposal

1. Accept task modality, requested model/alias or capability, allowed
   targets, egress/privacy policy, latency/quality constraints and scoped
   budget context.
2. Resolve model identities, placements and offerings (local install,
   explicit remote endpoint, hosted provider e.g. RunPod). Catalog existence
   is not readiness, equivalence, credential or spending permission.
3. Inference filters incompatible or prohibited candidates, checks device
   and service state, queue, memory, availability, latency and evidence
   freshness. FinOps supplies applicable quotes/rates and uncertainty where
   relevant. Compare marginal cost at matched quality/SLO, not merely token
   price; explicit preferences can select a more expensive eligible target.
4. For authorized paid work, reserve exposure atomically under applicable
   budgets. Revalidate technical resource admission; release financial
   reservation only when no chargeable work could have started. Do not wait
   on remote pricing calls under scheduler locks. Strict budget policy
   rejects unavailable authority or unknown/unbounded exposure.
5. Dispatch the selected workload; backend owns kernel/graph execution.
   Remote provisioning/scaling is a separate authorized control-plane
   action, not an implicit consequence of discovery or routing. Streaming
   output and actual execution metering are independent.
6. Emit actual placement, attempt/usage and terminal status; reconcile
   financial reservation separately from runtime completion. Partial,
   retry, cancellation and late charges must remain visible.
7. Application/agent/workflow supplies outcome evidence for cost per accepted
   task. FinOps can forecast and recommend local acquisition, retention,
   placement or alternative offers, subject to Passarela leases, ownership
   and confirmation. No automatic deletion, purchase or egress.

See the [Inference research checkpoint](https://github.com/JJDSNT/aros-inference/blob/main/docs/inference-routing-research.md)
and [Passarela economic catalog research](https://github.com/JJDSNT/aros-modelhub/blob/main/docs/research/finops-model-catalog.md).

## Candidate semantic records (not ABI)

| Record | Semantics |
|---|---|
| OfferingRef | stable model revision, provider-scoped model/endpoint, supplier/reseller, billing scope, deployment/region |
| Rate or PriceRef | meter/SKU, unit, tier, currency, effective interval, source and observed time, account/contract scope, price type |
| EconomicContext | authorized project/activity scope, optional deliverable and organizational dimensions, workload/goal/workflow/agent scope, parent context, budget policy reference, authorization |
| Quote | estimate and conservative exposure where evidenced, price snapshot, assumptions, currency, expiry and unknowns |
| Reservation | unique id, scopes, amount, state, lease/expiry semantics, dispatch exposure/evidence |
| UsageEvent | source and stable event id, chargeable attempt, workload/trace correlation, meter quantity/unit, actual provider/offer, outcome |
| CostRecord | estimated/reported/billed/allocated/reconciled, source, adjustments, currency, correlation, unresolved exposure |
| Recommendation | evidence, horizon, confidence, assumptions, proposed lifecycle/placement change; no execution authority |

Keys must distinguish aliases from immutable revisions, delivery retries
(same metering event) from new chargeable execution (new event), and parent
rollups from underlying charges. Price identity alone is not sufficient:
scope by supplier, meter/SKU, account, currency, rate type and effective
period. Missing or stale price is unknown, not zero. Use checked fixed
precision/decimal amounts, explicit scales and currencies, no binary float
for accounting and no silent conversion. Costs can be negative adjustments;
record overages rather than clipping. Preserve history when models are moved,
retired or deleted. Pricing profiles and financial history are not portable
shared MODELS: artifact metadata. No credentials or prompt/tool content in
accounting data by default. Restrict access and minimize retention.

## Work-centered allocation

Project and activity/work package are first-class cost objects; optional
caller-defined deliverables (e.g. scene/shot/take), BU, cost center and
funding source are orthogonal dimensions. Do not require BU -> project
hierarchy or a film-specific schema. A single origin cost may be viewed
by many dimensions or apportioned using explicit versioned rules; do not
sum overlapping views as if they were separate charges. Direct/shared,
unallocated, rejected work, refunds, and allocation provenance are recorded.
Financial policy validates the authorized scope independently of labels.
Agents and Flow can access FinOps directly to query, reserve, delegate and
settle economic contexts independently of any Inference call. Their
downstream calls carry the scoped context; don't reserve the same exposure
twice. See [reference case](reference-cine-toaster.md) and
[proposed Express](express-roadmap.md).

## Financial control

Candidate operations: quote, reserve, mark/record dispatch, meter, settle,
reconcile; illustrative names, not exported vectors. Financial admission is
independent of physical runtime admission. Parent/child scoped budgets must
not double count a delegated reservation and its children. A shared authority
must serialize check-and-reserve consistently; compare in-process atomicity
vs durable multi-consumer authority with recoverable idempotent settlement.
Cancel/disconnect/expiry by themselves do not prove absence of external
charges. Keep uncertain exposure pending, correlate supplier adjustments,
and handle actual cost above reserved amounts. Cooperative budgets are
not hard guarantees on independently imposed supplier charges. Strict
policy requires sufficient bounded exposure or fails explicitly.

Marginal cost for routing is distinct from fully allocated cost for
reporting: local hardware, energy, idle capacity, shared platform/storage,
remote startup/idle/egress, rate tiers and unsuccessful jobs may matter.
Unknown measurements remain unknown. Use cost per comparable accepted
outcome with quality/latency/privacy floors and uncertainty. Sampling
observability must not lose required accounting events. Avoid durable writes
or network calls on each token/frame; benchmark bounded operation-level
overhead and recovery separately.

## Open physical decisions

- In-process native component, shared library, service/daemon or combined
  design, and the appropriate scope of one budget authority.
- Persistence (if needed per control mode), recovery protocol and storage
  placement; no assigned database or new assign is selected.
- Currency/amount encoding, rate freshness, supplier integrations and
  precise scope propagation across native and remote boundaries.
- User administration/preferences/UI and optional import/export such as
  FOCUS; no standard compliance, payment processor or tax/ERP scope implied.
- Explicit disabled/absent behavior for independent operations, and safe
  failure under policy-required economic services.
