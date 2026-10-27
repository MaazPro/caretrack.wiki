# Code walkthrough: `client/src/types.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/types.ts) · **18 lines**.

This module exports browser-side TypeScript contracts for API data and component props. It has no runtime statements; server Zod/Mongoose are the actual validators.

| Lines | Explanation |
| --- | --- |
| [1–4](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/types.ts#L1-L4) | Unions constrain role, claim lifecycle, AI priority, and AI processing state in code. The values mirror server enums. |
| [5–6](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/types.ts#L5-L6) | `User` is public profile shape, without password hash. `Analysis` holds summary/category/priority/suggested action displayed in AI card. |
| [7–11](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/types.ts#L7-L11) | `Reimbursement` has integer `amountMinor`, supported currency, copyable code, address, ready/collected state, issue date, and optional collection/receipt-verification dates. Dates are strings after JSON serialization, unlike server `Date` values. |
| [12–17](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/types.ts#L12-L17) | `Claim` includes Mongo ID/number, customer ID or populated `{_id, fullName, email}`, product/receipt/status/AI/note/voucher, history, and timestamps. Optional fields may be absent. Components branch before reading populated customer data. |
| [18](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/types.ts#L18) | Generic `Paginated<T>` wraps list data, `{page,limit,total,totalPages}`, and role-dependent stats as a number map. Dashboard reads specific stat keys. |

**Flow and limits:** `api.ts` annotates expected response types; UI consumes them. No runtime parsing occurs here, so API changes can still cause runtime mismatches despite a successful TypeScript build.

**Related walkthroughs:** [client API](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-API), [claim model](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Model).
