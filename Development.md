# Development

The project is Bash-first, with small TypeScript bridges for OpenCode and Pi. The main repository includes syntax, lint, Bats, and aggregate quality targets.

## Quality commands

Run from the main repository checkout:

```bash
make syntax
make lint
make test
make check
```

| Target | Runs | Required tool |
| --- | --- | --- |
| `make syntax` | `bash -n` over all shell entry points, wrappers, library, and installer | Bash |
| `make lint` | ShellCheck over the same shell files | `shellcheck` |
| `make test` | All `tests/*.bats` files | `bats` |
| `make check` | Syntax, lint, then tests | all of the above |

The test suite can also be run directly:

```bash
./tests/run_all.sh
make -C tests test
make -C tests test-verbose
make -C tests test-file FILE=lib_tmux_clients.bats
make -C tests test-filter FILTER="client"
```

## Test coverage

The Bats suite covers:

- common argument parsing and validation
- text truncation and list formatting
- notification deduplication and cache behavior
- tmux pane/target parsing
- ordinary versus control-mode tmux client inventory and jump selection
- Linux/macOS dry-run and entry-point smoke paths
- Kimi, Grok, OpenCode, and Pi wrapper smoke paths

Desktop focus and real notification-daemon interaction still require manual checks on their respective platforms.

## Manual checks

```bash
# Inspect the resolved behavior without notification side effects.
tmux-notify-jump --target "%1" --dry-run --title "Test" --body "Body"

# Exercise a real notification from inside tmux.
tmux-notify-jump --target "$TMUX_PANE" --title "Test" --body "Click Jump"

# Check focus-only behavior outside tmux.
tmux-notify-jump --focus-only --title "Test" --body "Click to focus"
```

For multi-client changes, test an ordinary terminal client, a control-mode client, a target session with no viewing client, and both values of `TMUX_NOTIFY_UNATTACHED_FALLBACK`.
