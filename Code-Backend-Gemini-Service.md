# Code walkthrough: `server/src/services/ai.service.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/ai.service.ts) · **40 lines**.

This service constructs one Gemini `generateContent` request and validates the returned structured triage. It does not persist the result or decide claim status; [claim analysis service](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Analysis-Service) handles persistence.

## Imports, types, and schema

| Lines | Explanation |
| --- | --- |
| [1–3](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/ai.service.ts#L1-L3) | Zod checks provider output at runtime. `getEnv` reads the private key/model. `issueCategories` and `priorities` keep response enums aligned with `Claim`; `AIAnalysis` is the return type. |
| [5–10](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/ai.service.ts#L5-L10) | Exported `analysisSchema` requires exactly four fields. Summary/action are trimmed, nonempty, and at most 1000 characters; category/priority must match claim enums. `.strict()` rejects extra fields instead of silently storing them. |
| [12](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/ai.service.ts#L12) | `AnalysisInput` describes product name/category, optional model, and customer issue text. No receipt binary or customer email is in this interface. |

## Request and response

| Lines | Explanation |
| --- | --- |
| [14–18](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/ai.service.ts#L14-L18) | `analyzeClaim` promises `AIAnalysis` or `null`. An absent key returns `null` before network work. Otherwise an `AbortController` starts a 45-second timer; timeout causes fetch to reject. |
| [19–25](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/ai.service.ts#L19-L25) | `fetch` POSTs to the model-specific Gemini endpoint, URL-encodes the model, places the key in `x-goog-api-key`, attaches abort signal, and builds a prompt asking for human-review triage without eligibility decision. Product/model/issue text is interpolated; the key remains server-side. |
| [26–34](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/ai.service.ts#L26-L34) | `generationConfig` requests JSON and describes an object with four required fields; category and priority are enum constrained at provider level. `JSON.stringify` serializes the request body. This provider schema guides output, while the later Zod check remains the trusted validation boundary. |
| [35–38](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/ai.service.ts#L35-L38) | Non-2xx HTTP responses throw an error containing status, not the provider response body. The JSON body is parsed as unknown; a Zod shape check requires at least one candidate and takes the first candidate's first part text. `JSON.parse` and strict `analysisSchema.parse` then produce the typed return value. A missing first part, malformed JSON, or invalid fields throws. |
| [39–40](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/ai.service.ts#L39-L40) | `finally` clears the abort timer on success or failure. Errors are deliberately not swallowed here so the caller can record `FAILED`. |

**Execution flow:** read environment → optional no-key `null` → start timeout → send request → validate HTTP, candidate shape, JSON and domain fields → return analysis → clear timer. The prompt is advisory; no route or status update is made here.

**Error and security details:** timeout, network, non-2xx, JSON parse, and schema failures reject the promise. The key is read only on the server and sent in a request header. Because this function interpolates customer-supplied issue text into a prompt, its Zod output check is important: prompt content cannot directly determine persisted status or arbitrary fields.

**Related walkthroughs:** [claim analysis service](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Analysis-Service), [claim routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claims-Routes), [claim model](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Model).
