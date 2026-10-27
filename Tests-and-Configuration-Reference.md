# Tests and configuration file reference

All paths are relative to the [`caretrack` repository](https://github.com/MaazPro/caretrack/tree/main). These files define how the application is installed, built, deployed, configured, and tested. Runtime source is documented in [Frontend File Reference](https://github.com/MaazPro/caretrack/wiki/Frontend-File-Reference) and [Backend File Reference](https://github.com/MaazPro/caretrack/wiki/Backend-File-Reference).

## Test files

### [`server/tests/api.test.ts`](https://github.com/MaazPro/caretrack/blob/main/server/tests/api.test.ts)

**Purpose and flow:** Vitest/Supertest API checks build `createApp()` without a live MongoDB connection, mock User/Claim/Receipt persistence and AI analysis, and send HTTP requests with synthetic customer/admin JWTs. **Inputs/outputs:** fixture requests and mock responses in; assertions for statuses, response bodies, model calls, and PDF bytes out. **Coverage:** customer registration, login, role enforcement, fake receipt rejection, immediate claim response and async AI updates, pagination, status history, retry eligibility, voucher issue/duplicate prevention, code check, receipt attestation, collection, and customer voucher ownership. **Limit:** mocked persistence does not verify real MongoDB transactions or deployed endpoints; test credentials are synthetic fixtures.

### [`server/tests/ai.test.ts`](https://github.com/MaazPro/caretrack/blob/main/server/tests/ai.test.ts)

**Purpose and flow:** Stubs global `fetch` and exercises `analyzeClaim` with a valid structured response, malformed result, and provider rejection. **Inputs/outputs:** synthetic claim text and mock Gemini payloads in; validated result or thrown error assertions out. **Dependencies:** Vitest and the AI service. **Limit/security:** does not call Gemini or use a live API key; environment values in the file are test fixtures.

### [`server/tests/claim-model.test.ts`](https://github.com/MaazPro/caretrack/blob/main/server/tests/claim-model.test.ts)

**Purpose and flow:** Instantiates real Mongoose `Claim` documents and runs document validation without connecting to MongoDB. **Inputs/outputs:** base claim and optional voucher fixtures in; assertions that no voucher is valid, a complete voucher is valid, and an incomplete voucher fails. **Relationships:** directly guards the optional reimbursement schema used by claim submission. **Limit:** validation tests do not verify database indexes or persistence.

## Workspace and dependency files

### [`package.json`](https://github.com/MaazPro/caretrack/blob/main/package.json)

**Purpose:** Root npm workspace manifest for `client` and `server`. **Inputs/outputs:** scripts run both dev processes, both builds, server tests, or admin seed; `concurrently` is its development dependency. **Relationship:** root of local and CI commands. It contains no runtime secrets.

### [`package-lock.json`](https://github.com/MaazPro/caretrack/blob/main/package-lock.json)

**Purpose:** npm's resolved dependency graph for reproducible `npm ci` installs across the workspace. **Inputs/outputs:** read by npm; no application exports or request flow. It should change only when dependencies change. It is not an environment or credentials file.

### [`client/package.json`](https://github.com/MaazPro/caretrack/blob/main/client/package.json)

**Purpose:** Browser workspace dependencies and `dev`, `build`, `preview` scripts. **Inputs/outputs:** Vite dev server and built `dist` assets; TypeScript runs before build. **Relationships:** React, Ant Design, Router, Query, Axios, and Day.js support the client files. Build-time `VITE_` variables become public assets; no secret belongs here.

### [`server/package.json`](https://github.com/MaazPro/caretrack/blob/main/server/package.json)

**Purpose:** API dependencies and `dev`, `build`, `start`, `test`, `seed:admin` scripts. **Inputs/outputs:** `tsx` watches TypeScript, `tsc` emits `dist`, Node starts the compiled API, Vitest runs tests. **Relationships:** Express, Mongoose, Zod, Multer, JWT, bcrypt, pdf-lib, and supporting middleware. Secrets come from environment rather than the manifest.

### [`.gitignore`](https://github.com/MaazPro/caretrack/blob/main/.gitignore)

**Purpose:** Prevents local `node_modules`, `dist`, `.env` variants, coverage, logs, TypeScript build info, and `.DS_Store` from being added by ordinary Git commands. **Input/output:** Git ignore matching only. It explicitly allows `.env.example` templates. Review staged files before commits because ignore rules cannot remove secrets already committed.

## Browser configuration

### [`client/index.html`](https://github.com/MaazPro/caretrack/blob/main/client/index.html)

**Purpose:** Vite HTML entry with viewport/theme metadata, `root` element, and module script for `src/main.tsx`. **Inputs/outputs:** delivered HTML shell; React mounts into its root. No form logic or secrets.

### [`client/vite.config.ts`](https://github.com/MaazPro/caretrack/blob/main/client/vite.config.ts)

**Purpose:** Enables `@vitejs/plugin-react` in the Vite build. **Inputs/outputs:** Vite configuration; no custom proxy, secret injection, or route behavior. The public API URL is read by `api.ts` at build/runtime.

### [`client/tsconfig.json`](https://github.com/MaazPro/caretrack/blob/main/client/tsconfig.json)

**Purpose:** Strict client TypeScript settings for ES2022, DOM libraries, bundler resolution, React JSX, isolated modules, no emit, and unused-code checks. **Inputs/outputs:** compiler checks for `src` and `vite.config.ts`; Vite emits browser assets separately.

### [`client/vercel.json`](https://github.com/MaazPro/caretrack/blob/main/client/vercel.json)

**Purpose:** Rewrites every client route to `/index.html` for the React single-page router on Vercel. **Inputs/outputs:** Vercel routing configuration; it does not proxy `/api` or contain secrets. The browser calls the configured external API directly.

### [`client/.env.example`](https://github.com/MaazPro/caretrack/blob/main/client/.env.example)

**Purpose:** Template for the public `VITE_API_BASE_URL`, shown with a local `/api` URL. **Inputs/outputs:** copied to ignored `client/.env` for local use or set in Vercel. `VITE_` values are bundled into the client and must not be private credentials.

## Server configuration

### [`server/tsconfig.json`](https://github.com/MaazPro/caretrack/blob/main/server/tsconfig.json)

**Purpose:** Strict TypeScript compilation from `server/src` to `server/dist`, targeting ES2022 with NodeNext modules/resolution. **Inputs/outputs:** TypeScript source in, compiled Node JavaScript out. Its `src` include excludes test files from the production build.

### [`server/.env.example`](https://github.com/MaazPro/caretrack/blob/main/server/.env.example)

**Purpose:** Placeholder list of API/seed variables: port, MongoDB URI, JWT secret, optional Gemini settings, client origin, fictional pickup address, and admin seed name/email/password. **Inputs/outputs:** copied to ignored `server/.env` or configured privately on Render; `getEnv` validates runtime fields. The template contains no actual key or password. `ADMIN_*` are read by the seed script, not the web app routes.
