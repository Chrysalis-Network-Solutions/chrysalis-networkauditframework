# Chrysalis NetAudit Framework (CNAF)

**Ownership & Authorship:** Chrysalis Network Solutions  
**Type:** Hybrid Methodological Framework (*Methodological Framework + Technical Reference Procedures*)  
**Status:** Draft / Proposal — Active Development (Pending formal approval; *Approved* ≠ *Published*)

## Overview
**Chrysalis NetAudit Framework (CNAF)** is a vendor-, OS-, and tool-agnostic methodological framework for the structured, reproducible, and evidence-based evaluation of network infrastructures.

- **Not software:** This repository hosts framework specifications, governance rules, catalog definitions, and reference documentation. It does not ship executables or automated execution platforms.
- **Methodology over tooling:** Methodology holds authority over technical procedures and tools. Automation is optional and progressive.
- **Open documentation layer:** CNAF is designed for open reading, study, and reference with no "black boxes" and no automated scoring replacing professional judgment.
- **Scope:** Comprehensive and specialized network evaluations across discovery, WAN, LAN, stability, traffic, QoS, stress, security, and configuration integrity, without turning the framework into an offensive pentesting methodology.

## Core Principles & Boundaries
- **Assessment cycle:** `DEFINE → MEASURE → VALIDATE → ANALYZE → ASSESS`
- **Traceability chain:** `AUDIT → ASSESSMENT → TEST CASE → EXECUTION → EVIDENCE → FINDING → VERDICT (DICTAMEN)`
- **Orthogonal classification:** Evidence states (*Verified, Observed, Inconclusive, Not Tested*) are kept strictly separate from finding categories (*Normal, Observation, Deficiency, Critical*). Absence of evidence is not evidence of absence.
- **Professional judgment:** Verdicts are not subordinated to automated scores. **CNHI** remains out of operation with no approved formula, weighting, or threshold.
- **Product independence:** **Chrysalis LinkWatch** is an independent, complementary product; it may provide historical context, but it is never a requirement for CNAF and does not issue findings or verdicts.

## Repository Structure & Catalog Index
- `core/` — Constitutional governance and terminology (`CNAF-CORE-01` through `CNAF-CORE-07`; `CNAF-CORE-08` excluded in V1).
- `methodology/` — Assessment lifecycle specification (`CNAF-METH-01`).
- `evidence-classification/` — Chain of custody, integrity, and orthogonal classification (`CNAF-EVID-01`, `CNAF-CLS-01`).
- `reporting/` — Report structure and traceability rules (`CNAF-RPT-01`).
- `domains/` — Nine V1 evaluation domains (`CNAF-DOM-DISC`, `WAN`, `LAN`, `STB`, `TRF`, `QOS`, `STR`, `SEC`, `CONF`).
- `test-cases/` — Test case catalog specification and V1 baseline seed (`CNAF-TC-01`).
- `procedures/` — Technical procedure specification and maturity model (*Documented*, *Technically Reviewed*, *Operationally Validated* — `CNAF-TP-01`).
- `references/` — Informative crosswalk and non-certification reference mapping (`CNAF-REF-CROSSWALK`).
- `complementary-docs/` — Executive summaries and entity/methodology diagrams (ES/EN PDFs with corporate letterhead).
- `examples/` — Anonymized illustrative audit sample (`Audit Sample 01`, ES/EN PDFs with corporate letterhead).

## Provenance & Non-Endorsement
Reading, citing, adapting, or forking CNAF **does not imply endorsement, certification, or sponsorship** by Chrysalis Network Solutions. External references (such as ITU-T, NIST CSF 2.0, IEEE, ISO, INDAUTOR, IMPI, or Zenodo) are informative only. See [NOTICE.md](./NOTICE.md), [LICENSE.md](./LICENSE.md), and [VERSIONING.md](./VERSIONING.md).

## Repository Governance
- `LICENSE.md` — Open documentation license terms (proposal/review pending legal validation).
- `NOTICE.md` — Ownership, provenance, and non-endorsement clause.
- `VERSIONING.md` — Semantic versioning, lifecycle tags, and document vs. procedure maturity rules.