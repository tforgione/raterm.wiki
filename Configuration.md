# Configuration

raterm reads two files from `$XDG_CONFIG_HOME/raterm/` (usually
`~/.config/raterm/`), both optional:

- `config.toml`: behavior, font, cursor, shortcuts;
- `user.css`: colors and any other style, loaded after raterm's own stylesheet.

Both are read when a window opens: changes apply to new windows.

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
| `font.family` | string | `"monospace"` | font family, as fontconfig names it |
| `font.size` | number | `10.5` | font size, in points |
| `cursor.style` | string | `"block"` | `block`, `bar` or `underline` |
| `cursor.blink` | bool | `false` | |
| `window.decorations` | bool | `true` | window title bar and borders |
| `images.max_height` | integer | unset | maximum height of image, SVG and video blocks, in lines |
| `blocks.font_family` | string | `"sans-serif"` | font of the text of Markdown and HTML blocks; their code uses `font.family` |
| `blocks.font_size` | number | `12` | its size, in points; zooming applies to blocks created afterwards |
| `markdown.max_width` | integer | `100` | width of the centered column of text of Markdown blocks, in columns; `0` for the whole width |
| `keys` | table | | shortcuts, see below |

The cursor is always drawn hollow when the window does not have the focus.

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

## Shortcuts

The `[keys]` table maps a key combination to an action, merged over the
default shortcuts:

```toml
[keys]
"ctrl+shift+e" = "new_window"           # an action
"f13" = { send = "\u001b[25~" }         # text sent to the program, as if typed
"shift+insert" = "none"                 # removes a default shortcut
```

A combination is modifiers and a key joined with `+`: modifiers are `ctrl`,
`alt`, `shift` and `super`, in any order and any case. Keys are the character
they type (`c`, `=`, `+`, `-`) or their name in lowercase (`pageup`,
`pagedown`, `insert`, `delete`, `home`, `end`, `enter`, `tab`, `escape`,
`backspace`, `space`, `arrowup`, `f1`...). Digits are matched by position on
the keyboard (`ctrl+0` works on AZERTY too), and numeric keypad keys are named
`numpad0` to `numpad9`, `numpadenter`, `numpadadd`, etc.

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

## user.css

Colors are CSS variables, set on `:root`:

| Variable | Default | |
| --- | --- | --- |
| `--fg`, `--bg` | `#d8dee9`, `#151618` | default text and background |
| `--cursor` | `#d8dee9` | cursor |
| `--selection` | `var(--fg)` | background of selected text |
| `--selection-text` | `var(--bg)` | selected text |
| `--inline-code` | `#e8857f` | inline code in Markdown and HTML blocks, shown in a small box |
| `--c0` to `--c7` | | the 8 normal ANSI colors (black, red, green, yellow, blue, magenta, cyan, white) |
| `--c8` to `--c15` | | their bright variants |

Colors of the 256-color palette above 15 and 24-bit colors are used as
programs send them. Rich blocks pick up `--fg`, `--bg`, `--selection`, `--selection-text`,
`--inline-code` and the palette when they are created.

```css
:root {
  --fg: #eaeaea;
  --bg: #000000;
  --cursor: #eaeaea;
  --c0: #000000;
  --c1: #cd0000;
  /* ... up to --c15 */
}
```

Syntax highlighting in Markdown code blocks uses the palette too: comments
`--c8`, strings `--c2`, numbers and constants `--c3`, keywords `--c5`,
functions `--c4`, types `--c6`, HTML tags `--c1`.

Beyond colors, `user.css` can restyle anything in the page: `.line` is a line
of text, `.rich` a rich block, `.cursor` the cursor cell.
