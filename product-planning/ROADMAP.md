# Roadmap

## Implemented in v1.2.1

| Area | Status |
|---|---|
| Editor workflows | Generate, Edit, Instruct, Combined Edit, and Ask. Concurrent requests and cancellation. |
| Model and tool selection | Provider and model presets, scoped selections, thinking settings, HTTP tools, and MCP. |
| Setup and recovery | Configurable keymap example, shortcuts disabled at first install, and malformed-settings recovery. |
| Distribution | Release archive, public Pages build, and Package Control manifests. |

## Candidates for triage

- **Platform validation.** Verify installation, startup recovery, shortcuts,
  and MCP subprocess behavior in Windows Sublime Text. Windows compatibility
  measures are present in the source. Native Windows behavior remains untested.
- **First-run and upgrade validation.** Exercise clean installation, library
  resolution, and upgrades through Package Control and direct archives.
- **Provider interoperability.** Track reproducible gaps in model discovery,
  thinking parameters, and tool calling by provider and model.

These are candidates for discussion. A roadmap commitment should have a linked
issue, acceptance criteria, and an agreed release or milestone if one is known.
