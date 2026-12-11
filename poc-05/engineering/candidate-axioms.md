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
