# Code walkthrough: `server/src/models/User.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/models/User.ts) · **22 lines**.

The `User` model persists accounts; auth routes and the admin seed use it. Claims reference user IDs.

| Lines | Explanation |
| --- | --- |
| [1](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/models/User.ts#L1) | Imports Mongoose model factory and `Schema`. |
| [3–4](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/models/User.ts#L3-L4) | Exports only two valid role values and derives the `Role` union. Middleware uses this type; runtime schema enum checks it. |
| [6–13](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/models/User.ts#L6-L13) | `UserDocument` types full name, email, stored password hash, role, and generated timestamps. It is a compile-time interface, not request validation. |
| [15–20](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/models/User.ts#L15-L20) | Schema requires trimmed name, unique lowercase trimmed email, required password hash excluded by default with `select: false`, and enum role defaulting to customer. Mongoose timestamps add create/update dates. A unique index catches duplicate emails at persistence time. |
| [22](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/models/User.ts#L22) | Exports `User` for auth, seed, claim search, and voucher customer-name lookup. |

**Flow and security:** registration hashes a password before `User.create`; login explicitly selects `+passwordHash`, compares it, then returns a separate public user shape. No route sends the hash. Public registration assigns customer role in the route.

**Related walkthroughs:** [auth routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Routes), [auth middleware](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Middleware), [seed script](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Seed-Admin).
