# Spec Delta

## ADDED Requirements

### Requirement: Navigation visibility toggle
The application header SHALL provide a navigation toggle button labeled "Hide navigation" while the navigation is visible and "Show navigation" while it is hidden. Clicking it SHALL hide or re-show the left-pane navigation. While hidden, the main content pane SHALL fill the freed space (horizontally at wide viewports, vertically at narrow viewports) with the active view unchanged. The navigation SHALL be visible on load and its visibility SHALL NOT persist across reloads.

#### Scenario: Toggle hides the navigation
- **WHEN** the user clicks the navigation toggle button
- **THEN** the left-pane navigation is no longer visible, the main content pane expands to fill the width the navigation previously occupied, and the toggle button's label reads "Show navigation"
- **Test Requirement**
  - **ID:** T-WEB-INTERFACE-033
  - **File:** tests/e2e/test_docs_view.py::test_nav_toggle_hides_nav
  - **Command:** python -m pytest tests/e2e/test_docs_view.py::test_nav_toggle_hides_nav -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Toggle re-shows the navigation
- **WHEN** the navigation is hidden and the user clicks the toggle button again
- **THEN** the navigation is visible again with the "Transcripts" and "Docs" items, the main content pane returns to sharing the width with the navigation, and the toggle button's label reads "Hide navigation"
- **Test Requirement**
  - **ID:** T-WEB-INTERFACE-034
  - **File:** tests/e2e/test_docs_view.py::test_nav_toggle_shows_nav
  - **Command:** python -m pytest tests/e2e/test_docs_view.py::test_nav_toggle_shows_nav -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Hiding the navigation keeps the active view
- **WHEN** the Docs view is active and the user hides the navigation
- **THEN** the Docs content remains displayed and no view switch occurs
- **Test Requirement**
  - **ID:** T-WEB-INTERFACE-035
  - **File:** tests/e2e/test_docs_view.py::test_nav_toggle_keeps_active_view
  - **Command:** python -m pytest tests/e2e/test_docs_view.py::test_nav_toggle_keeps_active_view -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Navigation visible by default and not persisted
- **WHEN** the page loads
- **THEN** the navigation is visible
- **Test Requirement**
  - **ID:** T-WEB-INTERFACE-036
  - **File:** tests/e2e/test_docs_view.py::test_nav_visible_by_default
  - **Command:** python -m pytest tests/e2e/test_docs_view.py::test_nav_visible_by_default -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Hidden state does not survive a reload
- **WHEN** the user hides the navigation and then reloads the page
- **THEN** the navigation is visible again on load
- **Test Requirement**
  - **ID:** T-WEB-INTERFACE-037
  - **File:** tests/e2e/test_docs_view.py::test_nav_toggle_not_persisted
  - **Command:** python -m pytest tests/e2e/test_docs_view.py::test_nav_toggle_not_persisted -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Toggle applies at a narrow viewport
- **WHEN** the viewport is narrow enough that the navigation is collapsed to a horizontal row and the user clicks the toggle button
- **THEN** the horizontal navigation row is hidden and the view content expands without horizontal overflow
- **Test Requirement**
  - **ID:** T-WEB-INTERFACE-038
  - **File:** tests/e2e/test_docs_view.py::test_nav_toggle_narrow_viewport
  - **Command:** python -m pytest tests/e2e/test_docs_view.py::test_nav_toggle_narrow_viewport -q
  - **Pass:** exit code 0, no skipped tests