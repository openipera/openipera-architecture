# Candidate axioms and engineering principles

Every entry is a nonnormative POC-05 candidate. Evaluate each against the
published architecture and preserve any conflicts as review findings.

| ID | Candidate axiom |
| --- | --- |
| AX-01 | The model evolves as service knowledge improves. Track revisions while retaining stable identities for the same constructs. |
| AX-02 | Service hierarchies can be authored and maintained independently. Cross-hierarchy realization requirements are explicit assertions. |
| AX-03 | A node's identity and meaning are independent of its ancestry. Changes in composition can still affect a consuming service's obligations. |
| AX-04 | Ancestry confers no implicit inheritance of LC obligations, properties or permissions. Explicit decomposition edges retain their defined composition semantics. |
| AX-05 | Service boundaries are independent of organizational structure. Accountable authorities remain explicit. |
| AX-06 | Establish atomicity by functional analysis. Graph position or the existence of automation alone provides insufficient evidence. Apply the published AN terminality and binding rules during validation. |
| AX-07 | LC knowledge is attributable to the associated node and holds independently of the services consuming it. |
| AX-08 | Decomposition expresses reusable functional abstraction and composition. |
| AX-09 | Compiling equivalent realization semantics under equivalent request context and policy yields equivalent obligations and relationships. Provenance records the actual input versions. |
| AX-10 | Different consumption entry points can draw on the same underlying service knowledge. |
| AX-11 | **Operational Semantic Fidelity.** Express service capabilities in the terms IT Operations uses to understand and reason about them, independently of implementation. |
| AX-12 | **Explicit Knowledge Representation.** Represent meaningful relationships between operational capabilities explicitly. They capture enterprise knowledge that an AN inventory alone leaves to inference. Hierarchy and decomposition depth remain authoring choices. |
| AX-13 | **Explicit Realization Intent.** Express the selection of capabilities required for realization explicitly in the Service Model. The Compiler derives obligations from authoritative, validated service knowledge. |

| ID | Candidate engineering principle |
| --- | --- |
| EP-01 | Keep a construct as a candidate SN until functional analysis establishes atomicity. |
| EP-02 | Model the service, establish atomicity and then bind automation. |
| EP-03 | Keep the existing automation inventory from dictating decomposition. |
| EP-04 | Derive the automation backlog from modeled capability gaps. |
| EP-05 | Place consuming-service requirements in the consuming service's knowledge. Keep each AN LC scoped to its own obligations. |
| EP-06 | Use decomposition for functional composition. Represent classification separately. |
| EP-07 | A consumable SN may have only LC dependencies as its outgoing realization relationships, subject to review of its contract and complete validated closure. |
| EP-08 | Service Contracts define consumption commitments. LCs define realization requirements. |
| EP-09 | Audience tags are descriptive and confer no callability, access or realization semantics. |
| EP-10 | **Explicit Operational Capability Representation.** Represent distinct capabilities even when one parameterized implementation could fulfill them. An SME should be able to identify capabilities from the model alone. Multiple ANs may share an implementation if it satisfies each capability contract. Examples include increase and decrease for vCPU and vMemory, and attach and detach for volumes and virtual networks. |

## Authoring Guidelines

### AG-01 — Richness of Service Knowledge

The SM-DAG represents enterprise operational knowledge for people and machines.
Choose functional decomposition that reflects how IT Operations describes and
reasons about its capabilities. It can capture knowledge beyond the needs of
any single request, helping people communicate, discover capabilities, identify
knowledge and automation gaps, reuse services, preserve institutional knowledge
and evolve the model.

Architectural validity and richness of captured service knowledge are
independent characteristics. Authors can use a shallow structure when it fits
the services. The SMV validates architectural correctness. Assessment of
semantic richness and maturity is a potential future use of the Service Model
Advisor. This optional guideline draws on the aspirational
[Document 10 — Service Model Advisor and Continuous Service Knowledge Improvement](https://github.com/openipera/openipera-architecture/blob/dddc7838bf5d0561c668ec6ab19d81f573773b5b/docs/documentation/10_IPERA_SERVICE_MODEL_ADVISOR.md).
