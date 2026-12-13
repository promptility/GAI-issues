# Use cases

These scenarios describe the [development snapshot](../../SCOPE.md). Model-dependent scenarios assume a
configured Chat Completions endpoint that supports the options being exercised.
Installation and provider setup are covered by the
[public guides](https://promptility.github.io/GAI-pages-pub/).

## Writing and prompt input

| Scenario | Workflow | Expected result |
|---|---|---|
| UC-01 Draft from context | Select one or more passages and run **GAI: Generate text**. Repeat with empty carets. | Each selected passage gets an independent answer below it by default. With only empty carets, answers use the whole buffer as context and insert at their carets. |
| UC-02 Give an explicit instruction | Run **GAI: Instruct ...** with a selection and a separate empty caret. Then try only empty carets. | In a mixed batch, the selection is preserved and the other answer goes directly at the caret. With only carets, each request uses the same whole-buffer context. |
| UC-03 Revise in place | Run **GAI: Edit ...** on several regions. Clear all selections and run it again with only carets. | Each selected region is replaced by default. The caret-only request edits the entire buffer once, with one undoable replacement. |
| UC-04 Combine related passages | Select several passages, add an empty caret after them, and run **GAI: Combined Edit ...**. | The passages are sent together in buffer order. One answer appears at the final caret and the sources remain intact. |
| UC-05 Recall a long prompt | Reopen Edit, Combined Edit, Instruct, or Ask. Navigate recent prompts with arrows or Tab, edit the recalled text, and submit with Enter. | The appropriate window or buffer history appears. Long text has a wrapped preview and is submitted in full. Recalling alone sends nothing. |
| UC-21 Keep a reusable prompt | Run **GAI: Pin Recent Prompt ...** and select a submitted prompt. Restart Sublime, open a different window or buffer, and recall it through Edit, Combined Edit, Instruct, or Ask. Use **GAI: Unpin Prompt ...** to remove it. | The pin appears before recent prompts and fills editable input. Unpinning removes it from the shared list. Its ordinary recent entry remains wherever it is still in history. |

See [F001 Writing and prompt input](../features/F001-editor-workflows.md).

## Ask and concurrent work

| Scenario | Workflow | Expected result |
|---|---|---|
| UC-06 Discuss a buffer | Run **GAI: Ask ...** with highlights, or use the whole buffer with no highlight. Switch to another buffer and follow up using the panel input. | A read-only Markdown transcript shows the answer. The follow-up uses fresh context and prior conversation. Both source buffers stay intact. |
| UC-07 Manage an Ask session | Collapse Ask, let an answer finish, and restore it with **GAI: Show Ask**. Change its model between answers, then close it explicitly. | Completion does not reopen the panel while hidden. The model change keeps the transcript. Closing discards it and cancels any pending answer, while recent questions remain available. |
| UC-08 Keep working during a request | Start writing requests in several selections or buffers. Edit text above one of the still-pending regions. | Independent requests can finish in either order. Results follow their tracked regions as surrounding text moves. |
| UC-09 Cancel one request | Run **GAI: Cancel task ...** while several tasks are pending in the current window. Wait for one to become ready, then cancel it. | The selected output does not apply even if it arrived while the picker was open. Other held results can apply. Dismissing the picker without choosing would let all listed work continue. |

See [F003 Ask conversations](../features/F003-ask-conversations.md) and
[F004 Concurrent requests and cancellation](../features/F004-request-controls.md).

## Models, alternatives, and tools

| Scenario | Workflow | Expected result |
|---|---|---|
| UC-10 Route requests by buffer or window | Use **GAI: Select model ...** for the window, then pin another model for one buffer. Test a clone and use **GAI: Unset model ...**. | That buffer and its clones use its selection. Other buffers use the window choice. Unsetting restores the applicable window, default, or picker behavior. |
| UC-11 Discover and refresh models | Run **GAI: Enable provider models ...** in one window, then **GAI: Refresh provider models**. Disable discovery when finished. | The picker shows that connection's discovered and applicable manual models. Failed refreshes can use cached results. Disabling restores normal choices in that window. |
| UC-12 Adjust thinking and formatted output | Use **GAI: Set Thinking** for a configured model. Use a profile with a JSON response format and render the returned object as text. | The saved choice affects subsequent requests for the model. **Default** restores profile behavior. The formatted answer uses final content, with raw output available when JSON or rendering fails. |
| UC-13 Compare candidate answers | Run **GAI: Enable Multi Generation**, set the sample count, and run a writing command. Choose or cycle alternatives near the generated span. Edit that span and try again. | The first sample appears after the batch succeeds. Alternatives swap only the intact generated span. Later attempts leave the user's edit in place. |
| UC-14 Use HTTP and MCP together | Configure and select an HTTP function and a tool from an MCP stdio or Streamable HTTP server. Run an interaction that requests them. | Only selected, advertised tools dispatch. Results are passed back to the model in call order. A failed discovery does not remove a working route. Use the console to follow tool timing and status. |

See [F002 Provider profiles and model selection](../features/F002-model-and-tool-selection.md),
[F005 Multiple responses](../features/F005-multiple-responses.md),
[F006 HTTP and MCP tool execution](../features/F006-tool-execution.md), and
[F008 Output formatting and diagnostics](../features/F008-output-formatting-and-diagnostics.md).

## Settings and diagnostics

| Scenario | Workflow | Expected result |
|---|---|---|
| UC-15 Recover malformed settings | Start or save with an invalid GAI user settings file, inspect the console, and open **GAI: Settings**. Repair the file or save an empty object to restore defaults. | The plugin reports recovery mode, stops pending work, and offers the settings entry. Valid settings restore normal commands. |
| UC-16 Customize the keymap | Edit the personal keymap example and enable it. Change the example and run Enable or Disable against an active file that differs. | The example is inactive until installed. A differing active keymap requires confirmation and a backup. Cancelling leaves it intact. |
| UC-17 Control status and inspect failures | Toggle status information and run a command. Repeat with full suppression. Exercise an incomplete response, then set `operation.log_level` to `warning` to inspect a tool failure. | Informational labels can appear temporarily after a command, except with full suppression. Progress and errors remain visible. Incomplete answers preserve the target. Default logs show errors and critical messages, and the `warning` level adds tool failure events. |

See [F007 Settings setup and recovery, keybindings, and status](../features/F007-settings-and-editor-integration.md)
and [F008 Output formatting and diagnostics](../features/F008-output-formatting-and-diagnostics.md).

## Installation, upgrade, and publication

| Scenario | Workflow | Expected result |
|---|---|---|
| UC-18 Start with a fresh installation | Install the archive and satisfy its libraries. Follow **GAI API Key Setup** to add an OpenRouter key in **GAI: Settings**, or enable and configure an alternate from the new User settings template. | Release notes and setup guidance appear. Saving a key for an enabled provider dismisses the setup tab. If a request later uses a starter provider with a missing key, the normal request status or Ask transcript explains what to fix. |
| UC-19 Upgrade the installed package | Upgrade through Package Control or replace an earlier archive using the documented package disable/enable flow. Load the new version and check its settings and notes. | Runtime helpers reload, old tasks and conversations are cleaned up, and user configuration persists. The new version shows its notes once. |
| UC-22 Reinstall the portable editor | In a closed Ubuntu development editor, run the installer against its existing portable directory. Compare the User files and pins with a backup. | The profile retains the same User file contents and permissions. Changed installed archives are backed up. A separate, empty profile starts with its own settings and release-note state. |
| UC-20 Publish a selected release | Build the matching version tag, upload the release archive, select it in `website/release.json`, inspect a Pages preview, and explicitly publish. | The site and both manifests advertise the selected release. The custom repository checksum matches the archive, and an optional catalog mirror must serve identical bytes. The development version can be newer. |

See [F009 Installation, upgrades, and release delivery](../features/F009-installation-and-release-delivery.md).
