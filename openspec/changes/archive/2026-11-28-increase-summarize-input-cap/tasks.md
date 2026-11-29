# Tasks

## 1. Configurable input cap (resolver, endpoints, tests)

- [x] 1.1 In `app/summarize.py`, rename `MAX_INPUT_CHARS` to `DEFAULT_MAX_INPUT_CHARS = 200_000` (updating its comment) and add `max_input_chars()` next to `summary_timeout()`: read `SUMMARY_MAX_CHARS` from `os.environ` per call, parse with `int()`, and fall back to the default on a missing variable, a `ValueError`, or a value `< 1` — verify with `uv run python -c "import os; from app import summarize as s; assert s.max_input_chars() == 200000; os.environ['SUMMARY_MAX_CHARS']='123'; assert s.max_input_chars() == 123; os.environ['SUMMARY_MAX_CHARS']='-5'; assert s.max_input_chars() == 200000; os.environ['SUMMARY_MAX_CHARS']='nope'; assert s.max_input_chars() == 200000"`
- [x] 1.2 In `app/main.py`, change both rejection sites (`POST /api/summarize` and `POST /api/llm-call`) to compare against `summarize_mod.max_input_chars()` instead of the constant, keeping the rejection order and `INPUT_TOO_LONG` response shape unchanged — verify via the updated overlong tests in 1.3/1.4
- [x] 1.3 Update `tests/test_transcript_summarization.py::test_overlong_text_rejected` to use `summarize_mod.DEFAULT_MAX_INPUT_CHARS` at both assertions (the `+ 1` overlong case and the exact-cap accepted case) and add `monkeypatch.delenv("SUMMARY_MAX_CHARS", raising=False)` for determinism — verify `uv run python -m pytest tests/test_transcript_summarization.py::test_overlong_text_rejected -q` passes (T-TRANSCRIPT-SUMMARIZATION-014)
- [x] 1.4 Add `test_input_cap_from_environment` (T-TRANSCRIPT-SUMMARIZATION-066: `SUMMARY_MAX_CHARS` set small → overlong text rejected 400 `INPUT_TOO_LONG` with no backend call, and text at/below the lowered bound accepted) and `test_input_cap_invalid_env_falls_back` (T-TRANSCRIPT-SUMMARIZATION-067: non-numeric and non-positive values → rejection at the 200,000 default) to `tests/test_transcript_summarization.py` — verify `uv run python -m pytest tests/test_transcript_summarization.py -q` passes with both new tests
- [x] 1.5 Update the `summarize_mod.MAX_INPUT_CHARS` references in `tests/test_llm_call_endpoint.py` (`test_local_rejections_made_without_backend_call`) to the renamed constant, clear `SUMMARY_MAX_CHARS` in the tests that assert the default cap, and add a supplementary `test_llm_call_input_cap_from_environment` asserting `SUMMARY_MAX_CHARS` lowers the `/api/llm-call` cap (overlong at the lowered bound → 400 `INPUT_TOO_LONG` with no backend call; at/below the bound accepted) — verify `uv run python -m pytest tests/test_llm_call_endpoint.py -q` passes

## 2. Error message mirror

- [x] 2.1 Change the `INPUT_TOO_LONG` message in `app/errors.py` (`InputTooLongError.default_message`) and its mirror `ERROR_MESSAGES["INPUT_TOO_LONG"]` in `app/static/app.js` to the identical text `This transcript is too long to summarize (it exceeds the configured length limit).`, and add `test_input_too_long_message_omits_count` (T-TRANSCRIPT-SUMMARIZATION-068) to `tests/test_transcript_summarization.py` asserting the overlong 400 response carries that message and no character count — verify `grep -n "exceeds the configured length limit" app/errors.py app/static/app.js` returns both lines, `uv run python -m pytest tests/test_transcript_summarization.py::test_input_too_long_message_omits_count -q` passes, and `uv run python -m pytest tests/ -q --ignore=tests/e2e` stays green
- [x] 2.2 Confirm no test or spec asserts the old message text — verify `grep -rn "over 100,000" tests/ openspec/specs/` returns nothing
- [x] 2.3 Add a supplementary `test_input_too_long_message_matches_ui_mirror` to `tests/test_transcript_summarization.py` asserting the `ERROR_MESSAGES["INPUT_TOO_LONG"]` copy extracted from `app/static/app.js` equals the server-side 400 message (the UI map is what `messageFor()` displays) — verify `uv run python -m pytest tests/test_transcript_summarization.py -q` passes

## 3. Documentation

- [x] 3.1 In `README.md`, update both cap mentions (the "Behavior and limits" paragraph and the `INPUT_TOO_LONG` entry in the "Error messages" paragraph) to the 200,000 default with the `SUMMARY_MAX_CHARS` override, and add a `SUMMARY_MAX_CHARS` row to the environment-variable table next to `SUMMARY_TIMEOUT` noting it is read per request but, as with every environment value in a container, changing it requires a recreate — verify `grep -n "SUMMARY_MAX_CHARS\|200,000" README.md` shows the new rows and no "100,000" cap mention remains
- [x] 3.2 Update the cap mentions in `docs/summarize.md` (constants list and caps note) and `docs/errors.md` (the `InputTooLongError` row), then regenerate the HTML with `uv run python docs/generate.py` — verify `git status --short docs/` shows only `summarize.md`, `errors.md`, `summarize.html`, and `errors.html` changed and `git diff docs/` reflects the new cap text

## 4. Version and final verification

- [x] 4.1 Bump the app's minor version with `uv version --bump minor` — verify `pyproject.toml` shows the new version and `uv.lock` was updated
- [x] 4.2 Final sweep: run `uv run python -m pytest tests/ -q --ignore=tests/e2e` (green) and `grep -rn "100,000\|100_000" app/ README.md docs/` (no stale cap references — the `tests/test_http_request_limits.py` 100k-char body example is a body-size fixture, not a cap, and is intentionally untouched) — verify both pass

## Workflow follow-up

- Validate the change in a fresh session with a model that did not write the code (`opsx-validate`); the report lands under `openspec/changes/increase-summarize-input-cap/validations/`.
- Archive the change after validation passes.
