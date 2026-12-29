# CNAF-CORE-05 — Governance & Control

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-CORE-05
- **Family / Level:** CORE / Level 1 (Core Documentation)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01`, `CNAF-CORE-04`, `CNAF-CORE-07`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Centralized Authority
`CNAF-CORE-05` establishes the centralized governance, role responsibilities, change control workflow, lifecycle states, and version integrity rules for Chrysalis NetAudit Framework (CNAF) V1. Chrysalis Network Solutions retains governance authority over framework direction, taxonomy, licensing, and official releases.

## 2. Roles and Responsibilities
V1 defines the following functional roles (a single person may hold multiple roles during early stages)[cite: 2]:
- **Framework Owner:** Overall titular authority and strategic direction[cite: 2].
- **Framework Maintainer:** Documentation administration, nomenclature integrity, and release packaging[cite: 2].
- **Methodology Reviewer:** Verification of methodological consistency and invariant alignment[cite: 2].
- **Technical Reviewer:** Technical review of domains, test cases, and reference procedures[cite: 2].
- **Auditor / Practitioner:** Application of CNAF in evaluations under declared scope and authorization[cite: 2].

## 3. Lifecycle States and Maturity Separation
Document lifecycle states and procedure maturity are distinct axes and must never be conflated:
- **Document states:** `Draft`, `Under Review`, `Approved`, `Published`, `Superseded`, `Deprecated` (*Approved* ≠ *Published*).
- **Technical Procedure (`TP`) maturity:** `Documented`, `Technically Reviewed`, `Operationally Validated`[cite: 1, 2].
- A documented or technically reviewed procedure must not be represented as operationally validated without recorded execution evidence[cite: 2].

## 4. Versioning and Change Control
- **Versioning scheme:** Semantic versioning (`MAJOR.MINOR.PATCH`) adapted to documentation artifacts as defined in `VERSIONING.md`[cite: 1, 2].
- **Change categories:** Editorial Change, Technical Correction, Methodological Change, Structural Change, Expansion, and Deprecation[cite: 2].
- **Change workflow:** Change Proposal → Technical Review → Impact Assessment → Approval → Implementation → Validation → Release[cite: 2].
- Incompatible changes to invariants, traceability, or canonical terminology require formal version escalation and synchronization with `CNAF-CORE-07`[cite: 1, 2].

## 5. Distribution, Integrity, and Non-Endorsement
- **Canonical publication:** Official releases are anchored via immutable tags and integrity checksums (e.g., SHA-256), with non-editable references in official channels[cite: 1].
- **Attribution & fork hygiene:** Citations and derivatives must preserve attribution, record the exact CNAF version used, and avoid presenting unapproved forks as official Chrysalis publications[cite: 1].
- **Non-endorsement & separation:** Community adoption does not confer Chrysalis endorsement, certification, or sponsorship; commercial terms, expert-witness credentials, and independent tools remain outside normative `CORE` governance[cite: 1, 2].