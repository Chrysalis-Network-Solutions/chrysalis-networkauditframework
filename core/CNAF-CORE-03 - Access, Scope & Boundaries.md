# CNAF-CORE-03 — Access, Scope & Boundaries

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-CORE-03
- **Family / Level:** CORE / Level 1 (Core Documentation)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01`, `CNAF-CORE-02`, `CNAF-CORE-07`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Authority
`CNAF-CORE-03` defines the normative rules governing access modalities, authorization, scope boundaries, controlled intrusion, and non-replacement statements for V1 evaluations under Chrysalis NetAudit Framework (CNAF). It operates strictly subordinate to `CNAF-CORE-01` invariants and `CNAF-CORE-07` terminology.

## 2. Access Modalities (Visibility Conditions Only)
V1 recognizes three access modalities representing operational visibility and authorization depth—not quality tiers or audit superiority:
- **Black-box:** Evaluation with no prior internal configuration exports, credentials, or architecture documentation.
- **Gray-box:** Evaluation with partial context (e.g., topology summaries, selected policies, or read-only/limited observation).
- **White-box:** Evaluation with full authorized access to diagrams, baselines, configurations, and telemetry sources.

Any modality may yield valid or limited findings depending on evidence integrity and declared scope constraints.

## 3. Scope Declaration and Honest Limitations
- **Audit modes:** Comprehensive (multi-domain) and specialized (domain- or objective-targeted) evaluations are both valid in V1.
- **Service-first rule:** Scope must identify services, segments, policies, and operational conditions under review—not isolated device dumps alone.
- **Explicit exclusions:** Omitted domains, inaccessible segments, time-window limits, and unverified baselines must be documented as scope boundaries.
- **Non-equivalence rule:** Absence of evidence is not evidence of absence; missing access or unexecuted tests must not be disguised as verified compliance or absence of risk.

## 4. Authorization, Non-Intrusive Precedence, and Controlled Testing
- **Non-intrusive first:** Passive observation, inventory, configuration review, and non-disruptive verification take precedence whenever sufficient.
- **Explicit authorization:** Any active, disruptive, or load-generating test requires written/verifiable authorization from the asset owner prior to execution.
- **Control & rollback:** Controlled tests must define target bounds, maintenance windows, rollback/abort criteria, and assigned contacts.
- **Conditionality:** If authorization or safety controls are missing, affected test cases are deferred or marked `Not Tested` (never converted into an unverified `Deficiency` or `Critical` finding).

## 5. Security, Incident Response, and Regulatory Boundaries
- **Network security boundary:** Network security posture and configuration integrity are in scope from V1, but CNAF is not a comprehensive offensive penetration testing methodology.
- **Incident response & forensics:** CNAF does not replace dedicated incident response playbooks, containment authority, or chain-of-custody forensic standards.
- **Non-replacement:** CNAF complements—and does not replace—vendor documentation, contractual SLAs, or statutory/regulatory compliance mandates.
- **Informative context:** References to external standards or frameworks (e.g., ITU-T, ISO, IEEE, NIST CSF 2.0, PNA/NSM/SIEM practices) remain informational context only, not certification.

## 6. Change Control Rule
Any modification to access modalities, authorization preconditions, or boundary exclusions requires formal change control under `VERSIONING.md` and lexical alignment with `CNAF-CORE-07`.