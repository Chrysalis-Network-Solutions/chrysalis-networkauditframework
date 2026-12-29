# CNAF-DOM-TRF — Traffic Characterization & Flow Analysis Domain Specification

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-DOM-TRF
- **Family / Level:** DOM / Level 3 (Assessment Catalog)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-07`, `CNAF-METH-01`, `CNAF-EVID-01`, `CNAF-CLS-01`, `CNAF-RPT-01`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Authority
`CNAF-DOM-TRF` defines the V1 evaluation domain for network traffic profiling, protocol mix, directional asymmetry, congestion patterns, and policy-alignment verification under Chrysalis NetAudit Framework (CNAF). It preserves vendor neutrality and keeps methodology authoritative over tools and automated scoring.

## 2. Scope and Applicable Environments
- **Applicable topologies:** LAN, WAN, WLAN, multi-ISP, multi-site, SMB, managed residential, rural/regional, and hybrid networks.
- **Target entities:** Flow distributions, utilization envelopes, burstiness, control-plane vs. data-plane share, and implicit/explicit traffic management effects—not isolated interface counters alone.
- **Access modalities:** Compatible with *Black-box*, *Gray-box*, and *White-box* visibility under declared authorization.

## 3. Subdomains and Objectives
- **Volume, Utilization & Burstiness:** Throughput trends, peak/off-peak ratios, queue build-up indicators, and directional balance.
- **Protocol & Application Mix:** Transport/application composition, control/management traffic overhead, and unexpected or uncharacterized flows.
- **Traffic Management & Shaping Effects:** Rate caps, prioritization behavior, NAT/session churn, and cross-segment leakage.

## 4. Expected Evidence and Limitations
- **Inputs:** Passive packet/flow captures, NetFlow/IPFIX or interface telemetry extracts, pre-processing/normalization logs, and timestamped baselines bound under `CNAF-EVID-01`.
- **Capture caveats:** Packet sampling, encrypted payloads, SPAN/TAP drop rates, DPI/parser limitations, and unsynchronized clocks must be recorded as explicit caveats.
- **Non-equivalence:** Missing or truncated captures must be recorded as `Not Tested` or `Inconclusive` under `CNAF-CLS-01`, never assumed clean or converted into confirmed deficiencies.

## 5. Informative References and Boundaries
- Informative context includes PNA/NSM traffic-characterization practices and ITU-T service-quality/traffic-management concepts; these do not constitute certification or endorsement.
- Does not replace lawful-intercept authority, full-payload forensic retention, or automated scoring indices.