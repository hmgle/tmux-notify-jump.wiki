# Installation

The installer places the cross-platform entry point, shared library, platform implementations, tmux hook adapter, and all six AI-tool wrapper scripts in one `bin` directory. Integration configuration is opt-in.

## Requirements

### Linux

- `tmux` for `--target` and `--list`; optional for `--focus-only`
- `notify-send` from libnotify with action support (`-A` and `--wait`)
- X11 for window focusing. Under Wayland, notification delivery and tmux switching still work, but focusing is disabled automatically.
- Optional `xdotool` for general terminal-window activation
- Optional `awesome-client` for AwesomeWM activation when `xdotool` is unavailable
- Optional `zenity`, `kdialog`, or `yad` for dialog UI
- Optional `wezterm` plus `python3` or `jq` to activate the exact WezTerm tab/pane associated with a tmux client TTY
- Optional `python3` for Unicode-safe truncation and wrapping

### macOS

- `tmux` for `--target` and `--list`; optional for `--focus-only`
- `terminal-notifier` (`brew install terminal-notifier`)
- `osascript` (built in)

### Integration wrappers

`notify-codex.sh`, `notify-claude-code.sh`, `notify-kimi-code.sh`, `notify-grok.sh`, `notify-opencode.sh`, and `notify-pi.sh` require `jq`. A missing `jq` makes the wrapper exit successfully without notifying so it does not break the host tool.

Automatic Claude Code and Grok Build configuration also require `python3`. OpenCode and Pi require their normal TypeScript plugin/extension support.

## Recommended installation

```bash
git clone https://github.com/hmgle/tmux-notify-jump.git
cd tmux-notify-jump
./install.sh --prefix "$HOME/.local" --symlink
```

This installs symlinks in `$HOME/.local/bin` by default. Make sure that directory is on `PATH`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Use copies instead of symlinks when the checkout will not remain at the same path:

```bash
./install.sh --prefix "$HOME/.local" --copy
```

Or choose the final script directory directly:

```bash
./install.sh --bindir "$HOME/bin" --copy
```

## Configure integrations

The following flags may be combined. The installer first installs all shell scripts, then updates the requested host-tool configurations.

| Integration | Flag | Default destination |
| --- | --- | --- |
| Codex CLI | `--configure-codex` | `~/.codex/config.toml` |
| Claude Code | `--configure-claude` | `~/.claude/settings.json` |
| Kimi Code CLI | `--configure-kimi` | `~/.kimi-code/config.toml` |
| Grok Build | `--configure-grok` | `$GROK_HOME/hooks/tmux-notify-jump.json` or `~/.grok/hooks/tmux-notify-jump.json` |
| OpenCode | `--configure-opencode` | `~/.config/opencode/plugins/tmux-notify-jump.ts` |
| Pi | `--configure-pi` | `~/.pi/agent/extensions/tmux-notify-jump.ts` |

Example:

```bash
./install.sh --prefix "$HOME/.local" --symlink \
  --configure-codex \
  --configure-claude \
  --configure-kimi \
  --configure-grok
```

Configuration destinations can be overridden:

```bash
./install.sh --prefix "$HOME/.local" --symlink \
  --configure-codex --codex-config /path/to/config.toml \
  --configure-claude --claude-config /path/to/settings.json \
  --configure-kimi --kimi-config /path/to/kimi-config.toml \
  --configure-grok --grok-hooks-path /path/to/grok/hooks \
  --configure-opencode --opencode-plugin-path /path/to/opencode/plugins \
  --configure-pi --pi-extension-path /path/to/pi/extensions
```

The installer creates timestamped backups before modifying existing supported configuration files or replacing plugin/extension files. It will not overwrite an existing top-level Codex `notify` setting, a Kimi top-level `hooks` value, or incompatible Claude/Grok hook schemas; follow the printed manual instructions in those cases. Grok configuration is merged per event and is idempotent when the expected handlers already exist.

## Manual installation

Keep the shared library and platform scripts next to the cross-platform entry point:

```bash
mkdir -p "$HOME/.local/bin"

chmod +x \
  tmux-notify-jump \
  tmux-notify-jump-lib.sh \
  tmux-notify-jump-linux.sh \
  tmux-notify-jump-macos.sh \
  tmux-notify-jump-hook.sh \
  notify-codex.sh \
  notify-claude-code.sh \
  notify-kimi-code.sh \
  notify-grok.sh \
  notify-opencode.sh \
  notify-pi.sh

for file in \
  tmux-notify-jump \
  tmux-notify-jump-lib.sh \
  tmux-notify-jump-linux.sh \
  tmux-notify-jump-macos.sh \
  tmux-notify-jump-hook.sh \
  notify-codex.sh \
  notify-claude-code.sh \
  notify-kimi-code.sh \
  notify-grok.sh \
  notify-opencode.sh \
  notify-pi.sh
do
  ln -s "/path/to/tmux-notify-jump/$file" "$HOME/.local/bin/$file"
done
```

The wrapper prefers the co-located `tmux-notify-jump`, then the command on `PATH`; `TMUX_NOTIFY_JUMP_SH` can override it.

For manual OpenCode or Pi installation:

```bash
mkdir -p "$HOME/.config/opencode/plugins" "$HOME/.pi/agent/extensions"
cp opencode-plugin/tmux-notify-jump.ts "$HOME/.config/opencode/plugins/"
cp pi-extension/tmux-notify-jump.ts "$HOME/.pi/agent/extensions/"
```

## Verify

Run from inside tmux:

```bash
tmux-notify-jump --list
tmux-notify-jump --target "%1" --title "Test" --body "Click Jump"
```

Test without sending a notification or changing tmux state:

```bash
tmux-notify-jump --target "%1" --dry-run --title "Test" --body "Body"
```

Test focus-only mode outside tmux:

```bash
tmux-notify-jump --focus-only --title "Test" --body "Click to focus"
```

## Upgrade

Pull the repository and rerun `install.sh` with the same options. Symlink installations immediately use updated files from the checkout; copy installations must be rerun after each update. Rerunning an integration configuration is designed to be idempotent when the expected entry already exists.

## Uninstall

```bash
./install.sh --prefix "$HOME/.local" --uninstall
```

This removes the installed shell files from the selected `bin` directory. It does not undo host-tool configuration, remove timestamped backups, remove the Grok hook JSON, or remove the OpenCode plugin and Pi extension. Remove those entries/files manually if desired.
