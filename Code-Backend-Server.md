# Code walkthrough: `server/src/server.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/server.ts) · **8 lines**.

This is the API process entry point, separate from the reusable Express factory.

| Lines | Explanation |
| --- | --- |
| [1–3](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/server.ts#L1-L3) | Imports Mongoose connection API, Express `createApp`, and environment parser. |
| [5](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/server.ts#L5) | `getEnv` validates required URI/secret and optional settings before database connection. Invalid values throw during module execution. |
| [6–7](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/server.ts#L6-L7) | Connects to MongoDB; only a successful promise continuation creates app and listens on configured port. Callback logs listening port after startup. |
| [8](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/server.ts#L8) | Failed connection is logged and sets nonzero process exit code; no HTTP listener is created. URI details may appear in server logs, so logs should be treated as private. |

**Execution flow:** process starts → env validation → MongoDB connect → Express listen. The file exports nothing and handles no individual request; `app.ts` owns middleware/routes.

**Related walkthroughs:** [environment](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Environment), [app setup](https://github.com/MaazPro/caretrack/wiki/Code-Backend-App).
