# System architecture

CareTrack has one React single-page application, one Express API, and MongoDB. The browser calls `/api` through Axios. The API validates and authorizes requests, then reads or writes Mongoose models. Only the server contacts Gemini. Receipt bytes are stored in a separate MongoDB collection; vouchers are generated as PDFs from claim data when requested.

```mermaid
flowchart LR
  B[React browser app] -->|Bearer JWT, JSON or multipart| E[Express API]
  E -->|Mongoose| M[(MongoDB)]
  E -->|claim text only| G[Gemini generateContent]
  M --> U[Users]
  M --> C[Claims]
  M --> R[Receipts]
```

The API starts listening only after `mongoose.connect` succeeds. `createApp` installs Helmet, CORS, JSON parsing, authentication rate limiting, routers, a 404 handler, and a shared error handler. Browser sessions use a one-day JWT in `sessionStorage`; `/api/auth/me` restores the user after a reload. Customer and admin routers enforce roles server-side.

Claim creation saves the receipt and claim before returning `201`. If claim creation fails, the just-created receipt is deleted. With Gemini configured, assessment starts after the response in the API process and updates `aiStatus` later. That task is not durable across process restarts; an admin can retry a failed, unavailable, legacy, or stale pending assessment.

TanStack Query caches claim lists and detail requests. Mutations invalidate relevant cached data. The dashboard polls while list items have pending AI status; the detail drawer polls its pending claim. See [Frontend Architecture](https://github.com/MaazPro/caretrack/wiki/Frontend-Architecture), [Backend Architecture](https://github.com/MaazPro/caretrack/wiki/Backend-Architecture), and [Claim Lifecycle](https://github.com/MaazPro/caretrack/wiki/Claim-Lifecycle).

## Security boundaries

- Public registration always creates a customer. Admin users come from the seed script.
- Customer claim detail and binary routes check ownership; admin routes require the admin role.
- Uploaded receipts require an allowed MIME type, a matching file signature, and a 5 MB limit.
- The Gemini key, MongoDB URI, JWT secret, and admin seed password belong in server environment variables. `VITE_API_BASE_URL` is a public browser build setting.
- Voucher PDFs and receipt responses send `Cache-Control: private, no-store`.
