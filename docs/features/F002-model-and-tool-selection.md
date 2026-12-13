# F002 — Provider profiles and model selection

**Status** · Model selection released. The starter profiles are implemented in
the [development snapshot](../../SCOPE.md).

A profile combines an OpenAI-compatible HTTPS connection with a model or
deployment, prompts, response options, and optional [tools](F006-tool-execution.md).
The base `oai` profile, command section, and flat alternate are merged using
`__meta__` priorities. A named default skips the picker, an empty default
selects the base, and omitting the default allows the command to ask when
alternates exist.

## Acceptance criteria

- Fresh settings activate the OpenRouter base profile. The new User file
  offers commented OpenAI, Google Gemini, and Vercel AI Gateway profiles.
  Uncommenting a profile adds it to model selection. Supply its own key
  before sending a request. Users can also name it in `alternates.default`.
- **GAI: Select model ...** chooses a model or preset and then **This buffer**
  or **This window**. A buffer choice wins over a window choice. The selected
  connection and model apply with the normal prompt and tool merge rules.
  Cancelling either picker leaves the existing choice in place.
- **GAI: Unset model ...** removes the selected scope. The next applicable
  scope, configured default, or request-time picker takes over. The older
  `gai_set_buffer_model` remains available for buffer-only custom bindings.
- Shared buffer choices are visible in cloned views. File and restored session
  identities allow choices to survive a restart. Saving an untitled buffer
  associates its choice with the file, and an invalid or missing cache falls
  back to normal choices. Current requests retain their resolved profiles.
- **GAI: Enable provider models ...** limits the window to a configured
  connection's discovered models and applicable manual presets. Discovery
  covers OpenRouter, Vercel AI Gateway, Requesty, Portkey, Azure / Foundry,
  Bedrock Mantle, Vertex AI, and Gemini. **GAI: Refresh provider models**
  refreshes the catalog, and **GAI: Disable provider models** restores the
  window's normal choices. Other windows and stored preferences remain usable.
- Discovery refreshes in the background, retains cached models on failure,
  filters unsuitable entries, and builds inference settings from the local
  profile. Catalog data cannot supply credentials, inference settings, or tool
  grants. Discovery support does not guarantee access to a listed model.
- **GAI: Set Thinking** saves a model-specific choice for future requests,
  including Ask follow-ups. **Default** removes the override and restores
  profile behavior, and **Off** requests disabled thinking where supported.

[Configuration and model requirements](../requirements/functional.md#configuration-models-and-output)
· FR-004, FR-020, FR-021, FR-022, FR-023, FR-024, FR-025, FR-040.
[Data handling](../requirements/non-functional.md#data-handling-and-diagnostics)
· NFR-014, NFR-015.
[Provider compatibility](../requirements/non-functional.md#compatibility-and-release-quality)
· NFR-021.

**Implementation evidence.** GAI source `examples/user.sublime-settings`,
`GAI.sublime-settings`, `tests/test_plugin_loading.py`, `gai/config.py`, `gai/buffer_models.py`,
`gai/model_choice_cache.py`, `gai/provider_catalog.py`, `gai/provider_models.py`,
and `gai/thinking.py` and their corresponding test suites.
