# Deploy the client to Vercel

Create a Vite project connected to the `caretrack` repository and set its root directory to `client/`. The client build script is `npm run build` (`tsc -b && vite build`), and the output directory is `dist`. Because the repository uses npm workspaces and a root lockfile, confirm that Vercel installs workspace dependencies from the repository root; an equivalent root build is `npm ci && npm run build -w client`, with output at `client/dist`.

Set `VITE_API_BASE_URL` at build time to the HTTPS Render API origin **including `/api`**, for example `https://<api-host>/api`. This value is bundled into public browser code. Never put `GEMINI_API_KEY`, `JWT_SECRET`, `MONGODB_URI`, or admin credentials in a `VITE_` setting. The checked-in `client/vercel.json` rewrites application paths to `/index.html` so `/login`, `/customer`, and `/admin` can load on refresh.

Set the Render API's `CLIENT_URL` to the exact Vercel frontend origin. Rebuild the client after changing `VITE_API_BASE_URL`, then verify login, claim list requests, and direct refresh of a role route. See [Deploy to Render](https://github.com/MaazPro/caretrack/wiki/Deploy-to-Render) and [Troubleshooting](https://github.com/MaazPro/caretrack/wiki/Troubleshooting).
