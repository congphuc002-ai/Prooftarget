# ProofTarget Free 0.16.2 beta

Tag: `v0.16.2-beta.1`

Attach only `ProofTarget-Free-0162.zip` and `SHA256SUMS.txt`. No Pro, sources, QA bundles or owner manifests.

- Offline CSV review against an approved plan, up to 100 rows per file.
- Confirmed: exact ZIP matches SHA-256; Chromium/Linux regression results reported in the build handoff.
- The exact extracted Free 0.16.2 ZIP passed a CSV smoke test in automated Edge 159 on Windows 11: the mismatched fixture found one missed and two unexpected changes; the corrected fixture agreed. This was a local automated test, not a GitHub download, full Windows Pro test or checkout.
- Not yet confirmed: public GitHub download, checkout or external customer testing.
- After publication: open the tag link signed out and verify the downloaded ZIP against SHA-256.
