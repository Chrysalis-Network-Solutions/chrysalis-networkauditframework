# CNAF-TC-01 — Test Case Catalog Specification & Baseline Cases

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-TC-01
- **Family / Level:** TC / Level 3 (Test Cases Catalog)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-07`, `CNAF-METH-01`, `CNAF-EVID-01`, `CNAF-CLS-01`, `CNAF-RPT-01`, `CNAF-DOM-*`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Authority
`CNAF-TC-01` defines the normative structure, naming convention, acceptance rules, and initial V1 test case baseline for Chrysalis NetAudit Framework (CNAF). Test cases translate domain specifications (`DOM`) and audit objectives into verifiable checks mapped to reference procedures (`TP`) without prescribing vendor lock-in or automated scoring.

## 2. Test Case Identifier & Mapping Rules
- **Canonical ID format:** `CNAF-TC-<DOM>-<NN>` (e.g., `CNAF-TC-DISC-01`, `CNAF-TC-WAN-01`, `CNAF-TC-SEC-01`).
- **Domain & Objective binding:** Every test case must declare its primary domain (`DISC`, `WAN`, `LAN`, `STB`, `TRF`, `QOS`, `STR`, `SEC`, `CONF`), applicable `1:N` cross-domain links, and permitted access modalities (*Black-box*, *Gray-box*, *White-box* as visibility conditions only, never quality tiers).
- **Execution independence:** A test case defines *what* to verify and *how* to evaluate evidence; it does not hardcode vendor CLI commands or conflate test outcomes with verdicts (*Dictamen*).

## 3. Mandatory Test Case Schema
Each test case specification must state:
1. **ID & Title:** Unique identifier and concise technical scope.
2. **Domain & Objectives:** Primary domain and mapped audit objectives.
3. **Access & Safety Gate:** Permitted visibility modalities, non-intrusive precedence, and whether explicit authorization/maintenance windows are required.
4. **Preconditions & Inputs:** Required baselines, capture modes, or topology context.
5. **Procedure Reference:** Linked `TP` identifier(s) and declared maturity axis (*Documented*, *Technically Reviewed*, *Operationally Validated*).
6. **Acceptance Criteria & Evidence:** Expected verifiable outputs, integrity requirements (`CNAF-EVID-01`), and capture caveats.
7. **Orthogonal Outcome Mapping:** Rules for assigning evidence states (`Verified`, `Observed`, `Inconclusive`, `Not Tested`) and finding categories (`Normal`, `Observation`, `Deficiency`, `Critical`) without equating absence of evidence with absence of risk.

## 4. V1 Baseline Test Cases (Representative Seed)
- **`CNAF-TC-DISC-01` (Asset & Boundary Enumeration):** Verify inventory completeness, L2/L3 adjacencies, and service demarcation under authorized visibility; record unenumerated segments as `Not Tested` or `Inconclusive`.
- **`CNAF-TC-WAN-01` (Edge Reachability & Failover Behavior):** Verify multi-ISP/edge continuity, MTU/PMTUD boundaries, and convergence notes under declared authorization.
- **`CNAF-TC-LAN-01` (Segmentation & Control-Plane Hygiene):** Verify VLAN/trunk separation, broadcast/loop controls, and DHCP/ARP/NDP consistency without assuming unmonitored ports are clean.
- **`CNAF-TC-STB-01` (Temporal Continuity & Drift):** Evaluate recurring drops, flapping, or clock-drift indicators across *Snapshot* or *Extended* windows.
- **`CNAF-TC-TRF-01` (Flow & Protocol Characterization):** Verify utilization envelopes, directional balance, and parser/sampling caveats on passive or telemetry datasets.
- **`CNAF-TC-QOS-01` (Service-Level Performance Bounds):** Verify latency, jitter, packet loss, and marking behavior against declared SLAs and informative ITU-T context.
- **`CNAF-TC-STR-01` (Controlled Load & Rollback Gate):** Verify degradation and recovery boundaries strictly inside authorized windows with rollback criteria; defer as `Not Tested` if unauthorized.
- **`CNAF-TC-SEC-01` (Exposure & Management-Plane Review):** Verify management-plane isolation, perimeter filtering, and passive anomaly correlation without claiming full offensive pentesting coverage.
- **`CNAF-TC-CONF-01` (Baseline & Drift Verification):** Compare active vs. approved baseline configurations, change records, and backup/rollback readiness.

## 5. Change Control Rule
Adding, modifying, or deprecating test cases follows `VERSIONING.md` and `CNAF-CORE-05`, preserving backward traceability in existing `AUDIT → DICTAMEN` records.