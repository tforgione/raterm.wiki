# Spec: frontend

Part of the [specification](Spec).

Since M6, the grid is drawn natively and only blocks go through WebKit (see
[Native grid](Spec-Native-grid)); this page describes the web view, still
behind `--web` until M6c.

One HTML page, one CSS file, one JS file, in vanilla, without any framework,
bundler or Node. All three are embedded in the binary and served to the web
view through a wry custom protocol (`raterm://app/`). The user's CSS
(`$XDG_CONFIG_HOME/raterm/user.css`) is loaded after, so that everything can be
overridden.

DOM structure:

```
<main id="flow">          flow: window of the scrollback + rich blocks + current grid
  <div class="line">…    a line that left the grid (styled spans)
  <div class="rich">…    a rich block (sandboxed iframe)
  <div id="screen">…      the current grid, rows × cols of <div class="line">
<main id="alt" hidden>   fixed grid for the alternate screen
```

- Configurable monospace font, cell size measured once per change of font or
  zoom (`Ctrl +`/`Ctrl -`), sent back to the core.
- Colors through CSS variables (`--fg`, `--bg`, `--c0` to `--c15`, `--cursor`,
  `--selection`, `--selection-text`, `--inline-code`), dark theme by default,
  overridden in `user.css`.
- Selection: the browser's native selection in the flow, which gives for free
  multi-line selection, double click on a word and copying in rich blocks.
  `Ctrl+Shift+C` copies, `Ctrl+Shift+V` pastes. `Shift+Insert` and the middle
  click paste the primary selection (read on the Rust side through GTK, JS has
  no access to it). The grid of the alternate screen uses the same mechanism.
  A selection spans at most the window of the scrollback loaded in the page
  (see [Scrollback](Spec-Scrollback)).
- Mouse: when a program asks for mouse events (1000, 1002, 1003, SGR 1006 and
  legacy encodings), clicks, drags, motion and the wheel on the grid are sent
  to it; `Shift` keeps the mouse for selection. Without reporting, on the
  alternate screen and in mode 1007, the wheel sends arrows (less, man).
- Shortcuts: a `[keys]` table maps a combination (`"ctrl+shift+e"`) to an
  action (`copy`, `paste`, `paste_selection`, `search`, `zoom_in`, `zoom_out`,
  `zoom_reset`, `scroll_page_up`, `scroll_page_down`, `new_window`, `none` to
  remove a default) or to text sent to the program (`{ send = "..." }`).
  `new_window` opens a new `raterm` window in the shell's current directory.
- Scrolling: the flow scrolls natively, over the window of the scrollback
  loaded in the page; the rest is loaded from the core as the user scrolls
  (see [Scrollback](Spec-Scrollback)). As long as the user is not at the
  bottom, new output does not force scrolling; a key press brings back to the
  bottom. `Shift+PageUp/PageDown` from the keyboard.
- Search: `Ctrl+Shift+F` opens a search bar. The core searches the whole
  scrollback; the page loads the window around a match and highlights it.
- Cursor: block, bar or underline according to the config, blinking can be
  disabled.
- Performance: rendering by batches through `requestAnimationFrame`, never a
  DOM update per byte; output after a quiet moment (50 ms without any), like
  the echo of a key, is applied at once rather than at the next frame. The page keeps a bounded window of the scrollback (see
  [Scrollback](Spec-Scrollback)), so its work per frame does not grow with
  the scrollback.
- Window title: follows OSC 0/2 (title sent by the shell).

Web view → Rust interaction through `window.ipc.postMessage(JSON)`:
`{"type":"input","data":"..."}`, `{"type":"resize","cols":..,"rows":..}`,
`{"type":"paste","data":"..."}`, `{"type":"open_url","url":"..."}`, and the
scrollback requests of [Scrollback](Spec-Scrollback). JS must never access the
network nor the file system.
