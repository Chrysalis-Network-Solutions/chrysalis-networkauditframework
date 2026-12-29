# CNAF-TP-01 — Technical Procedure Specification & Maturity Model

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-TP-01
- **Family / Level:** TP / Level 4 (Technical Procedures)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-07`, `CNAF-METH-01`, `CNAF-EVID-01`, `CNAF-CLS-01`, `CNAF-RPT-01`, `CNAF-DOM-*`, `CNAF-TC-01`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Authority
`CNAF-TP-01` defines how vendor-agnostic and platform-specific technical reference procedures are structured, reviewed, and linked to test cases (`TC`) under Chrysalis NetAudit Framework (CNAF). Methodology always retains authority over tooling and automation.

## 2. Identifier Convention
- **Agnostic baseline:** `CNAF-TP-<DOM>-<NN>` (e.g., `CNAF-TP-DISC-01`).
- **Platform/tool specialization (optional):** `CNAF-TP-<PLAT>-<DOM>-<NN>` (e.g., `MT` MikroTik, `LNX` Linux, `CSC` Cisco, `WRS` Wireshark, `IPF` iperf3), preserving the exact acceptance criteria of the parent `TC`.

## 3. Procedure Maturity vs. Document Lifecycle
Procedure maturity is tracked independently from document publication states (*Approved* ≠ *Published*):
- **Documented:** Steps, parameters, safety boundaries, and expected artifacts are written.
- **Technically Reviewed:** Peer/technical check confirms command neutrality, caveats, and rollback notes.
- **Operationally Validated:** Executed under recorded lab/field pilot conditions with reproducible evidence and documented limitations.

## 4. Mandatory Procedure Fields
1. Target `TC` ID, domain (`DOM`), and permitted access modalities (*Black-box*, *Gray-box*, *White-box*).
2. Authorization & safety gate (non-intrusive precedence, maintenance window, abort/rollback triggers).
3. Preconditions, tool versions, clock/time-sync notes, and baseline inputs.
4. Execution steps and expected raw outputs (`Measurement`).
5. Integrity & custody handoff (`EVID-01`: SHA-256, provenance, caveats).
6. Orthogonal mapping guidance (`CLS-01`: `Verified`, `Observed`, `Inconclusive`, `Not Tested`).

## 5. Seed Procedures (V1 Baseline)
- **`CNAF-TP-DISC-01`:** Controlled inventory & L2/L3 boundary collection (passive capture + authorized exports).
- **`CNAF-TP-WAN-01`:** Edge reachability, MTU/PMTUD, and authorized failover observation.
- **`CNAF-TP-QOS-01`:** Latency, jitter, loss, and marking verification against declared SLAs and caveats.