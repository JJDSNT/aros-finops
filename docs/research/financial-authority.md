# FX0 — financial authority and recovery research

Date: 2026-12-18. Initial comparison, not an ADR. FinOps needs a logical
authority for each budget scope; the implementation need not be an always
running daemon and persistence format is undecided.

## Candidates

| Candidate | Strength | Risk / qualification |
|---|---|---|
| Shared native library-owned synchronized state | Direct calls, small standalone footprint, idiomatic consumers | Must demonstrate one authoritative state across consumers, not per-opener copies; task/expunge/reentrancy, abnormal process exit, ISSUE-0029 class hazards; volatile state cannot guarantee restart recovery |
| Native task/process service with message ports | Clear ownership/serialization and consumer lifetime isolation | Startup/shutdown, owner death, timeout/cancel, message ownership and transport overhead; durable recovery still required for paid exposures |
| Transactional shared store with native consumers or worker | Atomic cross-consumer scope checks and recoverable records if filesystem/VFS is qualified | Locking, fsync, busy behavior, corruption, permissions and schema migration; prevent bypass by unauthorized writers; avoid DB coupling at public boundary |
| Hybrid library façade plus single authority/store | Direct public access with private state owner; modularity | More lifecycle and failure surfaces; only select if evidence warrants it |

A native library does not automatically imply shared safe state, and a separate
daemon does not automatically imply durability. SQLite is a plausible storage
candidate because Passarela already has related local qualification; see
its [roadmap](https://github.com/JJDSNT/aros-modelhub/blob/main/docs/roadmap.md)
and [current state](https://github.com/JJDSNT/aros-modelhub/blob/main/AI_context/current_state.md).
Do not reuse a per-root model-catalog DB as the financial ledger. Upstream
[SQLite transactions](https://www.sqlite.org/transactional.html),
[isolation](https://sqlite.org/isolation.html) and
[atomic commit](https://sqlite.org/atomiccommit.html) are relevant but depend
on correct AROS filesystem/VFS semantics. No selection of journal mode,
schema, assign or store yet; qualify exact platform and failure behavior.
A new bespoke journal is not justified absent evidence.

## Scope and lifecycle

Allocation reference (project/activity/deliverable/BU) is not authorization.
Budget authority validates a caller's permitted budget scope and parent
delegation. Project may have one or many funders; a prospective charge may
need to satisfy multiple caps at once. Define the intended set of constraints
before atomic reservation; do not sum overlapping budgets. For delegated
preallocation use a consistent accounting method so parent reserved capacity
and child spent/reserved do not count twice. BU/center is optional and may
be orthogonal to project and activity. Explicit scoped denial has no
provider side effects. Unrestricted local operation under its own policy can
bypass FinOps, not a strict FinOps-required operation.

Candidate state model: quoted -> reserved -> dispatch-possible -> settled /
uncertain -> reconciled, plus released if proven no exposure. Quotes are
not reservations. Record durable evidence before making a paid operation
possible if strict cross-restart admission is promised. Local authority
transactions cannot atomically commit external provider execution, so
use stable idempotency/request references and reconciliation for the
ambiguous gap; no blind retry after timeout. Cancel/expiry is not proof of
no charge. Record actual overrun instead of hiding it. If authority cannot
recover consistent state, fail paid strict admission explicitly.

Different modes may justify different state: offline estimates/read-only
metering, session-scoped advisory budgets (clearly non-durable), and shared
strict/recoverable budget admission. Persistence is mandatory for the
promised recovery mode, not necessarily for all consumers. No hard
supplier invoice guarantee or distributed consensus from local check/reserve.

## Evidence plan

Start with offline deterministic fixtures. Compare two independent native
processes racing for one project cap, a delegated activity and a separate
project; reject one without spending. Test repeated reserve/settle event,
same ID different payload (conflict), late charge, actual overrun, task
death before/after dispatch marker, authority restart and storage
unavailable/failure/corruption. Verify no incorrect release, no duplicated
charge, accurate negative remaining balance, audit queries and bounded
error time; no remote calls. Compare peak memory, p50/p95 latency of quote/
reserve/settle, startup/reopen and recovery, no network/durable write per
token/frame. Use exact SDK/config, native hosted target first and distinct
m68k/LE-BE qualification. Preserve existing independent Express paths.
Only after owner review and evidence choose concrete mechanism/ABI.
