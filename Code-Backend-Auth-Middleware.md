# Code walkthrough: `server/src/middleware/auth.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/middleware/auth.ts) · **27 lines**.

This middleware verifies bearer JWTs, records trusted identity on the Express request, and checks role. It is used by `/auth/me` and both claim routers.

| Lines | Explanation |
| --- | --- |
| [1–5](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/middleware/auth.ts#L1-L5) | Express types describe middleware inputs; `jsonwebtoken` verifies signatures; `getEnv` supplies the private secret; `HttpError` represents 401/403 responses; `Role` keeps role values aligned with `User`. |
| [7–11](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/middleware/auth.ts#L7-L11) | Global Express type augmentation adds optional `req.auth` containing user ID and role. It is optional because unauthenticated requests exist before `requireAuth`. |
| [13–15](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/middleware/auth.ts#L13-L15) | `requireAuth` extracts a case-insensitive `Bearer <token>` from the authorization header. Missing/unmatched values call `next(HttpError(401))` and stop before route handlers. `_res` is unused. |
| [16–20](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/middleware/auth.ts#L16-L20) | `jwt.verify` checks signature/expiry. The code rejects a string payload, absent subject, or role other than `CUSTOMER`/`ADMIN`; otherwise it stores subject and role in `req.auth` and calls `next()` to continue. It does not query the user record on every request; `/auth/me` does. |
| [21–22](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/middleware/auth.ts#L21-L22) | Any verification or payload error yields `401 Invalid or expired session`, without disclosing JWT internals. |
| [24–27](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/middleware/auth.ts#L24-L27) | `requireRole(role)` closes over the required role and returns middleware. It calls `next()` for a match or forwards `403 Access denied`. Customer ownership checks in the claim routes are additional to this role check. |

The [authentication middleware](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/middleware/auth.ts#L13-L22) has three distinct rejection points: a missing/malformed Bearer header yields `401` before verification; bad signature/expiry or an unexpected JWT payload yields `401` inside the catch path; a valid payload sets `req.auth` and calls `next()`. The [role middleware](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/middleware/auth.ts#L24-L27) then compares the trusted role and yields `403` for a mismatch. It does not check claim ownership; claim routes apply that additional predicate when loading customer records or downloads.

**Execution flow:** authorization header → bearer parse → signature/payload check → `req.auth` → role guard → route. Failures reach the shared JSON error handler. JWT contents are not equivalent to a current database user check; the token is accepted until expiry if its signature and shape remain valid.

**Related walkthroughs:** [auth routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Routes), [claim routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claims-Routes), [environment](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Environment).
