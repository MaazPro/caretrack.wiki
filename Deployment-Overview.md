# Deployment overview

The repository contains a Vite client and a Node API as separate npm workspaces. A typical deployment connects the [API to Render](https://github.com/MaazPro/caretrack/wiki/Deploy-to-Render), the [client to Vercel](https://github.com/MaazPro/caretrack/wiki/Deploy-to-Vercel), and [MongoDB Atlas](https://github.com/MaazPro/caretrack/wiki/MongoDB-Atlas) to the API. Those guides describe required configuration, not a claim that any particular live environment was verified by this Wiki task.

```mermaid
flowchart LR
  V[Vercel client] -->|VITE_API_BASE_URL| R[Render API]
  R -->|MONGODB_URI| A[(MongoDB Atlas)]
  R -->|optional GEMINI_API_KEY| G[Gemini]
```

Configure `CLIENT_URL` on the API as the exact Vercel origin and `VITE_API_BASE_URL` on the client as the HTTPS API origin plus `/api`. Keep `JWT_SECRET`, `MONGODB_URI`, `GEMINI_API_KEY`, and seed credentials out of Git and out of `VITE_` variables. Admin seeding is a separate one-time operation.
