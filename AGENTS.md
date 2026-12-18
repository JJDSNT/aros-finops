# Development guidance

Read README.md, docs/architecture.md, docs/research-roadmap.md,
docs/references.md and AI_context/current_state.md before work. Read the
[proposed Express roadmap](docs/express-roadmap.md),
[reference case](docs/reference-cine-toaster.md) and
[FX0 authority review](docs/research/financial-authority.md) for relevant work. The repository
is a research laboratory, not authorization to implement a production library,
daemon, persistent schema, paid integrations or new Express deliverables.
Record hypotheses, alternative designs, exact evidence and open decisions.
Preserve work-centered project/activity accounting, optional organizational
dimensions, generic deliverable identities and financial authorization
separate from attribution. Do not freeze ABI or persistence before owner review and qualification.
Keep the roadmap authoritative and the continuity record synchronized.

Respect the accepted contracts and existing priorities of
[Inference](https://github.com/JJDSNT/aros-inference),
[Passarela](https://github.com/JJDSNT/aros-modelhub) and
[Sapience](https://github.com/JJDSNT/aros-sapience). No cyclic runtime
dependencies, implicit paid calls or automatic artifact deletion. No real
provider spending, provisioning or credentials in fixtures without explicit
authorization. Use synthetic offline fixtures first. Distinguish executed
tests from proposed experiments, including native vs host and concurrent vs
sequential checks.

Follow the shared [AROS SDK policy](https://github.com/JJDSNT/aros-sdk/blob/main/POLICY.md)
and [workflow](https://github.com/JJDSNT/aros-sdk/blob/main/WORKFLOW.md) before
using SDKs, shared worktrees or hosted environments. Preserve endianness
independence from inception: explicit units and fixed-width checked numbers,
portable persistent/wire formats, canonical byte vectors, separate LE/BE runtime
qualification. Never infer m68k qualification from a host test. Do not introduce
a new runtime dependency solely for architecture purity; compare evidence,
licensing, footprint and AROS suitability. New native code, if approved,
should favor C and bounded resource use.
