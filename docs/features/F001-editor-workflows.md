# F001 — Writing and prompt input

**Status** · Writing workflows released. Shared prompt pins are implemented in
the [development snapshot](../../SCOPE.md).

GAI offers four writing commands that differ in what they send and where they
place an answer. Use [Ask](F003-ask-conversations.md) to discuss the text in a
separate panel.

| Command | Context | Result |
|---|---|---|
| **GAI: Generate text** | Each non-empty selection, or one whole-buffer snapshot when all selections are empty. Mixed selections and carets are rejected. | Appends below each selection by default, replaces it if configured, or inserts at each caret when all are empty. |
| **GAI: Edit ...** | Each non-empty selection plus one shared instruction. With only carets, the whole buffer is one target. Mixed selections and carets are rejected. | Replaces each target by default, or preserves the source with `keep_prompt_text`. Whole-buffer replacement is one undoable edit. |
| **GAI: Instruct ...** | Each selection or caret with the instruction. With only carets, the whole buffer supplies context. In a mixed batch, empty carets do not get whole-buffer context. | Appends below a selection with a blank-line separator or inserts directly at a caret. |
| **GAI: Combined Edit ...** | Non-empty selections joined in buffer order with blank lines. A final empty caret can serve as the output point. Earlier empty regions are rejected. | Appends one answer after the last region and preserves the selected and intervening text. |

## Acceptance criteria

- A writing batch resolves one profile and takes its input snapshots before any
  output is applied. Verify the documented result when independent responses
  finish in a different order. See [request controls](F004-request-controls.md)
  and [response alternatives](F005-multiple-responses.md).
- Edit and Combined Edit share a window's recent instructions. Instruct has a
  separate list. Each holds at most nine unique submitted prompts. Arrow keys
  and Tab navigate, moving up past the first prompt restores the draft, and
  Enter submits the edited text. A long prompt has a three-line preview and
  submits in full.
- **GAI: Pin Recent Prompt ...** lists submitted prompts from the current
  window's writing histories and the active buffer's Ask history. Pins appear
  before local recent entries in Edit, Combined Edit, Instruct, and Ask and
  persist across windows, buffers, and restarts in the same profile. Generate
  has no prompt-input palette. Only one entry appears when a pin is also recent.
- Recalling a pin fills the input with the full text for editing. **GAI: Unpin
  Prompt ...** removes it from the shared list and leaves any ordinary recent
  entries intact. Pin management operates on local history.
- Palette selections can be accepted or cancelled. The optional keymap adds
  Page Up/Down navigation with a configurable page size of 1–100 (default 10).
- Write, Complete, and Whiten remain registered for command calls and have
  their own settings sections. The shipped palette displays the four writing
  commands in the table.

[Editor command requirements](../requirements/functional.md#editor-commands-and-prompt-input)
· FR-001, FR-002, FR-009, FR-010, FR-011, FR-012, FR-013, FR-014, FR-039.
[Data handling](../requirements/non-functional.md#data-handling-and-diagnostics)
· NFR-025.

**Implementation evidence.** GAI source `gai/core.py`, `gai/generators.py`,
`gai/instruction.py`, and `gai/quick_panel.py`. See the source tests for buffer
context, multiple selections, Instruct, history, and preview. See
`tests/test_pinned_prompts.py` for shared recall, fresh-process persistence,
and file errors.
