# Deploy the API to Render

Create a Node web service connected to the `caretrack` repository. The source is an npm workspace, so the straightforward configuration is to use the repository root as the service root, `npm ci && npm run build -w server` as the build command, and `node server/dist/server.js` as the start command. The server's `server/package.json` also defines its own build and start scripts if Render is configured with `server/` as root; verify dependency installation with that layout. `server.ts` reads the Render-provided `PORT` and starts only after connecting to MongoDB.

Set these private server environment variables:

| Variable | Requirement |
| --- | --- |
| `MONGODB_URI` | Required Atlas or other MongoDB driver URI |
| `JWT_SECRET` | Required, at least 32 characters |
| `CLIENT_URL` | Exact HTTPS Vercel frontend origin permitted by CORS |
| `GEMINI_API_KEY` | Optional; enables assessment and admin retry |
| `GEMINI_MODEL` | Optional; defaults in code to `gemini-2.5-flash` |
| `PICKUP_ADDRESS` | Optional; default is clearly fictional |
| `PORT` | Normally supplied by Render; code defaults to 5000 |

Check `https://<api-host>/api/health` for `{ "status": "ok" }` after deployment. The admin seed requires `ADMIN_NAME`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` in a secure one-time environment, plus the same `MONGODB_URI` and `JWT_SECRET` needed by `getEnv`. Run `npm run seed:admin` once against the intended database; the script rejects an existing email. Keep seed credentials out of source control. Align `CLIENT_URL` with the deployed frontend and test a browser request from that origin. See [Deploy to Vercel](https://github.com/MaazPro/caretrack/wiki/Deploy-to-Vercel) and [MongoDB Atlas](https://github.com/MaazPro/caretrack/wiki/MongoDB-Atlas).
