# POC-05 — Independent Service Knowledge Engineering

This proof of concept starts with functional decomposition of infrastructure
capabilities and tests whether independently authored realization knowledge can
support multiple consumer intents. This is an incomplete structural draft for
Steve/Bueller review. The model and companion Lifecycle Card (LC) stubs were
created together. SMV conformance and compilation readiness remain unestablished.

## Inputs and layout

| Path | Purpose |
| --- | --- |
| [GOALS.md](GOALS.md) | Objectives, scope and evidence to retain |
| [model/sm-dag.json](model/sm-dag.json) | Nodes and parent-to-child decomposition pairs |
| [model/lifecycle-cards.json](model/lifecycle-cards.json) | Companion registry of identity-only LC stubs |
| [scenarios/service-intents.json](scenarios/service-intents.json) | Six consumer goals, each referencing a distinct Service Node |
| [authoring/copilot-prompt.md](authoring/copilot-prompt.md) | Draft handoff pending model freeze and review |
| [engineering/candidate-axioms.md](engineering/candidate-axioms.md) | Nonnormative candidate axioms and engineering principles |
| [engineering/conformance-tests.md](engineering/conformance-tests.md) | Draft integrity baseline and future acceptance checks |

The model uses the POC-03/04 paths, node keys, decomposition-pair format and
LC registry array. Documents 03 and 04 specify the one-field stub shape used
here in place of the earlier POCs' completed LC records. The new
`scenarios/`, `authoring/` and `engineering/` directories hold this POC's
design inputs and review material. The intent array is a POC-local format.

The model has 32 nodes (24 SNs, 8 ANs), 20 decomposition edges and 32
stubs. Compute, Storage, Network, Operating System, DNS and IPAM are
separate hierarchies. The six consumer-facing SNs are isolated in the
decomposition graph. Their labels identify intended entry points. Callable
service contracts remain to be defined. DHCP, NTP, PKI and all operational
DAGs are deferred.

## Architecture and review decisions

Use the published architecture for authoring and validation:
[02 Functional Requirements](../docs/documentation/02_IPERA_FUNCTIONAL_CAPABILITIES_AND_TOOLING_REQUIREMENTS.md),
[03 Minimum Viable Service Model](../docs/documentation/03_IPERA_MINIMUM_VIABLE_SERVICE_MODEL.md),
[04 Authoring Rules](../docs/documentation/04_IPERA_SERVICE_MODEL_AUTHORING_RULES.md),
[05 Compilation Architecture](../docs/documentation/05_IPERA_SERVICE_MODEL_COMPILATION_ARCHITECTURE.md)
and [06 Deterministic Realization](../docs/documentation/06_IPERA_DETERMINISTIC_SERVICE_REALIZATION.md).

- Review provisional leaf SNs Destination, Create VM, Delete VM, Special
  Services, Volume Size, Volume Type, vNetwork, Windows and Linux. Establish
  their functional boundaries and determine whether any are parameters or
  constraints, need decomposition, or warrant an AN classification.
- Confirm functional atomicity and capability boundaries for the eight modeled
  ANs before any binding work. The stub set leaves LC dependencies, obligations
  and bindings unauthored.
- Resolve or record the interpretation of Document 02's AN terminality
  language alongside the LC dependency rules in Documents 03–05. Review the
  LC-only consumer entry point hypothesis against the full closure and
  terminal-path requirements before treating it as conformant.
- Approve the frozen input revision, consumer contract scope and independent
  authoring protocol before any Copilot submission. Review realization gaps
  and automation coverage after independent LC authoring.
