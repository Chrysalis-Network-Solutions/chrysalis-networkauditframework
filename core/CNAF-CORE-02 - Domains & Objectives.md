# CNAF-CORE-02 — Domains & Objectives

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-CORE-02
- **Family / Level:** CORE / Level 1 (Core Documentation)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01`, `CNAF-CORE-07`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Taxonomic Authority
`CNAF-CORE-02` defines the canonical domain taxonomy and conceptual objectives governing V1 network evaluations under Chrysalis NetAudit Framework (CNAF). It establishes structural boundaries without prescribing vendor commands, tool-specific checklists, or automated scoring formulas.

## 2. Conceptual Objectives (`OBJ-01`–`OBJ-08`)
V1 evaluations organize audit intent around eight conceptual objectives (operationalized in `METH` and `TC`; external frameworks are cited strictly as informational context, not compliance or certification):
1. **Discovery & Topology Integrity (`OBJ-01`):** Asset, path, service, and boundary identification (informative context: NIST CSF 2.0 `Identify`).
2. **Connectivity & Reachability (`OBJ-02`):** End-to-end reachability, routing consistency, and segmentation behavior.
3. **Performance & Throughput (`OBJ-03`):** Capacity, latency, jitter, and loss under declared conditions (informative context: ITU-T Y.1540).
4. **Stability & Resilience (`OBJ-04`):** Continuity, failover, recovery, and behavior under fault or degradation (informative context: NIST CSF 2.0 `Recover`).
5. **Traffic & Behavior Characterization (`OBJ-05`):** Flow patterns, protocol usage, anomalies, and baseline deviations (informative context: PNA/NSM/SIEM practices; NIST CSF 2.0 `Detect`).
6. **QoS & Service Delivery (`OBJ-06`):** Prioritization, queuing, and service-level alignment (informative context: ITU-T Y.1540, Y.1541, Y.1545).
7. **Controlled Stress & Capacity Limits (`OBJ-07`):** Bounded load testing subject to explicit authorization and rollback rules.
8. **Security Posture & Configuration Integrity (`OBJ-08`):** Exposure, policy alignment, hardening baselines, and logging/monitoring readiness (informative context: NIST CSF 2.0 `Govern`/`Protect`/`Detect`; detailed mappings belong in `REF` / informative crosswalks).

## 3. Canonical Evaluation Domains (V1)
V1 defines nine domain codes (detailed specifications belong in `CNAF-DOM-*`):
- `DISC` — Discovery & Inventory
- `WAN` — Wide Area & Edge Connectivity
- `LAN` — Local Area & Switching/Routing Fabric
- `STB` — Stability, Redundancy & Resilience
- `TRF` — Traffic Analysis & Flow Characterization
- `QOS` — Quality of Service & Traffic Management
- `STR` — Controlled Stress & Load Validation
- `SEC` — Network Security Posture (informative context: NIST CSF 2.0 & PNA; not offensive pentesting)
- `CONF` — Configuration & Policy Integrity

## 4. Mapping Rules (1:N Cross-Cutting Alignment)
- Domains and objectives do **not** require a strict 1:1 bijection; cross-cutting `1:N` mappings are permitted and must be declared in the audit scope.
- `SEC` and `CONF` may inform multiple objectives (e.g., `OBJ-01`, `OBJ-02`, `OBJ-04`, `OBJ-08`), while remaining subordinate to `CNAF-CORE-01` invariants.
- `STR` is strictly conditional: if authorization, safety windows, or rollback controls are absent, `STR` is excluded or marked `Not Tested`—never converted into an unverified `Deficiency` or `Critical` finding.
- Declaring a subset of domains for a specialized audit is valid provided scope limitations and omitted domains are explicitly stated.

## 5. Boundaries and Non-Substitution
- Domains evaluate services, architecture, policies, and operational conditions—not isolated device exports alone.
- `SEC` does not convert CNAF into an offensive penetration testing methodology, incident response playbook, or forensic investigation standard.
- External standards and frameworks (e.g., ITU-T, ISO, IEEE, NIST CSF 2.0, PNA/NSM/SIEM practices) serve as informational context and crosswalks (expanded in `REF`), not certification claims.

## 6. Change Control Rule
Any addition, removal, or semantic redefinition of a domain code or objective requires formal change control under `VERSIONING.md` (and lexical synchronization with `CNAF-CORE-07`).