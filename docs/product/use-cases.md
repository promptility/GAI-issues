# Use cases

1. **Draft from the editor.** Run Generate or Instruct on a selection, or use
   empty carets to insert independent answers using whole-buffer context.
2. **Revise selected passages.** Run Edit with one instruction across selected
   regions. Use Combined Edit when several selections should be sent together
   and answered once.
3. **Discuss a buffer.** Run Ask with a selection or the whole buffer as
   context. Follow up in the panel while keeping the source text intact.
4. **Use different models in different contexts.** Pick a model for one buffer
   or a window and run a command with the chosen preset. Enable provider
   discovery in the window when you want a supported connection's catalog.
5. **Review alternatives.** Enable Multi Generation for a buffer, run a
   writing command, and select or cycle through the answers at the result.
6. **Use a configured tool.** Select a profile with the required HTTP function
   or MCP tool and request a task that uses it. Check the console diagnostics
   for the tool call and result status.
7. **Cancel an overlapping request.** Open **GAI: Cancel task ...** to cancel one
   pending request in the current window while independent requests continue.
8. **Recover after a bad configuration change.** Check the console for the
   recovery message, open **GAI: Settings**, and correct the settings file.
