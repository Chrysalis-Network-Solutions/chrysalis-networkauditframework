# CNAF-DOM-LAN — Local Area Network & Switching/WLAN Domain Specification

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-DOM-LAN
- **Family / Level:** DOM / Level 3 (Assessment Catalog)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-07`, `CNAF-METH-01`, `CNAF-EVID-01`, `CNAF-CLS-01`, `CNAF-RPT-01`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Authority
`CNAF-DOM-LAN` defines the V1 evaluation domain for local switching, VLAN segmentation, Layer 2 control protocols, wireless LAN (WLAN) access layers, and internal subnet operations under Chrysalis NetAudit Framework (CNAF). It preserves vendor agnosticism and does not depend on proprietary tools or automated scoring.

## 2. Scope and Applicable Environments
- **Applicable topologies:** Campus/enterprise LANs, SMB switching fabrics, managed residential/office networks, multi-site branch LANs, and 802.11 WLAN deployments.
- **Target entities:** L2/L3 segmentation integrity, port/trunk hygiene, broadcast/multicast stability, DHCP/ARP/NDP behavior, and wireless coverage/availability—not isolated switch dumps alone.
- **Access modalities:** Compatible with *Black-box*, *Gray-box*, and *White-box* visibility under declared authorization.

## 3. Subdomains and Objectives
- **VLAN & Trunk Segmentation:** Separation of user, management, voice, and guest segments; trunk/access port role hygiene and native VLAN isolation to prevent unauthorized VLAN hopping[cite: 8].
- **L2 Control & Stability:** Spanning-tree/loop-prevention posture, ARP/NDP integrity, DHCPv4/v6 availability and rogue-server exposure, and broadcast storm controls.
- **WLAN & Access Layer:** 802.11 association/beacon continuity, RF interference indicators, and promiscuous/monitor-mode capture visibility boundaries.

## 4. Expected Evidence and Limitations
- **Inputs:** Passive L2/L3/WLAN captures, switch/AP configuration exports, ARP/DHCP/STP state snapshots, and timestamped interface counters bound under `CNAF-EVID-01`.
- **Capture caveats:** Switched-port visibility limits, wireless adapter monitor-mode restrictions, encryption, and sampling must be recorded as explicit caveats.
- **Non-equivalence:** Unobserved segments or inaccessible switches/APs must be recorded as `Not Tested` or `Inconclusive` under `CNAF-CLS-01`, never assumed clean or deficient.

## 5. Informative References and Boundaries
- Informative context includes IEEE 802.1/802.11 concepts, DHCP/ICMPv6/NDP protocol behavior, and VLAN/trunk hardening practices; these do not constitute certification or endorsement.
- Does not replace offensive internal penetration testing, physical cabling certification, or incident response forensics.