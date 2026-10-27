# Code walkthrough: `client/src/auth.tsx`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/auth.tsx) · **20 lines**.

This file supplies the client session context. It restores a user from a stored token, exposes sign-in/sign-out methods, and clears query cache when identity changes.

| Lines | Statement-level explanation |
| --- | --- |
| [1–4](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/auth.tsx#L1-L4) | React context/hooks and `PropsWithChildren` build the provider. TanStack Query's client is needed to clear cached user-specific data. `authApi.me` restores the profile; `User` types state/functions. |
| [6–7](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/auth.tsx#L6-L7) | `AuthContextValue` defines nullable user, loading flag, sign-in parameters, and sign-out return type. The context starts `null` so `useAuth` can detect a missing provider. |
| [8–11](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/auth.tsx#L8-L11) | `AuthProvider` receives children, accesses the already-mounted QueryClient, initializes user to null and loading to true. The app waits for restoration before routing. |
| [12–15](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/auth.tsx#L12-L15) | Mount effect checks `sessionStorage` for `caretrack_token`. Without one it stops loading. With one, it calls `/auth/me`, sets returned user on success, or removes token and clears cache on failure; `finally` clears loading. `queryClient` is the effect dependency. A stale account may therefore redirect to login on reload. |
| [16](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/auth.tsx#L16) | `signIn` clears previous queries, stores token for the current tab session, then stores the user in React state. The login page calls this before navigation. |
| [17–19](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/auth.tsx#L17-L19) | `signOut` deletes token, clears query cache, and sets user null. Provider publishes these values/functions to nested `App` and pages. |
| [20](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/auth.tsx#L20) | `useAuth` reads context and throws an explicit setup error outside the provider; normal consumers receive a non-null context value. |

**Execution flow:** provider mounts → optional `/auth/me` → routing sees loading/user → login calls `signIn` or dashboard calls `signOut`. The browser token is readable by page JavaScript because it is in `sessionStorage`; server JWT verification remains the authorization boundary.

**Related walkthroughs:** [client entry](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Main), [routing](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-App), [client API](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-API), [auth routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Routes).
