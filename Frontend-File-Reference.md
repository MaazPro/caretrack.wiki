# Frontend file reference

Paths below are relative to the `caretrack` repository. These entries document the current client source; package, build, HTML, and environment templates are in [Tests and Configuration Reference](https://github.com/MaazPro/caretrack/wiki/Tests-and-Configuration-Reference). Start at the [Source File Index](https://github.com/MaazPro/caretrack/wiki/Source-File-Index) for the complete tracked inventory.

## Entry, routing, and session

### [`client/src/main.tsx`](https://github.com/MaazPro/caretrack/blob/main/client/src/main.tsx)

**Purpose and flow:** Mounts React into the `root` element from `client/index.html`. It creates a TanStack `QueryClient` with one query retry, a 30-second stale interval, and no refetch on window focus, then nests Ant Design configuration/App, query, router, authentication, and `App`. It imports the global stylesheet. **Inputs/outputs:** no application props; produces the browser UI. **Dependencies/security:** `auth.tsx` needs the query provider, and routed pages need the router. This file contains no credentials or error handler.

### [`client/src/App.tsx`](https://github.com/MaazPro/caretrack/blob/main/client/src/App.tsx)

**Purpose and exports:** Default `App` component; internal `Home` and `Protected` helpers. **Inputs/outputs:** reads `{ user, loading }` from `useAuth`; renders a spinner during restoration, lazily loads `LoginPage` or `DashboardPage`, and redirects `/`, unknown paths, and mismatched roles. **Relationships:** `/login`, `/customer`, `/admin` are client routes; API role checks remain server-side. **Failure/security:** absent user goes to login; `Protected` is a navigation guard rather than the authorization boundary.

### [`client/src/auth.tsx`](https://github.com/MaazPro/caretrack/blob/main/client/src/auth.tsx)

**Purpose and exports:** `AuthProvider` and `useAuth` share `user`, `loading`, `signIn`, and `signOut`. **Inputs/outputs:** accepts child elements; reads `caretrack_token` from `sessionStorage`, calls `authApi.me` on mount, and exposes the restored user. `signIn` stores a token and user; `signOut` removes it. **Relationships:** clears TanStack Query cache on sign-in, sign-out, or failed restore, so prior-user data is not retained in the client cache. **Failure/security:** a rejected `/auth/me` removes the local token; the token is in browser session storage, not an HTTP-only cookie.

### [`client/src/api.ts`](https://github.com/MaazPro/caretrack/blob/main/client/src/api.ts)

**Purpose and exports:** `api` Axios instance, `authApi`, `claimApi`, and `errorMessage`. **Inputs/outputs:** typed helper methods accept login/register fields, claim list filters, IDs, `FormData`, status/note updates, voucher issue/code data, and return response bodies or binary blobs. **Flow:** base URL comes from `VITE_API_BASE_URL` or local fallback; the request interceptor attaches the session token; the response interceptor parses JSON errors from blob downloads. `errorMessage` uses the server message, up to two field issues, or a network fallback. **Dependencies/security:** used by all pages and claim components; only the public API URL is read from Vite environment. Receipt/voucher requests choose customer or admin paths by role; server routes enforce access.

### [`client/src/types.ts`](https://github.com/MaazPro/caretrack/blob/main/client/src/types.ts)

**Purpose and exports:** Shared frontend TypeScript contracts for `Role`, `Status`, `Priority`, `AIStatus`, `User`, `Analysis`, `Reimbursement`, `Claim`, and `Paginated<T>`. **Inputs/outputs:** compile-time shapes for API helper returns and component props; it executes no runtime code. `Claim.customerId` can be an ID or populated customer object. **Relationships:** mirrors relevant API/Mongoose fields, with dates represented as strings in JSON. **Validation/security:** types do not validate incoming network data; server Zod and Mongoose provide runtime checks.

### [`client/src/vite-env.d.ts`](https://github.com/MaazPro/caretrack/blob/main/client/src/vite-env.d.ts)

**Purpose:** Adds Vite client declarations to TypeScript so `import.meta.env` is typed. **Inputs/outputs:** compile-time reference only; no runtime behavior, validation, or secrets. It supports `api.ts` reading `VITE_API_BASE_URL`.

## Pages

### [`client/src/pages/LoginPage.tsx`](https://github.com/MaazPro/caretrack/blob/main/client/src/pages/LoginPage.tsx)

**Purpose and export:** `LoginPage` renders login and customer registration modes. **Inputs/outputs:** Ant Design form collects email/password and, for registration, full name/confirmation; calls `authApi.login` or `authApi.register`, stores `{ user, token }` through `signIn`, and navigates by role. **Relationships:** depends on `auth.tsx` and `api.ts`. **Validation/error/security:** checks required fields, email, registration password length, and matching confirmation; failed requests show `errorMessage` in a six-second toast. The server ignores any requested admin role and owns final validation.

### [`client/src/pages/DashboardPage.tsx`](https://github.com/MaazPro/caretrack/blob/main/client/src/pages/DashboardPage.tsx)

**Purpose and export:** `DashboardPage({ role })` renders the customer or admin claim workspace. **Inputs/outputs:** local state holds search, status, optional priority, page, selected claim, and new-claim drawer state; `claimApi.list` returns ten-item pages, stats, and pagination. It renders `ClaimList`, `ClaimDetailsDrawer`, and customer-only `NewClaimDrawer`. **Flow:** query key includes role and filters; list polling runs every four seconds only if a displayed claim has `PENDING` AI status. Logout clears auth/cache and navigates to login. **Error/security:** list failure shows a Retry alert; buttons depend on role for presentation, while API authorization is server-side.

## Claim components

### [`client/src/components/ClaimUI.tsx`](https://github.com/MaazPro/caretrack/blob/main/client/src/components/ClaimUI.tsx)

**Purpose and exports:** Status/priority labels and tags, `AIAnalysisCard`, `ClaimList`, `ClaimDetailsDrawer`, and `NewClaimDrawer`; internal `DateInput`. **Inputs/outputs:** list accepts claims, role, mobile flag, and open callback; the detail drawer accepts selected ID/role/open state and close callback; the new-claim drawer accepts open/close/mobile. **Flow:** list chooses table or cards; detail loads a claim while open, shows product, receipt, AI, reimbursement, admin note, and timeline. Admin mutations save status/note or retry AI, invalidate queries, and close the drawer after a successful status save. New claim builds `FormData` with a receipt and submits it. **Relationships:** calls `claimApi`, embeds `ReimbursementPanel`, and uses TanStack Query. **Validation/error/security:** form checks required fields, date, description, MIME and 5 MB file size; API errors use toasts, query failures show retry alerts. AI retry appears only for eligible admin claims, and pending vouchers remove direct Resolve from the status choices. Server role/status checks remain authoritative.

### [`client/src/components/ReimbursementPanel.tsx`](https://github.com/MaazPro/caretrack/blob/main/client/src/components/ReimbursementPanel.tsx)

**Purpose and export:** `ReimbursementPanel({ claim, role })` owns the voucher UI. **Inputs/outputs:** when an eligible admin claim has no voucher, a form sends approved amount/currency; an existing voucher renders amount, mock address, copyable code, issue time, and PDF download. Pending admin vouchers also show code verification, receipt/handover checkbox, and collection action. **Flow:** `issueReimbursement`, `verifyVoucher`, and `collectReimbursement` mutations update cached claims; a successful collection resolves the claim. Blob downloads use a temporary object URL and revoke it later. **Validation/error/security:** code pattern gates Verify, and verification plus checkbox gates collection in the UI. The server revalidates both; failures use six-second API-message toasts. The displayed address is fictional, and the panel states no funds are transferred.

## Styling

### [`client/src/styles.css`](https://github.com/MaazPro/caretrack/blob/main/client/src/styles.css)

**Purpose:** Global visual layout for authentication, dashboard, cards/table, drawers, AI and reimbursement panels. **Inputs/outputs:** CSS classes consumed by the React components; no JavaScript exports. **Flow/relationships:** desktop layouts adapt at 1023 px and 767 px media queries; under 768 px, claim tables become cards and drawers become full width through component `mobile` props plus CSS. **Security/error:** none; it only controls presentation. See [Responsive Design](https://github.com/MaazPro/caretrack/wiki/Responsive-Design).
