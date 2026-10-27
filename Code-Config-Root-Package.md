# Configuration walkthrough: root `package.json`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/package.json) · **12 lines**.

| Lines | Explanation |
| --- | --- |
| [1–4](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/package.json#L1-L4) | JSON root declares package name, marks it private to prevent accidental npm publishing, and defines `client` and `server` npm workspaces. |
| [5–9](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/package.json#L5-L9) | `dev` runs both workspace watchers via concurrently. `build` compiles server then client. `test` delegates to server Vitest. `seed:admin` delegates to the server seed script. |
| [10–12](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/package.json#L10-L12) | Root development dependency provides `concurrently`; closing JSON ends the manifest. No runtime secret is stored here. |

**Execution flow:** npm resolves workspaces and root lockfile; scripts invoke child workspace scripts. [Client package](https://github.com/MaazPro/caretrack/wiki/Code-Config-Client-Package) and [server package](https://github.com/MaazPro/caretrack/wiki/Code-Config-Server-Package) define the actual build/test commands. `package-lock.json` pins resolved dependency graph and is intentionally not explained line by line.
