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
(identifier to replace an existing block). The sequence's payload is limited
to 8 MiB; beyond that, the block is ignored and a warning is logged.

| kind | payload | rendering |
| --- | --- | --- |
| `html` | HTML fragment | inserted as is in an isolated container (see security) |
| `md` | Markdown (CommonMark + GFM tables, autolinks and alerts like `> [!WARNING]`) | converted to HTML on the Rust side with `comrak`, then as `html` |
| `svg` | SVG document | shown as an image (`<img>` with a data URL), so it never runs scripts nor loads resources; sized to the terminal's width without `w` |
| `img` | `mime=<type>` + bytes | `<img>` tag with a data URL, resized to the terminal's width |
| `video` | `mime=<type>` + bytes, or `src=path` + absolute path of a local file | `<video>` tag with controls; a local file is served by `raterm`'s media server (see security) |
| `audio` | as `video` | `<audio>` tag with controls, served like videos |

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
- Blocks are transparent: the terminal's background shows through them, as
  under the text (decided on Oct 24, 2026, after opaque ones from Oct 22).
  `[blocks] background` (`#rrggbb`) sets them apart from the text with an
  opaque color, even when the window is translucent.
- With `[blocks] padding` (in columns), an `md` block is only as wide as its
  column of text, or its widest table, plus that padding on each side,
  centered: on its sides, the terminal's background shows (an image, or the
  desktop through a translucent window). Its web view measures the natural
  width of its tables (`max-content`, whatever its own width) as it
  measures its height. Unset, blocks take the whole width (decided on Oct
  22, 2026).
- The text of `md` blocks (paragraphs, headings, lists, code) fits in a
  centered column of `[markdown] max_width` columns (120 by default, 0 for the
  whole width); tables keep the terminal's whole width.
- `img`, `svg` and `video` blocks are limited in height by `[images]
  max_height` (in lines) in the config, on top of their `h` key. A click on one
  of them shows it full screen on a dark background; Escape, the cross at the
  top right or a click anywhere goes back to the terminal.
- The block is part of the scrollback, kept by the core like lines (see
  [Scrollback](Spec-Scrollback)): it is selectable, copied as text (the
  Markdown source for `md`, the rendered text for `html`) and kept in the
  session export.

Security: a program writing to the terminal must never be able to run
JavaScript in the `raterm` process. Each block is a WebKit web view of its
own, whose document is the block alone, loaded from a string with raterm's
stylesheet: the scripts of the document never run (JavaScript markup
disabled), and its content security policy (`default-src 'none'`) only
allows inline styles, `data:` images and the media server. raterm's own
scripts in it (measuring its height, highlighting the matches of a search)
run from the API. An SVG is shown as an `<img>`, which never runs scripts.
`<a href>` links open on a click only, through `xdg-open` by the Rust core
(http, https and mailto only, and only printable ASCII without spaces,
double quotes, backticks nor backslashes: a valid URL encodes them, and the handler, such as
`explorer.exe` in WSL, may hand the URL on through command lines whose
quoting rules differ; the same goes for Ctrl+click on the grid, whose OSC 8
targets come from the program as they are); every other navigation is refused, among
them those a document starts on its own (`<meta http-equiv="refresh">`).
Only the document itself loads (`about:blank`, loaded from a string, and
its anchors): a
`data:` page would not carry the block's policy, and could load remote
images. WebKit refuses top-level `data:` pages too, but the block does not
rely on it.
The web views of blocks share one web process, apart from raterm's
(decided on Oct 22, 2026): one process per block in view took about
200 MiB each. Blocks are then not isolated from each other by process,
which is accepted as they run no script and all come from the same
terminal.

Videos and audio: WebKitGTK's player goes through GStreamer (it needs
`gst-plugins-good`, and `gst-libav` for H.264) and only plays http(s),
`data:` or `blob:` URLs, neither `raterm://` nor `file://`. To play a local
file of any size with seeking, `raterm` runs a small HTTP server on
`127.0.0.1` (random port) that only serves the files announced by a `video`
or `audio` block with `src=path`, by index, under a random 128-bit token, with `Range`
requests. The CSP only allows this server as a media source. `rat` sends the
path for a file and the base64 content from stdin. Over ssh
(`SSH_CONNECTION`), it refuses to emit a video or audio: the path would name
a remote file that `raterm` cannot read, and the whole content would send
megabytes through the connection. `raterm` itself plays any video or audio it
receives.

Detection from programs: `raterm` exports `RATERM=1` and
`TERM_PROGRAM=raterm` in the shell's environment, and `COLORTERM=truecolor`
as other terminals do, which tmux needs to pass 24-bit colors on (and with
them the ids of kitty's placeholders, see [Graphics](Spec-Graphics)). `rat` and any compatible
script test this variable and fall back to plain text otherwise. `TERM` stays
`xterm-256color` so that existing programs work.

## Companion CLI tool: rat

Second binary of the same Cargo workspace, without GTK nor WebKit. It
reads a file or stdin, picks the `kind` from the extension or a flag, encodes
and writes the OSC 7117 sequence on stdout. Outside of `raterm` (no
`RATERM`), it falls back to a reasonable text output instead of polluting the
terminal.

| command | kind emitted | fallback outside raterm |
| --- | --- | --- |
| `rat file.md` (md, markdown) or `--md` | `md` | the raw Markdown |
| `rat page.html` (html, htm) or `--html` | `html` | the raw HTML |
| `rat image.png` (png, jpg, jpeg, gif, webp) or `--img` | `img` | the file's path |
| `rat video.mp4` (mp4, m4v, webm, mkv, ogv) or `--video` | `video` | the file's path |
| `rat sound.mp3` (mp3, m4a, ogg, oga, opus, flac, wav) or `--audio` | `audio` | the file's path |
| `rat drawing.svg` or `--svg` | `svg` | the file's path |

The kind flags are needed to read stdin (`-`). Other options: `--width N`,
`--height N`, `--id NAME` (mapped to the protocol's keys), `--allow-network`
(see below), `--force` to emit the sequence even without `RATERM`.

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
