# F007 — Settings recovery, keybindings, and status

**Status** · Implemented in v1.2.1.

GAI opens the shipped settings next to the editable user file. Its optional
keymap can be tailored and activated separately. Buffer status labels show
the effective default model, provider, and sample count when enabled. Ask
also shows its active model.

## Acceptance criteria

- **GAI: Settings** and **Preferences: GAI Settings** open the same settings
  editor in normal operation. A file that cannot be read, parsed, or validated
  triggers recovery at startup or after a save. The console explains the
  problem and the plugin uses safe recovery defaults, cancels pending
  requests, and exposes only **GAI: Settings** in the GAI palette.
- A valid save, including an empty settings object if the user needs the
  shipped defaults, restores command availability and logs recovery. A live
  request still needs a usable provider and credential.
- **GAI: Edit Keybindings ...** opens or creates an inactive personal example.
  **GAI: Enable keybindings ...** installs that example or the shipped one.
  **GAI: Disable keybindings** removes the dedicated active file. An active
  file that differs from the selected example prompts for confirmation and
  gets a backup before replacement or removal. Cancelling preserves it, and
  manually managed User bindings are left alone.
- Settings and keybinding actions are available through Preferences → Package
  Settings → GAI. Shortcuts start disabled on first installation. The shipped
  example uses Ctrl+Shift+Y on Windows/Linux and Command+Shift+Y on macOS.
- **GAI: Toggle status information** saves display visibility. With persistent
  display off, a GAI command temporarily reveals labels. `fully_disabled`
  suppresses those reveals. Progress and error messages remain available.

[Settings and status requirements](../requirements/functional.md#configuration-models-and-output)
· FR-007, FR-027. [Keybinding requirements](../requirements/functional.md#multiple-responses-and-keybindings)
· FR-006, FR-031. [Quality requirements](../requirements/non-functional.md)
· NFR-009, NFR-018, NFR-022.

**Implementation evidence.** GAI source `plugin.py`,
`gai/validate_config.py`, `gai/shortcuts.py`, `gai/status_information.py`,
`Main.sublime-menu`, and `GAI.sublime-keymap.example`. See the source tests
for plugin loading, settings validation, shortcuts, and status.
