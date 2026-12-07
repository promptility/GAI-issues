# Scope

## Implemented in v1.2.1

- Sublime Text commands for generation, editing, instruction-based insertion,
  combined editing, and asking questions in a panel.
- OpenAI-compatible Chat Completions providers, configurable model presets,
  buffer and window model choices, and model-dependent thinking settings.
- Optional HTTP endpoint tools and MCP tools, including stdio and Streamable
  HTTP servers through a separate Python environment.
- Concurrent requests, cancellation, alternative response sampling, status
  feedback, optional keybindings, and recovery from malformed GAI settings.
- Direct archive installation and Package Control repository manifests.

## Outside current product scope

- Hosting models or providing provider accounts, credentials, or usage billing.
- Supporting editors other than Sublime Text.
- Automatic collection of project files and streaming model output.
- Guaranteeing compatibility with every provider, model, or MCP server. Reports
  should identify the affected combination.
