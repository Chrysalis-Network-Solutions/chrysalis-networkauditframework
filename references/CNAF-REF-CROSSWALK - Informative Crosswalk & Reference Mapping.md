# CNAF-REF-CROSSWALK — Informative Crosswalk & Reference Mapping

- **Framework:** Chrysalis NetAudit Framework (CNAF)
- **Document ID:** CNAF-REF-CROSSWALK
- **Family / Level:** REF / Informative Reference Mapping
- **Status:** Draft / Proposal (Pending formal approval by Chrysalis Network Solutions; Approved ≠ Published)
- **Version:** 0.1.0-draft (SemVer: MAJOR.MINOR.PATCH)
- **Ownership & Authorship:** Chrysalis Network Solutions
- **Canonical Reference:** `CNAF-CORE-01` through `CNAF-CORE-07`, `CNAF-METH-01`, `CNAF-EVID-01`, `CNAF-CLS-01`, `CNAF-RPT-01`, `CNAF-DOM-*`, `CNAF-TC-01`, `CNAF-TP-01`, `NOTICE`, `LICENSE`, `VERSIONING.md`

## 1. Purpose and Non-Certification Notice
`CNAF-REF-CROSSWALK` provides an informative, conceptual mapping between Chrysalis NetAudit Framework (CNAF) V1 components and established reference frameworks, standards bodies, and network-analysis practices.

This mapping does **not** constitute certification, accreditation, compliance attestation, regulatory approval, or institutional endorsement by NIST, ITU-T, IEEE, ISO, or any third-party body. References to external standards and measurement ecosystems (such as RIPE Atlas or M-Lab) serve strictly as contextual alignment, never as a replacement for CNAF's traceability chain or professional judgment.

## 2. Architecture & Domain Crosswalk

| CNAF Component / Domain | NIST CSF 2.0 (Informative) | ITU-T (Informative) | PNA / NSM / SIEM & Telemetry Practices | Key CNAF Distinction |
| :--- | :--- | :--- | :--- | :--- |
| `CORE` & `METH-01` (`DEFINE → ASSESS`) | Govern, Identify (context) | Service governance concepts | Repeatable audit lifecycle | Explicit `AUDIT → DICTAMEN` chain with no automated scoring |
| `DOM-DISC` & `DOM-CONF` | Identify (`ID.AM`), Protect (`PR.PS`) | Service boundary concepts | Asset enumeration & baselines | Links configuration drift to traffic-derived evidence |
| `DOM-WAN`, `STB`, `TRF`, `QOS`, `STR` | Protect, Detect (resilience) | Y.1540, Y.1541, Y.1545, E.802–E.804, E.860 | Flow/packet captures, active probes, SLAs | Separates capture/sampling caveats from professional verdicts |
| `DOM-SEC` | Protect, Detect | Transport/service security context | Misuse & anomaly correlation | In V1 scope without claiming full offensive pentesting coverage |
| `EVID-01` & `CLS-01` | Detect, Respond (provenance) | Record integrity concepts | Checksums, PCAP/NG, log hygiene | Orthogonal separation of evidence states vs. finding categories |
| `RPT-01` | Risk communication | Reporting & SLA transparency | Evidence index & limitations | Explicit non-replacement clause and separation from commercial quotes |

## 3. Core Invariants Preserved Across Mappings
- **No-equivalence rule:** Absence of evidence is not evidence of absence; `Inconclusive` and `Not Tested` states must never collapse into `Deficiency` or `Critical` findings.
- **Judgment over automation:** Automated tools, telemetry platforms, and external measurement datasets inform `Measurement` and `Evidence`, never replacing independent professional `Verdict` (*Dictamen*).
- **Scope & product boundaries:** **CNHI** remains out of operation (no approved formula or threshold), and **Chrysalis LinkWatch** remains an independent, optional complement—never a prerequisite for CNAF compliance.