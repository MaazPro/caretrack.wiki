# Code walkthrough: `server/tests/ai.test.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/ai.test.ts) · **20 lines**.

This suite tests provider response parsing and error propagation by replacing global `fetch`; no live Gemini request is made.

| Lines | Explanation |
| --- | --- |
| [1–4](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/ai.test.ts#L1-L4) | Vitest hooks/assertions/stubs are imported; `analyzeClaim` is the unit under test; fixed product input exercises prompt construction without private data. |
| [5–7](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/ai.test.ts#L5-L7) | Before each test, synthetic env satisfies `getEnv` and enables AI. After each, global stubs are removed. Test grouping names the integration boundary. |
| [8–11](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/ai.test.ts#L8-L11) | Mock HTTP success includes candidate text containing JSON with valid category/priority/action/summary. The promise resolves with parsed domain values. |
| [12–15](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/ai.test.ts#L12-L15) | Mock candidate text is syntactically JSON but lacks required fields and uses invalid priority; `analysisSchema` makes `analyzeClaim` reject. |
| [16–20](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tests/ai.test.ts#L16-L20) | Mock `fetch` rejects with `offline`, and `analyzeClaim` propagates it. The separate claim-analysis service is responsible for catching and recording FAILED. |

**Limit:** this suite does not verify real model availability, key validity, provider latency, or 45-second abort timing.

**Related walkthroughs:** [Gemini service](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Gemini-Service), [claim analysis service](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Analysis-Service).
