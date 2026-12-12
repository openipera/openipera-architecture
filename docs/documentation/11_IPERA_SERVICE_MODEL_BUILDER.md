---
layout: documentation
title: "Service Model Builder"
documentation_order: 11
---

# Service Model Builder

**Document:** 11 — Service Model Builder (SMB)  
**Status:** Aspirational — future capability, not an implementation requirement  
**Scope:** Development and maintenance of enterprise service knowledge

## 1. Purpose

The Service Model Builder (SMB) provides the means by which enterprise service knowledge is captured, organized, maintained, and evolved.

The machine-consumable representation of the SM-DAG is not intended to be the human authoring interface. Manual JSON authoring is appropriate for experimentation, but enterprise-scale knowledge development should not depend on authors manually constructing serialized graph objects.

## 2. Functional direction

A future SMB should support both human and programmatic authoring of the SM-DAG, including:

- Creation, modification, and governed retirement of Service Nodes (SNs) and Atomic Nodes (ANs).
- Establishment and modification of structural relationships, including multiple parent relationships where appropriate.
- Search and discovery of existing capabilities to encourage reuse.
- Assignment and preservation of stable node identities.
- Atomic creation of a node and its associated Lifecycle Card stub, consistent with the established authoring rules.
- Versioned model changes and traceable authoring history.
- Navigation and visualization of the complete graph and selected service subgraphs.
- Presentation of SMV findings to support development of missing service knowledge.

The SMB should apply the applicable authoring rules through its authoring operations rather than requiring authors to remember serialization details. A hierarchical navigation view may be useful, but it must not restrict the underlying model to a tree.

## 3. Captured knowledge and required knowledge

The emerging architectural direction distinguishes two complementary bodies of knowledge:

- **SM-DAG:** What we know and have captured.
- **Lifecycle Cards:** What we know must be present to achieve a desired service outcome.

Structural relationships express captured service knowledge. Under this direction, they do not by themselves impose realization obligations. Realization requirements are explicitly authored rather than inferred from structural relationships.

For example:

```text
Configure vCPU (SN)
├── Increase vCPU (AN)
└── Decrease vCPU (AN)
```

This structure expresses how IT Operations understands the available capabilities. It does not imply that both atomic capabilities must be realized for every request.

This distinction is an emerging architectural direction to be reconciled with the existing normative specifications separately. This document does not amend the current compilation rules.

## 4. Independent authoring and gap analysis

SM-DAG authoring and Lifecycle Card authoring remain logically independent, even if a future implementation presents them within the same application.

An LC author may identify a required capability that has not yet been captured. The authoring process should preserve that assertion rather than restrict the author to existing nodes or silently create a new capability.

Under the emerging gap-analysis direction, every modeled service dependency declared in an LC must resolve to a node in the SM-DAG before successful compilation of the affected service. A missing capability is undeveloped service knowledge and should be surfaced as **Needs Development** for the responsible author or SME.

A captured capability that is not required by an LC is not, merely for that reason, a gap.

The SMB supports the resolution of findings through authorized authoring. It does not replace the SMV, waive validation, or silently modify authoritative knowledge.

## 5. Complementary capabilities

| Capability | Responsibility |
|---|---|
| Service Model Builder (SMB) | Capture, organize, maintain, and evolve service knowledge |
| Service Model Validator (SMV) | Validate model integrity and identify knowledge gaps |
| Service Model Advisor (SMA) | Recommend improvements to the richness and operational fidelity of captured knowledge |

The SMA may recommend changes; the SMB provides the means to author approved changes; the SMV independently validates the resulting knowledge. Authority remains with designated authors and SMEs.

## 6. Implementation priority

The SMB is a future capability. Completion of POC-05, independent Lifecycle Card authoring, and development and validation of the Reference SMV and Compiler take precedence over SMB implementation.

The SMB is not a prerequisite for those activities. Existing serialized models remain appropriate for the current experiments and reference implementation development.

No user interface framework, database, API architecture, or deployment topology is prescribed. The authoring interface and underlying persistence and serialization mechanisms remain open for future engineering.

## 7. Related architecture

- [03 — Minimum Viable Service Model](03_IPERA_MINIMUM_VIABLE_SERVICE_MODEL.md)
- [04 — Service Model Authoring Rules](04_IPERA_SERVICE_MODEL_AUTHORING_RULES.md)
- [05 — Service Model Compilation Architecture](05_IPERA_SERVICE_MODEL_COMPILATION_ARCHITECTURE.md)
- [06 — Deterministic Service Realization](06_IPERA_DETERMINISTIC_SERVICE_REALIZATION.md)
- [10 — Service Model Advisor](10_IPERA_SERVICE_MODEL_ADVISOR.md)
