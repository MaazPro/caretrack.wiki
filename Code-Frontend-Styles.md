# Code walkthrough: `client/src/styles.css`

**Source commit:** `e9d40ad65d0577448c38c67a9dbde44b65f04578` · [complete source](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/styles.css) · **9 physical lines**. Lines 1–3 are compressed: each contains many CSS rules, documented by selector groups rather than pretending one rule equals one line.

This stylesheet is imported by `main.tsx`. It defines the brand/auth layout, dashboard, claim list/cards, drawers, and responsive breakpoints; Ant Design still supplies component base styling.

## Base and desktop rules

All selectors in this section are on [source line 1](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/styles.css#L1).

| Selector group | What the declarations do and why |
| --- | --- |
| `:root`, `*`, `body` | Set app font/text/background, global border-box sizing, zero body margin, and a 320 px minimum width. Border-box keeps padded widths predictable. |
| `.app-loading` | Uses full viewport height and grid centering for auth restoration/lazy-route spinners. |
| `.brand`, `.brand span`, `.brand-light` | Bold tight-tracked logo, blue highlighted second word, and a white/light variant over login intro blue. `white-space: nowrap` prevents brand splitting. |
| `.muted` | Shared secondary gray text used throughout forms and claims. |
| `.dashboard`, `.app-header`, `.header-inner`, `.header-user`, `.user-name` | Full-height dashboard background; white bordered 68 px header; max-width centered horizontal content with 40 px padding; flex alignment and user/name spacing. |
| `.dashboard-main`, `.page-heading...` | Limit content to 1440 px, add generous spacing, and establish heading/body hierarchy. |
| `.stats-grid`, `:has(.stat-card:nth-child(4))`, `.stat-card...` | Three-column customer stats by default; four columns when a fourth admin card exists. Card border/shadow/padding and large numeric emphasis. `:has` responds to rendered card count. |
| `.claims-panel`, `.claims-title-row`, `.filters`, `.search-control`, `.filter-control`, `.mobile-new` | White bordered claim surface; horizontal title/actions and filters; bounded search/select widths. Mobile New claim control is hidden at desktop size. |
| `.clickable-row...`, `.ant-table-wrapper...`, `.pagination-row`, `.ant-tag` | Pointer/hover affordance, styled table headers/cells, spaced pagination, and rounded status tags. Hover uses `!important` to override Ant Design cell color. |
| `.claim-cards`, `.claim-card...`, `.card-top`, `.card-bottom` | Mobile-card grid structure, clickable bordered cards, controlled body spacing, top/bottom flex rows, product/customer/date typography, and compact View button. |
| `.detail-content`, `.detail-heading`, `.detail-content h4/p`, `.analysis-meta`, `.ai-disclaimer`, `.preserve-lines` | Gap-based detail sections, muted status heading, card heading/text spacing, AI tag row/disclaimer, and `white-space: pre-wrap` for customer-entered descriptions/notes. |
| `.drawer-actions` | Right-aligned sticky form actions with border/background so submit controls remain visible while the claim form scrolls. |
| `.auth-page`, `.auth-intro...`, `.auth-form-side...`, `.auth-switch`, `.mobile-brand` | Desktop two-column login: blue introduction, centered form, responsive headline size via `clamp`, 400 px form cap, switch link alignment; mobile brand starts hidden. |
| `.ant-empty...` | Gives empty claims state enough space and keeps first-claim prompt visually separated. |

## Responsive branches

| Lines | What changes |
| --- | --- |
| [2](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/styles.css#L2) | At ≤1023 px, main/header padding shrinks, stat gaps/cards tighten, filters wrap, and login introduction padding shrinks. Table/card switch is controlled in React at the `md` breakpoint, not solely by this CSS rule. |
| [3, header and main selectors](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/styles.css#L3) | At ≤767 px, header height/logo/name/actions shrink, main/page-title spacing decreases, stats become two columns, and claim panel/title compress. The desktop New claim button hides; search/filters/mobile button become full-width one-column controls; pagination stacks vertically. |
| [3, auth and drawer selectors](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/styles.css#L3) | Same breakpoint removes the login intro, centers the form across viewport, reveals mobile brand, tightens drawer body padding, and stacks detail heading. React passes `mobile` to drawers to make their width `100%`. |

## Reimbursement and AI additions

| Lines | What changes |
| --- | --- |
| [4–5](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/styles.css#L4-L5) | Voucher descriptions gain vertical spacing; fictional-address/no-payment disclaimer is smaller and separated from button. |
| [6–8](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/styles.css#L6-L8) | Collection form uses vertical flex alignment/gaps and a top divider; heading/paragraph margins reset; code input fills card width. |
| [9](https://github.com/MaazPro/caretrack/blob/e9d40ad65d0577448c38c67a9dbde44b65f04578/client/src/styles.css#L9) | AI retry button gets top spacing inside the assessment card. |

**Execution and limits:** browser loads CSS through `main.tsx`; selectors apply as components render and media width changes. CSS controls visibility/layout only, not permissions or validation. No data, network calls, or secrets exist in this file.

**Related walkthroughs:** [client entry](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-Main), [dashboard](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-DashboardPage), [claim UI](https://github.com/MaazPro/caretrack/wiki/Code-Frontend-ClaimUI).
