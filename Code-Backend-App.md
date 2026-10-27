# Code walkthrough: `server/src/app.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/app.ts) · **23 lines**.

`createApp()` assembles the Express pipeline without opening a port. The server entry calls it after MongoDB connection; Supertest also calls it directly.

| Lines | Explanation |
| --- | --- |
| [1–4](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/app.ts#L1-L4) | Express is framework; CORS controls browser origin headers; Helmet sets protective HTTP headers; express-rate-limit throttles auth endpoints. |
| [5–8](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/app.ts#L5-L8) | Environment parser supplies client origin. Auth and claim routers define endpoints. `HttpError` and `errorHandler` complete 404/error responses. |
| [10–13](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/app.ts#L10-L13) | Exported factory creates app, removes Express identification header, then installs Helmet before routes. Order matters because middleware runs in registration order. |
| [14](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/app.ts#L14) | CORS receives a trimmed array from comma-splitting `CLIENT_URL`; however `getEnv` currently requires that whole value to pass `z.string().url()`, so a comma-separated multi-origin value will fail validation. Configure one origin unless the code changes. |
| [15–16](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/app.ts#L15-L16) | JSON body parser is capped at 100 KB; `/api/health` responds with `{ status: 'ok' }` without authentication. Multipart upload is handled later by Multer on the claim route. |
| [17](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/app.ts#L17) | `/api/auth` gets 30 requests per 15 minutes, modern rate-limit headers, no legacy headers, then auth routes. This limit applies to registration, login and `/me`, not the claim routers. |
| [18–19](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/app.ts#L18-L19) | Mounts customer claims at `/api/claims` and admin router at `/api/admin`. Their own middleware enforces role. |
| [20–23](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/app.ts#L20-L23) | Unmatched requests forward a `404 Route not found`, then the final error handler serializes failures. Returning the app lets the entry listen and tests make requests without a port setup in this function. |

**Execution flow:** request traverses security/CORS/parsing → matching router → 404 fallback → error handler if needed. CORS restricts browser origins but is not an authentication mechanism; JWT/role/owner checks protect data.

**Related walkthroughs:** [server entry](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Server), [auth routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Routes), [claim routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claims-Routes), [HTTP utilities](https://github.com/MaazPro/caretrack/wiki/Code-Backend-HTTP-Utilities).
