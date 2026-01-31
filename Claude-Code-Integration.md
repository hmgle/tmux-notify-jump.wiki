# Claude Code Integration

Use `notify-claude-code.sh` as a Claude Code hook command; it reads JSON from stdin and calls `tmux-notify-jump`.

## Configure

Example `~/.claude/settings.json`:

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

If you installed via `./install.sh`, you can auto-configure with:

```bash
./install.sh --prefix "$HOME/.local" --symlink --configure-claude
```

## How it works

- Claude Code passes a JSON payload via stdin.
- The wrapper uses `jq` to read the hook event name and notification type.
- It uses `TMUX_PANE` to find the current pane and calls `tmux-notify-jump --detach`.

## Requirements

- `jq` (otherwise wrapper no-ops)
- `tmux`
- Platform dependencies (see [Installation](Installation))

## Environment variables

| Variable | Description | Default |
| --- | --- | --- |
| `CLAUDE_NOTIFY_TIMEOUT_MS` | Notification timeout in ms | `0` |
| `CLAUDE_NOTIFY_MAX_TITLE` | Max title length | `80` |
| `CLAUDE_NOTIFY_MAX_BODY` | Max body length | `200` |
| `CLAUDE_NOTIFY_QUIET` | Suppress output (`1` = yes) | `1` |
| `CLAUDE_NOTIFY_DEBUG` | Enable debug logging | `0` |
| `CLAUDE_NOTIFY_DEBUG_LOG` | Debug log path | `~/.claude/log/notify-claude-code.log` |
| `TMUX_NOTIFY_JUMP_SH` | Override jump command | (auto) |

See [Troubleshooting](Troubleshooting) if notifications don’t appear or click-to-jump doesn’t work.
