# POC-05 model review

## Complete SM-DAG

Each top-level entry is independent. Indentation shows structural
decomposition. The six consumer-facing SNs have no structural edges.

```text
Provision Windows VM (SN)
Provision Linux VM (SN)
Add Compute Resources (SN)
Remove Compute Resources (SN)
Expand Storage (SN)
Decommission VM (SN)

Compute (SN)
├── Create VM (AN)
├── Delete VM (AN)
├── Configure VM (SN)
│   ├── Configure vCPU (SN)
│   │   ├── Increase vCPU (AN)
│   │   └── Decrease vCPU (AN)
│   └── Configure vMemory (SN)
│       ├── Increase vMemory (AN)
│       └── Decrease vMemory (AN)
└── Power Management (SN)
    ├── Start VM (AN)
    └── Stop VM (AN)

Storage (SN)
└── vStorage (SN)
    └── Virtual Volume (SN)
        ├── Create Volume (AN)
        ├── Delete Volume (AN)
        ├── Expand Volume (AN)
        └── Volume Attachment (SN)
            ├── Attach Volume (AN)
            └── Detach Volume (AN)

Network (SN)
└── vNetwork (SN)
    └── Network Attachment (SN)
        ├── Attach vNetwork (AN)
        └── Detach vNetwork (AN)

Operating System (SN)
├── Windows (SN)
│   └── Install Windows (AN)
└── Linux (SN)
    └── Install Linux (AN)

DNS (SN)
├── Create A Record (AN)
├── Delete A Record (AN)
├── Create CNAME Record (AN)
└── Delete CNAME Record (AN)

IPAM (SN)
├── Allocate IPv4 Address (AN)
└── Release IPv4 Address (AN)
```

## Changes from the initial draft

| Area | Change and identity disposition |
| --- | --- |
| Compute | Reclassified Create VM and Delete VM as ANs while retaining `create-vm`, `delete-vm` and their LC IDs. Replaced the broader `virtual-machine` node with `configure-vm`, a new configuration-specific SN. Replaced `an-vcpu` and `an-vmemory` with Configure vCPU and Configure vMemory SNs and their four explicit increase/decrease ANs. Added Power Management, Start VM and Stop VM. Removed Destination as a node and deferred Special Services. |
| Storage | Removed Volume Size and Volume Type as nodes. Added Create Volume, Delete Volume, Expand Volume, Volume Attachment, Attach Volume and Detach Volume. |
| Network | Added Network Attachment, Attach vNetwork and Detach vNetwork. |
| Operating System | Retained the independent hierarchy and added Install Windows and Install Linux. |
| DNS, IPAM and consumer entry points | Preserved nodes, identities and relationships. The six intent records retain their existing targets. |

The revision adds 21 identities and retires seven. The two reclassifications
reuse their identities. Every added node has a new `lc-<node_id>` stub and
every retired node's stub is removed from the active dataset. The prior
dataset remains available in Git history.

## Provisional capabilities and assumptions

- Start VM, Stop VM, Install Windows and Install Linux are provisional.
- Destination, volume size and type, and OS version, edition and distribution
  are parameters. Their contract definitions are future work.
- Required virtual networks already exist. Network provisioning and volume
  shrinkage are outside this experiment. Volume creation and attachment are
  distinct capabilities.
- The six consumer SNs are intended entry points. Their contracts and
  independently authored LC dependencies are future work.

## Open architectural questions

1. Reconcile Document 02's AN terminality language with Documents 03–05,
   which allow AN LCs to declare dependencies. All modeled ANs are
   structurally terminal.
2. Determine how to evaluate complete realization closure and terminal-path
   requirements for consumer SNs with only LC dependencies.
3. Clarify where functional decomposition ends and explicit selection of
   realization obligations begins. Document 02 treats structural edges as
   dependencies. The draft uses some edges to capture meaningful functional
   relationships whose request-specific realization remains unresolved.
4. Determine how compilation should interpret a dependency on an SN with
   distinct or mutually exclusive children. Configure vCPU contains both
   Increase vCPU and Decrease vCPU. That grouping alone leaves selection
   unresolved and should not be read as a request to perform both. The same
   issue arises for other paired capabilities. Review this tension with
   decomposition closure before compiling the fixture.
