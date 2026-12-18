# Reference case — project and activity economics

2026-12-18. Research reference, not a Cine Toaster integration commitment.
The owner identified Cine Toaster as the concrete case motivating allocation.

## Existing project evidence

[Cine Toaster](https://github.com/JJDSNT/cine_toaster) is a local-first
production environment whose own project core owns scenes, shots, takes,
assets and decisions. Its README describes production control, background
jobs, budgets and recorded billed usage in selected provider workflows.
Its [development roadmap](https://github.com/JJDSNT/cine_toaster/blob/main/ai-context/development/roadmap.md)
records CT-0037 (budgeted generation and take provenance), CT-0058 (endpoint
and hourly billing allocation, execution identity), and CT-0061 (billing
readback/known job allocation; a historical LTX estimate discrepancy).
[Generation docs](https://github.com/JJDSNT/cine_toaster/blob/main/docs/generation.md),
[making a film](https://github.com/JJDSNT/cine_toaster/blob/main/docs/making-a-film.md)
and [MCP](https://github.com/JJDSNT/cine_toaster/blob/main/docs/mcp.md) describe
budget, dry-run estimate, job record and paid-action constraints. These are
source-document findings, not independently reproduced code or provider tests.
Do not extrapolate the historical rate error or billing granularity to all
providers or current RunPod configurations. Do not import private Singular
files, credentials, real costs or media into this project.

## Three separate axes

1. **Work ownership:** Project -> activity/work package -> operation/attempt.
   Optional activity nesting, e.g. production / image generation. A generic
   activity type may recur across many projects; use project-scoped work IDs.
2. **Deliverable attribution:** caller-defined typed references (e.g. scene,
   shot, take, sequence, asset version) with stable identities. Activities
   and deliverables cross-cut each other: the scene can use several
   activities, and one rendering job can benefit several scenes. Multiple
   reference tags do not imply multiple charges. Use explicit split
   allocation or an unassigned remainder if costs are to be apportioned.
3. **Organizational attribution:** optional BU, cost center, funding source,
   team, owner and other permitted dimensions. There is no mandatory hierarchy
   BU -> project. A project can span several BUs; a BU may fund many projects.
   Budget constraints and charge allocation are distinct: funding authorization
   must be validated before spending; attribution labels cannot grant access.

FinOps accepts generic identities and allocation rules, not film-specific
schemas. Cine Toaster remains authoritative for production facts/review and
may supply outcome evidence. For example: Project=Singular, activity=video
generation, deliverable=scene 1-01, operation=take generation; provider
charge belongs to one execution even if it also has a project, BU, model and
workflow attribution. For other domains the deliverable might be a
software release, a document, a support case or a research experiment.

## Attribution and accounting invariants

- Keep immutable, provider-scoped charge/event identity, meter/currency,
  billing evidence, execution/attempt ID and economic context. Record
  explicit event/source ID for delivery deduplication. Retried execution
  (potentially billable) differs from duplicated event delivery.
- Store or reconstruct a versioned allocation basis and resulting split
  records from each origin charge; allocation is a view/reclassification, not
  additional supplier spend. Direct charge uses the known owner; shared
  costs use measured driver, approved fixed weights or visible unallocated
  bucket. Round deterministically in minor units; shares + remainder must
  equal the origin amount. Do not silently sum overlapping dimensions.
- A rejected/discarded generation remains a cost; artistic acceptance is
  application-owned. Record useful outcome separately, and calculate
  cost per accepted take or other comparable output including failures.
  No successful outcomes => undefined, not free. Shared unassigned charges
  are excluded from a narrow metric or apportioned explicitly and labeled.
- Corrections are linked adjustments, not destructive deletion/rewrite of
  supplier history. Preserve historical identity if a scene or activity is
  renamed/reorganized; reporting classifications can have effective versions.
- Provider billing at endpoint-hour level can be allocated to jobs by an
  evidenced driver but is not necessarily an exact per-job charge. Unknown
  job share and idle capacity remain visible. Separate quote, estimated cost,
  supplier-billed origin, and allocated cost; don't add all views together.
- Budgets use explicitly authorized scope and limits. Agents and Flow can
  query/reserve directly even for work outside Inference. FinOps never
  authorizes creative approval or changes production state; application
  owns those concerns. Project/BU access rights must not follow arbitrary
  caller tags.

## Synthetic fixture and executed desk check

[Fixture](../fixtures/project-activity-allocation.json) contains seven
origin charges in USD cents (including one credit, a rejected image take,
shared infrastructure split and unknown attribution) plus a repeated
delivery of an existing event. Values are fictional. The following
standalone host-side calculation was run in memory on 2026-12-18:
deduplicate by event ID within the single fixture source, sum origins,
group by activity and deliverable (null => unassigned), group allocation
shares by BU, verify each split conserves the signed origin, compare
expected maps and totals, retain rejected cost and calculate net image cost
per accepted image. 12/12 checks passed.

| View | Result (USD) |
|---|---:|
| Origin net total | 82.01 |
| Image activity | 19.00 |
| Video activity | 50.00 |
| Shared infrastructure | 10.01 |
| Unattributed | 3.00 |
| Scene 01 | 49.00 |
| Scene 02 | 20.00 |
| Deliverable unassigned | 13.01 |
| Art BU | 22.34 |
| Post BU | 56.67 |
| BU unallocated | 3.00 |
| Rejected image attempt (already included in image total) | 8.00 |
| Net image activity cost per one accepted image (excluding unassigned shared costs) | 19.00 |

The three rollup views independently total 82.01; adding them gives a
false total. The fixture uses precomputed split shares (10.01 => 3.34 /
6.67) so it tests conservation, not an implemented allocation driver or
rounding algorithm. It is a single-source, sequential arithmetic check,
not a native test, concurrency, database, real invoice or production
integration. Extend with explicit cross-project funding, split driver and
rounding, conflicting event IDs/payloads, multi-currency, reclassification,
late updates, budget reservation and unknown authority tests.

## Prior art

[FinOps Allocation](https://framework.finops.org/framework/capabilities/allocation/)
distinguishes directly attributable and shared costs, taxonomy and
allocation rules. [AWS split charge rules](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/splitcharge-cost-categories.html)
illustrate configuring shared infrastructure cost splits across categories.
[FOCUS allocated resource ID](https://focus.finops.org/docs/specification/v1-5/columns/cost-and-usage/allocated-resource-id/)
distinguishes allocated recipients from source resource and unallocated
charges. The [NASA project management handbook, §5.9](https://www.nasa.gov/wp-content/uploads/2024/09/pm-handbook-nasa-sp-2014-3705-2024jun.pdf#page=347)
provides a deliverable-oriented work breakdown perspective. These are
conceptual references, not an exact accounting standard or prescribed
enterprise structure.
