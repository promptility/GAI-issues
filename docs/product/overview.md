# Product overview

GAI is a Sublime Text package that sends editor context to a user-configured
OpenAI-compatible Chat Completions endpoint. It can insert an answer, replace
selected text, or display a conversation in an Ask panel. Users can keep
working while requests run, cancel individual tasks, and sample alternatives
before choosing which response to keep.

Model presets can be pinned to a buffer or window. Supported provider
catalogs can populate the model picker. Profiles control model settings,
output formatting, and optional HTTP or MCP tools. Local shortcuts are opt-in,
and the settings editor stays available if configuration becomes invalid.

The v1.2.1 baseline targets Sublime Text build 4213 or newer with the Python
3.14 plugin host. See the [scope](../../SCOPE.md) for implementation
boundaries and the [public documentation](https://promptility.github.io/GAI-pages-pub/)
for installation and provider setup.
