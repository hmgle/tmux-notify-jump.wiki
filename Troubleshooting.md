# Troubleshooting

## No actions / click-to-jump doesn’t work (Linux)

This tool relies on notification actions on Linux (`notify-send -A ... --wait ...`). If your notification daemon doesn’t support actions, the script falls back to a plain notification (no jump).

Quick check:

```bash
notify-send -A "test=Test" --wait "Test" "Click the button"
```

## macOS click does nothing

`terminal-notifier -execute` runs the callback without inheriting your shell environment. The macOS script prefixes common Homebrew PATHs (`/opt/homebrew/bin` and `/usr/local/bin`) to help, but if you installed tools elsewhere you may need to adjust your environment or install with Homebrew.

Also verify `terminal-notifier` is installed and on your PATH:

```bash
command -v terminal-notifier
```

## Jump switches the wrong tmux session/client

The scripts try to switch the tmux client that *sent* the notification (not just “any” client). Make sure the notification was sent from inside the tmux client you care about.

For wrappers, ensure you run Codex/Claude inside tmux so `TMUX_PANE` is set.

## Focus goes to the wrong terminal window (Linux/X11)

- Wayland: terminal focusing is auto-disabled.
- X11: install `xdotool`, or use one of:
  - `--no-activate`
  - `TMUX_NOTIFY_WINDOW_ID=<X11 window id>`
  - `--class <CLASS>` / `--classes <A,B>`

Find your terminal class (X11):

```bash
xprop | grep WM_CLASS
```

## Wrappers do nothing

Both wrappers require `jq` and will no-op if it’s missing.

Enable debug logs:

- Codex: `CODEX_NOTIFY_DEBUG=1` (default log: `~/.codex/log/notify-codex.log`)
- Claude: `CLAUDE_NOTIFY_DEBUG=1` (default log: `~/.claude/log/notify-claude-code.log`)

## tmux errors (server not running / target not found)

- Verify tmux is running: `tmux list-sessions`
- List panes and copy a valid target: `tmux-notify-jump --list`
