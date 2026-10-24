# Performance

raterm draws its grid with Pango on GTK, and its rich blocks in web views
(see [Spec-View](Spec-View)): the specification accepts that it
will never match a GPU terminal. This page measures by how much, against
two GPU-accelerated terminals, Alacritty and kitty, and three that are not,
GNOME Terminal and Terminator (both on VTE, GNOME's terminal widget) and
foot, with the script `extra/bench/bench.py`.

## In short

- **Throughput**: raterm takes 0.8 to 1.2 times GNOME Terminal's time to
  display a large output, at 16 to 55 MiB/s against 12 to 45 MiB/s. The others
  display it in 0.06 to 0.31 s; each time is precise to a frame (17 ms),
  so the ratios of the shortest ones are rough. Since the first measures, the fixes of the page,
  M5, those of the core and the native grid (M6) made raterm 28 to 340 times faster (see
  [below](#since-the-first-measures)).
- **vtebench**, Alacritty's benchmark of the speed at which a terminal reads
  its pty: raterm takes 0.9 to 1.9 times Alacritty's time, and up to
  6 times the fastest's: VTE reads the benchmarks that rewrite the grid
  in a few milliseconds, counted whole by vtebench.
- **Latency** from a program's output to the screen, at 60 Hz: 10 ms median
  for raterm, 10 ms for GNOME Terminal, 11 ms for Terminator, 10 ms for Alacritty, 10 ms for kitty and 10 ms for foot; at most 25 ms for raterm,
  27 ms for the others.
- **Startup**: 150 ms to the first frame, against 201 ms for GNOME Terminal, 305 ms for Terminator, 159 ms for Alacritty, 260 ms for kitty and 76 ms for foot.
- **Memory**: 46 MiB idle (PSS, in one process: WebKit only starts with
  the first block), against 25 MiB for GNOME Terminal, 48 MiB for Terminator, 79 MiB for Alacritty, 136 MiB for kitty and 8 MiB for foot. With 20 small Markdown blocks in view,
  245 MiB: their web views share one WebKit process.
- **Scrollback**: since M5, a full scrollback no longer slows raterm down, up
  to 1,000,000 lines; it costs about 290 bytes per line of memory, where VTE
  keeps its scrollback in files and stays flat, and Alacritty, kitty and foot
  take 2.1 to 5.4 KiB per line.

## Setup

- AMD Ryzen 9 5900X, 62 GiB of RAM, NVIDIA RTX 5060 Ti, Arch Linux, Hyprland
  0.56.2, one 2560x1440 screen at 60 Hz.
- raterm at commit `3ffb71a` (release build, GTK 3 and Pango, WebKitGTK
  2.54.1 for the blocks), GNOME Terminal 3.60.0 and Terminator 2.1.6 on VTE
  0.84.1, Alacritty 0.17.0, kitty 0.49.2, foot 1.28.0.
- All six with the same font (UbuntuMono Nerd Font, 11 pt), a scrollback of
  10,000 lines (except for the scrollback measures), a black background and a
  1200x800 floating window, without menu bar (GNOME Terminal) or title bar
  (Terminator). The grids differ with each terminal's cells and margins:
  raterm 170x49, gnome-terminal 169x49, terminator 169x49, alacritty 171x50, kitty 171x50, foot 171x50.
- 5 runs of everything per terminal (2 for the scrollback, 3 for vtebench), on a desktop in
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
- **vtebench** ([alacritty/vtebench](https://github.com/alacritty/vtebench),
  commit `ead8003`): the program runs it in the window, at most 5 seconds per
  benchmark rather than 10. Each sample is the time to write the output of a
  benchmark, repeated to at least 1 MiB, to the pty; vtebench times it from
  the inside, so it measures how fast the terminal reads, not when it draws.
  The median of the samples is given, in whole milliseconds as vtebench
  counts them.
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
file, raterm, Alacritty, kitty and foot on their own config files (kitty
with a fixed window size: otherwise it takes back the last size it had,
after Hyprland placed it).

## Results

The tables of these results are on [Performance tables](Performance-tables).

### Throughput

![throughput](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/throughput.svg)

raterm drains 4 MiB in 0.05 to 0.21 s, 1 to 3 times slower than the fastest of the
others (the terminal state), and the screen catches up 0.03 to 0.04 s later. The
CPU time is about 0.8 times the time to display.

Tables: [Performance tables](Performance-tables#throughput).

### vtebench

![vtebench](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/vtebench.svg)

These are the drain times of the throughput measures, on vtebench's
workloads. The `scrolling` ones but `scrolling_fullscreen` write `y` lines,
in the whole screen or in a scroll region: all terminals take
122 to 184 ms, where a pty read by no terminal takes about 135 ms
for 1 MiB of them (half a million lines): the pty is the bottleneck, VTE
adds a little. The others rewrite the
grid without scrolling (`*_cells`, `cursor_motion`, `unicode`), or scroll
full lines (`scrolling_fullscreen`): there VTE is the fastest, raterm
about as fast as Alacritty and foot, and kitty the slowest. Their times
are a few milliseconds, which vtebench counts whole: their ratios are rough.

Tables: [Performance tables](Performance-tables#vtebench).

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
the output speed do not depend on its size, and a line costs about 290 bytes.
Alacritty, kitty and foot keep their whole scrollback in memory too, at about
4.1, 5.4 and 2.1 KiB per line: kitty takes
5.2 GiB for 1,000,000 lines, foot 2.0 GiB. VTE writes it to
temporary files, so the memory of GNOME Terminal and Terminator does not grow.

Tables: [Performance tables](Performance-tables#scrollback).

### Blocks

With 20 small Markdown blocks in view, raterm takes 245 MiB; with 200, most of
them in the scrollback, 244 MiB. The web views of the blocks share one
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
it is drawn made raterm 28 to 340 times faster to display 4 MiB
(see [the table](Performance-tables#since-the-first-measures)).

## Running it

The windows open floating at the top left of the current workspace and do not
take the focus; the screen must stay on that workspace until the end, and
must not lock, as a hidden window cannot be read back (its run times out and
is skipped). The script needs `grim`, Hyprland and cargo (it builds
`extra/bench/probe`, and vtebench in `~/.cache/raterm-bench`), and only ever
closes the windows it opened.
`extra/bench/trace.py` splits raterm's latency into the stages of a redraw
(see [Development](Development)).

```sh
cargo build --release
BENCH_MIB=4 extra/bench/bench.py run --only startup,latency,throughput,blocks --runs 5 --out bench-results
BENCH_MIB=4 extra/bench/bench.py run --only scrollback --runs 2 --out bench-results
extra/bench/bench.py run --only vtebench --runs 3 --out bench-results
extra/bench/charts/build.sh bench-results .wiki/bench   # tables and charts
extra/bench/page.py bench-results .wiki                 # these pages
```

`--terminals raterm,gnome-terminal,terminator,alacritty,kitty,foot` selects the
terminals; results append to `bench-results/results.jsonl`, so a run on
another screen (at 120 Hz for instance) adds to the same report.
