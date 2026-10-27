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

The line-link audit uses application commit `e9d40ad65d0577448c38c67a9dbde44b65f04578`, which is also the current `main` HEAD at this review. Wiki walkthroughs already referenced that SHA, so there were no source changes to synchronize. The counts below measure **nonblank lines included in anchored source ranges**, not independently explained statements. A line with several operations can count once here; therefore these counts do not establish 100% semantic coverage. The four priority pages received focused statement-level review. Other pages were inspected for obvious omissions and selected API/auth explanations were expanded; their existing grouped explanations remain a lower-granularity review.

| Source file | Physical lines | Line-linked nonblank lines | Unlinked nonblank lines | Review level |
| --- | ---: | --- | --- | --- |
| `client/src/main.tsx` | 11 | 10 / 10 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Main)) | None; blank separators excluded | Grouped explanation |
| `client/src/App.tsx` | 26 | 24 / 24 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-App)) | None; blank separators excluded | Grouped explanation |
| `client/src/auth.tsx` | 20 | 19 / 19 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Auth)) | None; blank separators excluded | Grouped explanation |
| `client/src/api.ts` | 41 | 39 / 39 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-API)) | None; blank separators excluded | Grouped review; targeted expansion |
| `client/src/types.ts` | 18 | 18 / 18 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Types)) | None; blank separators excluded | Grouped explanation |
| `client/src/vite-env.d.ts` | 1 | 1 / 1 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Vite-Types)) | None; blank separators excluded | Grouped explanation |
| `client/src/pages/LoginPage.tsx` | 38 | 37 / 37 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-LoginPage)) | None; blank separators excluded | Grouped explanation |
| `client/src/pages/DashboardPage.tsx` | 40 | 39 / 39 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-DashboardPage)) | None; blank separators excluded | Detailed statement review |
| `client/src/components/ClaimUI.tsx` | 85 | 82 / 82 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-ClaimUI)) | None; blank separators excluded | Detailed statement review |
| `client/src/components/ReimbursementPanel.tsx` | 86 | 82 / 82 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-ReimbursementPanel)) | None; blank separators excluded | Detailed statement review |
| `client/src/styles.css` | 9 | 9 / 9 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Styles)) | None; blank separators excluded | Grouped explanation |
| `server/src/server.ts` | 8 | 7 / 7 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Server)) | None; blank separators excluded | Grouped explanation |
| `server/src/app.ts` | 23 | 22 / 22 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-App)) | None; blank separators excluded | Grouped explanation |
| `server/src/config/env.ts` | 16 | 14 / 14 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Environment)) | None; blank separators excluded | Grouped explanation |
| `server/src/middleware/auth.ts` | 27 | 24 / 24 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Middleware)) | None; blank separators excluded | Grouped review; targeted expansion |
| `server/src/utils/http.ts` | 33 | 30 / 30 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-HTTP-Utilities)) | None; blank separators excluded | Grouped explanation |
| `server/src/validators/schemas.ts` | 34 | 31 / 31 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Validators)) | None; blank separators excluded | Grouped explanation |
| `server/src/models/User.ts` | 22 | 18 / 18 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-User-Model)) | None; blank separators excluded | Grouped explanation |
| `server/src/models/Claim.ts` | 90 | 82 / 82 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Model)) | None; blank separators excluded | Grouped explanation |
| `server/src/models/Receipt.ts` | 19 | 16 / 16 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Receipt-Model)) | None; blank separators excluded | Grouped explanation |
| `server/src/routes/auth.ts` | 32 | 28 / 28 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Routes)) | None; blank separators excluded | Grouped explanation |
| `server/src/routes/claims.ts` | 206 | 192 / 192 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claims-Routes)) | None; blank separators excluded | Detailed statement review |
| `server/src/services/ai.service.ts` | 40 | 37 / 37 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Gemini-Service)) | None; blank separators excluded | Grouped explanation |
| `server/src/services/claimAnalysis.service.ts` | 18 | 17 / 17 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Analysis-Service)) | None; blank separators excluded | Grouped explanation |
| `server/src/services/reimbursement.service.ts` | 75 | 68 / 68 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Reimbursement-Service)) | None; blank separators excluded | Grouped explanation |
| `server/src/scripts/seedAdmin.ts` | 18 | 17 / 17 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Seed-Admin)) | None; blank separators excluded | Grouped explanation |
| `server/tests/api.test.ts` | 178 | 166 / 166 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Test-API)) | None; blank separators excluded | Grouped explanation |
| `server/tests/ai.test.ts` | 20 | 19 / 19 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Test-Gemini)) | None; blank separators excluded | Grouped explanation |
| `server/tests/claim-model.test.ts` | 30 | 26 / 26 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Test-Claim-Model)) | None; blank separators excluded | Grouped explanation |
| `.gitignore` | 9 | 9 / 9 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Gitignore)) | None; blank separators excluded | Grouped explanation |
| `package.json` | 12 | 12 / 12 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Root-Package)) | None; blank separators excluded | Grouped explanation |
| `client/package.json` | 18 | 18 / 18 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Client-Package)) | None; blank separators excluded | Grouped explanation |
| `client/index.html` | 1 | 1 / 1 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Client-HTML)) | None; blank separators excluded | Grouped explanation |
| `client/vite.config.ts` | 3 | 3 / 3 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Vite)) | None; blank separators excluded | Grouped explanation |
| `client/tsconfig.json` | 9 | 9 / 9 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Client-Tsconfig)) | None; blank separators excluded | Grouped explanation |
| `client/vercel.json` | 1 | 1 / 1 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Vercel)) | None; blank separators excluded | Grouped explanation |
| `client/.env.example` | 1 | 1 / 1 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Client-Env)) | None; blank separators excluded | Grouped explanation |
| `server/package.json` | 39 | 39 / 39 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Server-Package)) | None; blank separators excluded | Grouped explanation |
| `server/tsconfig.json` | 14 | 14 / 14 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Server-Tsconfig)) | None; blank separators excluded | Grouped explanation |
| `server/.env.example` | 10 | 10 / 10 ([walkthrough](https://github.com/MaazPro/caretrack/wiki/Code-Config-Server-Env)) | None; blank separators excluded | Grouped explanation |

`package-lock.json` is a generated dependency resolution record and is covered at manifest level in the [Tests and Configuration Reference](https://github.com/MaazPro/caretrack/wiki/Tests-and-Configuration-Reference); it is excluded from statement-level walkthroughs. The nine existing README and `docs/` files are reviewed inputs, listed in the [Source File Index](https://github.com/MaazPro/caretrack/wiki/Source-File-Index), rather than executable source.

## Semantic review and remaining gaps

- **Detailed review:** `ClaimUI.tsx`, `ReimbursementPanel.tsx`, `DashboardPage.tsx`, and `server/src/routes/claims.ts` now unpack the main nested UI branches, callbacks, validation, database conditions, and success/failure paths independently, with short excerpts where the control flow is hard to read.
- **Targeted expansion:** `client/src/api.ts` and `server/src/middleware/auth.ts` now separate binary error decoding, toast guidance, authentication failures, and role failure paths.
- **Grouped review:** The remaining 20 frontend/backend runtime walkthroughs retain line-linked, grouped explanations. The audit found no source-version mismatch or missing file, but it did not prove that every operation on their dense physical lines has its own explanation. This is the remaining documentation depth gap. The three tests and eleven configuration/template walkthroughs retain their prior level of detail.
- **Runtime verification:** Documentation was compared with source only. Builds, tests, deployed behavior, and external Gemini/MongoDB services were not run in this documentation task.

## Exclusions

Generated `dist/` output, `node_modules/`, local `.env` files, coverage output, logs, TypeScript build information, and Git metadata are excluded from individual technical entries. They are not part of the tracked file inventory and may contain local or generated data. The checked-in `.env.example` templates **are** covered; no private environment values are copied into the Wiki.

This is documentation verification against source files, not a run of the application, its automated tests, live Gemini, MongoDB Atlas, Vercel, or Render. See [Testing](https://github.com/MaazPro/caretrack/wiki/Testing) for what the checked-in tests cover and where live checks remain necessary.
