# Spec: native grid

Part of the [specification](Spec). Milestone M6.

Proposed on Oct 21, 2026: the terminal's text is drawn natively by GTK with
Pango, and only rich blocks go through WebKit, as child web views placed in
the flow. The page stops drawing the grid. This is tried first as a
prototype on a branch, and adopted only if its measures meet the criteria of
[M6a](#m6a-prototype). Adopted: merged into `main` on Oct 22, 2026, as the
default view, then the only one the same day ([M6c](#m6c-switch)).

## Why

Measured on the [performance](Performance) setup, Oct 21, 2026:

- **Latency.** From a program's write to the screen, the core takes 0.4 ms
  and the page about 1 ms; the rest goes into WebKitGTK's rendering and its
  hand-over to GTK and the compositor: about 25 ms in the median, up to 50 ms.
  When updates come close together (under about 100 ms apart, like fast
  typing), WebKitGTK stays synchronized on frames and adds two frames: a
  third of the samples take 3 to 4 frames, against 1 to 2 for GNOME Terminal.
  Neither DMA-BUF rendering (it crashes on Nvidia under Wayland) nor the
  other rendering modes of WebKitGTK change it.
- **Memory.** Idle, raterm takes 310 MiB of PSS in three processes, nearly all
  of it WebKit's, against 28 MiB for GNOME Terminal.
- **Throughput** is no longer the issue: 1.1 to 2.5 times slower than GNOME
  Terminal to display a large output.

GNOME Terminal draws its grid on the CPU with Cairo and Pango (VTE), and its
latency is close to Alacritty's (24 ms in the median against 19 to 21) and the
most regular of the four terminals measured (90% of the samples within two
frames): a GPU is not needed.
Starting WebKit only with the first rich block would also leave a terminal
without blocks at the memory of a native one (to be measured).

## Design

- **One window, GTK3**, as today (tao). Its content is a scrolled view of the
  flow: a `GtkDrawingArea` that draws the visible lines, and above it a
  `GtkLayout` that holds the web views of the rich blocks in view.
- **The grid is drawn from the core directly.** No more JSON events for text:
  on new output, the view queues a redraw, and at the next frame of GTK's
  frame clock it reads the screen and the visible entries of the history
  under the terminal's lock and draws them with Pango (runs of a style laid
  out at once, cells of fixed width, fallback glyphs boxed to their cells as
  today). Only what is in view is drawn, so a flood costs one draw per frame.
- **The flow** is the history of entries ([Scrollback](Spec-Scrollback))
  followed by the screen. A line takes as many rows as it wraps to at the
  current width; a block takes the height its web view reports. The view
  keeps a scroll position as an entry and an offset, and a `GtkScrollbar`
  over the whole flow, estimated like the spacers of M5.
- **Rich blocks** are `WebKitWebView` widgets, one per block in view, all in
  one web context (one web process, started with the first block). They load
  the same sandboxed document as the iframes of today (no scripts, the same
  CSP and style), are moved as the flow scrolls, and are dropped when they
  leave the view, to be created again when they come back. Their height is
  measured from the document (an isolated script of raterm's, never the
  block's own content) and kept in the entry.
- **Input**: GTK key events, with a `GtkIMContext` for dead keys and input
  methods, encoded by the same rules as `app.js` today, ported to Rust; mouse
  reporting the same way.
- **Selection** is raterm's own, over positions (entry, offset) and screen
  cells: drawn by the renderer, copied to the clipboard and set as the
  primary selection through GTK. A selection spanning a block copies the
  block's text, as today. Inside a block, the web view selects, in the same
  colors; one selection at a time, a new one clears the others. Later, and
  the best for the user (decided on Oct 21, 2026): one selection across text
  and blocks, raterm driving the selection inside a block with a script of
  its own (`caretRangeFromPoint`) as the pointer moves, and reading the
  selected text back to copy it.
- **Search** uses the core's search (M5); matches are drawn by the renderer.
  When the current match is in a block, a script of raterm's finds the
  matches in the text of its web view (each text node, ignoring case) and
  highlights them with the CSS Custom Highlight API, in the colors of the
  grid (`--c3`, the current one `--c9`), moving along with the core while the
  current match stays in the block; it tells where the match is, for the
  flow to scroll to it. Only the block of the current match highlights its
  matches. WebKit's own search is not used: its colors cannot be changed, and
  it left slices of old highlights on screen; WebKit repaints only the text
  a highlight leaves, not its line, so the script also switches the opacity
  of the document to repaint it all.
- **Links**: the renderer knows the runs with a link; Ctrl+click opens them
  through `xdg-open` as today.
- **Colors** come from the configuration, as `user.css` no longer reaches
  the grid: a `[colors]` section, as in alacritty, applied by both views
  (decided on Oct 21, 2026):

  ```toml
  [colors]
  foreground = "#eaeaea"
  background = "#151618"
  cursor = "#eaeaea"
  selection = "#eaeaea"        # optional: the foreground
  selection_text = "#151618"   # optional: the background
  normal = ["#000000", "#cd0000", "#00cd00", "#cdcd00", "#7aa6da", "#cd00cd", "#3465a4", "#e5e5e5"]
  bright = ["#666666", "#ff0000", "#00ff00", "#ffff00", "#5c5cff", "#ff00ff", "#00ffff", "#ffffff"]
  ```

  Each key is optional: the default theme gives the colors left unset.
  `user.css` is gone (decided on Oct 22, 2026): once it only gave colors,
  `[colors]` was a second place for the same thing.
- **Cursor**: as configured (`block`, `bar`, `underline`, blinking or not),
  hollow while the window does not have the focus. Programs change its
  shape and blinking with DECSCUSR (`CSI n q`), as vim does for a bar in
  insert mode; `CSI 0 q` goes back to the configuration (decided on Oct 22,
  2026).
- **Box drawing and block elements** (U+2500 to U+259F: `─│┌╭═║█▀░`…) are
  drawn by raterm to fill their cell exactly, as alacritty and VTE do: the
  glyphs of fonts rarely span the whole height of a cell, and the frames of
  full-screen programs showed gaps between rows. Dashed lines keep the
  font's glyphs, gaps being their point (decided on Oct 22, 2026).
- **Opacity**: `[window] opacity` (from 0 to 1, 1 by default) makes the
  default background of the grid translucent, as in alacritty; cells with a
  background color of their own stay opaque, so that full-screen programs
  stay readable. The compositor may blur what is behind. Blocks stay
  opaque: WebKit repaints what changes (a selection) over what was there,
  and a translucent block built up its background where it was repainted
  (decided on Oct 22, 2026).
- **Background image**: `[background] image` is drawn under the grid,
  fitted to the window (`fit`: `cover` by default, `contain` or `tile`),
  with `colors.background` over it at the opacity `tint` (0.7 by default)
  to darken it, the whole at `[window] opacity`. It is composed once per
  size of the window, and loaded through gdk-pixbuf (PNG, JPEG), which GTK
  brings. Showing the part of the wallpaper behind the window would need its
  position on screen, which Wayland does not give (decided on Oct 22, 2026).
- **Alternate screen**: the same renderer, without history.

What goes away: the grid, scrollback window and input code of `app.js`, and
the events `lines`, `scroll_out`, `entries`. What stays: the core, the rich
block rendering of `rich.rs`, the media server, `rat`.

Security does not change for blocks (no scripts, CSP, no network, links
through `xdg-open`); the text of the terminal no longer goes through a web
page at all. A block's web view has no iframe sandbox around it, so its
navigation handler opens a link only on a click (`LinkClicked`), and refuses
the navigations a document starts on its own (`<meta http-equiv="refresh">`).

## Alternatives set aside

- **A GPU renderer (wgpu and glyphon).** A large stack, which fits badly in a
  GTK3 window, for a gain the measures do not call for: GNOME Terminal is
  faster than raterm on the CPU.
- **WebKit rendering offscreen (WPE, frames exported as DMA-BUF) composited
  into the grid.** The cleanest compositing, but WPE has no Rust bindings, and
  DMA-BUF crashes on the Nvidia setup this project runs on.
- **Static blocks as snapshots** (`webkit_web_view_get_snapshot`), drawn as
  images, with a live web view only for videos, audio and selection in a
  block: fewer widgets to move, possibly later, if moving web views proves
  slow.
- **Keeping the web view and tuning it**: tried in October 2026 (see Why).

## Milestones

### M6a: prototype

On a branch, behind a command line option (`--native`): the screen and the
history drawn with Pango in the tao window, output and keys working (no
selection, search nor mouse yet), and one kind of block (`md`) shown in a
child web view placed in the flow and following the scrolling.

Measured with `extra/bench` against the web view, on Hyprland and Nvidia. The
prototype goes on to M6b only if:

- the median latency is within 5 ms of GNOME Terminal's, and the 90th
  percentile within 10 ms;
- the idle memory without blocks is under 100 MiB of PSS;
- the throughput is not worse than the web view's;
- a block follows the scrolling without visible lag, and the keyboard stays
  on the terminal after a click in a block.

#### Results (Oct 21, 2026)

Branch `m6-native-grid`, against the web view and GNOME Terminal, 3 runs on
the [performance](Performance) setup:

| setup | min (ms) | median (ms) | p90 (ms) | max (ms) | samples |
|---|---|---|---|---|---|
| raterm-native @ 60 Hz | 15.8 | 26.9 | 34.3 | 48.1 | 180 |
| raterm @ 60 Hz | 12.2 | 29.6 | 68.8 | 76.1 | 180 |
| gnome-terminal @ 60 Hz | 15.2 | 22.9 | 30.3 | 32.2 | 180 |

| terminal | window mapped (ms) | first frame (ms) | idle PSS (MiB) | idle RSS (MiB) | processes |
|---|---|---|---|---|---|
| raterm-native | 111 | 131 | 52 | 184 | 1 |
| raterm | 189 | 262 | 248 | 802 | 3 |
| gnome-terminal | 160 | 191 | 31 | 96 | 4 |

| workload | MiB | raterm-native | raterm | gnome-terminal | raterm-native / raterm | raterm-native / gnome-terminal |
|---|---|---|---|---|---|---|
| ascii | 4.1 | 0.176 s (23 MiB/s) | 0.179 s (22.6 MiB/s) | 0.103 s (39.5 MiB/s) | ×1.0 | ×1.7 |
| short lines | 3.9 | 0.300 s (13 MiB/s) | 0.347 s (11.2 MiB/s) | 0.316 s (12.3 MiB/s) | ×0.9 | ×1.0 |
| 256 colors | 4.0 | 0.168 s (24 MiB/s) | 0.314 s (12.8 MiB/s) | 0.133 s (30.4 MiB/s) | ×0.5 | ×1.3 |
| truecolor | 4.0 | 0.134 s (29.9 MiB/s) | 0.262 s (15.3 MiB/s) | 0.096 s (41.7 MiB/s) | ×0.5 | ×1.4 |
| unicode | 4.1 | 0.168 s (24.1 MiB/s) | 0.179 s (22.7 MiB/s) | 0.168 s (24.2 MiB/s) | ×0.9 | ×1.0 |
| cursor motion | 4.5 | 0.118 s (38.1 MiB/s) | 0.113 s (39.9 MiB/s) | 0.080 s (56.5 MiB/s) | ×1.0 | ×1.5 |

- Latency: within 4.0 ms of GNOME Terminal in the median and at the 90th
  percentile; the tail of the web view (3 to 4 frames) is gone.
- Memory: 52 MiB idle, in one process: WebKit only starts with a block.
- Throughput: as fast as the web view, up to twice as fast with colors.
- Tried by hand: blocks follow the wheel, also with the pointer over them;
  text can be selected in a block; the keyboard stays on the terminal after a
  click in a block; colors match the web view's.

All the criteria are met: M6b goes on, on the same branch.

The prototype reads the colors of `user.css` (see the open questions) and
gets the height of a block through its document's title, as reading the
result of a script would take the `javascriptcore` crate.

### M6b: parity

Selection and copy, primary selection, search, links, mouse reporting, zoom,
all block kinds, the alternate screen, the palette in the configuration.
Criterion: a working day in the native view, as for M1.

Validated on Oct 22, 2026: each feature tried by hand as it came, then the
native view used daily as the default. With most of the work now going
through Claude Code, a day in the terminal no longer means what it did for
M1.

### M6c: switch

The native view becomes the only one (decided on Oct 22, 2026); it was the
default on the branch since Oct 21, then on `main` since Oct 22, with the web
view behind `--web`. Done on Oct 22, 2026. What went away:

- the web view: `--web`, the `view` module, the page (`assets/`) and `wry`;
- in the core, what only served the page: the JSON events of the screen
  diff and of the scrollback (`lines`, `scroll_out`, `block`, `history`,
  `entries`) and the window of 5,000 entries. A batch of output tells the
  view whether anything changed, the new title and the new modes; the view
  reads the rest from the terminal's state. The snapshot tests compare the
  final screen and scrollback, styles included, instead of the events.

## Dependencies

`gtk` already gives Cairo and Pango (`gtk::cairo`, `gtk::pango`); the child
web views need the `webkit2gtk` crate directly (2.0, the version `wry` pulled
then), with its `v2_40` feature for `evaluate_javascript`. No other crate;
`wry` went away with the web view (M6c).

## Open questions

1. The palette: decided on Oct 21, 2026, a `[colors]` section (see Colors
   above), over the colors of `user.css`, which are read at each start.
   On Oct 22, 2026, `user.css` went away: `[colors]` alone gives the colors.
2. GTK3 or GTK4 (WebKitGTK 6, without tao and wry): decided on Oct 21, 2026,
   to stay on GTK3 until M6 is done, then to measure the native view again,
   and to move to GTK4 only if the results leave room for its renderer to do
   better. GTK3 and GTK4 cannot live in one process, so the web view can only
   go with it. Measured on Oct 22, 2026 (see [Performance](Performance)):
   raterm displays a large output as fast as GNOME Terminal and Terminator,
   and its median latency is 27 ms against 22 ms for Terminator, which is
   GTK3 too. GTK3 is then not what limits raterm: it stays on GTK3 for now
   (decided on Oct 22, 2026).
