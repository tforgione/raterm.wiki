# Development

```sh
cargo test                      # no window needed
cargo clippy -- -D warnings
cargo fmt --check
cargo run -p raterm
```

The workspace has two crates: `crates/raterm` (the terminal: a library with the
core, and the binary with the view) and `crates/rat`. The
[specification](Spec) describes the design and the milestones.

## Tests

- **Unit tests** cover the core: the pty, the OSC 7117 filter (including
  sequences split at every possible point), screen diffs and scrollback, rich
  blocks, links, the configuration and the media server.
- **Snapshot tests** replay sessions recorded on a real 80x24 pty
  (`ls --color`, `git diff`, `cargo build`, `htop`, `vim`) from
  `crates/raterm/tests/data/*.in`, in 256-byte chunks so that full-screen
  programs span several batches, and compare the final screen and the emitted
  events with `*.out`.

To record a new session:

```sh
crates/raterm/tests/data/record.sh NAME "COMMAND"
```

then rewrite the snapshots and review their diff:

```sh
RATERM_UPDATE_SNAPSHOTS=1 cargo test --test snapshots
```

## Conventions

- Rust stable, edition 2024; `clippy -D warnings` and `fmt --check` clean.
- Code and comments in English; comments explain why, not what.
- The page is vanilla HTML, CSS and JavaScript: no framework, no bundler, no
  dependency, no `eval`, no `innerHTML` with content from the terminal outside
  the sandboxed frames.
- The core must stay testable without a window: only the views (`native`,
  `view`) know about the window, GTK and WebKit.
- Dependencies are limited to the ones listed in the [specification](Spec);
  any other needs a justification.
- Linux only, no platform-specific code for other systems.
