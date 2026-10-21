# Spec: native grid

Part of the [specification](Spec). Milestone M6.

Proposed on Oct 21, 2026: the terminal's text is drawn natively by GTK with
Pango, and only rich blocks go through WebKit, as child web views placed in
the flow. The page stops drawing the grid. This is tried first as a
prototype on a branch, and adopted only if its measures meet the criteria of
[M6a](#m6a-prototype); until then, the web view keeps drawing everything.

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
  block's text, as today.
- **Search** uses the core's search (M5); matches are drawn by the renderer.
- **Links**: the renderer knows the runs with a link; Ctrl+click opens them
  through `xdg-open` as today.
- **Colors** come from the configuration (a palette in `config.toml`), as
  `user.css` no longer reaches the grid; `user.css` still styles the blocks.
- **Alternate screen**: the same renderer, without history.

What goes away: the grid, scrollback window and input code of `app.js`, and
the events `lines`, `scroll_out`, `entries`. What stays: the core, the rich
block rendering of `rich.rs`, the media server, `rat`.

Security does not change for blocks (sandbox without scripts, CSP, no network,
links through `xdg-open`); the text of the terminal no longer goes through a
web page at all.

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

### M6b: parity

Selection and copy, primary selection, search, links, mouse reporting, zoom,
all block kinds, the alternate screen, the palette in the configuration.
Criterion: a working day in the native view, as for M1.

### M6c: switch

The native view becomes the only one; the grid code of the page goes away.

## Dependencies

`gtk` already gives Cairo and Pango (`gtk::cairo`, `gtk::pango`); the child
web views need the `webkit2gtk` crate directly, already pulled by `wry` in the
same version (2.0). No other crate.

## Open questions

1. The palette in `config.toml`: its format, and whether raterm reads the
   colors of an existing `user.css` once, to move them.
2. GTK3, as with tao today, or GTK4 (WebKitGTK 6), which would mean leaving
   tao: to decide before M6b, not for the prototype.
