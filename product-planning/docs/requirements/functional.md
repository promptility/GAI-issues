# Functional requirements

These requirements describe the v1.2.1 implementation baseline.

| ID | Requirement |
|---|---|
| FR-001 | Edit applies an instruction per selected region and replaces each result by default. With only empty carets, Edit applies once to the whole buffer. |
| FR-002 | Generate and Instruct can insert independent responses, and Combined Edit sends selected text together and appends one result. |
| FR-003 | Ask displays a Markdown conversation, accepts follow-ups, and leaves the source buffer intact. Collapsing the panel preserves the conversation. |
| FR-004 | A buffer model choice takes precedence over a window choice. Clearing the choice restores the documented fallback and applies the complete effective preset. |
| FR-005 | Configured HTTP and MCP tools can be enabled for compatible requests. Users can cancel in-flight requests. |
| FR-006 | Shortcuts start disabled. Users can edit the example and enable or disable the managed keymap, with confirmation and backup before changing an active keymap that differs from the example. |
| FR-007 | Invalid settings trigger a diagnostic in the Sublime console and restrict GAI commands to Settings. Saving valid settings restores the normal workflow. |
| FR-008 | Multi Generation can sample alternatives for Generate, Edit, Instruct, and Combined Edit. Users can choose or cycle through results. Ask uses its regular conversation workflow. |
