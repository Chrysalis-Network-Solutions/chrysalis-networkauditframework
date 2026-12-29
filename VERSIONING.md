# Document Versioning & Lifecycle

Because CNAF is a documentation and methodological framework (with no executable code), version control prioritizes the traceability of definitions, taxonomies, and evidence rules.

## Documentation SemVer (`MAJOR.MINOR.PATCH`)
- **MAJOR (`X.0.0`):** Incompatible structural or methodological changes affecting the traceability chain, canonical taxonomy, or evidence/finding separation.
- **MINOR (`0.X.0`):** Backward-compatible additions of domains, test cases, reference procedures, or informational crosswalks.
- **PATCH (`0.0.X`):** Editorial fixes, errata, wording clarifications, or formatting adjustments.

## Release Tags
- Pre-releases: `v0.1.0-draft`, `v0.9.0-rc.1`
- Stable releases: `v1.0.0` and subsequent versions

## Lifecycle States
- **Document states:** `Draft` → `Under Review` → `Approved` → `Published` → `Superseded` → `Deprecated` (*Approved* and *Published* are distinct states).
- **Technical procedure maturity (`TP`):** `Documented`, `Technically Reviewed`, `Operationally Validated`.

## Canonical Source
This GitHub repository is the canonical source via immutable tags and release checksums (e.g., SHA-256). Official Chrysalis channels link to exact published versions rather than maintaining editable duplicates.