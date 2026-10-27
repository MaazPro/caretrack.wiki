# Database models and relationships

The server uses three Mongoose models. Claims reference one user and one receipt; reimbursement is embedded in the claim.

```mermaid
erDiagram
  USER ||--o{ CLAIM : submits
  CLAIM ||--|| RECEIPT : references
  CLAIM ||--o| REIMBURSEMENT : embeds
```

## User

`User` stores `fullName`, unique lowercase trimmed `email`, `passwordHash`, `role` (`CUSTOMER` or `ADMIN`), and timestamps. `passwordHash` has `select: false`; login explicitly requests it. Role defaults to customer. The model does not store sessions.

## Claim

`Claim` stores unique `claimNumber`, `customerId`, `receiptId`, product name/category, optional model number, purchase date, issue description, status, optional admin note, optional AI analysis, `aiStatus`, status history, and timestamps. Status is one of `SUBMITTED`, `UNDER_REVIEW`, `IN_PROGRESS`, `RESOLVED`. `aiStatus` is `PENDING`, `COMPLETED`, `FAILED`, or `UNAVAILABLE`; its schema default is `UNAVAILABLE`. AI analysis contains summary, issue category, priority, and suggested action. Each status-history entry records status, change time, and optional actor ID.

The optional reimbursement subdocument has `amountMinor`, currency (`PKR`, `USD`, `EUR`, `GBP`), unique `voucherCode`, `pickupAddress`, status (`READY_FOR_COLLECTION` or `COLLECTED`), issue time/actor, and optional collection time/actor and `originalReceiptVerifiedAt`. A new claim has no reimbursement subdocument; required voucher fields apply only once one is present. Amounts are stored as integer minor units, and the server currently converts the submitted amount with `Math.round(amount * 100)`.

Indexes include unique claim number and sparse unique voucher code, plus status, AI priority, created time, and customer/created time combinations. Unique indexes are enforced by MongoDB, while Mongoose validates the document shape.

## Receipt

`Receipt` stores generated filename, original filename, MIME type, byte size, binary `data`, and creation time. The byte field has `select: false` and is explicitly selected only for an authorized download. Receipt bytes are stored in MongoDB, not on the server filesystem.
