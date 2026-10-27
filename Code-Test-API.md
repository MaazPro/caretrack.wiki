# Code walkthrough: `server/tests/api.test.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts) · **178 lines**.

This Vitest/Supertest suite sends real HTTP requests through `createApp` while mocking persistence and Gemini. It checks route contracts, authorization, conditional updates, and early responses, not a live MongoDB or provider.

## Setup and mocks

| Lines | Explanation |
| --- | --- |
| [1–8](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L1-L8) | Imports Vitest, Supertest and JWT; sets synthetic environment values required by `getEnv`. The test URI/key/secret are fixtures, not deployment credentials. |
| [10–20](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L10-L20) | `vi.hoisted` creates spies before module mocks are installed. User, Receipt, Claim model methods and AI service are replaced; enum exports are provided because validators import them. `claimRetry` stands in for `findOneAndUpdate` across retry/voucher routes. |
| [22–29](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L22-L29) | Builds Express app, signs synthetic customer/admin tokens, defines valid multipart fields and PDF signature bytes. `beforeEach` clears spies and sets default mock results so tests isolate overrides. No real database connection occurs. |

## Auth cases

| Lines | Explanation |
| --- | --- |
| [31–39](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L31-L39) | Registration sends a malicious `role: ADMIN` field and asserts `201`, returned CUSTOMER role, absent hash, and a stored hash different from plaintext. The mock returns the created user shape. |
| [40–46](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L40-L46) | Login mock explicitly provides selected bcrypt hash; correct credentials yield `200` and JWT string. |
| [47–51](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L47-L51) | Missing token on customer list yields `401`; customer token on admin list yields `403`. |

## Reimbursement cases

| Lines | Explanation |
| --- | --- |
| [53–57](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L53-L57) | Defines reusable claim ID, route path, sample code, and pending voucher fixture. |
| [59–67](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L59-L67) | Mocks successful issue, POSTs amount/currency, checks `201`, filter requiring under-review/no voucher, pushed in-progress history, conversion to 125000 minor units, and ready state. |
| [69–76](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L69-L76) | No conditional update gives duplicate-issue `409`. A ready voucher on in-progress claim also blocks direct PATCH to RESOLVED with `409`. |
| [78–88](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L78-L88) | Wrong formatted code is rejected `400`, correct code verifies `200/valid`, and collection with `originalReceiptVerified: false` fails validation `400` before an update. |
| [90–98](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L90-L98) | Successful collection checks `200`, conditional filter for pending matching code, and `$set` to resolved/collected. It asserts update arguments rather than a real database write. |
| [100–111](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L100-L111) | Customer owner downloads PDF: content type and `%PDF-` header checked. An admin token cannot use customer route (`403`), and a different owner yields `404`. Customer name query is mocked. |

## General claim cases

| Lines | Explanation |
| --- | --- |
| [113–118](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L113-L118) | Fake PDF bytes despite PDF MIME return `400` before receipt persistence, proving signature check order. |
| [119–130](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L119-L130) | Simulated Gemini rejection does not undo claim: response is `201`, receipt/claim creates each occur once, initial state stays submitted/pending, and asynchronous status eventually becomes FAILED. |
| [131–141](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L131-L141) | A manually unresolved AI promise proves `201` returns before analysis finishes or DB AI update. Resolving it later leads to COMPLETED with priority. |
| [142–152](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L142-L152) | Chained query mocks simulate `.sort().skip().limit().lean()`. Requested page 2/limit 5 produces skip 5; status filter and returned page number are asserted. |
| [153–160](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L153-L160) | Admin PATCH from submitted to under-review with note returns `200`, changes status, and appends one history entry. |
| [161–171](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L161-L171) | Retry conditional update gives `202/PENDING` before Gemini result; resolving mock analysis later causes persisted COMPLETED output. |
| [172–178](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/api.test.ts#L172-L178) | A null conditional update means active/completed assessment: retry returns `409` and AI function is not called. |

**Execution flow:** hooks set isolated mocks → Supertest invokes Express → assertions inspect response and model call arguments. The suite does not start MongoDB or call Gemini. Additional integration checks would be needed for database indexes and deployed behavior.

**Related walkthroughs:** [claim routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claims-Routes), [auth routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Routes), [AI tests](https://github.com/MaazPro/caretrack/wiki/Code-Test-Gemini).
