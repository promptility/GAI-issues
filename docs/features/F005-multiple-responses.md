# F005 — Multiple responses

**Status** · Implemented in v1.2.1.

Multi Generation samples alternatives for Generate, Edit, Instruct, and
Combined Edit. Use **GAI: Enable Multi Generation** for a buffer and
**GAI: Set Multi Generation count ...** to choose 2–16 samples or restore
the configured number. **GAI: Disable Multi Generation** stops sampling. Cloned
views share both preferences, which can survive restarts through Sublime's
disposable cache.

## Acceptance criteria

- A successful batch applies the first result after all required samples
  succeed. Failed or empty samples leave the target intact. Ask continues to
  use its ordinary conversation workflow.
- In auto mode, use a provider's multiple choices if available. Keep valid
  choices from a short response and request the missing ones. A recognized
  unsupported-`n` error can trigger separate calls. Unrelated provider errors
  do not trigger this fallback.
- Single mode requires all choices in one response. Multiple mode uses
  independent requests. With tools selected, each alternative uses a separate
  conversation in every mode. Configured parallelism bounds separate sample
  requests within the generation.
- **GAI: Choose Generation ...**, **GAI: Next Generation**, and
  **GAI: Previous Generation** apply to the generated span nearest the caret.
  They preserve surrounding text and refuse to overwrite a span manually
  edited since generation.
- Disable changes future requests and leaves existing alternatives available.
  Keep up to 20 tracked sets per buffer in memory until that buffer closes or
  GAI reloads. The generated alternatives themselves do not persist.

[Sampling requirements](../requirements/functional.md#multiple-responses-and-keybindings)
· FR-008, FR-028, FR-029, FR-030. [Reliability and data requirements](../requirements/non-functional.md)
· NFR-012, NFR-015, NFR-018.

**Implementation evidence.** GAI source `gai/multi_sampling.py` and
`gai/multi_generation.py`. See `tests/test_multi_generation.py`.
