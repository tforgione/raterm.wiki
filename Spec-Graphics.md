# Spec: graphics protocols

Part of the [specification](Spec). Milestone M7. Decided on Oct 23, 2026.

Programs that draw images in the terminal (yazi, chafa, timg, mpv,
img2sixel, gnuplot) speak the Sixel or the kitty graphics protocol, not
OSC 7117. raterm speaks both, announces both, and lets each program pick:
those that know both prefer kitty, those that only know Sixel use Sixel.
OSC 7117 stays the way to insert rich blocks; these images are pixels on the
grid, not blocks.

## Why

- **Sixel** (DEC VT340) is the most widely supported by terminals (xterm,
  foot, WezTerm, Konsole, iTerm2, Windows Terminal), and some programs know
  only it (img2sixel and libsixel, lsix, gnuplot).
- **kitty's protocol** is newer and richer (true colors, transparency,
  placements and deletion by id). Recent programs prefer it when it is
  there: on Oct 23, 2026, `ya env` showed yazi 26.9 picking it in kitty
  (`kgp: true`, driver `Kgp`), and kitty does not support Sixel. In foot,
  which has only Sixel, it picked `Sixel`.
- In raterm, yazi found neither and fell back to ueberzugpp: no preview.

## Announcing

Programs probe the terminal; raterm answers as the terminals that support
each protocol do, without claiming to be one of them (`TERM` stays
`xterm-256color`, no `KITTY_WINDOW_ID`).

- **DA1** (`CSI c`): `CSI ? 62 ; 4 ; 22 c` (VT220, Sixel, ANSI colors),
  instead of `alacritty_terminal`'s `CSI ? 6 c`. foot 1.28 also gives `28`
  (rectangular editing) and `52` (OSC 52 clipboard), which raterm does not
  handle.
- **XTSMGRAPHICS** (`CSI ? Pi ; Pa ; Pv S`): 1024 color registers, and the
  largest Sixel image is the text area, as foot answers.
- **kitty query** (`a=q`): answered `OK` for what is supported, an error
  otherwise (see [kitty](#kitty)), before the DA1 that programs send after it.
- **Size in pixels**, which programs need to size an image to cells: the pty
  gets the text area in pixels (`TIOCSWINSZ`'s `ws_xpixel`, `ws_ypixel`),
  and the core answers `CSI 14 t` (text area) and `CSI 16 t` (cell). Until
  M7a, `ya env` in raterm gave `width: 0, height: 0`.

## Model

- The core's `graphics` module decodes images and keeps them, testable
  without a window. The filter before the `Processor` takes the DCS of Sixel
  and the APC of kitty out of the bytes, as it does for OSC 7117; `vte`
  ignores APC anyway.
- **An image** is its pixels (RGBA), or for PNG its bytes and its size, read
  from the `IHDR` chunk: the core never decodes PNG, the view does. It keeps
  the size of a cell when it was placed.
- **Cells show images** (decided on Oct 23, 2026): placing an image marks
  each cell it covers with its slice, the image's number and the row and
  column of the cell in it. The mark is kept in the cell of
  `alacritty_terminal`, as a hyperlink that raterm never shows as a link,
  and a row of the history keeps its slices beside its runs. The image then follows its
  cells wherever the terminal moves them: scrolling into the history, lines
  inserted or deleted, `CSI 2 J` moving the screen to the history, a resize
  wrapping rows as text. Anchoring an image to a row number instead would
  drift: a soft-wrapped line joins two rows into one entry. kitty's unicode
  placeholders are the same idea, carried by the text itself (see
  [kitty](#kitty)).
- **Writing in a cell** replaces it, mark included: only that cell of the
  image goes, as in foot. Programs erase an image by writing spaces over it,
  as yazi does.
- **A cell shows one image**: placing an image over another replaces it in
  the cells they share, where kitty stacks them (`kitten icat --place` over
  an image shows the background around the new one). Programs that preview,
  as yazi, never overlap their images.
- **On the alternate screen**, the images placed there are dropped when the
  program leaves it, and those it no longer shows when another one comes.
- **kitty's placements on the alternate screen** are kept apart from the
  cells, at their row and column of the screen, and drawn over the rows they
  cover (decided on Oct 24, 2026): text written over them does not erase
  them, as in kitty 0.49, where full-screen programs count on it. ratune
  sends its cover, then redraws the text of its frame over it: its cover
  vanished on a resize. `CSI 2 J`, `CSI 3 J`, `ESC c`, leaving the alternate
  screen, kitty's deletions and the quota drop them, as kitty does for the
  first two. On the main screen, they mark cells as Sixel images do, to
  scroll into the history with their rows.
- **Quota**: images take at most 320 MiB of decoded pixels in all, as kitty
  allows; past it, the oldest images are dropped, and their cells show
  blank. An image that alone exceeds 64 MiB decoded, or whose payload
  exceeds 64 MiB, is refused.

## Sixel

- `DCS P1 ; P2 ; P3 q … ST`: raster attributes (`"`), color registers (`#`,
  RGB and HLS), repeat (`!`), carriage return (`$`), next band (`-`). Pixels
  left unset are transparent, whatever P2: the cells' background shows, which
  is the background color P2 asks for. The aspect ratio (P1, and in raster
  attributes) is taken as 1:1, as encoders now send. Registers start from
  the VT340 palette, private to each image.
- The image is placed at the cursor, covering the cells its size in pixels
  spans at the current cell size, cut at the right edge. The cursor ends on
  the row below the image, in the column where it started, scrolling the
  screen if the image is taller than what is left, as foot 1.28 does (an
  image of 4 rows at row 3, column 5 leaves the cursor at row 7, column 5).
- A repeat count, or raster attributes, past the size of the text area are
  clipped there: a program cannot make raterm allocate more.

## kitty

`ESC _ G <keys> ; <base64> ESC \`, in chunks (`m=1` until the last).

- **Actions**: transmit (`a=t`), transmit and display (`a=T`), put (`a=p`),
  delete (`a=d`), query (`a=q`). Images by id (`i`) or number (`I`),
  placements by id (`p`), size in cells (`c`, `r`) or from the pixels, source
  rectangle (`x`, `y`, `w`, `h`), offset in the cell (`X`, `Y`), cursor left
  in place or not (`C`), quiet replies (`q`). Placing marks cells as a
  Sixel image does, except on the alternate screen (see [Model](#model)); the
  cursor then ends on the last row of the image, in
  the column after it, scrolling the screen if needed, as kitty 0.49 does
  (`c=4,r=3` at row 3, column 5 leaves it at row 5, column 9).
- **Replies** go only to commands with an id (`i`) or a number (`I`, for
  which raterm picks the id), as in kitty, `OK` or an error such as
  `ENOENT` (no such image) or `ENODATA` (data shorter than `s × v`);
  deleting is not answered, an unknown action is ignored.
- **Formats**: RGB (`f=24`), RGBA (`f=32`), with `s` and `v` matching the
  data, and PNG (`f=100`).
- **Transmission: direct only** (`t=d`, the data in the sequence). A file, a
  temporary file or shared memory (`t=f`, `t=t`, `t=s`) is refused with an
  error, and programs fall back to direct (decided on Oct 23, 2026): over
  ssh, a remote program would otherwise make raterm read a local file. Some
  programs may then show no image over ssh; this is accepted.
- **Deletion**: all on screen (`d=a`), by image (`d=i`, `d=n`), at the
  cursor (`d=c`), the uppercase forms also freeing the image; the others
  are ignored, as deleting is not answered.
- **Layers**: a negative `z` draws under the text, otherwise over it.
- **Unicode placeholders** (`U=1`, a virtual placement of `c × r` cells):
  the image shows where the grid holds U+10EEEE, its id in the foreground
  color (256 or 24-bit, a third diacritic for the high byte), its
  placement in the underline color (any of the image's if none), its row
  and column in the diacritics of kitty's `rowcolumn-diacritics.txt`, the
  missing ones taken from the placeholder on the left, as kitty specifies.
  The image fits the cells, its aspect ratio kept, centered, as kitty 0.49
  draws it. The placeholders are text, so the image follows everything text
  does, and they pass through tmux (with `allow-passthrough on`); they are
  blanks in copies and searches. Only deleting by image removes a virtual
  placement, not `d=a` nor `d=c`.
- **Through tmux**, the ids in 24-bit colors arrive only if tmux knows the
  terminal has them: raterm exports `COLORTERM=truecolor` (Oct 23, 2026).
  Without it, tmux turned them into 256 colors and
  `kitten icat --unicode-placeholder` showed nothing.
- **Replies** are built only from numbers (`i`, `I`, `p`) and fixed error
  codes (`ENOENT`, `EINVAL`, `EBADF`…), never from what the program sent.
- **Compression** (`o=z`, zlib) is taken, inflated to 64 MiB at most:
  `kitten icat` sends its images in a terminal as RGB through zlib, and
  shows nothing when it is refused (decided on Oct 23, 2026). Animation
  (`a=f`, `a=a`, `a=c`) is not supported, and ignored.

## View

- The view draws the slice of each marked cell with its row, over or under
  the text per its layer, so that the kept image of the row holds it: a
  Cairo surface per image, made when it first shows and dropped with it. PNG goes through gdk-pixbuf, with
  the loader forced to PNG (`gdk_pixbuf_loader_new_with_type`) so that the
  bytes of a program never reach another loader.
- An image keeps its size in cells: the zoom scales it with the text.
- Rows under an image are drawn again as their images change, as for text.

## Security

- The data comes from any program, over ssh too: every size is bounded
  before allocating (see the quota), the Sixel decoder clips, a kitty image
  whose data does not match `s × v` is refused.
- raterm reads no file and no shared memory for a program (direct
  transmission only), and still never accesses the network.
- No image runs anything: pixels drawn by Cairo, no web view involved.

## Milestone M7

1. **M7a: sizes.** Pixels in `TIOCSWINSZ`, `CSI 14 t` and `CSI 16 t`.
   Criterion: `ya env` in raterm gives the text area in pixels.
2. **M7b: Sixel.** Decoder, placements, history, alternate screen, DA1 and
   XTSMGRAPHICS. Criterion: `img2sixel image.png` shows the image, which
   scrolls into the history; yazi previews images with its Sixel driver.
3. **M7c: kitty.** Direct transmission, placements, deletion, the query.
   Criterion: `kitten icat image.png` shows it, and `ya env` shows
   `kgp: true` and `sixel: true`. yazi 26.9 keeps its Sixel driver then, in
   a terminal it does not know by name (Oct 23, 2026).
4. **M7d: placeholders.** Criterion: `kitten icat --unicode-placeholder`
   works, inside tmux too.
   Forced to its `Kgp` driver (`TERM_PROGRAM=ghostty`, so that it takes
   raterm for a terminal it knows), yazi 26.9 previews images in raterm
   through placeholders (`a=T,U=1`, RGBA, a 24-bit id) and erases them with
   `d=A` (Oct 23, 2026): raterm is ready for yazi to pick kitty's protocol
   by name.

Tests: the decoders and the marked cells in the core's unit tests (scrolling,
clearing, quota, alternate screen); `.in` captures of `img2sixel` and
`kitten icat` recorded with `script` for the snapshots. Comparisons: kitty
for its protocol, foot (1.28) for Sixel.

## Dependencies

`flate2` for kitty's `o=z` (decided on Oct 23, 2026), already built into
raterm by syntect, on `miniz_oxide` in pure Rust. The Sixel and kitty
decoders are raterm's, base64 is already there, and gdk-pixbuf comes with
GTK; it decodes PNG in a sandboxed process of glycin's (gdk-pixbuf 2.44).

## Out of scope

- Transmission from files or shared memory (see above), and animation for
  now.
- iTerm2's inline images (OSC 1337): could become `img` blocks later, being
  close to OSC 7117.
- Images in the session export.
