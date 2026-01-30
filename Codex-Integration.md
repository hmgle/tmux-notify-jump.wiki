# Codex CLI Integration

Use `notify-tmux.sh` as your Codex CLI notify hook to receive desktop notifications when tasks complete.

## Configuration

Add the following to your Codex configuration file at `~/.codex/config.toml`:

```toml
notify = ["/path/to/notify-tmux.sh"]
```

Replace `/path/to/` with the actual path to your tmux-notify-jump installation.

## How It Works

1. Codex CLI triggers the notify hook when an event occurs
2. The wrapper script parses the JSON payload passed as `$1` (either a JSON string or a path to a JSON file)
3. It extracts event information and sends a notification via `tmux-notify-jump.sh`
4. Clicking "Jump" focuses your terminal and switches to the originating tmux pane

## Requirements

- Run Codex inside a tmux session (so `TMUX_PANE` is available)
- `jq` must be installed for JSON parsing

## Environment Variables

| Variable                  | Description                | Default                        |
| ------------------------- | -------------------------- | ------------------------------ |
| `CODEX_NOTIFY_TIMEOUT_MS` | Notification timeout in ms | `0` (sticky)                   |
| `CODEX_NOTIFY_MAX_TITLE`  | Max title length           | `80`                           |
| `CODEX_NOTIFY_MAX_BODY`   | Max body length            | `200`                          |
| `CODEX_NOTIFY_QUIET`      | Suppress output (1=yes)    | `1`                            |
| `CODEX_NOTIFY_DEBUG`      | Enable debug logging       | `0`                            |
| `CODEX_NOTIFY_DEBUG_LOG`  | Debug log file path        | `~/.codex/log/notify-tmux.log` |
| `TMUX_NOTIFY_JUMP_SH`     | Path to main script        | (auto-detect)                  |

## Usage Notes

- The wrapper uses `--detach` mode by default to avoid blocking on `notify-send --wait`
- Default timeout is `0` (sticky notification) so it stays until you click an action
- The notification title includes the event type and last assistant message summary
