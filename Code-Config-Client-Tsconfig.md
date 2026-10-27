# `client/tsconfig.json` walkthrough

[Source at the documented commit](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/tsconfig.json#L1-L9). TypeScript checks the client and Vite config; `noEmit` leaves output generation to Vite.

| Lines | Statement-level behavior |
| --- | --- |
| [1–2](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/tsconfig.json#L1-L2) | Open the JSON object and compiler options. |
| [3](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/tsconfig.json#L3) | Target ES2022; use standard class-field semantics; make ES2022, browser DOM, and iterable DOM types available. |
| [4](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/tsconfig.json#L4) | Keep ES modules for bundling; skip library declaration checks; resolve imports as a bundler; allow TypeScript extension imports. |
| [5](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/tsconfig.json#L5) | Allow JSON imports; require file-isolated compilation; suppress TypeScript output; transform JSX with React's automatic runtime; enable strict type checks. |
| [6](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/tsconfig.json#L6) | Flag unused locals, unused parameters, and accidental switch fallthrough. |
| [7–9](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/tsconfig.json#L7-L9) | Close options and include `src` plus `vite.config.ts` in type checking. |

Type errors block the configured check/build script; this file has no runtime error handler. Related: [Vite config](https://github.com/MaazPro/caretrack/wiki/Code-Config-Vite).
