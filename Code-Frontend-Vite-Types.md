# Code walkthrough: `client/src/vite-env.d.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [source line 1](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/vite-env.d.ts#L1) · **1 line**.

The sole triple-slash reference imports Vite's ambient client types into TypeScript. It lets `api.ts` use `import.meta.env` with Vite declarations. This declaration file exports no runtime value, runs no request, and contains no environment value. `VITE_API_BASE_URL` itself is supplied at build time or falls back in `api.ts`.

**Related walkthroughs:** [client API](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-API), [Vite configuration](https://github.com/MaazPro/caretrack/wiki/Code-Config-Vite).
