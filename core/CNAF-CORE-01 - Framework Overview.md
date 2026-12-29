# CNAF-CORE-01 — Framework Overview

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-CORE-01
- **Family / Level:** CORE / Level 1 (Core Documentation)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** Master Document v1.0, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Hybrid Positioning
CNAF is a hybrid methodological framework (*Methodological Framework + Technical Reference Procedures*), vendor-, OS-, and tool-agnostic, for structured, reproducible, evidence-based evaluation of network infrastructures.
- **Not software:** It does not ship executables or automated assessment engines.
- **Authority:** Methodology governs procedures, tooling, and progressive automation.
- **Dual use:** Supports internal Chrysalis audits and open community reference without automatic endorsement.

## 2. Scope, Access Modalities, and Boundaries
- **Applicable infrastructures:** LAN, WAN, wireless, SMB, managed residential, rural, multi-site, multi-ISP, fiber/wireless/LTE, and hybrid networks.
- **Evaluation target:** Services, architecture, policies, and operational conditions—not isolated device configurations.
- **Security boundary:** Network security is in scope from V1 without turning CNAF into an offensive pentesting methodology.
- **Access modalities:** *Black-box*, *Gray-box*, and *White-box* denote visibility/access conditions, not quality tiers.
- **Non-replacement:** Complements—and does not replace—vendor documentation, legal/regulatory compliance, or specialized incident response/forensics.

## 3. Fundamental Principles (11)
1. Vendor Agnosticism
2. Evidence-Based Assessment
3. Reproducibility
4. Technical Neutrality
5. Non-Intrusive First
6. Controlled Testing
7. Traceability
8. Measurement Integrity
9. Contextual Interpretation
10. Professional Independence
11. Service-Oriented Quality Assessment

## 4. Architecture, Layers, and Family Contracts
- **Conceptual layers:** Methodological Layer → Procedural Layer → Execution Layer.
- **Components (7):** CNAF CORE, Methodology, Assessment Catalog, Technical Procedures, Evidence & Analysis, Classification & Scoring, Reporting.
- **Document levels (5):** Core Documentation, Methodology, Assessment Catalog, Technical Procedures, Operational Records.
- **Families:** `CORE`, `METH`, `DOM`, `TC`, `TP`, `EVID`, `CLS`, `RPT`, `REF` (`CNAF-[FAMILY]-[IDENTIFIER]`).
- **Lifecycle separation:** Document states (*Draft, Under Review, Approved, Published, Superseded, Deprecated*) ≠ `TP` maturity (*Documented, Technically Reviewed, Operationally Validated*).

## 5. Invariants and Evidentiary Rules
- **Cycle:** `DEFINE → MEASURE → VALIDATE → ANALYZE → ASSESS`.
- **Traceability chain:** `AUDIT → ASSESSMENT → TEST CASE → EXECUTION → EVIDENCE → FINDING → DICTAMEN` (*Verdict*).
- **Orthogonal separation:** Evidence states (*Verified, Observed, Inconclusive, Not Tested*) ≠ finding categories (*Normal, Observation, Deficiency, Critical*).
- **Evidentiary rule:** Absence of evidence is not evidence of absence.
- **Judgment & CNHI:** Verdicts are not subordinated to automated scores; **CNHI** remains out of operation (no approved formula, weighting, or threshold).

## 6. Ecosystem Boundaries and Informative References
- **Non-endorsement:** Reading, citing, adapting, or forking CNAF does not imply endorsement, certification, or sponsorship by Chrysalis Network Solutions.
- **Chrysalis LinkWatch:** Independent, complementary continuous monitoring product; never a prerequisite, no DB coupling in V1, and never issues verdicts on its own.
- **Informative references:** ITU-T (e.g., Y.1540, Y.1541, Y.1545), ISO, IEEE, NIST CSF 2.0, PNA/NSM/SIEM, INDAUTOR, IMPI, and Zenodo are informational context only—not certifications.