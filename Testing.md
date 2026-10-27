# Testing

The checked-in automated suite lives in `server/tests/` and runs with `npm test` or `npm run test -w server`. Vitest executes three files:

| Test file | What it checks |
| --- | --- |
| [`api.test.ts`](https://github.com/MaazPro/caretrack/blob/main/server/tests/api.test.ts) | Supertest route behavior with mocked Mongoose and Gemini: auth, receipt validation, early claim response, pagination, status history, AI retry, voucher issue/verify/collect, and customer voucher access |
| [`ai.test.ts`](https://github.com/MaazPro/caretrack/blob/main/server/tests/ai.test.ts) | Mocked `fetch` response parsing, malformed AI output rejection, and provider failure propagation |
| [`claim-model.test.ts`](https://github.com/MaazPro/caretrack/blob/main/server/tests/claim-model.test.ts) | Real Mongoose document validation without a database connection, including optional versus incomplete reimbursement |

The route suite mocks persistence, so it does not prove a live MongoDB deployment. The AI suite mocks the provider, so it does not consume quota or prove a live Gemini key. There is no checked-in browser or end-to-end suite. This documentation task did not run application tests or production builds; the descriptions above come from the test code.

For local checks, run `npm test` and `npm run build`. For a deployment, also verify `/api/health`, registration/login, a real receipt upload, customer ownership controls, admin status changes, Gemini behavior if enabled, and voucher issue/collection in the configured environment. See [Troubleshooting](https://github.com/MaazPro/caretrack/wiki/Troubleshooting).
