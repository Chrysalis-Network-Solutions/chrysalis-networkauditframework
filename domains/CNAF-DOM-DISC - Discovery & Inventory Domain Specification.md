# CNAF-DOM-DISC — Discovery & Inventory Domain Specification

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-DOM-DISC
- **Family / Level:** DOM / Level 3 (Assessment Catalog)
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-07`, `CNAF-METH-01`, `CNAF-EVID-01`, `CNAF-CLS-01`, `CNAF-RPT-01`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Authority
`CNAF-DOM-DISC` defines the V1 evaluation domain for network discovery, asset enumeration, topology mapping, and service-boundary identification under Chrysalis NetAudit Framework (CNAF). It maps primarily to `OBJ-01` (with cross-cutting `1:N` context for `OBJ-02` and `OBJ-08`) without prescribing vendor lock-in or automated scoring.

## 2. Scope and Applicable Environments
- **Applicable topologies:** LAN, WAN, wireless, SMB, managed residential, rural, multi-site, multi-ISP, fiber/wireless/LTE, and hybrid networks.
- **Target entities:** Assets, interfaces, routing/switching boundaries, exposed services, and operational baselines—not isolated device exports alone.
- **Access modalities:** Compatible with *Black-box*, *Gray-box*, and *White-box* visibility under declared authorization.

## 3. Subdomains and Objectives
- **Asset & Interface Inventory:** Identification of hosts, network nodes, links, and logical segments.
- **Topology & Path Boundaries:** Layer 2/Layer 3 adjacency, segmentation limits, and peering/edge demarcation.
- **Service & Exposure Mapping:** Active protocols, management planes, and baseline inventory alignment.

## 4. Expected Evidence and Limitations
- **Inputs:** Passive traffic samples, authorized telemetry/inventory snapshots, configuration exports, and timestamped notes bound under `CNAF-EVID-01`.
- **Capture caveats:** Dynamic addressing, NAT/CGNAT, encryption, sampling, or restricted segments must be documented as caveats.
- **Non-equivalence:** Unenumerated or unreachable assets must be recorded under `CNAF-CLS-01` (`Not Tested` or `Inconclusive`), never assumed as absent or compromised.

## 5. Informative References and Boundaries
- Informative context includes NIST CSF 2.0 (`Identify`), PNA/NSM asset characterization practices, and ITU-T service-boundary concepts; these do not constitute certification or endorsement.
- Does not replace offensive reconnaissance, incident response, or forensic investigation standards.