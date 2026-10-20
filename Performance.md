# Performance

raterm draws its screen with a web view: the specification accepts that it
will never match a GPU terminal. This page measures by how much, against
Alacritty, and against two terminals that are not GPU-accelerated, GNOME
Terminal and Terminator (both on VTE, GNOME's terminal widget), with the
script `extra/bench/bench.py`.

## In short

- **Throughput**: raterm displays a large output 1.1 to 2.5 times slower than
  GNOME Terminal, at 11 to 35 MiB/s against 12 to 55 MiB/s. The three other
  terminals are close to the precision of the measure (a few frames), so the
  ratios are lower bounds. Since the first measures, the fixes of the page,
  M5 and those of the core made raterm 18 to 239 times faster (see
  [below](#since-the-first-measures)).
- **Latency** from a program's output to the screen, at 60 Hz: 37 ms median
  for raterm, 24 ms for GNOME Terminal, 23 ms for Terminator and 19 ms for
  Alacritty; at most 76 ms for raterm, 43 ms for the others.
- **Startup**: 249 ms to the first frame, against 190 ms for GNOME
  Terminal, 286 ms for Terminator and 158 ms for Alacritty.
- **Memory** is where raterm is far behind: 310 MiB idle (PSS, in three
  processes, as WebKit runs the page in its own process), against 28 MiB for
  GNOME Terminal and 50 MiB for Terminator.
- **Scrollback**: since M5, a full scrollback no longer slows raterm down, up
  to 1,000,000 lines; it costs about 335 bytes per line of memory, where VTE
  keeps its scrollback in files and stays flat.

## Setup

- AMD Ryzen 9 5900X, 62 GiB of RAM, NVIDIA RTX 5060 Ti, Arch Linux, Hyprland
  0.56.2, one 2560x1440 screen at 60 Hz.
- raterm at commit `47a503c` (release build, wry 0.57, WebKitGTK 2.54.1),
  GNOME Terminal 3.60.0 and Terminator 2.1.6 on VTE 0.84.1, Alacritty 0.17.0.
- All four with the same font (UbuntuMono Nerd Font, 11 pt), a scrollback of
  10,000 lines (except for the scrollback measures), a black background and a
  1200x800 floating window, without menu bar (GNOME Terminal) or title bar
  (Terminator). The grids differ with each terminal's cells and margins:
  raterm 162x56, gnome-terminal 169x49, terminator 169x49, alacritty 171x50.
- 5 runs of everything per terminal (2 for the scrollback), on a desktop in
  use: medians are given.

## Method

Everything is measured from outside, the same way for all terminals. A
floating window opens with the script itself running inside it, which takes
orders through a FIFO and paints colored markers; `grim` reads back a single
pixel in the middle of the window until it has the expected color. A capture
takes one compositor frame, so **every time is precise to about one frame**
(17 ms at 60 Hz).

- **Throughput**: the program writes a 4 MiB file to the terminal, then fills
  the screen with a marker color. *Drained* is when its write returns (the
  terminal has read nearly everything); *displayed* is when the marker shows
  up. The workloads are plain text, numbered short lines (`seq`), text with
  256 colors, truecolor text with backgrounds, CJK with emoji, and random
  cursor moves without scrolling (like a full-screen program).
- **Latency**: the program paints a small block in another color when it is
  told to; the time is from the order to the frame showing the block, with a
  random pause between samples to spread them over the frame. Typing goes
  through more steps in raterm (key event in the page, IPC, pty) that this
  does not measure.
- **Startup**: from the launch request to the first frame painted by the
  program, which fills the screen as soon as it starts. Hyprland's own time
  to open a window is included, the same for all.
- **Memory**: PSS (shared pages split between the processes that map them) of
  the terminal and its children, without the program running in it. PSS
  depends on what else runs: GTK is shared with the other GTK applications of
  the desktop, WebKit with the raterm windows already open. The idle RSS
  (shared pages counted in full) is given too. **CPU** is the time used by the
  same processes during a throughput run.
- **Scrollback**: the program fills a scrollback of 10,000, 100,000 or
  1,000,000 lines of about 60 characters (Alacritty stops at 100,000); 15
  seconds later the memory is measured, then 4 MiB more output and the
  latency.

Each terminal runs isolated, without touching the user's own: GNOME Terminal
on a server of its own (`--app-id`) whose settings live in a GSettings
keyfile instead of dconf, Terminator without D-Bus (`-u`) on its own config
file, raterm and Alacritty on their own config files.

## Results

### Throughput

![throughput](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/throughput.svg)

| workload | MiB | raterm | gnome-terminal | terminator | alacritty | raterm / gnome-terminal | raterm / terminator | raterm / alacritty |
|---|---|---|---|---|---|---|---|---|
| ascii | 4.1 | 0.179 s (22.6 MiB/s) | 0.100 s (40.5 MiB/s) | 0.104 s (38.9 MiB/s) | 0.116 s (35 MiB/s) | ×1.8 | ×1.7 | ×1.5 |
| short lines | 3.9 | 0.355 s (11 MiB/s) | 0.313 s (12.4 MiB/s) | 0.278 s (14 MiB/s) | 0.215 s (18.1 MiB/s) | ×1.1 | ×1.3 | ×1.6 |
| 256 colors | 4.0 | 0.328 s (12.3 MiB/s) | 0.129 s (31.2 MiB/s) | 0.131 s (30.7 MiB/s) | 0.114 s (35.3 MiB/s) | ×2.5 | ×2.5 | ×2.9 |
| truecolor | 4.0 | 0.246 s (16.3 MiB/s) | 0.097 s (41.4 MiB/s) | 0.117 s (34.2 MiB/s) | 0.114 s (35.2 MiB/s) | ×2.5 | ×2.1 | ×2.2 |
| unicode | 4.1 | 0.195 s (20.8 MiB/s) | 0.131 s (31.1 MiB/s) | 0.148 s (27.5 MiB/s) | 0.114 s (35.6 MiB/s) | ×1.5 | ×1.3 | ×1.7 |
| cursor motion | 4.5 | 0.128 s (35 MiB/s) | 0.081 s (55.3 MiB/s) | 0.081 s (55.8 MiB/s) | 0.081 s (55.3 MiB/s) | ×1.6 | ×1.6 | ×1.6 |

| workload | terminal | drained (s) | displayed (s) | CPU (s) | PSS after (MiB) |
|---|---|---|---|---|---|
| ascii | raterm | 0.118 | 0.179 | 0.29 | 355 |
| ascii | gnome-terminal | 0.047 | 0.100 | 0.05 | 30 |
| ascii | terminator | 0.058 | 0.104 | 0.06 | 53 |
| ascii | alacritty | 0.072 | 0.116 | 0.07 | 132 |
| short lines | raterm | 0.285 | 0.355 | 0.50 | 350 |
| short lines | gnome-terminal | 0.239 | 0.313 | 0.22 | 29 |
| short lines | terminator | 0.239 | 0.278 | 0.22 | 51 |
| short lines | alacritty | 0.187 | 0.215 | 0.17 | 132 |
| 256 colors | raterm | 0.160 | 0.328 | 0.64 | 394 |
| 256 colors | gnome-terminal | 0.053 | 0.129 | 0.07 | 30 |
| 256 colors | terminator | 0.031 | 0.131 | 0.07 | 55 |
| 256 colors | alacritty | 0.071 | 0.114 | 0.07 | 132 |
| truecolor | raterm | 0.111 | 0.246 | 0.45 | 393 |
| truecolor | gnome-terminal | 0.022 | 0.097 | 0.05 | 32 |
| truecolor | terminator | 0.051 | 0.117 | 0.05 | 51 |
| truecolor | alacritty | 0.057 | 0.114 | 0.06 | 132 |
| unicode | raterm | 0.129 | 0.195 | 0.38 | 381 |
| unicode | gnome-terminal | 0.075 | 0.131 | 0.11 | 46 |
| unicode | terminator | 0.096 | 0.148 | 0.10 | 68 |
| unicode | alacritty | 0.070 | 0.114 | 0.08 | 139 |
| cursor motion | raterm | 0.072 | 0.128 | 0.21 | 328 |
| cursor motion | gnome-terminal | 0.014 | 0.081 | 0.05 | 33 |
| cursor motion | terminator | 0.014 | 0.081 | 0.04 | 55 |
| cursor motion | alacritty | 0.041 | 0.081 | 0.04 | 96 |

raterm drains 4 MiB in 0.07 to 0.28 s, 2 to 5 times slower than the fastest of the
others (terminal state, screen diff and JSON events for the page), and the
page catches up 0.06 to 0.17 s later. The CPU time is about 1.7 times the time to
display, as the core and the web process work at the same time.

### Latency

![latency](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/latency.svg)

| setup | min (ms) | median (ms) | p90 (ms) | max (ms) | samples |
|---|---|---|---|---|---|
| raterm @ 60 Hz | 17.5 | 36.7 | 70.0 | 75.8 | 300 |
| gnome-terminal @ 60 Hz | 14.4 | 23.6 | 29.6 | 33.8 | 300 |
| terminator @ 60 Hz | 15.0 | 22.9 | 30.6 | 34.2 | 300 |
| alacritty @ 60 Hz | 11.2 | 19.3 | 27.3 | 42.7 | 300 |

### Startup and memory

![startup](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/startup.svg)

![memory](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/memory.svg)

| terminal | window mapped (ms) | first frame (ms) | idle PSS (MiB) | idle RSS (MiB) | processes |
|---|---|---|---|---|---|
| raterm | 174 | 249 | 310 | 795 | 3 |
| gnome-terminal | 161 | 190 | 28 | 88 | 4 |
| terminator | 249 | 286 | 50 | 105 | 4 |
| alacritty | 119 | 158 | 92 | 258 | 1 |

The memory after an output is measured one second after it is displayed, so
part of it is garbage the web process has not collected yet.

### Scrollback

![scrollback](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/scrollback.svg)

| terminal | lines | filled in (s) | PSS (MiB) | latency (ms) | 4 MiB more (s) | runs |
|---|---|---|---|---|---|---|
| raterm | 10,000 | 0.1 | 326 | 34.5 | 0.23 | 2 |
| raterm | 100,000 | 0.3 | 371 | 32.8 | 0.24 | 2 |
| raterm | 1,000,000 | 1.9 | 643 | 32.8 | 0.23 | 2 |
| gnome-terminal | 10,000 | 0.1 | 29 | 24.3 | 0.10 | 2 |
| gnome-terminal | 100,000 | 0.2 | 31 | 24.6 | 0.10 | 2 |
| gnome-terminal | 1,000,000 | 1.1 | 32 | 22.9 | 0.10 | 2 |
| terminator | 10,000 | 0.1 | 51 | 22.3 | 0.10 | 2 |
| terminator | 100,000 | 0.1 | 54 | 22.4 | 0.10 | 2 |
| terminator | 1,000,000 | 1.1 | 54 | 24.9 | 0.10 | 2 |
| alacritty | 10,000 | 0.1 | 132 | 24.6 | 0.10 | 2 |
| alacritty | 100,000 | 0.4 | 491 | 23.8 | 0.10 | 2 |

raterm keeps its scrollback in memory in the core and only a window of 5,000
lines in the page (see [Spec-Scrollback](Spec-Scrollback)): the latency and
the output speed do not depend on its size, and a line costs about 335 bytes.
Alacritty keeps its whole scrollback in memory too, at about 4.1 KiB per line;
VTE writes it to temporary files, so the memory of GNOME Terminal and
Terminator does not grow.

## Since the first measures

The first campaign, on Oct 20, 2026, found raterm 25 to 380 times slower than
Alacritty. Profiling showed that the page did the work, not the core: counting
the scrollback after each line walked the whole of it, every screen update of
a batch was rebuilt even though only the last one is painted, and every line
of a large output became a DOM element. Two fixes and M5 (the scrollback kept
by the core, a window of it in the page), then work on the core (styles built
only when attributes change, all the pending output in one batch, the page
taking all the pending events at once) changed the time to display 4 MiB:

| workload | Oct 20 (s) | now (s) | faster |
|---|---|---|---|
| ascii | 10.25 | 0.18 | ×57 |
| short lines | 84.73 | 0.35 | ×239 |
| 256 colors | 10.46 | 0.33 | ×32 |
| truecolor | 4.54 | 0.25 | ×18 |
| unicode | 12.41 | 0.20 | ×63 |
| cursor motion | 2.28 | 0.13 | ×18 |

## Running it

The windows open floating at the top left of the current workspace and do not
take the focus; the screen must stay on that workspace until the end, and
must not lock, as a hidden window cannot be read back (its run times out and
is skipped). The script needs `grim` and Hyprland, and only ever closes the
windows it opened.

```sh
cargo build --release
BENCH_MIB=4 extra/bench/bench.py run --only startup,latency,throughput --runs 5 --out bench-results
BENCH_MIB=4 extra/bench/bench.py run --only scrollback --runs 2 --out bench-results
extra/bench/charts/build.sh bench-results ../raterm.wiki/bench   # tables and charts
extra/bench/page.py bench-results ../raterm.wiki/Performance.md  # this page
```

`--terminals raterm,gnome-terminal,terminator,alacritty` selects the
terminals; results append to `bench-results/results.jsonl`, so a run on
another screen (at 120 Hz for instance) adds to the same report.
