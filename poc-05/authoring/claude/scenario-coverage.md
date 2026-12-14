# Scenario Coverage Assessment — OpenIPERA POC-05

This assesses whether the captured service knowledge is enough to express each scenario's realization requirements. It is not a workflow or a Service Object Graph. Identifiers marked `*` are proposed (unmodeled). C-, U- and AS- references point to `lc-authoring-report.md`.

## Overview

| ID | Outcome | Lifecycle Card complete? | Captured in SM-DAG? | Verdict |
|---|---|---|---|---|
| T01 | Build a Windows VM | Yes | 6 of 19 dependencies modeled | **Insufficient**: operational readiness not captured |
| T02 | Build a Linux VM | Yes | 6 of 18 modeled | **Insufficient**: as T01 |
| T03 | Add CPU and memory | Yes | 3 of 9 modeled | **Partial**: resource change captured; governance and state not |
| T04 | Remove CPU and memory | Yes | 3 of 9 modeled | **Partial**: as T03, plus a guest-support concern |
| T05 | Expand storage | Yes | 1 of 7 modeled | **Partial**: disk growth captured; guest usability and governance not |
| T06 | Decommission a VM | Deletion: yes. Hold: no card possible (`hold-vm` unmodeled) | 6 of 18 modeled | **Insufficient**: reversals and the hold service not captured; the intent cannot route to hold |

"Lifecycle Card complete" means the card declares everything the engineer requires (G1). "Captured" means the dependency resolves to a modeled node.

---

## T01: Build a Windows VM (`provision-windows-vm`)

**Captured knowledge:**
- Template clone delivering the VM, OS and boot disk (`create-vm`)
- Network attachment (`an-attach-vnetwork`)
- Static IPv4 address (`an-allocate-ipv4-address`)
- Forward DNS (`an-create-a-record`)
- Optional alias (`an-create-cname-record`)
- Delivered running (`an-start-vm`)

**Gaps (Requires Service Knowledge Capture):**
- Change management: `obtain-change-approval`*, `close-change-request`*
- Template selection: `select-vm-template`*
- Capacity: `validate-compute-capacity`*, `validate-storage-capacity`*
- Network segment selection: `select-vnetwork-segment`*
- Guest identity: `customize-guest-os`*, `generalize-windows-guest`*
- Licensing: `activate-windows-license`*
- Reverse DNS: `create-ptr-record`*
- Directory: `join-directory-domain`*
- Operational enrollment: `register-cmdb-ci`*, `enroll-monitoring`*, `enroll-backup`*, `enroll-endpoint-security`*
- Baselines: `apply-patch-baseline`*, `apply-hardening-baseline`*

**Conditional / ambiguous:**
- Template chosen by OS and size parameter (C-01)
- CNAME only if requested (C-07)
- The allocated address must match the segment's subnet (C-12)

**Other limitations:** The model can produce a running, addressed, DNS-resolvable VM, but not one that is governed, identifiable, protected or supportable. Every A9 obligation is unmodeled.

## T02: Build a Linux VM (`provision-linux-vm`)

**Captured knowledge:** Same as T01.

**Gaps:**
- Same as T01, except for the Windows-specific items
- `register-linux-subscription`* replaces Windows activation

**Conditional / ambiguous:**
- Same as T01
- Subscription registration depends on the distribution (C-09)
- Linux domain join applicability (AS-07, U-05)

**Other limitations:** Same as T01.

## T03: Add CPU and memory (`add-compute-resources`)

**Captured knowledge:**
- `an-increase-vcpu` (online)
- `an-increase-vmemory`, which depends on `an-stop-vm` (offline, A4)
- `an-start-vm` to restore service

**Gaps:**
- `obtain-change-approval`*, `close-change-request`*
- `read-cmdb-ci-state`* (r2)
- `validate-compute-capacity`* (declared via the increase ANs)
- `update-cmdb-ci`*
- `suppress-monitoring-alerts`*
- `validate-license-compliance`*

**Conditional / ambiguous:**
- CPU only, memory only, or both (C-03)
- Restart only if the VM was powered off for a memory change and was running before (C-04)
- Alert suppression only for memory changes (C-05)
- Licensing check depends on the license model (C-06)

**Other limitations:**
- No parameter for target sizes
- A resized VM no longer matches a T-shirt size. Whether that matters downstream is not captured.

## T04: Remove CPU and memory (`remove-compute-resources`)

**Captured knowledge:**
- `an-decrease-vcpu` (online)
- `an-decrease-vmemory`, which depends on `an-stop-vm`
- `an-start-vm`

**Gaps:**
- `obtain-change-approval`*, `close-change-request`*
- `read-cmdb-ci-state`* (r2)
- `update-cmdb-ci`*
- `suppress-monitoring-alerts`*
- `validate-license-compliance`*

**Conditional / ambiguous:** Same as T03.

**Other limitations:**
- Online vCPU removal is unsupported by many guest OSes (U-07). The SME's A4 instruction is preserved, but realization may fail for some guests.
- No capability validates that the workload fits the reduced resources.

## T05: Expand storage (`expand-storage`)

**Captured knowledge:**
- `an-expand-volume` (grow an existing data volume, A3), which depends on `validate-storage-capacity`*

**Gaps:**
- `expand-system-disk`* for the boot/system disk (A17, r2)
- `read-cmdb-ci-state`* (r2)
- `extend-guest-filesystem`*. Without it, the consumer gets no usable capacity.
- `obtain-change-approval`*, `close-change-request`*
- `update-cmdb-ci`*

**Conditional / ambiguous:**
- Any mounted volume is in scope (A17). Data volumes use `an-expand-volume`; the boot disk needs `expand-system-disk`* (A12). Which applies depends on the target (C-14).

**Other limitations:** No parameter identifies the target volume or new size.

## T06: Decommission a VM (`decommission-vm`)

**Captured knowledge:**
- `an-stop-vm`
- `delete-vm`
- `an-delete-volume` (which depends on `an-detach-volume`)
- `an-release-ipv4-address` (which depends on `an-delete-a-record`)
- `an-delete-a-record`
- `an-delete-cname-record`

**Gaps:**
- `obtain-change-approval`*, `close-change-request`*
- `determine-retention-obligation`*
- `read-cmdb-ci-state`*
- `perform-final-backup`* (A18, r2)
- `delete-ptr-record`*
- `remove-directory-computer-object`*
- `release-os-license`*
- `unenroll-monitoring`*, `unenroll-backup`*, `unenroll-endpoint-security`*
- `retire-cmdb-ci`*
- `unmount-guest-filesystem`* (declared via volume detach; satisfied when the VM is powered off)

**Conditional / ambiguous:**
- **Delete vs hold (C-02, high risk, revised r2).** Holding is a separate service realization (G3): a proposed `hold-vm`, requiring change approval, retention determination, CMDB state read and update, and `an-stop-vm`. The model has no such service, and T06 routes only to `decommission-vm`. `determine-retention-obligation`* is the only guard against wrongly deleting a VM that must be held.
- Volume and CNAME reversals apply only if they exist (C-07, C-08)
- Licence release depends on OS (C-09, U-06)
- IP release is satisfied by either VM deletion or NIC detach (C-11)

**Other limitations / unresolved:**
- The final back-out of a held VM is assumed to be `decommission-vm` consuming CMDB services (U-03, interpretation)
- Monitoring of a held VM (U-08)
- Final backup retention period not captured

---

## Cross-scenario findings

1. **Modeled knowledge covers the hypervisor, IP and DNS layer well.** For every scenario, the infrastructure primitives exist.
2. **No enterprise process or operational-readiness knowledge is modeled.** Change management, the CMDB (the State DB, a service domain in its own right per A19) and enrollments are mandatory (A9, A15, A16), and they account for most of the gaps.
3. **The back-out principle holds for every modeled build obligation.** Each one has a modeled reversal. Each unmodeled build obligation has an equally unmodeled reversal.
4. **Parameters and conditions are unrepresentable.** Every scenario has at least one requirement that can't be expressed (template choice, sizing, mode, existence of a resource).
