# Code walkthrough: `client/src/App.tsx`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/App.tsx) · **26 lines**.

This component selects login or role dashboard after auth restoration. It controls browser navigation, not API authorization.

| Lines | Explanation |
| --- | --- |
| [1–5](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/App.tsx#L1-L5) | `lazy` splits page bundles; `Suspense` renders a loading fallback. Router components define paths/redirects. Ant Design `Spin` is loading UI. Auth hook and `Role` type govern client view choice. |
| [7–8](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/App.tsx#L7-L8) | Named page exports are dynamically imported and adapted to a default component for `React.lazy`. Bundles load when route is rendered. |
| [10](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/App.tsx#L10) | `Home` reads current user and redirects admin to `/admin`, customer to `/customer`, or visitor to `/login`; `replace` avoids adding redirect history. |
| [11–15](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/App.tsx#L11-L15) | `Protected` takes required role, sends missing-user sessions to login, renders matching dashboard, or delegates mismatched role to `Home` for correct redirect. Server middleware still decides actual access. |
| [16–18](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/App.tsx#L16-L18) | Exported `App` waits for `AuthProvider` to finish `/auth/me` restoration before deciding routes, preventing a premature login redirect. |
| [19–25](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/App.tsx#L19-L25) | Suspense handles lazy load. `/` uses `Home`; `/login` redirects signed-in users; `/customer` and `/admin` invoke role guards; wildcard redirects unknown client paths to `Home`. |

**Flow:** mount → session restore → choose route → lazy page → dashboard. A failed restore clears token in `auth.tsx`; this file then renders login. No API request originates here.

**Related walkthroughs:** [client auth](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Auth), [entry](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Main), [dashboard](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-DashboardPage).
The [final brace](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/App.tsx#L26) closes the component function; it adds no runtime branch.
