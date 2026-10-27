# API reference

Base path: `/api`. Send JSON except for multipart claim creation. Protected requests use `Authorization: Bearer <JWT>`. IDs in paths are MongoDB ObjectIds. JSON errors normally include `message` and may include `details`; see [Error Handling](https://github.com/MaazPro/caretrack/wiki/Error-Handling). A `data` property wraps claim responses, while auth responses use `user` and `token` directly.

## Health and authentication

| Method and path | Access | Request | Success |
| --- | --- | --- | --- |
| `GET /health` | Public | None | `200 { "status": "ok" }` |
| `POST /auth/register` | Public | `{ fullName, email, password }` | `201 { user, token }`; role is always `CUSTOMER` |
| `POST /auth/login` | Public | `{ email, password }` | `200 { user, token }` |
| `GET /auth/me` | Authenticated | Bearer token | `200 { user }` |

`user` contains `id`, `fullName`, `email`, and `role`. Registration rejects an existing email with `409`. Invalid credentials return `401`. `/api/auth` is rate-limited to 30 requests per 15 minutes.

## Customer claims

| Method and path | Request | Success |
| --- | --- | --- |
| `POST /claims` | Multipart fields: `productName`, `productCategory`, optional `modelNumber`, `purchaseDate`, `issueDescription`, `receipt` | `201 { data: claim }` after persistence |
| `GET /claims/my` | Query: `page`, `limit`, `search`, `status` | `200 { data: claim[], pagination, stats }` |
| `GET /claims/:id` | Claim ID | `200 { data: claim }` for owner |
| `GET /claims/:id/receipt` | Claim ID | Receipt bytes with inline disposition |
| `GET /claims/:id/voucher` | Claim ID with voucher | PDF bytes with attachment disposition |

All customer claim routes require `CUSTOMER`. The claim-creation receipt must be JPEG, PNG, or PDF, at most 5 MB, with a matching file signature. `purchaseDate` is parsed as a date and cannot be future-dated. `aiStatus` is `PENDING` when a Gemini key is configured, otherwise `UNAVAILABLE`; the response does not wait for Gemini.

List defaults are `page=1`, `limit=10`; limit may not exceed 50. Search matches escaped, case-insensitive claim number or product name. Customer stats are `{ total, active, resolved }`, where active is total minus resolved. `pagination` is `{ page, limit, total, totalPages }`. Customer detail and binary requests for a non-owned claim return `404`.

## Admin claims

| Method and path | Request | Success |
| --- | --- | --- |
| `GET /admin/claims` | Query: `page`, `limit`, `search`, `status`, `priority` | `200 { data: claim[], pagination, stats }` |
| `GET /admin/claims/:id` | Claim ID | `200 { data: claim }` with customer name/email populated |
| `PATCH /admin/claims/:id` | `{ status?, adminNote? }`, at least one | `200 { data: claim }` |
| `POST /admin/claims/:id/analysis` | No body | `202 { data: claim }` with `PENDING` AI status |
| `GET /admin/claims/:id/receipt` | Claim ID | Receipt bytes |
| `GET /admin/claims/:id/voucher` | Claim ID with voucher | PDF bytes |

All `/admin` routes require `ADMIN`. Admin list search can also match customer name; priority is `LOW`, `MEDIUM`, or `HIGH`. Admin stats are `{ total, submitted, inProgress, resolved }`; under-review claims are part of total but have no separate stat key. Status changes advance only one step: `SUBMITTED → UNDER_REVIEW → IN_PROGRESS → RESOLVED`. A pending reimbursement prevents direct resolution (`409`). Saving a note alone is allowed. AI retry requires a configured Gemini key and a claim with no analysis whose status is failed, unavailable, missing, or stale pending (updated more than two minutes earlier); otherwise it returns `409` or `503`.

## Reimbursement

| Method and path | Request | Success |
| --- | --- | --- |
| `POST /admin/claims/:id/reimbursement` | `{ amount: number, currency: string }` | `201 { data: claim }` |
| `POST /admin/claims/:id/reimbursement/verify` | `{ voucherCode }` | `200 { valid: true, claimNumber, amountMinor, currency }` |
| `POST /admin/claims/:id/reimbursement/collect` | `{ voucherCode, originalReceiptVerified: true }` | `200 { data: claim }` |

Issue requires `UNDER_REVIEW` or `IN_PROGRESS` with no existing voucher. Currency must be `PKR`, `USD`, `EUR`, or `GBP`. It stores a code and mock address, sets `READY_FOR_COLLECTION`, and advances under-review claims to in-progress. The amount must be positive, at most 1,000,000, and have at most two decimal places. The server normalizes submitted voucher codes to uppercase. Verify works only for a pending voucher belonging to that claim; a mismatch returns `400`. Collect rechecks the pending state and code, requires the receipt/handover attestation, and atomically marks the voucher `COLLECTED` and claim `RESOLVED`. See [Reimbursement Workflow](https://github.com/MaazPro/caretrack/wiki/Reimbursement-Workflow).

Receipt and voucher responses set `Cache-Control: private, no-store` and `X-Content-Type-Options: nosniff`. Voucher generation is on demand; no PDF is stored in MongoDB.
