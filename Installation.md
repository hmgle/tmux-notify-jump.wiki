# Installation

## Requirements

### Linux (X11)

- `tmux` (required for `--target`/`--list`; optional for `--focus-only`)
- `notify-send` (libnotify) with action support (`-A` and `--wait`)

Optional:

- `xdotool` to focus the terminal window before jumping (auto-disabled on Wayland)
- `zenity` (GNOME/GTK), `kdialog` (KDE/Qt), or `yad` for dialog UI mode
- `python3` for better Unicode-safe truncation and wrapping

### macOS

- `tmux` (required for `--target`/`--list`; optional for `--focus-only`)
- `terminal-notifier` (install via `brew install terminal-notifier`)
- `osascript` (built-in)

Optional:

- `python3` for better Unicode-safe truncation

### Wrappers (Codex / Claude hooks)

- `jq` (required by `notify-codex.sh` and `notify-claude-code.sh`; if missing, wrappers no-op)

## Install

### Recommended: install into your PATH

```bash
./install.sh --prefix "$HOME/.local" --symlink
```

Notes:

- Use `--copy` to install copies instead of symlinks.
- Use `--bindir <dir>` to choose the install directory (defaults to `<prefix>/bin`).

Uninstall:

```bash
./install.sh --prefix "$HOME/.local" --uninstall
```

### Optional: auto-configure hooks

The installer can update config files (and makes timestamped backups). It will *not* overwrite an existing top-level `notify=` in Codex config, and it avoids clobbering unknown Claude schema.

```bash
./install.sh --prefix "$HOME/.local" --symlink --configure-codex
./install.sh --prefix "$HOME/.local" --symlink --configure-claude
```

Override config paths if needed:

- `--codex-config <path>` (default: `~/.codex/config.toml`)
- `--claude-config <path>` (default: `~/.claude/settings.json`)

### Run from the repo (no install)

```bash
chmod +x tmux-notify-jump tmux-notify-jump-linux.sh tmux-notify-jump-macos.sh notify-codex.sh notify-claude-code.sh
```

## Verify

Run these from inside tmux:

```bash
./tmux-notify-jump --list
./tmux-notify-jump "0:0.0" "Test" "Click Jump to switch panes"
```

If you don't see actions / click-to-jump, see [Troubleshooting](Troubleshooting).
