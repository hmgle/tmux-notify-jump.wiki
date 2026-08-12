# Kimi Code CLI Integration

Use `notify-kimi-code.sh` as a Kimi Code CLI hook adapter. Kimi sends hook JSON on stdin; the wrapper turns it into a notification while preserving tmux targeting and fallback behavior.

## Configuration

Recommended:

```bash
./install.sh --prefix "$HOME/.local" --symlink --configure-kimi
```

The default configuration path is `~/.kimi-code/config.toml`. To configure hooks manually:

```toml
[[hooks]]
event = "Stop"
command = "/path/to/notify-kimi-code.sh"

[[hooks]]
event = "PermissionRequest"
command = "/path/to/notify-kimi-code.sh"

[[hooks]]
event = "StopFailure"
command = "/path/to/notify-kimi-code.sh"

[[hooks]]
event = "Notification"
command = "/path/to/notify-kimi-code.sh"
```

## Default events

| Hook event | Purpose | Body source |
| --- | --- | --- |
| `Stop` | Agent response completed | Static jump/focus prompt |
| `PermissionRequest` | Tool approval is required | `.action`, otherwise `.tool_name` |
| `StopFailure` | Agent turn failed | `.error_message`, otherwise `.error_type` |
| `Notification` | Background-task update | `.body`, `.message`, or `.notification_type` |

## Requirements

- `jq`; without it the wrapper exits successfully without notifying
- Kimi should run inside tmux for exact originating-pane targeting
- `notify-kimi-code.sh`, `tmux-notify-jump`, and the shared library should be installed together or otherwise resolvable

If no tmux target is available, focus-only fallback is enabled by default.

## Event filtering

| Variable | Description | Default |
| --- | --- | --- |
| `KIMI_NOTIFY_EVENTS` | Hook-event whitelist; `*` enables all | `Stop,PermissionRequest,StopFailure,Notification` |
| `KIMI_NOTIFY_EXCLUDE_EVENTS` | Hook-event blacklist; `*` disables all | empty |
| `KIMI_NOTIFY_TYPES` | `Notification.notification_type` whitelist | `*` |
| `KIMI_NOTIFY_EXCLUDE_TYPES` | Notification-type blacklist | empty |
| `KIMI_NOTIFY_SHOW_EVENT_TYPE` | Include `[event/type]` in the title | `1` |

## Environment variables

| Variable | Description | Default |
| --- | --- | --- |
| `KIMI_NOTIFY_TIMEOUT_MS` | Default timeout in milliseconds | `0` |
| `KIMI_NOTIFY_MAX_TITLE` | Maximum title length | `80` |
| `KIMI_NOTIFY_MAX_BODY` | Maximum body length | `200` |
| `KIMI_NOTIFY_QUIET` | Suppress wrapper output | `1` |
| `KIMI_NOTIFY_DEBUG` | Enable wrapper logging | `0` |
| `KIMI_NOTIFY_DEBUG_LOG` | Debug-log path | `$KIMI_CODE_HOME/logs/notify-kimi-code.log` |
| `KIMI_NOTIFY_FALLBACK_TARGET` | Use the most recently active tmux pane when hook context is missing | `0` |
| `KIMI_NOTIFY_FOCUS_ONLY_FALLBACK` | Use focus-only mode when no tmux target exists | `1` |
| `KIMI_NOTIFY_UI` | Wrapper-level `notification` or `dialog` override | falls back to `TMUX_NOTIFY_UI` |
| `TMUX_NOTIFY_JUMP_SH` | Override the main command | auto-detect |

`KIMI_CODE_HOME` defaults to `~/.kimi-code` for the debug-log location.

## UI and timeout routing

For `Notification` events, subtype routing has highest priority, followed by event routing and the wrapper default:

```bash
KIMI_NOTIFY_UI_BY_TYPE="task.completed:notification,task.failed:dialog"
KIMI_NOTIFY_TIMEOUT_MS_BY_TYPE="task.completed:10000,task.failed:0"

KIMI_NOTIFY_UI_BY_EVENT="Stop:notification,PermissionRequest:dialog"
KIMI_NOTIFY_TIMEOUT_MS_BY_EVENT="Stop:5000,PermissionRequest:0"
```

The full priority is:

1. `KIMI_NOTIFY_*_BY_TYPE` for `Notification.notification_type`
2. `KIMI_NOTIFY_*_BY_EVENT` for `hook_event_name`
3. `KIMI_NOTIFY_UI` / `KIMI_NOTIFY_TIMEOUT_MS`
4. Shared `TMUX_NOTIFY_UI` / `TMUX_NOTIFY_TIMEOUT`

Invalid mapped values are ignored and recorded when debug logging is enabled.

## Shared wrapper behavior

- The wrapper uses `--detach`, a default timeout of `0`, and quiet output.
- If hook context lacks a target, set `KIMI_NOTIFY_FALLBACK_TARGET=1` to use the most recently active ordinary tmux client pane.
- If no tmux target can be used, disable the default focus-only fallback with `KIMI_NOTIFY_FOCUS_ONLY_FALLBACK=0`.
- Notifications are suppressed when any ordinary client in the current tmux session appears to be attached through SSH. Set `TMUX_NOTIFY_REMOTE=1` to allow them.
- On macOS the wrapper adds common Homebrew locations to a restricted hook `PATH`.
