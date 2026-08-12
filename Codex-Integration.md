# Codex CLI Integration

Use `notify-codex.sh` as your Codex CLI notify hook to receive desktop notifications when tasks complete.

## Configuration

Add the following to your Codex configuration file at `~/.codex/config.toml`:

```toml
notify = ["/path/to/notify-codex.sh"]
```

Replace `/path/to/` with the actual path to your tmux-notify-jump installation.

**Important**: `notify` must be top-level (i.e. placed before any `[table]` / `[[array-of-tables]]` sections), otherwise TOML will scope it under the last table.

Or use the installer:

```bash
./install.sh --prefix "$HOME/.local" --symlink --configure-codex
```

This creates a timestamped `config.toml.bak.*` before editing.

## How It Works

1. Codex CLI triggers the notify hook when an event occurs
2. The wrapper script parses the JSON payload passed as `$1` (either a JSON string or a path to a JSON file)
3. It extracts event information and sends a notification via `tmux-notify-jump`
4. Clicking "Jump" focuses your terminal and switches to the originating tmux pane

## Requirements

- Run Codex inside a tmux session (so `TMUX_PANE` is available)
- `jq` must be installed for JSON parsing
  - On macOS, tmux-launched processes sometimes inherit a restricted `PATH`; the wrapper adds common Homebrew paths (`/opt/homebrew/bin:/usr/local/bin`)

## Event Filtering

Optional event filtering (comma-separated lists; `*` = all):

| Variable                       | Description                                  | Default               |
| ------------------------------ | -------------------------------------------- | --------------------- |
| `CODEX_NOTIFY_EVENTS`          | Whitelist of events to notify on             | `agent-turn-complete` |
| `CODEX_NOTIFY_EXCLUDE_EVENTS`  | Blacklist of events (set `*` to disable all) | (empty)               |
| `CODEX_NOTIFY_SHOW_EVENT_TYPE` | Include `[event]` in title                   | `1`                   |

## Environment Variables

| Variable                           | Description                            | Default                         |
| ---------------------------------- | -------------------------------------- | ------------------------------- |
| `CODEX_NOTIFY_TIMEOUT_MS`          | Notification timeout in ms             | `0` (sticky)                    |
| `CODEX_NOTIFY_MAX_TITLE`           | Max title length                       | `80`                            |
| `CODEX_NOTIFY_MAX_BODY`            | Max body length                        | `200`                           |
| `CODEX_NOTIFY_QUIET`               | Suppress output (1=yes)                | `1`                             |
| `CODEX_NOTIFY_DEBUG`               | Enable debug logging                   | `0`                             |
| `CODEX_NOTIFY_DEBUG_LOG`           | Debug log file path                    | `~/.codex/log/notify-codex.log` |
| `CODEX_NOTIFY_FALLBACK_TARGET`     | Fall back to most recent tmux pane     | `0`                             |
| `CODEX_NOTIFY_FOCUS_ONLY_FALLBACK` | Fall back to `--focus-only` if no tmux | `1`                             |
| `TMUX_NOTIFY_JUMP_SH`              | Path to main script                    | (auto-detect)                   |

## Dialog UI Mode

On macOS (and on Linux if you have `zenity`/`kdialog`/`yad`), set `TMUX_NOTIFY_UI=dialog` to use a modal "Jump/Dismiss" dialog that stays until clicked.

```bash
export TMUX_NOTIFY_UI=dialog
```

Or add to `~/.config/tmux-notify-jump/env`:

```bash
TMUX_NOTIFY_UI=dialog
```

## Usage Notes

- The wrapper uses `--detach` mode by default to avoid blocking on `notify-send --wait`
- Default timeout is `0` (sticky notification) so it stays until you click an action
- The notification title includes the event type and last assistant message summary
- If you can't run Codex inside tmux, set `CODEX_NOTIFY_FALLBACK_TARGET=1` to target the most recently active tmux pane
- If tmux isn't available/running, the wrapper falls back to `--focus-only` by default
- Notifications are suppressed if any ordinary client in the current tmux session appears to be attached through SSH; set `TMUX_NOTIFY_REMOTE=1` to allow them
- The wrapper prefers `tmux-notify-jump` on your `PATH`. To override, set `TMUX_NOTIFY_JUMP_SH`

## macOS Notes

- tmux-launched processes sometimes inherit a restricted `PATH`; the wrapper adds common Homebrew paths
- In notification mode, if detached, `terminal-notifier` falls back to `-execute` where any click triggers the jump
- Use `--ui dialog` for explicit buttons on macOS
