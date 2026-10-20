# Performance

raterm draws its screen with a web view: the specification accepts that it
will never match a GPU terminal. This page measures by how much, against
Alacritty, and against two terminals that are not GPU-accelerated, GNOME
Terminal and Terminator (both on VTE, GNOME's terminal widget), with the
script `extra/bench/bench.py`.

## In short

- **Throughput**: raterm displays a large output 2.6 to 11 times slower than
  GNOME Terminal, at 4 to 11 MiB/s against 13 to 55 MiB/s. The three other
  terminals are close to the precision of the measure (a few frames), so the
  ratios are lower bounds. Since the first measures, two fixes and M5 made
  raterm 4 to 112 times faster (see [below](#since-the-first-measures)).
- **Latency** from a program's output to the screen: 36 ms median for raterm,
  24 ms for GNOME Terminal and Terminator, 21 ms for Alacritty, at 60 Hz. The
  fastest change reaches the screen as fast in all four (one frame); raterm
  more often misses one or two more, up to 78 ms.
- **Startup** is in the same range: 249 ms to the first frame, against 205 ms
  for GNOME Terminal, 303 ms for Terminator and 171 ms for Alacritty.
- **Memory** is where raterm is far behind: 254 MiB idle (PSS, in three
  processes, as WebKit runs the page in its own process), against 27 MiB for
  GNOME Terminal and 49 MiB for Terminator.
- **Scrollback**: since M5, a full scrollback no longer slows raterm down, up
  to 1,000,000 lines; it costs about 400 bytes per line of memory, where VTE
  keeps its scrollback in files and stays flat.

## Setup

- AMD Ryzen 9 5900X, 62 GiB of RAM, NVIDIA RTX 5060 Ti, Arch Linux, Hyprland
  0.56.2, one 2560x1440 screen at 60 Hz.
- raterm at commit `ebf4e1a` (release build, wry 0.57, WebKitGTK 2.54.1),
  GNOME Terminal 3.60.0 and Terminator 2.1.6 on VTE 0.84.1, Alacritty 0.17.0.
- All four with the same font (UbuntuMono Nerd Font, 11 pt), a scrollback of
  10,000 lines (except for the scrollback measures), a black background and a
  1200x800 floating window, without menu bar (GNOME Terminal) or title bar
  (Terminator). The grids differ with each terminal's cells and margins:
  raterm 162x56, gnome-terminal 169x49, terminator 169x49, alacritty 171x50.
- 10 runs of everything per terminal (3 for the scrollback), on a desktop in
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
| ascii | 4.1 | 0.529 s (7.67 MiB/s) | 0.098 s (41.2 MiB/s) | 0.116 s (35 MiB/s) | 0.115 s (35.3 MiB/s) | ×5.4 | ×4.6 | ×4.6 |
| short lines | 3.9 | 0.755 s (5.16 MiB/s) | 0.289 s (13.5 MiB/s) | 0.281 s (13.8 MiB/s) | 0.217 s (18 MiB/s) | ×2.6 | ×2.7 | ×3.5 |
| 256 colors | 4.0 | 0.830 s (4.86 MiB/s) | 0.118 s (34.2 MiB/s) | 0.131 s (30.7 MiB/s) | 0.115 s (35 MiB/s) | ×7.0 | ×6.3 | ×7.2 |
| truecolor | 4.0 | 1.046 s (3.84 MiB/s) | 0.096 s (41.6 MiB/s) | 0.118 s (34.2 MiB/s) | 0.115 s (35 MiB/s) | ×10.8 | ×8.9 | ×9.1 |
| unicode | 4.1 | 0.429 s (9.47 MiB/s) | 0.139 s (29.3 MiB/s) | 0.155 s (26.1 MiB/s) | 0.115 s (35.3 MiB/s) | ×3.1 | ×2.8 | ×3.7 |
| cursor motion | 4.5 | 0.421 s (10.7 MiB/s) | 0.082 s (54.6 MiB/s) | 0.082 s (54.6 MiB/s) | 0.082 s (54.7 MiB/s) | ×5.1 | ×5.1 | ×5.1 |

| workload | terminal | drained (s) | displayed (s) | CPU (s) | PSS after (MiB) |
|---|---|---|---|---|---|
| ascii | raterm | 0.459 | 0.529 | 1.19 | 345 |
| ascii | gnome-terminal | 0.054 | 0.098 | 0.06 | 29 |
| ascii | terminator | 0.054 | 0.116 | 0.05 | 54 |
| ascii | alacritty | 0.071 | 0.115 | 0.07 | 116 |
| short lines | raterm | 0.691 | 0.755 | 1.70 | 303 |
| short lines | gnome-terminal | 0.239 | 0.289 | 0.21 | 28 |
| short lines | terminator | 0.234 | 0.281 | 0.21 | 51 |
| short lines | alacritty | 0.180 | 0.217 | 0.17 | 116 |
| 256 colors | raterm | 0.685 | 0.830 | 1.72 | 503 |
| 256 colors | gnome-terminal | 0.059 | 0.118 | 0.07 | 30 |
| 256 colors | terminator | 0.030 | 0.131 | 0.07 | 54 |
| 256 colors | alacritty | 0.063 | 0.115 | 0.07 | 116 |
| truecolor | raterm | 0.790 | 1.046 | 2.04 | 717 |
| truecolor | gnome-terminal | 0.022 | 0.096 | 0.05 | 31 |
| truecolor | terminator | 0.037 | 0.118 | 0.05 | 51 |
| truecolor | alacritty | 0.063 | 0.115 | 0.06 | 116 |
| unicode | raterm | 0.342 | 0.429 | 0.99 | 333 |
| unicode | gnome-terminal | 0.084 | 0.139 | 0.10 | 45 |
| unicode | terminator | 0.081 | 0.155 | 0.10 | 68 |
| unicode | alacritty | 0.065 | 0.115 | 0.08 | 123 |
| cursor motion | raterm | 0.344 | 0.421 | 0.92 | 295 |
| cursor motion | gnome-terminal | 0.017 | 0.082 | 0.05 | 32 |
| cursor motion | terminator | 0.017 | 0.082 | 0.04 | 54 |
| cursor motion | alacritty | 0.037 | 0.082 | 0.04 | 81 |

Most of the time now goes into reading the pty: raterm drains 4 MiB in 0.3 to
0.8 s, 4 to 36 times slower than the others (terminal state, screen diff and
JSON events for the page), and the page catches up 0.06 to 0.26 s later. The
CPU time is about twice the time to display, as the core and the web process
work at the same time. The output a program writes ends up on the screen
within about a second, so `Ctrl-C` on a large output acts quickly.

### Latency

![latency](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/latency.svg)

| setup | min (ms) | median (ms) | p90 (ms) | max (ms) | samples |
|---|---|---|---|---|---|
| raterm @ 60 Hz | 15.4 | 36.1 | 70.3 | 77.8 | 600 |
| gnome-terminal @ 60 Hz | 14.7 | 23.5 | 30.6 | 35.0 | 600 |
| terminator @ 60 Hz | 14.8 | 23.5 | 30.6 | 34.4 | 600 |
| alacritty @ 60 Hz | 11.2 | 20.6 | 27.7 | 38.9 | 600 |

### Startup and memory

![startup](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/startup.svg)

![memory](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/memory.svg)

| terminal | window mapped (ms) | first frame (ms) | idle PSS (MiB) | idle RSS (MiB) | processes |
|---|---|---|---|---|---|
| raterm | 170 | 249 | 254 | 797 | 3 |
| gnome-terminal | 162 | 205 | 27 | 88 | 4 |
| terminator | 248 | 303 | 49 | 105 | 4 |
| alacritty | 122 | 171 | 77 | 258 | 1 |

The memory after an output is measured one second after it is displayed, so
part of it is garbage the web process has not collected yet.

### Scrollback

![scrollback](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/scrollback.svg)

| terminal | lines | filled in (s) | PSS (MiB) | latency (ms) | 4 MiB more (s) | runs |
|---|---|---|---|---|---|---|
| raterm | 10,000 | 0.2 | 276 | 31.9 | 0.55 | 3 |
| raterm | 100,000 | 0.8 | 378 | 34.4 | 0.56 | 3 |
| raterm | 1,000,000 | 7.1 | 662 | 35.9 | 0.59 | 3 |
| gnome-terminal | 10,000 | 0.1 | 28 | 24.2 | 0.11 | 3 |
| gnome-terminal | 100,000 | 0.2 | 30 | 24.7 | 0.10 | 3 |
| gnome-terminal | 1,000,000 | 1.0 | 32 | 22.3 | 0.11 | 3 |
| terminator | 10,000 | 0.1 | 50 | 26.6 | 0.11 | 3 |
| terminator | 100,000 | 0.1 | 54 | 23.4 | 0.11 | 3 |
| terminator | 1,000,000 | 1.1 | 53 | 23.7 | 0.11 | 3 |
| alacritty | 10,000 | 0.1 | 116 | 25.6 | 0.10 | 3 |
| alacritty | 100,000 | 0.4 | 472 | 23.2 | 0.11 | 3 |

raterm keeps its scrollback in memory in the core and only a window of 5,000
lines in the page (see [Spec-Scrollback](Spec-Scrollback)): the latency and
the output speed do not depend on its size, and a line costs about 400 bytes.
Alacritty keeps its whole scrollback in memory too, at about 4 KiB per line;
VTE writes it to temporary files, so the memory of GNOME Terminal and
Terminator does not grow.

## Since the first measures

The first campaign, on Oct 20, 2026, found raterm 25 to 380 times slower than
Alacritty. Profiling showed that the page did the work, not the core: counting
the scrollback after each line walked the whole of it, every screen update of
a batch was rebuilt even though only the last one is painted, and every line
of a large output became a DOM element. Two fixes and M5 (the scrollback kept
by the core, a window of it in the page) changed the time to display 4 MiB:

| workload | Oct 20 (s) | now (s) | faster |
|---|---|---|---|
| ascii | 10.25 | 0.53 | ×19 |
| short lines | 84.73 | 0.75 | ×112 |
| 256 colors | 10.46 | 0.83 | ×13 |
| truecolor | 4.54 | 1.05 | ×4 |
| unicode | 12.41 | 0.43 | ×29 |
| cursor motion | 2.28 | 0.42 | ×5 |

## Running it

The windows open floating at the top left of the current workspace and do not
take the focus; the screen must stay on that workspace until the end, as a
hidden window cannot be read back (its run times out and is skipped). The
script needs `grim` and Hyprland, and only ever closes the windows it opened.

```sh
cargo build --release
BENCH_MIB=4 extra/bench/bench.py run --only startup,latency,throughput --runs 10 --out bench-results   # about 15 minutes
BENCH_MIB=4 extra/bench/bench.py run --only scrollback --runs 3 --out bench-results                  # about 15 minutes
extra/bench/charts/build.sh bench-results ../raterm.wiki/bench                                          # tables and charts
```

`--terminals raterm,gnome-terminal,terminator,alacritty` selects the
terminals; results append to `bench-results/results.jsonl`, so a run on
another screen (at 120 Hz for instance) adds to the same report.
