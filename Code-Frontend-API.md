# Code walkthrough: `client/src/api.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/api.ts) · **41 lines**.

This is the browser's API boundary. It creates a single Axios client, adds bearer auth, normalizes binary error responses, converts errors into readable messages, and exports typed auth/claim methods.

## Axios setup and error text

| Lines | Statement-level explanation |
| --- | --- |
| [1–2](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/api.ts#L1-L2) | Axios performs HTTP requests; `Claim`, `Paginated`, and `User` types annotate expected response shapes without runtime validation. |
| [4](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/api.ts#L4) | `api` uses build-provided `VITE_API_BASE_URL` or local `http://localhost:5000/api`. This is a public browser setting, not a secret. All helper paths below are relative to it. |
| [5](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/api.ts#L5) | Request interceptor reads `caretrack_token` from `sessionStorage`; when present, it sets `Authorization: Bearer ...` on the outgoing request, then returns the config. Login/register requests normally have no token. |
| [6–11](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/api.ts#L6-L11) | Error interceptor recognizes Axios errors whose response data is a JSON-typed `Blob` (possible on PDF/receipt requests). It tries to read/parse that blob into JSON; invalid JSON leaves original data. It rejects the error again so the caller handles it. Success responses pass unchanged. |
| [13–19](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/api.ts#L13-L19) | `ErrorBody` types optional server fields. `errorMessage` distinguishes non-Axios exceptions, no-response network failures, and responses. It safely accepts object bodies except blobs, uses nonempty string `message`, falls back to `Request failed`, and returns it directly when field details are absent/wrong shape. |
| [20–24](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/api.ts#L20-L24) | The helper flattens `details` field arrays, keeps only nonempty strings, prefixes each with field name, and appends at most two issues plus an overflow hint. This text is passed to six-second toasts by UI callers; it does not show arbitrary HTML. |

## Typed endpoint helpers

| Lines | Statement-level explanation |
| --- | --- |
| [25–29](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/api.ts#L25-L29) | `authApi.login` and `.register` POST credentials and return `{ user, token }`; `.me` GETs and unwraps `user`. Type parameters describe expected server JSON, but Axios does not validate it at runtime. |
| [30–32](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/api.ts#L30-L32) | `claimApi.list` chooses admin/all or customer/own path by role and sends query params, returning `Paginated<Claim>`. `.detail` chooses role route and unwraps `data`. Server auth is still required. |
| [33–35](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/api.ts#L33-L35) | `.create` sends multipart `FormData`, `.update` PATCHes admin status/note, `.retryAnalysis` POSTs retry with no body; each unwraps `data`. |
| [36–37](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/api.ts#L36-L37) | `.receipt` and `.voucher` select role-specific URLs and request `responseType: 'blob'`. Callers create temporary browser URLs for viewing/downloading. The interceptor above makes JSON failures readable despite blob response mode. |
| [38–41](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/api.ts#L38-L41) | Voucher issue sends amount/currency and unwraps claim; verify sends code and returns validation result/amount; collect sends code plus literal `originalReceiptVerified: true` and unwraps claim. The checkbox in `ReimbursementPanel` gates the collect call, but the server rechecks all conditions. |

The [binary error interceptor](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/api.ts#L6-L11) checks three conditions before parsing: the thrown value is an Axios error, `response.data` is a `Blob`, and that blob advertises JSON. It then reads text and tries `JSON.parse`; parse failure leaves the original blob. It always rejects the error afterward, so the UI mutation/query still enters its failure path. This matters because Axios returns error bodies as blobs when a receipt or voucher request uses `responseType: 'blob'`.

The [toast formatter](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/api.ts#L13-L24) checks whether an Axios response exists before reading its body. It accepts a nonempty server `message`; valid `details` arrays are flattened into field-specific guidance, capped at two entries with an overflow hint. A network failure has no response body and takes the network-specific fallback. These strings come from server response data and are rendered as text by Ant Design messages.

**Execution flow:** UI calls helper → interceptor attaches token → server response is unwrapped → TanStack Query updates cache or caller displays an error. For binary errors, JSON parsing occurs before toast formatting.

**Security and limits:** Never place private credentials in `VITE_API_BASE_URL` or any `VITE_` variable. Choosing a role-specific path on the client is for routing convenience; the server enforces role and claim ownership. There is no global automatic redirect on `401`; auth restoration handles its own failure and other calls show errors.

**Related walkthroughs:** [auth context](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Auth), [claim UI](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-ClaimUI), [reimbursement panel](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-ReimbursementPanel), [claim routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claims-Routes).
