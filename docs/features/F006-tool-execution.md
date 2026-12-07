# F006 — HTTP and MCP tool execution

**Status** · Implemented in v1.2.1.

A configured interaction can advertise HTTP JSON functions, MCP tools, or
both. Global and resolved profile selections are combined. `mcp_use` selects
servers and `tool_use` matches case-sensitive HTTP keys and MCP
`server::tool` identifiers. Only advertised functions can execute, and tool
calls run automatically within that interaction's configured selection.

## Acceptance criteria

- A handwritten HTTP function schema is validated before use. The model
  receives the schema without the endpoint. GAI POSTs JSON object arguments
  to the configured HTTP(S) URL, preserving its query string. Model
  credentials are not included in the tool POST.
- MCP servers configured at the top level can use stdio or Streamable HTTP
  through a separate Python environment. Selected servers are queried
  concurrently. One failed discovery leaves working servers available.
  Settings use qualified tool names and inference uses generated aliases.
- Tool calls execute in order and return results tied to the model's call
  IDs. MCP structured content, supported blocks, and error flags are
  serialized for the model. Malformed arguments, unadvertised names, and
  duplicate advertised names cannot dispatch unintended routes.
- After the configured round limit (default 10), request a final answer
  without tools. Structured output formatting, when configured, is applied
  to a final request after the tool phase.
- Cancellation and timeout close affected connections and sessions. Tool
  lifecycle reports identify the interaction and call and are separate from
  answer text. A remote MCP server uses its configured headers and external
  SDK TLS behavior.

[Tool requirements](../requirements/functional.md#http-and-mcp-tools)
· FR-005, FR-032, FR-033, FR-034.
[Data handling and compatibility](../requirements/non-functional.md)
· NFR-006, NFR-013, NFR-014, NFR-016, NFR-017, NFR-019, NFR-020.

**Implementation evidence.** GAI source `gai/async_worker.py`,
`gai/mcp_tools.py`, and `gai/_mcp_impl/`. See `tests/test_tool_dispatch.py`,
`tests/test_mcp_tools.py`, and the bridge and session tests.
