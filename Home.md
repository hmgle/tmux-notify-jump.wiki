# tmux-notify-jump

Send a desktop notification on Linux/X11 or macOS.

- If tmux is available, you can jump to a target tmux pane when you click an action button.
- If tmux is not available, you can still use it as a notification + "focus my terminal" helper (`--focus-only`).

In other words: it's tmux-aware, but not tmux-only.

Demo:

https://github.com/user-attachments/assets/9717e123-f016-4c22-b112-eff8ce22f804

## What's in this repo

- `tmux-notify-jump`: cross-platform entry point (auto-selects Linux/macOS implementation)
- `tmux-notify-jump-linux.sh`: Linux/X11 implementation (`notify-send` + optional `xdotool`)
- `tmux-notify-jump-macos.sh`: macOS implementation (`terminal-notifier` + `osascript`)
- `notify-codex.sh`: Codex CLI wrapper (reads JSON from `$1`)
- `notify-claude-code.sh`: Claude Code wrapper (reads JSON from stdin)

## Features

- **Cross-Platform**: Works on Linux/X11 and macOS
- **Desktop Notifications**: Send notifications with customizable title and body
- **Click-to-Jump**: Click the notification action button to instantly jump to the target tmux pane
- **Focus-Only Mode**: Works without tmux - just focuses your terminal window on click
- **Dialog UI Mode**: Optional modal dialog with explicit buttons (requires zenity/kdialog/yad on Linux)
- **Terminal Focus**: Focus the terminal window hosting your tmux session (X11: xdotool; macOS: osascript)
- **AI Tool Integration**: Ready-to-use wrappers for [Codex CLI](Codex-Integration) and [Claude Code](Claude-Code-Integration)
- **Unicode Support**: Proper handling of CJK and other wide characters
- **Deduplication**: Suppress duplicate notifications within a configurable time window
- **Flexible Configuration**: Extensive environment variables and command-line options

## Quick Start

```bash
# Clone the repository
git clone https://github.com/hmgle/tmux-notify-jump.git
cd tmux-notify-jump

# Install (recommended)
./install.sh --prefix "$HOME/.local" --symlink

# Or make scripts executable manually
chmod +x tmux-notify-jump notify-codex.sh notify-claude-code.sh

# Send a notification (jump mode)
./tmux-notify-jump "0:0.0" "Task Complete" "Click to jump"

# Send a notification (focus-only mode, no tmux required)
./tmux-notify-jump --focus-only --title "Done" --body "Click to focus terminal"
```

## Documentation

- [Installation](Installation) - System requirements and setup
- [Usage](Usage) - Command-line options and examples
- [Codex Integration](Codex-Integration) - Configure with Codex CLI
- [Claude Code Integration](Claude-Code-Integration) - Configure with Claude Code hooks
- [Troubleshooting](Troubleshooting) - Common issues and solutions

## How It Works

1. The script sends a desktop notification with action buttons
   - Linux: `notify-send` (or zenity/kdialog/yad in dialog mode)
   - macOS: `terminal-notifier` (or osascript dialog in dialog mode)
2. When you click the "Jump" button, the script:
   - Focuses the terminal window (using `xdotool` on Linux or `osascript` on macOS)
   - Switches the tmux client to the target session
   - Selects the target window and pane
3. In `--focus-only` mode, clicking just focuses your terminal (no tmux required)

## Requirements

- **Linux + X11** (Wayland focusing is not supported)
  - `tmux` (required for jump mode; optional for `--focus-only`)
  - `notify-send` (libnotify) with action support
  - Optional: `zenity`/`kdialog`/`yad` for dialog UI mode
- **macOS**
  - `tmux` (required for jump mode; optional for `--focus-only`)
  - `terminal-notifier`
  - `osascript` (built-in)

See [Installation](Installation) for full requirements and optional dependencies.
