# SME Consultation Record — OpenIPERA POC-05

Lifecycle Card authoring exercise. Questions and SME responses are preserved as originally exchanged. Where a question was later narrowed, revised or withdrawn, the original text is kept and the change is recorded alongside it rather than rewritten.

## Allowance accounting

| Event | Effect | Remaining |
|---|---|---|
| Q01–Q08 asked | −8 | 12 |
| SME noted Q02 was two questions in one; self-charged as 2 | −1 | 11 |
| Q03–Q08 narrowed to single questions before being answered (withdrawn parts not asked) | 0 | 11 |
| Q09 (initially framed as "the rest of A6"; SME challenged; counted) | −1 | 10 |
| Q10 | −1 | 9 |
| Q11–Q14 | −4 | 5 |
| Q13 noted by SME as two questions; SME waived the extra charge | 0 | 5 |
| Q15, Q16, Q17 asked | −3 | 2 |
| Q16, Q17 withdrawn unanswered; Q15 revised to a single question after SME guidance | +2 | 4 |
| Q16–Q19 (second set) asked | −4 | 0 |
| **Total charged** | **20** | **0** |

Because Q02 was charged twice, the final numbered question is Q19. No Q20 exists.

---

## Q01

**Question as asked:** How does this enterprise deliver the operating system on a new VM? Is it installed onto a blank VM, as `an-install-windows` and `an-install-linux` suggest, or cloned from a prepared template or image, so that `create-vm` effectively delivers the OS? If both methods are used, what decides which one?

**Reason:** The model contains both `create-vm` and OS-install Atomic Nodes. The build method determines which are realization obligations for T01/T02.

**SME response (A1):** "Great question. We have "T-shirt sized" VM templates, so all come from templates. a parameter should direct which template is used."

**Affected:** `lc-provision-windows-vm`, `lc-provision-linux-vm`, `lc-create-vm`, `lc-an-install-windows`, `lc-an-install-linux`.

**Decision:** `create-vm` is a template clone. The install ANs are not build dependencies. Template selection is required but not modeled (`select-vm-template`). Template choice is parameter-driven, which the schema cannot express.

## Q02 (counted as 2)

**Question as asked:** How is a VM's disk lifecycle tied to the VM itself? Does `create-vm` create the boot or system disk on its own, or is every disk (boot disk included) a separate virtual volume that's created and attached? And when a VM is deleted, are its attached volumes destroyed with it or kept until deleted explicitly?

**Reason:** To determine whether volume ANs are build/decommission obligations.

**SME response (A2):** "Another great question. It seems to be this is answered in A1 since we use templates. But do you realize you actually asked 2 questions in 1?"

**Affected:** `lc-create-vm`, `lc-provision-*`, `lc-an-create-volume`, `lc-an-attach-volume`, `lc-delete-vm`, `lc-decommission-vm`.

**Decision:** The boot/system disk is delivered by the template clone. Volume create/attach ANs apply to data disks only and are not build dependencies. The deletion half was left unresolved at this point and was later resolved by the Freebie (below). Charged as two questions because of the compound form.

## Freebie (not counted)

**SME statement:** "ok, I'll give you a freebie: When any VM is decommissioned ALL services needed to realize infrastructure are "backed out". Does this help"

**Affected:** `lc-decommission-vm`, and every reversal AN.

**Decision:** Decommission is the complete reversal of the build. Every build obligation implies a reversal that `decommission-vm` depends on, including the reversals of unmodeled build obligations. Data volumes are deleted explicitly (`an-delete-volume`). This resolved the deletion half of Q02.

## Q03

**Question as originally asked:** What does "Expand storage for a VM" (T05) mean here: growing an existing volume, adding a new volume, or either one depending on the request? Is extending the partition and file system inside the guest OS part of what the consumer expects to be delivered?

**Narrowed before answer to:** For T05, does "expand storage" mean growing an existing volume, adding a new volume, or either? *(Guest file-system part withdrawn.)*

**SME response (A3):** "Expand means grow existing."

**Affected:** `lc-expand-storage`, `lc-an-expand-volume`.

**Decision:** `expand-storage` → `an-expand-volume`. Guest file-system extension was added as an engineering requirement (`extend-guest-filesystem`, not modeled). The basis is general practice, not the SME, because that part of the question was withdrawn.

## Q04

**Question as originally asked:** What is the enterprise policy on changing CPU and memory while a VM is running? Is hot-add enabled as standard? Is hot-remove ever permitted, or must the VM be powered off to reduce resources? Does the answer differ between Windows and Linux?

**Narrowed before answer to:** Under enterprise policy, which CPU and memory changes need the VM to be powered off? *(OS-difference part withdrawn.)*

**SME response (A4):** "Assume CPU changes, add or remove, may be performed online. Assume memory changes, add or remove, must be performed offline"

**Affected:** `lc-an-increase-vcpu`, `lc-an-decrease-vcpu`, `lc-an-increase-vmemory`, `lc-an-decrease-vmemory`, `lc-add-compute-resources`, `lc-remove-compute-resources`.

**Decision:** Memory ANs depend on `an-stop-vm` (attributable to the memory change itself). CPU ANs have no power dependency. The consuming SNs depend on `an-start-vm` to restore service. Engineering concern recorded: guest support for online vCPU *removal* is limited (see report, U-07).

## Q05

**Question as originally asked:** How are IP addresses and DNS names handled for VMs? Does every VM get a static IPv4 address from IPAM, or is DHCP used in some cases? Does every VM get an A record? When, if ever, is a CNAME required?

**Narrowed before answer to:** Does every newly built VM get a static IPv4 address from IPAM? *(A record and CNAME parts withdrawn.)*

**SME response (A5):** "Yes"

**Affected:** `lc-provision-*`, `lc-an-allocate-ipv4-address`, `lc-an-release-ipv4-address`, `lc-decommission-vm`.

**Decision:** `an-allocate-ipv4-address` is required on both build cards. `an-release-ipv4-address` is required on decommission.

## Q06

**Question as asked:** Beyond what's modeled, which obligations does enterprise policy make mandatory before a newly built VM is considered delivered? I'm thinking of things like change approval, CMDB registration, domain join, backup enrollment, monitoring and agent installation, and patching or hardening baselines.

**SME response (A6):** "Very very good question. lets discuss which obligations are currently modeled, then see where we are."

**Decision:** No obligations were confirmed by this answer. I produced an assessment of the modeled build obligations and a list of unmodeled candidates, which led to Q09.

## Q07

**Question as originally asked:** What does enterprise policy require to decommission a VM? Is deletion immediate, or is there a hold period (power off and keep for a set time) before destruction? Are a final backup or archive, approvals, or retirement from the CMDB, monitoring, backup or the directory required?

**Narrowed before answer to:** When a VM is decommissioned, is it deleted straight away or held for a period first? *(Approvals, archive and retirement parts withdrawn.)*

**SME response (A7):** "Ah, another one. You may just get a promotion sooner than I thought. We either delete it outright OR, when requested, we hold a "deleted" VM as "PoweredOff" with no other changes. This is determined through contractual obligations."

**Affected:** `lc-decommission-vm`.

**Decision:** Two mutually exclusive realization modes. The card captures delete mode (the default). Hold mode (`an-stop-vm` only) is recorded as a conditional requirement the schema cannot express, flagged high-risk. `determine-retention-obligation` was added as an unmodeled dependency. Retirement items were later covered by Q09 plus the Freebie. Final backup/archive remains unresolved (U-10).

## Q08

**Question as originally asked:** What does a T-shirt template contain, and what still has to happen after cloning? Is the operating system already in the template (one template per OS and size), or does the template only set CPU, memory and disk? After cloning, what customization is still needed inside the operating system? For example: hostname, generalization and SID reset for Windows, IP configuration, and licensing or activation.

**Narrowed before answer to:** Does each T-shirt template already include the operating system, meaning one template per OS and size? *(Post-clone customization part withdrawn.)*

**SME response (A8):** "Yes."

**Affected:** `lc-create-vm`, `lc-provision-*`, `lc-windows`, `lc-linux`, `lc-an-install-*`.

**Decision:** The OS is delivered by `create-vm`. Post-clone customization was later confirmed as mandatory via Q09.

## Q09

**Question as asked:** From the unmodeled list in my last message, which obligations does enterprise policy make mandatory before a newly built VM counts as delivered?

*(Initially framed as "the rest of A6" without being counted. The SME asked "so, was that a question?". It was acknowledged as a substantive question and counted. A companion request ("do you disagree with my assessments") was withdrawn.)*

**Unmodeled list referenced:** guest OS customization (hostname, IP configuration), template selection, capacity and placement check, PTR record, domain join, OS licensing or activation, CMDB registration, monitoring enrollment, backup enrollment, security agent, patch and hardening baseline, change approval.

**SME response (A9):** "All of them. So, if they are all required and "Build A New VM" depends upon those we should....?"

**Affected:** `lc-provision-windows-vm`, `lc-provision-linux-vm`, `lc-decommission-vm` (reversals), `lc-create-vm`.

**Decision:** All listed obligations are mandatory for a build. Each gets a decommission reversal where applicable.

## SME guidance G1: Lifecycle Cards capture all dependencies (instruction correction, not a question)

**SME statement:** "I need to update you as I made a mistake in your instructions. I as an SME assumed too much, and that is why you are doing this work and not I -- I take shortcuts. So, LifeCycle cards are MEANT to capture dependencies, whether they are already modeled or not. Generally, you will not know if a service has actually been modeled unless you go looking, but what you do know is in order to fully realize infrastructure you must have ALL of the obligations satisfied. So in this case, the LC of the "Build a new VM" SN (thats not its name, but you know which one) MUST define everythinbg that YOU as the engineer require. Does that help?"

**Decision:** Every Lifecycle Card declares all required dependencies, modeled or not. This supersedes the exercise text's instruction to keep unmodeled requirements out of `service_dependencies`.

## Q10

**Question as asked:** How should an unmodeled dependency be written in `service_dependencies`? My proposal is a descriptive kebab-case identifier for the capability (for example `register-cmdb-ci`), used as an unresolved reference that the validator would flag. The authoring report would list each one as a proposed identifier, not a modeled `node_id`. Is that acceptable, or do you want a different convention?

**Reason:** G1 conflicted with the written rules: do not invent a `node_id`, do not add fields, do not invent syntax.

**SME response (A10):** "I find your proposed solution very elegant. Christmas bonus for you!"

**Affected:** All cards with unmodeled dependencies.

**Decision:** Convention adopted. There are 32 proposed identifiers, catalogued in the authoring report.

## Q11

**Question as asked:** Does every newly built VM get a forward DNS (A) record?

**SME response (A11):** "Yes"

**Affected:** `lc-provision-*`, `lc-decommission-vm`.

**Decision:** `an-create-a-record` is required on both build cards. `an-delete-a-record` is required on decommission.

## Q12

**Question as asked:** For T05, can a disk that came with the template clone (the boot or system disk) be grown with the same volume-expansion capability as a data disk?

**SME response (A12):** "No"

**Affected:** `lc-expand-storage`, `lc-an-expand-volume`.

**Decision:** `an-expand-volume` covers data volumes only. Whether boot-disk growth is in T05's scope, and by what capability, is unresolved (U-01).

## Q13 (SME waived double-count)

**Question as asked:** After a VM's contractual hold ends, how is it backed out? A separate decommission request in delete mode, or something else?

**SME response (A13):** "2 questions there, but thats ok. There is a separate request tied to our CMDB that holds current state"

**Affected:** `lc-decommission-vm`.

**Decision:** Back-out depends on CMDB-held current state, so `read-cmdb-ci-state` was added. Whether that "separate request" is `decommission-vm` itself is unresolved (U-03).

## Q14

**Question as asked:** Which of the mandatory obligations from A9 also apply to the modification scenarios, T03 to T05?

**SME response (A14):** "no idea as I do not remember what t03 - 05 are. we will need to go through each one"

**Decision:** Led to Q15–Q17.

## Q15 (original), Q16, Q17

**Q15 as originally asked:** For T03 (adding CPU and memory), which A9 obligations does enterprise policy require?

**Q16 as asked:** For T04 (removing CPU and memory), which A9 obligations does enterprise policy require?

**Q17 as asked:** For T05 (growing a data volume), which A9 obligations does enterprise policy require?

**SME guidance G2 (in place of answers):** "For A9, since we are modeling Services, would you think are instantiation obligations?"

**Decision:** I agreed. A9 items are predominantly instantiation obligations (build only, reversed at decommission). Capacity validation is a per-change resource constraint. CMDB *update* (distinct from registration) follows from A13. Q16 and Q17 were withdrawn unanswered and Q15 was revised to the one point needing enterprise policy.

## Q15 (revised)

**Question as asked:** Does enterprise policy require change approval for modifications to an existing VM (T03, T04 and T05)?

**SME response (A15):** "All changes to infrastructure require a CM process and therefore approvals. CM follows ITIL alignment."

**Affected:** All six consumable SNs.

**Decision:** `obtain-change-approval` and `close-change-request` were added to all six consumable SNs (decommission is also a change).

## Q16 (second set)

**Question as asked:** When a VM is put on contractual hold, is its CMDB record updated to show the hold, or does "no other changes" (A7) cover the CMDB as well?

**SME response:** "Define "Contractual Hold""

**Clarification supplied (not charged):** "Contractual hold" was my shorthand for the A7 outcome in which a decommissioned VM is kept PoweredOff, with no other changes, instead of being deleted. The question was restated as: *When a decommissioned VM is kept PoweredOff instead of being deleted (A7), is its CMDB record updated to show that state, or does "no other changes" include the CMDB?*

**SME response (A16):** "Ah, very good. I believe ITIL would define that as a "Change" and in this case a "Significant Change". I would expect the CMDB to reflect that as a new State. Consider: The CMDB is, for all intents and purposes, our "State DB" for IT Operations and Infrastructure. Given that definition, the decommision and "Hold" is a change in state, is it not?"

**Decision:** The hold is a Significant Change recorded as a new CMDB state. The CMDB is treated as the authoritative State DB. `read-cmdb-ci-state`* was added to T03–T05.

## SME guidance G3

**SME statement:** "To further clarify, in order to put that VM into a "hold" state, wouldnt we have to invoke another service realization run, therefore the "hold" did not magically occur or appear out of nowhere."

**Decision:** Hold is a separate service realization, not a mode of `decommission-vm`. A proposed Service Node `hold-vm` is recorded as missing. `lc-decommission-vm` now represents deletion only. Authoring rule AS-00: every recorded state is the outcome of a modeled service realization.

## Q17

**Question as asked:** Is growing the boot or system disk that came with the template part of the "Expand storage" service (T05)?

**SME response (A17):** "Good question. I would say that "Expand Storage" should be applicable to any currently mounted volumes."

**Decision:** Boot-disk growth is in scope. Combined with A12, it requires the unmodeled `expand-system-disk`*. Resolves U-01.

## Q18

**Question as asked:** Before a VM is deleted at decommission, does policy require a final backup or archive to be kept?

**SME response (A18):** "Another good question. You are full of them. Lets say "Yes""

**Decision:** `perform-final-backup`* added to `lc-decommission-vm`. Resolves U-10, except for the retention period.

## Q19

**Question as asked:** Is the CMDB-tied request that finally backs out a held VM (A13) the same Decommission VM service, or a separate service?

**SME response (A19):** "Oh, all CMDB activities are their own set of services."

**Decision:** CMDB activities are recorded as a missing service domain (recommendation). U-03 is partially resolved. My interpretation, that `decommission-vm` performs the final back-out by consuming CMDB services, is recorded but not SME-confirmed.

---

## Final summary

| Item | Value |
|---|---|
| Total questions charged | 20 (Q01–Q19, with Q02 counted twice) |
| Remaining allowance | 0 |
| Resolved | Q01, Q02, Q03, Q04, Q05, Q07, Q08, Q09, Q10, Q11, Q12, Q15, Q16, Q17, Q18 |
| Partially resolved / leading to follow-up | Q06 (→ Q09), Q13 and Q19 (CMDB services established; final back-out service by interpretation), Q14 (→ G2, Q15) |
| Withdrawn unanswered | Q16, Q17; the narrowed-out parts of Q02–Q09 |
| Unanswered withdrawn parts carried as unresolved | A/CNAME policy (A record later resolved by Q11; CNAME is an assumption), guest-OS differences in hot-plug, final backup/archive at decommission |

**Significant knowledge obtained:**
1. All builds are template clones, with the template chosen by OS and size parameter (A1, A8).
2. Decommission backs out everything that was built (Freebie). Back-out is driven by CMDB current state (A13).
3. Decommission has two contractual modes: delete, or hold powered off (A7).
4. CPU changes are online and memory changes are offline (A4).
5. Every build gets a static IPAM IPv4 address and an A record (A5, A11).
6. A large set of operational-readiness obligations is mandatory but unmodeled (A9).
7. Lifecycle Cards declare all dependencies, modeled or not, using proposed identifiers for unmodeled ones (G1, A10).
8. A9 obligations are instantiation obligations (G2).
9. Every infrastructure change is ITIL change-managed (A15).
10. The CMDB is the operational State DB. A hold is a Significant Change and a separate service realization (A16, G3).
11. Expand Storage covers every mounted volume, including the boot disk (A17).
12. A final backup is required before deletion (A18).
13. CMDB activities are services in their own right (A19).
