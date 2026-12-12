# Conformance tests

These POC-05 acceptance checks are nonnormative and pending execution.
Use the published architecture to evaluate model validity. Record candidate
outcomes, input revisions, diagnostics and reviewer dispositions separately
from that validation result.

## Draft integrity baseline

Check strict JSON parsing, unique node, LC and intent identifiers, valid and
unique decomposition edges, acyclicity, and exclusion of outgoing edges from
ANs. Check that every node references exactly one unique stub, that every stub
contains only its matching `lc_id`, and that all six intents reference distinct,
isolated SNs. Confirm the six infrastructure roots and the absence of a shared
root. These checks cover the authored structure and identities. The stubs,
provisional ANs, unbound ANs and absent consumer contracts leave
realization and SMV conformance open.

## Acceptance checks

| ID | Check | Procedure and evidence |
| --- | --- | --- |
| AC-01 | Independent authoring | Freeze and identify the structural dataset, stub registry, intents, published rules and output schema. Preserve the exact Copilot packet and original response. Review the packet for independence, including the absence of prior LC examples, suggested dependencies, expected SOGs and automation inventory during realization authoring. Capture LC assertions and gaps with provenance. Run the SMV to formally reconcile the independent sources. Preserve corroboration, discrepancies and gaps in the findings and record the subsequent review disposition. |
| AC-02 | Structural invariance | Use independently valid, separately versioned fixtures and fixed request context and policy. Vary structure while preserving functional semantics, relevant capability identities, realization dependencies and request intent. Compare resolved obligations, execution dependencies, automation bindings and external obligations. Provenance reflects the distinct source revisions. As a negative control, change effective composition by adding or removing an in-scope obligation with no alternate path. Verify the comparison detects the semantic change. |
| AC-03 | AN-only challenge | Start with an inventory of ANs and their independently authored LCs and ask what additional knowledge, inference or external information, if any, is required to realize an operational Windows VM for T01. Record evidenced obligations, composition, parameters, lifecycle criteria, contract needs and missing capabilities as they arise. Preserve the reasoning and any unresolved items. Accept either outcome supported by evidence. |
| AC-04 | Compiler invariance as the model matures | Hold the Compiler implementation and architectural semantics fixed. Repeat compilation for equivalent requests and policy across independently validated model revisions as knowledge matures. Test repeatability for the same validated input set and compare semantic results when the required realization is unchanged across revisions. Document changed obligations where semantics evolve. Verify provenance identifies the exact validated and consumed revisions, and check that mismatched validated inputs are rejected. |

Compilation checks require the applicable validation and policy gates. Preserve
the exact request context, input versions, validation identity and comparison
criteria with any results.
