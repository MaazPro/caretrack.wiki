# Backend architecture

`server.ts` validates environment configuration and connects to MongoDB before starting Express. `app.ts` creates the request pipeline: Helmet, CORS, 100 KB JSON parsing, health route, rate-limited authentication routes, customer and admin claim routers, 404, and error handler.

The auth router creates customer accounts, checks credentials, and returns public user data with a one-day JWT. `requireAuth` verifies bearer tokens and attaches an identity to the request; `requireRole` checks customer or admin access. The claim routers validate inputs with Zod, persist records through Mongoose, and delegate AI and PDF work to services. `asyncRoute` forwards promise rejections to the centralized `errorHandler`.

```mermaid
sequenceDiagram
  participant Browser
  participant Router as Express route
  participant DB as MongoDB
  participant AI as Gemini service
  Browser->>Router: POST /api/claims (multipart + JWT)
  Router->>Router: Role, field, MIME, size, signature checks
  Router->>DB: Create receipt, then claim
  Router-->>Browser: 201 claim
  opt Gemini key configured
    Router->>AI: Analyze claim text asynchronously
    AI->>DB: Set COMPLETED / FAILED / UNAVAILABLE
  end
```

`Claim` embeds status history, optional AI data, and an optional reimbursement subdocument. `Receipt` stores uploaded bytes separately; the binary field is excluded from ordinary queries. `User` excludes the password hash from normal reads. Conditional `findOneAndUpdate` operations protect voucher issue and collection from duplicate actions. See [Backend File Reference](https://github.com/MaazPro/caretrack/wiki/Backend-File-Reference) and [Database Models](https://github.com/MaazPro/caretrack/wiki/Database-Models).
