# Troubleshooting

## No action buttons / clicking does nothing

This tool relies on notification *actions* (`notify-send -A ... --wait ...`). If your notification stack doesn't support actions, the script falls back to a plain notification (no "Jump" button).

Quick check:

```bash
notify-send -A "test=Test" --wait "Test" "Click the button"
```

If you still want the tmux jump behavior but don't care about focusing, run with `--no-activate` (or set `TMUX_NOTIFY_WINDOW_ID` / `--class` / `--classes` on X11).

## Focus doesn't work

- Wayland: `xdotool` cannot focus windows reliably; the script auto-disables focusing.
- X11: install `xdotool`, or use one of:
  - `--no-activate`
  - `TMUX_NOTIFY_WINDOW_ID=<X11 window id>`
  - `--class <CLASS>` / `--classes <A,B>`

Find the terminal window class (X11 only):

```bash
xprop | grep WM_CLASS
```

## Jump goes to the wrong place

- Make sure the notification was sent from the tmux client you care about (wrappers use `TMUX_PANE` to infer the source).
- Prefer passing an explicit target:

```bash
./tmux-notify-jump.sh --target "session:window.pane" "Title" "Body"
```

## tmux errors (server not running / target not found)

- Verify tmux is running: `tmux list-sessions`
- List panes and copy a valid target: `./tmux-notify-jump.sh --list`

## Wrapper debug logs (optional)

- Codex: set `CODEX_NOTIFY_DEBUG=1` (logs to `~/.codex/log/notify-tmux.log` by default)
- Claude: set `CLAUDE_NOTIFY_DEBUG=1` (logs to `~/.claude/log/notify-claude.log` by default)
