# Draft Copilot prompt

**Review draft only. This prompt is pending approval and is not ready for
submission.** Before use, Steve/Bueller must approve the frozen model and input
revisions, confirm the authoring output format and resolve or document the
applicable architecture interpretations. Preserve the exact packet supplied and
the independently authored response.

## Proposed prompt

Act as an infrastructure Domain SME authoring independent realization knowledge
for a fixed set of modeled services. Use the published OpenIPERA architecture
documents 02–06, the approved frozen SM-DAG and its companion LC stubs, and the
six outcome-only service intents T01–T06. The scenarios provide consumption
context. Attribute each assertion to the node whose obligations it describes.

Keep source node identities, types, decomposition and LC identities intact.
For each stub, identify realization requirements for its associated node from
domain knowledge. Where you can substantiate a service dependency, reference an
existing `node_id`. Treat structural composition and realization requirements
as independent assertions. Record disagreements, missing modeled capabilities,
ambiguities and evidence gaps for review. Keep sequencing and orchestration
out of the response.

Return a lifecycle card registry array following Documents 03 and 04. Each
proposed completed record uses `lc_id`, `node_id`, `service_dependencies`,
`automation_name` and `automation_id`, with applicable lifecycle obligations
in the approved output schema. Use the supplied LC identity and independently
state its associated `node_id`. A completed SN card has null automation
fields. A completed AN card requires the registry's automation name and
immutable UUID.

Author realization assertions before seeing the automation inventory. During
this phase, retain any card that cannot be completed as its original
`lc_id`-only stub in the proposed registry. Return independently assessed
requirements and unresolved items for such cards in separate review notes
keyed by `lc_id`. Report what evidence or decisions are needed to complete
each card. Use an empty dependency array only when the assessment supports
no declared dependencies.

In a later binding phase, use the independently authored, versioned automation
registry supplied for that phase. Cite the registry revision and verified
identity for each proposed binding, and record missing or ambiguous coverage.
Preserve the first-phase assertions and report any subsequent changes with
their rationale. Return the input revision identifiers with both phases.
