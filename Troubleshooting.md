# Troubleshooting

| Symptom | Check |
| --- | --- |
| API never begins listening | `server.ts` connects to MongoDB first. Check the private URI, Atlas network rule, and database credentials. |
| Environment validation error at startup | `MONGODB_URI` must be nonempty; `JWT_SECRET` needs at least 32 characters; `CLIENT_URL` must parse as a URL. Review [Local Development](https://github.com/MaazPro/caretrack/wiki/Local-Development). |
| Browser cannot reach API | Confirm `VITE_API_BASE_URL` includes `/api`, points to the current HTTPS API, and was present at client build time. Check Render service availability and CORS `CLIENT_URL`. |
| `401` or redirected to login | Check for an expired/missing one-day JWT. Sign in again; the client clears an invalid restored session. |
| `403` on an admin route | Public registration creates only customers. Seed an admin account and sign in with it. |
| Claim upload returns `400` | Use a JPEG, PNG, or PDF under 5 MB, with a real file signature and all required claim fields. Server validation details appear in the client toast. |
| Claim submission succeeds but AI is absent | No Gemini key gives `UNAVAILABLE`. Provider errors, malformed output, or the 45-second abort give `FAILED`; review server logs and retry from the admin AI card when eligible. |
| Claim remains `PENDING` after restart | AI work runs in the API process. After two minutes from the claim's `updatedAt`, the admin retry endpoint accepts stale pending work. |
| Voucher issue returns `409` | Move the claim to Under review or In progress and confirm it has no issued voucher. |
| Collection or direct resolve returns `409` | Verify the code for a pending voucher, attest receipt check and handover, and use the collection action to resolve. |
| PDF download returns `404` | Confirm the claim has a voucher and the signed-in customer owns it; admins need the admin route. |

Server logs include unexpected request errors and Gemini failure details; client toasts show the API's safe public messages. Do not copy credentials, JWTs, receipt bytes, or private URIs into issue reports or Wiki pages.
