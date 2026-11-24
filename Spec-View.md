# Spec: view

Part of the [specification](Spec).

The view is the `native` module of the binary, the only one that knows the
window, GTK and WebKit. This page describes it on Linux; macOS has a native
backend of its own behind the same traits ([macOS](Spec-macOS)). The terminal's text is drawn by GTK with Pango; only
rich blocks go through WebKit, as web views placed in the flow. Until M6
(Oct 22, 2026), a web page drew everything: see [History](#history) for why
it changed.

## Window

- **One `tao` window, GTK3.** Its content is a `GtkDrawingArea`, where the
  grid and the scrollback are drawn, under a `GtkFixed` holding the web
  views of the blocks in view, in a `GtkOverlay` that also holds the search
  bar.
- **The flow** is the history of entries ([Scrollback](Spec-Scrollback))
  followed by the screen. A line takes as many rows as it wraps to at the
  current width; a block takes the height its web view reports. The view
  keeps how many rows it is scrolled up from the end of the flow, and stays
  in place when output comes while scrolled up. Scrolling shows a thin
  indicator of where the view is in the flow, which then fades, as GTK's
  overlay scrollbars.
- **Size**: the view measures a cell of the configured font with Pango,
  derives `cols × rows` and gives them to the core at each resize.
- **Zoom** changes the size of the font by steps of 10%: the cells, the
  grid, the pty and the blocks, made again at the new size.

## Drawing the grid

- **From the core directly**: on new output, the core tells the view that
  something changed, and the view reads the screen and the entries in view
  under the terminal's lock when it draws. The screen is rendered as lines
  of runs only then, and only the lines `alacritty_terminal` saw change, so
  a flood costs one draw per frame.
- **Runs**: a row whose chars all have a glyph in the configured font, a
  cell each, is shaped as one text, its styles as Pango attributes. Other
  rows are drawn a cell at a time: glyphs of fallback fonts have other
  widths and heights, and each is put at its cell, on the baseline of the
  configured font. The height of a row is that of a cell, rounded up to
  whole pixels.
- **Box drawing and block elements** (U+2500 to U+259F: `─│┌╭═║█▀░`…) are
  drawn by raterm to fill their cell exactly, as alacritty and VTE do: the
  glyphs of fonts rarely span the whole height of a cell, and the frames of
  full-screen programs showed gaps between rows. Dashed lines keep the
  font's glyphs, gaps being their point (decided on Oct 22, 2026).
- **Kept images**: the image of each row is kept and drawn again as it is
  while the row stays the same; rows with chars outside ASCII have a
  transparent margin of a cell above and below, where tall glyphs spill.
  After output, only the rows that changed are drawn again; the whole view
  is with blocks in view, while the indicator fades, or when the number of
  rows changes.
- **Alternate screen**: the same drawing, of the screen alone, without the
  history; the flow comes back on exit.

## Rich blocks

- **A `WebKitWebView` per block in view**, made when the block comes into
  view and dropped when it leaves, to be made again when it comes back. They
  are related to a hidden root view, so that all share one web process,
  started with the first block. Each loads its block's document (see [Rich
  output](Spec-Rich-output) for its content, style and security).
- **Size**: a script of raterm's (never the block's own content) measures
  the height of the document, and the natural width of its tables, and
  sends them back through the document's title, as reading the result of a
  script would take the `javascriptcore` crate. The height is kept in the
  entry. With `[blocks] padding`, a Markdown block is only as wide as its
  text or its widest table, plus the padding, centered (see [Rich
  output](Spec-Rich-output)).
- **Transparent**: a web view shows the view under it, the background of
  the grid as drawn (an image, a translucent window), unless `[blocks]
  background` gives blocks an opaque color. They were opaque from Oct 22,
  2026: a transparent web view lost the rest of the block or built up its
  background. The cause was WebKitGTK's fallback renderer, which raterm
  chose with `WEBKIT_DISABLE_DMABUF_RENDERER=1` (see Rendering below): since
  WebKitGTK 2.54 it paints transparent pages over what they were, and a web
  view made in the shared web process (the image viewer, a block coming
  into view) repainted the others, their text thicker each time. The
  DMA-BUF renderer with shared-memory buffers does not (found on Oct 24,
  2026).
- **Rendering**: WebKitGTK has two renderers that work here. Its DMA-BUF
  renderer with GPU buffers makes GTK fail with `Error 71 (Protocol error)`
  on Wayland with Nvidia drivers, so it is never used as is.
  - **The fallback** (`WEBKIT_DISABLE_DMABUF_RENDERER=1`), raterm's until
    Oct 24, 2026: rendering on the CPU, cheap, but since WebKitGTK 2.54 it
    paints transparent pages over what they were at every repaint (see
    Transparent above): a web view made in the shared web process (a block
    coming into view, the image viewer), the window's focus going and
    coming back, a selection in a block (the old one stays drawn under the
    new)… Opaque blocks are not affected.
  - **DMA-BUF with shared-memory buffers**
    (`WEBKIT_DMABUF_RENDERER_FORCE_SHM=1`), raterm's only renderer from Oct
    24 to 25, 2026: no build-up, no crash, but it costs. Measured on Oct 24,
    2026 with a long Markdown block: a block takes about 97 ms to show
    instead of 60, the first of a window 330 ms instead of 205, as the
    renderer starts in the web process, and raterm takes 442 MiB instead of
    380. The bench, on Oct 25, 2026: 464 to 486 MiB of PSS with 20 or 200
    blocks in view instead of 266 (RSS 1170 instead of 805), whatever the
    number of blocks: a cost of the web process, not of each block.
    Transparent blocks themselves cost nothing (the same 266 MiB before and
    after them), and neither did sharing the view between backends.
- **Choosing the renderer** (decided on Oct 25, 2026, don't pay for what
  you don't use): `[blocks] renderer` is `dmabuf`, `fallback` (transparent
  blocks then build up), or `auto`, the default: the fallback when blocks
  are opaque anyway (`[blocks] background`) or when nothing would show
  through them (no `[background] image`, `[window] opacity` of 1), blocks
  being then opaque in the terminal's background color, which looks the
  same (3/255 at most from transparent ones, rounding); `dmabuf` otherwise.
  The environment wins over the configuration: with
  `WEBKIT_DISABLE_DMABUF_RENDERER` or `WEBKIT_DMABUF_RENDERER_FORCE_SHM`
  set, raterm sets neither.
- **Tried against the build-up** (Oct 25, 2026), with the fallback:
  - Repainting a block does not clear it: neither `queue_draw`, the opacity
    of the document switched (the trick of search), hiding the web view and
    showing it again, nor its background color switched (worse).
  - Making a web view a pixel taller (or wider) for a frame, then giving it
    its size back, does: WebKit paints it again in new buffers. Within the
    same frame it does nothing, GTK never allocating the size, nor when a
    layout gives the size back before GTK does (the height of a new block
    comes right after its load); kept taller by the layouts for 50 ms once
    a new web view has loaded, it cleared the build-up of five blocks coming
    under a first one in every capture (every 33 ms). But every repaint
    builds up, the focus and a selection as much as a new web view, and a
    selection in progress repaints at each motion: chasing them all was not
    worth it, and the fallback is kept for opaque blocks.
  - Mesa's GL instead of Nvidia's in the web process
    (`__EGL_VENDOR_LIBRARY_FILENAMES`), in case the DMA-BUF renderer's cost
    was the Nvidia driver: Mesa has no driver for that card, only llvmpipe
    on the CPU, and fails on GBM, which the DMA-BUF renderer needs.
  - Not done: going back to WebKitGTK 2.52 (from the Arch Linux Archive),
    a partial downgrade against newer libraries; and reporting the
    build-up to WebKitGTK, the way out if it is fixed there (it reproduces
    without a mouse: related web views made by a timer, a block compared
    to the pixel).
- **Image viewer**: a click on an image or SVG block shows it full window,
  in a web view of its own, until Escape or a click.

## Input

- **Keys**: GTK key events, encoded as sequences (arrows, F1-F12, Ctrl,
  Alt, application cursor mode), with a `GtkIMContext` for dead
  keys and input methods. Shortcuts (copy, paste, search, zoom, pages, a new
  window, a command to start) are configurable (see
  [Configuration](Configuration)); a key without a shortcut goes to the
  program. Typing scrolls back to the end of
  the flow.
- **Paste** goes through the core, to honor bracketed paste.
- **Mouse**: when the program asks for it, clicks, drags or any motion, and
  the wheel are reported to it, in the legacy or the SGR encoding; Shift
  keeps the mouse for selecting. On the alternate screen without
  mouse reporting, the wheel sends arrow keys (alternate scroll), as `less`
  and `man` expect.

## Selection, search and links

- **Selection** is raterm's own, over positions in the flow (an entry and an
  offset, or a cell of the screen): by cell, word (double click) or line
  (triple click), drawn by the view, copied to the clipboard and set as the
  primary selection. Dragged above or below the view, the selection scrolls
  the flow toward the pointer as long as the button is held there, a row
  per tick (40 ms) then a row more every 300 ms, up to
  `selection_scroll_max` lines a second (200, 8 a tick): on time, not on
  how far the pointer is, as a window at the bottom of the screen leaves no
  room below it. The selection follows to the edge. Ctrl+drag selects a
  block, as in alacritty, foot and VTE: the same columns of each row of the
  view between the two cells, both included, copied as a line per row
  without its trailing blanks; with Shift too over a program that has the
  mouse (a panel of a TUI). A
  selection spanning a block copies the block's text. Inside a block, the
  web view selects, in the same colors; one selection at a time, a new one
  clears the others. Later, and the best for the user
  (decided on Oct 21, 2026): one selection across text and blocks, raterm
  driving the selection inside a block with a script of its own
  (`caretRangeFromPoint`) as the pointer moves, and reading the selected
  text back to copy it.
- **Search** uses the core's search, over the lines and blocks of the
  scrollback and the screen; matches are drawn by the view, and the view
  scrolls to put the current one in the middle. When the current match is
  in a block, a script of raterm's finds the matches in the text of its web
  view (each text node, ignoring case) and highlights them with the CSS
  Custom Highlight API, in the colors of the grid (`--c3`, the current one
  `--c9`), moving along with the core while the current match stays in the
  block; it tells where the match is, for the flow to scroll to it. Only the
  block of the current match highlights its matches. WebKit's own search is
  not used: its colors cannot be changed, and it left slices of old
  highlights on screen; WebKit repaints only the text a highlight leaves,
  not its line, so the script also switches the opacity of the document to
  repaint it all.
- **Links**: runs with a link (OSC 8, or a URL found in the text) open on
  Ctrl+click through `xdg-open`, http, https and mailto only, filtered as
  in [Rich output](Spec-Rich-output) (printable ASCII, no spaces, double quotes, backticks
  nor backslashes): on release
  without a drag, as Ctrl+drag selects a block; on press over a program that
  has the mouse, where there is no selection to tell apart.

## Appearance

- **Colors** come from the `[colors]` section of the configuration, as in
  alacritty (decided on Oct 21, 2026):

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
- **Cursor**: as configured (`block`, `bar`, `underline`, blinking or not),
  hollow while the window does not have the focus. Programs change its
  shape and blinking with DECSCUSR (`CSI n q`), as vim does for a bar in
  insert mode; `CSI 0 q` goes back to the configuration (decided on Oct 22,
  2026).
- **Opacity**: `[window] opacity` (from 0 to 1, 1 by default) makes the
  default background of the grid translucent, as in alacritty; cells with a
  background color of their own stay opaque, so that full-screen programs
  stay readable, and so do blocks with `[blocks] background` (see above).
  The compositor may blur what is behind (decided on Oct 22, 2026).
- **Background image**: `[background] image` is drawn under the grid,
  fitted to the window (`fit`: `cover` by default, `contain` or `tile`),
  with `colors.background` over it at the opacity `tint` (0.7 by default)
  to darken it, the whole at `[window] opacity`. It is composed once per
  size of the window, and loaded through gdk-pixbuf (PNG, JPEG), which GTK
  brings. Showing the part of the wallpaper behind the window would need its
  position on screen, which Wayland does not give (decided on Oct 22, 2026).

## Dependencies

`tao` for the window, `gtk` for GTK, Cairo and Pango (`gtk::cairo`,
`gtk::pango`) and gdk-pixbuf, and the `webkit2gtk` crate (2.0, with its
`v2_40` feature for `evaluate_javascript`) for the web views of blocks.

## History

### Why the grid left the web page (Oct 21, 2026)

Until M6, a `wry` web view drew everything: a page fed with JSON events of
the core (screen diffs, lines scrolling out, entries of the scrollback). On
the [performance](Performance) setup:

- **Latency.** From a program's write to the screen, the core took 0.4 ms
  and the page about 1 ms; the rest went into WebKitGTK's rendering and its
  hand-over to GTK and the compositor: about 25 ms in the median, up to 50 ms.
  When updates came close together (under about 100 ms apart, like fast
  typing), WebKitGTK stayed synchronized on frames and added two frames: a
  third of the samples took 3 to 4 frames, against 1 to 2 for GNOME Terminal.
  Neither DMA-BUF rendering (with GPU buffers, it crashes on Nvidia under
  Wayland) nor the other rendering modes of WebKitGTK changed it.
- **Memory.** Idle, raterm took 310 MiB of PSS in three processes, nearly
  all of it WebKit's, against 28 MiB for GNOME Terminal.
- **Throughput** was no longer the issue: 1.1 to 2.5 times slower than GNOME
  Terminal to display a large output.

GNOME Terminal draws its grid on the CPU with Cairo and Pango (VTE), and its
latency was close to Alacritty's and the most regular of the four terminals
measured: a GPU is not needed.

Set aside:

- **A GPU renderer (wgpu and glyphon).** A large stack, which fits badly in a
  GTK3 window, for a gain the measures did not call for: GNOME Terminal was
  faster than raterm on the CPU.
- **WebKit rendering offscreen (WPE, frames exported as DMA-BUF) composited
  into the grid.** The cleanest compositing, but WPE has no Rust bindings, and
  DMA-BUF GPU buffers crash on the Nvidia setup this project runs on.
- **Static blocks as snapshots** (`webkit_web_view_get_snapshot`), drawn as
  images, with a live web view only for videos, audio and selection in a
  block: fewer widgets to move, possibly later, if moving web views proves
  slow.
- **Keeping the web view and tuning it**: tried in October 2026 (see above).

### M6a: prototype

On a branch, behind `--native`: the screen and the history drawn with Pango
in the tao window, output and keys working, and `md` blocks in child web
views following the scrolling. It went on only if its median latency was
within 5 ms of GNOME Terminal's and its 90th percentile within 10 ms, its
idle memory without blocks under 100 MiB of PSS, its throughput not worse
than the web view's, and a block followed the scrolling without visible lag.

Results on Oct 21, 2026, against the web view and GNOME Terminal, 3 runs:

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

All the criteria were met (the latency within 4.0 ms of GNOME Terminal in
the median and at the 90th percentile, 52 MiB idle in one process, as fast
as the web view and up to twice as fast with colors), and M6b went on.
These measures polled the screen with grim, which added its own 10 to 30 ms
(see [Performance](Performance) for today's).

### M6b: parity

Selection and copy, primary selection, search, links, mouse reporting, zoom,
all block kinds, the alternate screen, the palette in the configuration.
Validated on Oct 22, 2026, each feature tried by hand as it came, then the
native view used daily as the default.

### M6c: switch

The native view became the only one on Oct 22, 2026. What went away: the web
view (`--web`, the page and its `app.js`, `wry`), and in the core what only
served the page: the JSON events of the screen diff and of the scrollback
and the window of 5,000 entries. A batch of output tells the view whether
anything changed, the new title and the new modes; the view reads the rest
from the terminal's state.

### Decisions along the way

- **The palette**: a `[colors]` section (Oct 21, 2026), at first over the
  colors of `user.css`, the stylesheet of the page. `user.css` went away on
  Oct 22, 2026: once it only gave colors, `[colors]` was a second place for
  the same thing.
- **GTK3 or GTK4** (WebKitGTK 6, without tao and wry): GTK3 until M6 was
  done, then measure again. On Oct 22, 2026, raterm displayed a large output
  as fast as GNOME Terminal and Terminator, and its latency was on par with
  Terminator's, which is GTK3 too: GTK3 is not what limits raterm, and it
  stays on GTK3.
- **No sandboxed iframe**: a block's web view has no iframe sandbox around
  it, so its navigation handler opens a link only on a click
  (`LinkClicked`), and refuses the navigations a document starts on its own
  (`<meta http-equiv="refresh">`).
