# Spec: macOS

Part of the [specification](Spec).

raterm runs on Linux, and is being brought to macOS (M8). The core is
already portable: `alacritty_terminal`, `portable-pty`, comrak and the media
server know nothing of the platform. The view is not: it is GTK3, Cairo,
Pango and WebKitGTK through and through, and WebKitGTK does not run on macOS.
macOS gets a native view of its own, the same design as on Linux with
macOS's own toolkits; the Linux view does not change.

## Decisions

- **A native backend, not a portable toolkit.** On macOS, the window is
  AppKit (through `tao`, as on Linux), the grid is drawn with Core Graphics
  and Core Text, as it is with Cairo and Pango on Linux, and each block is a
  `WKWebView`. Set aside: `wry` for blocks on both platforms, which raterm
  left for its cost (see [View](Spec-View#history)) and which does not
  expose the related web views blocks share a process through; GTK on macOS,
  where WebKitGTK is not packaged.
- **One view, two backends.** What the view decides (the flow and its
  layout, which rows to draw again, selection, search, links, mouse
  reporting, key encoding, shortcuts, the documents and styles of blocks)
  is written once, in `native`, against a few traits. What draws and what
  talks to the toolkit is a backend: `native/gtk` on Linux, `native/macos`
  on macOS, chosen with `cfg(target_os)`.
- **Same behavior first.** The macOS view does what the Linux view does,
  with the platform's conventions where they differ (shortcuts, no primary
  selection); nothing is added for macOS only.

## The shared view and its traits

`native` holds what both views share, each backend what talks to its
toolkit:

- **`flow`**: the `Flow`, what the view decides: the rows and blocks in view
  and where blocks go (`layout`), scrolling, the position under the
  pointer, mouse reporting, links, the steps of the search and the actions
  of shortcuts. A backend holds a `Flow`, gives it its input and does what
  it returns.
- **`paint`**: the drawing of the grid. `Flow::plan_row` decides each row as
  a list of steps (fills, a text shaped as one with its spans of styles,
  glyphs of fallback fonts alone, box drawing, the cursor, slices of
  images), which a backend paints with its **`Canvas`** trait: fill and
  stroke rectangles, shape a text, draw a glyph on the baseline, paint a
  box drawing shape (`boxes`), an image. `Flow::draw_frame` draws the
  whole view anew; the Linux view keeps the image of each row instead.
- **`blocks`**: their documents, styles and raterm's scripts (measure,
  search, clear the selection), and what their titles tell (`told`). A
  backend's web view is a **`BlockView`**: load a document, place it, run a
  script, copy its selection. Blocks keep their security as it is
  ([Rich output](Spec-Rich-output)): the block's own scripts never run, the
  CSP of the document is the same, and only a click opens a link.
- **`system`**: the **`Clipboard`** trait (the primary selection only where
  there is one, Linux), and opening a link (`xdg-open` on Linux, `open` on
  macOS, http, https and mailto only) or a new window. The working directory
  of the shell, for the new window, is the core's (`pty`: `/proc/PID/cwd`
  on Linux, `proc_pidinfo` on macOS).
- **`keys`**: keys and modifiers of the view's own (`Key`, `Mods`), which
  each backend translates from its toolkit's events (GDK's on Linux, tao's
  on macOS); shortcuts and the sequences keys and the mouse send.
- **`events`**: the events of `tao`'s loop, which both backends run, and the
  thread that feeds the terminal.
- `select`, `search`, `theme`, `runs`: the selection, the matches of the
  search, the colors, the cells of runs.

The input method (dead keys, composition) stays in the backend.

## macOS specifics

- **Blocks**: a `WKWebView` per block in view, made and dropped as on Linux.
  Web views of one app share their web process (a single `WKProcessPool`),
  so the hidden root view of Linux has no equivalent. The block's own
  scripts are disabled with `WKWebpagePreferences.allowsContentJavaScript =
  false`, which still lets raterm's scripts run through
  `evaluateJavaScript`. A navigation is allowed only for the document
  itself, and a link opens only when its navigation type is a click
  (`WKNavigationTypeLinkActivated`), as with `LinkClicked` on Linux.
  Transparency, the height and the matches of search go through the same
  scripts as on Linux.
- **Shortcuts**: the defaults use Cmd, as macOS applications do: Cmd+C and
  Cmd+V copy and paste, Cmd+F searches, Cmd+plus, Cmd+minus and Cmd+0 zoom,
  Cmd+N opens a new window. Ctrl keeps going to the program. The
  `[keys]` section of the configuration takes `cmd` as a modifier.
- **Fonts**: the configuration names fonts as Core Text knows them; the
  default monospace font is Menlo.
- **Configuration**: in `$XDG_CONFIG_HOME/raterm/config.toml`, else
  `~/.config/raterm/config.toml`, as on Linux and as alacritty does on macOS.
- **Background image**: decoded with ImageIO (PNG, JPEG), as gdk-pixbuf does
  on Linux.
- **No primary selection**, no middle click paste.
- **Installing**: `cargo install`, as on Linux; an `.app` bundle can come
  later.

## Dependencies

macOS only: `objc2` and the `objc2-foundation`, `objc2-app-kit`,
`objc2-web-kit`, `objc2-core-graphics`, `objc2-core-text` and
`objc2-core-foundation` crates (Apple's frameworks, generated bindings
maintained together), `block2` (the callbacks of `evaluateJavaScript` and
of navigation), `libc` (`proc_pidinfo`). Linux only: `gtk` and
`webkit2gtk`, as before. `tao` on both.

## Status and testing

- The work is split in two. On Linux: the traits, the Linux backend behind
  them unchanged in behavior, and a macOS backend whose functions are
  `todo!()`, each saying what it must do and with which API. On a Mac,
  afterwards: filling these `todo!()` and trying them, the Linux side
  untouched.
- Linux keeps all its checks (`cargo test`, clippy, fmt, the snapshots and
  the bench). The macOS backend is checked from Linux with
  `cargo clippy -p raterm --target aarch64-apple-darwin -- -D warnings`
  (after `rustup target add aarch64-apple-darwin`); it is only tried for
  real on a Mac, by hand.
- What is left for a Mac is every `todo!("macOS: …")`, each saying what to
  do and with which API: the font and the `Canvas` (`macos/draw.rs`), the
  web views of blocks (`macos/blocks.rs`), the search field and the
  clipboard (`macos/mod.rs`), and the working directory (`pty.rs`). The
  rest of `macos/mod.rs` (tao's events, keys, mouse, selection, timers) is
  written, but untried.
- Criterion of M8: on a Mac, the same day of work as M1 (cargo, git, vim,
  htop, less, ssh) and `rat` on a Markdown file with a wide table, an image
  and a video.
