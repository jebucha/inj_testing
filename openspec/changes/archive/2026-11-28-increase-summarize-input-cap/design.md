# Design

## Context

See proposal.md for motivation. Current state that shapes the approach:

- `app/summarize.py` owns the LLM-call bounds as module constants: `MAX_INPUT_CHARS` (100,000) and `MAX_OUTPUT_TOKENS` (16384). It is FastAPI-free; `app/main.py` imports it.
- Both `POST /api/summarize` and `POST /api/llm-call` reject with `len(request.text) > summarize_mod.MAX_INPUT_CHARS` → 400 `INPUT_TOO_LONG`, as the final step of their backend-free local-rejection orders.
- `summary_timeout()` in the same module is the established pattern for an env-driven, read-per-call bound: `SUMMARY_TIMEOUT` read from `os.environ` at call time, non-numeric falls back to `DEFAULT_SUMMARY_TIMEOUT`, no caching.
- The `INPUT_TOO_LONG` message is a stable mirror: `InputTooLongError.default_message` in `app/errors.py` and `ERROR_MESSAGES["INPUT_TOO_LONG"]` in `app/static/app.js` carry the identical text, and `messageFor()` in `app.js` prefers the local map over the server message for every known code.
- The `http-request-limits` 5 MiB body cap is independent and unaffected (200,000 chars ≈ 800 KB worst-case UTF-8 plus JSON).
- The `prompt-injection-benchmark` spec's `llm-call` requirement does not name a cap or rejection order, so no delta is needed there; only its unnumbered supplementary test references the constant.

## Goals / Non-Goals

**Goals:**

- Accept transcripts up to 200,000 characters out of the box.
- Let the operator raise (or lower) the cap per deployment via an environment variable, without a code change.
- Keep the cap backend-free and backend-call-free in every rejection path, exactly as today.

**Non-Goals:**

- No per-model context-window metadata in the provider config (considered and rejected — the overlay stores bare model ids with no metadata, and the app's scale does not justify a schema change).
- No change to the 5 MiB body limit, the rejection order, the output token cap, or the timeout.
- No UI control for the cap (it is an operator/deployment setting, like `SUMMARY_TIMEOUT`).

## Decisions

### D1: Resolver lives in `app/summarize.py`, read per request

Rename `MAX_INPUT_CHARS` to `DEFAULT_MAX_INPUT_CHARS = 200_000` and add `max_input_chars()` next to `summary_timeout()`, mirroring it: read `SUMMARY_MAX_CHARS` from `os.environ` on each call, no caching. Both rejection sites in `app/main.py` call the resolver instead of touching a constant.

- **Why**: the module already owns every LLM-call bound and is where tests reach for `monkeypatch.setenv`/`monkeypatch.delenv`; per-request reads cost one dict lookup and give edit-without-restart plus deterministic tests, exactly as the timeout does.
- **Alternative considered**: resolve once at process start. Rejected — it breaks the codebase's established env pattern and makes the value stale in long-running container deployments where the operator's mental model is "the value I set in the compose file".

### D2: Environment variable named `SUMMARY_MAX_CHARS`

- **Why**: it sits in the same namespace as `SUMMARY_TIMEOUT`, and both bounds gate the same backend-call mechanism — the timeout requirement is already worded as covering "every LLM backend call — summarize and preset". One name, one mental model.
- **Alternatives**: `MAX_INPUT_CHARS` (collides with the old constant name, reads as "set the constant"); `LLM_MAX_INPUT_CHARS` (more precise, but introduces a third namespace for two variables). Both rejected in favor of namespace consistency.

### D3: Default 200,000 characters

≈50k tokens — comfortably inside the 128k-context window class even with the 16384-token output budget, and covers the observed 118,207-character transcript with headroom. Operators on larger-window models raise the env var; the README's existing guidance ("pick models with adequate context; otherwise the backend error surfaces as `PROVIDER_ERROR`") already covers the small-window case.

- **Alternatives**: keep 100,000 as default (no out-of-the-box behavior change — that is the problem being fixed); 250,000+ (pushes common 128k-window models toward overflow as the default).

### D4: Invalid env values fall back to the default — including non-positive

`max_input_chars()` parses with `int()`; a missing variable, a `ValueError`, or a value `< 1` all yield `DEFAULT_MAX_INPUT_CHARS`.

- **Why**: `summary_timeout()` only guards non-numeric, but a cap of 0 or negative would reject *every* request with `INPUT_TOO_LONG` — a silent, operator-visible footgun the timeout pattern never needed to guard against.
- This is the one deliberate deviation from the timeout's fallback rule and is spec'd as a scenario (T-TRANSCRIPT-SUMMARIZATION-067).

### D5: Error message drops the number; the mirror is preserved

Both copies become:

> This transcript is too long to summarize (it exceeds the configured length limit).

- **Why**: `messageFor()` prefers the local `ERROR_MESSAGES` entry for every known code, so a dynamically accurate server-side number would never reach the user anyway. Keeping the static mirror preserves the "stable message the UI displays directly" architecture; the operator set the cap, so stating it in the error is nice-to-have at best.
- **Alternative considered (B-dynamic)**: build the effective cap into the server message at rejection and delete the `app.js` entry so `messageFor` falls back to `serverMessage`. Rejected — one code breaking the mirror pattern for marginal user value.

### D6: One variable governs both endpoints

`/api/summarize` and `/api/llm-call` share the constant today and keep sharing it; the benchmark's judge/preset calls accept the same cap. The `prompt-injection-benchmark` spec pins no cap value, so this is not a spec-level change there; because that spec is silent on the cap, the shared behavior is asserted by a supplementary `/api/llm-call` test (task 1.5) rather than a spec delta.

## Risks / Trade-offs

- [A 200,000-char input to a small-context model fails with the model's 4xx] → already handled: provider HTTP errors surface as 502 `PROVIDER_ERROR` with the existing retry message, and the README tells operators to pick models with adequate context. This trade was implicit in the original design's escape hatch.
- [The error message no longer states a number, so a failed request does not reveal the effective cap] → docs state the default and the env var; the operator is the audience. Accepted per D5.
- [Env var read per request could drift between the two endpoints mid-request] → each endpoint reads it once inside its own validation; drift across *different* requests is harmless (a cap change takes effect request-by-request, which is the documented behavior).
- [Worst-case body growth] → 200,000 chars is ≈800 KB at 4 bytes/char plus JSON escaping; the 5 MiB `BODY_TOO_LARGE` backstop remains over 6× above it.

## Migration Plan

1. Single deploy; no data migration. `SUMMARY_MAX_CHARS` is optional — unset deployments get the new 200,000 default.
2. Rollback: redeploy the previous version (cap returns to 100,000). No persisted state references the cap.
3. Bump the app's minor version (`uv version --bump minor`) before archiving — the change is user-visible (previously rejected transcripts now summarize).

## Test Strategy

- API-level tests drive the endpoints through `TestClient` with the chat-completions dispatch stubbed at the existing seam (each endpoint test module has its own `api` fixture that points the config file and transcript dir at `tmp_path`), so no backend is required.
- The resolver, both rejection sites, the message, and the environment override are covered in `tests/test_transcript_summarization.py`; the shared cap on the preset call is covered in `tests/test_llm_call_endpoint.py`.
- Tests clear `SUMMARY_MAX_CHARS` with `monkeypatch.delenv(..., raising=False)` whenever they assert the default, and set it with `monkeypatch.setenv` for the override cases — no process restart is involved.
- Run the non-e2e suite from the repository root: `uv run python -m pytest tests/ -q --ignore=tests/e2e`. No e2e test is added: the change is backend behavior and the UI consumes the same message string.

## Open Questions

None — the name, default, fallback rule, and message style were all settled during exploration.
