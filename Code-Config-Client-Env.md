# `client/.env.example` walkthrough

[Line 1](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/.env.example#L1) supplies a local example `VITE_API_BASE_URL=http://localhost:5000/api`. Vite exposes `VITE_` variables to browser code, so this value must remain public. [`api.ts`](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-API) reads it to form request URLs. Deployed environments must set their own value; this example is not a deployed URL. The single line has no control flow or error handler.
