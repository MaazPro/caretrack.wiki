# `server/tsconfig.json` walkthrough

[Source at the documented commit](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tsconfig.json#L1-L14).

| Lines | Statement-level behavior |
| --- | --- |
| [1–2](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tsconfig.json#L1-L2) | Open JSON and compiler options. |
| [3–5](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tsconfig.json#L3-L5) | Target ES2022 and use NodeNext module emission and resolution for the server's ESM imports. |
| [6–7](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tsconfig.json#L6-L7) | Emit compiled files to `dist`, preserving paths relative to `src`. |
| [8–11](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tsconfig.json#L8-L11) | Enable strict checking and interoperability for CommonJS imports; skip declaration checks and allow JSON imports. |
| [12–14](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/server/tsconfig.json#L12-L14) | Close options and include `src` only. Tests are not part of this build. |

Compiler diagnostics are surfaced by the TypeScript command; this config has no runtime path. Related: [server package scripts](https://github.com/MaazPro/caretrack/wiki/Code-Config-Server-Package).
