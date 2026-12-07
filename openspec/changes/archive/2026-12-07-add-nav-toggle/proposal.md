# Proposal

## Why

The left-pane navigation (Transcripts / Docs) occupies a fixed 200px column on wide viewports. Users who want more horizontal room for the transcript, benchmark tables, or docs iframe have no way to reclaim that space. A header-level show/hide toggle lets them collapse the navigation on demand, matching the existing "Show logs" toggle pattern in the same header row.

## What Changes

- Add a toggle button to the application header (beside the theme picker and log toggle) that hides and re-shows the left-pane navigation (`.app-nav`).
- When the navigation is hidden, the main content pane expands to fill the freed width; the currently active view (Transcripts or Docs) is unaffected and stays displayed.
- The toggle applies at both wide and narrow viewports (at narrow widths the navigation is a horizontal row, which the same toggle hides).
- The hidden/shown state is NOT persisted: the navigation is visible by default on every page load (like the view selection and the log panel).
- No backend, API, or settings changes; no persistence layer (no `localStorage`, no server-side setting).

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `web-interface`: new requirement — a navigation visibility toggle in the header that shows/hides the left-pane navigation, with the navigation visible by default and the state not persisted across reloads.

## Impact

- `app/static/index.html`: new toggle button in `.app-header-actions`.
- `app/static/app.js`: click handler toggling the `.app-nav` visibility (following the `logs-toggle` pattern).
- `app/static/style.css`: no change expected — the button reuses the existing `.btn .btn-quiet` styles.
- `tests/e2e/test_docs_view.py`: six new e2e tests for the toggle — hide, re-show, active view preserved, default-visible, not persisted across reload, and narrow viewport.
- No changes to server code, APIs, or the `app-settings` capability.