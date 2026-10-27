# Code walkthrough: `server/src/utils/http.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/utils/http.ts) · **33 lines**.

This file standardizes async route error forwarding and JSON error responses.

| Lines | Statement-level explanation |
| --- | --- |
| [1–3](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/utils/http.ts#L1-L3) | Express types describe handler signatures. `ZodError` identifies request validation failures; Multer identifies upload failures. |
| [5–7](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/utils/http.ts#L5-L7) | `HttpError` extends `Error` with public status and optional details; `super(message)` sets normal error text. Routes throw this for expected 401/403/404/409/503 cases. |
| [9–10](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/utils/http.ts#L9-L10) | `asyncRoute` accepts a promise-returning Express handler, invokes it, and attaches `.catch(next)` so rejected promises enter middleware rather than becoming unhandled. The wrapper does not change success responses. |
| [12–15](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/utils/http.ts#L12-L15) | Express error handler first recognizes malformed JSON SyntaxError with a parsed-body marker and returns `400 Invalid JSON body`. `_req`/`_next` are unused parameters required by Express's four-argument error signature. |
| [16–18](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/utils/http.ts#L16-L18) | Body-parser error type `entity.too.large` becomes `413`; JSON parsing is capped at 100 KB in `app.ts`. |
| [19–21](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/utils/http.ts#L19-L21) | Zod errors become `400` with generic message and flattened field-error arrays. The client may display up to two such details. |
| [22–24](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/utils/http.ts#L22-L24) | Multer errors become `400`; file-size code gets specific 5 MB guidance, other upload errors get a generic upload message. |
| [25–27](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/utils/http.ts#L25-L27) | Expected `HttpError` keeps its chosen status/message and includes details only when truthy. Each branch returns after sending, preventing multiple responses. |
| [28–30](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/utils/http.ts#L28-L30) | MongoDB duplicate-key code `11000` becomes `409` without exposing database key values. |
| [31–33](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/utils/http.ts#L31-L33) | Any unrecognized exception is logged server-side and returned as safe `500 Something went wrong`; stack and private data are not sent to the browser. |

**Execution flow:** route throws/rejects → Express calls `errorHandler` → first matching branch writes one JSON response. This module does not validate claims itself; schemas, middleware and routes generate the errors.

**Related walkthroughs:** [app setup](https://github.com/MaazPro/caretrack/wiki/Code-Backend-App), [claim routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claims-Routes), [validators](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Validators).
