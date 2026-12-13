# Scope

This scope describes the GAI development snapshot at source commit `7404a7e`,
based on `v1.2.2`. It covers the Sublime Text plugin and its distribution
tooling. See the [functional requirements](docs/requirements/functional.md) for observable
behavior and the [non-functional requirements](docs/requirements/non-functional.md)
for verification, compatibility, and operational constraints.

## Editor workflows

- **Generate, Edit, Instruct, and Combined Edit.** Use selected text or the
  supported whole-buffer and caret workflows. Each command defines whether it
  appends, inserts, or replaces text and how it handles multiple regions.
- **Ask.** Hold a conversation about the active buffer in a separate Markdown
  panel. Switch buffers for follow-up context, collapse and reopen the panel,
  change the model between answers, or close the conversation explicitly.
- **Prompt input and response alternatives.** Recall and edit recent prompts
  within their window or buffer scope. Pin and unpin recent prompts for reuse
  across buffers, windows, and editor sessions in Edit, Combined Edit,
  Instruct, and Ask. Sample multiple writing responses and choose or cycle
  through them at their insertion point.
- **Concurrent work.** Run independent requests within or across buffers and
  cancel selected tasks from the current window. Track target regions through
  intervening edits. Show progress, timeouts, errors, and model/routing status.
- **Editor integration.** Use the command palette and Preferences menu,
  customize opt-in shortcuts, control persistent status labels, and recover
  invalid settings from the settings editor.

## Models, providers, and tools

- **Chat Completions over HTTPS.** Supply a compatible endpoint and credential.
  OpenRouter is the active starter profile. New User settings include commented
  OpenAI, Google Gemini, and Vercel AI Gateway profiles. Startup guidance links
  to the OpenRouter key page and public configuration docs when setup is needed.
  Configure prompts, model parameters, connection settings, timeouts, and
  optional JSON formatting and templates with base, command, and alternate
  profiles. Select a model for a buffer or window and set per-model thinking
  preferences.
- **Provider model discovery.** Opt into a supported connection per window.
  Discover and filter chat/text models, cache catalog metadata, and keep
  credentials and inference profiles in local configuration.
- **Optional tools.** Define HTTP JSON functions and discover MCP tools from
  configured stdio or Streamable HTTP servers. Tool selection comes from
  configured server names and tool patterns. Once selected, tools can run
  automatically in a bounded conversation with the model.
- **State and diagnostics.** Persist model and sampling preferences in a
  disposable local cache, persist thinking and status preferences in user
  settings, and report diagnostics in the Sublime console or an optional file.
  Logging defaults to `error`, with more detail available through User settings.
  Active conversations and generated alternatives have an editor-session
  lifetime.

## Installation, upgrades, and delivery

- Target Sublime Text build 4213+ with the Python 3.14 plugin host, with
  additional external Python dependencies for MCP. Windows compatibility
  measures are present. Native Windows behavior remains untested.
- Support Package Control and direct archive installation. Reload plugin
  runtime modules on upgrade, clean up in-flight work, and show packaged
  release notes once per installed version.
- Update or reinstall the isolated Ubuntu development editor into the same
  portable profile while preserving existing User settings and pinned prompts.
  The installer backs up replaced archives and keeps the profile's `Data/`
  separate from the editor files being extracted.
- Build versioned archives and full release notes, and publish a public
  website and Package Control manifests from a separately selected release
  archive. Publication and catalog acceptance depend on the distribution
  process and are separate from the presence of this tooling.

## Outside current product scope

- Hosting models or providing provider accounts, credentials, or usage billing.
- Synchronizing pinned prompts or User settings across installations or machines.
- Automatic project or workspace indexing, streaming model output, and a
  native multimodal chat interface.
- Native Responses, Anthropic Messages, and provider-native inference APIs
  outside the Chat Completions request path. The payload uses legacy
  `max_tokens` and does not forward arbitrary provider parameters, such as
  `max_completion_tokens`, `top_p`, or frequency and presence penalties.
- Interactive OAuth for inference or MCP, legacy MCP SSE transport, and
  per-call tool approval prompts.
- Guaranteeing compatibility with every provider, model, or MCP server. Reports
  should identify the affected combination.
