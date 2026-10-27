# Code walkthrough: `server/src/validators/schemas.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/validators/schemas.ts) · **34 lines**.

The exported Zod schemas parse untrusted request bodies/query strings before routes act. Importing enum arrays from the claim model keeps accepted values aligned with persistence.

| Lines | Statement-level explanation |
| --- | --- |
| [1–2](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/validators/schemas.ts#L1-L2) | Zod provides runtime parsing. Category, priority, currency and claim-status arrays come from `Claim.ts`; TypeScript types alone would not validate HTTP inputs. |
| [4–7](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/validators/schemas.ts#L4-L7) | Reusable email trims, checks email shape/254-character cap, and lowercases; registration password is 8–128 chars. Register requires trimmed 2–100-character name, email, password. Login reuses normalized email but accepts any nonempty password before bcrypt comparison. Unknown object keys are stripped by Zod's default object behavior, so a submitted role is not used. |
| [8–14](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/validators/schemas.ts#L8-L14) | Claim schema requires trimmed product name 2–120 chars, allowed product category, optional/empty model at most 100 chars, coerced date no later than now, and trimmed issue description 15–3000 chars. Upload bytes are validated separately by Multer and route logic. |
| [15–21](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/validators/schemas.ts#L15-L21) | List schema coerces page/limit from query strings to positive integers; defaults are 1/10, maximum limit 50. Search is trimmed/capped at 80 chars and defaults empty. Status/priority are optional enums; customer list ignores priority after parsing. |
| [22–25](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/validators/schemas.ts#L22-L25) | Update accepts optional status and trimmed note up to 2000 chars. Final refinement rejects a body with neither field; route code then checks transition order. |
| [27–30](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/validators/schemas.ts#L27-L30) | Voucher issue requires finite positive numeric amount ≤1,000,000, with product of 100 nearly integer (at most two decimals), and allowed currency. The route converts it to minor units. |
| [32–34](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/validators/schemas.ts#L32-L34) | Voucher code is trimmed, uppercased, and required to match `CTP-` plus four four-character hex groups. Verify requires that code. Collect additionally requires `originalReceiptVerified` to be literally `true`; route checks code and state again. |

**Execution flow:** route calls `.parse` → normalized typed data or `ZodError` → `errorHandler` returns `400` and field details. Zod validation does not authorize users; middleware and ownership checks do that separately.

**Related walkthroughs:** [claim routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claims-Routes), [claim model](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Model), [HTTP utilities](https://github.com/MaazPro/caretrack/wiki/Code-Backend-HTTP-Utilities).
