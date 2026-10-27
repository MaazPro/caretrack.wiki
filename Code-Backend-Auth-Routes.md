# Code walkthrough: `server/src/routes/auth.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/auth.ts) · **32 lines**.

`authRouter` creates customer sessions and reports the authenticated profile. `app.ts` mounts it at `/api/auth` behind an auth-route rate limiter.

| Lines | Explanation |
| --- | --- |
| [1–8](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/auth.ts#L1-L8) | Express Router defines endpoints; bcrypt hashes/compares passwords; JWT signs tokens; User is persistence/type; env provides signing secret; auth middleware protects `/me`; Zod schemas parse bodies; HTTP helpers forward expected errors. |
| [10–12](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/auth.ts#L10-L12) | Exports router. `publicUser` selects only ID/name/email/role from a document, keeping password hash out of JSON. `tokenFor` signs role in payload with user ID as subject and one-day expiration. |
| [14–19](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/auth.ts#L14-L19) | Register parses name/email/password, checks whether normalized email exists (`409`), hashes password with bcrypt cost 12, explicitly sets role `CUSTOMER`, and returns `201` with public user/token. Race duplicates may instead hit the shared Mongo duplicate-key `409`. Extra submitted role is not used. |
| [21–26](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/auth.ts#L21-L26) | Login parses credentials, looks up normalized email and explicitly selects normally hidden hash, compares password, returns the same `401` for absent account/wrong password, and on success returns public user/token. |
| [28–32](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/routes/auth.ts#L28-L32) | `/me` first verifies bearer JWT, loads its subject user, returns `401` if deleted, otherwise public user. It does not rotate or refresh the token. |

**Execution flow:** validate → database/password work → sign JWT → response. Errors move through `asyncRoute` to shared JSON handling. Tokens are bearer credentials; client stores one in `sessionStorage` and sends it on future calls.

**Related walkthroughs:** [user model](https://github.com/MaazPro/caretrack/wiki/Code-Backend-User-Model), [auth middleware](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Middleware), [client auth](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Auth).
