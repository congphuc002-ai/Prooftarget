# ProofTarget Free 0.16.2 beta

[Tiếng Việt](README.vi.md) · [Release v0.16.2-beta.1](https://github.com/congphuc002-ai/Prooftarget/releases/tag/v0.16.2-beta.1)

Check whether the edits in a returned CSV match a separately approved list. ProofTarget flags both missed edits and changes outside the plan using a stable ID, even when rows move. It checks supplied files, not who made the edits or what happened between snapshots.

## Try it offline

1. Download **ProofTarget-Free-0162.zip** from the release assets, not the automatic **Source code** archive. Extract the ZIP and open the included HTML in Edge or Chrome. No account or installation is required.
2. Choose the before, plan and after files in the included Examples folder. Use `sku` as the ID. Expect one correct edit, one missed edit and two unexpected changes. Replace the after file with `04-corrected.csv`: expect two correct edits and no unexpected changes.
3. Or use the separate [40-row catalog exercise](demo/40/). All its records are fictional.

Free accepts up to 100 data rows per file. Selected data is processed locally. Read the terms and privacy notice inside the ZIP; Free is not open source and the development repository is not published. The browser JavaScript in the app can be inspected.

This beta was tested in Chromium on Linux. The exact extracted Free 0.16.2 ZIP passed a CSV smoke test in automated Edge 159 on Windows 11: the mismatched fixture found one missed and two unexpected changes; the corrected fixture agreed. This was a local automated test, not a GitHub download, full Windows Pro test or checkout. Keep backups and review results before relying on them.

## ProofTarget Pro

[Upgrade to ProofTarget Pro on Gumroad](https://congphuc.gumroad.com/l/uylgw) · **USD 5.99 one-time**. Pro adds up to 10,000 rows per file, shareable reports and review of compatible JSON workflow evidence. The Free download above stays free and does not require an account.
