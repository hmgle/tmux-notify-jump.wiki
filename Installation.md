# Installation

This project consists of a cross-platform entry point (`tmux-notify-jump`) plus platform-specific implementations and optional wrapper scripts for Codex CLI / Claude Code.

## Requirements

### Linux + X11

- `tmux` (required for `--target`/`--list`; optional for `--focus-only`)
- `notify-send` (libnotify) with action support (`-A` and `--wait`)
- Optional: `xdotool` to focus the terminal window before jumping
  - On Wayland, focusing is disabled automatically (notifications + tmux jumping still work)
- Optional: `zenity` (GNOME/GTK), `kdialog` (KDE/Qt), or `yad` for dialog UI mode
- Optional: `python3` for better Unicode-safe truncation / wrapping

### macOS

- `tmux` (required for `--target`/`--list`; optional for `--focus-only`)
- `terminal-notifier` (install via `brew install terminal-notifier`)
- `osascript` (built-in)

### Wrappers (Codex/Claude hooks)

- `jq` (required by `notify-codex.sh` and `notify-claude-code.sh`; if missing, the wrappers no-op)

## Install

### Recommended: Using install.sh

```bash
git clone https://github.com/hmgle/tmux-notify-jump.git
cd tmux-notify-jump
./install.sh --prefix "$HOME/.local" --symlink
```

Optional: configure hooks automatically (makes backups before editing):

```bash
# Configure Codex CLI hook
./install.sh --prefix "$HOME/.local" --symlink --configure-codex

# Configure Claude Code hook
./install.sh --prefix "$HOME/.local" --symlink --configure-claude
```

Uninstall:

```bash
./install.sh --prefix "$HOME/.local" --uninstall
```

### Manual Installation

```bash
git clone https://github.com/hmgle/tmux-notify-jump.git
cd tmux-notify-jump
chmod +x tmux-notify-jump tmux-notify-jump-linux.sh tmux-notify-jump-macos.sh tmux-notify-jump-hook.sh notify-codex.sh notify-claude-code.sh
```

Put it on your PATH:

```bash
export PATH="$PATH:/path/to/tmux-notify-jump"
# or:
mkdir -p "$HOME/.local/bin"
ln -sf "/path/to/tmux-notify-jump/tmux-notify-jump" "$HOME/.local/bin/tmux-notify-jump"
```

## Verify

Run these from inside tmux:

```bash
tmux-notify-jump --list
tmux-notify-jump "0:0.0" "Test" "Click Jump to switch panes"
```

Test focus-only mode (no tmux required):

```bash
tmux-notify-jump --focus-only --title "Test" --body "Click to focus terminal"
```

If you don't see action buttons, see [Troubleshooting](Troubleshooting).
