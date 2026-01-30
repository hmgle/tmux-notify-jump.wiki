# Claude Code Integration

Use `notify-claude.sh` as a Claude Code hook to receive desktop notifications when Claude needs your attention.

## Configuration

Add the following to your Claude Code settings at `~/.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [{ "type": "command", "command": "/path/to/notify-claude.sh" }]
      }
    ],
    "Notification": [
      {
        "matcher": "permission_prompt|idle_prompt",
        "hooks": [{ "type": "command", "command": "/path/to/notify-claude.sh" }]
      }
    ]
  }
}
```

Replace `/path/to/` with the actual path to your tmux-notify-jump installation.

## Supported Event Types

| Event          | Notification Type   | Description                        |
| -------------- | ------------------- | ---------------------------------- |
| `Stop`         | -                   | Claude has finished responding     |
| `Notification` | `permission_prompt` | Claude needs permission to proceed |
| `Notification` | `idle_prompt`       | Claude is waiting for user input   |

## How It Works

1. Claude Code triggers the hook and passes JSON via stdin
2. The wrapper script parses the JSON payload using `jq`
3. It determines the event type and creates an appropriate notification
4. Clicking "Jump" focuses your terminal and switches to the originating tmux pane

## Requirements

- Run Claude Code inside a tmux session (so `TMUX_PANE` is available)
- `jq` must be installed for JSON parsing

## Environment Variables

| Variable                   | Description                | Default                           |
| -------------------------- | -------------------------- | --------------------------------- |
| `CLAUDE_NOTIFY_TIMEOUT_MS` | Notification timeout in ms | `0` (sticky)                      |
| `CLAUDE_NOTIFY_MAX_TITLE`  | Max title length           | `80`                              |
| `CLAUDE_NOTIFY_MAX_BODY`   | Max body length            | `200`                             |
| `CLAUDE_NOTIFY_QUIET`      | Suppress output (1=yes)    | `1`                               |
| `CLAUDE_NOTIFY_DEBUG`      | Enable debug logging       | `0`                               |
| `CLAUDE_NOTIFY_DEBUG_LOG`  | Debug log file path        | `~/.claude/log/notify-claude.log` |
| `TMUX_NOTIFY_JUMP_SH`      | Path to main script        | (auto-detect)                     |

## Usage Notes

- The wrapper uses `--detach` mode by default to avoid blocking on `notify-send --wait`
- Default timeout is `0` (sticky notification) so it stays until you click an action
- Unlike Codex CLI which passes JSON as `$1`, Claude Code passes JSON via stdin
