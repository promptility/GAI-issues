# F002 — Model and tool selection

**Status** · Implemented in the v1.2.1 baseline.

Users can configure OpenAI-compatible endpoints and choose model presets for a
buffer or window. Presets can enable HTTP tools, an MCP server, and supported
thinking settings. MCP uses a separate Python environment.

## Acceptance criteria

- Buffer selection takes precedence over window selection. Unsetting it
  restores the window or configured default behavior.
- The effective preset supplies the provider, model, and configured tools.
- A user can change the Ask model for subsequent messages while keeping the
  conversation, once the current request finishes or is cancelled.

Related [functional requirements](../requirements/functional.md).
