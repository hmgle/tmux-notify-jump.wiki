# Troubleshooting

## No action buttons / clicking does nothing

This tool relies on notification _actions_ (`notify-send -A ... --wait ...`). If your notification stack doesn't support actions, the script falls back to a plain notification (no "Jump" button).

Quick check:

```bash
notify-send -A "test=Test" --wait "Test" "Click the button"
```

If you still want the tmux jump behavior but don't care about focusing, run with `--no-activate` (or set `TMUX_NOTIFY_WINDOW_ID` / `--class` / `--classes` on X11).

## Focus doesn't work (Linux/X11)

- Wayland: `xdotool` cannot focus windows reliably; the script auto-disables focusing.
- X11: install `xdotool`, or use one of:
  - `--no-activate`
  - `TMUX_NOTIFY_WINDOW_ID=<X11 window id>`
  - `--class <CLASS>` / `--classes <A,B>`

Find the terminal window class (X11 only):

```bash
xprop | grep WM_CLASS
```

Click your terminal window; use the second string as the class (e.g. `org.wezfurlong.wezterm`).

## Focus doesn't work (macOS)

The script tries to detect the terminal hosting the tmux client that triggered the notification.

- Override with `TMUX_NOTIFY_BUNDLE_ID` / `TMUX_NOTIFY_BUNDLE_IDS` or `--bundle-id` / `--bundle-ids`
- Use `--no-activate` to disable focusing entirely

Common bundle IDs:

- WezTerm: `com.github.wez.wezterm`
- iTerm2: `com.googlecode.iterm2`
- Kitty: `net.kovidgoyal.kitty`
- Terminal.app: `com.apple.Terminal`

## macOS click does nothing

`terminal-notifier -execute` runs the callback without inheriting your shell environment.

- Ensure `tmux-notify-jump-macos.sh` is up to date (it passes callback args explicitly and adds common Homebrew paths to `PATH`)
- An up-to-date script also forwards `TMUX_NOTIFY_UNATTACHED_FALLBACK` to the click callback
- In `--ui notification` mode, if the script is detached, it falls back to `-execute` where any click triggers the jump (no separate "Dismiss" action)
- Use `--ui dialog` for explicit buttons

## Jump goes to the wrong place

- Make sure the notification was sent from the tmux client you care about (wrappers use `TMUX_PANE` to infer the source)
- Prefer passing an explicit target:

```bash
tmux-notify-jump --target "session:window.pane" "Title" "Body"
```

- Or use pane IDs (`%1`) which are more stable than `session:window.pane`

## Target session is not visible

The jump only selects ordinary terminal clients. Inspect the tmux client inventory:

```bash
tmux list-clients -F 'name=#{client_name} tty=#{client_tty} control=#{client_control_mode} session=#{session_name}'
```

A session with only `control=1` clients has no terminal to activate. By default, the script moves the server's sole ordinary client when no ordinary client is already viewing the target. It still refuses the jump when there are zero or multiple ordinary clients, or when `TMUX_NOTIFY_UNATTACHED_FALLBACK=none` enables strict mode.

Attach a real terminal client or pass `--sender-tty` from the originating client to make the destination explicit. Use `TMUX_NOTIFY_UNATTACHED_FALLBACK=single` to restore the default sole-client fallback; unknown values warn and also use `single`.

## tmux errors (server not running / target not found)

- Verify tmux is running: `tmux list-sessions`
- List panes and copy a valid target: `tmux-notify-jump --list`
- Use `--focus-only` mode if you don't need tmux jumping

## Multiple tmux servers

If you run multiple tmux servers, pass `--tmux-socket <path>` or set `TMUX_NOTIFY_TMUX_SOCKET` to pin the correct server.

```bash
tmux-notify-jump --tmux-socket /tmp/tmux-1000/other --target "%1" "Title" "Body"
```

## Dialog UI not working

Linux dialog mode requires one of: `zenity` (GNOME/GTK), `kdialog` (KDE/Qt), or `yad`.

```bash
# Check if any are installed
which zenity kdialog yad
```

Install one via your package manager if needed.

## Wrapper debug logs

Enable debug logging to see what's happening:

- **Codex**: set `CODEX_NOTIFY_DEBUG=1`
  - Logs to `~/.codex/log/notify-codex.log` by default
- **Claude Code**: set `CLAUDE_NOTIFY_DEBUG=1`
  - Logs to `~/.claude/log/notify-claude-code.log` by default

## jq not found (wrappers no-op)

The wrapper scripts require `jq` for JSON parsing. If `jq` is missing, they silently no-op.

```bash
# Check if jq is installed
which jq

# Install on Debian/Ubuntu
sudo apt install jq

# Install on macOS
brew install jq
```

On macOS, tmux-launched processes sometimes inherit a restricted `PATH`. The wrappers add common Homebrew paths (`/opt/homebrew/bin:/usr/local/bin`) automatically.
