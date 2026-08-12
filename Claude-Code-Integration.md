# Claude Code Integration

Use `notify-claude-code.sh` as a Claude Code hook to receive desktop notifications when Claude needs your attention.

## Configuration

Add the following to your Claude Code settings at `~/.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "/path/to/notify-claude-code.sh" }
        ]
      }
    ],
    "Notification": [
      {
        "matcher": "permission_prompt|idle_prompt",
        "hooks": [
          { "type": "command", "command": "/path/to/notify-claude-code.sh" }
        ]
      }
    ]
  }
}
```

Replace `/path/to/` with the actual path to your tmux-notify-jump installation.

Or use the installer:

```bash
./install.sh --prefix "$HOME/.local" --symlink --configure-claude
```

This creates a timestamped `settings.json.bak.*` before editing (requires `python3`).

## Supported Event Types

| Event                | Notification Type    | Description                        |
| -------------------- | -------------------- | ---------------------------------- |
| `Stop`               | -                    | Claude has finished responding     |
| `Notification`       | `permission_prompt`  | Claude needs permission to proceed |
| `Notification`       | `idle_prompt`        | Claude is waiting for user input   |
| `Notification`       | `auth_success`       | Authentication succeeded           |
| `Notification`       | `elicitation_dialog` | Claude is showing a dialog         |
| `PostToolUseFailure` | -                    | A tool use failed                  |
| `SessionStart`       | -                    | A new session started              |
| `SessionEnd`         | -                    | A session ended                    |

## How It Works

1. Claude Code triggers the hook and passes JSON via stdin
2. The wrapper script parses the JSON payload using `jq`
3. It determines the event type and creates an appropriate notification
4. Clicking "Jump" focuses your terminal and switches to the originating tmux pane

## Requirements

- Run Claude Code inside a tmux session (so `TMUX_PANE` is available)
- `jq` must be installed for JSON parsing
  - On macOS, tmux-launched processes sometimes inherit a restricted `PATH`; the wrapper adds common Homebrew paths (`/opt/homebrew/bin:/usr/local/bin`)

## Event Filtering

Optional event filtering (comma-separated lists; `*` = all):

| Variable                        | Description                               | Default                                |
| ------------------------------- | ----------------------------------------- | -------------------------------------- |
| `CLAUDE_NOTIFY_EVENTS`          | Hook event whitelist                      | `Stop,Notification,PostToolUseFailure` |
| `CLAUDE_NOTIFY_EXCLUDE_EVENTS`  | Hook event blacklist (set `*` to disable) | (empty)                                |
| `CLAUDE_NOTIFY_TYPES`           | `notification_type` whitelist             | `permission_prompt,idle_prompt`        |
| `CLAUDE_NOTIFY_EXCLUDE_TYPES`   | `notification_type` blacklist             | (empty)                                |
| `CLAUDE_NOTIFY_SHOW_EVENT_TYPE` | Include `[event]` in title                | `1`                                    |

## Environment Variables

| Variable                            | Description                            | Default                                |
| ----------------------------------- | -------------------------------------- | -------------------------------------- |
| `CLAUDE_NOTIFY_TIMEOUT_MS`          | Notification timeout in ms             | `0` (sticky)                           |
| `CLAUDE_NOTIFY_MAX_TITLE`           | Max title length                       | `80`                                   |
| `CLAUDE_NOTIFY_MAX_BODY`            | Max body length                        | `200`                                  |
| `CLAUDE_NOTIFY_QUIET`               | Suppress output (1=yes)                | `1`                                    |
| `CLAUDE_NOTIFY_DEBUG`               | Enable debug logging                   | `0`                                    |
| `CLAUDE_NOTIFY_DEBUG_LOG`           | Debug log file path                    | `~/.claude/log/notify-claude-code.log` |
| `CLAUDE_NOTIFY_FALLBACK_TARGET`     | Fall back to most recent tmux pane     | `0`                                    |
| `CLAUDE_NOTIFY_FOCUS_ONLY_FALLBACK` | Fall back to `--focus-only` if no tmux | `1`                                    |
| `TMUX_NOTIFY_JUMP_SH`               | Path to main script                    | (auto-detect)                          |

## Dialog UI Mode

On macOS (and on Linux if you have `zenity`/`kdialog`/`yad`), set `TMUX_NOTIFY_UI=dialog` to use a modal "Jump/Dismiss" dialog that stays until clicked.

```bash
export TMUX_NOTIFY_UI=dialog
```

Or add to `~/.config/tmux-notify-jump/env`:

```bash
TMUX_NOTIFY_UI=dialog
```

## UI and Timeout Routing

You can override UI mode and timeout per notification type or hook event.

### Per-Type Routing

For `Notification` events, route by `notification_type`:

| Variable                           | Description                        | Example                                             |
| ---------------------------------- | ---------------------------------- | --------------------------------------------------- |
| `CLAUDE_NOTIFY_UI_BY_TYPE`         | UI mode per notification type      | `idle_prompt:notification,permission_prompt:dialog` |
| `CLAUDE_NOTIFY_TIMEOUT_MS_BY_TYPE` | Timeout (ms) per notification type | `idle_prompt:10000,permission_prompt:0`             |

### Per-Event Routing

Route by hook event name (applies to all events, not just `Notification`):

| Variable                            | Description                 | Example                                 |
| ----------------------------------- | --------------------------- | --------------------------------------- |
| `CLAUDE_NOTIFY_UI_BY_EVENT`         | UI mode per hook event      | `Stop:notification,Notification:dialog` |
| `CLAUDE_NOTIFY_TIMEOUT_MS_BY_EVENT` | Timeout (ms) per hook event | `Stop:5000,Notification:0`              |

### Priority Order

1. Per-type override (only for `Notification` events with a `notification_type`)
2. Per-event override
3. Default (`CLAUDE_NOTIFY_UI` / `CLAUDE_NOTIFY_TIMEOUT_MS` / `TMUX_NOTIFY_UI` / `TMUX_NOTIFY_TIMEOUT`)

### Example

Use dialog for most notifications, but use lightweight notification for `idle_prompt` with a 10-second timeout:

```bash
TMUX_NOTIFY_UI=dialog
CLAUDE_NOTIFY_UI_BY_TYPE="idle_prompt:notification"
CLAUDE_NOTIFY_TIMEOUT_MS_BY_TYPE="idle_prompt:10000"
```

## Usage Notes

- The wrapper uses `--detach` mode by default to avoid blocking on `notify-send --wait`
- Default timeout is `0` (sticky notification) so it stays until you click an action
- Unlike Codex CLI which passes JSON as `$1`, Claude Code passes JSON via stdin
- If Claude hooks run without tmux env but a tmux server is running, set `CLAUDE_NOTIFY_FALLBACK_TARGET=1`
- If tmux isn't available/running, the wrapper falls back to `--focus-only` by default
- Notifications are suppressed if any ordinary client in the current tmux session appears to be attached through SSH; set `TMUX_NOTIFY_REMOTE=1` to allow them
- The wrapper prefers `tmux-notify-jump` on your `PATH`. To override, set `TMUX_NOTIFY_JUMP_SH`

## macOS Notes

- tmux-launched processes sometimes inherit a restricted `PATH`; the wrapper adds common Homebrew paths
- In notification mode, if detached, `terminal-notifier` falls back to `-execute` where any click triggers the jump
- Use `--ui dialog` for explicit buttons on macOS
