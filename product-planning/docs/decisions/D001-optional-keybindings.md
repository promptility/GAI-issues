# D001 — Ship optional keybindings in an editable keymap

**Status** · Implemented in the v1.2.1 baseline.

GAI ships an inactive keymap example. Users can edit a personal copy and
activate it through the palette or install a keymap manually. The example uses
Ctrl+Shift+Y on Windows and Linux and Command+Shift+Y on macOS as the prefix.

This keeps keybindings opt-in and allows platform conventions. Enable and
Disable confirm and save a backup before changing a managed active keymap that
differs from the selected example. User keymaps remain outside that managed file.
