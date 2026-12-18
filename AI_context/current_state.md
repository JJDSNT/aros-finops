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
