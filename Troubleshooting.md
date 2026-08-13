# Troubleshooting

Start with a dry run and debug logging:

```bash
TMUX_NOTIFY_DEBUG=1 tmux-notify-jump --target "%1" --dry-run --title "Test" --body "Body"
```

The default core log is `$XDG_CACHE_HOME/tmux-notify-jump/debug.log`, or `~/.cache/tmux-notify-jump/debug.log` when `XDG_CACHE_HOME` is unset.

## No action buttons or clicking does nothing

Linux jump notifications rely on libnotify actions:

```bash
notify-send -A "test=Test" --wait "Test" "Click the button"
```

If that fails, update `notify-send` and check whether the notification daemon supports actions. `tmux-notify-jump` falls back to a plain notification when action delivery fails; a plain notification cannot jump.

Dialog mode is an alternative with explicit buttons:

```bash
tmux-notify-jump --target "%1" --ui dialog --timeout 0
```

Linux dialog mode needs `zenity`, `kdialog`, or `yad`. macOS dialog mode uses `osascript`.

## Linux terminal focus does not work

Under Wayland, terminal focusing is disabled automatically because the X11 activation path cannot reliably focus Wayland windows. The notification and tmux switch still work.

Under X11:

- Install `xdotool`.
- On AwesomeWM, `awesome-client` can activate the window even if `xdotool` is missing.
- Supply `TMUX_NOTIFY_WINDOW_ID=<id>` when the window ID is already known.
- Pass `--class`/`--classes` or set `TMUX_NOTIFY_CLASS`/`TMUX_NOTIFY_CLASSES`.
- Use `--no-activate` if switching tmux without focusing is sufficient.

Find the terminal class:

```bash
xprop | rg WM_CLASS
```

Click the terminal and use its class in, for example:

```bash
tmux-notify-jump --target "%1" --classes "org.wezfurlong.wezterm,Alacritty,kitty"
```

## WezTerm window focuses but the wrong tab stays visible

Linux performs a best-effort WezTerm tab/pane activation after general window focus. It matches the chosen tmux client TTY against:

```bash
wezterm cli list --format json
```

Check that:

- `wezterm cli list` reaches the intended GUI instance.
- The output contains the tmux client TTY.
- `python3` or `jq` is installed to parse the JSON.
- `TMUX_NOTIFY_WEZTERM_TAB` is not set to `0`.
- `--no-activate` was not supplied.

Enable `TMUX_NOTIFY_DEBUG=1` to see why matching or activation was skipped.

## macOS terminal focus does not work

The script tries to infer the application from the chosen tmux client or supplied sender PID. Override it when needed:

```bash
tmux-notify-jump --target "%1" \
  --bundle-ids "com.github.wez.wezterm,com.googlecode.iterm2,com.apple.Terminal"
```

Common IDs:

| Terminal | Bundle ID |
| --- | --- |
| WezTerm | `com.github.wez.wezterm` |
| iTerm2 | `com.googlecode.iterm2` |
| Terminal.app | `com.apple.Terminal` |
| Kitty | `net.kovidgoyal.kitty` |
| Alacritty | `org.alacritty` |
| Ghostty | `com.mitchellh.ghostty` |

macOS may request Automation permission for terminal activation.

## macOS detached notification click does nothing

`terminal-notifier -execute` starts a callback with a restricted environment. Current releases pass the target, sender TTY/PID, tmux socket, bundle IDs, activation setting, and `TMUX_NOTIFY_UNATTACHED_FALLBACK` explicitly, and add common Homebrew paths.

Make sure all installed scripts came from the same current checkout, especially after a copy-mode upgrade. The main script, platform script, and shared library must remain compatible and co-located.

Detached notification mode may treat any click as Jump and does not provide a separate Dismiss action. Use `--ui dialog` when explicit buttons are required.

## Target pane or tmux server is not found

```bash
tmux list-sessions
tmux-notify-jump --list
tmux display-message -p -t "%1" '#S:#I.#P'
```

Pane IDs are resolved at click time. If the pane exits before the click, the target no longer exists. For a `pane-exited` tmux hook, consider `set -g remain-on-exit on`.

When several tmux servers run, pin the correct socket:

```bash
tmux-notify-jump --tmux-socket /tmp/tmux-1000/other --target "%1"
```

Wrappers normally infer the socket from `TMUX`; native tmux hooks should forward `#{socket_path}`.

## Target session is not visible

Inspect all clients:

```bash
tmux list-clients -F 'name=#{client_name} tty=#{client_tty} control=#{client_control_mode} session=#{session_name} pane=#{pane_id}'
```

Only `control=0` clients are ordinary visible terminals. A session with only `control=1` clients is not visible. Selection attempts the sender TTY, then an ordinary client already on the target session, then the server's sole ordinary client when `TMUX_NOTIFY_UNATTACHED_FALLBACK=single` (the default).

The jump is refused when:

- no ordinary client exists;
- several ordinary clients exist and none is associated with the sender or target session; or
- `TMUX_NOTIFY_UNATTACHED_FALLBACK=none` disables the sole-client fallback.

Attach a terminal client, propagate `--sender-tty`, or choose the fallback deliberately:

```bash
TMUX_NOTIFY_UNATTACHED_FALLBACK=single tmux-notify-jump --target "%1"
TMUX_NOTIFY_UNATTACHED_FALLBACK=none tmux-notify-jump --target "%1"
```

Unknown policy values warn and use `single`.

## Jump reaches the wrong client or session

- Prefer a pane ID and propagate the sender TTY in multi-client setups.
- Verify the sender TTY still belongs to an ordinary client.
- Confirm that every installed script and the shared library are from the same revision.
- Enable `TMUX_NOTIFY_DEBUG=1`; the log records the selected client, TTY, PID, session, pane, and post-switch verification.

On old tmux releases, `client_control_mode`, `client_name`, or pane-in-client-context fields may be unavailable. The compatibility path uses a non-empty TTY and may only verify the final session. Upgrade tmux for exact control-mode classification and pane verification.

## Wrapper produces no notification

All AI-tool wrappers intentionally exit successfully on malformed/empty JSON, a disabled event, missing `jq`, an unavailable main command, remote SSH suppression, or an unresolved target with focus fallback disabled.

First verify dependencies and executable discovery:

```bash
command -v jq tmux-notify-jump
```

Then enable the tool-specific log:

| Integration | Enable | Default log |
| --- | --- | --- |
| Codex | `CODEX_NOTIFY_DEBUG=1` | `~/.codex/log/notify-codex.log` |
| Claude Code | `CLAUDE_NOTIFY_DEBUG=1` | `~/.claude/log/notify-claude-code.log` |
| Kimi Code | `KIMI_NOTIFY_DEBUG=1` | `~/.kimi-code/logs/notify-kimi-code.log` |
| Grok Build | `GROK_NOTIFY_DEBUG=1` | `$GROK_HOME/logs/notify-grok.log` or `~/.grok/logs/notify-grok.log` |
| OpenCode | `OPENCODE_NOTIFY_DEBUG=1` | `~/.config/opencode/log/notify-opencode.log` |
| Pi | `PI_NOTIFY_DEBUG=1` | `~/.pi/agent/logs/notify-pi.log` |

Tool-specific `*_NOTIFY_DEBUG_LOG` variables override these paths.

For Grok Build, verify that the native hook file is loaded with:

```bash
grok inspect --json | jq '.hooks[] | select(.target | endswith("notify-grok.sh"))'
```

Grok sends native hook input through stdin with camelCase fields such as `hookEventName`, `notificationType`, `toolName`, and `errorDetails`. The Claude wrapper expects snake_case fields and is not a drop-in replacement. The Grok wrapper also ignores `stop` events whose `reason` is not `end_turn`, because Grok emits additional Stop notifications during session shutdown.

## Notification is suppressed in an SSH session

The AI-tool wrappers suppress notifications by default if any ordinary tmux client in the current session appears to be attached through SSH. This avoids sending local desktop notifications for remote work.

Allow them explicitly:

```bash
TMUX_NOTIFY_REMOTE=1
```

Suppression checks SSH environment markers where readable and walks the client process tree for `sshd`.

## Wrapper cannot determine a target

Run the host tool inside tmux so `TMUX_PANE` is present. If hook context is lost but a tmux server/client exists, enable recent-client fallback globally or per tool:

```bash
TMUX_NOTIFY_FALLBACK_TARGET=1
CODEX_NOTIFY_FALLBACK_TARGET=1
```

If no tmux target exists, focus-only fallback is enabled by default. Disable it globally or per tool:

```bash
TMUX_NOTIFY_FOCUS_ONLY_FALLBACK=0
PI_NOTIFY_FOCUS_ONLY_FALLBACK=0
```

## Duplicate notification was suppressed

Identical target/title/body combinations are suppressed within `TMUX_NOTIFY_DEDUPE_MS` (default `2000` ms). Disable this while testing:

```bash
TMUX_NOTIFY_DEDUPE_MS=0 tmux-notify-jump --target "%1" --title "Test" --body "Body"
```

The cache lives under `$XDG_CACHE_HOME/tmux-notify-jump/dedupe` or `~/.cache/tmux-notify-jump/dedupe` and prunes old entries automatically.
