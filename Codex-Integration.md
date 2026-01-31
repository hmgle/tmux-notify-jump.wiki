# Codex Integration

Use `notify-codex.sh` as your Codex `notify` hook; it triggers on `agent-turn-complete` and calls `tmux-notify-jump`.

## Configure

`~/.codex/config.toml`:

```toml
notify = ["/path/to/notify-codex.sh"]
```

Notes:

- `notify` must be **top-level** (before any `[table]` / `[[array-of-tables]]` sections), otherwise TOML scoping will place it under the last table.
- Run Codex inside tmux so `TMUX_PANE` is available.

If you installed via `./install.sh`, you can auto-configure with:

```bash
./install.sh --prefix "$HOME/.local" --symlink --configure-codex
```

## How it works

- Codex passes a JSON payload as `$1` (either a JSON string or a path to a JSON file).
- The wrapper extracts the event type and message summary via `jq`.
- It uses `TMUX_PANE` to find the current pane and calls `tmux-notify-jump --detach` so it won’t block.

## Requirements

- `jq` (otherwise wrapper no-ops)
- `tmux`
- Platform dependencies (see [Installation](Installation))

## Environment variables

| Variable | Description | Default |
| --- | --- | --- |
| `CODEX_NOTIFY_TIMEOUT_MS` | Notification timeout in ms | `0` |
| `CODEX_NOTIFY_MAX_TITLE` | Max title length | `80` |
| `CODEX_NOTIFY_MAX_BODY` | Max body length | `200` |
| `CODEX_NOTIFY_QUIET` | Suppress output (`1` = yes) | `1` |
| `CODEX_NOTIFY_DEBUG` | Enable debug logging | `0` |
| `CODEX_NOTIFY_DEBUG_LOG` | Debug log path | `~/.codex/log/notify-codex.log` |
| `TMUX_NOTIFY_JUMP_SH` | Override jump command | (auto) |

See [Troubleshooting](Troubleshooting) if notifications don’t appear or click-to-jump doesn’t work.
