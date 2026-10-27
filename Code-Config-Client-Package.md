# Configuration walkthrough: `client/package.json`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/package.json) · **18 lines**.

| Lines | Explanation |
| --- | --- |
| [1–5](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/package.json#L1-L5) | Names/version the client workspace, marks it private, and uses ES modules. |
| [6](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/package.json#L6) | `dev` serves Vite on all local interfaces; `build` type-checks then bundles; `preview` serves built output locally. These commands produce public browser assets, so build environment values with `VITE_` are visible to clients. |
| [7–16](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/package.json#L7-L16) | Runtime packages supply icons/Ant Design controls, TanStack Query cache, Axios HTTP, Day.js dates, React rendering, and React Router navigation. Their version ranges are declared here; exact installed versions come from lockfile. |
| [17–18](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/package.json#L17-L18) | Development packages provide React typings, Vite React plugin, TypeScript and Vite. No credentials belong in this manifest. |

**Related walkthroughs:** [root workspace](https://github.com/MaazPro/caretrack/wiki/Code-Config-Root-Package), [Vite config](https://github.com/MaazPro/caretrack/wiki/Code-Config-Vite), [client TypeScript config](https://github.com/MaazPro/caretrack/wiki/Code-Config-Client-Tsconfig).
