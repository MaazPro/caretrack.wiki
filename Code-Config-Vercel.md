# Configuration walkthrough: `client/vercel.json`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [source line 1](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/vercel.json#L1) · **1 physical line**.

The JSON has one `rewrites` rule: every incoming pathname matching `/(.*)` serves `/index.html`. This lets the React Router own direct visits and refreshes at `/login`, `/customer`, and `/admin`. It does not forward `/api` to Render; the browser calls `VITE_API_BASE_URL` directly. It contains no environment values or secrets.

**Related walkthroughs:** [client routing](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-App), [client API](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-API).
