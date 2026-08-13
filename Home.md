# tmux-notify-jump

Send a desktop notification on Linux/X11 or macOS, then jump to the originating tmux pane when the notification is clicked. It can also work without tmux as a notification plus "focus my terminal" helper.

Demo:

https://github.com/user-attachments/assets/9717e123-f016-4c22-b112-eff8ce22f804

## Features

- Cross-platform entry point with Linux/X11 and macOS implementations
- Click-to-jump using a stable tmux pane ID (`%1`) or `session:window.pane`
- Focus-only mode when no tmux server or target is available
- Notification and modal dialog UIs
- Sender-aware terminal focus in multi-client tmux setups
- WezTerm tab/pane activation on Linux when the sender TTY can be matched
- Duplicate-notification suppression, Unicode-aware truncation, and body wrapping
- Multiple tmux socket support and safe handling of control-mode clients
- Ready-to-use integrations for tmux hooks, Codex CLI, Claude Code, Kimi Code CLI, Grok Build, OpenCode, and Pi
- Remote SSH notification suppression by default for the AI-tool wrappers

## Repository components

| Path | Purpose |
| --- | --- |
| `tmux-notify-jump` | Cross-platform entry point; selects Linux or macOS |
| `tmux-notify-jump-lib.sh` | Shared argument, tmux, dedupe, filtering, and text helpers |
| `tmux-notify-jump-linux.sh` | Linux/X11 implementation using `notify-send` and optional terminal activation |
| `tmux-notify-jump-macos.sh` | macOS implementation using `terminal-notifier` and `osascript` |
| `tmux-notify-jump-hook.sh` | Adapter for native tmux hooks and `#{hook_pane}` |
| `notify-codex.sh` | Codex CLI notify adapter; reads JSON from `$1` |
| `notify-claude-code.sh` | Claude Code hook adapter; reads JSON from stdin |
| `notify-kimi-code.sh` | Kimi Code CLI hook adapter; reads JSON from stdin |
| `notify-grok.sh` | Grok Build native hook adapter; reads camelCase JSON from stdin |
| `notify-opencode.sh` | OpenCode event adapter; reads plugin JSON from stdin |
| `opencode-plugin/tmux-notify-jump.ts` | OpenCode plugin event bridge |
| `notify-pi.sh` | Pi event adapter; reads extension JSON from stdin |
| `pi-extension/tmux-notify-jump.ts` | Pi coding agent extension bridge |
| `install.sh` | Installs scripts and optionally configures integrations |

## Quick start

```bash
git clone https://github.com/hmgle/tmux-notify-jump.git
cd tmux-notify-jump

# Install all shell entry points into ~/.local/bin.
./install.sh --prefix "$HOME/.local" --symlink

# Jump mode.
tmux-notify-jump --target "%1" --title "Task complete" --body "Click to jump"

# No tmux required.
tmux-notify-jump --focus-only --title "Done" --body "Click to focus the terminal"
```

For an AI-tool integration, add one of the opt-in configuration flags:

```bash
./install.sh --prefix "$HOME/.local" --symlink --configure-codex
./install.sh --prefix "$HOME/.local" --symlink --configure-claude
./install.sh --prefix "$HOME/.local" --symlink --configure-kimi
./install.sh --prefix "$HOME/.local" --symlink --configure-grok
./install.sh --prefix "$HOME/.local" --symlink --configure-opencode
./install.sh --prefix "$HOME/.local" --symlink --configure-pi
```

## Documentation

- [Installation](Installation) — dependencies, installer modes, upgrades, and removal
- [Usage](Usage) — targets, options, environment variables, and jump-client selection
- [tmux Hooks Integration](Tmux-Hooks-Integration) — bell, activity, and pane-exit hooks
- [Codex Integration](Codex-Integration)
- [Claude Code Integration](Claude-Code-Integration)
- [Kimi Code Integration](Kimi-Code-Integration)
- [Grok Build Integration](Grok-Build-Integration)
- [OpenCode Integration](OpenCode-Integration)
- [Pi Integration](Pi-Integration)
- [Development](Development) — syntax, lint, test, and quality commands
- [Troubleshooting](Troubleshooting) — notification, focus, tmux, and wrapper diagnostics

## Platform requirements

### Linux

- `notify-send` with `-A` and `--wait` support
- `tmux` for jump mode; optional in focus-only mode
- X11 for terminal focusing; Wayland automatically disables the focus step, but notifications and tmux switching still work
- Optional `xdotool` for general X11 focusing
- Optional `awesome-client` as an AwesomeWM activation path
- Optional `wezterm` plus `python3` or `jq` for exact WezTerm tab/pane activation
- Optional `zenity`, `kdialog`, or `yad` for dialog UI

### macOS

- `terminal-notifier`
- `osascript` (built in)
- `tmux` for jump mode; optional in focus-only mode

All Codex, Claude, Kimi, Grok, OpenCode, and Pi wrapper scripts require `jq`. See [Installation](Installation) for details.
