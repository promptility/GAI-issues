# Product objectives

| Objective | How to check it |
|---|---|
| Complete a task without leaving Sublime | Generate text, edit a selection, or ask a question from the command palette. |
| Give users control over their context and output | Verify that each command reads its documented selection or buffer context and writes only to its expected destination. |
| Keep the editor usable while a request runs | Start overlapping requests and cancel one. Verify that other work continues and the cancelled result does not apply. |
| Make configuration recoverable | Load malformed settings, open **GAI: Settings**, correct the file, and verify that normal commands return. |
| Support configurable providers | Select a configured model preset and verify that its endpoint, model, and enabled tools are used. |
