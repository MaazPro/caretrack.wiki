# Code walkthrough: `server/src/routes/claims.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts) · **206 lines**.

This module exports two Express routers. `claimsRouter` handles customer creation, listing, detail, receipt, and voucher requests. `adminRouter` handles all-claim review, status, AI retry, and reimbursement. Both use models, Zod schemas, auth middleware, and shared HTTP error handling. The app mounts them at `/api/claims` and `/api/admin` respectively.

## Imports and shared helpers

| Lines | Explanation |
| --- | --- |
| [1–4](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L1-L4) | `randomBytes` makes nonpredictable claim/receipt IDs; `Router` creates isolated Express route groups; Mongoose supplies ObjectId validation, typed filters, and actor IDs; Multer handles multipart uploads. |
| [5–10](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L5-L10) | `Claim`, `Receipt`, and `User` are persistence models. `statuses` defines allowed sequence order; `ClaimDocument` types filters and created records. Auth guards enforce roles. `assessPersistedClaim` performs post-response AI work; `getEnv` supplies Gemini availability and pickup address. |
| [11–13](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L11-L13) | Zod schemas validate claim/list/update/voucher requests. `asyncRoute` forwards rejected promises and `HttpError` carries public HTTP status/message. Reimbursement helpers generate/check codes and create PDF bytes. |
| [15–18](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L15-L18) | Exported customer/admin routers are separate. `upload` keeps one receipt in memory, caps it at 5 MiB, and accepts only declared JPEG/PNG/PDF MIME types. A refused MIME leaves no `req.file`, which the claim handler rejects. |
| [19–22](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L19-L22) | `validSignature` checks leading JPEG, PNG, or `%PDF-` bytes against the declared MIME. It is a signature check, not a full document parser. |
| [23–25](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L23-L25) | `id` turns malformed ObjectIds into `404`. `escapeRegex` neutralizes regex metacharacters in search input. `pagination` returns page, limit, total, and ceiling-based total-page count. |

## Customer routes

| Lines | Explanation |
| --- | --- |
| [27–30](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L27-L30) | The router first requires a verified JWT and `CUSTOMER` role. `POST /` expects multipart field `receipt`; Zod parses text fields, then the handler rejects missing or signature-invalid files with `400`. |
| [31–33](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L31-L33) | The uploaded bytes become a `Receipt` document with a random stored filename and original metadata. `aiEnabled` reflects whether a Gemini key is configured. The claim variable is typed for use after the `try` block. |
| [34–40](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L34-L40) | Claim creation spreads validated fields, assigns the authenticated customer and receipt IDs, constructs `CT-<year>-<random-hex>`, starts at `SUBMITTED`, chooses `PENDING` or `UNAVAILABLE` AI status, and appends the first actor/time history entry. If `Claim.create` fails, it deletes the just-created receipt and rethrows. A failure during that cleanup itself propagates. |
| [41–43](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L41-L43) | The API sends `201 { data: claim }` before optional AI assessment. `void assessPersistedClaim(...)` starts in-process work without awaiting it; the customer is not held up by Gemini. |
| [45–49](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L45-L49) | `GET /my` validates page/limit/search/status, forces `customerId` to the authenticated ID, adds an optional exact status, and searches claim number or product with escaped case-insensitive regex. The client cannot remove the owner filter. |
| [50–55](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L50-L55) | Parallel queries fetch a newest-first page via `sort/skip/limit/lean`, count matching rows, count the owner's resolved claims, and count all of that owner's claims. The response includes data, pagination, and `{ total, active: all - resolved, resolved }`; stats are across the owner's claims, not just the current search. |
| [57–61](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L57-L61) | `GET /:id` validates the ID and queries by both ID and owner. Missing or non-owned claims look the same (`404`); a found claim is returned under `data`. |

## Protected binary responses

| Lines | Explanation |
| --- | --- |
| [63–67](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L63-L67) | `sendReceipt` loads only claim owner/receipt IDs, rejects missing or non-owned claims unless the authenticated role is admin, then explicitly selects normally hidden receipt bytes with `+data`. Missing receipts return `404`. |
| [68–71](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L68-L71) | Response headers use stored MIME and size, select PDF/PNG/JPG extension, request inline viewing, disable storage with `private, no-store`, and set `nosniff`. The customer route binds the helper at `/:id/receipt`. |
| [73–78](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L73-L78) | `sendVoucher` loads the claim, applies the same owner/admin rule, requires a reimbursement, retrieves the customer's name, and generates a PDF from saved claim/voucher fields. If the user record is missing, the PDF uses `Customer`. |
| [79–82](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L79-L82) | The PDF is sent as an attachment named after the claim, with size/type and private/no-sniff headers. `/:id/voucher` exposes this only through the customer router's role guard. No PDF document is stored. |

## Admin review routes

| Lines | Explanation |
| --- | --- |
| [84–89](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L84-L89) | All admin routes require a valid JWT and `ADMIN` role. `GET /claims` parses filters, then optionally filters by exact status and nested AI priority. |
| [90–94](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L90-L94) | Search text is escaped, up to 200 matching user IDs are queried by name, and `$or` matches claim number, product, or those customer IDs. This is a capped customer-name search, not a dedicated search index. |
| [95–101](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L95-L101) | Parallel queries load a newest-first page, populate customer name/email, count filtered rows, and separately count all/submitted/in-progress/resolved claims. The result includes those global admin stats and pagination; there is no under-review stat key. |
| [103–107](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L103-L107) | Admin detail validates the ID, populates customer name/email, returns `404` if missing, otherwise `{ data: claim }`. |
| [109–115](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L109-L115) | `PATCH /claims/:id` parses at least one status/note field and fetches the claim. A changed status cannot directly resolve a claim with pending reimbursement, and `statuses.indexOf` requires exactly the next workflow status. Unchanged status skips these transition checks. |
| [116–123](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L116-L123) | A valid new status is assigned and history receives status/time/admin ObjectId. A provided note is assigned even if empty. The document is saved, customer name/email are populated, and the updated claim is returned. A note-only save does not add status history. |

## Voucher issue, verification, and collection

| Lines | Explanation |
| --- | --- |
| [125–134](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L125-L134) | Voucher issue parses amount/currency, validates the claim ID, records current time/admin ID, converts amount to integer minor units, generates a random code, copies the configured mock address, and sets `READY_FOR_COLLECTION` with issue audit fields. |
| [135–144](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L135-L144) | Conditional `findOneAndUpdate` first targets an `UNDER_REVIEW` claim with no voucher, writes the voucher, advances to `IN_PROGRESS`, and appends history. If that does not match, it tries an already `IN_PROGRESS` claim with no voucher and writes only the voucher. `{ new: true }` returns the updated claim. The conditions prevent ordinary duplicate issue requests. |
| [145–150](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L145-L150) | If neither conditional update succeeds, `Claim.exists` distinguishes unknown ID (`404`) from invalid state/existing voucher (`409`). Success returns `201 { data: claim }`. |
| [152–160](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L152-L160) | Verify normalizes/validates code, loads claim, rejects absent claim/voucher, rejects a no-longer-pending voucher, and checks the supplied code with `voucherCodeMatches`. A match returns `{ valid: true, claimNumber, amountMinor, currency }`; mismatch is `400`. Verification itself writes nothing. |
| [162–169](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L162-L169) | Collection parses a code plus literal `originalReceiptVerified: true`, loads the claim, requires a pending voucher and `IN_PROGRESS` claim, then checks the code. The literal flag is an admin attestation; the server does not inspect a physical receipt. |
| [170–180](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L170-L180) | A second conditional update rechecks ID/status/voucher/code and atomically writes `RESOLVED`, `COLLECTED`, collection actor/time, receipt verification time, and a resolved history entry. A lost race or already-collected voucher returns `409`; success returns the updated claim. There is no payment transfer. |

## AI retry and route aliases

| Lines | Explanation |
| --- | --- |
| [182–185](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L182-L185) | Retry first requires a configured Gemini key (`503` otherwise), validates the ID, and calculates a timestamp two minutes in the past for stale pending work. |
| [186–193](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L186-L193) | The conditional update requires no `aiAnalysis` and an AI state of `FAILED`, `UNAVAILABLE`, missing, or `PENDING` with old `updatedAt`. It sets `PENDING` and returns the updated claim. This prevents a normal concurrent retry from reusing active/completed work. |
| [194–203](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L194-L203) | No match becomes `404` for unknown ID or `409` for ineligible work. A successful request returns `202` before calling `assessPersistedClaim` in the background with product text. |
| [205–206](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L205-L206) | The shared binary handlers are bound under `/api/admin/claims/:id/receipt` and `/api/admin/claims/:id/voucher`; the admin router's role middleware still applies. |

## Multi-operation route logic

### Upload and claim creation

For [POST `/api/claims`](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L27-L43), the router's `requireAuth` runs first, followed by `requireRole('CUSTOMER')`, then `upload.single('receipt')`, then the async handler. Multer limits file count/size and declared MIME. `claimSchema.parse` validates the text body; `validSignature` compares file bytes with the declared image/PDF type. Receipt creation stores binary data in a separate model. `getEnv().GEMINI_API_KEY` determines the initial AI status. `Claim.create` associates the authenticated customer, receipt ID, random claim number, initial status, and first history entry. If claim creation fails, the catch deletes the just-created receipt and rethrows. A successful `201` response is sent before `assessPersistedClaim` starts; AI failure later changes assessment status, not the already accepted submission.

```ts
// Source lines 40–42: persistence succeeds before background assessment starts.
} catch (error) { await Receipt.findByIdAndDelete(receipt.id); throw error; }
res.status(201).json({ data: claim });
if (aiEnabled) void assessPersistedClaim(String(claim._id), input);
```

The [customer list](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L45-L55) starts with `customerId: req.auth!.id`, then adds optional exact status and escaped regex search over claim number/product. `Promise.all` runs one sorted/offset/limited/lean page query, one count of matching claims, and two owner-wide counts. `total`/`active`/`resolved` stats therefore describe all the customer's claims, while pagination describes the filtered list. The [detail query](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L57-L61) combines validated ID and owner in one filter; missing and other-owner IDs share a `404` path.

### Authorization and review

The receipt and voucher helpers [lines 63–82](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L63-L82) can run under either router, but only after that router's role middleware. Each helper loads the claim, then allows an admin or its customer owner. The receipt helper explicitly selects hidden `Receipt.data` and sets stored content type/length, an inline filename extension, `private, no-store`, and `nosniff`. The voucher helper requires reimbursement, looks up customer name, generates PDF bytes on demand, and sets attachment headers. A missing claim, denied owner, missing receipt, or absent voucher produces `404`; the routes do not expose raw bytes before these checks.

The [admin search](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L85-L101) applies optional status and AI priority first. For text search it escapes regex metacharacters, finds up to 200 matching user IDs by name, and creates a single `$or` over claim number, product, and those customer IDs. It then runs a paged populated claim query and filtered count alongside global status counts. This user-ID cap can omit later matching customers; it is not comprehensive full-text search. The [review PATCH](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L109-L123) parses the body, loads the claim, and checks transitions only when the requested status differs. It blocks direct resolution while a voucher is ready, requires the next index in `statuses`, then records a history item. A provided note, including empty string, is assigned separately; note-only edits create no status-history item. Save and populate precede the `data` response.

### Atomic voucher transitions

The [issue route](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L125-L150) validates amount/currency, constructs `amountMinor` by rounding amount × 100, creates a random code, and copies the configured mock address. Its first conditional update matches no voucher **and** `UNDER_REVIEW`, writes the voucher, moves status to `IN_PROGRESS`, and appends history. If no document matches, the second update matches no voucher **and** `IN_PROGRESS`, writes only the voucher, and leaves status/history unchanged. Both updates return the new document. If neither matches, existence lookup distinguishes missing ID (`404`) from wrong state or duplicate voucher (`409`).

```ts
// Source lines 135–143, reduced to the predicates and effects.
{ _id: claimId, reimbursement: { $exists: false }, status: 'UNDER_REVIEW' }
// → set voucher + IN_PROGRESS; append status history
{ _id: claimId, reimbursement: { $exists: false }, status: 'IN_PROGRESS' }
// → set voucher only
```

The [verify route](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L152-L160) validates code syntax, requires a claim and ready voucher, compares the code, then returns claim/amount data. It does not update the database. The [collect route](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L162-L180) additionally parses the required `originalReceiptVerified: true` attestation, loads and checks current claim/voucher/code, then uses a second database predicate on ID, `IN_PROGRESS`, ready status, and exact code. This final conditional update makes a concurrent second collection fail with `409`; on success it records resolved/collected states, actor and timestamps, receipt verification time, and status history in one document update. The route records staff assertion, not proof of payment transfer.

The [AI retry route](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/claims.ts#L182-L203) first requires a configured key. Its conditional update requires absent analysis and a failed, unavailable, missing, or stale pending status. If that claim does not match, it distinguishes unknown ID (`404`) from ineligible retry (`409`). A match sets `PENDING`, returns `202`, and starts background assessment with claim text; it does not wait for Gemini. See [AI persistence](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Analysis-Service) for subsequent success/failure writes.

**Execution flow:** customer upload → receipt and claim persistence → immediate response → optional AI update; admin list/detail → status or reimbursement mutation → updated claim; protected binary requests → ownership/role check → bytes. All route rejections reach `errorHandler` through `asyncRoute`, except Multer upload errors that Express also forwards.

**Security and limits:** authorization occurs before routes; customer detail/downloads enforce ownership. Search input is regex-escaped, uploads are bounded and signature-checked, and binary responses disable caching. The voucher code is returned in claim data to the authorized customer and admin; verification confirms that a code matches the claim but cannot prove physical possession because admins can also view/copy it.

**Related walkthroughs:** [claim model](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Model), [validators](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Validators), [auth middleware](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Middleware), [AI persistence](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Analysis-Service), [voucher service](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Reimbursement-Service).
