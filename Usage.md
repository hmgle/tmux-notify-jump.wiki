# Usage

## Modes

There are two main modes:

- **Jump mode**: pass `--target` (or a positional target). Requires a running tmux server.
- **Focus-only mode**: pass `--focus-only`. Does not require tmux; clicking just focuses your terminal window/app.

Jump mode selects the propagated sender client first, then an ordinary client already viewing the target session. If neither is available, the default `single` fallback moves the server's sole ordinary client. Control-mode clients are never selected, and the jump is refused when there are zero or multiple ordinary clients. Set `TMUX_NOTIFY_UNATTACHED_FALLBACK=none` to disable the sole-client fallback.

## Basic Syntax

```bash
tmux-notify-jump <session>:<window>.<pane> [title] [body]
tmux-notify-jump --target <session:window.pane> [options]
tmux-notify-jump --target <%pane_id> [options]   # e.g. %1
tmux-notify-jump --focus-only [options]
tmux-notify-jump --list
```

## Target Format

The target can be in two formats:

### session:window.pane format

- `session` - tmux session name or number
- `window` - window index or name within the session
- `pane` - pane index within the window

Examples: `0:0.0`, `work:1.2`, `dev:main.0`

### Pane ID format

Use `%<id>` (e.g. `%1`, `%42`) to target a pane by its unique ID. This is more stable than `session:window.pane` because the pane ID uniquely identifies the pane; the script resolves session/window/pane at jump time.

## Command-Line Options

| Option                 | Description                                                     |
| ---------------------- | --------------------------------------------------------------- |
| `--target <target>`    | Target pane in `session:window.pane` or `%pane_id` format       |
| `--title <title>`      | Notification title (default: "Task complete")                   |
| `--body <body>`        | Notification body (default: "Click to jump to <target>")        |
| `--list`               | List available panes and exit                                   |
| `--focus-only`         | On click, only focus the terminal window/app (no tmux required) |
| `--no-activate`        | Do not focus the terminal window                                |
| `--sender-pid <PID>`   | Best-effort focus by walking the sender process tree            |
| `--sender-tty <TTY>`   | Sender TTY for multi-client tmux setups                         |
| `--class <CLASS>`      | Terminal window class for focusing (Linux/X11)                  |
| `--classes <A,B>`      | Comma-separated terminal window classes (Linux/X11)             |
| `--bundle-id <ID>`     | Terminal bundle ID for focusing (macOS)                         |
| `--bundle-ids <A,B>`   | Comma-separated terminal bundle IDs (macOS)                     |
| `--ui <mode>`          | UI mode: `notification` or `dialog`                             |
| `--timeout <ms>`       | Notification timeout in milliseconds (default: 10000)           |
| `--dedupe-ms <ms>`     | Suppress duplicates within this window (default: 2000)          |
| `--tmux-socket <path>` | tmux server socket path (for multiple tmux servers)             |
| `--max-title <n>`      | Maximum title length, 0 = no limit (default: 80)                |
| `--max-body <n>`       | Maximum body length, 0 = no limit (default: 200)                |
| `--wrap-cols <n>`      | Wrap body text to n columns (default: 80, 0 = disable)          |
| `--detach`             | Run in background and return immediately                        |
| `--dry-run`            | Print what would happen without sending notification            |
| `--quiet`              | Suppress non-error output                                       |
| `-h, --help`           | Show help message                                               |

## Environment Variables

CLI flags override environment variables where applicable.

| Variable                           | Description                                       | Default                            |
| ---------------------------------- | ------------------------------------------------- | ---------------------------------- |
| `TMUX_NOTIFY_CONFIG`               | Env file to load before running                   | `~/.config/tmux-notify-jump/env`   |
| `TMUX_NOTIFY_WINDOW_ID`            | Explicit X11 window ID to focus                   | (auto-detect)                      |
| `TMUX_NOTIFY_TMUX_SOCKET`          | tmux server socket path                           | (auto-detect)                      |
| `TMUX_NOTIFY_FALLBACK_TARGET`      | Fall back to most recent tmux pane if not in tmux | `0`                                |
| `TMUX_NOTIFY_FOCUS_ONLY_FALLBACK`  | Fall back to `--focus-only` if no tmux            | `1`                                |
| `TMUX_NOTIFY_UNATTACHED_FALLBACK`  | Move the sole ordinary client (`single` or `none`) | `single`                           |
| `TMUX_NOTIFY_CLASS`                | Terminal window class for xdotool (Linux)         | `org.wezfurlong.wezterm`           |
| `TMUX_NOTIFY_CLASSES`              | Comma-separated terminal classes (Linux)          | `org.wezfurlong.wezterm,Alacritty` |
| `TMUX_NOTIFY_BUNDLE_ID`            | Terminal bundle ID for osascript (macOS)          | (auto-detect)                      |
| `TMUX_NOTIFY_BUNDLE_IDS`           | Comma-separated terminal bundle IDs (macOS)       | (auto-detect)                      |
| `TMUX_NOTIFY_UI`                   | Default UI mode (`notification` or `dialog`)      | `notification`                     |
| `TMUX_NOTIFY_TIMEOUT`              | Default timeout in ms                             | `10000`                            |
| `TMUX_NOTIFY_DEDUPE_MS`            | Suppress duplicates within this window            | `2000`                             |
| `TMUX_NOTIFY_MAX_TITLE`            | Max title length                                  | `80`                               |
| `TMUX_NOTIFY_MAX_BODY`             | Max body length                                   | `200`                              |
| `TMUX_NOTIFY_WRAP_COLS`            | Body wrap columns                                 | `80`                               |
| `TMUX_NOTIFY_ACTION_GOTO_LABEL`    | Label for jump button                             | `Jump`                             |
| `TMUX_NOTIFY_ACTION_DISMISS_LABEL` | Label for dismiss button                          | `Dismiss`                          |

## Configuration File

To switch modes without changing your Codex/Claude hook config, create `~/.config/tmux-notify-jump/env`:

```bash
TMUX_NOTIFY_UI=dialog
```

Only `single` and `none` are valid values for `TMUX_NOTIFY_UNATTACHED_FALLBACK`. Unknown values emit a warning and use `single`. On macOS the value is forwarded to the notification click callback, including the detached `terminal-notifier -execute` path.

## Examples

### Basic notification

```bash
tmux-notify-jump "0:0.0" "Build finished" "Click to jump to the pane"
```

### Using pane ID

```bash
tmux-notify-jump "%1" "Build finished" "Click to jump to this pane"
```

### Using named options

```bash
tmux-notify-jump --target "work:0.1" --title "Task complete" --body "Your build succeeded"
```

### List available panes

```bash
tmux-notify-jump --list
# Output:
#   * main:0.0 - bash
#     main:0.1 - vim
#     work:0.0 - htop
```

The `*` indicates the currently active pane.

### Focus-only mode (no tmux required)

```bash
tmux-notify-jump --focus-only --title "Build finished" --body "Click to focus your terminal"
```

### Dialog UI mode

```bash
# Linux (requires zenity/kdialog/yad)
TMUX_NOTIFY_UI=dialog tmux-notify-jump --target "%1" --detach

# macOS
TMUX_NOTIFY_UI=dialog tmux-notify-jump-macos.sh --target "work:0.1" --detach
```

### Disable window focusing

```bash
tmux-notify-jump --target "work:0.1" --no-activate
```

### Specify terminal class (Linux/X11)

```bash
# Single class
tmux-notify-jump --target "0:0.0" --class "Alacritty"

# Multiple classes (tries in order)
tmux-notify-jump --target "0:0.0" --classes "org.wezfurlong.wezterm,Alacritty,kitty"
```

### Specify terminal bundle ID (macOS)

```bash
tmux-notify-jump-macos.sh --target "work:0.1" --bundle-ids "com.github.wez.wezterm,com.googlecode.iterm2"
```

### Sticky notification (no auto-dismiss)

```bash
tmux-notify-jump --target "0:0.0" --timeout 0 "Important" "This stays until clicked"
```

### Background mode (for hooks)

```bash
tmux-notify-jump --target "0:0.0" --detach "Done" "Task finished"
```

### Dry run (test without sending)

```bash
tmux-notify-jump --target "0:0.0" --dry-run "Test" "Body"
```

## Terminal Focusing

### Linux/X11

If you want the script to focus your terminal window before jumping, you may need to configure a window class. Find your terminal's class:

```bash
xprop | grep WM_CLASS
```

Click your terminal window; use the second string as the class (e.g. `org.wezfurlong.wezterm`).

### macOS

The script tries to detect the terminal hosting the tmux client. Override with `TMUX_NOTIFY_BUNDLE_ID(S)` or `--bundle-id(s)`.

Common bundle IDs:

- WezTerm: `com.github.wez.wezterm`
- iTerm2: `com.googlecode.iterm2`
- Kitty: `net.kovidgoyal.kitty`
- Terminal.app: `com.apple.Terminal`

## Next Steps

- [Codex Integration](Codex-Integration) - Set up with Codex CLI
- [Claude Code Integration](Claude-Code-Integration) - Set up with Claude Code
