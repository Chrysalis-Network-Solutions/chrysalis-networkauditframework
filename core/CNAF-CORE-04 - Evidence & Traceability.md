# CNAF-CORE-04 — Evidence & Traceability

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-CORE-04
- **Family / Level:** CORE / Level 1 (Core Documentation)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01`, `CNAF-CORE-02`, `CNAF-CORE-03`, `CNAF-CORE-07`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Evidentiary Authority
`CNAF-CORE-04` defines the normative rules governing evidence validity, provenance, integrity, traceability, and orthogonal classification in Chrysalis NetAudit Framework (CNAF) V1. Detailed formats, schemas, and report layouts belong to `EVID`, `CLS`, and `RPT`.

## 2. Official Traceability Chain
Every evaluation artifact must preserve forward and backward traceability across the canonical chain:
`AUDIT → ASSESSMENT → TEST CASE → EXECUTION → EVIDENCE → FINDING → DICTAMEN` (*Verdict*)

- Execution records must bind to their declared test case, target scope, access modality, and authorization reference.
- Findings must reference supporting evidence items; verdicts must synthesize findings and documented limitations without skipping intermediate links.

## 3. Non-Collapse of Evidentiary Entities
Aligned with `CNAF-CORE-07` terminology, distinct analytical stages must not be collapsed into one another:
- **Measurement:** Raw or processed quantitative/qualitative observation under stated conditions.
- **Evidence:** Context-bound, integrity-checked material supporting or refuting a test case.
- **Result:** Evaluated outcome of a test case against its acceptance criteria.
- **Finding:** Structured condition or deviation derived from validated evidence.
- **Verdict (*Dictamen*):** Independent professional conclusion grounded in the audit record.

## 4. Orthogonal State and Finding Separation
Evidence states and finding categories are orthogonal axes and must never be conflated:
- **Evidence states:** `Verified`, `Observed`, `Inconclusive`, `Not Tested`.
- **Finding categories:** `Normal`, `Observation`, `Deficiency`, `Critical`.

Rules:
- Absence of evidence is **not** evidence of absence.
- Missing access, expired windows, or unexecuted procedures must be recorded as `Not Tested` (or `Inconclusive` when data is partial/corrupted), never as a confirmed `Deficiency` or `Critical` finding.
- Verdicts are governed by professional judgment and traceable evidence, not automated scoring.

## 5. Provenance, Integrity, and Capture Context
- **Source & method metadata:** Every evidence item must record origin, collection mode (passive, active, configuration export, telemetry), time reference/synchronization notes, and handling boundaries.
- **Integrity controls:** Immutable identifiers, checksums/hashes where applicable, and tamper-evident custody notes must protect artifacts from alteration.
- **Limitations & false-positive hygiene:** Capture constraints (sampling, encryption, packet loss, interface load, DPI/parser limits, or incomplete baselines) must travel with the evidence as explicit caveats.

## 6. Change Control Rule
Any modification to the traceability chain, evidence states, finding categories, or integrity rules requires formal change control under `VERSIONING.md` and lexical synchronization with `CNAF-CORE-07`.