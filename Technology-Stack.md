# Technology stack

| Layer | Implementation | Role |
| --- | --- | --- |
| Browser | React 18, TypeScript, Vite | Single-page customer and admin application |
| UI | Ant Design, Ant Design icons, CSS, Day.js | Forms, tables, drawers, notifications, date formatting, responsive layout |
| Navigation and state | React Router, TanStack Query | Role routes, server-state caching and polling |
| HTTP client | Axios | API calls, bearer token header, error normalization, binary downloads |
| API | Node.js, Express 4, TypeScript | REST endpoints and request pipeline |
| Validation and uploads | Zod, Multer | Request/environment validation and receipt upload limits |
| Security | JSON Web Token, bcryptjs, Helmet, CORS, express-rate-limit | Identity, password hashing, HTTP headers, origin and auth request controls |
| Persistence | MongoDB, Mongoose | User, claim, and receipt documents |
| AI | Gemini `generateContent` REST endpoint | Optional structured claim triage |
| PDF | pdf-lib | Downloadable reimbursement pickup voucher |
| Tests | Vitest, Supertest | AI, HTTP route, and model validation tests |

The npm workspace contains `client` and `server`, with shared root scripts in [`package.json`](https://github.com/MaazPro/caretrack/blob/main/package.json). The lockfile records resolved dependency versions; package manifests declare the intended ranges. No payment provider or email service is integrated.
