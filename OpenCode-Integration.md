# OpenCode Integration

Use `opencode-plugin/tmux-notify-jump.ts` to forward OpenCode events to `notify-opencode.sh`. The shell wrapper filters events, resolves the tmux pane, applies shared notification policy, and calls `tmux-notify-jump`.

## Configuration

Recommended:

```bash
./install.sh --prefix "$HOME/.local" --symlink --configure-opencode
```

This installs the shell scripts under `$HOME/.local/bin` and installs the plugin at:

```text
~/.config/opencode/plugins/tmux-notify-jump.ts
```

Make sure the selected `bin` directory is already on `PATH`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

The installer does not edit shell startup files or modify `PATH` automatically.

For manual installation:

```bash
mkdir -p "$HOME/.config/opencode/plugins"
cp opencode-plugin/tmux-notify-jump.ts "$HOME/.config/opencode/plugins/"

# Also install notify-opencode.sh, tmux-notify-jump, the shared library,
# and the platform scripts together in a directory on PATH.
```

Use `--opencode-plugin-path <directory>` to choose a different plugin directory. Existing plugin files are backed up with a timestamp before replacement.

## Event flow

1. OpenCode invokes the TypeScript plugin's `event` handler.
2. The plugin ignores events outside its supported set.
3. For `session.idle`, it skips sub-agent sessions and tries to fetch the last assistant message.
4. For `permission.asked`, it extracts the permission message when available.
5. It sends normalized JSON to `notify-opencode.sh` on stdin.
6. The wrapper applies filtering, UI/timeout routing, tmux targeting, SSH suppression, and fallback policy.
7. Clicking Jump focuses the selected terminal and switches an ordinary tmux client to the target pane.

Plugin errors are caught so a missing bridge command or transient API failure does not crash OpenCode.

## Supported events

| `event_type` | Default | Notification |
| --- | --- | --- |
| `session.idle` | enabled | Session is waiting; body uses the fetched assistant message or `Waiting for input` |
| `permission.asked` | enabled | Permission is required; body uses the event message or `Awaiting permission` |
| `session.error` | disabled | Body uses `.properties.error`, then `.message`, then a fallback |
| `session.created` | disabled | Body uses `.properties.sessionID` or a fallback |
| `session.deleted` | disabled | Body uses `.properties.reason`, then `.properties.sessionID`, then a fallback |
| `permission.replied` | disabled | Permission response was sent |
| `tool.execute.after` | disabled | Tool execution completed; title includes `.properties.name` |

The plugin forwards all seven events, but the wrapper enables only `session.idle` and `permission.asked` unless filtering variables override the default.

## Requirements

- OpenCode plugin support with plugins loaded from its configured plugin directory
- `jq`; without it, the wrapper exits successfully without notifying
- `notify-opencode.sh`, `tmux-notify-jump`, the shared library, and platform scripts installed together or otherwise resolvable
- OpenCode running inside tmux for exact originating-pane targeting

On macOS, the wrapper adds `/opt/homebrew/bin` and `/usr/local/bin` to a restricted hook `PATH`.

## Event filtering

| Variable | Description | Default |
| --- | --- | --- |
| `OPENCODE_NOTIFY_EVENTS` | Event whitelist; `*` enables all supported events | `session.idle,permission.asked` |
| `OPENCODE_NOTIFY_EXCLUDE_EVENTS` | Event blacklist; `*` disables all | empty |
| `OPENCODE_NOTIFY_SHOW_EVENT_TYPE` | Include `[event_type]` in the title | `1` |

The blacklist takes precedence over the whitelist. An empty whitelist uses the default list.

Example:

```bash
OPENCODE_NOTIFY_EVENTS="session.idle,permission.asked,session.error"
OPENCODE_NOTIFY_EXCLUDE_EVENTS="session.idle"
```

## Wrapper environment variables

| Variable | Description | Default |
| --- | --- | --- |
| `OPENCODE_NOTIFY_TIMEOUT_MS` | Default notification timeout in milliseconds | `0` |
| `OPENCODE_NOTIFY_MAX_TITLE` | Maximum title length | `80` |
| `OPENCODE_NOTIFY_MAX_BODY` | Maximum body length | `200` |
| `OPENCODE_NOTIFY_QUIET` | Suppress wrapper output | `1` |
| `OPENCODE_NOTIFY_DEBUG` | Enable wrapper diagnostics | `0` |
| `OPENCODE_NOTIFY_DEBUG_LOG` | Diagnostic log path | `~/.config/opencode/log/notify-opencode.log` |
| `OPENCODE_NOTIFY_FALLBACK_TARGET` | Use the most recently active ordinary tmux client pane when context is missing | `0` |
| `OPENCODE_NOTIFY_FOCUS_ONLY_FALLBACK` | Use focus-only mode when no target exists | `1` |
| `OPENCODE_NOTIFY_UI` | Wrapper-level `notification` or `dialog` override | falls back to `TMUX_NOTIFY_UI` |
| `TMUX_NOTIFY_JUMP_SH` | Override the main notification command | co-located/`PATH` auto-detection |

## Plugin environment variables

| Variable | Description | Default |
| --- | --- | --- |
| `OPENCODE_NOTIFY_CMD` | Bridge command spawned by the TypeScript plugin | `notify-opencode.sh` on `PATH` |

Set an absolute path if OpenCode cannot resolve commands from your normal shell `PATH`:

```bash
export OPENCODE_NOTIFY_CMD="$HOME/.local/bin/notify-opencode.sh"
```

## UI and timeout routing

Per-event routing overrides the wrapper default:

```bash
OPENCODE_NOTIFY_UI_BY_EVENT="session.idle:notification,permission.asked:dialog"
OPENCODE_NOTIFY_TIMEOUT_MS_BY_EVENT="session.idle:10000,permission.asked:0"
```

The priority is:

1. `OPENCODE_NOTIFY_UI_BY_EVENT` / `OPENCODE_NOTIFY_TIMEOUT_MS_BY_EVENT`
2. `OPENCODE_NOTIFY_UI` / `OPENCODE_NOTIFY_TIMEOUT_MS`
3. `TMUX_NOTIFY_UI` / `TMUX_NOTIFY_TIMEOUT`
4. Built-in notification defaults

Mapped UI values must be `notification` or `dialog`; timeout values must be non-negative integer milliseconds. Invalid mapped values are ignored and recorded when debug logging is enabled.

## tmux targeting and client selection

The wrapper normally uses `TMUX_PANE` from the OpenCode process. If that is unavailable, set:

```bash
OPENCODE_NOTIFY_FALLBACK_TARGET=1
```

This selects the pane of the most recently active ordinary tmux client. It never selects a control-mode client.

When the notification is clicked, the main command chooses the destination terminal client in this order:

1. The propagated sender TTY, when it still identifies an ordinary client.
2. The most recently active ordinary client already viewing the target session.
3. The server's sole ordinary client when `TMUX_NOTIFY_UNATTACHED_FALLBACK=single`.

Set `TMUX_NOTIFY_UNATTACHED_FALLBACK=none` to disable the sole-client fallback. The jump is refused instead of guessing when zero or multiple unmatched ordinary clients exist.

If no tmux target can be resolved, focus-only fallback is enabled by default. Disable it with:

```bash
OPENCODE_NOTIFY_FOCUS_ONLY_FALLBACK=0
```

## Remote SSH sessions

The wrapper suppresses notifications by default if any ordinary client in the current tmux session appears to be attached through SSH. This avoids sending local desktop notifications for remote OpenCode work.

Allow them explicitly:

```bash
TMUX_NOTIFY_REMOTE=1
```

## Dialog and macOS behavior

Use dialog mode for a modal Jump/Dismiss prompt:

```bash
OPENCODE_NOTIFY_UI=dialog
```

Linux dialog mode requires `zenity`, `kdialog`, or `yad`. macOS uses `osascript`.

In detached macOS notification mode, `terminal-notifier` may use its `-execute` callback path, where any notification click triggers Jump and there is no separate Dismiss action. Use dialog mode for explicit buttons.

## Debugging

```bash
OPENCODE_NOTIFY_DEBUG=1
```

Diagnostics default to:

```text
~/.config/opencode/log/notify-opencode.log
```

Common reasons for a successful no-op include missing `jq`, invalid JSON, an event disabled by filtering, remote SSH suppression, a missing bridge/main command, or no target with focus-only fallback disabled. See [Troubleshooting](Troubleshooting) for shared diagnostics.
