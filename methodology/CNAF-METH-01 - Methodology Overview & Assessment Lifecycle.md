# CNAF-METH-01 — Methodology Overview & Assessment Lifecycle

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-METH-01
- **Family / Level:** METH / Level 2 (Methodology)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-07`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Authority
`CNAF-METH-01` operationalizes the assessment lifecycle of Chrysalis NetAudit Framework (CNAF) V1. It translates the `DEFINE → MEASURE → VALIDATE → ANALYZE → ASSESS` cycle into repeatable audit stages while preserving full traceability across `AUDIT → ASSESSMENT → TEST CASE → EXECUTION → EVIDENCE → FINDING → DICTAMEN` (*Verdict*).

## 2. Preconditions and Inputs
Before executing an assessment, the practitioner must establish:
- Approved engagement mandate, declared access modality (*Black-box*, *Gray-box*, *White-box*), and in-scope domains (`DISC`, `WAN`, `LAN`, `STB`, `TRF`, `QOS`, `STR`, `SEC`, `CONF`) or explicit exclusions.
- Written/verifiable authorization for active, disruptive, or load-generating procedures, including maintenance windows and rollback/abort criteria.
- Reference baselines, topology context, time-synchronization notes, and exact CNAF version identifiers.

## 3. Assessment Lifecycle Stages
1. **Audit Planning & Scope Definition (`DEFINE`):** Bind objectives (`OBJ-01`–`OBJ-08`) to target services and domains; document assumptions, omitted domains, and safety boundaries.
2. **Test Selection & Execution (`MEASURE`):** Map assessments to `TC` and `TP` artifacts under non-intrusive precedence; record execution context, parameters, and raw measurements.
3. **Evidence Validation (`VALIDATE`):** Verify provenance, integrity, capture caveats (sampling, encryption, packet loss, parser limits), and assign orthogonal evidence states (`Verified`, `Observed`, `Inconclusive`, `Not Tested`).
4. **Technical Analysis & Findings Development (`ANALYZE`):** Correlate validated evidence against acceptance criteria and informative references (e.g., ITU-T, NIST CSF 2.0, PNA/NSM/SIEM practices without claiming certification); separate `Result`, `Finding`, and `Classification` (`Normal`, `Observation`, `Deficiency`, `Critical`).
5. **Professional Assessment & Verdict (`ASSESS`):** Synthesize findings, limitations, and recommendations into an independent `Verdict` (*Dictamen*) and `Report`, strictly avoiding automated scoring as a substitute for professional judgment.

## 4. Mandatory Gate Rules
- Absence of evidence is not evidence of absence; missing access or skipped tests must be recorded as `Not Tested` or `Inconclusive`, never forced as confirmed findings.
- `TP` maturity (*Documented*, *Technically Reviewed*, *Operationally Validated*) must not be conflated with document lifecycle states (*Approved* ≠ *Published*).
- If a procedure or domain constraint conflicts with `CNAF-CORE-01`–`CNAF-CORE-07`, halt execution and raise a formal change proposal under `CNAF-CORE-05` and `VERSIONING.md`.

## 5. Handoffs to Downstream Families
- **Catalog & Procedures (`DOM`, `TC`, `TP`):** Supply scope boundaries, test selection, and execution prerequisites.
- **Evidence & Classification (`EVID`, `CLS`):** Receive integrity-checked artifacts, caveats, and orthogonal state assignments.
- **Reporting (`RPT`):** Consume traceable chains linking `AUDIT` down to `DICTAMEN` and explicit scope limitations.