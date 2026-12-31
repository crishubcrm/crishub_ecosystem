# Documentation versioning

Each public document that describes a product states:

- the documentation date
- the product source revision it reflects
- whether a fact was verified in source, on a live URL, or inferred

A tagged product release is not the same thing as a documentation edition. CASMIQ has **no published release tag** in the product repository as of 31 December 2026. Documentation therefore cites the Git commit of `main`.

| Field | Meaning |
|---|---|
| Documentation date | Day the public text was written or revised |
| Source revision | Commit of the private product repository that was read |
| Live check | Public URL opened on the documentation date, without signing in |
| Inferred | Reasonable reading of source or a live page that was not independently re-tested |

When source and an older document disagree, the source and the live check win. The older statement is corrected or listed as a discrepancy.

This repository is public. Product source stays in separate private repositories. See [DOCUMENTATION-POLICY.md](DOCUMENTATION-POLICY.md).

Current CASMIQ edition: [products/casmiq/README.md](products/casmiq/README.md).
