# GAI product planning and issue tracker

This repository tracks the direction of **GAI (General AI)**, a Sublime Text
plugin for working with text and code through OpenAI-compatible providers. It
holds the product scope, requirements, roadmap, decisions, and release notes.
GitHub Issues is where users report problems and propose improvements.

- [Product planning](product-planning/README.md)
- [Product roadmap](product-planning/ROADMAP.md)
- [Report a bug or propose an idea](https://github.com/promptility/GAI-issues/issues/new/choose)
- [GAI downloads, installation, and configuration](https://promptility.github.io/GAI-pages-pub/)

## Propose a product change

1. Search existing issues and read the [scope](product-planning/SCOPE.md) and
   [roadmap](product-planning/ROADMAP.md). Open the appropriate issue if the
   request needs discussion. Describe the problem and the outcome you want.
2. Fork this repository, clone your fork, and create a branch for the proposal.
3. Implement the planning change in your branch. Update the relevant
   requirement, feature, decision, or roadmap entry and include acceptance
   criteria. Keep the proposal's status distinct from work already shipped.
4. Push the branch to your fork and open a pull request against this
   repository's default branch. Link the issue and explain the user impact,
   trade-offs, and how reviewers can verify the proposal. Revise the branch in
   response to review.
5. If the proposal involves plugin code, implement and test it in the GAI
   source repository when you have access. Open a separate implementation PR
   there and link it back to the planning PR and issue.

See [Contributing](product-planning/CONTRIBUTING.md) for what to include and
how to update the plan when work ships.
