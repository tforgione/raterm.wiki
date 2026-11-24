# Configuration

raterm reads `$XDG_CONFIG_HOME/raterm/config.toml` (usually
`~/.config/raterm/config.toml`), if it exists, when a window opens: changes
apply to new windows.

If `config.toml` cannot be read (a syntax error, an unknown key, a value of the
wrong type), raterm prints the error on its standard error and uses the
defaults for everything. Unknown keys are errors on purpose, so that typos do
not go unnoticed.

## config.toml

| Key | Type | Default | |
| --- | --- | --- | --- |
| `shell` | string | `$SHELL`, or `/bin/sh` | program started in the terminal (overridden by `-e`) |
| `scrollback` | integer | unbounded | lines and rich blocks kept in the scrollback |
| `bold_is_bright` | bool | `false` | bold text in one of the 8 normal colors uses its bright variant |
| `dynamic_title` | bool | `true` | the window title follows the title set by programs (OSC 0/2) |
| `selection_scroll_max` | integer | `200` | lines a second the view scrolls at most while a selection is dragged above or below it; it starts at 25 and speeds up the longer the pointer stays out |
| `font.family` | string | `"monospace"` | font family, as fontconfig names it |
| `font.size` | number | `10.5` | font size, in points |
| `cursor.style` | string | `"block"` | `block`, `bar` or `underline` |
| `cursor.blink` | bool | `false` | |
| `window.decorations` | bool | `true` | window title bar and borders |
| `window.opacity` | number | `1` | opacity of the default background of the grid, from `0` to `1`; cells with a background color, and blocks with `blocks.background`, stay opaque |
| `background.image` | path | unset | image under the grid: absolute, `~/…`, or relative to the configuration's directory; PNG or JPEG; not drawn on macOS yet |
| `background.fit` | string | `"cover"` | `cover` (fills the window, cropped), `contain` (whole, on `colors.background`) or `tile` |
| `background.tint` | number | `0.7` | opacity of `colors.background` over the image, from `0` (the image as is) to `1` (hidden) |
| `images.max_height` | integer | unset | maximum height of image, SVG and video blocks, in lines |
| `blocks.font_family` | string | `"sans-serif"` | font of the text of Markdown and HTML blocks; their code uses `font.family` |
| `blocks.font_size` | number | `12` | its size, in points; zooming applies to blocks created afterwards |
| `blocks.padding` | integer | unset | columns around the text of Markdown blocks: set, a block is only as wide as its text (or widest table) plus this on each side, centered; unset, the whole width |
| `blocks.background` | color | unset | opaque background of blocks, as `"#rrggbb"`; unset, blocks are transparent and the terminal's background shows |
| `blocks.renderer` | string | `"auto"` | how WebKit renders blocks: `"fallback"` is lighter (about 200 MiB less with blocks in view) but transparent blocks smear at every repaint (a selection, the focus, a new block); `"dmabuf"` does not smear; `"auto"` takes the fallback where blocks can be opaque without it showing (no `background.image`, `window.opacity` of `1`, or `blocks.background` set), `"dmabuf"` otherwise |
| `markdown.max_width` | integer | `120` | width of the centered column of text of Markdown blocks, in columns; `0` for the whole width |
| `colors` | table | | the palette, see below |
| `keys` | table | | shortcuts, see below |

The cursor is always drawn hollow when the window does not have the focus.
Programs can change its shape and blinking (the DECSCUSR sequence, which vim
uses for a bar in insert mode); `cursor.style` and `cursor.blink` are what
they go back to.

Markdown blocks read in a centered column of `markdown.max_width` columns:
paragraphs, headings, lists, quotes and code blocks. Tables keep the whole
width of the terminal, centered when they are narrower, so that wide tables
stay readable. HTML blocks are not affected.

The font family must be the exact name fontconfig knows, which can differ from
what other terminals accept: `fc-list : family` lists them (for instance
`UbuntuMono Nerd Font`, not `Ubuntu Mono Nerd Font`).

A complete example:

```toml
scrollback = 20000
bold_is_bright = true
dynamic_title = false
selection_scroll_max = 100

[font]
family = "UbuntuMono Nerd Font"
size = 11

[cursor]
style = "bar"
blink = true

[window]
decorations = false

[images]
max_height = 30

[markdown]
max_width = 80

[blocks]
font_family = "Ubuntu"
font_size = 13

[keys]
"ctrl+shift+e" = "new_window"
```

## Colors

The `[colors]` table sets the palette, in the same format as alacritty's
(without its sections), each color written `#rrggbb`:

```toml
[colors]
foreground = "#eaeaea"
background = "#151618"
cursor = "#eaeaea"
selection = "#eaeaea"        # background of selected text, the foreground by default
selection_text = "#151618"   # selected text, the background by default
normal = ["#000000", "#cd0000", "#00cd00", "#cdcd00", "#7aa6da", "#cd00cd", "#3465a4", "#e5e5e5"]
bright = ["#666666", "#ff0000", "#00ff00", "#ffff00", "#5c5cff", "#ff00ff", "#00ffff", "#ffffff"]
```

Every key is optional: a color left unset keeps the default theme's, a dark
one with `#d8dee9` text on `#151618`, and selected text inverted. Colors of the 256-color palette above 15 and
24-bit colors are used as programs send them. Rich blocks pick up the colors
when they are created, and Markdown code blocks are highlighted with the
palette: comments `bright[0]`, strings `normal[2]`, numbers and constants
`normal[3]`, keywords `normal[5]`, functions `normal[4]`, types `normal[6]`,
HTML tags `normal[1]`.

## Shortcuts

The `[keys]` table maps a key combination to an action, merged over the
default shortcuts:

```toml
[keys]
"ctrl+shift+e" = "new_window"           # an action
"f13" = { send = "\u001b[25~" }         # text sent to the program, as if typed
"ctrl+shift+t" = { command = ["clone-terminal"] }  # a program to start
"shift+insert" = "none"                 # removes a default shortcut
```

A combination is modifiers and a key joined with `+`: modifiers are `ctrl`,
`alt`, `shift` and `super`, in any order and any case. Keys are the character
they type (`c`, `=`, `+`, `-`) or their name in lowercase (`pageup`,
`pagedown`, `insert`, `delete`, `home`, `end`, `enter`, `tab`, `escape`,
`backspace`, `space`, `arrowup`, `f1`...). Digits are matched by position on
the keyboard (`ctrl+0` works on AZERTY too), and numeric keypad keys are named
`numpad0` to `numpad9`, `numpadenter`, `numpadadd`, etc.

A `command` is a program and its arguments, started in the shell's current
directory without a shell (no `~`, variables or quotes to expand) and
detached from raterm.

Actions:

| Action | Default keys | |
| --- | --- | --- |
| `copy` | `ctrl+shift+c` | copy the selection |
| `paste` | `ctrl+shift+v` | paste the clipboard |
| `paste_selection` | `shift+insert` | paste the primary selection (also the middle click) |
| `search` | `ctrl+shift+f` | open the search box |
| `zoom_in` | `ctrl+=`, `ctrl++` | |
| `zoom_out` | `ctrl+-` | |
| `zoom_reset` | `ctrl+0` | |
| `scroll_page_up` | `shift+pageup` | on the alternate screen, the key goes to the program |
| `scroll_page_down` | `shift+pagedown` | idem |
| `new_window` | | a new window in the shell's current directory |
| `none` | | removes the shortcut: the key goes to the program |
