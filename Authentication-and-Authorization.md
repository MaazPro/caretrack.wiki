# Authentication and authorization

Public registration accepts name, email, and password, hashes the password with bcrypt cost 12, and always assigns `CUSTOMER`. It does not accept an admin role from the request. Login selects the normally hidden password hash and compares it with bcrypt. Both endpoints return `{ user, token }`; `user` contains ID, name, email, and role, without the hash. The JWT has the user ID as subject, role in its payload, and a one-day expiry.

The browser stores the token in `sessionStorage` and sends it as a bearer token through the Axios interceptor. On reload, `AuthProvider` calls `/api/auth/me`; a failure removes the token and clears cached queries. Signing out also removes the token and cache. Router-level navigation directs customers to `/customer` and admins to `/admin`.

The server's `requireAuth` verifies JWT signature and expected payload shape. `requireRole` returns `403` for a valid token with the wrong role. Customer detail, receipt, and voucher routes additionally compare the claim's owner ID with the authenticated user. Admin routes require the admin role. Missing or invalid sessions return `401`. The `/api/auth` router is limited to 30 requests per 15 minutes by IP at the application level.

`server/src/scripts/seedAdmin.ts` is the admin creation path: it requires configured name, email, password, and MongoDB URI, hashes the password, and rejects an existing email. There is no public admin registration endpoint. See [API Reference](https://github.com/MaazPro/caretrack/wiki/API-Reference) and [Backend File Reference](https://github.com/MaazPro/caretrack/wiki/Backend-File-Reference).
