# Code walkthrough: `server/src/config/env.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/config/env.ts) · **16 lines**.

The server reads runtime configuration through this Zod parser. It does not read or publish the `.env` file contents in this Wiki.

| Lines | Explanation |
| --- | --- |
| [1–2](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/config/env.ts#L1-L2) | Side-effect import loads dotenv into `process.env` where supported. Zod validates and coerces environment values. |
| [4–7](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/config/env.ts#L4-L7) | Schema defaults positive integer `PORT` to 5000, requires nonempty `MONGODB_URI`, and requires a `JWT_SECRET` at least 32 characters long. Startup calls the parser before listening. |
| [8–11](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/config/env.ts#L8-L11) | Gemini key is optional; model defaults to `gemini-2.5-flash`. Client origin must be a URL and defaults local; pickup address is trimmed, 10–200 chars, and defaults to a fictional demo location. `CLIENT_URL` validation expects a single URL, even though `app.ts` splits its value by comma. |
| [12–16](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/config/env.ts#L12-L16) | `getEnv()` re-parses `process.env` on each call and returns typed values or throws Zod validation errors. It does not cache configuration. Admin seed reads `ADMIN_*` directly outside this schema. |

**Flow and security:** server/bootstrap, middleware, routes, and AI service call `getEnv`. Missing required values stop startup or cause request-time errors; secrets remain server-side. Put actual values in ignored local env or deployment settings, never client `VITE_` variables.

**Related walkthroughs:** [server entry](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Server), [app setup](https://github.com/MaazPro/caretrack/wiki/Code-Backend-App), [Gemini service](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Gemini-Service).
