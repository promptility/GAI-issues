# F009 — Installation, upgrades, and release delivery

**Status** · Installation and release delivery released. Portable reinstall
protection is implemented in the [development snapshot](../../SCOPE.md).

GAI targets Sublime Text build 4213+ with the Python 3.14 host. Package Control
and direct archive installation use the same plugin. The Pages publishing
workflow generates user-facing documentation and two Package Control manifests
from a selected archive.

## Acceptance criteria

- Install the archive as **GAI** with its declared Sublime libraries. Direct
  installation keeps the package as a `.sublime-package` archive. Package
  Control creates its installation metadata on install. The external MCP
  environment, when used, has its own dependencies.
- On a normal load of a new version, display the packaged release notes in
  a read-only tab and remember that version once displayed. Reloading a
  package refreshes runtime helpers and cleans up pending work without
  requiring a Sublime restart for the plugin reload itself.
- Upgrade or reinstall the Ubuntu development editor into its existing portable
  directory. Editor extraction leaves `sublime_text/Data/` in place, including
  GAI and Package Control settings, credential values, and pinned prompts.
  Verify file contents and permissions. Back up changed installed archives.
  A separate clean profile starts with its own settings and release-note state.
- A release build checks that the tag matches `VERSION`, generates the full
  changelog from Git history and tags, and attaches the end-user package to
  the GitHub Release after its quality gate. The archive uses packaged
  end-user guides and excludes installation metadata and private settings.
- The manual upload and website selection are separate from the tagged build.
  The Pages workflow can preview a selected archive and publish it on an
  explicit publishing run. Verify the expected version, host requirements,
  archive identity, download link, and checksum in the applicable output.
  The version in `website/release.json` can differ from development
  `VERSION`.
- Generate `repository.json` for custom Package Control installation and
  `packages.json` for catalog integration. Public documentation includes the
  issue tracker and starter User configuration. On an explicit publish run,
  copy an available release note to the issue tracker when that version's file
  is missing. Distribution tool support is separate from default catalog
  acceptance or availability of a particular public version.

[Installation and delivery requirements](../requirements/functional.md#diagnostics-installation-and-release-delivery)
· FR-036, FR-037, FR-038, FR-042.
[Release quality requirements](../requirements/non-functional.md#compatibility-and-release-quality)
· NFR-003, NFR-004, NFR-005, NFR-011, NFR-019, NFR-020, NFR-022, NFR-023, NFR-024, NFR-026.

**Implementation evidence.** GAI source `gai/release_notes.py`,
`scripts/build_release.py`, `scripts/generate_release_notes.py`, and
`scripts/build_website.py`, and `bench/tools/setup_sublime.py`. See
`tests/test_plugin_loading.py`, `tests/test_release_notes.py`, and
`release-tests/test_sublime_bench.py`.
