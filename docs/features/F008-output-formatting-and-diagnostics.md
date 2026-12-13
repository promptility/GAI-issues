# F008 — Output formatting and diagnostics

**Status** · Output formatting and diagnostics released. The `error` default
is implemented in the [development snapshot](../../SCOPE.md).

GAI uses the final answer as output. A profile can request a provider-supported
format and optionally render a JSON object as text. Tool and model diagnostics
are available in the Sublime console and, if configured, a log file.

## Acceptance criteria

- Send `response_format` on the initial request without tools, or on a final
  request after tool use. A configured `response_encoding` renders a JSON
  object with Jinja2 or a trusted legacy f-string. An unavailable renderer,
  invalid JSON, or a template error leaves the raw response available.
  Parsed arrays and scalars are serialized as JSON text.
- Truncated, content-filtered, or invalid answers fail without replacing
  editor text. Readable reasoning appears at INFO when the provider returns
  it, while inserted text or template processing uses only the final answer.
- Each log line carries an aligned `GAI [LEVEL]` prefix, including multiline
  reasoning and errors. Tool events include call and interaction identifiers,
  transport, elapsed time, and outcome. DEBUG can include arguments,
  responses, and tracebacks. These messages stay separate from editor output.
- The shipped log level is `error`, including when `operation.log_level` is
  omitted. An explicit User level controls the console and configured file.
  Invalid settings still produce a console error in recovery mode.

[Output and diagnostic requirements](../requirements/functional.md)
· FR-026, FR-035. [Quality requirements](../requirements/non-functional.md)
· NFR-008, NFR-010, NFR-017.

**Implementation evidence.** GAI source `gai/async_worker.py` and `gai/log.py`.
See `tests/test_response_boundaries.py`, `tests/test_thinking.py`,
`tests/test_logging.py`, and `tests/test_tool_dispatch.py`.
