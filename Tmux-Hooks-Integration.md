# tmux Hooks Integration

Use `tmux-notify-jump-hook.sh` from tmux's native hook system to turn bell, activity, and pane events into clickable notifications.

## Configuration

Add hooks to `~/.tmux.conf`:

```tmux
# Notify when a bell or activity occurs in any window.
set-hook -g alert-bell     "run-shell -b 'tmux-notify-jump-hook.sh --event alert-bell --pane-id #{hook_pane} --tmux-socket \"#{socket_path}\" --timeout 0'"
set-hook -g alert-activity "run-shell -b 'tmux-notify-jump-hook.sh --event alert-activity --pane-id #{hook_pane} --tmux-socket \"#{socket_path}\" --timeout 0'"

# Notify when a pane command exits.
set-hook -g pane-exited "run-shell -b 'tmux-notify-jump-hook.sh --event pane-exited --pane-id #{hook_pane} --tmux-socket \"#{socket_path}\"'"
```

Reload the configuration:

```bash
tmux source-file ~/.tmux.conf
```

## Why pane IDs are recommended

`#{hook_pane}` expands to a pane ID such as `%1`. Pane IDs remain unambiguous while window indexes and names can change. The adapter resolves the ID to its current session, window, and pane at click time.

For `pane-exited`, the destination must still exist when clicked. Consider `set -g remain-on-exit on` if jumping back to exited panes is important.

## Adapter behavior

The adapter:

1. Validates that `--pane-id` is a `%<number>` pane ID.
2. Builds a title from `--event` and a body from the pane target, window name, and pane title.
3. Looks for an ordinary tmux client currently showing the hook pane and forwards its TTY/PID when found.
4. Pins commands to the supplied tmux socket.
5. Adds `--detach` unless it was supplied already, the command is a dry run, or `--ui dialog` was explicitly requested.
6. Forwards all other options to `tmux-notify-jump`.

You can override the generated title or body:

```tmux
set-hook -g alert-bell "run-shell -b 'tmux-notify-jump-hook.sh --event alert-bell --pane-id #{hook_pane} --title \"Build needs attention\" --timeout 0'"
```

## Multiple tmux servers

Always pass the originating socket when more than one server may be running:

```tmux
--tmux-socket "#{socket_path}"
```

The same value can be provided through `TMUX_NOTIFY_TMUX_SOCKET`, but expanding `#{socket_path}` in the hook is the most direct association.

## Multi-client behavior

When several terminals are attached, the adapter tries to propagate the TTY and PID of the client showing `#{hook_pane}`. The main command uses that client first; otherwise it chooses an ordinary client already viewing the destination session. See [Usage](Usage#tmux-client-selection) for the full selection policy.

Control-mode clients are never selected as visible terminal destinations.
