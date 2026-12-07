# GAI product planning and issue tracker

This repository tracks the direction of **GAI (General AI)**, a Sublime Text
plugin for working with text and code through OpenAI-compatible providers. It
holds the product scope, requirements, roadmap, decisions, and release notes.
GitHub Issues is where users report problems and propose improvements. The
planning documents use the **v1.2.1** source tag as their implementation baseline.

- [Report a bug or propose an idea](https://github.com/promptility/GAI-issues/issues/new/choose)
- [GAI downloads, installation, and configuration](https://promptility.github.io/GAI-pages-pub/)

## Planning documents

| Document | What it covers |
|---|---|
| [Vision](VISION.md) and [scope](SCOPE.md) | Product direction and boundaries |
| [Roadmap](ROADMAP.md) | Implemented capabilities and candidate work |
| [Product overview](docs/product/overview.md), [objectives](docs/product/objectives.md), [personas](docs/product/personas.md), [use cases](docs/product/use-cases.md), and [glossary](docs/product/glossary.md) | Users, workflows, and terms |
| [Functional requirements](docs/requirements/functional.md) and [non-functional requirements](docs/requirements/non-functional.md) | Expected behavior and quality criteria |
| [F001 Editor workflows](docs/features/F001-editor-workflows.md) and [F002 Model and tool selection](docs/features/F002-model-and-tool-selection.md) | Implemented capabilities and acceptance criteria |
| [D001 Optional keybindings](docs/decisions/D001-optional-keybindings.md) and [D002 Public release selection](docs/decisions/D002-public-release-selection.md) | Existing product decisions |
| [Changelog](CHANGELOG.md) | Product release history and evidence |

## Propose a product change

1. Search existing issues and read the [scope](SCOPE.md) and
   [roadmap](ROADMAP.md). Open the appropriate issue if the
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

See [Contributing](CONTRIBUTING.md) for what to include and
how to update the plan when work ships.
