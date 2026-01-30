# tmux-notify-jump

Send desktop notifications on Linux and jump to a target tmux pane when you click an action button.

On X11, it can also focus your terminal window before switching panes. On Wayland, focusing is disabled automatically, but notifications + tmux jumping still work.

Demo: 

https://github.com/user-attachments/assets/9717e123-f016-4c22-b112-eff8ce22f804

## Features

- **Desktop Notifications**: Send notifications with customizable title and body
- **Click-to-Jump**: Click the notification action button to instantly jump to the target tmux pane
- **Terminal Focus (X11)**: Focus the terminal window hosting your tmux session (auto-disabled on Wayland or if `xdotool` is missing)
- **AI Tool Integration**: Ready-to-use wrappers for [Codex CLI](Codex-Integration) and [Claude Code](Claude-Code-Integration)
- **Unicode Support**: Proper handling of CJK and other wide characters
- **Flexible Configuration**: Extensive environment variables and command-line options

## Quick Start

```bash
# Clone the repository
git clone https://github.com/hmgle/tmux-notify-jump.git
cd tmux-notify-jump

# Make scripts executable
chmod +x tmux-notify-jump.sh notify-tmux.sh notify-claude.sh

# Send a notification
./tmux-notify-jump.sh "0:0.0" "Task Complete" "Click to jump"
```

## Documentation

- [Installation](Installation) - System requirements and setup
- [Usage](Usage) - Command-line options and examples
- [Codex Integration](Codex-Integration) - Configure with Codex CLI
- [Claude Code Integration](Claude-Code-Integration) - Configure with Claude Code hooks
- [Troubleshooting](Troubleshooting) - Common issues and solutions

## How It Works

1. The script sends a desktop notification using `notify-send` with action buttons
2. When you click the "Jump" button, the script:
   - Focuses the terminal window (using `xdotool`)
   - Switches the tmux client to the target session
   - Selects the target window and pane

## Requirements

- Linux (X11 recommended if you want terminal focusing)
- tmux
- notify-send (libnotify) with action support

See [Installation](Installation) for full requirements and optional dependencies.
