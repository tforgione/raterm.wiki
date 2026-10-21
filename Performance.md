# Performance

raterm draws its grid with Pango on GTK, and its rich blocks in web views
(see [Spec-Native-grid](Spec-Native-grid)): the specification accepts that it
will never match a GPU terminal. This page measures by how much, against
Alacritty, and against two terminals that are not GPU-accelerated, GNOME
Terminal and Terminator (both on VTE, GNOME's terminal widget), with the
script `extra/bench/bench.py`.

## In short

- **Throughput**: raterm displays a large output 1.2 to 1.6 times slower than
  GNOME Terminal, at 12 to 35 MiB/s against 14 to 53 MiB/s. The three other
  terminals are close to the precision of the measure (a few frames), so the
  ratios are lower bounds. Since the first measures, the fixes of the page,
  M5, those of the core and the native grid (M6) made raterm 18 to 254 times faster (see
  [below](#since-the-first-measures)).
- **Latency** from a program's output to the screen, at 60 Hz: 28 ms median
  for raterm, 21 ms for GNOME Terminal, 21 ms for Terminator and 19 ms for
  Alacritty; at most 42 ms for raterm, 38 ms for the others.
- **Startup**: 125 ms to the first frame, against 196 ms for GNOME
  Terminal, 295 ms for Terminator and 172 ms for Alacritty.
- **Memory**: 45 MiB idle (PSS, in one process: WebKit only starts with
  the first block), against 30 MiB for GNOME Terminal, 50 MiB for Terminator
  and 72 MiB for Alacritty.
- **Scrollback**: since M5, a full scrollback no longer slows raterm down, up
  to 1,000,000 lines; it costs about 312 bytes per line of memory, where VTE
  keeps its scrollback in files and stays flat.

## Setup

- AMD Ryzen 9 5900X, 62 GiB of RAM, NVIDIA RTX 5060 Ti, Arch Linux, Hyprland
  0.56.2, one 2560x1440 screen at 60 Hz.
- raterm at commit `06fdabd` (release build, GTK 3 and Pango, WebKitGTK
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
(17 ms at 60 Hz).

- **Throughput**: the program writes a 4 MiB file to the terminal, then fills
  the screen with a marker color. *Drained* is when its write returns (the
  terminal has read nearly everything); *displayed* is when the marker shows
  up. The workloads are plain text, numbered short lines (`seq`), text with
  256 colors, truecolor text with backgrounds, CJK with emoji, and random
  cursor moves without scrolling (like a full-screen program).
- **Latency**: the program paints a small block in another color when it is
  told to; the time is from the order to the frame showing the block, with a
  random pause between samples to spread them over the frame. Typing is
  not measured.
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

Each terminal runs isolated, without touching the user's own: GNOME Terminal
on a server of its own (`--app-id`) whose settings live in a GSettings
keyfile instead of dconf, Terminator without D-Bus (`-u`) on its own config
file, raterm and Alacritty on their own config files.

## Results

### Throughput

![throughput](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/throughput.svg)

| workload | MiB | raterm | gnome-terminal | terminator | alacritty | raterm / gnome-terminal | raterm / terminator | raterm / alacritty |
|---|---|---|---|---|---|---|---|---|
| ascii | 4.1 | 0.171 s (23.7 MiB/s) | 0.104 s (38.9 MiB/s) | 0.091 s (44.8 MiB/s) | 0.118 s (34.2 MiB/s) | ×1.6 | ×1.9 | ×1.4 |
| short lines | 3.9 | 0.334 s (11.7 MiB/s) | 0.281 s (13.9 MiB/s) | 0.277 s (14.1 MiB/s) | 0.216 s (18.1 MiB/s) | ×1.2 | ×1.2 | ×1.5 |
| 256 colors | 4.0 | 0.184 s (22 MiB/s) | 0.129 s (31.3 MiB/s) | 0.131 s (30.9 MiB/s) | 0.115 s (35.1 MiB/s) | ×1.4 | ×1.4 | ×1.6 |
| truecolor | 4.0 | 0.164 s (24.4 MiB/s) | 0.130 s (30.8 MiB/s) | 0.086 s (46.9 MiB/s) | 0.115 s (34.9 MiB/s) | ×1.3 | ×1.9 | ×1.4 |
| unicode | 4.1 | 0.181 s (22.4 MiB/s) | 0.131 s (30.9 MiB/s) | 0.151 s (26.9 MiB/s) | 0.118 s (34.3 MiB/s) | ×1.4 | ×1.2 | ×1.5 |
| cursor motion | 4.5 | 0.128 s (35.1 MiB/s) | 0.085 s (52.8 MiB/s) | 0.081 s (55.3 MiB/s) | 0.084 s (53.6 MiB/s) | ×1.5 | ×1.6 | ×1.5 |

| workload | terminal | drained (s) | displayed (s) | CPU (s) | PSS after (MiB) |
|---|---|---|---|---|---|
| ascii | raterm | 0.135 | 0.171 | 0.15 | 53 |
| ascii | gnome-terminal | 0.057 | 0.104 | 0.06 | 33 |
| ascii | terminator | 0.053 | 0.091 | 0.06 | 54 |
| ascii | alacritty | 0.072 | 0.118 | 0.08 | 111 |
| short lines | raterm | 0.285 | 0.334 | 0.31 | 54 |
| short lines | gnome-terminal | 0.237 | 0.281 | 0.21 | 31 |
| short lines | terminator | 0.239 | 0.277 | 0.22 | 52 |
| short lines | alacritty | 0.179 | 0.216 | 0.17 | 111 |
| 256 colors | raterm | 0.152 | 0.184 | 0.17 | 64 |
| 256 colors | gnome-terminal | 0.052 | 0.129 | 0.07 | 32 |
| 256 colors | terminator | 0.070 | 0.131 | 0.07 | 54 |
| 256 colors | alacritty | 0.067 | 0.115 | 0.07 | 111 |
| truecolor | raterm | 0.107 | 0.164 | 0.12 | 66 |
| truecolor | gnome-terminal | 0.021 | 0.130 | 0.05 | 34 |
| truecolor | terminator | 0.023 | 0.086 | 0.06 | 52 |
| truecolor | alacritty | 0.056 | 0.115 | 0.07 | 111 |
| unicode | raterm | 0.135 | 0.181 | 0.15 | 65 |
| unicode | gnome-terminal | 0.076 | 0.131 | 0.10 | 45 |
| unicode | terminator | 0.083 | 0.151 | 0.09 | 66 |
| unicode | alacritty | 0.064 | 0.118 | 0.07 | 119 |
| cursor motion | raterm | 0.091 | 0.128 | 0.10 | 49 |
| cursor motion | gnome-terminal | 0.015 | 0.085 | 0.05 | 35 |
| cursor motion | terminator | 0.013 | 0.081 | 0.04 | 55 |
| cursor motion | alacritty | 0.041 | 0.084 | 0.04 | 76 |

raterm drains 4 MiB in 0.09 to 0.29 s, 2 to 7 times slower than the fastest of the
others (terminal state and screen diff), and the screen catches up
0.03 to 0.06 s later. The CPU time is about 0.9 times the time to display.

### Latency

![latency](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/latency.svg)

| setup | min (ms) | median (ms) | p90 (ms) | max (ms) | samples |
|---|---|---|---|---|---|
| raterm @ 60 Hz | 15.4 | 27.8 | 33.8 | 41.8 | 300 |
| gnome-terminal @ 60 Hz | 15.0 | 21.1 | 30.1 | 34.5 | 300 |
| terminator @ 60 Hz | 14.7 | 21.1 | 30.2 | 34.9 | 300 |
| alacritty @ 60 Hz | 11.0 | 19.3 | 27.8 | 38.0 | 300 |

### Startup and memory

![startup](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/startup.svg)

![memory](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/memory.svg)

| terminal | window mapped (ms) | first frame (ms) | idle PSS (MiB) | idle RSS (MiB) | processes |
|---|---|---|---|---|---|
| raterm | 112 | 125 | 45 | 185 | 1 |
| gnome-terminal | 163 | 196 | 30 | 96 | 4 |
| terminator | 244 | 295 | 50 | 113 | 4 |
| alacritty | 132 | 172 | 72 | 262 | 1 |

### Scrollback

![scrollback](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/scrollback.svg)

| terminal | lines | filled in (s) | PSS (MiB) | latency (ms) | 4 MiB more (s) | runs |
|---|---|---|---|---|---|---|
| raterm | 10,000 | 0.1 | 52 | 28.3 | 0.19 | 2 |
| raterm | 100,000 | 0.3 | 79 | 29.9 | 0.15 | 2 |
| raterm | 1,000,000 | 2.1 | 346 | 26.8 | 0.16 | 2 |
| gnome-terminal | 10,000 | 0.1 | 31 | 21.9 | 0.11 | 2 |
| gnome-terminal | 100,000 | 0.2 | 33 | 19.4 | 0.11 | 2 |
| gnome-terminal | 1,000,000 | 1.1 | 34 | 20.6 | 0.11 | 2 |
| terminator | 10,000 | 0.1 | 51 | 23.1 | 0.12 | 2 |
| terminator | 100,000 | 0.2 | 53 | 21.0 | 0.10 | 2 |
| terminator | 1,000,000 | 1.1 | 54 | 22.5 | 0.10 | 2 |
| alacritty | 10,000 | 0.1 | 111 | 25.3 | 0.09 | 2 |
| alacritty | 100,000 | 0.4 | 468 | 27.0 | 0.10 | 2 |

raterm keeps its scrollback in memory in the core and only draws the rows on
screen (see [Spec-Scrollback](Spec-Scrollback)): the latency and
the output speed do not depend on its size, and a line costs about 312 bytes.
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
taking all the pending events at once), and last the native grid, which
replaced the page with Pango drawing, changed the time to display 4 MiB:

| workload | Oct 20 (s) | now (s) | faster |
|---|---|---|---|
| ascii | 10.25 | 0.17 | ×60 |
| short lines | 84.73 | 0.33 | ×254 |
| 256 colors | 10.46 | 0.18 | ×57 |
| truecolor | 4.54 | 0.16 | ×28 |
| unicode | 12.41 | 0.18 | ×68 |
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
