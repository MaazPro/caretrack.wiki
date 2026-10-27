# Backend code walkthroughs

These 15 files implement startup, authentication, validation, persistence, claims, Gemini assessment, and reimbursement.

| Source file | Walkthrough |
| --- | --- |
| `server/src/server.ts` | [Server startup](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Server) |
| `server/src/app.ts` | [Express application](https://github.com/MaazPro/caretrack/wiki/Code-Backend-App) |
| `server/src/config/env.ts` | [Environment parsing](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Environment) |
| `server/src/middleware/auth.ts` | [Auth middleware](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Middleware) |
| `server/src/utils/http.ts` | [HTTP utilities](https://github.com/MaazPro/caretrack/wiki/Code-Backend-HTTP-Utilities) |
| `server/src/validators/schemas.ts` | [Input schemas](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Validators) |
| `server/src/models/User.ts` | [User model](https://github.com/MaazPro/caretrack/wiki/Code-Backend-User-Model) |
| `server/src/models/Claim.ts` | [Claim model](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Model) |
| `server/src/models/Receipt.ts` | [Receipt model](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Receipt-Model) |
| `server/src/routes/auth.ts` | [Auth routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Routes) |
| `server/src/routes/claims.ts` | [Claim routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claims-Routes) |
| `server/src/services/ai.service.ts` | [Gemini service](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Gemini-Service) |
| `server/src/services/claimAnalysis.service.ts` | [Claim analysis service](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Claim-Analysis-Service) |
| `server/src/services/reimbursement.service.ts` | [Reimbursement service](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Reimbursement-Service) |
| `server/src/scripts/seedAdmin.ts` | [Admin seed script](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Seed-Admin) |

See [Backend Architecture](https://github.com/MaazPro/caretrack/wiki/Backend-Architecture) and [Code Walkthroughs](https://github.com/MaazPro/caretrack/wiki/Code-Walkthroughs-Home).
