# F001 — Editor generation, editing, and Ask

**Status** · Implemented in the v1.2.1 baseline.

GAI exposes Generate, Edit, Instruct, Combined Edit, and Ask. Commands use the
user's selection or buffer according to the workflow. Ask keeps the conversation
in a separate panel, where it can be collapsed and restored.

## Acceptance criteria

- Independent Edit selections each receive a replacement. Combined Edit sends
  one prompt using the collected selections and appends one answer.
- Generate and Instruct can run concurrent requests and insert each result at
  its intended region. With only empty carets they use whole-buffer context.
  Edit with empty carets targets the entire buffer once. A cancelled request
  leaves its target unchanged.
- When Multi Generation is active, users can choose or cycle through the
  available responses from supported commands.
- Ask leaves the source untouched. Collapsing retains the conversation.
  Explicitly closing it discards the conversation and cancels a pending answer.
- Recall recent prompts within their window or buffer scope and edit the
  recalled text before submitting.

Related [editor command](../requirements/functional.md#editor-commands-and-prompt-input),
[Ask and task](../requirements/functional.md#ask-conversations-and-task-controls),
and [multiple response requirements](../requirements/functional.md#multiple-responses-and-keybindings).
