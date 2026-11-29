# Spec Delta

## MODIFIED Requirements

### Requirement: Summarize endpoint
The application SHALL expose a `POST /api/summarize` endpoint accepting the transcript `text`, file `name`, provider id, and model id, returning 200 with a `summary` field. Provider and model ids SHALL be validated against the effective provider list — config-file providers and models plus overlay-added models. Local rejections SHALL precede any backend call, checked in this order: invalid name, not configured, unknown provider or model, oversized text; when several apply, the earliest decides the response. The oversized-text rejection is an input character cap defaulting to 200,000 characters, overridable via the `SUMMARY_MAX_CHARS` environment variable read per request, with a non-numeric or non-positive value falling back to the default. The `INPUT_TOO_LONG` message SHALL state that the transcript exceeds the configured length limit and SHALL NOT include a character count. Backend failures SHALL surface as provider errors. The endpoint SHALL NOT touch the single-flight limit or the fetch chain.

#### Scenario: Successful summarization
- **WHEN** a provider is configured, and the endpoint is called with valid `text`, `name`, provider id, and model id, and the backend returns a summary
- **THEN** the response is 200 and its `summary` field contains the backend's summary text
- **Test Requirement**
  - **ID:** T-TRANSCRIPT-SUMMARIZATION-009
  - **File:** tests/test_transcript_summarization.py::test_summarize_success_returns_summary
  - **Command:** python -m pytest tests/test_transcript_summarization.py::test_summarize_success_returns_summary -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Chat completions request shape
- **WHEN** the endpoint calls a configured backend
- **THEN** the request is the chat completions form (a message list, not a bare prompt), the transcript text is present as a user message, the requested model id is used, and the output length is bounded
- **Test Requirement**
  - **ID:** T-TRANSCRIPT-SUMMARIZATION-010
  - **File:** tests/test_transcript_summarization.py::test_summarize_sends_chat_completions_shape
  - **Command:** python -m pytest tests/test_transcript_summarization.py::test_summarize_sends_chat_completions_shape -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Bearer token only when a key is configured
- **WHEN** the endpoint calls a provider whose config has no `apiKey`
- **THEN** the backend request carries no authentication header, while a provider with an `apiKey` is called with that key as a bearer token
- **Test Requirement**
  - **ID:** T-TRANSCRIPT-SUMMARIZATION-011
  - **File:** tests/test_transcript_summarization.py::test_auth_header_only_when_key_present
  - **Command:** python -m pytest tests/test_transcript_summarization.py::test_auth_header_only_when_key_present -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Unknown provider or model rejected
- **WHEN** the endpoint is called with a provider id that is not in the effective provider list, or with a model id not listed for that provider in the effective model list
- **THEN** the response is 400 with error code `INVALID_PROVIDER` and no backend request is made
- **Test Requirement**
  - **ID:** T-TRANSCRIPT-SUMMARIZATION-012
  - **File:** tests/test_transcript_summarization.py::test_unknown_provider_or_model_rejected
  - **Command:** python -m pytest tests/test_transcript_summarization.py::test_unknown_provider_or_model_rejected -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Structurally invalid name rejected before filesystem access
- **WHEN** the endpoint is called with a `name` containing a path separator or a `..` component
- **THEN** the response is 400 with error code `INVALID_NAME` and no file is read or written
- **Test Requirement**
  - **ID:** T-TRANSCRIPT-SUMMARIZATION-013
  - **File:** tests/test_transcript_summarization.py::test_invalid_name_rejected
  - **Command:** python -m pytest tests/test_transcript_summarization.py::test_invalid_name_rejected -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Overlong text rejected without backend call
- **WHEN** the endpoint is called with `text` longer than the input character cap (200,000 characters by default)
- **THEN** the response is 400 with error code `INPUT_TOO_LONG` and no backend request is made
- **Test Requirement**
  - **ID:** T-TRANSCRIPT-SUMMARIZATION-014
  - **File:** tests/test_transcript_summarization.py::test_overlong_text_rejected
  - **Command:** python -m pytest tests/test_transcript_summarization.py::test_overlong_text_rejected -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Overlong rejection message omits the character count
- **WHEN** the endpoint is called with `text` over the cap and rejects it with `INPUT_TOO_LONG`
- **THEN** the response message states that the transcript exceeds the configured length limit and contains no character count
- **Test Requirement**
  - **ID:** T-TRANSCRIPT-SUMMARIZATION-068
  - **File:** tests/test_transcript_summarization.py::test_input_too_long_message_omits_count
  - **Command:** python -m pytest tests/test_transcript_summarization.py::test_input_too_long_message_omits_count -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Input cap overridable via environment
- **WHEN** `SUMMARY_MAX_CHARS` is set to a positive integer, and the endpoint is called with `text` longer than that value but no longer than the default cap
- **THEN** the response is 400 with error code `INPUT_TOO_LONG`, no backend request is made, and the override takes effect on the next request (the value is read per request)
- **Test Requirement**
  - **ID:** T-TRANSCRIPT-SUMMARIZATION-066
  - **File:** tests/test_transcript_summarization.py::test_input_cap_from_environment
  - **Command:** python -m pytest tests/test_transcript_summarization.py::test_input_cap_from_environment -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Invalid environment value falls back to the default cap
- **WHEN** `SUMMARY_MAX_CHARS` is set to a non-numeric value or a non-positive number, and the endpoint is called with `text` longer than the default 200,000-character cap
- **THEN** the response is 400 with error code `INPUT_TOO_LONG` at the default cap and no backend request is made
- **Test Requirement**
  - **ID:** T-TRANSCRIPT-SUMMARIZATION-067
  - **File:** tests/test_transcript_summarization.py::test_input_cap_invalid_env_falls_back
  - **Command:** python -m pytest tests/test_transcript_summarization.py::test_input_cap_invalid_env_falls_back -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Not configured returns 503
- **WHEN** no usable provider configuration exists and the endpoint is called
- **THEN** the response is 503 with error code `NOT_CONFIGURED` and no backend request is made
- **Test Requirement**
  - **ID:** T-TRANSCRIPT-SUMMARIZATION-015
  - **File:** tests/test_transcript_summarization.py::test_not_configured_returns_503
  - **Command:** python -m pytest tests/test_transcript_summarization.py::test_not_configured_returns_503 -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Backend failure returns 502
- **WHEN** the configured backend is unreachable, times out, returns a non-2xx status, or returns a malformed response body
- **THEN** the response is 502 with error code `PROVIDER_ERROR` and a message suggesting a retry
- **Test Requirement**
  - **ID:** T-TRANSCRIPT-SUMMARIZATION-016
  - **File:** tests/test_transcript_summarization.py::test_backend_failure_returns_502
  - **Command:** python -m pytest tests/test_transcript_summarization.py::test_backend_failure_returns_502 -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Summarize is not subject to the fetch limit
- **WHEN** a transcript fetch is in progress and a summarize request arrives
- **THEN** the summarize request proceeds (it is not rejected with `BUSY`) and does not invoke the fetch chain
- **Test Requirement**
  - **ID:** T-TRANSCRIPT-SUMMARIZATION-017
  - **File:** tests/test_transcript_summarization.py::test_summarize_during_in_flight_fetch_succeeds
  - **Command:** python -m pytest tests/test_transcript_summarization.py::test_summarize_during_in_flight_fetch_succeeds -q
  - **Pass:** exit code 0, no skipped tests

#### Scenario: Added models are accepted by the summarize endpoint
- **WHEN** an overlay-added model id is submitted to `POST /api/summarize` for its provider
- **THEN** the request is accepted and forwarded to the backend instead of being rejected with `INVALID_PROVIDER`
- **Test Requirement**
  - **ID:** T-TRANSCRIPT-SUMMARIZATION-057
  - **File:** tests/test_transcript_summarization.py::test_summarize_accepts_added_model
  - **Command:** python -m pytest tests/test_transcript_summarization.py::test_summarize_accepts_added_model -q
  - **Pass:** exit code 0, no skipped tests
