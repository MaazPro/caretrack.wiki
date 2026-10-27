# Code walkthrough: `server/tests/claim-model.test.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/claim-model.test.ts) · **30 lines**.

This suite guards the optional reimbursement schema using actual Mongoose document validation in memory. It was added after a nested required-field error prevented ordinary claim creation.

| Lines | Explanation |
| --- | --- |
| [1–3](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/claim-model.test.ts#L1-L3) | Vitest assertions/test grouping, Mongoose ObjectId generation, and the real `Claim` model are imported. |
| [5–11](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/claim-model.test.ts#L5-L11) | A generated customer ID and `baseClaim()` supply required claim fields, a new receipt ID, submitted status and history. Returning a new object keeps tests independent. |
| [13–19](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/claim-model.test.ts#L13-L19) | New claim without reimbursement passes `.validate()`, has `reimbursement === undefined`, and omits it from `.toObject()`. This specifically protects ordinary submission. |
| [21–24](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/claim-model.test.ts#L21-L24) | A complete ready voucher with amount, allowed currency, code, address, status, issue time/actor validates. |
| [26–30](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/claim-model.test.ts#L26-L30) | A reimbursement containing only status rejects with Mongoose `ValidationError`, showing required nested fields still matter once reimbursement is present. |

**Limit:** `.validate()` does not write to MongoDB; uniqueness indexes and conditional updates are outside this suite.

**Related walkthroughs:** [claim model](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Model), [API tests](https://github.com/MaazPro/caretrack/wiki/Code-Test-API).
