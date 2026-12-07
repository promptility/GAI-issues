# Contributing to GAI product planning

Search [existing issues](https://github.com/promptility/GAI-issues/issues) first.
Choose **Bug report** for unexpected behavior, **Feature request** for a new
capability, **Enhancement** for a change to an existing workflow, and **Epic**
for related work that needs multiple issues. Use the
[issue chooser](https://github.com/promptility/GAI-issues/issues/new/choose).

For a bug, include the GAI version, Sublime build, operating system, steps to
reproduce, and expected and actual behavior. Redact credentials, signed URLs,
and private buffer content from examples and console output.

For a proposal, describe who is affected, the desired outcome, acceptance
criteria, and known trade-offs. Fork this repository, make your changes in a
branch of your fork, and submit a PR against the default branch. Link the
related issue and include the evidence a reviewer needs. Add a numbered feature
or decision record when the proposal warrants one. For changes that need plugin
code, link a separate source PR with the implementation and its tests.

Mark proposed work as implemented once the implementation is verified. Record
the released version and link the source or public artifact when available.

The forms in `.github/ISSUE_TEMPLATE/` at the repository root are the copies
GitHub reads. When editing them, update the matching files under
`product-planning/.github/ISSUE_TEMPLATE/` in the same PR.
