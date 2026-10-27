# Configuration walkthrough: `server/package.json`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/package.json) · **39 lines**.

| Lines | Explanation |
| --- | --- |
| [1–5](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/package.json#L1-L5) | Names/version the private API workspace and enables ES modules, matching NodeNext TypeScript output. |
| [6–12](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/package.json#L6-L12) | `dev` watches source with tsx; `build` emits server JavaScript; `start` runs compiled entry; `test` runs Vitest; `seed:admin` executes the TypeScript seed. Start expects `dist/server.js` from a successful build. |
| [13–25](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/package.json#L13-L25) | Runtime packages: bcrypt hashes, CORS/Helmet/rate-limit protect HTTP, dotenv loads environment, Express routes, JWT signs/verifies, Mongoose persists, Multer parses receipt uploads, pdf-lib creates voucher PDFs, and Zod validates inputs. |
| [26–39](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/package.json#L26-L39) | Type definitions support TypeScript; Supertest and Vitest run API/unit tests; tsx executes TS in development/seed; compiler emits production code. Lockfile resolves exact versions. No environment secret is in the manifest. |

**Related walkthroughs:** [root workspace](https://github.com/MaazPro/caretrack/wiki/Code-Config-Root-Package), [server TypeScript](https://github.com/MaazPro/caretrack/wiki/Code-Config-Server-Tsconfig), [server entry](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Server).
