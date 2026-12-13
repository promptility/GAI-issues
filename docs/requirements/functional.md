# Functional requirements

These requirements describe the development snapshot at source commit
`7404a7e`, based on `v1.2.2`. Source and test paths refer to the GAI plugin
repository.

## Editor commands and prompt input

| ID | Implemented behavior |
|---|---|
| FR-001 | **GAI: Edit ...** applies one instruction independently to each selected region. By default, each answer replaces its region. With only empty carets, Edit requests one answer for the entire buffer and replaces it in one undoable edit by default. `keep_prompt_text` can preserve the source. A mix of non-empty selections and empty carets is rejected for Edit. |
| FR-002 | **GAI: Generate text** makes independent requests for selected regions, appending with a blank-line separator by default. `keep_prompt_text: false` replaces selected text. **GAI: Instruct ...** appends below each selected region regardless of that setting, and inserts directly at empty carets. When every selection is empty, both commands use one whole-buffer snapshot as context and request a separate answer at each caret. Generate rejects mixed empty and non-empty regions. Instruct accepts them and uses the region's own context. |
| FR-009 | **GAI: Combined Edit ...** sends non-empty selections in buffer order, joined with blank lines, using the Edit profile and history. It always preserves source text and appends one answer after the final region. A final empty caret may specify the output point. At least one non-empty selection is required, and earlier empty regions are rejected. |
| FR-010 | A batch snapshots all source text before output changes the buffer and uses one resolved configuration. Its requests complete independently and their target regions track intervening edits. |
| FR-011 | Edit and Combined Edit share recent instructions within a window. Instruct has a separate window history. Ask history belongs to the source buffer. Each stores up to nine distinct submitted prompts, newest first. Recall remains editable and submits only on Enter. |
| FR-012 | Up/Down and Tab/Shift+Tab navigate pinned and recent prompts. Navigating back past the first item with Up restores the draft. Long prompt previews show up to three wrapped lines, with an ellipsis for omitted text. The complete instruction is submitted. |
| FR-039 | **GAI: Pin Recent Prompt ...** takes a submitted prompt from the current window's Edit, Combined Edit, or Instruct history or the current buffer's Ask history. Pins appear before recent entries in each of those command palettes across buffers, windows, and sessions in the same profile. A prompt also in recent history appears once. Recalling a pin fills editable input and uses the normal Enter-to-submit behavior. **GAI: Unpin Prompt ...** removes the shared pin and preserves the underlying recent history. |
| FR-013 | GAI quick panels support selection and cancellation, with page navigation commands bound in the keymap example. `quick_panel_page_size` accepts 1–100 and defaults to 10. |
| FR-014 | The palette exposes the supported editor workflows. The registered Write, Complete, and Whiten generators have separate configuration sections and remain callable as Sublime commands without shipped palette entries. `gai_question` remains an alias for **GAI: Ask ...**. |

**Source and checks.** `GAI.sublime-commands`, `gai/generators.py`,
`gai/core.py`, `gai/instruction.py`, `gai/quick_panel.py`.
See `tests/test_buffer_context.py`, `tests/test_multi_selection.py`,
`tests/test_instruct.py`, `tests/test_edit_history.py`,
`tests/test_instruction_preview.py`, `tests/test_pinned_prompts.py`, and
`tests/test_command_interfaces.py`.

## Ask conversations and task controls

| ID | Implemented behavior |
|---|---|
| FR-003 | **GAI: Ask ...** uses the current non-empty selections joined in buffer order, or the whole buffer if no text is selected. The read-only transcript renders answers as Markdown and keeps folded source for copying. If the Markdown library is unavailable, it displays source text. Asking and follow-ups leave the source buffer intact. |
| FR-015 | A conversation belongs to a window, with at most one answer pending in that conversation. Follow-ups from the panel input or Ask palette include previous questions and answers plus fresh context from the active source buffer. Other windows can run their own conversations concurrently. |
| FR-016 | **GAI: Collapse Ask** or `/collapse` hides the transcript. **GAI: Show Ask** restores it. Switching panels and receiving an answer in the background preserve the conversation without reopening the hidden panel. **GAI: Close Ask**, `/close`, or Escape while Ask is visible outside another palette ends the conversation and cancels pending work. Escape in another panel leaves Ask intact. Closing the window or unloading GAI also ends the conversation. Buffer prompt history survives conversation close. |
| FR-017 | **GAI: Change Ask Model ...** offers the base Question profile and currently applicable alternates, including discovery models where enabled. Selecting a profile changes subsequent requests while preserving the transcript. Cancelling keeps the current model. The picker is unavailable while an answer or model selection is pending. An explicit buffer or window model choice can also apply to the next follow-up. |
| FR-018 | **GAI: Cancel task ...** lists pending requests in the current window across buffers, including pending Ask work. The picker pauses delivery for its listed tasks. Selecting one discards its result even if it finished while the picker was open. Dismissal releases the held results and leaves pending requests running. Output already inserted is unaffected. |
| FR-019 | Writing tasks and Ask report progress and completion, timeout, failure, or cancellation. Ask also reports elapsed time against its interaction deadline and displays its current model while status information is visible. |

**Source and checks.** `gai/questions.py`, `gai/markdown_view.py`,
`gai/commands.py`, `gai/tasks.py`, and `gai/core.py`. See
`tests/test_questions.py`, `tests/test_markdown_view.py`, and
`tests/test_task_cancellation.py`.

## Configuration, models, and output

| ID | Implemented behavior |
|---|---|
| FR-007 | **GAI: Settings** and **Preferences: GAI Settings** open shipped defaults and editable user settings. The user file is a Sublime JSON object, with comments and trailing commas supported. At startup or after settings changes, unreadable or invalid settings trigger recovery with a console diagnostic, cancellation of pending requests, and **GAI: Settings** as the only GAI palette entry. Saving valid settings restores normal commands and reports recovery. |
| FR-040 | Ship OpenRouter as the only active provider. The template for a new User settings file includes commented OpenAI, Google Gemini, and Vercel AI Gateway alternates with key placeholders. Users can uncomment a profile, supply its key, and select it or set `alternates.default`. Existing User settings retain their contents. |
| FR-041 | Show a read-only **GAI API Key Setup** tab when valid startup settings leave the OpenRouter base without a key and no enabled alternate has a configured credential. Explain where to save the key and link to the public configuration and provider guides. Saving a credential for the base or an enabled alternate dismisses the tab. A request against a starter provider with a missing key or shipped placeholder reports a provider-specific error before contacting the endpoint. A provider's rejection of a filled key follows normal request error handling. |
| FR-020 | Resolve the base `oai` profile, the command section, and a flat named alternate. `__meta__` controls scalar priority and prompt concatenation. Without a priority override, the base wins colliding scalars in the base-to-command merge and the alternate wins them in the alternate merge. Command-specific alternate definitions can augment global presets. A named `alternates.default` selects a preset, an empty default selects the base, and an omitted default offers the model picker when alternatives exist. |
| FR-021 | Use a configured hostname, Chat Completions path, credential, and model or deployment. Send the system persona, configured prompt, command instruction where applicable, and text context with the configured temperature and legacy `max_tokens`. Support provider-specific auth headers and optional `open_ai_headers`. Settings strings are literal, with no environment-variable expansion. |
| FR-004 | **GAI: Select model ...** chooses the base profile, a named preset, or an available discovery model, then asks for buffer or window scope. Apply the selected model and connection and retain the normal prompt and tool merge rules. A buffer choice takes precedence over the window choice, including for clones. **GAI: Unset model ...** removes the requested scope and restores the next applicable choice or configured default/picker. Cancelling either picker leaves the current choice in place. |
| FR-022 | Restore model selections from Sublime's local cache using file identities or restored session identities. Saving an unsaved buffer carries its choice to the file identity. Removing a preset or encountering missing or invalid cache data falls back to available choices. The legacy buffer-only `gai_set_buffer_model` command remains callable by custom bindings. |
| FR-023 | **GAI: Enable provider models ...** opts the current window into a configured, credentialed connection. Discovery adapters cover OpenRouter, Vercel AI Gateway, Requesty, Portkey, Azure / Foundry, Bedrock Mantle, Vertex AI, and Gemini. Filter models explicitly marked unsuitable for chat/text, retain applicable manual presets, and build inference profiles using local connection settings. **GAI: Disable provider models** restores the normal model choices for that window. |
| FR-024 | Catalog discovery runs in the background and caches metadata by connection. It refreshes on enable or activation as needed after the configured cache lifetime, 24 hours by default. **GAI: Refresh provider models** requests a fresh catalog. Failed refreshes preserve available cached models. Changing connections filters inapplicable model choices without erasing another window's or buffer's stored preference. |
| FR-025 | **GAI: Set Thinking** selects a configured model and saves its preference in user settings. Off, Minimal, Low, Medium, High, Extra high, and Maximum apply to future requests for that model, including follow-ups. Default removes the override. Requests use the provider's configured reasoning form or GAI's provider-specific mapping. Provider/model support controls the actual effect. |
| FR-026 | Support provider-formatted output via `response_format`. The format is sent directly without tools, or in a final request after the tool phase. `response_encoding` optionally renders JSON objects using Jinja2 or a trusted legacy Python f-string template. Invalid JSON, a missing library, or a template error falls back to raw output. Parsed arrays and scalars are serialized as JSON text. Only final answer content is used for text output. |
| FR-027 | Show effective model, provider, and sampling state in the buffer status bar, with a separate label for the current Ask model. **GAI: Toggle status information** saves visibility to user settings. Hidden labels can reappear temporarily on GAI commands. `fully_disabled` suppresses those labels, including temporary reveals, while progress and errors still appear. |

**Source and checks.** `GAI.sublime-settings`, `examples/user.sublime-settings`, `CONFIGURATION.md`,
`plugin.py`, `gai/config.py`, `gai/validate_config.py`,
`gai/buffer_models.py`, `gai/model_choice_cache.py`,
`gai/provider_catalog.py`, `gai/provider_models.py`, `gai/thinking.py`,
`gai/status_information.py`, and `gai/async_worker.py`. See the
corresponding suites in `tests/`, including `test_plugin_loading.py`, `test_async_worker.py`,
`test_validation_boundaries.py`, `test_http_transport.py`, and
`test_response_boundaries.py`.

### Settings covered by these requirements

| Setting or section | Role |
|---|---|
| `oai`, `command_generate`, `command_edits`, `command_instruct`, `command_question`, `command_write`, `command_completions`, `command_whiten` | Base connection and command behavior. Combined Edit uses `command_edits`. |
| `alternates`, `__meta__.input_prio_keys`, `__meta__.input_prio_str_keys`, `__meta__.target_prio_str_keys` | Model/provider presets and merge rules. String rules insert a blank line and control ordering. Consult the configuration guide for direction in each merge phase. |
| `open_ai_base`, `open_ai_endpoint`, `open_ai_key`, `open_ai_headers`, `model` | Inference connection, credential, additional headers, and model or deployment. |
| `persona`, `prompt`, `keep_prompt_text`, `temperature`, `max_tokens`, `response_format`, `response_encoding` | Prompt construction, supported editing behavior, model parameters, and optional structured output and rendering. |
| `model_thinking`, `reasoning_effort`, `reasoning` | Saved per-model overrides and alternative provider payload formats. Encrypted reasoning is not logged. |
| `provider_models.connections`, `provider_models.cache_hours`, `model_discovery` | Additional discovery profiles, catalog expiration, and provider options such as auth mode, resource, deployment account, or publisher. |
| `max_seconds`, `http_timeout`, `ssl_verify` | Interaction deadline, socket timeout, and model/HTTPS-tool certificate verification. Shipped base timeouts are 120 seconds and 60 seconds respectively. |
| `tools`, `tool_use`, `mcp`, `mcp_use`, `max_tool_iterations` | Endpoint schemas, tool filtering, external interpreter and server definitions, server filtering, and tool round limit. MCP request and discovery timeouts default to five seconds each. |
| `multi_generation.samples`, `multi_generation.mode`, `multi_generation.parallel_requests` | Shipped defaults are three samples, auto mode, and three parallel requests. Sampling still needs to be enabled for the buffer. |
| `status_information.enabled`, `status_information.fully_disabled`, `status_information.command_seconds`, `quick_panel_page_size` | Persistent status labels, suppression, temporary reveal duration (eight seconds by default), and picker paging. |
| `operation.log_level`, `operation.log_file` | Console verbosity and optional additional file output. The shipped level and fallback are both `error`. |

## Multiple responses and keybindings

| ID | Implemented behavior |
|---|---|
| FR-008 | **GAI: Enable Multi Generation** and **GAI: Disable Multi Generation** control sampling for future Generate, Edit, Instruct, and Combined Edit requests in the current buffer. Ask keeps its ordinary conversation behavior. After all requested samples succeed, the first alternative is applied. |
| FR-028 | **GAI: Set Multi Generation count ...** chooses 2–16 responses or resets to the configured sample count. The preference and count override are shared by clones and persist in the disposable cache. A count change applies to future requests and leaves enablement and existing alternatives intact. |
| FR-029 | Sampling `auto` tries one request with multiple choices, fills missing choices using separate requests, and falls back after a recognized rejection of the `n` parameter. Unrelated errors propagate. `single` requires enough choices in one response and `multiple` uses separate requests. With HTTP or MCP tools selected, every sample runs a separate conversation. Parallelism is configurable from 1–16 for each generation. |
| FR-030 | **GAI: Choose Generation ...**, **GAI: Next Generation**, and **GAI: Previous Generation** replace the generated span nearest the caret. Alternatives follow edits elsewhere, preserve surrounding/source text, and refuse to overwrite a span the user edited. Up to 20 sets are kept per buffer in memory until it closes or GAI reloads. |
| FR-006 | Ship an inactive keymap example. **GAI: Edit Keybindings ...** opens or creates a personal example. **GAI: Enable keybindings ...** installs that example or the shipped fallback, and **GAI: Disable keybindings** removes the dedicated active keymap. Confirm and back up a differing keymap before replacing or removing it. Keep the active file intact on cancellation and preserve independent User bindings. Manual installation is also supported. |
| FR-031 | Expose settings and keybinding actions under Preferences → Package Settings → GAI. Use Ctrl+Shift+Y on Linux and Windows or Command+Shift+Y on macOS as the shipped shortcut prefix. The active keymap controls shortcut activation. |

**Source and checks.** `gai/multi_sampling.py`, `gai/multi_generation.py`,
`gai/shortcuts.py`, `Main.sublime-menu`, and `GAI.sublime-keymap.example`.
See `tests/test_multi_generation.py` and `tests/test_shortcuts.py`.

## HTTP and MCP tools

| ID | Implemented behavior |
|---|---|
| FR-005 | Use configured HTTP and MCP tools in compatible model requests. Combine and deduplicate global and resolved `tool_use` patterns and `mcp_use` server names. Filters use case-sensitive globs over HTTP keys and MCP `server::tool` identifiers. An empty preset list does not remove a global selection. Requests with tools use the same task cancellation controls as other requests. |
| FR-032 | Validate handwritten HTTP function definitions and advertise the function schema without its endpoint. Dispatch advertised functions using JSON object arguments in an HTTP(S) POST to the configured endpoint, preserving query strings and using the response body as tool output. Invalid arguments and non-success responses are handled as tool errors. HTTP tools do not inherit model credentials. |
| FR-033 | Define MCP servers at the top level and discover selected servers concurrently using an external Python bridge. Support stdio command/args/environment configuration and Streamable HTTP URLs with server headers. Use qualified names in settings and deterministic model-facing aliases. A failed discovery omits that server and leaves working servers available. |
| FR-034 | Execute only tools advertised for the interaction, in the order requested by the model. Send tool results back using their call IDs. MCP results can include serialized structured content, text/image blocks, and error flags. Run another model/tool round when requested, up to the configured cap (default 10), then obtain a final response without advertising tools. |

**Source and checks.** `help/TOOLS.md`, `gai/validate_config.py`,
`gai/async_worker.py`, `gai/mcp.py`, `gai/mcp_tools.py`, and
`gai/_mcp_impl/`. See `tests/test_tool_dispatch.py`,
`tests/test_mcp_tools.py`, `tests/test_mcp_use.py`,
`tests/test_mcp_bridge.py`, and `tests/test_mcp_session.py`.

## Diagnostics, installation, and release delivery

| ID | Implemented behavior |
|---|---|
| FR-035 | Log to the Sublime console and optionally a configured file. By default, emit errors and critical messages. Apply explicit User log levels to both outputs. Log readable model reasoning at INFO, and tool start, finish, transport, elapsed time, and outcome according to the configured level. DEBUG can include tool arguments, output, and tracebacks. Diagnostic text stays out of the generated answer. |
| FR-036 | Support Package Control and direct installation of the GAI archive. The package declares its Python host and Sublime dependencies. On normal startup, show packaged release notes in a read-only tab once per installed version. Reload runtime helpers on upgrades and clean up pending work on unload. |
| FR-037 | Build the standard package with its end-user README, installation guide, settings template, keymap example, and release notes. Build push/workflow artifacts as configured. A matching version-tag build uses the available matching scope note and full Git changelog, and attaches the archive to the GitHub Release after checks. |
| FR-038 | Select the Pages version independently of the development `VERSION`. The workflow can preview the uploaded tagged archive and publish it on an explicit run. Export the user guide and settings template, and generate schema 4 `repository.json` for custom installation and schema 3 `packages.json` for catalog integration using the selected archive. On publication, the workflow copies the selected release note to the issue tracker when a note is available and its destination is missing. |
| FR-042 | Update or reinstall the isolated Ubuntu development editor into the same portable profile. Protect `sublime_text/Data/` during editor extraction, preserve existing User settings and pins, and back up changed installed archives. A separate fresh profile starts without the previous profile's settings, pins, or release-note acknowledgment. |

**Source and checks.** `gai/log.py`, `gai/release_notes.py`, `plugin.py`,
`package/`, `scripts/build_release.py`, `scripts/generate_release_notes.py`,
`scripts/build_website.py`, `bench/tools/setup_sublime.py`, and the release and
publishing workflows in `.github/workflows/`. See `tests/test_release_notes.py`
and `release-tests/`, including `test_sublime_bench.py`.
