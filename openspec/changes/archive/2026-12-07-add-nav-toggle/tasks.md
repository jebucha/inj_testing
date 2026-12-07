# Tasks

## 1. Header toggle button

- [x] 1.1 Add `<button id="nav-toggle" class="btn btn-quiet" type="button" aria-controls="app-nav" aria-expanded="true">Hide navigation</button>` to `.app-header-actions` in `app/static/index.html`, and give the `<nav class="app-nav">` element `id="app-nav"` (design D2–D3). Verify: serving the app shows the button in the header row beside the theme picker and log toggle.
- [x] 1.2 Wire the click handler in `app/static/app.js` next to the view-navigation section: add `var appNav = document.getElementById("app-nav")` beside the existing `navTranscripts`/`navDocs`/`viewTranscripts`/`viewDocs` declarations, toggle `appNav.hidden`, swap the label between "Hide navigation" and "Show navigation", and keep `aria-expanded` in sync (design D1). Verify: in the browser, clicking hides the nav and the main pane expands to full width; clicking again restores it; no console errors.

## 2. E2E tests

- [x] 2.1 Add `tests/e2e/test_docs_view.py::test_nav_toggle_hides_nav` (T-WEB-INTERFACE-033): after clicking `#nav-toggle`, the nav is not visible, the main pane spans the full viewport width, and the toggle label reads "Show navigation". Verify: `uv run python -m pytest tests/e2e/test_docs_view.py::test_nav_toggle_hides_nav -q` passes.
- [x] 2.2 Add `tests/e2e/test_docs_view.py::test_nav_toggle_shows_nav` (T-WEB-INTERFACE-034): after hiding then toggling again, the nav is visible with both items, the main pane shares width again, and the toggle label reads "Hide navigation". Verify: `uv run python -m pytest tests/e2e/test_docs_view.py::test_nav_toggle_shows_nav -q` passes.
- [x] 2.3 Add `tests/e2e/test_docs_view.py::test_nav_toggle_keeps_active_view` (T-WEB-INTERFACE-035): switch to the Docs view, hide the nav, and the Docs content remains displayed with no view switch. Verify: `uv run python -m pytest tests/e2e/test_docs_view.py::test_nav_toggle_keeps_active_view -q` passes.
- [x] 2.4 Add `tests/e2e/test_docs_view.py::test_nav_visible_by_default` (T-WEB-INTERFACE-036): on page load the nav is visible and the toggle label reads "Hide navigation". Verify: `uv run python -m pytest tests/e2e/test_docs_view.py::test_nav_visible_by_default -q` passes.
- [x] 2.5 Add `tests/e2e/test_docs_view.py::test_nav_toggle_not_persisted` (T-WEB-INTERFACE-037): hide the nav, reload, and the nav is visible again. Verify: `uv run python -m pytest tests/e2e/test_docs_view.py::test_nav_toggle_not_persisted -q` passes.
- [x] 2.6 Add `tests/e2e/test_docs_view.py::test_nav_toggle_narrow_viewport` (T-WEB-INTERFACE-038): at a 420px viewport, clicking the toggle hides the collapsed horizontal nav row with no horizontal overflow. Verify: `uv run python -m pytest tests/e2e/test_docs_view.py::test_nav_toggle_narrow_viewport -q` passes.
- [x] 2.7 Update the `tests/e2e/test_docs_view.py` module docstring's test-ID inventory from `(T-WEB-INTERFACE-019 .. 026, 032)` to include T-WEB-INTERFACE-033..038. Verify: the docstring lists the new range and `uv run python -m pytest tests/e2e/test_docs_view.py -q --collect-only` collects the six new tests.

## 3. Version and final verification

- [x] 3.1 Bump the app's minor version with `uv version --bump minor` — verify `pyproject.toml` shows the new version and `uv.lock` was updated.
- [x] 3.2 Final sweep: run `uv run python -m pytest tests/ -q --ignore=tests/e2e` (green) and `uv run python -m pytest tests/e2e/ -q` (green, including the six new nav-toggle tests and the pre-existing nav tests T-WEB-INTERFACE-019..024).

## 4. Validation follow-up (VD-1, VD-2)

- [x] 4.1 Update `docs/static/index-html.md` and `docs/static/app-js.md` for the navigation toggle and the `app-nav` id (element inventory, invariants, design decisions), then run `uv run python docs/generate.py`. Verify: `git diff --stat docs/` shows only the two corresponding `.md`/`.html` pairs changed and the rendered pages contain the new text. (VD-1)
- [x] 4.2 Assert `aria-controls`/`aria-expanded` in the default/hide/show nav-toggle tests so design D3's accessibility contract is exercised. Verify: the three declared test commands still pass. (VD-2)

## Workflow follow-up

- Validate the change with a fresh session per AGENTS.md (`/opsx-validate`), then archive (`/opsx-archive`) once validation passes.