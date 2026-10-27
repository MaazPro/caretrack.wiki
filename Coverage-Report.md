# Documentation coverage report

The [Source File Index](https://github.com/MaazPro/caretrack/wiki/Source-File-Index) is the itemized coverage ledger. It lists each tracked application file and the Wiki page that explains it. The inventory was derived from `git ls-files` on the `caretrack` repository's `main` branch; the repository had a clean working tree during analysis.

| Tracked category | Count | Coverage |
| --- | ---: | --- |
| Client source | 11 | 11 individual entries in [Frontend File Reference](https://github.com/MaazPro/caretrack/wiki/Frontend-File-Reference) |
| Server runtime source | 15 | 15 individual entries in [Backend File Reference](https://github.com/MaazPro/caretrack/wiki/Backend-File-Reference) |
| Server tests | 3 | 3 individual entries in [Tests and Configuration Reference](https://github.com/MaazPro/caretrack/wiki/Tests-and-Configuration-Reference) |
| Configuration, manifests, lockfile, templates | 12 | 12 individual entries in [Tests and Configuration Reference](https://github.com/MaazPro/caretrack/wiki/Tests-and-Configuration-Reference) |
| Existing README and `docs/` files | 9 | 9 reviewed inputs mapped to Wiki destinations in [Source File Index](https://github.com/MaazPro/caretrack/wiki/Source-File-Index) |
| **Total tracked** | **50** | **50 inventoried; 41 technical entries and 9 reviewed documentation inputs** |

## Commit-pinned line walkthrough coverage

The table below was checked against source commit `e9d40ad65d0577448c38c67a9dbde44b65f04578`. Each walkthrough links to its file and covers every nonblank source line, including structural closing lines. “None” in the uncovered column means every nonblank line is linked and explained or included in an explained range; it does not imply tests executed or behavior verified at runtime.

| Source file | Physical lines | Documented nonblank lines | Uncovered meaningful lines | Status |
| --- | ---: | --- | --- | --- |
| `client/src/main.tsx` | 11 | 10 / 10 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Main)) | None; blank separators excluded | Covered |
| `client/src/App.tsx` | 26 | 24 / 24 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-App)) | None; blank separators excluded | Covered |
| `client/src/auth.tsx` | 20 | 19 / 19 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Auth)) | None; blank separators excluded | Covered |
| `client/src/api.ts` | 41 | 39 / 39 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-API)) | None; blank separators excluded | Covered |
| `client/src/types.ts` | 18 | 18 / 18 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Types)) | None; blank separators excluded | Covered |
| `client/src/vite-env.d.ts` | 1 | 1 / 1 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Vite-Types)) | None; blank separators excluded | Covered |
| `client/src/pages/LoginPage.tsx` | 38 | 37 / 37 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-LoginPage)) | None; blank separators excluded | Covered |
| `client/src/pages/DashboardPage.tsx` | 40 | 39 / 39 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-DashboardPage)) | None; blank separators excluded | Covered |
| `client/src/components/ClaimUI.tsx` | 85 | 82 / 82 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-ClaimUI)) | None; blank separators excluded | Covered |
| `client/src/components/ReimbursementPanel.tsx` | 86 | 82 / 82 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-ReimbursementPanel)) | None; blank separators excluded | Covered |
| `client/src/styles.css` | 9 | 9 / 9 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Styles)) | None; blank separators excluded | Covered |
| `server/src/server.ts` | 8 | 7 / 7 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Server)) | None; blank separators excluded | Covered |
| `server/src/app.ts` | 23 | 22 / 22 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-App)) | None; blank separators excluded | Covered |
| `server/src/config/env.ts` | 16 | 14 / 14 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Environment)) | None; blank separators excluded | Covered |
| `server/src/middleware/auth.ts` | 27 | 24 / 24 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Middleware)) | None; blank separators excluded | Covered |
| `server/src/utils/http.ts` | 33 | 30 / 30 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-HTTP-Utilities)) | None; blank separators excluded | Covered |
| `server/src/validators/schemas.ts` | 34 | 31 / 31 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Validators)) | None; blank separators excluded | Covered |
| `server/src/models/User.ts` | 22 | 18 / 18 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-User-Model)) | None; blank separators excluded | Covered |
| `server/src/models/Claim.ts` | 90 | 82 / 82 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Model)) | None; blank separators excluded | Covered |
| `server/src/models/Receipt.ts` | 19 | 16 / 16 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Receipt-Model)) | None; blank separators excluded | Covered |
| `server/src/routes/auth.ts` | 32 | 28 / 28 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Routes)) | None; blank separators excluded | Covered |
| `server/src/routes/claims.ts` | 206 | 192 / 192 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claims-Routes)) | None; blank separators excluded | Covered |
| `server/src/services/ai.service.ts` | 40 | 37 / 37 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Gemini-Service)) | None; blank separators excluded | Covered |
| `server/src/services/claimAnalysis.service.ts` | 18 | 17 / 17 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Analysis-Service)) | None; blank separators excluded | Covered |
| `server/src/services/reimbursement.service.ts` | 75 | 68 / 68 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Reimbursement-Service)) | None; blank separators excluded | Covered |
| `server/src/scripts/seedAdmin.ts` | 18 | 17 / 17 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Seed-Admin)) | None; blank separators excluded | Covered |
| `server/tests/api.test.ts` | 178 | 166 / 166 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Test-API)) | None; blank separators excluded | Covered |
| `server/tests/ai.test.ts` | 20 | 19 / 19 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Test-Gemini)) | None; blank separators excluded | Covered |
| `server/tests/claim-model.test.ts` | 30 | 26 / 26 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Test-Claim-Model)) | None; blank separators excluded | Covered |
| `.gitignore` | 9 | 9 / 9 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Gitignore)) | None; blank separators excluded | Covered |
| `package.json` | 12 | 12 / 12 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Root-Package)) | None; blank separators excluded | Covered |
| `client/package.json` | 18 | 18 / 18 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Client-Package)) | None; blank separators excluded | Covered |
| `client/index.html` | 1 | 1 / 1 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Client-HTML)) | None; blank separators excluded | Covered |
| `client/vite.config.ts` | 3 | 3 / 3 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Vite)) | None; blank separators excluded | Covered |
| `client/tsconfig.json` | 9 | 9 / 9 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Client-Tsconfig)) | None; blank separators excluded | Covered |
| `client/vercel.json` | 1 | 1 / 1 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Vercel)) | None; blank separators excluded | Covered |
| `client/.env.example` | 1 | 1 / 1 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Client-Env)) | None; blank separators excluded | Covered |
| `server/package.json` | 39 | 39 / 39 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Server-Package)) | None; blank separators excluded | Covered |
| `server/tsconfig.json` | 14 | 14 / 14 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Server-Tsconfig)) | None; blank separators excluded | Covered |
| `server/.env.example` | 10 | 10 / 10 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Server-Env)) | None; blank separators excluded | Covered |

`package-lock.json` is a generated dependency resolution record and is covered at manifest level in the [Tests and Configuration Reference](https://github.com/MaazPro/caretrack/wiki/Tests-and-Configuration-Reference); it is excluded from statement-level walkthroughs. The nine existing README and `docs/` files are reviewed inputs, listed in the [Source File Index](https://github.com/MaazPro/caretrack/wiki/Source-File-Index), rather than executable source.

## Exclusions

Generated `dist/` output, `node_modules/`, local `.env` files, coverage output, logs, TypeScript build information, and Git metadata are excluded from individual technical entries. They are not part of the tracked file inventory and may contain local or generated data. The checked-in `.env.example` templates **are** covered; no private environment values are copied into the Wiki.

This is documentation verification against source files, not a run of the application, its automated tests, live Gemini, MongoDB Atlas, Vercel, or Render. See [Testing](https://github.com/MaazPro/caretrack/wiki/Testing) for what the checked-in tests cover and where live checks remain necessary.
