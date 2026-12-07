# Product objectives

| Objective | How to check it |
|---|---|
| Complete a task without leaving Sublime | Generate text, edit a selection, or ask a question from the command palette. |
| Give users control over their context and output | Verify that each command reads its documented selection or buffer context and writes only to its expected destination. |
| Keep the editor usable while a request runs | Start overlapping requests and cancel one. Verify that other work continues and the cancelled result does not apply. |
| Make configuration recoverable | Load malformed settings, open **GAI: Settings**, correct the file, and verify that normal commands return. |
| Support configurable providers | Select a configured model preset and verify its endpoint, model, and enabled tools. Enable a supported catalog in one window and verify that its model choices stay scoped to that window. |
| Preserve control over generated output | Try a whole-buffer edit, multiple independent selections, and a sampled response. Verify that replacements affect the intended region and edited generated text is protected. |
| Make installation and upgrades verifiable | Install the tagged archive through a supported route, verify the version and library requirements, and check that upgrades reload GAI and show the release notes. |
