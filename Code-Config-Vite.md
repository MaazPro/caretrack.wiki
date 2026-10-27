# Configuration walkthrough: `client/vite.config.ts`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/vite.config.ts) · **3 lines**.

| Line | Explanation |
| --- | --- |
| [1](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/vite.config.ts#L1) | `defineConfig` provides Vite configuration typing/helper. |
| [2](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/vite.config.ts#L2) | Imports React plugin for JSX/React integration. |
| [3](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/vite.config.ts#L3) | Exports config containing that plugin. There is no proxy or custom environment injection. API base URL is read separately by `client/src/api.ts`. |

**Related walkthroughs:** [client package](https://github.com/MaazPro/caretrack/wiki/Code-Config-Client-Package), [client API](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-API).
