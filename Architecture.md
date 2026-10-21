# Architecture

raterm is a single Rust process with two main threads: one reads the pty, the
other runs the window's event loop. The window shows a web view (wry, on
WebKitGTK) whose page is embedded in the binary.

```
program ──bytes──▶ pty ──▶ core (Rust) ──JSON events──▶ web view (HTML/CSS/JS)
                    ▲                                         │
                    └────────── input, paste, resize ◀────────┘
```

The page holds no terminal state: it applies the core's events to the DOM and
sends back what the user does.

## Modules

The core is a library, tested without any window (`cargo test` needs no
display):

| Module | |
| --- | --- |
| `pty` | spawns the program in a pty (`portable-pty`), writes input, propagates resizes |
| `rich` | a streaming filter in front of the ANSI parser that extracts OSC 7117 sequences, across read boundaries, and renders blocks (Markdown with `comrak`) |
| `term` | the terminal state, delegated to `alacritty_terminal`; diffs the screen and produces the events below |
| `media` | the registry of local video and audio files and the HTTP server that streams them |
| `session` | ties a pty and a terminal together, so that the view only passes messages |
| `config` | `config.toml` |

The binary adds `view`, the only module that knows about wry and tao, and the
page itself: `index.html`, `style.css` and `app.js`, vanilla, without framework,
bundler or dependency, served from the binary under `raterm://app/`.

## From the core to the page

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

## From the page to the core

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

## Design decisions

- **Scrollback in the core, a window of it in the DOM.** `alacritty_terminal`'s
  history is drained after each batch into the core's own scrollback, of
  numbered entries, unbounded by default. The page holds at most 5,000 of
  them as static DOM, between two spacers that stand for the others, and asks
  the core for more as you scroll: a DOM line costs 4.5 KiB and slows every
  frame down past 10,000 lines (see [Spec-Scrollback](Spec-Scrollback)).
  Native selection and zoom work on the window; search goes through the core.
  Soft-wrapped lines are joined, so that they rewrap with the window and copy
  as one line.
- **The alternate screen is a separate fixed grid**, shown instead of the flow
  while a full-screen program runs; the flow comes back when it exits.
- **Blocks at the cursor.** To insert a block, the core scrolls everything
  above the cursor into the scrollback (CSI S), so that the block lands right
  after the output it follows. Empty rows below the prompt are hidden, so that
  output stays in view right above the prompt.
- **The grid is kept by the page.** Glyphs missing from the configured font
  come from fallback fonts with other widths and heights: lines have the
  font's natural height as a fixed value, and fallback glyphs of the wrong
  width are boxed to their cells, measured once and cached.
- **Keyboard through a hidden textarea**, so that dead keys and input methods
  work; special keys and shortcuts are encoded from `keydown`.

## Security

A program writing to the terminal must never run code in raterm, and the page
must never reach the network.

- HTML and Markdown blocks are rendered in `<iframe sandbox>` without
  `allow-scripts`, with `allow-same-origin` only so that the page can size them
  to their content. WebKit runs no listener on such a document, even one added
  by the page: clicks inside blocks are handled through navigation instead.
- SVG blocks are shown as images, which run no scripts and load nothing.
- The page's content security policy only allows inline styles and `data:`
  images for blocks, and media from raterm's own media server.
- A click on a link in a block makes the block navigate: the navigation handler
  refuses every navigation but the app and the blocks themselves, and passes
  `http`, `https` and `mailto` URLs to `xdg-open`. Blocks cannot navigate on
  their own: the sandbox blocks `<meta http-equiv="refresh">`.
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
