# Setup

This project is a small Bash script (`tmux-notify-jump.sh`) plus optional wrapper scripts for Codex CLI / Claude Code.

## What You Need

- `tmux` (you must have a running tmux server; the tool targets a tmux pane)
- `notify-send` (libnotify) with action support (`-A` and `--wait`)
- Optional (X11 only): `xdotool` to focus the terminal window before jumping
  - On Wayland, focusing is disabled automatically (notifications + tmux jumping still work)
- Optional: `python3` for better Unicode-safe truncation / wrapping
- Optional: `jq` if you use `notify-tmux.sh` or `notify-claude.sh` (they parse JSON)

Install dependencies using your distro's package manager and refer to their upstream docs when needed.

## Install

```bash
git clone https://github.com/hmgle/tmux-notify-jump.git
cd tmux-notify-jump
chmod +x tmux-notify-jump.sh notify-tmux.sh notify-claude.sh
```

(Optional) Put it on your PATH:

```bash
export PATH="$PATH:/path/to/tmux-notify-jump"
# or:
mkdir -p "$HOME/.local/bin"
ln -sf "/path/to/tmux-notify-jump/tmux-notify-jump.sh" "$HOME/.local/bin/tmux-notify-jump"
```

## Verify

Run these from inside tmux:

```bash
./tmux-notify-jump.sh --list
./tmux-notify-jump.sh "0:0.0" "Test" "Click Jump to switch panes"
```

If you don't see action buttons, see [Troubleshooting](Troubleshooting).
