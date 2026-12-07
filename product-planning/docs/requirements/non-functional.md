# Non-functional requirements

| ID | Requirement | Verification |
|---|---|---|
| NFR-001 | Keep Sublime responsive during network requests and allow independent work to continue. | Exercise overlapping requests and cancellation in the editor. |
| NFR-002 | Track input regions through intervening edits and prevent cancelled responses from modifying the buffer. | Exercise concurrent edits and cancellation in the source test suite and in Sublime. |
| NFR-003 | Keep provider credentials out of release artifacts and out of issue reports. | Inspect packaged contents and redact logs before sharing. |
| NFR-004 | Target build 4213+ with the Python 3.14 Sublime host. Keep automated application coverage at or above 95% independently on Python 3.12 and 3.14. | Check release selectors and the source CI quality gate. |
| NFR-005 | Verify release archives and publish the expected checksum and version with the custom repository manifest. | Compare the metadata and SHA-256 to the downloaded archive. |
| NFR-006 | Send command context and tool results only as required for the configured interaction. | Review data flow for the provider and enabled tools. GAI uses the selected text or documented buffer context and does not scan project files automatically. |

Windows compatibility measures are implemented. Native Windows validation is
still open in the [roadmap](../../ROADMAP.md).
