# tmux-notify-jump

Send a desktop notification on Linux/X11 or macOS, and jump to a target tmux pane when you click it (or click a notification action, depending on platform/UI mode).

Demo:

https://github.com/user-attachments/assets/9717e123-f016-4c22-b112-eff8ce22f804

## What’s in this repo

- `tmux-notify-jump`: cross-platform entry point (auto-selects Linux/macOS implementation)
- `tmux-notify-jump-linux.sh`: Linux/X11 implementation (`notify-send` + optional `xdotool`)
- `tmux-notify-jump-macos.sh`: macOS implementation (`terminal-notifier` + `osascript`)
- `notify-codex.sh`: Codex CLI wrapper (reads JSON from `$1`)
- `notify-claude-code.sh`: Claude Code wrapper (reads JSON from stdin)

## Features

- **Desktop notifications** on Linux/X11 and macOS
- **Click-to-jump**: jump to a specific tmux pane from the notification
- **Focus terminal window (Linux/X11)** before jumping (auto-disabled on Wayland or if `xdotool` is missing)
- **Codex / Claude integrations** via ready-to-use wrapper scripts
- **Unicode-safe truncation + wrapping** (uses `python3` if available; falls back gracefully)
- **Configurable** via CLI flags and environment variables (including a simple `env` file)

## Quick start

Clone and run from the repo:

```bash
git clone https://github.com/hmgle/tmux-notify-jump.git
cd tmux-notify-jump

chmod +x tmux-notify-jump tmux-notify-jump-linux.sh tmux-notify-jump-macos.sh notify-codex.sh notify-claude-code.sh

./tmux-notify-jump --list
./tmux-notify-jump "0:0.0" "Build finished" "Click to jump to the pane"
```

Recommended: install scripts into your `PATH`:

```bash
./install.sh --prefix "$HOME/.local" --symlink
```

## Documentation

- [Installation](Installation)
- [Usage](Usage)
- [Codex Integration](Codex-Integration)
- [Claude Code Integration](Claude-Code-Integration)
- [Troubleshooting](Troubleshooting)

## How it works (high level)

1. The script sends a notification (Linux: `notify-send`; macOS: `terminal-notifier` or `osascript`).
2. When you click the notification / action, it switches the tmux *client that sent the notification* to the target session/window/pane (and optionally focuses the terminal window first).
