# Code walkthrough: `server/src/scripts/seedAdmin.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/scripts/seedAdmin.ts) · **18 lines**.

This command-line script creates an admin account outside public registration. Run it against the intended database only once per admin email.

| Lines | Explanation |
| --- | --- |
| [1–5](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/scripts/seedAdmin.ts#L1-L5) | Dotenv loads local environment; Mongoose connects; bcrypt hashes password; `getEnv` validates URI/JWT and other runtime variables; `User` persists admin. |
| [7–10](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/scripts/seedAdmin.ts#L7-L10) | `main` reads validated `MONGODB_URI` and raw `ADMIN_NAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`. It rejects missing values or password shorter than eight characters before connecting. `ADMIN_*` are not part of the `getEnv` schema. |
| [11–14](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/scripts/seedAdmin.ts#L11-L14) | Connects to MongoDB; trims/lowercases email; refuses a duplicate; creates a User with trimmed name, bcrypt cost-12 hash, and explicit `ADMIN` role. A race on duplicate email can still be rejected by the unique index. |
| [15–18](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/scripts/seedAdmin.ts#L15-L18) | Success logs admin email (not password) and disconnects. Top-level catch logs error message, sets failing exit code, and attempts disconnect without throwing from cleanup. |

**Execution flow:** private environment → validation → DB connection → duplicate check → hash/create → disconnect. This is not an HTTP endpoint. Credentials must not be committed; the script deliberately never prints the password.

**Related walkthroughs:** [user model](https://github.com/MaazPro/caretrack/wiki/Code-Backend-User-Model), [environment](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Environment), [auth routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Routes).
