# Proposal

## Why

The summarization input cap is a hardcoded constant (`MAX_INPUT_CHARS = 100_000` in `app/summarize.py`). Transcripts above it — observed in the wild at 118,207 characters — are rejected with `INPUT_TOO_LONG` with no way to accept them. The real constraint is the context window of whichever model the operator has configured, so the cap belongs under operator control, not pinned in code.

## What Changes

- Raise the default summarization input cap from 100,000 to 200,000 characters.
- Make the cap operator-configurable via a new `SUMMARY_MAX_CHARS` environment variable, read per request (mirroring the existing `SUMMARY_TIMEOUT` handling): non-numeric or non-positive values fall back to the 200,000 default.
- The cap continues to apply to both `POST /api/summarize` and `POST /api/llm-call` (the benchmark's preset call), governed by the single shared constant/env var as today.
- The `INPUT_TOO_LONG` error message (server side in `app/errors.py` and its UI mirror in `app/static/app.js`) drops the hardcoded character count.
- Spec: the overlong-rejection scenario is reworded to the configurable cap; a new scenario covers the env-var override and its fallback.

## Capabilities

### New Capabilities

(None)

### Modified Capabilities

- `transcript-summarization`: the "Summarize endpoint" requirement's overlong-text rejection changes from a fixed 100,000-character cap to a cap defaulting to 200,000 characters and overridable via `SUMMARY_MAX_CHARS`; the rejection order and backend-free behavior are unchanged.

## Impact

- Code: `app/summarize.py` (constant renamed `DEFAULT_MAX_INPUT_CHARS`, new `max_input_chars()` resolver), `app/main.py` (the two rejection sites read the resolver), `app/errors.py` + `app/static/app.js` (message reword).
- Tests: existing overlong tests switch to the renamed constant with the env var cleared; new test requirements for the env override (set small → overlong at the lower bound; non-numeric and non-positive → default) and for the reworded `INPUT_TOO_LONG` message (no character count, server/UI mirror identical); a supplementary `/api/llm-call` test asserts the shared cap honors the env var.
- Docs: `README.md` (two spots), `docs/summarize.md`, `docs/errors.md`, and the regenerated HTML views.
- Not touched: the 5 MiB `http-request-limits` body limit (200,000 chars ≈ 800 KB worst-case UTF-8 plus JSON — still over 6× under it), the provider config schema, and the rejection order at both endpoints.
- User-visible behavior change (a previously rejected transcript is now accepted) → minor version bump before archiving, per repository convention.
