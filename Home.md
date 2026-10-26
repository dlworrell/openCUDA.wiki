Execution board: https://github.com/dlworrell/openCUDA/issues/44

Project log: https://github.com/dlworrell/openCUDA/discussions/45

# openCUDA: purpose, local work and delivery phases

**Current work gate: Phase 2 of 5 — Engineering foundation.**
Current phase is the first gate still requiring evidence. Implemented capabilities beyond that gate remain recorded in the source; this is not a percentage-of-code estimate or a new AES certification.

## Purpose and authority

Develops an explicit compatibility framework for legacy CUDA hardware without spoofing hardware capability or hiding unsupported semantics.

Owner repository: [dlworrell/openCUDA](https://github.com/dlworrell/openCUDA). Catylist inventory class: **experimental**. Repository code/specifications/ADRs remain authoritative; Wiki and Discussions are coordination views.
Purpose source: [README at the inspected revision](https://github.com/dlworrell/openCUDA/blob/1af2228d9880f1d31f1a6833041d6621830f9cad/README.md), Git blob `95c9842a9df2c4b41fabdfd3bcf134e60dfeb7bf`.

## Phase graph

```mermaid
flowchart LR
  P1["1. Purpose and scope"]
  P2["2. Engineering foundation"]
  P3["3. Bounded implementation"]
  P4["4. Verification and recovery"]
  P5["5. Release and operation"]
  P1 --> P2 --> P3 --> P4 --> P5
  classDef done fill:#d7f5dd,stroke:#257d3e
  class P1 done
  classDef active fill:#fff1b8,stroke:#9d6b00
  class P2 active
```

## Phase exit evidence

| Phase | Evidence needed to clear the gate | Current disposition |
|---|---|---|
| 1. Purpose and scope | Source-backed purpose, ownership, bounded scope and unresolved mission decisions recorded | Observed in the linked source |
| 2. Engineering foundation | Repository identity/manifest, adopted applicability, verified publication, useful CI and traceable local work | Open: reconcile the repository-specific gaps below |
| 3. Bounded implementation | One supported vertical slice and reproducible build/use contract | Retain existing implementations; reconcile the selected slice's evidence |
| 4. Verification and recovery | Functional/negative/security evidence, provenance and restore/rollback exercise | Open until exact-subject evidence is linked |
| 5. Release and operation | Owning release decision, supported limits and durable operating documentation | Not inferred from a passing build or this planning record |

## Next bounded work

- [ ] **1. Reproduce one CPU/mock capability-protocol fixture and an explicit unsupported-feature rejection.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **2. Map the pinned R470 patch-source and ordered manifest to one checksum/apply fixture without redistributing unlicensed bodies.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **3. Reconcile the existing lab-runner isolation and thermal/energy issues with their hardware evidence prerequisites; do not enroll a public runner.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

## Existing repository work

- [#41: Measure thermal behavior and optimize energy cost-to-solution](https://github.com/dlworrell/openCUDA/issues/41) — retain this issue and its acceptance criteria.
- [#38: Research hardware: Characterize Tesla K80 cooling options and HP 489848-001 / 532149-001 fan control](https://github.com/dlworrell/openCUDA/issues/38) — retain this issue and its acceptance criteria.
- [#36: Preservation: Archive HP ProLiant DL380p Gen8 firmware, drivers, utilities, and platform documentation](https://github.com/dlworrell/openCUDA/issues/36) — retain this issue and its acceptance criteria.
- [#34: Implement and validate the NVIDIA R470 Linux kernel-compatibility patch series](https://github.com/dlworrell/openCUDA/issues/34) — retain this issue and its acceptance criteria.
- [#33: Preservation: Crawl and inventory Cubix software, firmware, manuals, specifications, and support assets](https://github.com/dlworrell/openCUDA/issues/33) — retain this issue and its acceptance criteria.
- [#32: Research: Determine Cubix Corporation operating status and preserve Xpander support assets](https://github.com/dlworrell/openCUDA/issues/32) — retain this issue and its acceptance criteria.
- [#31: Research: Define explicit openCUDA memory residency and transfer semantics instead of transparent UVM emulation](https://github.com/dlworrell/openCUDA/issues/31) — retain this issue and its acceptance criteria.
- [#30: Research: Prototype CUDA Driver API interposition as a tracing and compatibility-probe layer](https://github.com/dlworrell/openCUDA/issues/30) — retain this issue and its acceptance criteria.
- [#29: Research: Define safe PTX generic-address-space lowering rules for Kepler](https://github.com/dlworrell/openCUDA/issues/29) — retain this issue and its acceptance criteria.
- [#28: Research: Establish a semantically restricted PTX lowering laboratory for sm_37](https://github.com/dlworrell/openCUDA/issues/28) — retain this issue and its acceptance criteria.
- [#27: Research: Characterize native CUDA Graph support on Tesla K80 / R470 / CUDA 11.x](https://github.com/dlworrell/openCUDA/issues/27) — retain this issue and its acceptance criteria.
- [#26: RFC: Bound the openCUDA compatibility model around truthful hardware capability and explicit lowering](https://github.com/dlworrell/openCUDA/issues/26) — retain this issue and its acceptance criteria.
- [#6: Enable GitHub Discussions and provision the category/forum inventory](https://github.com/dlworrell/openCUDA/issues/6) — retain this issue and its acceptance criteria.
- [#4: Enforce governance roles with repository protections and granular GitHub access](https://github.com/dlworrell/openCUDA/issues/4) — retain this issue and its acceptance criteria.

## Coordination and updates

Use Issues for executable tasks and defects; use Discussions for purpose clarification, decisions under review and progress explanations; use the Wiki as the maintained navigation and evidence index. Link existing specifications and ADRs instead of copying competing normative text.
Update this record after a verified source change, not merely after a chat claim. Record the exact PR/merge, test or artifact, current phase and next work gate. Preserve human-owned priorities and historical source links.
Donovan reviews/approves from iOS. Agents produce verified commits and complete authorized merges. No desktop, Working Copy or second signing pass is a dependency for agent-created work.

PM method: the requested Dropbox Senior Project Manager prompt, applied to the repository's actual stack and source. Its website-specific framework examples are not imposed on these projects.
