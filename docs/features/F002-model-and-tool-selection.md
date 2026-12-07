# F002 — Model and tool selection

**Status** · Implemented in the v1.2.1 baseline.

Users can configure OpenAI-compatible endpoints and choose model presets for a
buffer or window. Supported providers can supply model catalogs scoped to a
window. Profiles can enable HTTP functions, configured MCP servers, structured
output, and provider-supported thinking settings. MCP uses a separate Python
environment.

## Acceptance criteria

- Buffer selection takes precedence over window selection. Unsetting it
  restores the window or configured default behavior.
- The effective preset supplies the provider, model, and configured tools.
- Provider discovery keeps credentials local and reconstructs inference
  profiles using configured settings. A catalog refresh failure preserves
  available cached models.
- Tool selection controls what is advertised and callable. Selected HTTP and
  MCP tools can run in the same interaction.
- A user can change the Ask model for subsequent messages while keeping the
  conversation, once the current request finishes or is cancelled.

Related [model and configuration](../requirements/functional.md#configuration-models-and-output)
and [tool requirements](../requirements/functional.md#http-and-mcp-tools).
