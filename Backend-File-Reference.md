# Backend file reference

Paths are relative to `caretrack`. This page covers every backend runtime source file. Tests and manifests are in [Tests and Configuration Reference](https://github.com/MaazPro/caretrack/wiki/Tests-and-Configuration-Reference); the complete inventory is in [Source File Index](https://github.com/MaazPro/caretrack/wiki/Source-File-Index).

## Bootstrap and cross-cutting modules

### [`server/src/server.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/server.ts)

**Purpose and flow:** Process entry point. It reads validated configuration, calls `mongoose.connect(MONGODB_URI)`, and only then starts `createApp().listen(PORT)`. **Inputs/outputs:** environment variables in, running HTTP listener out. **Dependencies:** `app.ts`, `config/env.ts`, Mongoose. **Failure/security:** database connection errors are logged and set a failing process exit code; no server starts without the database.

### [`server/src/app.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/app.ts)

**Purpose and export:** `createApp()` assembles Express. **Inputs/outputs:** reads `CLIENT_URL`; returns an app used by the server and Supertest. **Flow:** disables `x-powered-by`, adds Helmet, CORS, 100 KB JSON parsing, `/api/health`, a 30-per-15-minute auth rate limiter, auth/customer/admin routers, 404, and shared error handler. **Security/error:** CORS origin is configured from the server environment; rate limiting applies only to `/api/auth`; unmatched routes become JSON 404 errors.

### [`server/src/config/env.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/config/env.ts)

**Purpose and export:** `getEnv()` parses `process.env` with Zod after loading dotenv. **Inputs/outputs:** accepts process environment implicitly; returns typed settings for port, MongoDB URI, JWT secret, optional Gemini key, model, client URL, and pickup address. **Relationships:** used by startup, auth, claims, AI, and admin seed. **Validation/security:** URI must be nonempty; JWT secret at least 32 characters; client URL must be a URL; pickup address is 10–200 characters. Defaults include port 5000, Gemini model `gemini-2.5-flash`, local client URL, and a fictional address. It does not expose values to the browser.

### [`server/src/middleware/auth.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/middleware/auth.ts)

**Purpose and exports:** `requireAuth`, `requireRole`, and Express request `auth` typing. **Inputs/outputs:** reads `Authorization: Bearer ...`, verifies JWT with `JWT_SECRET`, and sets `req.auth = { id, role }` for downstream routes. `requireRole` checks that role. **Relationships:** installed on customer/admin routers and `/auth/me`. **Validation/security:** rejects missing, malformed, expired, or unexpected JWT payloads with `401`; wrong role yields `403`. It trusts a valid token's subject and role; claim routes separately check customer ownership.

### [`server/src/utils/http.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/utils/http.ts)

**Purpose and exports:** `HttpError`, `asyncRoute`, `errorHandler`. **Inputs/outputs:** `asyncRoute` forwards async failures to Express; `errorHandler` turns exceptions into status and JSON body. **Relationships:** used by both routers and `app.ts`. **Error/security:** maps invalid JSON, oversized body, Zod, Multer, explicit HTTP errors, duplicate keys, and unexpected errors. Unexpected details are logged server-side and replaced with a safe public `500` message. Validation details are returned as field arrays.

### [`server/src/validators/schemas.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/validators/schemas.ts)

**Purpose and exports:** Zod schemas for registration, login, claims, lists, admin updates, voucher issue/verify/collect. **Inputs/outputs:** route body/query input is parsed into trimmed/coerced typed values or throws `ZodError`. **Dependencies:** enum arrays from `models/Claim.ts`. **Validation/security:** email is normalized, claim dates are bounded, pagination/search lengths are capped, amounts require two-decimal precision, codes are uppercased and format checked, and collection requires literal `true` receipt attestation. See [Validation](https://github.com/MaazPro/caretrack/wiki/Validation).

## Models

### [`server/src/models/User.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/models/User.ts)

**Purpose and exports:** `roles`, `Role`, `UserDocument`, and Mongoose `User` model. **Inputs/outputs:** persists name, unique normalized email, password hash, role, timestamps. **Relationships:** auth router creates/reads users; claims reference a user; voucher PDFs read customer name. **Validation/security:** role enum defaults to customer; password hash is excluded from ordinary selects and selected explicitly for login. Public user responses omit it.

### [`server/src/models/Claim.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/models/Claim.ts)

**Purpose and exports:** claim/status/category/priority/AI/reimbursement enums and types, `ClaimDocument`, Mongoose `Claim`. **Inputs/outputs:** persists product issue, customer/receipt references, status/history, optional AI result, optional embedded reimbursement, timestamps. **Relationships:** central model for claim routes, AI persistence, PDF data, and validator enums. **Validation/security:** status and category enums, required identifiers/issue fields, optional single reimbursement subdocument with required voucher fields only when present. Unique claim number and sparse unique voucher-code indexes plus query indexes; server routes enforce status transitions and owner access rather than the model doing so. See [Database Models](https://github.com/MaazPro/caretrack/wiki/Database-Models).

### [`server/src/models/Receipt.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/models/Receipt.ts)

**Purpose and exports:** `ReceiptDocument`, Mongoose `Receipt`. **Inputs/outputs:** stores generated/original names, MIME type, size, and file bytes with creation time. **Relationships:** claim creation writes it and records its ID; authorized receipt routes select its bytes. **Validation/security:** all fields required; `data` has `select: false`, preventing routine queries from loading binary contents. It relies on route-level size/type/signature and ownership checks.

## Routes

### [`server/src/routes/auth.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/routes/auth.ts)

**Purpose and export:** `authRouter` with `/register`, `/login`, `/me`; helpers `publicUser` and `tokenFor` are internal. **Inputs/outputs:** Zod-validated name/email/password in; public user and one-day JWT out. **Flow:** register checks duplicate email, bcrypt-hashes at cost 12, and creates `CUSTOMER`; login explicitly selects hash and compares; `/me` returns the current user. **Dependencies:** `User`, auth middleware, environment secret, HTTP errors. **Error/security:** invalid credentials or missing account yield `401`; duplicate email yields `409`; password hash never appears in responses.

### [`server/src/routes/claims.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/routes/claims.ts)

**Purpose and exports:** `claimsRouter` for customers and `adminRouter` for admins. **Inputs/outputs:** multipart claim fields, filters, IDs, updates, AI retry, voucher commands in; JSON claim/list/stats or protected receipt/PDF bytes out. **Flow:** customer creation validates upload, saves receipt then claim, returns `201`, and starts optional AI work. Customer list/detail are owner scoped. Admin list/detail search and populate users; update changes status/note and history. Conditional updates issue and collect vouchers, and an AI retry condition claims eligible work. Shared `sendReceipt`/`sendVoucher` handlers serve authorized binaries. **Dependencies:** all three models, auth, Zod schemas, claim-analysis and reimbursement services, environment settings, HTTP utilities. **Validation/error/security:** role and ownership checks, ObjectId checks, escaped regex, receipt MIME/signature/size checks, sequential status rules, voucher code/state checks, receipt attestation, no-store/nosniff binary headers. Creation deletes an orphan receipt if claim creation fails. See [API Reference](https://github.com/MaazPro/caretrack/wiki/API-Reference) for each route.

## Services and script

### [`server/src/services/ai.service.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/services/ai.service.ts)

**Purpose and exports:** `analysisSchema`, `AnalysisInput`, `analyzeClaim`. **Inputs/outputs:** product text in; validated `AIAnalysis` or `null` without a key, with exceptions on HTTP/shape/timeout failure. **Flow:** calls Gemini `generateContent` with structured JSON schema, a 45-second abort timer, candidate parsing, and strict Zod validation. **Dependencies:** `getEnv` and claim enum types. **Error/security:** key stays in server request header; provider and parsing failures propagate to `claimAnalysis.service.ts`; no receipt bytes are sent.

### [`server/src/services/claimAnalysis.service.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/services/claimAnalysis.service.ts)

**Purpose and export:** `assessPersistedClaim(claimId, input)`. **Inputs/outputs:** an existing claim ID and text input; resolves after attempting a model update. **Flow:** stores analysis with `COMPLETED`, `UNAVAILABLE` for a null result, or `FAILED` after an exception. **Dependencies:** `Claim` and `analyzeClaim`; called after claim submission and admin retry. **Error/security:** logs assessment errors and a second failure if it cannot save `FAILED`; the claim itself remains persisted. No external job queue is used.

### [`server/src/services/reimbursement.service.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/services/reimbursement.service.ts)

**Purpose and exports:** `newVoucherCode`, `voucherCodeMatches`, `formatReimbursement`, `createPickupVoucherPdf`; internal text wrapping helpers. **Inputs/outputs:** cryptographic random bytes produce a `CTP-...` code; code comparison returns boolean; amount/currency format to text; claim/customer/voucher data produce PDF bytes. **Relationships:** claim routes issue, verify, collect, and download vouchers. **Error/security:** `timingSafeEqual` compares equal-length codes; PDF is generated on demand with fictional-address and no-payment statements. Text is converted to printable ASCII for standard embedded fonts, so non-ASCII characters may be replaced in the PDF.

### [`server/src/scripts/seedAdmin.ts`](https://github.com/MaazPro/caretrack/blob/main/server/src/scripts/seedAdmin.ts)

**Purpose:** One-time admin bootstrap script; internal `main()` is not exported. **Inputs/outputs:** `MONGODB_URI` plus `ADMIN_NAME`, `ADMIN_EMAIL`, and password (at least eight characters) from environment; creates one admin and logs its email. **Dependencies:** env parser, Mongoose, bcrypt, `User`. **Error/security:** rejects missing settings or duplicate email, hashes at cost 12, and disconnects after success or failure. Seed credentials should be supplied privately and never committed.
