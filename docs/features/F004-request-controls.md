# F004 — Concurrent requests and cancellation

**Status** · Implemented in v1.2.1.

Writing requests run in the background and complete independently across
selections, buffers, and windows. Each request starts from a captured input
and tracks its output region while the user works. Ask shares the task
controls and allows one pending answer per conversation.

## Acceptance criteria

- Start requests in multiple buffers, including multiple regions in one
  buffer. Continue editing and verify that responses apply to their tracked
  targets, even after preceding text changes or another request finishes first.
- **GAI: Cancel task ...** lists pending tasks for the current window, including
  Ask and tasks in other buffers. While choosing, ready results for listed
  tasks wait. Cancelling discards the selected result even if it arrived while
  the picker was open. Dismissing the picker applies held results and leaves
  pending tasks running.
- Show progress and distinguish completion, failure, timeout, and cancellation.
  Interaction deadlines are separate from socket and MCP timeouts. Timeout
  and cancellation end the affected work without applying an answer. Previously
  inserted results remain in the buffer.
- Closing or unloading the relevant editor context cleans up outstanding
  work as applicable. Cancelling a multi-response task stops queued samples
  and active siblings. Failed or cancelled tool sessions are closed.

[Task requirements](../requirements/functional.md#ask-conversations-and-task-controls)
· FR-010, FR-018, FR-019.
[Reliability requirements](../requirements/non-functional.md#responsiveness-reliability-and-lifecycle)
· NFR-001, NFR-002, NFR-007, NFR-011, NFR-012.

**Implementation evidence.** GAI source `gai/core.py`, `gai/tasks.py`,
`gai/commands.py`, and `gai/async_worker.py`. See
`tests/test_task_cancellation.py`, `tests/test_core.py`, and the transport tests.
