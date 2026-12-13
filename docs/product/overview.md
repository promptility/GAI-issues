# Product overview

GAI (General AI) is a Sublime Text plugin for drafting, revising, and
understanding text or code. It sends the selected text or documented buffer
context to a user-configured OpenAI-compatible Chat Completions endpoint.
Users decide which command to run, where the result goes, and which model
and optional tools can participate.

This overview describes the [development snapshot](../../SCOPE.md) at source
commit `7404a7e`, based on `v1.2.2`. Start with the
[use cases](use-cases.md) for workflows or the [objectives](objectives.md) for
what those workflows should achieve.

## How work flows through GAI

1. **Connect a provider.** OpenRouter is the active starter profile. Add a key
   in User settings or enable an alternate from the template. The setup tab
   guides users whose default OpenRouter profile still needs a key.
2. **Choose context and destination.** Generate drafts from a selection or
   buffer context. Edit replaces text by default. Instruct appends or inserts
   at a caret. Combined Edit sends several selections together and appends one
   response. Ask sends selection or buffer context and puts the answer in a
   conversation panel. Each command handles empty carets according to its
   documented behavior. In Edit, Combined Edit, Instruct, and Ask, recall a
   local recent prompt or a shared pin and edit it before submitting.
3. **Resolve a profile.** GAI combines base, command, and alternate settings.
   An explicit buffer choice takes precedence over a window choice. Without
   either, the configured default or picker decides. Supported provider
   discovery can supply models for a window's selected connection. A profile
   sets prompt, output, and tool options alongside the connection and model.
4. **Run the request.** GAI sends the resolved prompt over HTTPS. Configured
   HTTP and MCP tools can participate automatically in a bounded set of rounds.
   Other work in Sublime can continue. Users can cancel individual tasks and
   see progress, errors, and timeouts. Multi Generation can sample several
   writing responses for a buffer.
5. **Review the result.** Writing commands apply results to tracked regions,
   where users can choose a different sampled response if the generated span
   is intact. Ask keeps a Markdown transcript in its own panel. Follow-ups
   combine prior messages with fresh context, and collapsing the panel
   preserves the conversation. Profiles can request JSON and render its
   fields as text. Logs show errors and critical messages by default. Users
   can choose a more verbose level to see tool activity and readable reasoning.

## Where state lives

| State | Lifetime and scope |
|---|---|
| Provider profiles, credentials, thinking, and status visibility | User settings. Shipped defaults are shown alongside them. The starter template applies to a new file, and in-place updates and reinstalls preserve the existing profile. Settings recovery leaves the editor available to fix a bad configuration. |
| Keybindings | Inactive packaged or personal example until installed. Enable/disable manages a dedicated keymap. User-managed bindings are separate. |
| Model selections and Multi Generation preferences | Disposable Sublime cache with buffer/file or restored session identities. Cloned views share buffer preferences. Unsetting a choice or clearing the cache restores fallback behavior. |
| Provider discovery | Enablement and connection belong to the window. Cached catalogs contain model IDs and display metadata. Inference profiles are composed using local configuration. |
| Prompt history | Edit and Combined Edit share one list per window. Instruct has its own window list. Ask keeps one list per source buffer. |
| Pinned prompts | Full text in `Packages/User/GAI-pinned-prompts.json`. Pins are available in every supported prompt palette across editor sessions in the same profile. |
| Active work and output alternatives | Requests, Ask conversation state, and sampled alternatives live in the running editor. Closing the appropriate context or reloading ends that runtime state. Inserted or saved buffer text follows Sublime's usual lifecycle. |
| Release notices | The last displayed package version is stored separately so a normal load shows the packaged notes once per installed version. |

## Feature catalog

| Feature | What the current implementation supports |
|---|---|
| [F001 Writing and prompt input](../features/F001-editor-workflows.md) | Four writing commands, multiple regions, caret and whole-buffer workflows, recent and pinned prompts, and palette navigation. |
| [F002 Provider profiles and model selection](../features/F002-model-and-tool-selection.md) | OpenRouter starter profile, optional provider profiles, model selection scopes, discovery, and per-model thinking. |
| [F003 Ask conversations](../features/F003-ask-conversations.md) | Read-only Markdown answers, fresh follow-up context, model switching, and panel lifecycle. |
| [F004 Concurrent requests and cancellation](../features/F004-request-controls.md) | Independent work, tracked output regions, cancellation picker, deadlines, and cleanup. |
| [F005 Multiple responses](../features/F005-multiple-responses.md) | Buffer-level sampling, provider fallback, and replacing an intact generated span with another answer. |
| [F006 HTTP and MCP tool execution](../features/F006-tool-execution.md) | Configured tools, selected server discovery, bounded execution, and results linked to model calls. |
| [F007 Settings setup and recovery, keybindings, and status](../features/F007-settings-and-editor-integration.md) | First-run key guidance, recoverable configuration, opt-in shortcuts, and model/provider/sampling status. |
| [F008 Output formatting and diagnostics](../features/F008-output-formatting-and-diagnostics.md) | JSON and templates, safe handling of incomplete answers, and console/file diagnostics. |
| [F009 Installation, upgrades, and release delivery](../features/F009-installation-and-release-delivery.md) | Package Control and direct archive installation, portable profile preservation, release notes, website, and distribution manifests. |

## Compatibility and boundaries

GAI targets Sublime Text build 4213+ with the Python 3.14 plugin host. MCP
also needs a separate Python environment. Windows compatibility measures
are implemented. Native Windows behavior remains untested.

Inference uses a text-based Chat Completions interaction. Provider/model
compatibility, model access, and tool support vary. GAI does not index the
workspace or stream answers into the editor. Context and tool output can be
sent to configured services, and diagnostic logs can contain sensitive data.
See the [scope](../../SCOPE.md), [functional requirements](../requirements/functional.md),
and [non-functional requirements](../requirements/non-functional.md) for the
full behavior and verification boundaries.

The [public site](https://promptility.github.io/GAI-pages-pub/) provides
downloads and user documentation.
