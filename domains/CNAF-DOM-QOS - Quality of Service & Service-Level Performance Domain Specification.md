# CNAF-DOM-QOS — Quality of Service & Service-Level Performance Domain Specification

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-DOM-QOS
- **Family / Level:** DOM / Level 3 (Assessment Catalog)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-07`, `CNAF-METH-01`, `CNAF-EVID-01`, `CNAF-CLS-01`, `CNAF-RPT-01`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Authority
`CNAF-DOM-QOS` defines the V1 evaluation domain for Quality of Service (QoS), end-to-end network performance, traffic differentiation, and SLA-aligned service delivery under Chrysalis NetAudit Framework (CNAF). It maps to `OBJ-08` and preserves `1:N` links to `WAN`, `LAN`, `STB`, and `TRF` without automated scoring or proprietary dependencies[cite: 1, 2, 3].

## 2. Scope and Applicable Environments
- **Applicable topologies:** LAN, WAN, WLAN, multi-ISP, multi-site, peering/interconnection edges, and hybrid service networks[cite: 1, 2].
- **Target entities:** End-to-end delay, jitter/variation, packet loss, queue/buffer behavior, DSCP/marking fidelity, policing/shaping fairness, and interactive vs. bulk service preservation—not isolated interface counters alone[cite: 1, 2].
- **Access modalities:** Compatible with *Black-box*, *Gray-box*, and *White-box* visibility under declared authorization[cite: 1, 2, 3].

## 3. Subdomains and Objectives
- **Performance Parameters & Bounds:** Measurement of latency, delay variation, packet loss, and availability across local and transit paths[cite: 2, 3].
- **Classification, Marking & Queuing:** Verification of DSCP/CoS preservation, admission control, congestion avoidance, and scheduler behavior across L2/L3/L4 boundaries[cite: 2].
- **Service Differentiation & Interconnection:** Evaluation of VoIP/real-time, video, and best-effort handling, including peering/IXP bottlenecks and policy interventions[cite: 2, 3].

## 4. Expected Evidence and Limitations
- **Inputs:** Passive flow/packet captures, authorized active probe results (e.g., RTT/loss/path runs), QoS policy/queue exports, and timestamped baselines bound under `CNAF-EVID-01`[cite: 1, 2, 3].
- **Capture caveats:** Asymmetric routing, carrier shaping/sampling, clock skew, encryption, and measurement-probe overhead must be recorded as explicit caveats[cite: 2, 3].
- **Non-equivalence:** Unmeasured segments or blocked probes must be recorded as `Not Tested` or `Inconclusive` under `CNAF-CLS-01`, never assumed compliant or converted into confirmed deficiencies[cite: 1, 3].

## 5. Informative References and Boundaries
- Informative context includes ITU-T Recommendations (e.g., Y.1540, Y.1541, Y.1545, E.860, E.803/E.804 concepts) as technical reference only—never as certification, regulatory approval, or endorsement[cite: 1, 2, 3].
- Active load or synthetic QoS probes require explicit authorization, maintenance windows, and rollback/abort criteria per `CNAF-CORE-03`[cite: 1, 2, 3].