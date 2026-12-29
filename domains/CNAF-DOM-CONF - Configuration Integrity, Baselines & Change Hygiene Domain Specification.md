# CNAF-DOM-CONF — Configuration Integrity, Baselines & Change Hygiene Domain Specification

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-DOM-CONF
- **Family / Level:** DOM / Level 3 (Assessment Catalog)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-07`, `CNAF-METH-01`, `CNAF-EVID-01`, `CNAF-CLS-01`, `CNAF-RPT-01`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Authority
`CNAF-DOM-CONF` defines the V1 evaluation domain for configuration baseline integrity, drift detection, change control hygiene, credential/access posture, and backup/rollback readiness under Chrysalis NetAudit Framework (CNAF). It preserves vendor neutrality and keeps methodology authoritative over tools and automated scoring.

## 2. Scope and Applicable Environments
- **Applicable topologies:** LAN, WAN, WLAN, multi-ISP, multi-site, SMB, edge gateways, and hybrid networks under authorized scope.
- **Target entities:** Approved baselines, running vs. startup configuration drift, unauthorized changes, default/weak access hygiene, and recovery/rollback artifacts—not isolated configuration exports alone.
- **Access modalities:** Compatible with *Black-box*, *Gray-box*, and *White-box* visibility under declared authorization.

## 3. Subdomains and Objectives
- **Baseline & Drift Verification:** Comparison of active configurations against approved baselines, identification of undocumented overrides, and tracking of running/startup divergence.
- **Change Control & Rollback Hygiene:** Presence of change records, maintenance-window alignment, rollback/abort readiness, and backup integrity.
- **Configuration Security Posture:** Removal of default/weak credentials, explicit port/segment roles, and audit/logging consistency.

## 4. Expected Evidence and Limitations
- **Inputs:** Sanitized configuration exports, baseline diffs, change/maintenance logs, backup verification notes, and timestamped snapshots bound under `CNAF-EVID-01`.
- **Capture caveats:** Missing baselines, redacted fields, *Black-box* access limits, or unsynchronized timestamps must be recorded as explicit caveats.
- **Non-equivalence:** Inaccessible devices or missing baseline records must be recorded as `Not Tested` or `Inconclusive` under `CNAF-CLS-01`, never assumed compliant or converted into confirmed deficiencies.

## 5. Informative References and Boundaries
- Informative context includes NIST CSF 2.0 configuration/asset-management practices (`PR.PS-01`, `PR.DS-11`, `PR.IR-01`) and vendor-agnostic hardening guidance; these do not constitute certification or endorsement.
- Does not replace statutory compliance audits, enterprise GRC platforms, or automated configuration-management tools.