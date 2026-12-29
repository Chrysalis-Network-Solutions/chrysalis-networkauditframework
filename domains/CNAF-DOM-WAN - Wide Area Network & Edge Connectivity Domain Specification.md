# CNAF-DOM-WAN — Wide Area Network & Edge Connectivity Domain Specification

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-DOM-WAN
- **Family / Level:** DOM / Level 3 (Assessment Catalog)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-07`, `CNAF-METH-01`, `CNAF-EVID-01`, `CNAF-CLS-01`, `CNAF-RPT-01`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Authority
`CNAF-DOM-WAN` defines the V1 evaluation domain for wide-area links, edge routers, multi-ISP/multi-site transit, NAT/CGNAT boundaries, and external reachability under Chrysalis NetAudit Framework (CNAF). It maps primarily to `OBJ-02` and `OBJ-03` (with `1:N` links to `QOS`, `TRF`, and `SEC` where applicable).

## 2. Scope and Applicable Environments
- **Applicable topologies:** Fiber, wireless/point-to-point, LTE/5G, MPLS/VPN overlays, SD-WAN, dual-homed/multi-ISP edges, and rural/regional backhaul.
- **Target entities:** Service continuity, failover/redundancy behavior, routing policies, MTU/fragmentation boundaries, and asymmetric path effects—not isolated interface counters alone.
- **Access modalities:** Compatible with *Black-box*, *Gray-box*, and *White-box* visibility under declared authorization.

## 3. Subdomains and Objectives
- **Edge & Failover Resilience:** Primary/backup link transitions, convergence times, and blackhole/flap behavior.
- **Path & Encapsulation Integrity:** MTU/PMTUD, tunneling overhead, NAT/CGNAT translation limits, and asymmetric routing.
- **External Service Reachability:** DNS resolution boundaries, peering/transit stability, and sustained packet loss/latency profiles.

## 4. Expected Evidence and Limitations
- **Inputs:** Authorized active/passive path probes, interface telemetry, routing/NAT snapshots, and timestamped maintenance logs bound under `CNAF-EVID-01`.
- **Capture caveats:** ISP-side traffic shaping, carrier sampling, transient congestion, and encryption limit external visibility.
- **Non-equivalence:** Unmeasured transit segments or blocked probes must be recorded as `Not Tested` or `Inconclusive` under `CNAF-CLS-01`, never as confirmed deficiencies.

## 5. Informative References and Boundaries
- Informative context includes ITU-T Y.1540, Y.1541, Y.1545, and E.860 service-quality concepts; these do not constitute certification or regulatory compliance.
- Disruptive link-failover or load tests require explicit authorization, maintenance windows, and rollback criteria per `CNAF-CORE-03`.