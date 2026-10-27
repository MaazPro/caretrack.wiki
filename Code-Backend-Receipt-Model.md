# Code walkthrough: `server/src/models/Receipt.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/models/Receipt.ts) · **19 lines**.

Receipts are separate MongoDB documents referenced by claims, rather than files on API disk.

| Lines | Explanation |
| --- | --- |
| [1](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/models/Receipt.ts#L1) | Imports Mongoose and its schema constructor. |
| [3–9](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/models/Receipt.ts#L3-L9) | `ReceiptDocument` types generated filename, original filename, MIME, size, and byte buffer. It extends Mongoose Document. |
| [11–17](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/models/Receipt.ts#L11-L17) | Every field is required. `data` is a Buffer with `select: false`, so ordinary queries omit bytes; authorized download explicitly selects them. Only `createdAt` timestamp is generated. The model does not independently validate file signature or 5 MB size; route/Multer do. |
| [19](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/src/models/Receipt.ts#L19) | Exports `Receipt` for claim creation, cleanup, and protected download. |

**Flow and security:** upload route validates bytes → creates receipt → creates claim with `receiptId`; on claim-create failure it deletes that new receipt. Download route checks claim owner/admin role before loading `+data`, then sets private/no-store headers.

**Related walkthroughs:** [claim routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claims-Routes), [claim model](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Model).
