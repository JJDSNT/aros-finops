# Research references

Consolidated from the joint AROS research rounds through 2026-12-18.
Prior art is conceptual guidance, not an approved port, dependency or
claim of conformance. Pin exact revisions, license and integration scope
before implementation.

## Internal sources of record

- [Inference routing research — sections 9, 12–14](https://github.com/JJDSNT/aros-inference/blob/main/docs/inference-routing-research.md): candidate routing, budget control, optional-open failure and circularity, five research tracks and sequential fixture.
- [Inference ADR 0002](https://github.com/JJDSNT/aros-inference/blob/main/docs/adr/0002-execution-infrastructure-and-modelhub.md): existing accepted baseline; any direct catalog dependency needs explicit design review.
- [Passarela integration contract](https://github.com/JJDSNT/aros-modelhub/blob/main/docs/inference-passarela-contract.md) and [economic catalog research](https://github.com/JJDSNT/aros-modelhub/blob/main/docs/research/finops-model-catalog.md): upstream asset identities, offer references and lifecycle feedback.
- [Sapience Express](https://github.com/JJDSNT/aros-sapience/blob/main/docs/express-roadmap.md): preserve existing priorities.

## External references and why they matter

| Reference | Research relevance |
|---|---|
| [FinOps Framework](https://www.finops.org/framework/) / [AI FinOps](https://www.finops.org/wg/finops-for-ai-overview/) | Financial operations, unit economics and accepted outcomes |
| [Total Cost of AI](https://www.finops.org/wg/total-cost-of-ai-tca/) | Fully allocated delivery-path and idle/shared cost vs marginal routing |
| [Workload Placement](https://www.finops.org/framework/capabilities/architecting-workload-placement/), [Forecasting](https://www.finops.org/framework/capabilities/forecasting/), [Allocation](https://www.finops.org/framework/capabilities/allocation/), [Budgeting](https://www.finops.org/framework/capabilities/budgeting/) | Placement/lifecycle recommendations, demand scenarios, scoped allocation and budget governance |
| [FOCUS](https://focus.finops.org/focus-specification/) | Normalization of billing, price scope and cost/usage evidence; evaluate relevant maturity/version |
| [OpenMeter architecture](https://github.com/openmeterio/openmeter/blob/main/docs/architecture.md), [event practices](https://openmeter.io/docs/metering/guides/best-practices) | Metering vs transactional state, idempotency and scoped usage/event identity; not a requirement to port billing products |
| [LiteLLM price map](https://github.com/BerriAI/litellm/blob/main/model_prices_and_context_window.json), [spend tracking](https://docs.litellm.ai/docs/proxy/cost_tracking) | Meter types, rate metadata and spending attribution |
| [RouteLLM](https://github.com/lm-sys/RouteLLM) / [local routing example](https://github.com/lm-sys/RouteLLM/blob/main/examples/routing_to_local_models.md) | Quality/cost tradeoffs and calibrated routing; LLM evidence is not evidence for every model modality |
| [OpenTelemetry GenAI conventions](https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/) | Model/agent/workflow correlation and meters; sampled traces are not a durable ledger or supplier identity |
| [Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers/index) | Model-to-provider offerings and catalog/financial relationships |
| [AROS library documentation](https://developers.aros.org/fr/documentation/app-dev/introduction.html) | Native optional OpenLibrary failure/version and CloseLibrary lifecycle |

The current research does not establish provider prices, native throughput,
invoice guarantees, security qualification or an accounting standard
implementation. External references may change; verify before reuse.

## Project-centered allocation reference

- [Cine Toaster reference case](reference-cine-toaster.md) links its repository evidence (CT-0037, CT-0058, CT-0061) and conceptual allocation/WBS references, with no claims of reproduced native execution.
- [SQLite transactionality](https://www.sqlite.org/transactional.html), [isolation](https://sqlite.org/isolation.html) and [atomic commit](https://sqlite.org/atomiccommit.html) inform the [FX0 authority comparison](research/financial-authority.md); AROS filesystem and lifecycle qualification remains necessary.
