# CNAF-DOM-SEC — Network Security Posture & Exposure Domain Specification

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-DOM-SEC
- **Family / Level:** DOM / Level 3 (Assessment Catalog)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-07`, `CNAF-METH-01`, `CNAF-EVID-01`, `CNAF-CLS-01`, `CNAF-RPT-01`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Authority
`CNAF-DOM-SEC` defines the V1 evaluation domain for network security posture, perimeter/segment controls, management-plane hygiene, and passive/authorized exposure verification under Chrysalis NetAudit Framework (CNAF). Network security is in scope from V1, but CNAF is not a comprehensive offensive penetration testing methodology and does not rely on automated scoring.

## 2. Scope and Applicable Environments
- **Applicable topologies:** LAN, WAN, WLAN, multi-ISP, multi-site, SMB, edge gateways, and hybrid networks under authorized scope.
- **Target entities:** Segmentation boundaries, exposed services, default/weak access hygiene, control-plane protection, and anomalous traffic indicators—not isolated vulnerability scans alone.
- **Access modalities:** Compatible with *Black-box*, *Gray-box*, and *White-box* visibility under declared authorization.

## 3. Subdomains and Objectives
- **Boundary & Exposure Hygiene:** Verification of perimeter filtering, exposed management interfaces, and unauthorized cross-segment reachability.
- **Access & Control-Plane Hardening:** Removal of default credentials/weak access patterns, least-privilege management paths, and administrative logging.
- **Passive Anomaly & Policy Correlation:** Misuse- and anomaly-aware review of passive captures, DNS/TLS/flow anomalies, and baseline deviations.

## 4. Expected Evidence and Limitations
- **Inputs:** Authorized configuration/ACL snapshots, passive packet/flow captures, log extracts, and timestamped findings bound under `CNAF-EVID-01`.
- **Capture caveats:** Encrypted payloads, sampling, NAT/CGNAT masking, parser/DPI false positives, and incomplete inventory must be recorded as explicit caveats.
- **Non-equivalence:** Absence of observed alerts or unverified segments is not evidence of absence; unexecuted checks must be recorded as `Not Tested` or `Inconclusive` under `CNAF-CLS-01`.

## 5. Informative References and Boundaries
- Informative context includes NIST CSF 2.0 functions (e.g., *Identify*, *Protect*, *Detect*), PNA/NSM/SIEM correlation practices, and network-hardening guidance; these do not constitute certification or endorsement.
- Does not replace offensive exploitation, incident response containment authority, or chain-of-custody forensic standards.