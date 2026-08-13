# Usage

`tmux-notify-jump` selects the Linux or macOS implementation automatically. Use the platform script directly only when you deliberately need to bypass auto-detection.

## Modes

- **Jump mode**: provide `--target` or a positional target. A running tmux server and a valid pane are required.
- **Focus-only mode**: provide `--focus-only`. tmux is not required; clicking only activates a terminal window or application.
- **List mode**: provide `--list` to print every tmux pane and exit.

## Basic syntax

```bash
tmux-notify-jump <session>:<window>.<pane> [title] [body]
tmux-notify-jump --target <session:window.pane> [options]
tmux-notify-jump --target <%pane_id> [options]
tmux-notify-jump --focus-only [options]
tmux-notify-jump --list
```

Named title/body options and positional title/body arguments are equivalent:

```bash
tmux-notify-jump "%1" "Build finished" "Click to jump"
tmux-notify-jump --target "%1" --title "Build finished" --body "Click to jump"
```

## Target formats

### Pane ID

Use `%<number>`, such as `%1` or `%42`. Pane IDs are the recommended format because they uniquely identify a pane even when window indexes or names change. The current session, window, and pane are resolved at click time.

### Session, window, and pane

Use `<session>:<window>.<pane>`:

```text
0:0.0
work:1.2
dev:main.0
```

## Command-line options

| Option | Platforms | Description |
| --- | --- | --- |
| `--target <target>` | both | Pane ID or `session:window.pane` destination |
| `--title <title>` | both | Notification title; default `Task complete` |
| `--body <body>` | both | Body; default is derived from the mode/target |
| `--list` | both | List panes and exit; `*` marks an active pane |
| `--focus-only` | both | Focus a terminal on click without using tmux |
| `--no-activate` | both | Skip terminal-window/application activation |
| `--sender-tty <TTY>` | both | Prefer the ordinary tmux client with this TTY |
| `--sender-pid <PID>` | both | Find the sender terminal by walking its process tree |
| `--tmux-socket <path>` | both | Run tmux commands against a specific socket (`tmux -S`) |
| `--ui <mode>` | both | `notification` or `dialog` |
| `--timeout <ms>` | both | Timeout in milliseconds; default `10000`, `0` may be sticky |
| `--dedupe-ms <ms>` | both | Duplicate-suppression window; default `2000`, `0` disables |
| `--max-title <n>` | both | Maximum title length; default `80`, `0` disables truncation |
| `--max-body <n>` | both | Maximum body length; default `200`, `0` disables truncation |
| `--detach` | both | Return immediately and handle the click in a detached process |
| `--dry-run` | both | Print resolved behavior without sending a notification or jumping |
| `--quiet` | both | Suppress non-error output |
| `--class <class>` | Linux | Use one X11 terminal window class |
| `--classes <A,B>` | Linux | Try comma-separated X11 classes in order |
| `--wrap-cols <n>` | Linux | Wrap body to display columns; default `80`, `0` disables |
| `--bundle-id <id>` | macOS | Use one terminal application bundle ID |
| `--bundle-ids <A,B>` | macOS | Try comma-separated bundle IDs in order |
| `-h`, `--help` | both | Show platform-specific help |

Command-line flags override corresponding environment defaults.

## tmux client selection

A target pane is only useful if an ordinary user-facing tmux client can display it. On click, jump mode inventories clients and excludes every client for which `client_control_mode=1`.

The destination client is selected in this order:

1. The ordinary client matching the propagated `--sender-tty`.
2. The most recently active ordinary client already viewing the target session.
3. If `TMUX_NOTIFY_UNATTACHED_FALLBACK=single` (the default), the server's sole ordinary client, even if it currently views another session.

The jump is refused if none of these resolves a client. In particular, the fallback does not choose among multiple ordinary clients. Use `TMUX_NOTIFY_UNATTACHED_FALLBACK=none` for strict behavior that never moves the sole client to an otherwise unattached target session. Unknown policy values warn and behave as `single`.

After selection, the command switches that exact client, selects the target pane, and verifies that the client reached the destination. Control-mode clients are never jump destinations, even if they have a TTY.

### Older tmux versions

tmux 2.1 and newer expose `client_control_mode`. Older releases leave it empty, so only clients with a non-empty TTY are treated as terminals. This excludes pipe-backed background control clients but cannot distinguish an old control client that owns a TTY. Upgrade tmux when exact control-client isolation is required.

If an older tmux does not expose `client_name`, the client TTY is used as its switchable name. If it does not expose the client pane ID, the post-jump check verifies the session only.

## Environment variables

### Shared behavior

| Variable | Description | Default |
| --- | --- | --- |
| `TMUX_NOTIFY_CONFIG` | Shell env file sourced before execution | `~/.config/tmux-notify-jump/env` |
| `TMUX_NOTIFY_TMUX_SOCKET` | tmux server socket path | inherited/auto-detected |
| `TMUX_NOTIFY_UI` | `notification` or `dialog` | `notification` |
| `TMUX_NOTIFY_TIMEOUT` | Notification timeout in milliseconds | `10000` for direct CLI; wrappers default to `0` |
| `TMUX_NOTIFY_DEDUPE_MS` | Duplicate-suppression window | `2000` |
| `TMUX_NOTIFY_MAX_TITLE` | Maximum title length | `80` |
| `TMUX_NOTIFY_MAX_BODY` | Maximum body length | `200` |
| `TMUX_NOTIFY_WRAP_COLS` | Linux body-wrap columns | `80` |
| `TMUX_NOTIFY_ACTION_GOTO_LABEL` | Jump action label | `Jump` |
| `TMUX_NOTIFY_ACTION_DISMISS_LABEL` | Dismiss action label | `Dismiss` |
| `TMUX_NOTIFY_UNATTACHED_FALLBACK` | Unattached target policy: `single` or `none` | `single` |
| `TMUX_NOTIFY_DEBUG` | Enable core debug logging | `0` |
| `TMUX_NOTIFY_DEBUG_LOG` | Core debug-log path | cache dir `/tmux-notify-jump/debug.log` |

Deduplication records are stored under `$XDG_CACHE_HOME/tmux-notify-jump/dedupe`, or `~/.cache/tmux-notify-jump/dedupe` when `XDG_CACHE_HOME` is unset.

### Wrapper fallback and policy

These variables are consumed by the Codex, Claude, Kimi, Grok, OpenCode, and Pi adapters rather than by a direct target invocation:

| Variable | Description | Default |
| --- | --- | --- |
| `TMUX_NOTIFY_FALLBACK_TARGET` | When hook tmux context is missing, use the most recently active ordinary client pane | `0` |
| `TMUX_NOTIFY_FOCUS_ONLY_FALLBACK` | If no tmux target can be resolved, use focus-only mode | `1` |
| `TMUX_NOTIFY_REMOTE` | Allow notifications when the current session has an SSH-attached ordinary client | `0` |
| `TMUX_NOTIFY_JUMP_SH` | Override the main executable used by wrappers | co-located/`PATH` auto-detection |

Each wrapper also has a tool-prefixed override, such as `CODEX_NOTIFY_FALLBACK_TARGET` or `PI_NOTIFY_FOCUS_ONLY_FALLBACK`.

### Linux activation

| Variable | Description | Default |
| --- | --- | --- |
| `TMUX_NOTIFY_WINDOW_ID` | Explicit X11 window ID | auto-detect |
| `TMUX_NOTIFY_CLASS` | Single fallback terminal class | `org.wezfurlong.wezterm` |
| `TMUX_NOTIFY_CLASSES` | Ordered fallback class list | `org.wezfurlong.wezterm,Alacritty` |
| `TMUX_NOTIFY_WEZTERM_TAB` | Activate the WezTerm pane matched by sender TTY | `1` |

The general activation path tries an explicit window ID, sender PID ancestry, inherited `WINDOWID`, then configured classes. AwesomeWM can use `awesome-client`; otherwise `xdotool windowactivate` is used. Wayland disables this activation step automatically.

After general activation, WezTerm users get an additional best-effort `wezterm cli activate-pane` by matching the tmux client TTY against `wezterm cli list --format json`. This needs `python3` or `jq`; disable it with `TMUX_NOTIFY_WEZTERM_TAB=0`.

### macOS activation

| Variable | Description | Default |
| --- | --- | --- |
| `TMUX_NOTIFY_BUNDLE_ID` | One terminal bundle ID | auto-detect, then WezTerm fallback |
| `TMUX_NOTIFY_BUNDLE_IDS` | Ordered terminal bundle ID list | WezTerm, iTerm2, Terminal.app |

When no bundle ID was explicitly configured, the sender process tree is inspected first. Known mappings include WezTerm, iTerm2, Terminal.app, Kitty, Alacritty, and Ghostty.

## Configuration file

The config file is sourced as shell syntax and its variables are exported. Only use a file you trust.

```bash
# ~/.config/tmux-notify-jump/env
TMUX_NOTIFY_UI=dialog
TMUX_NOTIFY_TIMEOUT=0
TMUX_NOTIFY_UNATTACHED_FALLBACK=none
TMUX_NOTIFY_REMOTE=1
```

This is useful for changing all wrapper behavior without editing individual host-tool hook configurations.

## Examples

### Basic jump and pane listing

```bash
tmux-notify-jump --list
tmux-notify-jump --target "%1" --title "Build finished" --body "Click to jump"
tmux-notify-jump "work:0.1" "Tests complete" "All checks passed"
```

### Focus-only mode

```bash
tmux-notify-jump --focus-only --title "Done" --body "Click to focus the terminal"
```

### Dialog mode

```bash
# Linux: requires zenity, kdialog, or yad.
tmux-notify-jump --target "%1" --ui dialog --timeout 0

# macOS: uses osascript.
tmux-notify-jump --target "%1" --ui dialog --timeout 0
```

On Linux, an unavailable or unusable dialog backend falls back to `notify-send` when possible. On macOS, dialog mode always waits for a button. In detached macOS notification mode, `terminal-notifier -execute` may treat any notification click as Jump; use dialog mode for explicit Jump/Dismiss buttons.

### Multiple clients or servers

```bash
tmux-notify-jump \
  --tmux-socket /tmp/tmux-1000/other \
  --sender-tty /dev/pts/4 \
  --target "%7" \
  --title "Done"
```

### Terminal activation overrides

```bash
# Linux/X11
tmux-notify-jump --target "%1" --classes "org.wezfurlong.wezterm,Alacritty,kitty"

# macOS
tmux-notify-jump --target "%1" --bundle-ids "com.github.wez.wezterm,com.googlecode.iterm2"

# Switch tmux without focusing a terminal window/application.
tmux-notify-jump --target "%1" --no-activate
```

### Detached hooks and diagnostics

```bash
tmux-notify-jump --target "%1" --detach --timeout 0 --title "Task complete"
TMUX_NOTIFY_DEBUG=1 tmux-notify-jump --target "%1" --dry-run
```

## Next steps

- [tmux Hooks Integration](Tmux-Hooks-Integration)
- [Codex Integration](Codex-Integration)
- [Claude Code Integration](Claude-Code-Integration)
- [Kimi Code Integration](Kimi-Code-Integration)
- [Grok Build Integration](Grok-Build-Integration)
- [OpenCode Integration](OpenCode-Integration)
- [Pi Integration](Pi-Integration)
