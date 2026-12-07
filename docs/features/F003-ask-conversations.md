# F003 — Ask conversations

**Status** · Implemented in v1.2.1.

**GAI: Ask ...** opens a window-scoped conversation using selected text joined
in buffer order, or the entire buffer when there is no selected text. The
read-only Markdown transcript and follow-up input keep conversation output out
of the source buffer. Folded Markdown source is available for copying. If the
renderer is missing, the source answer remains readable.

## Acceptance criteria

- Initial questions and follow-ups use the active source buffer. Continue a
  conversation after switching files and verify the next request includes
  current context and the preceding questions and answers.
- The Ask palette recalls up to nine unique questions from the current
  buffer. Recalling a question does not submit it. The recent list remains
  after an explicit conversation close.
- **GAI: Change Ask Model ...** offers the base Question profile and applicable
  alternatives between answers. A newly selected profile applies to subsequent
  calls with the conversation intact. Cancelling keeps the current profile.
  A scoped model selection can also apply to a later follow-up.
- One answer may be pending per conversation. Different windows may ask
  concurrently. While waiting, the elapsed time and deadline appear in status,
  with the conversation model shown according to status visibility.
- **GAI: Collapse Ask**, `/collapse`, or switching to another panel leaves
  the conversation intact. Answers that finish in the background do not open
  the hidden panel. **GAI: Show Ask** restores it.
- **GAI: Close Ask**, `/close`, or Escape while Ask is displayed ends the
  conversation and cancels pending work. Escape in another panel does not
  close Ask. Window close or plugin unload also ends the conversation.

[Ask and task requirements](../requirements/functional.md#ask-conversations-and-task-controls)
· FR-003, FR-011, FR-014, FR-015, FR-016, FR-017, FR-019.
[Quality requirements](../requirements/non-functional.md)
· NFR-006, NFR-010, NFR-015.

**Implementation evidence.** GAI source `gai/questions.py` and
`gai/markdown_view.py`. See `tests/test_questions.py` and
`tests/test_markdown_view.py` in the plugin repository.
