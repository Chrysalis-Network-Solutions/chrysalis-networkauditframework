# Chrysalis NetAudit Framework (CNAF)

**Ownership & Authorship:** Chrysalis Network Solutions  
**Type:** Hybrid Methodological Framework (*Methodological Framework + Technical Reference Procedures*)  
**Status:** Active Development

## Overview
**Chrysalis NetAudit Framework (CNAF)** is a vendor-, OS-, and tool-agnostic methodological framework for the structured, reproducible, and evidence-based evaluation of network infrastructures.

- **Not software:** This repository hosts framework specifications, taxonomy, governance rules, and reference documentation. It does not ship executables or automated execution platforms.
- **Methodology over tooling:** The methodology holds authority over technical procedures and tools. Automation is optional and progressive.
- **Open documentation layer:** CNAF is designed for open reading, study, and reference with no "black boxes" and no automated scoring replacing professional judgment.
- **Scope:** Comprehensive and specialized network evaluations across connectivity, performance, stability, traffic, QoS, stress, security, and configuration, without turning the framework into an offensive pentesting methodology.

## Core Principles & Boundaries
- **Traceability chain:** `AUDIT → ASSESSMENT → TEST CASE → EXECUTION → EVIDENCE → FINDING → VERDICT`
- **Orthogonal classification:** Evidence states (*Verified, Observed, Inconclusive, Not Tested*) are kept strictly separate from finding categories (*Normal, Observation, Deficiency, Critical*). Absence of evidence is not evidence of absence.
- **Professional judgment:** Verdicts are not subordinated to automated scores. **CNHI** remains a future conceptual line with no approved formula, weighting, or threshold.
- **Product independence:** **Chrysalis LinkWatch** is an independent, complementary product; it may provide historical context, but it is never a requirement for CNAF and does not issue findings or verdicts.

## Provenance & Non-Endorsement
Reading, citing, adapting, or forking CNAF **does not imply endorsement, certification, or sponsorship** by Chrysalis Network Solutions. See [NOTICE](./NOTICE), [LICENSE](./LICENSE), and [VERSIONING.md](./VERSIONING.md).

## Repository Governance
- `LICENSE` — Open documentation license terms.
- `NOTICE` — Ownership, provenance, and non-endorsement clause.
- `VERSIONING.md` — Semantic versioning and document lifecycle rules.