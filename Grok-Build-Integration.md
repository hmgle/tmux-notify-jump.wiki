# Grok Build Integration

Use `notify-grok.sh` as a native Grok Build hook adapter. Grok sends hook payloads as camelCase JSON on stdin; the wrapper turns selected lifecycle events into desktop notifications while preserving tmux targeting, focus-only fallback, SSH suppression, and the shared click-to-jump behavior.

## Configuration

Recommended installation:

```bash
./install.sh --prefix "$HOME/.local" --symlink --configure-grok
```

The installer writes `tmux-notify-jump.json` under `$GROK_HOME/hooks`, or `~/.grok/hooks` when `GROK_HOME` is unset. Override the destination with `--grok-hooks-path`:

```bash
./install.sh --prefix "$HOME/.local" --symlink \
  --configure-grok --grok-hooks-path "$HOME/.config/grok/hooks"
```

To configure the hook manually, create `~/.grok/hooks/tmux-notify-jump.json`:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "/path/to/notify-grok.sh" }
        ]
      }
    ],
    "Notification": [
      {
        "matcher": "permission_prompt|idle_prompt",
        "hooks": [
          { "type": "command", "command": "/path/to/notify-grok.sh" }
        ]
      }
    ],
    "PostToolUseFailure": [
      {
        "hooks": [
          { "type": "command", "command": "/path/to/notify-grok.sh" }
        ]
      }
    ]
  }
}
```

Global hooks are trusted automatically. Project hooks under `.grok/hooks` require `/hooks-trust` or launching Grok with `--trust`.

## Event flow

1. Grok invokes the configured command and sends one JSON event on stdin.
2. `notify-grok.sh` validates the JSON and applies event/type filters.
3. It resolves the originating tmux pane, or uses the configured fallback behavior.
4. It invokes `tmux-notify-jump` in detached mode.
5. Clicking Jump focuses the terminal and switches an ordinary tmux client to the target pane.

The wrapper is passive and fail-open: it does not emit blocking hook decisions, and malformed input, missing `jq`, filtering, or notification failures do not block Grok.

## Default events

| Grok event | Default | Notification |
| --- | --- | --- |
| `stop` | enabled when `reason=end_turn` | Response completed; click to jump/focus |
| `notification` | enabled for `permission_prompt` and `idle_prompt` | Permission or user-input attention |
| `post_tool_use_failure` | enabled | Failed tool name and error details |

Grok also emits `stop` at session shutdown. The wrapper ignores `channel_closed`, `shutdown`, missing reasons, and other non-`end_turn` values to avoid duplicate completion notifications.

## Native payload fields

Grok's native hook envelope uses camelCase keys, unlike Claude's compatibility payload:

| Field | Used by wrapper |
| --- | --- |
| `hookEventName` | Event selector (`stop`, `notification`, `post_tool_use_failure`) |
| `reason` | Stop completion guard; must be `end_turn` |
| `notificationType` | Notification subtype matcher |
| `message` / `body` | Notification body |
| `toolName` | Failed-tool title |
| `error` / `errorDetails` | Failed-tool body |

Grok can load Claude settings through its compatibility layer, but do not register both the Claude wrapper and native Grok wrapper for the same events or notifications will be duplicated.

## Event filtering

| Variable | Description | Default |
| --- | --- | --- |
| `GROK_NOTIFY_EVENTS` | Event whitelist; `*` enables all | `stop,notification,post_tool_use_failure` |
| `GROK_NOTIFY_EXCLUDE_EVENTS` | Event blacklist; `*` disables all | empty |
| `GROK_NOTIFY_TYPES` | `notificationType` whitelist | `permission_prompt,idle_prompt` |
| `GROK_NOTIFY_EXCLUDE_TYPES` | Notification-type blacklist | empty |
| `GROK_NOTIFY_SHOW_EVENT_TYPE` | Include `[event]` in the title | `1` |

The blacklist takes precedence over the whitelist. An empty whitelist uses the default list.

## Environment variables

| Variable | Description | Default |
| --- | --- | --- |
| `GROK_NOTIFY_TIMEOUT_MS` | Default notification timeout in milliseconds | `0` |
| `GROK_NOTIFY_MAX_TITLE` | Maximum title length | `80` |
| `GROK_NOTIFY_MAX_BODY` | Maximum body length | `200` |
| `GROK_NOTIFY_QUIET` | Suppress wrapper output | `1` |
| `GROK_NOTIFY_DEBUG` | Enable wrapper logging | `0` |
| `GROK_NOTIFY_DEBUG_LOG` | Debug-log path | `$GROK_HOME/logs/notify-grok.log` or `~/.grok/logs/notify-grok.log` |
| `GROK_NOTIFY_FALLBACK_TARGET` | Use the most recently active tmux pane when hook context is missing | `0` |
| `GROK_NOTIFY_FOCUS_ONLY_FALLBACK` | Use focus-only mode when no tmux target exists | `1` |
| `GROK_NOTIFY_UI` | Wrapper-level `notification` or `dialog` override | falls back to `TMUX_NOTIFY_UI` |
| `TMUX_NOTIFY_JUMP_SH` | Override the main command | auto-detect |

The wrapper also consumes shared variables such as `TMUX_NOTIFY_REMOTE`, `TMUX_NOTIFY_CONFIG`, and `TMUX_NOTIFY_TMUX_SOCKET`.

## Verification and troubleshooting

Confirm that Grok discovered the generated hook:

```bash
grok inspect --json | jq '.hooks[] | select(.target | endswith("notify-grok.sh"))'
```

You should see `stop`, `notification`, and `post_tool_use_failure` entries. Run `/hooks` inside Grok to inspect the loaded source and matcher.

Common successful no-op causes are missing `jq`, invalid JSON, a filtered event, remote SSH suppression, no tmux target with focus fallback disabled, or a missing `tmux-notify-jump` command. Enable diagnostics with:

```bash
GROK_NOTIFY_DEBUG=1 grok
```

Run Grok inside tmux so `TMUX_PANE` identifies the originating pane. If hook context is unavailable but a tmux server is running, set `GROK_NOTIFY_FALLBACK_TARGET=1`. To disable the default focus-only behavior, set `GROK_NOTIFY_FOCUS_ONLY_FALLBACK=0`.

See the [official Grok Build Hooks documentation](https://docs.x.ai/build/features/hooks) for the complete hook event contract.
