# CNAF-EVID-01 — Evidence Handling, Integrity & Chain of Custody

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-EVID-01
- **Family / Level:** EVID / Level 2–3 (Evidence & Analysis)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-07`, `CNAF-METH-01`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Evidentiary Authority
`CNAF-EVID-01` defines the operational requirements for capturing, validating, preserving, and linking audit evidence under Chrysalis NetAudit Framework (CNAF) V1. It enforces the `AUDIT → ASSESSMENT → TEST CASE → EXECUTION → EVIDENCE → FINDING → DICTAMEN` (*Verdict*) traceability chain and prevents conflating raw measurements, evidence, test results, findings, and verdicts.

## 2. Applicability and Capture Modes
Evidence may originate from heterogeneous, vendor-agnostic sources under declared scope and authorization:
- Passive traffic captures and offline/near-real-time network audit datasets (aligned with PNA/NSM/SIEM hygiene without claiming certification).
- Active diagnostic runs and controlled test outputs executed under `TP` rules.
- Configuration exports, routing/switching states, telemetry snapshots, and logs.
- Contextual metadata (timestamps, reference baselines, interface identifiers, and access modality).

## 3. Mandatory Evidence Metadata
Every evidence artifact must record:
- Unique identifier and binding to its `TEST CASE` and `EXECUTION` record.
- Provenance (source asset, collection interface, capture mode, and practitioner/tool context).
- Time reference and clock/synchronization notes (including UTC normalization when applicable).
- Integrity digest (e.g., SHA-256 checksum) computed at capture/ingestion.
- Declared retention, redaction, and handling boundaries.

## 4. Integrity, Custody, and Validation Rules
- **Immutability:** Raw evidence artifacts must remain read-only after ingestion; derived views or filtered extracts must be stored as separate artifacts with explicit lineage.
- **Chain of custody:** Transfers, exports, or transformations must be logged with actor, timestamp, purpose, and checksum verification.
- **Caveats and limitations:** Sampling, encryption, packet loss, interface saturation, parser/DPI constraints, or incomplete baselines must be attached as explicit caveats prior to analysis.
- **Non-equivalence rule:** Absence of evidence is not evidence of absence. Missing or degraded artifacts must be handled under `CNAF-CORE-04` and `CNAF-CORE-07` orthogonal states (`Verified`, `Observed`, `Inconclusive`, `Not Tested`) without forcing confirmed findings.

## 5. Handoffs to Downstream Families
- **Classification (`CLS`):** Consumes validated evidence artifacts and attached caveats to support orthogonal finding categorization without automated scoring replacing professional judgment.
- **Reporting (`RPT`):** References evidence identifiers, integrity digests, and capture limitations in traceable audit deliverables.