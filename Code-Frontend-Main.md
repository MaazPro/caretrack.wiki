# Code walkthrough: `client/src/main.tsx`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/main.tsx) · **11 lines**.

The browser entry mounts the provider tree and top-level app.

| Lines | Explanation |
| --- | --- |
| [1–2](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/main.tsx#L1-L2) | React supplies StrictMode; ReactDOM creates the root and renders it. |
| [3–5](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/main.tsx#L3-L5) | TanStack Query owns server-state cache; Ant Design providers own theme and toast context; BrowserRouter provides URL navigation. |
| [6–8](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/main.tsx#L6-L8) | AuthProvider restores/stores session, `App` selects route, and global stylesheet supplies layouts and breakpoints. |
| [10](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/main.tsx#L10) | One `QueryClient` config retries failed queries once, treats data as fresh for 30 seconds, and disables refetch solely from focusing the window. Mutations have separate behavior. |
| [11](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/main.tsx#L11) | Looks up `#root` in `index.html`, creates React root, and renders StrictMode. ConfigProvider sets colors, radius and font; Ant Design App supplies `message`; QueryClientProvider encloses AuthProvider because auth clears query cache; BrowserRouter encloses routed App. The non-null assertion assumes `#root` exists. |

**Flow and errors:** HTML loads this module → providers mount → auth restoration → routes. Missing root element would fail at render, while API failures are handled in nested providers/pages. No private environment variable is read here.

**Related walkthroughs:** [routing](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-App), [auth](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Auth), [HTML entry](https://github.com/MaazPro/caretrack/wiki/Code-Config-Client-HTML).
