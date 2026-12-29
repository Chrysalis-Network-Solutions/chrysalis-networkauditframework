# CNAF-RPT-01 — Audit Report Structure & Traceability Requirements

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-RPT-01
- **Family / Level:** RPT / Level 2–3 (Reporting)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-07`, `CNAF-METH-01`, `CNAF-EVID-01`, `CNAF-CLS-01`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Authority
`CNAF-RPT-01` defines the mandatory structure, traceability links, disclosure rules, and non-endorsement requirements for audit reports produced under Chrysalis NetAudit Framework (CNAF) V1. It ensures every report remains auditable, honest about limitations, and aligned with professional judgment.

## 2. Required Report Sections
Every V1 CNAF report must include:
- **Metadata & Provenance Header:** Engagement identifier, exact CNAF version used, document lifecycle state, authorized scope/domains, access modality (*Black-box*, *Gray-box*, *White-box*), and execution dates/time references.
- **Executive Summary & Non-Replacement Statement:** High-level service-oriented posture, explicit boundaries (what CNAF covers and does not cover, including non-equivalence to offensive pentesting, incident response/forensics, or regulatory certification), and non-endorsement notice.
- **Scope, Authorization & Limitations:** Declared domains/objectives, omitted domains, maintenance windows, authorization references, and capture caveats (sampling, encryption, packet loss, parser/DPI limits).
- **Traceability Matrix & Evidence Index:** Forward/backward links across `AUDIT → ASSESSMENT → TEST CASE → EXECUTION → EVIDENCE → FINDING → DICTAMEN` (*Verdict*), including artifact identifiers and integrity digests (e.g., SHA-256).
- **Findings & Orthogonal Classification:** Structured findings showing both evidence state (`Verified`, `Observed`, `Inconclusive`, `Not Tested`) and finding category (`Normal`, `Observation`, `Deficiency`, `Critical`) without conflating them.
- **Recommendations & Remediation Boundaries:** Prioritized technical/architectural actions mapped to findings; commercial quotes or remediation proposals must remain separated from evidentiary findings and conflict-of-interest disclosures.
- **Professional Verdict (*Dictamen*):** Independent practitioner synthesis grounded in validated evidence and explicit caveats—never subordinated to automated scoring.

## 3. Mandatory Integrity and Disclosure Rules
- Absence of evidence is not evidence of absence; unexecuted or degraded checks must be reported under `Not Tested` or `Inconclusive`, never as confirmed deficiencies.
- Informative references (e.g., ITU-T, NIST CSF 2.0, PNA/NSM/SIEM practices) must be framed strictly as contextual mappings, not compliance certifications.
- Attribution and provenance must preserve repository references and avoid presenting unapproved forks or third-party executions as endorsed by Chrysalis Network Solutions.

## 4. Handoffs and Change Control
- Downstream templates, schemas, or annex formats must preserve the required sections above and synchronize lexical changes with `CNAF-CORE-07` and `VERSIONING.md`.