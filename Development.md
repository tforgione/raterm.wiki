# Development

```sh
cargo test                      # no window needed
cargo clippy -- -D warnings
cargo fmt --check
cargo run -p raterm
# the macOS view, checked from Linux (rustup target add aarch64-apple-darwin)
cargo clippy -p raterm --target aarch64-apple-darwin -- -D warnings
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

## Performance

`extra/bench/bench.py` measures raterm against other terminals from outside
(see [Performance](Performance)). To see where raterm's own latency goes,
the `trace` feature timestamps each stage of a redraw, from the read of the
pty to the frame GTK hands to the compositor, into the file named by
`RATERM_TRACE`; without the feature, none of it is built.

```sh
extra/bench/trace.py --code   # builds raterm with the feature in target/trace
```

prints the median time of each stage since the order, then when the frame
was presented. The bench's latency is read by `extra/bench/probe`, a small
Wayland client (wlr-screencopy) in a crate of its own, so that its
dependencies stay out of raterm's.

## Conventions

- Rust stable, edition 2024; `clippy -D warnings` and `fmt --check` clean.
- Code and comments in English; comments explain why, not what.
- Rich blocks run no script of theirs; raterm's own scripts in them (height,
  search highlights) never build markup from the terminal's content.
- The core must stay testable without a window: only `native` knows about
  the window, and only its backends (`native/gtk`, `native/macos`) know GTK,
  AppKit and WebKit.
- Dependencies are limited to the ones listed in the [specification](Spec);
  any other needs a justification.
- Linux and macOS ([Spec-macOS](Spec-macOS)); no code for other systems.
