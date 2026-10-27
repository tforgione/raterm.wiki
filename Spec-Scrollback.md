# Spec: unbounded scrollback

Part of the [specification](Spec). Milestone M5.

Decided on Oct 20, 2026: the core keeps the whole scrollback, without any
limit by default. Until M6, the page of the web view held a window of 5,000
entries of it, loaded as the user scrolled; since M6, the native view draws
the part in view straight from the core.

## Why

Until M5, the scrollback lives in the page's DOM, capped by `scrollback`
(10,000 by default). Measured on the [performance](Performance) setup, one run
per size, with a scrollback full of lines of about 60 characters:

| scrollback | memory (PSS) | output latency (median) | 4 MiB more displayed in |
|---|---|---|---|
| 100 | 254 MiB | 38 ms | 0.57 s |
| 1,000 | 262 MiB | 31 ms | 0.63 s |
| 10,000 | 324 MiB | 42 ms | 1.0 s |
| 100,000 | 835 MiB | 104 ms | 2.3 s |
| 1,000,000 | 4.5 GiB | 747 ms | 13.6 s |

A line costs about 4.5 KiB in the web view, and past 10,000 lines every
frame costs in proportion to the whole scrollback, even one that changes a
few cells. Up to 10,000 lines, the latency does not depend on the scrollback.
A scrollback in the DOM cannot grow much past 10,000 lines without slowing the
terminal down: an unbounded one has to live in the core.

## Model

- The core keeps the **history**: an ordered list of entries, each a logical
  line (the rows of a soft-wrapped line joined, as runs, like the screen's)
  or a rich block (as rendered, ready for its web view). Each entry has a
  number, increasing and never reused, by which the view refers to it even
  after older entries are dropped; row `y` of the screen is `next + y`.
- `alacritty_terminal`'s history stays a buffer, drained into the core's
  history after each batch.
- `scrollback` in the config becomes the maximum number of entries kept by
  the core; unset means unbounded, the default. Past it, the oldest entries
  are dropped.
- A block with an `id` replaces its entry, which keeps its number; when the
  block with that id has been dropped, the new one is a new entry.

Clearing the scrollback (`ESC [ 3 J`, which `clear` sends) drops every
entry, lines and blocks, and the images only they showed; entry numbers go
on. Erasing the screen (`ESC [ 2 J`) pushes the screen to the scrollback,
and `clear` sends the two in either order: the screen first with ncurses 6
(Linux), the scrollback first on macOS (`ESC [ 3 J ESC [ H ESC [ 2 J`). So
the scrollback is dropped right after `ESC [ 3 J`, or after the
`ESC [ H ESC [ 2 J` that follows it; output after it in the same read
stays (`clear && make`).

## Scrolling

- The view draws the entries in view, from a position counted in rows from
  the bottom of the flow: a line takes its rows at the window's width, a
  block the height its web view measured. Only blocks in view have a web
  view; a block's height is kept when its view goes.
- Following the output (at the bottom), new output shows up as it comes.
  Scrolled up, the view stays on the same content while output comes; a key
  press goes back to the bottom.
- While scrolling, a thin indicator at the right edge shows where the view
  is in the flow, counting a row per line and blocks at their measured
  height; it fades within a second, and output does not show it.

## Search

The core searches the text of the lines of the history and of the screen,
ignoring case, and wraps around; in blocks, the Markdown source of `md`
blocks and the text of `html` blocks without their tags (since Oct 21,
2026). The answer is an entry and offsets in its lowercased text, in UTF-16
code units as WebKit counts them. The view scrolls to put the match in the
middle and highlights the matches in view; in a block, raterm's own script
highlights them, as the block's document runs no script. Next and previous
continue from the match.

## Selection and copy

A selection goes from a cell of an entry, or of a row of the screen, to
another, over the whole flow: blocks in it copy as their text (the Markdown
source of `md` blocks, the text of `html` blocks). A block selection
(Ctrl+drag) takes the same columns of each row of the view, a soft-wrapped
entry as the rows it takes in the view. Text selected inside a block is
WebKit's own selection, one at a time with the terminal's.

## Tests and measures

- Unit tests of the history in the core: numbering and soft wraps, cap,
  blocks dropped then inserted again, search over the scrollback, the screen
  and the blocks.
- M5 criterion: with 1,000,000 lines of history, the latency and the time to
  display 4 MiB stay within 10% of the 10,000-line case, measured with
  `extra/bench`; the memory of the core per line is measured and written on
  the [performance](Performance) page.

## Rich blocks in the history

Blocks are kept whole: the HTML of `md` and `html` blocks, and the data URL of
`img`, `svg` and `video` blocks read from stdin, up to 8 MiB each; a video
from a file is only its path, served by the media server. An unbounded
history keeps them all in memory, without any cap in bytes for now (decided
on Oct 20, 2026). A cap, or moving large blocks to a file, can come later if
the memory becomes a problem.
