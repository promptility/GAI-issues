# D002 — Select the public release independently of the build version

**Status** · Implemented in the v1.2.1 baseline.

The build takes its version from `VERSION`. Pages uses
`website/release.json` to select a public release. The maintainer uploads the
tagged archive before running the website publication workflow.

The website build verifies the archive and derives the checksum used by the
custom repository manifest. It also generates the catalog manifest. A signed
download link must be refreshed before expiry. The catalog can use an unsigned
mirror if it serves the same archive.

Public artifacts are linked from the [GAI homepage](https://promptility.github.io/GAI-pages-pub/).
