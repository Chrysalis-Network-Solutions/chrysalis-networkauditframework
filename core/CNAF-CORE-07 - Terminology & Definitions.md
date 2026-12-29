# CNAF-CORE-07 — Terminology & Definitions

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-CORE-07
- **Family / Level:** CORE / Level 1 (Core Documentation)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-06`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Lexical Authority
`CNAF-CORE-07` establishes the canonical glossary and non-collapse rules for Chrysalis NetAudit Framework (CNAF) V1. Terms defined here govern `CORE`, `METH`, `DOM`, `TC`, `TP`, `EVID`, `CLS`, and `RPT`.

## 2. Core Audit & Scope Entities
- **Audit:** Authorized, bounded engagement evaluating a declared network scope under CNAF governance.
- **Assessment:** Structured evaluation slice within an audit targeting specific domains, services, or objectives.
- **Domain:** Canonical technical area of evaluation (e.g., `DISC`, `WAN`, `LAN`, `STB`, `TRF`, `QOS`, `STR`, `SEC`, `CONF`).
- **Objective:** Conceptual audit intent (`OBJ-01`–`OBJ-08`) mapped 1:1 or 1:N to domains and test cases.
- **Access Modality:** Visibility and authorization condition (*Black-box*, *Gray-box*, *White-box*), never a quality tier.

## 3. Execution, Evidence & Analytical Entities (Non-Collapse Rules)
- **Test Case:** Identifiable verification specification with acceptance criteria and required evidence.
- **Technical Procedure (`TP`):** Reproducible execution reference (vendor-agnostic or platform-specific) used to run test cases.
- **Execution:** Recorded act of running a test case or procedure under declared scope, authorization, and conditions.
- **Measurement:** Raw or processed quantitative/qualitative observation captured during execution.
- **Evidence:** Context-bound, integrity-checked artifact supporting or refuting a test case.
- **Result:** Evaluated outcome of a test case against its defined criteria.
- **Finding:** Structured condition, risk, or deviation derived from validated evidence.
- **Classification:** Assignment of a finding to an approved category under orthogonal separation rules.
- **Recommendation:** Actionable remediation, mitigation, or architectural guidance linked to a finding or limitation.
- **Professional Assessment:** Synthesis of findings, capture caveats, and scope boundaries by a qualified practitioner.
- **Verdict (*Dictamen*):** Independent professional conclusion grounded in the audit record; never subordinated to automated scoring.
- **Report:** Traceable deliverable presenting scope, evidence, findings, limitations, and verdict.

## 4. Orthogonal Axes & Lifecycle States
- **Evidence States:** `Verified`, `Observed`, `Inconclusive`, `Not Tested` (absence of evidence is not evidence of absence).
- **Finding Categories:** `Normal`, `Observation`, `Deficiency`, `Critical`.
- **Document Lifecycle States:** `Draft`, `Under Review`, `Approved`, `Published`, `Superseded`, `Deprecated` (*Approved* ≠ *Published*).
- **Procedure (`TP`) Maturity:** `Documented`, `Technically Reviewed`, `Operationally Validated`.

## 5. Change Control Rule
Any semantic alteration, deprecation, or new canonical term requires formal change control under `CNAF-CORE-05` and `VERSIONING.md`, plus cross-document reconciliation across `CORE-01`–`CORE-06`.