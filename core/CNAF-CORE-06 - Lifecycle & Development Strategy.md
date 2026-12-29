# CNAF-CORE-06 — Lifecycle & Development Strategy

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-CORE-06
- **Family / Level:** CORE / Level 1 (Core Documentation)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01`, `CNAF-CORE-02`, `CNAF-CORE-04`, `CNAF-CORE-05`, `CNAF-CORE-07`, `VERSIONING.md`

## 1. Purpose and Strategic Scope
`CNAF-CORE-06` defines the lifecycle stages, development strategy, pilot validation requirements, and minimum release criteria for Chrysalis NetAudit Framework (CNAF) V1. Governance authority, roles, and change workflows remain governed by `CNAF-CORE-05`.

## 2. Lifecycle Stages
CNAF evolves through six conceptual stages:
1. Conceptualization
2. Design & Development
3. Technical Validation
4. Pilot Application
5. Release & Publication
6. Continuous Improvement

## 3. V1 (`1.0.0`) Readiness Requirements
A stable `1.0.0` release requires an honest, defensible scope backed by:
- Approved `CORE` specifications and canonical terminology (`CNAF-CORE-07`).
- Complete methodology (`METH`) and documented evaluation domains (`DOM`).
- Identifiable test cases (`TC`) and reference procedures (`TP`) sufficient for the declared V1 scope.
- Evidence integrity rules, orthogonal classification criteria, and traceable reporting templates (`EVID`, `CLS`, `RPT`).
- Documented technical review, governance/versioning controls, and recorded pilot results.

## 4. Pilot Validation Program
Before claiming broad operational readiness, procedures and workflows must be exercised across three modes:
- **Controlled Lab Validation:** Execution in isolated or controlled testbeds.
- **Real Infrastructure Pilot:** Execution on authorized production/operational environments under declared scope and rollback rules.
- **Comparative & Repeatability Validation:** Repeated execution under comparable conditions to verify consistency, limitations, and traceability.

## 5. Progressive Automation and Evolution
- Automation is optional and progressive; tooling and scripts must remain subordinate to `CNAF-CORE-01` invariants and `CNAF-CORE-04` traceability.
- Post-`1.0.0` expansion (new domains, reference crosswalks, or external ecosystem integrations) must follow `VERSIONING.md` and `CNAF-CORE-05` change control without breaking prior evidence semantics.
- External standards references and potential future normalization or habilitation schemes remain informational or prospective—never implied as existing certifications.