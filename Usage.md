# Usage

```sh
raterm                                  # runs $SHELL (or `shell` from the configuration)
raterm --title NAME -e COMMAND ARGS...
```

| Option | |
| --- | --- |
| `-T`, `--title TITLE` | initial window title (default `raterm`); a program resetting its title goes back to this one |
| `-e`, `--command COMMAND...` | program and arguments to run instead of the shell; takes all the remaining arguments, like in alacritty and xterm |
| `--web` | draw everything in a web view, as the first versions did; it goes away soon |

The options are the same as alacritty's, so scripts written for it work
unchanged:

```sh
raterm --title "$UUID" -e sh -c "TERMINAL_UUID=$UUID exec $SHELL"
```

## Default shortcuts

| Keys | Action |
| --- | --- |
| `Ctrl+Shift+C` | copy the selection |
| `Ctrl+Shift+V` | paste the clipboard |
| `Shift+Insert`, middle click | paste the primary selection |
| `Ctrl+Shift+F` | search |
| `Ctrl+=` (or `Ctrl++`), `Ctrl+-`, `Ctrl+0` | zoom in, out, reset |
| `Shift+PageUp`, `Shift+PageDown` | scroll by a page |

All of them can be changed or removed, and others added: see
[Configuration](Configuration#shortcuts).

## Scrollback

Lines that leave the screen by the top become part of a scrollback you scroll
with the mouse wheel or `Shift+PageUp`/`Shift+PageDown`; a thin indicator on
the right shows where you are while you scroll. While you
are scrolled up, new output does not move the view; typing brings you back to
the bottom. The scrollback keeps everything by default; `scrollback` in the
configuration sets a maximum number of lines and blocks, past which the
oldest are dropped.

On the alternate screen (vim, htop, less), there is no scrollback:
`Shift+PageUp`/`Shift+PageDown` go to the program.

## Selection and copy

Drag to select, double click a word, triple click a line, across lines and
rich blocks, over the whole scrollback. Selected text is shown inverted (see
`selection` in [Configuration](Configuration#colors)). Selecting puts the text
in the primary selection too.

When a selection spans rich blocks, copying puts their text in place of the
blocks: the Markdown source for Markdown blocks, the rendered text for HTML
blocks. Text selected inside a single block is copied as is; there is one
selection at a time, in a block or in the terminal.

## Search

`Ctrl+Shift+F` opens a search box at the top right. Matches are highlighted as
you type, case-insensitively, and the view jumps to the most recent one.
`Enter` goes to the previous (older) match, `Shift+Enter` to the next one,
`Escape` closes the box. The search covers the terminal's text and the text
of Markdown and HTML blocks.

## Links

URLs written in the output (`http://` and `https://`) and OSC 8 hyperlinks are
underlined when hovered, and open with `Ctrl+click` (a plain click is left to
selecting text). Links inside rich blocks open with a plain click. Links open
in your desktop's default handler (`xdg-open`), never inside raterm, and only
`http`, `https` and `mailto` links open at all.

## Images

A click on an image (or SVG) block shows it full window over the terminal.
`Escape`, the close button or any click brings the terminal back; keys go to
the viewer while it is open. `[images] max_height` in the configuration caps
how tall images, SVG and videos are in the flow.

## Videos and audio

Video and audio blocks have the usual player controls. Keys always go to the
terminal, so use the controls (not `Space`) to pause. See
[Rich output](Rich-output#videos-and-audio) for how they reach raterm.

## Mouse in programs

Programs that ask for mouse events (vim with `set mouse=a`, htop, tmux, mc...)
get clicks, drags, motion and the wheel over the grid, in the SGR or legacy
xterm encoding, with `Shift`, `Alt` and `Ctrl`. Hold `Shift` to select text
with the mouse anyway.

On the alternate screen, programs that do not ask for the mouse but keep the
alternate scroll mode (less, man) get the wheel as arrow keys, three lines per
notch.

## New windows

The `new_window` action (not bound by default) opens another raterm window in
the current directory of the shell, like alacritty's `clone-terminal`:

```toml
[keys]
"ctrl+shift+e" = "new_window"
```
