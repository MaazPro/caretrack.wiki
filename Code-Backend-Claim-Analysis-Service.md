# Code walkthrough: `server/src/services/claimAnalysis.service.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/claimAnalysis.service.ts) · **18 lines**.

This exported service runs Gemini for an already persisted claim, then records the assessment state. The claim creation and admin retry routes invoke it without awaiting its completion.

| Lines | Explanation |
| --- | --- |
| [1–2](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/claimAnalysis.service.ts#L1-L2) | `Claim` is needed to update the saved document. `analyzeClaim` performs provider work; `AnalysisInput` types the product text passed from routes. |
| [4–6](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/claimAnalysis.service.ts#L4-L6) | `assessPersistedClaim(claimId, input)` returns `Promise<void>`. The `try` awaits the provider and captures either a validated analysis or `null` when no key exists. |
| [7–9](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/claimAnalysis.service.ts#L7-L9) | A truthy result updates `aiAnalysis` and `aiStatus: COMPLETED`; `null` sets `UNAVAILABLE`. `findByIdAndUpdate` does not create a claim; if the claim is missing, the code does not inspect the returned null. |
| [10–13](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/claimAnalysis.service.ts#L10-L13) | Provider or first database-update errors enter `catch`. The error is logged with claim ID, and another update attempts `aiStatus: FAILED` while leaving the claim itself persisted. |
| [14–18](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/claimAnalysis.service.ts#L14-L18) | A second failure is logged rather than rethrown. The service resolves after handling the error, so the fire-and-forget caller does not receive a rejected promise. |

**Execution flow and limits:** claim already exists → AI request → status update. This work runs in the API process, not a durable queue; a restart can leave `PENDING`. No admin decision or claim status changes here. Errors are kept in server logs, and the public claim can remain available without AI data.

**Related walkthroughs:** [Gemini service](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Gemini-Service), [claim routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claims-Routes), [claim model](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Model).
