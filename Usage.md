# Usage

## Basic Syntax

```bash
tmux-notify-jump.sh <session>:<window>.<pane> [title] [body]
tmux-notify-jump.sh --target <session:window.pane> [options]
```

## Target Format

The target must be in the format `session:window.pane`:

- `session` - tmux session name or number
- `window` - window index or name within the session
- `pane` - pane index within the window

Examples: `0:0.0`, `work:1.2`, `dev:main.0`

## Command-Line Options

| Option              | Description                                              |
| ------------------- | -------------------------------------------------------- |
| `--target <target>` | Target pane in `session:window.pane` format              |
| `--title <title>`   | Notification title (default: "Task complete")            |
| `--body <body>`     | Notification body (default: "Click to jump to <target>") |
| `--list`            | List available panes and exit                            |
| `--no-activate`     | Do not focus the terminal window                         |
| `--class <CLASS>`   | Terminal window class for focusing                       |
| `--classes <A,B>`   | Comma-separated terminal window classes                  |
| `--timeout <ms>`    | Notification timeout in milliseconds (default: 10000)    |
| `--max-title <n>`   | Maximum title length, 0 = no limit (default: 80)         |
| `--max-body <n>`    | Maximum body length, 0 = no limit (default: 200)         |
| `--wrap-cols <n>`   | Wrap body text to n columns (default: 80, 0 = disable)   |
| `--detach`          | Run in background and return immediately                 |
| `--dry-run`         | Print what would happen without sending notification     |
| `--quiet`           | Suppress non-error output                                |
| `-h, --help`        | Show help message                                        |

## Environment Variables

| Variable                           | Description                       | Default                            |
| ---------------------------------- | --------------------------------- | ---------------------------------- |
| `TMUX_NOTIFY_WINDOW_ID`            | Explicit X11 window ID to focus   | (auto-detect)                      |
| `TMUX_NOTIFY_CLASS`                | Terminal window class for xdotool | `org.wezfurlong.wezterm`           |
| `TMUX_NOTIFY_CLASSES`              | Comma-separated terminal classes  | `org.wezfurlong.wezterm,Alacritty` |
| `TMUX_NOTIFY_TIMEOUT`              | Default timeout in ms             | `10000`                            |
| `TMUX_NOTIFY_MAX_TITLE`            | Max title length                  | `80`                               |
| `TMUX_NOTIFY_MAX_BODY`             | Max body length                   | `200`                              |
| `TMUX_NOTIFY_WRAP_COLS`            | Body wrap columns                 | `80`                               |
| `TMUX_NOTIFY_ACTION_GOTO_LABEL`    | Label for jump button             | `Jump`                             |
| `TMUX_NOTIFY_ACTION_DISMISS_LABEL` | Label for dismiss button          | `Dismiss`                          |

## Examples

### Basic notification

```bash
./tmux-notify-jump.sh "0:0.0" "Build finished" "Click to jump to the pane"
```

### Using named options

```bash
./tmux-notify-jump.sh --target "work:0.1" --title "Task complete" --body "Your build succeeded"
```

### List available panes

```bash
./tmux-notify-jump.sh --list
# Output:
#   * main:0.0 - bash
#     main:0.1 - vim
#     work:0.0 - htop
```

The `*` indicates the currently active pane.

### Disable window focusing

```bash
./tmux-notify-jump.sh --target "work:0.1" --no-activate
```

### Specify terminal class

```bash
# Single class
./tmux-notify-jump.sh --target "0:0.0" --class "Alacritty"

# Multiple classes (tries in order)
./tmux-notify-jump.sh --target "0:0.0" --classes "org.wezfurlong.wezterm,Alacritty,kitty"
```

### Sticky notification (no auto-dismiss)

```bash
./tmux-notify-jump.sh --target "0:0.0" --timeout 0 "Important" "This stays until clicked"
```

### Background mode (for hooks)

```bash
./tmux-notify-jump.sh --target "0:0.0" --detach "Done" "Task finished"
```

### Dry run (test without sending)

```bash
./tmux-notify-jump.sh --target "0:0.0" --dry-run "Test" "Body"
# Output:
# Target: 0:0.0
# Title: Test
# Body: Body
# Window classes: org.wezfurlong.wezterm,Alacritty
# Focus terminal: yes
# Timeout: 10000
```

## Terminal focusing (X11)

If you want the script to focus your terminal window before jumping, you may need to configure a window id or window class. See [Troubleshooting](Troubleshooting).

## Next Steps

- [Codex Integration](Codex-Integration) - Set up with Codex CLI
- [Claude Code Integration](Claude-Code-Integration) - Set up with Claude Code
