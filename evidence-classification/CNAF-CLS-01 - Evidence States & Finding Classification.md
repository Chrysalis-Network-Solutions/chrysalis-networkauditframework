# CNAF-CLS-01 — Evidence States & Finding Classification

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-CLS-01
- **Family / Level:** CLS / Level 2–3 (Classification & Scoring)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-07`, `CNAF-METH-01`, `CNAF-EVID-01`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Authority
`CNAF-CLS-01` establishes the classification rules for Chrysalis NetAudit Framework (CNAF) V1. It enforces strict orthogonality between evidence states and finding categories, preserves non-collapse across audit entities, and prevents automated scoring from replacing independent professional judgment.

## 2. Axis A — Evidence States
Every evaluated test case or artifact must be assigned to one of four canonical evidence states:
- **Verified:** Supported by corroborated, integrity-checked evidence with documented capture conditions.
- **Observed:** Supported by valid capture or telemetry data whose cross-verification or baseline context is partial.
- **Inconclusive:** Impaired by missing context, capture caveats (e.g., sampling, encryption, packet loss, parser limits), or conflicting records.
- **Not Tested:** Excluded due to scope limits, missing authorization, safety constraints, or unexecuted procedures.

## 3. Axis B — Finding Categories
Findings derived from validated evidence are categorized across four severity/significance levels:
- **Normal:** Observed behavior aligns with declared scope, policies, and reference expectations.
- **Observation:** Minor deviation, hygiene note, or improvement opportunity without immediate material impact.
- **Deficiency:** Material gap, misconfiguration, or resilience/security weakness requiring structured remediation.
- **Critical:** Severe exposure, architectural fault, or service-impacting condition requiring immediate priority action.

## 4. Orthogonality and Non-Collapse Rules
- Axis A and Axis B are independent; never equate `Inconclusive` or `Not Tested` with a confirmed `Deficiency` or `Critical` finding.
- Absence of evidence is not evidence of absence.
- `Measurement`, `Evidence`, `Result`, `Finding`, and `Verdict` (*Dictamen*) must remain distinct throughout analysis and reporting.
- Informative references (e.g., ITU-T, NIST CSF 2.0, PNA/NSM/SIEM practices) provide contextual framing, not compliance certification.

## 5. Judgment Precedence and Scoring Boundaries
- Professional `Verdict` (*Dictamen*) synthesis rests on qualified practitioner judgment, validated evidence, and explicit scope limitations.
- Automated scores, composite indices, or unweighted heuristics must not override documented findings or force a verdict.

## 6. Handoffs to Downstream Families
- **Reporting (`RPT`):** Consumes orthogonal state/category pairs alongside `EVID` identifiers, caveats, and scope exclusions.