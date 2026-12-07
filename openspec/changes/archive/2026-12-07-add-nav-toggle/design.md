# Design

## Context

See proposal.md — Why. The relevant current state:

- The left-pane navigation is `<nav class="app-nav">` in `app/static/index.html` — a 200px flex column at wide viewports, collapsing to a horizontal row at ≤800px (design D6 of the docs-view change).
- `app/static/style.css` already contains a global `[hidden] { display: none !important; }` rule (line 59), so the `hidden` attribute wins over `.app-nav`'s `display: flex` with no extra CSS.
- The header row (`.app-header-actions`) already hosts two controls with an established pattern: the theme picker (server-persisted) and the "Show logs" button, whose handler in `app/static/app.js` toggles `logPanel.hidden` and swaps the button label.
- The view-selection behavior (T-WEB-INTERFACE-025) establishes the project convention that ephemeral UI state does not survive a reload.

## Goals / Non-Goals

**Goals:**

- A header button that hides/re-shows `.app-nav`, with the main pane filling the freed width.
- Consistent behavior at wide and narrow viewports.
- Follow existing vanilla-JS patterns: `hidden` attribute toggle, label swap, `textContent` only.

**Non-Goals:**

- No persistence of any kind (no `localStorage`, no `POST /api/settings`, no `app-settings` change).
- No collapsible-to-icons or resizable navigation — binary hidden/shown only.
- No changes to view switching or the active-view logic.

## Decisions

**D1: Toggle mechanism — `hidden` attribute on `<nav class="app-nav">`.**
The handler sets `appNav.hidden = !appNav.hidden`. The existing global `[hidden] { display: none !important; }` rule makes this work despite `.app-nav { display: flex }`. Alternatives considered: a body-level class plus a CSS rule (more moving parts, same result); `display` manipulation via inline style (loses the accessibility-tree removal that `hidden` provides). `hidden` also matches how the log panel and the two view sections are toggled.

**D2: Button placement, style, and label.**
A `<button id="nav-toggle" class="btn btn-quiet">` appended to `.app-header-actions`, beside the theme picker and log toggle. Label starts as "Hide navigation" (nav visible on load) and swaps to "Show navigation" when hidden — the same label-swap pattern as "Show logs"/"Hide logs". No new CSS expected; `.btn .btn-quiet` already exists.

**D3: Accessibility — `aria-expanded` and `aria-controls`.**
The button carries `aria-controls` pointing at the nav and `aria-expanded` reflecting visibility, updated in the same handler. The logs toggle omits these (it toggles a `<pre>`, not a landmark region); the nav is a `nav` landmark with focusable items, so the expanded/controls semantics are worth adding here. `hidden` removes the nav's buttons from the tab order and accessibility tree automatically.

**D4: No persistence.**
State lives only in the DOM for the page lifetime; a reload lands with the nav visible. This matches the view-selection convention (T-WEB-INTERFACE-025) and the logs panel, and avoids touching the settings API. The user explicitly chose no persistence.

**D5: Narrow viewports need no special handling.**
At ≤800px the nav is a horizontal row, but it is the same element; `hidden` collapses it identically and `.app-main` reflows. The narrow-viewport scenario is covered by a test, not by extra logic.

## Test Strategy

- **E2E (only layer):** six new tests in `tests/e2e/test_docs_view.py`
  implementing T-WEB-INTERFACE-033..038: toggle hides the nav and the main
  pane takes the freed width, toggle re-shows it with both items, hiding keeps
  the active Docs view, nav visible on load, hidden state not surviving a
  reload, and the 420px narrow viewport (reusing the `browser` fixture and the
  `_assert_no_horizontal_overflow` sweep of T-WEB-INTERFACE-024). The module
  header's ID inventory is updated to include T-WEB-INTERFACE-033..038
  (task 2.7).
- **No unit/API tests:** the change is UI-only — no server, API, or
  `app-settings` change — so the non-e2e suite is untouched.
- **Regression:** full e2e suite (`uv run python -m pytest tests/e2e/ -q`) and
  non-e2e suite (`uv run python -m pytest tests/ -q --ignore=tests/e2e`).

## Risks / Trade-offs

- [With the nav hidden there is no visible way to switch views] → The toggle button stays visible in the header and re-shows the nav; switching views is a deliberate action, and the header remains the app's persistent control strip. Accepted.
- [`hidden` on `.app-nav` interacts with the ≤800px media query] → Verified: the media query only restyles the nav; `display: none !important` from the global rule still applies. Covered by the narrow-viewport test (T-WEB-INTERFACE-038).
- [Label text length ("Hide navigation") could crowd the header at 420px] → The existing header row already fits the theme select plus "Show logs"; one more short quiet button fits, and the narrow-viewport test asserts no horizontal overflow.