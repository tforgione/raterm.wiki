# Spec: rich output

Part of the [specification](Spec).

## Protocol

A single proprietary OSC sequence, number `7117` (outside of the ranges used by
xterm, iTerm2 and kitty), with a base64 payload so that the content never needs
escaping:

```
ESC ] 7117 ; <kind> [; <k>=<v> ...] ; <base64> BEL
```

`ST` (`ESC \`) is accepted as a terminator instead of `BEL`. The optional keys
are `w` (maximum width in columns), `h` (maximum height in lines), `id`
(identifier to replace an existing block). The base64 payload is limited to
8 MB; beyond that, the block is ignored and a warning is logged.

| kind | payload | rendering |
| --- | --- | --- |
| `html` | HTML fragment | inserted as is in an isolated container (see security) |
| `md` | Markdown (CommonMark + GFM tables) | converted to HTML on the Rust side with `comrak`, then as `html` |
| `svg` | SVG document | inserted inline, sized to the terminal's width without `w` |
| `img` | `mime=<type>` + bytes | `<img>` tag with a data URL, resized to the terminal's width |
| `video` | `mime=<type>` + bytes, or `src=path` + absolute path of a local file | `<video>` tag with controls; a local file is served by `raterm`'s media server (see security) |

Semantics:

- The block is inserted at the cursor position, as a line of variable height.
  The cursor moves to the line after the block.
- On the alternate screen, blocks are ignored (no rich rendering in vim).
- A block with an `id` replaces the previous block with the same `id` if there
  is one, otherwise it is inserted normally. This allows progress bars and
  tables that fill up.
- The text of `md` and `html` blocks uses the font `[blocks] font_family` at
  `[blocks] font_size` points (`sans-serif`, 12 by default), and follows the
  zoom; their code uses the terminal's font.
- The text of `md` blocks (paragraphs, headings, lists, code) fits in a
  centered column of `[markdown] max_width` columns (100 by default, 0 for the
  whole width); tables keep the terminal's whole width.
- `img`, `svg` and `video` blocks are limited in height by `[images]
  max_height` (in lines) in the config, on top of their `h` key. A click on one
  of them shows it full screen on a dark background; Escape, the cross at the
  top right or a click anywhere goes back to the terminal.
- The block is part of the scrollback, kept by the core like lines (see
  [Scrollback](Spec-Scrollback)): it is selectable, copyable (as plain text for
  `md`, as an image for `img`/`svg`) and kept in the session export.

Security: HTML is never run in the terminal's page itself. Each
`html`/`md`/`svg` block is rendered in an `<iframe sandbox>` without
`allow-scripts`, with `srcdoc` and an injected stylesheet, resized to the
height of its content through a `ResizeObserver` in the parent page. A program
writing to the terminal must never be able to run JavaScript in the `raterm`
process. `<a href>` links are opened through `xdg-open` by the Rust core, never
in the web view.

Videos: WebKitGTK's player goes through GStreamer (it needs
`gst-plugins-good`, and `gst-libav` for H.264) and only plays http(s),
`data:` or `blob:` URLs, neither `raterm://` nor `file://`. To play a local
file of any size with seeking, `raterm` runs a small HTTP server on
`127.0.0.1` (random port) that only serves the files announced by a `video`
block with `src=path`, by index, under a random 128-bit token, with `Range`
requests. The CSP only allows this server as a media source. `rat` sends the
path for a file and the base64 content from stdin. Over ssh
(`SSH_CONNECTION`), it refuses to emit a video: the path would name a remote
file that `raterm` cannot read, and the whole content would send megabytes
through the connection. `raterm` itself shows any video it receives.

Detection from programs: `raterm` exports `RATERM=1` and
`TERM_PROGRAM=raterm` in the shell's environment. `rat` and any compatible
script test this variable and fall back to plain text otherwise. `TERM` stays
`xterm-256color` so that existing programs work.

## Companion CLI tool: rat

Second binary of the same Cargo workspace, without any dependency on wry. It
reads a file or stdin, picks the `kind` from the extension or a flag, encodes
and writes the OSC 7117 sequence on stdout. Outside of `raterm` (no
`RATERM`), it falls back to a reasonable text output instead of polluting the
terminal.

| command | kind emitted | fallback outside raterm |
| --- | --- | --- |
| `rat file.md` or `rat --md -` | `md` | the raw Markdown |
| `rat page.html` or `--html` | `html` | the raw HTML |
| `rat image.png` (png, jpg, gif, webp) | `img` | the file's path |
| `rat video.mp4` (mp4, webm, mkv, ogv) | `video` | the file's path |
| `rat drawing.svg` | `svg` | the file's path |

Options: `--width N`, `--height N`, `--id NAME` (mapped to the protocol's
keys), `--force` to emit the sequence even without `RATERM`.

Intended use:

```
rat report.md
cargo bench | raterm-plot | rat --svg -      # a future tool emits SVG
curl -s https://… | rat --html -
```

The images of a Markdown file are embedded by `rat` as `data:` URLs before
sending, since blocks read neither files nor the network: local images (paths
relative to the file), and with `--allow-network` http(s) images, which `rat`
downloads itself; `raterm` never accesses the network. Code blocks and spans
are left untouched.

The Markdown conversion happens in `raterm` and not in `rat`: this keeps `rat`
tiny and lets any shell script emit `md` with a `printf` and `base64`, without
depending on the binary. This recipe is documented in the README (ten lines of
bash).
