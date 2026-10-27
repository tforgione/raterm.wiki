# Spec: architecture

Part of the [specification](Spec).

## Architecture

A single Rust binary, a single process, two main threads: the pty loop and the
window's event loop.

```
program ──bytes──▶ pty ──▶ core (Rust) ──update──▶ view (GTK + Pango, blocks in WebKit)
                    ▲                                         │
                    └────────── input, paste, resize ◀────────┘
```

Programs started in the shell write bytes to the pty as in any terminal. The
Rust core reads these bytes, passes them to the ANSI parser, intercepts the
proprietary OSC sequence before it reaches the grid, and tells the view after
each batch what changed. The view holds no terminal state of its own: it
draws from the core's state and sends back the user's input.

Components on the Rust side:

- `pty`: spawns the shell through `portable-pty`, reads in a dedicated thread,
  writes the input, propagates resizes (`TIOCSWINSZ`). The window closes
  when the shell exits, as in alacritty, foot and VTE, not once nothing
  holds the pty: a process that outlives the shell and keeps the terminal
  as its stderr (`wl-copy`, which serves the clipboard) would keep the window
  open, frozen. Such processes keep running, their writes to the terminal
  fail; nothing but the shell is killed.
- `term`: state of the classic terminal through `alacritty_terminal` (grid,
  modes, alternate screen, cursor, attributes), and the scrollback (see
  [Scrollback](Spec-Scrollback)). No ANSI parser is rewritten.
- `rich`: a filter placed before the ANSI parser, which detects and extracts
  the proprietary OSC sequence (see [Rich output](Spec-Rich-output)) and
  produces rich blocks.
- `graphics`: the images of the Sixel and kitty protocols, taken out of the
  bytes by the same filter, decoded and placed on the grid (see
  [Graphics](Spec-Graphics)).
- `media`: the local HTTP server that streams the files of `video` (and
  `audio`) blocks to their web views (see [Rich output](Spec-Rich-output)).
- `session`: a shell in its pty wired to the terminal state; a thread reads
  the pty, another feeds all that is pending (up to 64 KiB) to the terminal
  as one batch: a flood renders the screen once per batch, not per read.
- `native`: the view, a `tao` window where the grid and the scrollback are
  drawn, and the web views of the rich blocks over it (see [View](Spec-View)):
  what it decides is shared, what draws is a backend, GTK and Pango on
  Linux, AppKit and Core Text on macOS ([macOS](Spec-macOS)).
- Command line, compatible with alacritty: `-T`/`--title` (initial window
  title, which a title reset goes back to) and `-e`/`--command` (program and
  arguments run instead of the shell; takes all the arguments that follow).
- `config`: TOML file in `$XDG_CONFIG_HOME/raterm/config.toml` (shell, font,
  scrollback size, colors, cursor, dynamic title, bold in bright colors, decorations,
  opacity, background image, height of images, width of Markdown text, font,
  background and padding of blocks, shortcuts).

Display model: the output is a vertical flow of blocks. On the main screen,
each line that leaves the grid by the top goes to the scrollback, and a rich
block is inserted in this flow at the cursor position, as a line of variable
height. The core keeps the whole scrollback; the view draws the part of the
flow in view (see [Scrollback](Spec-Scrollback)). On the alternate screen,
the view draws the fixed grid alone, then the flow again on exit. This
distinction is the structural decision of the project: a scrollback that
holds rich blocks, without sacrificing TUIs.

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
- Updates: after each batch of bytes, the core renders the screen as lines
  of runs (text + style, not cell by cell; the cursor is a run of class
  `cursor`, and a soft-wrapped line is flagged), and tells the view whether
  the screen or the scrollback changed, the title set by the program (OSC
  0/2), and the modes when they change (application cursor keys, mouse
  reporting and its encoding, alternate scroll). The view reads the rest from
  the terminal's state.
- Scrollback: when a line leaves the grid by the top on the main screen, the
  core moves it to its own history. `alacritty_terminal`'s history is only a
  buffer, drained after each batch. See [Scrollback](Spec-Scrollback).
- Size: the view measures a cell of the configured font with Pango, derives
  `cols × rows` at each resize and gives it to the core, which resizes the
  pty and the `Term`.
- Input: the view encodes GTK's key events as sequences (arrows, F1-F12,
  Ctrl, Alt, application modes), text through the input method, and sends
  them to the pty. Pasting goes through the core, to honor bracketed paste.

Tests: a set of `.in` files (byte streams recorded with `script` on real
sessions: `ls --color`, `cargo build`, `git diff`, `htop` for a few seconds,
`vim` open/quit) with `.out` snapshots of the final grid, and of the
scrollback and the screen as lines of runs, styles included. `cargo test`
must run without any window: the core is testable in isolation, an
architecture constraint, not a detail.
