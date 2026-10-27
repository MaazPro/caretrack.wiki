# Configuration walkthrough: `client/index.html`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [source line 1](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/index.html#L1) · **1 physical line**.

That line contains the entire HTML shell: HTML5 doctype and English-language root; UTF-8 charset; viewport meta for responsive scaling; light theme color; CareTrack title; `<div id="root">` for React; and a module script pointing at `/src/main.tsx`. Vite transforms the module for development/build. There is no API request, credential or authentication logic in this file. If the root ID changed without updating `main.tsx`, mounting would fail.

**Related walkthroughs:** [client entry](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Main), [Vite config](https://github.com/MaazPro/caretrack/wiki/Code-Config-Vite).
