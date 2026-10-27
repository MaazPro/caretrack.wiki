# Code walkthrough: `client/src/components/ReimbursementPanel.tsx`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx) · **86 lines**.

This component appears inside claim details for both roles. It issues vouchers for eligible admins, shows voucher information/downloads to both roles, and records collection for admins. It does not transfer funds.

## Imports and state

| Lines | Statement-level explanation |
| --- | --- |
| [1–7](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L1-L7) | Ant Design provides cards, forms, code copy text, input/checkbox, alerts and toast context; icon marks the PDF action. TanStack Query provides mutation/cache hooks; Day.js formats timestamps; React tracks collection interaction state. API helpers supply HTTP calls/error text; `Claim` and `Role` type props. |
| [9](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L9) | `money` converts saved minor units to major units and uses `Intl.NumberFormat` with stored currency for display. |
| [11–17](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L11-L17) | `ReimbursementPanel` receives a claim and role. Local `voucherCode` is text entered for verification; `verifiedCode` records the last successful UI check; `receiptChecked` records the checkbox. `reimbursement` aliases the optional claim field. Toast and query clients come from providers. |
| [18–21](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L18-L21) | `refresh` invalidates all `claims` list and `claim` detail query prefixes. New API data then replaces issue/collection state in the drawer and dashboard. |

## Mutations and download

| Lines | Statement-level explanation |
| --- | --- |
| [22–26](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L22-L26) | `issue` sends amount/currency to the admin API. On success it announces issuance and refreshes queries; on failure it shows the server message for six seconds. `isPending` later disables/spins the submit button. |
| [27–31](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L27-L31) | `verify` sends entered code to the selected claim's admin verification route. Success stores trimmed uppercase code as locally verified and shows success; failure clears verified state and shows server guidance. The backend performs the actual comparison. |
| [32–36](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L32-L36) | `collect` posts the verified code (the API helper includes literal `originalReceiptVerified: true`). Success refreshes queries and announces resolved status; failure preserves the UI and shows a toast. The backend rechecks code and state. |
| [37–49](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L37-L49) | `downloadVoucher` fetches a role-specific PDF blob, creates an object URL, constructs/attaches a temporary anchor with claim-based `.pdf` filename, clicks it, removes the anchor, and revokes the URL after one minute. Failure displays the API message. It does not itself generate PDF content. |

## Conditional rendering and forms

| Lines | Statement-level explanation |
| --- | --- |
| [51–53](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L51-L53) | When the claim has no voucher, only an admin with `UNDER_REVIEW` or `IN_PROGRESS` sees an issue card; all other cases return `null`. This is a UI availability check, with independent API enforcement. |
| [54–60](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L54-L60) | The issue card explains status impact. Form initializes currency as PKR, requires a 0.01–1,000,000 amount with two-decimal input precision, requires one of four currencies, and sends form values through `issue.mutate`. Loading state comes from the mutation. |
| [63–67](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L63-L67) | `ready` distinguishes pending from collected voucher. Card title and alert severity/message change accordingly. Pending text instructs voucher and original receipt presentation at the mock address; collected text formats `collectedAt`. The code assumes collected data includes that timestamp. |
| [68–75](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L68-L75) | Descriptions render formatted amount, saved address, **copyable verification code for both customer and admin even before collection**, and issue time. Download triggers `downloadVoucher`; disclaimer states fictional address, no electronic funds transfer, and that voucher is not proof of payment. |
| [76–78](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L76-L78) | Collection controls appear only for an admin and a ready voucher. Text asks staff to inspect the customer's voucher and original receipt. |
| [79](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L79) | Controlled code input uppercases new text and resets both previous verification and receipt checkbox on every edit. It caps entry at the 23-character voucher format. |
| [80–81](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L80-L81) | Verify stays disabled until the local `CTP-` plus four hex groups pattern matches; click sends trimmed text. While pending it shows loading. A successful verify displays the approved amount and success alert. |
| [82–86](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L82-L86) | Checkbox becomes available after code verification and states that staff checked original receipt **and** handed over the amount. Collection button requires both verified code and checked box, posts that code, and shows loading. The `!` assertion tells TypeScript the code exists under this disabled condition; the server is still authoritative. |

## Conditional paths and state changes

The [issue branch](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L51-L60) first checks whether `claim.reimbursement` exists. Without one, customers and admins outside `UNDER_REVIEW`/`IN_PROGRESS` get no panel; an eligible admin gets the form. The form supplies a PKR default, a required amount constrained in the input to 0.01–1,000,000 with two decimals, and a required choice among PKR/USD/EUR/GBP. `onFinish` sends these values through `issue.mutate`; server validation and conditional update decide acceptance. The success callback toasts and invalidates both list/detail queries so the newly issued voucher appears.

With a voucher, [the `ready` condition](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L63-L67) selects either ready or collected title, alert severity, and explanatory text. Ready text instructs collection at a **mock** address with voucher and original receipt. Collected text formats `collectedAt`. [Description items](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L68-L73) independently show formatted minor-unit amount, stored pickup address, copyable code, and issue time for either role. Copyability is available before collection; it is not gated on verification. PDF download [lines 37–48](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L37-L48) fetches bytes from a role-specific route, builds a temporary object URL and anchor, clicks it, removes the anchor, and revokes the URL after one minute. A failed fetch displays the API error.

The [admin collection gate](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L76-L84) requires both admin role and ready status. Editing the code uppercases it and clears prior `verifiedCode` and `receiptChecked`, preventing an old success from authorizing a new string. The Verify button requires a locally valid `CTP-` pattern, then sends the trimmed code. The [verify mutation](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L27-L31) saves the normalized code only after server success; failure clears it. The success alert displays amount but does not write collection state.

```tsx
// Source lines 82–83, shortened: both local conditions are required to enable collection.
disabled={!verifiedCode || !receiptChecked}
onClick={() => collect.mutate(verifiedCode!)}
```

The [checkbox and button](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L82-L83) encode staff attestation that the original receipt was checked **and** the amount handed over. The TypeScript `!` asserts a code exists for the click path; runtime safety comes from the disabled condition and server recheck. [`claimApi.collectReimbursement`](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-API) adds `originalReceiptVerified: true`. The server records the claim as resolved only if code and state still match. The UI cannot prove a physical handover; the admin can copy the displayed code.

**Execution flow:** no voucher + eligible admin → issue mutation → refreshed ready voucher; customer/admin can view/copy/download; admin enters and verifies code → checks receipt/handover box → collect mutation → refreshed collected/resolved state.

**Error and security details:** UI guards help prevent invalid clicks, but role, code, amount and collection state are revalidated server-side. Because the admin can see/copy the code in the same panel, successful code verification alone does **not** establish that the customer physically presented the voucher. The checkbox is a staff attestation, not automated evidence of a physical receipt or payment.

**Related walkthroughs:** [claim UI](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-ClaimUI), [client API](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-API), [claim routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claims-Routes), [PDF service](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Reimbursement-Service).
The [closing brace at line 61](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/components/ReimbursementPanel.tsx#L61) ends the preceding block; it adds no separate operation.
