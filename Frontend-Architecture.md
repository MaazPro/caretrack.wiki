# Frontend architecture

`client/src/main.tsx` creates the React root and providers for Ant Design, TanStack Query, React Router, and authentication. `App.tsx` lazily loads the login and dashboard pages and protects `/customer` and `/admin` according to the current user's role. The user is restored with `/auth/me` when a stored session token exists.

`client/src/api.ts` owns the Axios instance and typed API helpers. Its request interceptor adds `Authorization: Bearer <token>` from `sessionStorage`. Its response interceptor parses JSON error bodies received as blobs from receipt or voucher downloads; `errorMessage` turns API messages and field errors into toast text. [Error Handling](https://github.com/MaazPro/caretrack/wiki/Error-Handling) describes the server contract.

The dashboard uses a query key that includes role, page, search text, status, and priority. It fetches server-side pages of ten claims. Admins can filter by AI priority and see customer names; customers can open the new-claim drawer. Table rows become cards below the `md` breakpoint. Detail and list queries poll only when AI status is pending.

`ClaimUI.tsx` groups the claim table/card list, detail drawer, status tags, AI card, and new-claim drawer. The detail drawer loads a claim only while open, shows the receipt and timeline, and lets admins advance status or retry eligible AI assessments. A successful admin status save invalidates claim queries and closes the drawer. `ReimbursementPanel.tsx` handles voucher issue, PDF download, code verification, and collection.

The UI's role checks control presentation, while the Express API enforces access. See the [Frontend File Reference](https://github.com/MaazPro/caretrack/wiki/Frontend-File-Reference) for each component's inputs, outputs, and dependencies.
