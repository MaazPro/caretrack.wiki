# Code walkthrough: `client/src/pages/LoginPage.tsx`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/pages/LoginPage.tsx) · **38 lines**.

The single page switches between login and public customer registration.

| Lines | Explanation |
| --- | --- |
| [1–5](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/pages/LoginPage.tsx#L1-L5) | React stores mode/loading; Ant Design supplies form/input/buttons/text and toast context; router navigates; auth API sends requests; auth context stores session. |
| [7–14](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/pages/LoginPage.tsx#L7-L14) | `Values` types fields, with registration-only fields optional. Component initializes login mode and false pending flag, obtains message/signIn/navigate, and creates typed Ant Design form. |
| [15–19](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/pages/LoginPage.tsx#L15-L19) | Submit sets pending and chooses login or register API by mode. Registration's `fullName!` assertion assumes its conditional form validation supplied a name; server still validates. Confirmation password is not sent. |
| [20–24](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/pages/LoginPage.tsx#L20-L24) | Success stores returned user/token, shows mode-specific toast, and replaces URL with admin/customer dashboard based on server-returned role. Failure shows API message for six seconds. `finally` clears loading in both paths. |
| [25](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/pages/LoginPage.tsx#L25) | `switchMode` toggles login/register and resets form fields so values from the other mode do not carry over. |
| [26–29](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/pages/LoginPage.tsx#L26-L29) | JSX creates brand/intro and form side, selects heading/description by mode, and connects vertical form `onFinish` to submit. CSS hides intro on mobile. |
| [30–33](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/pages/LoginPage.tsx#L30-L33) | Registration-only name is required/min two chars. Email is required/type checked. Password is required; registration adds minimum eight chars and chooses browser autocomplete hint. Confirmation appears only on registration; custom validator compares with current password and reports mismatch. |
| [34–38](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/pages/LoginPage.tsx#L34-L38) | Submit button fills width and shows pending spinner. Switch link calls `switchMode` and changes label by mode. Closing JSX ends the page; no admin registration option is offered. |

**Flow and security:** validate client form → POST login/register → store token → navigate. Server revalidates fields and always creates `CUSTOMER` for registration; no password is put in a URL or local persistence beyond the session request.

**Related walkthroughs:** [client API](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-API), [auth context](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Auth), [auth routes](https://github.com/MaazPro/caretrack/wiki/Code-Backend-Auth-Routes).
