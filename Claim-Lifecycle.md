# Warranty claim lifecycle

```mermaid
stateDiagram-v2
  [*] --> SUBMITTED: Customer submits claim + receipt
  SUBMITTED --> UNDER_REVIEW: Admin status update
  UNDER_REVIEW --> IN_PROGRESS: Admin status update or voucher issue
  IN_PROGRESS --> RESOLVED: Admin status update, or confirmed voucher collection
```

The customer sends a multipart claim request. The API validates fields and receipt, creates a receipt document, creates a claim with a generated `CT-<year>-<random>` number, and appends a `SUBMITTED` history entry. If claim persistence fails, it deletes the new receipt. If Gemini is configured, `aiStatus` starts as `PENDING` and the response is sent before assessment finishes; otherwise it starts as `UNAVAILABLE`. Gemini never changes claim status.

An admin can save a customer-visible note and move status at most one step forward. Each actual status change appends a timestamped actor entry. Saving without a status change does not add a history entry. The UI offers only the current and next status. The API is the final authority and rejects skips. A claim with a pending reimbursement voucher cannot be directly marked `RESOLVED`; collection must be recorded first.

Issuing a voucher from `UNDER_REVIEW` advances to `IN_PROGRESS`; issuing from an already `IN_PROGRESS` claim keeps its status. Confirmed collection atomically changes a pending voucher to `COLLECTED` and the claim to `RESOLVED`. See [Reimbursement Workflow](https://github.com/MaazPro/caretrack/wiki/Reimbursement-Workflow), [Gemini Integration](https://github.com/MaazPro/caretrack/wiki/Gemini-Integration), and [API Reference](https://github.com/MaazPro/caretrack/wiki/API-Reference).
