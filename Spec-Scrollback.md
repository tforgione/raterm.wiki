# Spec: unbounded scrollback

Part of the [specification](Spec). Milestone M5.

Decided on Oct 20, 2026: the core keeps the whole scrollback, without any
limit by default, and the page only holds a window of it, loaded as the user
scrolls. The details below are proposed.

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
  line (the rows of a soft-wrapped line joined, as runs, like in events) or a
  rich block (as rendered for the page). Each entry has a number, increasing
  and never reused, by which the core and the page refer to it even after
  older entries are dropped.
- `alacritty_terminal`'s history stays a buffer, drained into the core's
  history after each batch, as it is today drained to the page.
- `scrollback` in the config becomes the maximum number of entries kept by
  the core; unset means unbounded, the default. Past it, the oldest entries
  are dropped.
- The page holds the **window**: a contiguous range of entries, at most
  `WINDOW` of them, plus the screen. `WINDOW` is a constant of the page, not
  an option: 5,000 to start with, as the latency measured above is flat up to
  10,000; it is adjusted by measure once M5 works. Above and below the window, spacers stand for the entries that
  are not loaded, so that the scrollbar keeps the size and position of the
  whole scrollback.

## Events and messages

Core → page:

- `scroll_out` and `block` carry the number of their entry (`"entry": N`).
  The page appends them only when its window ends at the last entry (the
  user follows the output); otherwise it only grows the spacer below.
- Each update that changes the history carries its range,
  `"history": {"first": N, "last": M}`, from which the page sizes its spacers.
- In a single batch, the core sends at most the last `WINDOW` entries that
  scrolled out: the older ones would be dropped by the page before being
  shown. The page applies the same rule to the events of a frame. A flood of
  output then costs the page per frame, not per line.
- `{"type":"entries","entries":[{"entry":N,"line":…} | {"entry":N,"block":…}]}`
  answers a request of the page.
- `{"type":"found","entry":N,"start":…,"end":…}`, or
  `{"type":"found","entry":null}`, answers a search.
- `{"type":"cleared"}` when the history is cleared (`ESC [ 3 J`).

Page → core:

- `{"type":"entries","before":N,"count":C}` and
  `{"type":"entries","after":N,"count":C}`; the core caps `count` to
  `WINDOW` and ignores numbers outside of the history.
- `{"type":"search","query":"…","from":N,"backwards":true}`.

## Scrolling

- Following the output (at the bottom): the window is the last entries; new
  entries are appended and the oldest ones leave the DOM (not the core).
- Scrolling up close to the top of the window (less than a screen of content
  left above it): the page asks for the previous entries, inserts them above
  without moving the view (scroll anchoring), and drops as many at the bottom
  if the window goes past `WINDOW`. The same downwards when the window does
  not end at the last entry.
- Jumping (dragging the scrollbar into a spacer, `scroll_page_up` far away):
  the page turns the position into an entry number and asks for a window
  around it.
- Spacer heights are estimates: unloaded entries count for the average height
  of the loaded ones. The scrollbar is exact within the window and
  approximate outside of it; it corrects itself as entries load.
- A key press goes back to the bottom, reloading the last entries if the
  window does not end there.

## Search

The core searches the plain text of the history: the text of lines, the
source of `md` blocks, and the text of `html` blocks (tags stripped by the
core). The page then loads the window around the match and highlights it as
today; next and previous continue from the match.

## Selection and copy

The native selection works within the loaded window, that is up to `WINDOW`
entries. A selection cannot extend past the window; copying more (a whole
command's output) will go through the core, after M5.

## Tests and measures

- Unit tests of the history in the core: numbering, cap, requests at both
  ends and outside of the history, search across lines and blocks, clearing.
- The snapshot events gain entry numbers: the `.out` files are regenerated,
  and their diff reviewed.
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
