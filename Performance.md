# Performance

raterm draws its grid with Pango on GTK, and its rich blocks in web views
(see [Spec-Native-grid](Spec-Native-grid)): the specification accepts that it
will never match a GPU terminal. This page measures by how much, against
Alacritty, and against two terminals that are not GPU-accelerated, GNOME
Terminal and Terminator (both on VTE, GNOME's terminal widget), with the
script `extra/bench/bench.py`.

## In short

- **Throughput**: raterm takes 1.0 to 1.5 times GNOME Terminal's time to
  display a large output, at 14 to 41 MiB/s against 14 to 47 MiB/s. The three other
  terminals are close to the precision of the measure (a few frames), so the
  ratios are lower bounds. Since the first measures, the fixes of the page,
  M5, those of the core and the native grid (M6) made raterm 21 to 304 times faster (see
  [below](#since-the-first-measures)).
- **Latency** from a program's output to the screen, at 60 Hz: 10 ms median
  for raterm, 11 ms for GNOME Terminal, 11 ms for Terminator and 10 ms for
  Alacritty; at most 21 ms for raterm, 21 ms for the others.
- **Startup**: 131 ms to the first frame, against 197 ms for GNOME
  Terminal, 300 ms for Terminator and 169 ms for Alacritty.
- **Memory**: 67 MiB idle (PSS, in one process: WebKit only starts with
  the first block), against 30 MiB for GNOME Terminal, 51 MiB for Terminator
  and 150 MiB for Alacritty. With 20 small Markdown blocks in view,
  368 MiB: their web views share one WebKit process.
- **Scrollback**: since M5, a full scrollback no longer slows raterm down, up
  to 1,000,000 lines; it costs about 291 bytes per line of memory, where VTE
  keeps its scrollback in files and stays flat.

## Setup

- AMD Ryzen 9 5900X, 62 GiB of RAM, NVIDIA RTX 5060 Ti, Arch Linux, Hyprland
  0.56.2, one 2560x1440 screen at 60 Hz.
- raterm at commit `919ad21` (release build, GTK 3 and Pango, WebKitGTK
  2.54.1 for the blocks), GNOME Terminal 3.60.0 and Terminator 2.1.6 on VTE 0.84.1, Alacritty 0.17.0.
- All four with the same font (UbuntuMono Nerd Font, 11 pt), a scrollback of
  10,000 lines (except for the scrollback measures), a black background and a
  1200x800 floating window, without menu bar (GNOME Terminal) or title bar
  (Terminator). The grids differ with each terminal's cells and margins:
  raterm 170x49, gnome-terminal 169x49, terminator 169x49, alacritty 171x50.
- 5 runs of everything per terminal (2 for the scrollback), on a desktop in
  use: medians are given.

## Method

Everything is measured from outside, the same way for all terminals. A
floating window opens with the script itself running inside it, which takes
orders through a FIFO and paints colored markers; `grim` reads back a single
pixel in the middle of the window until it has the expected color. A capture
takes one compositor frame, so **every time is precise to about one frame**
(17 ms at 60 Hz), except latency: a small Wayland client of the bench
(`extra/bench/probe`) captures the pixel frame after frame, and the
compositor tells when each frame was presented, so latency is exact to the
frame, without the time grim takes to start.

- **Throughput**: the program writes a 4 MiB file to the terminal, then fills
  the screen with a marker color. *Drained* is when its write returns (the
  terminal has read nearly everything); *displayed* is when the marker shows
  up. The workloads are plain text, numbered short lines (`seq`), text with
  256 colors, truecolor text with backgrounds, CJK with emoji, and random
  cursor moves without scrolling (like a full-screen program).
- **Latency**: the program paints a small block in another color when it is
  told to; the time is from the order to the presentation of the frame
  showing the block, with a random pause between samples to spread them over
  the frame. Typing is not measured. Measures before Oct 22, 2026 polled with
  grim, which added its own 10 to 30 ms.
- **Startup**: from the launch request to the first frame painted by the
  program, which fills the screen as soon as it starts. Hyprland's own time
  to open a window is included, the same for all.
- **Memory**: PSS (shared pages split between the processes that map them) of
  the terminal and its children, without the program running in it. PSS
  depends on what else runs: GTK is shared with the other GTK applications of
  the desktop. The idle RSS
  (shared pages counted in full) is given too. **CPU** is the time used by the
  same processes during a throughput run.
- **Scrollback**: the program fills a scrollback of 10,000, 100,000 or
  1,000,000 lines of about 60 characters (Alacritty stops at 100,000); 15
  seconds later the memory is measured, then 4 MiB more output and the
  latency.
- **Blocks** (raterm only): the program writes 20 or 200 small Markdown
  blocks, two rows each, about 20 of which fit in the window; 3 seconds
  later the memory is measured.

Each terminal runs isolated, without touching the user's own: GNOME Terminal
on a server of its own (`--app-id`) whose settings live in a GSettings
keyfile instead of dconf, Terminator without D-Bus (`-u`) on its own config
file, raterm and Alacritty on their own config files.

## Results

The tables of these results are on [Performance tables](Performance-tables).

### Throughput

![throughput](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/throughput.svg)

raterm drains 4 MiB in 0.05 to 0.24 s, 1 to 3 times slower than the fastest of the
others (the terminal state), and the screen catches up 0.04 to 0.06 s later. The
CPU time is about 0.8 times the time to display.

Tables: [Performance tables](Performance-tables#throughput).

### Latency

![latency](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/latency.svg)

Whatever the terminal, the output waits for the compositor's next frame, so
the samples spread over about one frame (17 ms at 60 Hz). raterm hands its
frame to the compositor about 1.4 ms after the output reaches it, on a
screen full of code (`extra/bench/trace.py`); the rest is the wait.

Tables: [Performance tables](Performance-tables#latency).

### Startup and memory

![startup](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/startup.svg)

![memory](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/memory.svg)

Tables: [Performance tables](Performance-tables#startup-and-memory).

### Scrollback

![scrollback](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/scrollback.svg)

raterm keeps its scrollback in memory in the core and only draws the rows on
screen (see [Spec-Scrollback](Spec-Scrollback)): the latency and
the output speed do not depend on its size, and a line costs about 291 bytes.
Alacritty keeps its whole scrollback in memory too, at about 4.1 KiB per line;
VTE writes it to temporary files, so the memory of GNOME Terminal and
Terminator does not grow.

Tables: [Performance tables](Performance-tables#scrollback).

### Blocks

With 20 small Markdown blocks in view, raterm takes 368 MiB; with 200, most of
them in the scrollback, 368 MiB. The web views of the blocks share one
WebKit process, and only the blocks in view have one: a block that leaves
the view only keeps its HTML and its height. Before they shared it, each
block in view started a process of its own, about 200 MiB each.

Tables: [Performance tables](Performance-tables#blocks).

## Since the first measures

The first campaign, on Oct 20, 2026, found raterm 25 to 380 times slower than
Alacritty. Profiling showed that the page did the work, not the core: counting
the scrollback after each line walked the whole of it, every screen update of
a batch was rebuilt even though only the last one is painted, and every line
of a large output became a DOM element. Two fixes and M5 (the scrollback kept
by the core, a window of it in the page), then work on the core (styles built
only when attributes change, all the pending output in one batch, the page
taking all the pending events at once), the native grid, which replaced the
page with Pango drawing, and last a core that renders the screen only when
it is drawn made raterm 21 to 304 times faster to display 4 MiB
(see [the table](Performance-tables#since-the-first-measures)).

## Running it

The windows open floating at the top left of the current workspace and do not
take the focus; the screen must stay on that workspace until the end, and
must not lock, as a hidden window cannot be read back (its run times out and
is skipped). The script needs `grim`, Hyprland and cargo (it builds
`extra/bench/probe`), and only ever closes the windows it opened.
`extra/bench/trace.py` splits raterm's latency into the stages of a redraw
(see [Development](Development)).

```sh
cargo build --release
BENCH_MIB=4 extra/bench/bench.py run --only startup,latency,throughput,blocks --runs 5 --out bench-results
BENCH_MIB=4 extra/bench/bench.py run --only scrollback --runs 2 --out bench-results
extra/bench/charts/build.sh bench-results ../raterm.wiki/bench   # tables and charts
extra/bench/page.py bench-results ../raterm.wiki                 # these pages
```

`--terminals raterm,gnome-terminal,terminator,alacritty` selects the
terminals; results append to `bench-results/results.jsonl`, so a run on
another screen (at 120 Hz for instance) adds to the same report.
