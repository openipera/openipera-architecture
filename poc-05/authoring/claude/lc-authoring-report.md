# Lifecycle Card Authoring Report — OpenIPERA POC-05

## 1. Inputs

| File | Revision identifier |
|---|---|
| `sm-dag.json` | None present in file |
| `lifecycle-cards.json` (stubs) | None present in file |
| `service-intents.json` | None present in file |

The inputs were treated as the frozen baseline. The SM-DAG and intents were not modified.

## 2. Summary

| Item | Count |
|---|---|
| Lifecycle Cards assessed and returned | 46 (23 SN, 23 AN), all `lc_id`/`node_id` associations preserved |
| Decomposition edges in SM-DAG | 34 (acyclic) |
| Dependency references to modeled nodes | 34 |
| Proposed (unmodeled) capability identifiers | 34 on cards, referenced 66 times; plus 1 proposed Service Node with no card (`hold-vm`, §5.1) |
| LC dependency graph (modeled references) | Acyclic (verified) |
| Cards with empty dependencies | 24 (17 grouping SNs and 7 ANs; each justified in §4) |
| AN automation bindings pending | 23 |
| SME questions charged / remaining | 20 / 0 |
| Registry revision | r2 (r1 changes listed in §12) |

## 3. Conventions and semantics used

These are authoring decisions. Each one states its basis.

1. **All required dependencies are declared, modeled or not** *(SME guidance G1)*. This supersedes the exercise text's instruction to keep unmodeled capabilities out of `service_dependencies`.
2. **Unmodeled dependencies use proposed kebab-case identifiers** *(A10)*. They are intentionally unresolved references, and each is catalogued in §5. **None of them is a `node_id`.** No nodes were added to the model.
3. **"Present or satisfied" semantics.** A dependency asserts that the capability's outcome must hold. It does not say the capability must execute. Existing state can satisfy it: `an-stop-vm` is satisfied by a VM that is already powered off. *(Engineering interpretation of exercise §6.6.)*
4. **Attribution.** A requirement is placed on the node it is intrinsic to. Memory changes require power-off, so `an-stop-vm` sits on the memory ANs, not on T03/T04. Cloning requires a template and capacity, so those sit on `create-vm`. Consumer-facing obligations (change management, CMDB, restoring service) sit on the consumable SN.
5. **Instantiation vs per-change obligations** *(G2)*. Operational-readiness obligations from A9 are instantiation obligations. They appear on the build cards, and their reversals appear on `decommission-vm`. Modification scenarios carry only per-change obligations: change management (A15), CMDB update (from A13), and capacity validation (engineering).
6. **Decommission is the complete reversal of the build** *(Freebie)*. Instantiation artifacts destroyed with the VM (guest customization, generalization, baselines, template) need no separate reversal. Artifacts that persist outside the VM (DNS, IPAM, directory, CMDB, monitoring, backup, endpoint security, licensing, data volumes) do.
7. **Change management sits on the six consumable SNs only** *(A15, plus assumption AS-05)*. ANs are not independently callable, so every invocation is covered by its consuming SN's change.

**Basis tags used below:** `[SME-Ax]` SME-confirmed · `[ENG]` general infrastructure engineering requirement · `[ENT]` enterprise-specific (SME) · `[ASM]` engineering assumption · `*` unmodeled (proposed identifier).

## 4. Lifecycle Card rationale

### Consumable Service Nodes

**`lc-provision-windows-vm`** (T01)

| Dependency | Basis |
|---|---|
| `obtain-change-approval`*, `close-change-request`* | [ENT] A15 |
| `create-vm` | [ENT] A1, A8: template clone delivers VM, OS and boot disk |
| `an-attach-vnetwork` | [ENG] |
| `an-allocate-ipv4-address` | [ENT] A5 |
| `customize-guest-os`* | [ENT] A9: hostname, in-guest IPv4 configuration |
| `generalize-windows-guest`* | [ENT] A9: unique machine identity |
| `activate-windows-license`* | [ENT] A9 |
| `an-create-a-record` | [ENT] A11 |
| `create-ptr-record`* | [ENT] A9 |
| `an-create-cname-record` | [ASM] AS-08, conditional C-07 |
| `join-directory-domain`* | [ENT] A9 |
| `register-cmdb-ci`*, `enroll-monitoring`*, `enroll-backup`*, `enroll-endpoint-security`* | [ENT] A9 |
| `apply-patch-baseline`*, `apply-hardening-baseline`* | [ENT] A9 |
| `an-start-vm` | [ASM] AS-02: VM delivered running |

**`lc-provision-linux-vm`** (T02): the same as Windows, except that `generalize-windows-guest` and `activate-windows-license` are replaced by `register-linux-subscription`* ([ENT] A9, conditional C-09 by distribution). Domain join for Linux is [ENT] A9 "all of them", with applicability noted as AS-07.

**`lc-add-compute-resources`** (T03)

| Dependency | Basis |
|---|---|
| `obtain-change-approval`*, `close-change-request`* | [ENT] A15 |
| `read-cmdb-ci-state`* | [ENT] A16, A19: CMDB is the State DB; current sizing is the starting point *(r2)* |
| `an-increase-vcpu`, `an-increase-vmemory` | [ENG]; conditional C-03 (CPU only, memory only, or both) |
| `suppress-monitoring-alerts`* | [ENG]; conditional C-05 (only for the offline memory change) |
| `validate-license-compliance`* | [ENG]; conditional C-06 |
| `an-start-vm` | [ENG]; restore service; conditional C-04 |
| `update-cmdb-ci`* | [ENG] derived from A13 (CMDB is the authoritative current state that drives back-out) |

**`lc-remove-compute-resources`** (T04): the same as T03 (including `read-cmdb-ci-state`*, r2) with the `an-decrease-*` ANs. There is no capacity validation (resources are being released). See U-07 on online vCPU removal.

**`lc-expand-storage`** (T05)

| Dependency | Basis |
|---|---|
| `obtain-change-approval`*, `close-change-request`* | [ENT] A15 |
| `read-cmdb-ci-state`* | [ENT] A16, A19: identifies mounted volumes and current sizes *(r2)* |
| `an-expand-volume` | [ENT] A3: grow existing data volume. Data volumes only (A12). |
| `expand-system-disk`* | [ENT] A17: T05 applies to any mounted volume, including the template-delivered boot/system disk, which `an-expand-volume` cannot grow (A12) *(r2)*; conditional C-14 |
| `extend-guest-filesystem`* | [ENG]: a grown virtual disk delivers no usable capacity until the guest partition and file system are extended |
| `update-cmdb-ci`* | [ENG] from A13 |

**`lc-decommission-vm`** (T06). From r2 this card represents **deletion only**. Holding a VM is a separate service realization (G3, §5.1).

| Dependency | Basis |
|---|---|
| `obtain-change-approval`*, `close-change-request`* | [ENT] A15 |
| `determine-retention-obligation`* | [ENT] A7: deletion may proceed only if no contractual hold applies |
| `read-cmdb-ci-state`* | [ENT] A13, A16, A19: back-out is driven by CMDB current state |
| `an-stop-vm` | [ENG] |
| `perform-final-backup`* | [ENT] A18 *(r2)* |
| `delete-vm` | [ENT] Freebie |
| `an-delete-volume` | [ENT] Freebie; conditional C-08 |
| `an-release-ipv4-address` | [ENT] Freebie, reverses A5 |
| `an-delete-a-record` | [ENT] Freebie, reverses A11 |
| `delete-ptr-record`* | [ENT] Freebie, reverses A9 |
| `an-delete-cname-record` | [ENT] Freebie; conditional C-07 |
| `remove-directory-computer-object`* | [ENT] Freebie, reverses A9 |
| `release-os-license`* | [ENT] Freebie, reverses A9; conditional C-09 |
| `unenroll-monitoring`*, `unenroll-backup`*, `unenroll-endpoint-security`* | [ENT] Freebie, reverses A9 |
| `retire-cmdb-ci`* | [ENT] Freebie, reverses A9 |

`an-detach-vnetwork` is not declared: removing the network attachment is satisfied by `delete-vm` (AS-03).

### Atomic Nodes

| Card | Dependencies | Basis |
|---|---|---|
| `lc-create-vm` | `select-vm-template`*, `validate-compute-capacity`*, `validate-storage-capacity`* | [ENT] A1/A8 (template); [ENG] (capacity, A9 placement) |
| `lc-delete-vm` | `an-stop-vm` | [ENG]: a VM must be powered off to be deleted |
| `lc-an-increase-vcpu` | `validate-compute-capacity`* | [ENG] |
| `lc-an-decrease-vcpu` | none | [ENT] A4: online; releasing resources needs no capacity |
| `lc-an-increase-vmemory` | `an-stop-vm`, `validate-compute-capacity`* | [ENT] A4; [ENG] |
| `lc-an-decrease-vmemory` | `an-stop-vm` | [ENT] A4 |
| `lc-an-start-vm` | none | [ENG]: no intrinsic prerequisite captured |
| `lc-an-stop-vm` | none | [ENG] |
| `lc-an-create-volume` | `validate-storage-capacity`* | [ENG] |
| `lc-an-delete-volume` | `an-detach-volume` | [ENG]: satisfied if the VM no longer exists |
| `lc-an-expand-volume` | `validate-storage-capacity`* | [ENG] |
| `lc-an-attach-volume` | `an-create-volume` | [ENG]: the volume must exist (present-or-satisfied) |
| `lc-an-detach-volume` | `unmount-guest-filesystem`* | [ENG]; conditional C-10 |
| `lc-an-attach-vnetwork` | `select-vnetwork-segment`* | [ENG]; AS-01 |
| `lc-an-detach-vnetwork` | none | [ENG] |
| `lc-an-install-windows`, `lc-an-install-linux` | `create-vm` | [ENG]: a target VM must exist. Path unused (A1); see U-11 |
| `lc-an-create-a-record` | `an-allocate-ipv4-address` | [ENG]/[ENT] A5: an A record needs an allocated address |
| `lc-an-delete-a-record` | none | [ENG] |
| `lc-an-create-cname-record` | none | [ENG]; target may be pre-existing or external (C-07) |
| `lc-an-delete-cname-record` | none | [ENG] |
| `lc-an-allocate-ipv4-address` | `select-vnetwork-segment`* | [ENG]: the address must come from the target segment's subnet (C-12) |
| `lc-an-release-ipv4-address` | `an-delete-a-record`, `delete-ptr-record`* | [ENG]: never release an address still referenced in DNS (reuse hazard) |

### Grouping Service Nodes (empty, by assessment)

`compute`, `configure-vm`, `configure-vcpu`, `configure-vmemory`, `power-management`, `storage`, `vstorage`, `virtual-volume`, `volume-attachment`, `network`, `vnetwork`, `network-attachment`, `operating-system`, `windows`, `linux`, `dns`, `ipam`.

These nodes express taxonomy and decomposition semantics. None is a consumption target in the supplied intents, and none has realization obligations of its own. `windows` and `linux` represent the OS on a VM, which is delivered via template clone (A8) and therefore needs nothing beyond what `create-vm` already declares. The empty collections reflect this assessment; they do not hide uncertainty. Whether any of these nodes is independently callable is recorded as U-09.

## 5. Requires Service Knowledge Capture

Each identifier below is **proposed, not modeled**. "Scenarios" lists the affected intents.

| Proposed identifier | Required by (`lc_id`) | Missing capability | Why required | Scenarios | Basis |
|---|---|---|---|---|---|
| `select-vm-template` | lc-create-vm | Select a T-shirt template by OS and size; confirm it exists | Clone needs a source template; selection is parameter-driven | T01, T02 | A1, A8 |
| `validate-compute-capacity` | lc-create-vm, lc-an-increase-vcpu, lc-an-increase-vmemory | Verify host/cluster capacity and placement | Adding compute requires available capacity | T01, T02, T03 | A9, ENG |
| `validate-storage-capacity` | lc-create-vm, lc-an-create-volume, lc-an-expand-volume | Verify storage pool capacity | Allocating storage requires available capacity | T01, T02, T05 | A9, ENG |
| `customize-guest-os` | lc-provision-windows-vm, lc-provision-linux-vm | Set hostname and in-guest IPv4 configuration after clone | A clone carries template identity; the allocated IP must be configured inside the guest | T01, T02 | A9 |
| `generalize-windows-guest` | lc-provision-windows-vm | Windows generalization / unique machine identity | Duplicate machine identity breaks domain membership | T01 | A9 |
| `activate-windows-license` | lc-provision-windows-vm | Windows licensing/activation | Licensing compliance | T01 | A9 |
| `register-linux-subscription` | lc-provision-linux-vm | Linux subscription/licensing registration | Licensing compliance; distribution-dependent | T02 | A9 |
| `create-ptr-record` | lc-provision-* | Reverse DNS record | Mandatory per A9; no PTR AN exists in `dns` | T01, T02 | A9 |
| `join-directory-domain` | lc-provision-* | Directory domain join | Mandatory per A9 | T01, T02 | A9 |
| `register-cmdb-ci` | lc-provision-* | Register CMDB configuration item | Mandatory per A9; CMDB drives back-out (A13) | T01, T02 | A9, A13 |
| `enroll-monitoring` | lc-provision-* | Monitoring enrollment / agent | Mandatory per A9 | T01, T02 | A9 |
| `enroll-backup` | lc-provision-* | Backup enrollment | Mandatory per A9 | T01, T02 | A9 |
| `enroll-endpoint-security` | lc-provision-* | Security agent (AV/EDR) | Mandatory per A9 | T01, T02 | A9 |
| `apply-patch-baseline` | lc-provision-* | Bring guest to the patch baseline | Mandatory per A9 | T01, T02 | A9 |
| `apply-hardening-baseline` | lc-provision-* | Apply security hardening baseline | Mandatory per A9 | T01, T02 | A9 |
| `obtain-change-approval` | all six consumable SNs | ITIL change request and approval | All infrastructure changes are change-managed | T01–T06 | A15 |
| `close-change-request` | all six consumable SNs | ITIL change closure | Completes the CM process (AS-12, U-12) | T01–T06 | A15, ASM |
| `expand-system-disk` | lc-expand-storage | Grow the template-delivered boot/system disk | A17 brings it into T05 scope; `an-expand-volume` cannot (A12) | T05 | A12, A17 |
| `perform-final-backup` | lc-decommission-vm | Take and retain a final backup before deletion | Policy (A18) | T06 | A18 |
| `update-cmdb-ci` | lc-add-compute-resources, lc-remove-compute-resources, lc-expand-storage | Update CI attributes | CMDB must reflect current state or back-out is wrong | T03, T04, T05 | A13, ENG |
| `suppress-monitoring-alerts` | lc-add-compute-resources, lc-remove-compute-resources | Maintenance-mode alert suppression | Offline memory change causes a planned outage | T03, T04 | A4, ENG |
| `validate-license-compliance` | lc-add-compute-resources, lc-remove-compute-resources | Check licensing after core-count change | Core-based licensing may change | T03, T04 | ENG |
| `extend-guest-filesystem` | lc-expand-storage | Extend partition/file system in guest | Disk growth is unusable without it | T05 | ENG |
| `unmount-guest-filesystem` | lc-an-detach-volume | Release the volume inside the guest | Detaching a mounted volume risks data loss | T06 (indirect) | ENG |
| `select-vnetwork-segment` | lc-an-attach-vnetwork, lc-an-allocate-ipv4-address | Select target network segment/subnet | Attachment and allocation need a target; parameter-driven | T01, T02 | ENG, AS-01 |
| `determine-retention-obligation` | lc-decommission-vm | Determine contractual delete vs hold | A7: contract decides the realization mode | T06 | A7 |
| `read-cmdb-ci-state` | lc-decommission-vm, lc-add-compute-resources, lc-remove-compute-resources, lc-expand-storage | Retrieve the VM's current recorded state | The CMDB is the State DB; changes start from recorded state | T03–T06 | A13, A16, A19 |
| `delete-ptr-record` | lc-decommission-vm, lc-an-release-ipv4-address | Remove reverse DNS record | Reversal of `create-ptr-record` | T06 | Freebie |
| `remove-directory-computer-object` | lc-decommission-vm | Remove computer object from directory | Reversal of domain join | T06 | Freebie |
| `release-os-license` | lc-decommission-vm | Release/unregister OS license or subscription | Reversal of licensing; conditional C-09 | T06 | Freebie |
| `unenroll-monitoring` | lc-decommission-vm | Remove monitoring | Reversal | T06 | Freebie |
| `unenroll-backup` | lc-decommission-vm | Remove backup enrollment | Reversal. Must not purge the A18 final backup | T06 | Freebie, A18 |
| `unenroll-endpoint-security` | lc-decommission-vm | Remove security enrollment | Reversal | T06 | Freebie |
| `retire-cmdb-ci` | lc-decommission-vm | Retire CI | Reversal | T06 | Freebie |

### 5.1 Missing Service Node: `hold-vm` (proposed; no Lifecycle Card can be created)

Per G3, placing a decommissioned VM on contractual hold is its own service realization, and the resulting state is an ITIL Significant Change recorded in the CMDB (A16). Its realization requirements, recorded here because no card identity may be created:

`obtain-change-approval`*, `determine-retention-obligation`*, `read-cmdb-ci-state`*, `an-stop-vm`, `update-cmdb-ci`*, `close-change-request`*.

Scenario affected: T06. `service-intents.json` maps T06 only to `decommission-vm`, so no captured knowledge routes a decommission request to `hold-vm` when the contract requires a hold (C-02).

### 5.2 Missing service domain: CMDB

Per A19, all CMDB activities are services in their own right. `register-cmdb-ci`, `update-cmdb-ci`, `retire-cmdb-ci` and `read-cmdb-ci-state` are therefore candidates for a CMDB service domain, comparable to `dns` and `ipam`. **Recommendation, not an authored change.**

The absence of these nodes does not mean the operational capabilities or automations are absent. It means the service knowledge has not been captured in the SM-DAG.

## 6. Conditional and ambiguous requirements

None of these can be expressed in the schema. They are preserved here rather than dropped or made unconditional.

| ID | Card(s) | Requirement | Condition |
|---|---|---|---|
| C-01 | lc-create-vm | `select-vm-template` | The template is chosen by OS and size parameters (A1, A8). |
| **C-02** | lc-decommission-vm / T06 | *(Revised r2.)* A T06 request must realize `decommission-vm` (delete) or the unmodeled `hold-vm`, depending on the contract (A7, G3). | **High risk moved to intent routing:** the card itself is no longer ambiguous, but T06 maps only to `decommission-vm`, and `determine-retention-obligation` is the only guard against deleting a VM that must be held. |
| C-03 | lc-add/remove-compute-resources | vCPU and vMemory ANs | A request may change CPU only, memory only, or both. |
| C-04 | lc-add/remove-compute-resources | `an-start-vm` | Only if a memory change powered the VM off and it was running before. |
| C-05 | lc-add/remove-compute-resources | `suppress-monitoring-alerts` | Only when memory changes (offline). |
| C-06 | lc-add/remove-compute-resources | `validate-license-compliance` | Only where licensing is core-based. |
| C-07 | lc-provision-*, lc-decommission-vm | CNAME create/delete | Create only if an alias is requested; delete only if one exists. |
| C-08 | lc-decommission-vm | `an-delete-volume` | Only if data volumes were added. |
| C-09 | lc-provision-linux-vm, lc-decommission-vm | `register-linux-subscription`, `release-os-license` | Depends on distribution / license model. |
| C-10 | lc-an-detach-volume | `unmount-guest-filesystem` | Only if the guest is running. |
| C-11 | lc-an-release-ipv4-address | Address no longer in use | Satisfied by *either* `delete-vm` *or* `an-detach-vnetwork`. This is a disjunction and is not declared. |
| C-12 | lc-an-allocate-ipv4-address, lc-an-attach-vnetwork | Allocated address must belong to the subnet of the attached segment | A cross-node consistency constraint. |
| C-13 | all | Dependencies may be satisfied by existing state | Present-or-satisfied semantics are not stated in the schema. |
| C-14 | lc-expand-storage | `an-expand-volume` vs `expand-system-disk`* | Depends on which mounted volume is targeted (A12, A17). Exactly one applies per volume. |

## 7. Engineering assumptions

| ID | Assumption |
|---|---|
| AS-00 | *(r2, from G3)* Every state recorded in the CMDB must be the outcome of a modeled service realization. Applied as an authoring rule; all cards were re-checked against it. |
| AS-01 | Network segments pre-exist. The obligation is selecting the segment, not creating it. |
| AS-02 | A built VM is delivered powered on. |
| AS-03 | VM deletion removes its network attachments, so `an-detach-vnetwork` is not separately required. |
| AS-04 | A VM must be powered off before deletion. |
| AS-05 | Change management attaches to consumable SNs, not to ANs. |
| AS-06 | T-shirt templates have CPU hot-plug enabled (needed for A4). |
| AS-07 | Domain join applies to Linux as well as Windows (A9 "all of them"). |
| AS-08 | CNAMEs are created only on request. |
| AS-09 | Instantiation artifacts destroyed with the VM need no explicit reversal. |
| AS-10 | An A record requires an IPAM-allocated address (consistent with A5). |
| AS-11 | `update-cmdb-ci` is distinct from `register-cmdb-ci` and `retire-cmdb-ci`. |
| AS-12 | ITIL alignment (A15) implies change closure as well as approval. |

## 8. Observations on node classifications

The classifications were not changed. These are observations only.

1. `create-vm` and `delete-vm` are ANs but lack the `an-` prefix used by the other 21 ANs.
2. `an-install-windows` and `an-install-linux` describe a build method the enterprise does not use (A1). The AN classification is plausible, but no consuming card references them.
3. The six consumable SNs have no structural decomposition and no structural link to the domain hierarchies. All of their knowledge comes from their Lifecycle Cards.
4. `create-vm` is classified atomic, but under A1/A8 it is a template clone. In many platforms that operation bundles guest customization. Atomicity holds only if customization remains a separate capability, which is how `customize-guest-os` is declared here.
5. `power-management` could plausibly be independently consumable (for example a restart service), but it isn't represented in the intents (U-09).
6. `an-attach-volume`, `an-detach-vnetwork`, `an-install-windows`, `an-install-linux` and all grouping SNs are not referenced by any Lifecycle Card. Per §6.5 this is not a deficiency.
7. The `dns` group has no PTR capability, and `ipam` has no IPv6 capability. PTR is required (A9). IPv6 was not raised and is out of scope.
8. There is no capability to create a network segment (`vnetwork` contains attachment only). This is acceptable under AS-01.

## 9. Outstanding automation bindings

All 23 ANs have `automation_name` and `automation_id` set to `null`. **Binding status: pending** until the automation-binding phase. These AN records are provisional realization assertions.

`create-vm`, `delete-vm`, `an-increase-vcpu`, `an-decrease-vcpu`, `an-increase-vmemory`, `an-decrease-vmemory`, `an-start-vm`, `an-stop-vm`, `an-create-volume`, `an-delete-volume`, `an-expand-volume`, `an-attach-volume`, `an-detach-volume`, `an-attach-vnetwork`, `an-detach-vnetwork`, `an-install-windows`, `an-install-linux`, `an-create-a-record`, `an-delete-a-record`, `an-create-cname-record`, `an-delete-cname-record`, `an-allocate-ipv4-address`, `an-release-ipv4-address`.

The 32 proposed capabilities cannot be bound until they are captured as nodes.

## 10. Unresolved questions

| ID | Question | Affects |
|---|---|---|
| U-01 | **Resolved (A17):** in scope, via unmodeled `expand-system-disk`. | lc-expand-storage |
| U-02 | **Resolved (A16, G3):** the hold is a Significant Change recorded as a new CMDB state, realized by a separate service (§5.1). | hold-vm |
| U-03 | **Partially resolved (A19):** CMDB activities are their own services. *Interpretation:* final back-out of a held VM is realized by `decommission-vm`, consuming CMDB state services. That interpretation is not SME-confirmed. | lc-decommission-vm |
| U-04 | When is a CNAME required? (narrowed out of Q05; AS-08) | lc-provision-*, lc-decommission-vm |
| U-05 | Do domain join and subscription registration apply to all Linux distributions? | lc-provision-linux-vm |
| U-06 | Does Windows licensing require explicit release at decommission? | lc-decommission-vm |
| U-07 | A4 allows online vCPU removal, but many guest OSes (Windows in particular) do not support CPU hot-remove. The A4 instruction is preserved; the engineering concern stands. | lc-an-decrease-vcpu |
| U-08 | Is monitoring changed for a held, powered-off VM? Unchanged monitoring would alarm, but A7 says "no other changes". | hold-vm |
| U-09 | Are any grouping SNs (for example `power-management`) independently consumable? | grouping SNs |
| U-10 | **Resolved (A18):** yes, via `perform-final-backup`*. Retention period is not captured. | lc-decommission-vm |
| U-11 | Realization knowledge for the unused OS-install path (media, unattended configuration) was not assessed. | lc-an-install-* |
| U-12 | Does ITIL alignment require post-implementation review in addition to closure? | consumable SNs |

## 11. Schema and architectural limitations

1. **No conditional dependencies** (C-03 to C-10).
2. **No modes or branches** within one card (C-02). This is the most consequential limitation, because the default card is destructive.
3. **No disjunction** ("either A or B satisfies") (C-11).
4. **No parameters**: template, segment, sizes and target volume cannot be referenced (C-01, C-12).
5. **No cross-node consistency constraints** (C-12).
6. **No declaration of build/reversal pairing.** The back-out principle is enforced only by authoring discipline.
7. **No marker for proposed vs modeled identifiers.** This relies on resolution failure (A10).
8. **No dependency semantics field**: "must execute" and "must be present or satisfied" look the same (C-13).
9. **No obligation typing** (instantiation vs per-change vs state-maintenance).
10. **No per-dependency provenance.** Basis tags exist only in this report.

## 12. Revision log

**r1 → r2** (after Q16–Q19 and SME guidance G3). r1 assertions are preserved in this log. Each change is listed with its rationale.

| Card | Change | Rationale |
|---|---|---|
| lc-add-compute-resources | + `read-cmdb-ci-state`* | A16/A19: the CMDB is the State DB; modifications start from recorded state |
| lc-remove-compute-resources | + `read-cmdb-ci-state`* | Same |
| lc-expand-storage | + `read-cmdb-ci-state`*, + `expand-system-disk`* | A17: any mounted volume is in scope; A12: the boot disk needs a different capability |
| lc-decommission-vm | + `perform-final-backup`* | A18 |
| lc-decommission-vm | Semantics narrowed from "delete mode of two" to "deletion only" | G3: hold is a separate service realization (`hold-vm`, §5.1) |
| (report) | C-02 revised; U-01, U-02, U-10 resolved; U-03 partially resolved | A16–A19, G3 |

No dependency was removed. No change was made to fit validation.
