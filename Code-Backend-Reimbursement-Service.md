# Code walkthrough: `server/src/services/reimbursement.service.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/reimbursement.service.ts) · **75 lines**.

This module generates voucher codes, checks supplied codes, formats money, and creates an on-demand PDF. Claim routes control authorization and persistence; this service performs neither.

## Code and money helpers

| Lines | Explanation |
| --- | --- |
| [1–3](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/reimbursement.service.ts#L1-L3) | Node crypto supplies random bytes and constant-time buffer comparison. `pdf-lib` supplies document/page/font/color primitives. `Reimbursement` is a type-only import for saved voucher fields. |
| [5–7](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/reimbursement.service.ts#L5-L7) | `newVoucherCode` turns eight random bytes into 16 uppercase hex characters, groups every four, and prefixes `CTP-`. Its 64-bit random input reduces predictable codes; MongoDB also has a sparse unique voucher-code index. |
| [9–13](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/reimbursement.service.ts#L9-L13) | `voucherCodeMatches` converts both strings to buffers, returns false for unequal lengths, and otherwise uses `timingSafeEqual`. Request validation uppercases the user-supplied code before this call. Equal-length comparison avoids a normal early character-by-character exit, though route timing also depends on other work. |
| [15–17](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/reimbursement.service.ts#L15-L17) | `formatReimbursement` divides stored minor units by 100 and formats with `Intl.NumberFormat` for the stored currency. The route/model constrain currency values. |
| [19–30](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/reimbursement.service.ts#L19-L30) | `pdfText` normalizes Unicode then replaces characters outside printable ASCII with `?` because standard embedded fonts have limited glyph support. `linesFor` splits on whitespace, accumulates words while the font width fits, moves a full line into an array when the next word would overflow, and returns remaining text. It does not split a single overlong word. |

## PDF composition

| Lines | Explanation |
| --- | --- |
| [32–40](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/reimbursement.service.ts#L32-L40) | `createPickupVoucherPdf` accepts claim number, customer/product names, and saved reimbursement. It creates a 595×842 page, embeds regular/bold Helvetica and bold Courier, and defines ink/muted/blue colors. Return type is inferred as a buffer later. |
| [41–45](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/reimbursement.service.ts#L41-L45) | Blue header bar and CareTrack/title text identify the document. The subtitle explicitly says the voucher is a demo and is not proof of payment. A horizontal rule separates the header from details. |
| [47–53](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/reimbursement.service.ts#L47-L53) | Mutable `y` tracks vertical placement. The local `row(label,value)` draws a label, wraps the value in a 337-point column, writes each line 16 points below the prior one, then lowers `y` by at least 28 points. This prevents ordinary wrapped fields from overlapping the next row. |
| [54–59](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/reimbursement.service.ts#L54-L59) | Six `row` calls show claim number, customer, product, formatted authorized amount, UTC-formatted issue date, and mock pickup address. The saved issue date is expected to be a `Date` from Mongoose. |
| [61–70](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/reimbursement.service.ts#L61-L70) | Spacing precedes the verification-code label and large monospaced code. Further lines instruct the customer to bring voucher and original purchase receipt and explain staff verification. The instruction sentence uses the same wrapping helper; each line moves `y` lower. |
| [71–75](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/services/reimbursement.service.ts#L71-L75) | Fixed-position footer rule and disclaimers state the address is fictional, no funds are transferred, and the voucher is not a payment receipt. `pdf.save()` serializes the document and `Buffer.from` returns bytes for the HTTP response. |

**Execution flow:** issue route asks for a random code; verify/collect routes compare codes; voucher download route calls PDF creation from persisted data and sends its bytes. The PDF code does not move money, store a file, or check physical receipts.

**Error and security details:** rendering can reject if pdf-lib cannot encode/save content. ASCII replacement avoids many unsupported-glyph errors but can degrade non-ASCII names; very long values may exceed the single-page layout because there is no page-break logic. The caller checks customer ownership/admin role and disables caching.

**Related walkthroughs:** [claim routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claims-Routes), [claim model](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Model), [frontend reimbursement panel](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-ReimbursementPanel).
