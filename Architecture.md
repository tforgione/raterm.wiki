# Architecture

raterm is a single Rust process with two main threads: one reads the pty and
updates the terminal state, the other runs the window's event loop and draws
it. The grid is drawn by GTK with Pango, straight from the core's state; rich
blocks are WebKit web views placed in the flow, and WebKit only starts with
the first block.

```
program ──bytes──▶ pty ──▶ core (Rust) ──redraw──▶ view: Pango grid + block web views
                    ▲                                         │
                    └────────── input, paste, resize ◀────────┘
```

## Modules

The core is a library, tested without any window (`cargo test` needs no
display):

| Module | |
| --- | --- |
| `pty` | spawns the program in a pty (`portable-pty`), writes input, propagates resizes |
| `rich` | a streaming filter in front of the ANSI parser that extracts OSC 7117 sequences, across read boundaries, and renders blocks (Markdown with `comrak`) |
| `term` | the terminal state, delegated to `alacritty_terminal`; diffs the screen and produces events |
| `history` | the scrollback: numbered entries, lines and blocks, unbounded by default |
| `media` | the registry of local video and audio files and the HTTP server that streams them |
| `session` | ties a pty and a terminal together, so that the view only passes messages |
| `config` | `config.toml` |

The binary adds the views, the only modules that know about the window:

- `native`: the default view, a `tao` window holding a GTK drawing area for
  the grid and, over it, the web views of the blocks (`webkit2gtk`). It draws
  the screen and the scrollback, and handles selection, search, links, the
  mouse and the keys itself.
- `view`: the web view of the first versions, behind `--web`, where an HTML
  page embedded in the binary (`index.html`, `style.css`, `app.js`, served
  under `raterm://app/`) draws everything. It goes away with M6c (see
  [Spec-Native-grid](Spec-Native-grid)).

## Design decisions

- **Scrollback in the core.** `alacritty_terminal`'s history is drained after
  each batch into the core's own scrollback, of numbered entries, unbounded by
  default (see [Spec-Scrollback](Spec-Scrollback)). The view only draws the
  rows on screen, so the size of the scrollback costs memory, not speed.
  Soft-wrapped lines are joined, so that they rewrap with the window and copy
  as one line.
- **Selection and search on the flow.** A selection goes from an entry of the
  scrollback to a row of the screen, across blocks, which copy as their text.
  Search goes through the core, over the text and the blocks; in a block,
  the matches are highlighted by a script of raterm (the CSS Custom Highlight
  API), not by the block's document.
- **Blocks at the cursor.** To insert a block, the core scrolls everything
  above the cursor into the scrollback (CSI S), so that the block lands right
  after the output it follows. A block's web view takes the height of its
  content, which it reports through its document's title.
- **Fallback glyphs in their cells.** Glyphs missing from the configured font
  come from fallback fonts with other widths and heights: rows keep the
  height of a cell, and outside ASCII each cell is drawn at its own place, so
  that the rest of the line stays on the grid.
- **The alternate screen** is drawn by the same renderer, without scrollback.

## The web view (`--web`)

The page holds no terminal state: it applies the core's events to the DOM and
sends back what the user does.

### From the core to the page

After each batch of bytes read from the pty, the core sends a JSON array of
events, evaluated as `raterm.events([...])`:

| Event | |
| --- | --- |
| `{"type": "lines", "height": 24, "rows": [{"y": 3, "runs": [...], "wrap": true}]}` | screen rows that changed since the last batch, and the screen height |
| `{"type": "scroll_out", "entry": 42, "line": {"runs": [...], "wrap": false}}` | a row that left the main screen by the top, kept by the core as entry 42 of the scrollback; the next row of a soft-wrapped line continues the same entry |
| `{"type": "alt", "on": true}` | the alternate screen was entered or left |
| `{"type": "mode", "app_cursor": true}` | application cursor mode, which changes the sequences of the arrow keys |
| `{"type": "title", "title": "vim"}` | a title set by the program (empty to reset it) |
| `{"type": "block", "entry": 43, "kind": "md", "content": "...", "id": "...", "w": 40, "h": 10, "text": "...", "replace": true}` | a rich block, entry 43 of the scrollback (`replace`: in place of that entry, the last block with this id) |
| `{"type": "history", "first": 0, "next": 44}` | the entries the scrollback keeps |
| `{"type": "entries", "entries": [{"entry": 7, "line": {...}}, {"entry": 8, "block": {...}}]}` | entries the page asked for |
| `{"type": "found", "entry": 12, "start": 4, "end": 9}` | the next match of a search (`entry` past the scrollback: a row of the screen; `null`: none) |

A line is a list of runs, consecutive cells with the same style:
`{"text": "...", "fg": "var(--c1)", "bg": "#ff8800", "class": "b u", "link": "https://..."}`.
`class` lists `b` (bold), `i` (italic), `u` (underline), `s` (strikethrough),
`d` (dim), `h` (hidden), `wide` (two cells per character) and `cursor`.
Colors 0 to 15 are CSS variables, the others are sent as they are.

The page batches events with `requestAnimationFrame`, never one DOM update per
byte. Output after a quiet moment (50 ms), like the echo of a key, is applied
at once instead: waiting for the next frame cost half a frame of latency.

### From the page to the core

Through `window.ipc.postMessage(JSON)`:

| Message | |
| --- | --- |
| `{"type": "input", "data": "..."}` | typed keys, already encoded as terminal sequences |
| `{"type": "paste", "data": "..."}` | pasted text, wrapped in bracketed paste mode when the program asked for it (and stripped of `ESC`) |
| `{"type": "resize", "cols": 80, "rows": 24}` | the new size, computed from the measured cell size |
| `{"type": "open_url", "url": "..."}` | a link to open with `xdg-open` |
| `{"type": "paste_primary"}` | paste the primary selection, read through GTK |
| `{"type": "new_window"}` | open another window in the shell's directory |
| `{"type": "entries", "from": 7, "count": 1000}` | entries of the scrollback to show |
| `{"type": "search", "query": "...", "entry": 12, "at": 4, "backwards": true}` | the match next to a position (`entry` null: from the end) |

## Security

A program writing to the terminal must never run code in raterm, and raterm
must never reach the network.

- Each block is a document of its own, loaded from a string: scripts of the
  document never run (JavaScript markup disabled), and its content security
  policy only allows inline styles, `data:` images and media from raterm's
  own media server. In the web view, blocks are `<iframe sandbox>` without
  `allow-scripts`.
- SVG blocks are shown as images, which run no scripts and load nothing.
- Blocks do not navigate: a click on a link passes `http`, `https` and
  `mailto` URLs to `xdg-open`, and every other navigation is refused, among
  them those a block starts on its own (`<meta http-equiv="refresh">`).
- Local videos and audio: WebKit's media player only reads http(s), `data:`
  and `blob:` URLs. raterm serves them on `127.0.0.1`, on a random port, only
  the files announced by a block, by index, under a random 128-bit token, with
  `Range` requests for seeking.
- Pasted text has its `ESC` characters removed in bracketed paste mode, so
  that it cannot close the bracket and run commands.

## Platform workarounds

- On Wayland with Nvidia drivers, WebKitGTK's DMA-BUF renderer crashes with
  `Error 71 (Protocol error)`: raterm sets `WEBKIT_DISABLE_DMABUF_RENDERER=1`
  unless it is already set.
