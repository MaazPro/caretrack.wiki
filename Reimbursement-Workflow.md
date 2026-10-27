# Reimbursement workflow

This is a demonstration of a physical pickup workflow. It creates no electronic payment, email, or financial transfer. The downloadable document is titled **Reimbursement Pickup Voucher** and expressly says it is not proof that payment occurred. The pickup address is configured through `PICKUP_ADDRESS` or the fictional default.

```mermaid
sequenceDiagram
  participant Admin
  participant API
  participant Claim as Claim record
  participant Customer
  Admin->>API: Issue voucher with amount + currency
  API->>Claim: Save code, amount, address, READY_FOR_COLLECTION
  API-->>Customer: Voucher data appears in account
  Customer->>API: Download voucher PDF
  Admin->>API: Verify code from voucher
  API-->>Admin: Valid + amount
  Admin->>Admin: Check original purchase receipt and hand over amount
  Admin->>API: Collect with code + receipt attestation
  API->>Claim: COLLECTED + RESOLVED + actor/timestamps
```

An admin issues a voucher only when the claim is `UNDER_REVIEW` or `IN_PROGRESS` and has no reimbursement. The request accepts a positive amount with no more than two decimal places, at most 1,000,000, and one of `PKR`, `USD`, `EUR`, `GBP`. The server stores `amountMinor` as `Math.round(amount * 100)`, a random 64-bit code formatted `CTP-XXXX-XXXX-XXXX-XXXX`, the mock address, and issue actor/time. A conditional update prevents a second voucher. Issuance advances `UNDER_REVIEW` to `IN_PROGRESS` and writes history; an already in-progress claim stays there.

The customer and admin claim drawers display the amount, address, code with a copy control, and PDF download. The PDF is generated on demand from the saved claim and customer name. Customer download requires ownership; admin download requires the admin role. The code check compares the supplied code with the pending voucher on the selected claim. The admin UI enables collection after a successful code check and a checkbox attesting that the original purchase receipt was checked and the amount handed over. The server also requires `originalReceiptVerified: true` and rechecks the code. Collection conditionally updates the voucher and claim to `COLLECTED` and `RESOLVED`, recording actor and timestamps.

The receipt check and handover are staff attestations. The app does not independently inspect a physical original receipt or prove that cash changed hands. See [API Reference](https://github.com/MaazPro/caretrack/wiki/API-Reference), [Database Models](https://github.com/MaazPro/caretrack/wiki/Database-Models), and [Backend File Reference](https://github.com/MaazPro/caretrack/wiki/Backend-File-Reference).
