# Rich output

Any program can insert a rich block in raterm by writing a single escape
sequence to the terminal. `rat` is a ready-made tool for it, but a few lines of
shell are enough too.

## The escape sequence

```
ESC ] 7117 ; <kind> [; <key>=<value> ...] ; <base64> BEL
```

It is an OSC (operating system command) sequence with the number 7117, outside
the ranges used by xterm, iTerm2 and kitty. `ST` (`ESC \`) works as a
terminator in place of `BEL`. The payload is base64, so that the content never
needs escaping.

| Kind | Payload | Shown as |
| --- | --- | --- |
| `md` | Markdown: CommonMark, GFM tables and autolinks, raw HTML | rendered, like `html`; fenced code blocks are highlighted after their language (` ```rust `) |
| `html` | an HTML fragment | in a sandboxed frame |
| `svg` | an SVG document | an image, as wide as the terminal unless `w` is set |
| `img` | image bytes, with `mime=image/...` (png, jpeg, gif, webp) | an image |
| `video` | video bytes with `mime=video/...`, or with `src=path` the absolute path of a local file | a video player |
| `audio` | as `video`, with `mime=audio/...` | an audio player |

Optional keys:

| Key | |
| --- | --- |
| `w` | maximum width, in columns |
| `h` | maximum height, in lines |
| `id` | an identifier: a block with the `id` of a previous block replaces it |
| `mime` | MIME type, required for `img`, `video` and `audio` |
| `src` | `path` for a video or audio file sent by path |

Unknown keys are ignored, reserved for later versions. A sequence whose payload
exceeds 8 MiB, or that is invalid (unknown kind, bad base64, bad MIME type), is
dropped, with a message on raterm's standard error.

## Where blocks go

A block is inserted at the cursor, like a line of variable height: the output
above the cursor moves into the scrollback, the block follows, and the cursor
starts a new line below it. Blocks are part of the scrollback, which keeps
`scrollback` lines and blocks.

A block with a known `id` replaces the previous block with that `id` in place,
without moving the cursor: progress bars, tables that fill up.

```sh
for i in 10 50 100; do
    printf '<progress value="%s" max="100"></progress> %s%%' "$i" "$i" | rat --html --id progress -
    sleep 1
done
```

On the alternate screen (vim, htop, less), blocks are ignored.

## Detecting raterm

raterm exports `RATERM=1` and `TERM_PROGRAM=raterm` to the programs it runs.
`TERM` stays `xterm-256color`, so that existing programs work as usual. A
program should only emit blocks when `RATERM` is set, and fall back to plain
text otherwise, as `rat` does.

ssh does not forward environment variables by default: on a remote machine,
`RATERM` is unset unless you forward it (`SendEnv RATERM` in your ssh client
configuration, `AcceptEnv RATERM` on the server). The escape sequence itself
goes through ssh fine.

## rat

```sh
rat FILE              # kind guessed from the extension
rat --md -            # from stdin
```

| Option | |
| --- | --- |
| `--md`, `--html`, `--svg`, `--img`, `--video`, `--audio` | kind of the input, instead of guessing from the extension |
| `--width N`, `--height N` | the `w` and `h` keys |
| `--id NAME` | the `id` key |
| `--allow-network` | download the http(s) images of a Markdown file, to inline them |
| `--force` | emit the block even when `RATERM` is not set |

Extensions: `.md`, `.markdown`, `.html`, `.htm`, `.svg`, `.png`, `.jpg`,
`.jpeg`, `.gif`, `.webp`, `.mp4`, `.m4v`, `.webm`, `.mkv`, `.ogv`, `.mp3`,
`.m4a`, `.ogg`, `.oga`, `.opus`, `.flac`, `.wav`. Image, video and audio
formats are checked from the file's first bytes.

### Images in Markdown

Blocks can neither read files nor access the network, so `rat` inlines the
images of a Markdown file as `data:` URLs before sending it:

- local images, with paths relative to the Markdown file (or to the current
  directory for stdin), absolute paths too;
- with `--allow-network`, http(s) images, which `rat` downloads itself (10
  seconds and 8 MiB at most each). It is opt-in: downloading the images of a
  document you did not write tells their servers your address. raterm itself
  never accesses the network.

Code blocks and code spans are left alone, and images that cannot be read are
left as they are, with a warning. The whole block stays within the 8 MiB
limit. Images inlined by a script emitting the sequence itself must be inlined
by that script the same way.

Outside raterm, `rat` prints Markdown and HTML as is, and the path of images,
videos and audio files.

## Videos and audio

A local video or audio file is sent by path (`src=path`): raterm reads it
itself, so it can be of any size and seeking works. From stdin, the file is
sent whole, like other blocks, within the 8 MiB limit, and takes a few seconds
to load. Over ssh (`SSH_CONNECTION` set), `rat` refuses to send videos and
audio: the path would name a file on the remote machine, and sending the whole
file would push megabytes through the connection. raterm itself plays any
video or audio it receives.

Playing them needs GStreamer plugins: see [Installation](Installation). The
player of an Opus file shows a duration of 0:00, though GStreamer finds it
when reading the file directly.

## Emitting blocks from your own scripts

In shell:

```sh
# Shows a Markdown file as a rich block in raterm, as plain text elsewhere.
md() {
    if [ -n "$RATERM" ]; then
        printf '\033]7117;md;%s\a' "$(base64 -w0 < "$1")"
    else
        cat "$1"
    fi
}
```

In Python:

```python
import base64, os, sys

def show_html(html: str) -> None:
    if os.environ.get("RATERM"):
        payload = base64.b64encode(html.encode()).decode()
        sys.stdout.write(f"\x1b]7117;html;{payload}\a")
    else:
        sys.stdout.write(html)
    sys.stdout.flush()
```

Blocks cannot run scripts or load anything from the network: an HTML block must
inline its styles, and its images as `data:` URLs. See
[Architecture](Architecture#security).
