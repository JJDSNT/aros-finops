# Current state

2026-12-18 — Repository initialized at the owner's request as the independent
research home for AROS FinOps. Consolidated the Inference/Passarela research
into README, architecture, research roadmap and references. No production
code, ABI, packaging, persistence format, license selection, provider
connection, cloud spend or native tests. Prior sequential desk-check
evidence is explicitly distinguished from native/concurrent qualification.

Owner constraints inherited from the joint research: justified dependencies
may be feature-specific; optional OpenLibrary must fail correctly if
Passarela cannot open; circular references/calls must be prevented.
Preserve standalone operation and never silently initiate paid remote work.
FinOps research does not modify accepted Inference ADR 0002 or Express
priorities. Next: investigate atomic shared budget authority, delegated
contexts, crash/restart reservation recovery and whether/where persistence
is needed, then map semantic records back to ecosystem contracts. Owner
review before implementation and any API/ABI or physical design choice.

2026-12-18 — Proposed [FinOps Express FX0–FX8](../docs/express-roadmap.md),
with [Cine Toaster](../docs/reference-cine-toaster.md) as concrete reference,
not a required implementation dependency. Owner prefers project/activity
orientation, optional BU/cost center and generic deliverable attribution.
Existing Cine Toaster documentation identifies budget, execution identity
and billing allocation (CT-0037/0058/0061); no direct native or provider test.
Seven-origin synthetic allocation fixture plus delivery retry passed 12/12
sequential arithmetic assertions; not a concurrency, rate or rounding-driver
qualification. [FX0](../docs/research/financial-authority.md) compares library,
native authority, transactional storage and hybrid alternatives. No physical
architecture, persistence or implementation selected. Next: obtain owner
review; plan concurrent/crash recovery experiments and confirm F1–F3
semantic records. Preserve current Express priorities; standalone FinOps
and direct Agents/Flow economic access are design objectives.
