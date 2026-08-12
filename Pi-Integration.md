# Pi Integration

Pi uses TypeScript extensions rather than shell-command hooks. `pi-extension/tmux-notify-jump.ts` forwards lifecycle events as JSON on stdin to `notify-pi.sh`, which performs filtering, tmux resolution, remote-session suppression, and notification routing.

## Configuration

Recommended:

```bash
./install.sh --prefix "$HOME/.local" --symlink --configure-pi
```

Manual installation:

```bash
mkdir -p "$HOME/.pi/agent/extensions"
cp pi-extension/tmux-notify-jump.ts "$HOME/.pi/agent/extensions/"
# Also ensure notify-pi.sh is installed and on PATH.
```

## Events

| Event | Default | Meaning |
| --- | --- | --- |
| `agent_settled` | enabled | Pi is fully idle with no retry, compaction, or queued follow-up remaining |
| `agent_end` | disabled | An agent run ended |
| `turn_end` | disabled | A turn ended |

`agent_settled` is the default because it represents the point at which Pi genuinely needs no more automatic work. Enabling several lifecycle events can produce back-to-back notifications; their titles differ, so deduplication does not merge them.

## Extension variables

| Variable | Description | Default |
| --- | --- | --- |
| `PI_NOTIFY_CMD` | Command that receives event JSON | `notify-pi.sh` on `PATH` |
| `PI_NOTIFY_HEADLESS` | Also notify in print (`-p`) and JSON event-stream modes | `0` |
| `PI_NOTIFY_DEBUG` | Enable extension and wrapper diagnostics | `0` |
| `PI_NOTIFY_DEBUG_LOG` | Shared diagnostic log | `~/.pi/agent/logs/notify-pi.log` |

TUI and RPC/editor-driven modes report a UI and notify normally. Set `PI_NOTIFY_HEADLESS=1` for modes without a UI.

## Wrapper filtering and routing

| Variable | Description | Default |
| --- | --- | --- |
| `PI_NOTIFY_EVENTS` | Event whitelist; `*` enables all | `agent_settled` |
| `PI_NOTIFY_EXCLUDE_EVENTS` | Event blacklist; `*` disables all | empty |
| `PI_NOTIFY_SHOW_EVENT_TYPE` | Include `[event]` in the title | `1` |
| `PI_NOTIFY_TIMEOUT_MS` | Default timeout in milliseconds | `0` |
| `PI_NOTIFY_UI` | Wrapper-level UI override | falls back to `TMUX_NOTIFY_UI` |
| `PI_NOTIFY_UI_BY_EVENT` | Per-event UI map | empty |
| `PI_NOTIFY_TIMEOUT_MS_BY_EVENT` | Per-event timeout map | empty |

Example:

```bash
PI_NOTIFY_EVENTS="agent_settled,agent_end"
PI_NOTIFY_UI_BY_EVENT="agent_settled:notification,agent_end:dialog"
PI_NOTIFY_TIMEOUT_MS_BY_EVENT="agent_settled:10000,agent_end:0"
```

Per-event values override `PI_NOTIFY_UI` and `PI_NOTIFY_TIMEOUT_MS`, which in turn fall back to shared `TMUX_NOTIFY_*` values.

## Other wrapper variables

| Variable | Description | Default |
| --- | --- | --- |
| `PI_NOTIFY_MAX_TITLE` | Maximum title length | `80` |
| `PI_NOTIFY_MAX_BODY` | Maximum body length | `200` |
| `PI_NOTIFY_QUIET` | Suppress wrapper output | `1` |
| `PI_NOTIFY_FALLBACK_TARGET` | Use the most recently active tmux pane when context is missing | `0` |
| `PI_NOTIFY_FOCUS_ONLY_FALLBACK` | Use focus-only mode when no target exists | `1` |
| `TMUX_NOTIFY_JUMP_SH` | Override the main command | auto-detect |

## Requirements and behavior

- The wrapper requires `jq`; without it, it exits successfully without notifying.
- Run Pi inside tmux for exact originating-pane targeting.
- Set `PI_NOTIFY_FALLBACK_TARGET=1` if extension context lacks tmux state but an existing tmux client should be used.
- Set `PI_NOTIFY_FOCUS_ONLY_FALLBACK=0` to disable the default focus-only behavior when no target exists.
- Notifications are suppressed when any ordinary client in the current tmux session appears to be attached through SSH. Set `TMUX_NOTIFY_REMOTE=1` to allow them.
- On macOS, common Homebrew paths are added for extension-spawned commands.
