# Usage

## Commands

The recommended entry point is `tmux-notify-jump` (auto-selects Linux/macOS implementation):

```bash
tmux-notify-jump <session>:<window>.<pane> [title] [body]
tmux-notify-jump --target <session:window.pane> [--title <title>] [--body <body>]
tmux-notify-jump --target <%pane_id> [--title <title>] [--body <body>]   # e.g. %1
tmux-notify-jump --focus-only [--title <title>] [--body <body>]
tmux-notify-jump --list
```

You can also call platform-specific scripts directly:

```bash
tmux-notify-jump-linux.sh  <session>:<window>.<pane> [title] [body]
tmux-notify-jump-macos.sh  <session>:<window>.<pane> [title] [body]
```

## Target format

`session:window.pane`

Examples: `0:0.0`, `work:1.2`, `dev:0.1`

You can also use pane IDs like `%1`, `%42`. This is more stable because the pane ID uniquely identifies the pane; the script resolves session/window/pane at jump time.

## Common options

| Option | Description |
| --- | --- |
| `--list` | List available panes (`*` means active) |
| `--focus-only` | On click, only focus the terminal window/app (no tmux required) |
| `--no-activate` | Do not focus the terminal window before jumping |
| `--timeout <ms>` | Notification timeout in ms (default: `10000`; `0` may be sticky depending on daemon/UI) |
| `--dedupe-ms <ms>` | Suppress duplicates within this window (default: `2000`) |
| `--max-title <n>` | Max title length (`0` = no truncation) |
| `--max-body <n>` | Max body length (`0` = no truncation) |
| `--wrap-cols <n>` | Wrap body text to `<n>` columns (default: `80`; `0` disables wrapping) |
| `--detach` | Run in background (recommended for hooks/callback use) |
| `--dry-run` | Print what would happen and exit |
| `--quiet` | Suppress non-error output |

### Linux/X11 options

| Option | Description |
| --- | --- |
| `--class <CLASS>` | Use a single terminal window class |
| `--classes <A,B>` | Comma-separated terminal window classes (default: `org.wezfurlong.wezterm,Alacritty`) |

### macOS options

| Option | Description |
| --- | --- |
| `--bundle-id <ID>` | Use a single terminal bundle id |
| `--bundle-ids <A,B>` | Comma-separated bundle ids (default includes WezTerm, iTerm2, Terminal) |
| `--ui <notification\|dialog>` | `notification`: normal notification; `dialog`: modal prompt with buttons |

## Configuration (environment variables)

CLI flags override env vars where applicable.

- `TMUX_NOTIFY_CONFIG`: optional env file to load (default: `~/.config/tmux-notify-jump/env`)
- `TMUX_NOTIFY_TIMEOUT`: default timeout in ms
- `TMUX_NOTIFY_DEDUPE_MS`: suppress duplicates within this window (default: `2000`)
- `TMUX_NOTIFY_MAX_TITLE`, `TMUX_NOTIFY_MAX_BODY`: truncation limits (`0` = no truncation)
- `TMUX_NOTIFY_WRAP_COLS`: default wrap width (`0` = no wrapping)
- `TMUX_NOTIFY_ACTION_GOTO_LABEL`, `TMUX_NOTIFY_ACTION_DISMISS_LABEL`: button labels

Linux/X11 focusing:

- `TMUX_NOTIFY_WINDOW_ID`: explicit X11 window id to focus
- `TMUX_NOTIFY_CLASS` / `TMUX_NOTIFY_CLASSES`: terminal window class(es) used by `xdotool search --class`

macOS activation:

- `TMUX_NOTIFY_BUNDLE_ID` / `TMUX_NOTIFY_BUNDLE_IDS`: terminal bundle id(s) used by `osascript`
- `TMUX_NOTIFY_UI`: default UI mode (`notification` or `dialog`)

Advanced:

- `TMUX_NOTIFY_JUMP_SH`: override the implementation script used by `tmux-notify-jump`
- `TMUX_NOTIFY_TMUX_SOCKET`: use a specific tmux socket (non-default server)

## Examples

```bash
# Send a notification
./tmux-notify-jump "2:1.0" "Build finished" "Click to jump to the pane"

# Don't focus terminal window
./tmux-notify-jump --target "work:0.1" --no-activate

# Linux: set fallback classes
./tmux-notify-jump --target "work:0.1" --classes "org.wezfurlong.wezterm,Alacritty"

# macOS: set fallback bundle ids
./tmux-notify-jump-macos.sh --target "work:0.1" --bundle-ids "com.github.wez.wezterm,com.googlecode.iterm2"

# macOS: use a modal prompt that always waits
TMUX_NOTIFY_UI=dialog ./tmux-notify-jump-macos.sh --target "work:0.1" --detach
```
