# Spec: architecture

Part of the [specification](Spec).

Since M6, the grid is drawn natively and only blocks go through WebKit (see
[Native grid](Spec-Native-grid)); this page describes the web view, still
behind `--web` until M6c.

## Architecture

A single Rust binary, a single process, two main threads: the pty loop and the
window's event loop.

```
program ──bytes──▶ pty ──▶ core (Rust) ──JSON events──▶ web view (HTML/CSS/JS)
                    ▲                                         │
                    └────────── input, paste, resize ◀────────┘
```

Programs started in the shell write bytes to the pty as in any terminal. The
Rust core reads these bytes, passes them to the ANSI parser, intercepts the
proprietary OSC sequence before it reaches the grid, and pushes to the web view
JSON events describing what changes. The web view holds no semantic state: it
applies the events to the DOM and sends back the user's input.

Components on the Rust side:

- `pty`: spawns the shell through `portable-pty`, reads in a dedicated thread,
  writes the input, propagates resizes (`TIOCSWINSZ`).
- `term`: state of the classic terminal through `alacritty_terminal` (grid,
  modes, alternate screen, cursor, attributes), and the scrollback (see
  [Scrollback](Spec-Scrollback)). No ANSI parser is rewritten.
- `rich`: a filter placed before the ANSI parser, which detects and extracts
  the proprietary OSC sequence (see [Rich output](Spec-Rich-output)) and
  produces rich blocks.
- `media`: the local HTTP server that streams the files of `video` (and
  `audio`) blocks to the web view (see [Rich output](Spec-Rich-output)).
- `session`: a shell in its pty wired to the terminal state; a thread reads
  the pty, another turns all that is pending (up to 64 KiB) into events, as
  one batch: a flood renders the screen once per batch, not per read.
- `view`: `tao` window + `wry` web view, HTML/CSS/JS page embedded in the
  binary with `include_bytes!` and served under `raterm://app/`,
  communication through wry's `ipc` handler (web view → Rust) and
  `evaluate_script` (Rust → web view).
- Command line, compatible with alacritty: `-T`/`--title` (initial window
  title, which a title reset goes back to) and `-e`/`--command` (program and
  arguments run instead of the shell; takes all the arguments that follow).
- `config`: TOML file in `$XDG_CONFIG_HOME/raterm/config.toml` (shell, font,
  scrollback size, colors, cursor, dynamic title, bold in bright colors, decorations,
  height of images, width of Markdown text, font of blocks, shortcuts). Colors and any additional CSS go in `user.css`, next to it.

Display model: the output is a vertical flow of blocks. On the main screen,
each line that leaves the grid by the top goes to the scrollback, and a rich
block is inserted in this flow at the cursor position, as a line of variable
height. The core keeps the whole scrollback; the page shows a window of it as
static DOM elements, loaded as the user scrolls (see
[Scrollback](Spec-Scrollback)). On the alternate screen, the web view shows a
fixed grid of cells and hides the flow, then restores it on exit. This
distinction is the structural decision of the project: it gives a native DOM
scrollback (selection, zoom) without sacrificing TUIs.

Option kept open: splitting later into client/server (the core serves a page on
localhost, the frontend is a browser or the existing webapp tool). The IPC
protocol must therefore be serializable and not depend on wry-specific APIs.

## Classic terminal emulation

The terminal state is entirely delegated to the `alacritty_terminal` crate: it
is instantiated as a `Term`, fed the pty's bytes through its `Processor`, and
the grid, cursor, modes and scrollback are read from it. This covers from the
start 16/256/24-bit colors, attributes (bold, italic, underline, inverse), the
alternate screen, cursor modes, bracketed paste, the mouse and title
sequences. No home-made parser is written.

What the core does on top of it:

- OSC 7117 filter before the `Processor`: the bytes of the proprietary
  sequence must never reach the grid.
- Grid diff: after each batch of bytes, each row of the screen is compared
  with the one last sent, and the changed rows go to the web view in one event
  per batch, with the screen's height:
  `{"type":"lines","height":24,"rows":[{"y":12,"runs":[{"text":"ls","fg":"#cd0000","class":"bold"}]}]}`.
  Each line is serialized as runs (text + style), not cell by cell; the
  cursor is a run of class `cursor`, and a soft-wrapped line has
  `"wrap":true`.
- Scrollback: when a line leaves the grid by the top on the main screen, the
  core moves it to its own history, and sends it to the web view as
  `{"type":"scroll_out",...}` if the page's window reaches the end of the
  scrollback. `alacritty_terminal`'s history is only a buffer, drained after
  each batch. See [Scrollback](Spec-Scrollback).
- Alternate screen: `{"type":"alt","on":true}` event; the web view switches to
  the fixed grid. Back with `on:false`.
- Other events: `mode` (application cursor keys, mouse reporting and its
  encoding, alternate scroll), `title` (OSC 0/2), `block` (a rich block).
- Size: the web view computes the dimensions of a cell (by measuring a line
  of 100 cells of the configured font in the DOM), derives `cols × rows` at each resize and sends
  it to the core, which resizes the pty and the `Term`.
- Input: the web view captures `keydown`, encodes it as sequences (arrows,
  F1-F12, Ctrl, Alt, application modes) and sends it to the pty. Pasting goes
  through a dedicated event, to honor bracketed paste.

Tests: a set of `.in` files (byte streams recorded with `script` on real
sessions: `ls --color`, `cargo build`, `git diff`, `htop` for a few seconds,
`vim` open/quit) with `.out` snapshots of the final grid and of the list of
emitted events. `cargo test` must run without any window or web view: the core
is testable in isolation, an architecture constraint, not a detail.
