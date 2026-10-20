# Performance

raterm draws its screen with a web view: the specification accepts that it
will never match a GPU terminal. This page measures by how much, against
Alacritty, with the script `extra/bench/bench.py`.

## In short

- **Throughput** is where raterm is far behind: 25 to 380 times slower than
  Alacritty to *display* a large output, between 0.05 and 2 MiB/s. The pty
  itself is read fast (under a second for 4 MiB): the time goes into the web
  view, which works on a single core until it has caught up.
- **Latency** from a program's output to the screen is about two frames
  higher: 36 ms median against 13 ms at 60 Hz, and up to 78 ms.
- **Startup** takes 100 ms more (250 ms to the first frame), and raterm uses
  three times the memory when idle (268 MiB, in three processes).
- Memory **peaks** at 0.4 to 2.1 GiB after a large output, then mostly comes back
  within a minute: it is garbage, not a leak.

## Setup

- AMD Ryzen 9 5900X, 62 GiB of RAM, NVIDIA RTX 5060 Ti, Arch Linux, Hyprland
  0.56.2, one 2560x1440 screen at 60 Hz.
- raterm at commit `96609af` (release build, wry 0.57, WebKitGTK 2.54.1),
  Alacritty 0.17.0.
- Both with the same font (UbuntuMono Nerd Font, 11 pt), a 10,000-line
  scrollback and a 1200x800 floating window; this gives 162x56 cells in raterm
  and 171x50 in Alacritty, whose cells are slightly larger.
- 10 runs of everything per terminal, on a desktop in use: medians are given.

## Method

Everything is measured from outside, the same way for both terminals. A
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
  cursor moves without scrolling (like a full-screen program). The time of
  Alacritty is close to the precision of the measure: its ratios are only
  orders of magnitude.
- **Latency**: the program paints a small block in another color when it is
  told to; the time is from the order to the frame showing the block, with a
  random pause between samples to spread them over the frame. Typing goes
  through more steps in raterm (key event in the page, IPC, pty) that this
  does not measure.
- **Startup**: from the launch request to the first frame painted by the
  program, which fills the screen as soon as it starts. Hyprland's own time
  to open a window is included, the same for both.
- **Memory**: PSS (shared pages counted once) of the terminal and its
  children, without the program running in it: the window process for
  Alacritty, raterm and its two WebKit processes. **CPU** is the time used by
  the same processes during a throughput run.

## Results

### Throughput

![throughput](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/throughput.svg)

| workload | MiB | raterm | alacritty | ratio |
|---|---|---|---|---|
| ascii | 4.1 | 10.255 s (0.396 MiB/s) | 0.114 s (35.7 MiB/s) | ×90 |
| short lines | 3.9 | 84.732 s (0.046 MiB/s) | 0.222 s (17.6 MiB/s) | ×382 |
| 256 colors | 4.0 | 10.461 s (0.385 MiB/s) | 0.117 s (34.4 MiB/s) | ×89 |
| truecolor | 4.0 | 4.540 s (0.884 MiB/s) | 0.102 s (39.4 MiB/s) | ×45 |
| unicode | 4.1 | 12.408 s (0.327 MiB/s) | 0.103 s (39.2 MiB/s) | ×120 |
| cursor motion | 4.5 | 2.280 s (1.97 MiB/s) | 0.089 s (50.4 MiB/s) | ×26 |

| workload | terminal | drained (s) | displayed (s) | CPU (s) | PSS after (MiB) |
|---|---|---|---|---|---|
| ascii | raterm | 0.428 | 10.255 | 10.94 | 440 |
| ascii | alacritty | 0.067 | 0.114 | 0.07 | 126 |
| short lines | raterm | 0.595 | 84.732 | 85.62 | 2123 |
| short lines | alacritty | 0.176 | 0.222 | 0.17 | 126 |
| 256 colors | raterm | 0.647 | 10.461 | 11.67 | 1299 |
| 256 colors | alacritty | 0.070 | 0.117 | 0.07 | 126 |
| truecolor | raterm | 0.760 | 4.540 | 5.75 | 1179 |
| truecolor | alacritty | 0.057 | 0.102 | 0.06 | 126 |
| unicode | raterm | 0.307 | 12.408 | 13.03 | 504 |
| unicode | alacritty | 0.062 | 0.103 | 0.07 | 134 |
| cursor motion | raterm | 0.346 | 2.280 | 3.15 | 1589 |
| cursor motion | alacritty | 0.038 | 0.089 | 0.04 | 91 |

raterm reads the pty 3 to 13 times slower than Alacritty (terminal state,
screen diff and JSON events), but that is only a fraction of the time: the
CPU time is about the time to display, almost all of it in the web process.
As the pty does not wait for the page, the program ends long before the
screen does; a `Ctrl-C` cannot stop the output already read, and raterm keeps
catching up for up to a minute and a half.

I believe the cost is per line scrolled out: every line becomes a DOM element
of the scrollback, which drops the oldest ones past 10,000 lines. Short lines
are the worst case (`short lines` is 600,000 lines for 4 MiB, with the visible
screen rewritten each batch), and `cursor motion`, which never scrolls, is
the best one. This is not profiled yet.

### Latency

![latency](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/latency.svg)

| setup | min (ms) | median (ms) | p90 (ms) | max (ms) | samples |
|---|---|---|---|---|---|
| raterm @ 60 Hz | 18.0 | 36.4 | 70.2 | 77.7 | 600 |
| alacritty @ 60 Hz | 11.1 | 12.9 | 31.9 | 37.3 | 600 |

The minimum is close for both (one frame): a change can reach the screen as
fast in raterm, but it often misses one or two frames more, as the page
applies events at the next animation frame and then lays out and paints.

### Startup and memory

![startup](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/startup.svg)

![memory](https://git.tforgione.fr/tforgione/raterm/wiki/raw/bench/memory.svg)

| terminal | window mapped (ms) | first frame (ms) | idle PSS (MiB) | processes |
|---|---|---|---|---|
| raterm | 168 | 249 | 268 | 3 |
| alacritty | 99 | 144 | 87 | 1 |

The memory after an output is measured one second after it is displayed. A
single check later on showed that it mostly goes back down: after `short
lines`, from 2,120 MiB at one second to 1,595 MiB at ten and 330 MiB at a
minute; after `256 colors`, from 1,266 to 587 MiB. What stays above the idle
state is the 10,000 lines of scrollback in the DOM.

## Running it

The windows open floating at the top left of the current workspace and do not
take the focus; the screen must stay on that workspace until the end, as a
hidden window cannot be read back (its run times out and is skipped). The
script needs `grim` and Hyprland, and only ever closes the windows it opened.

```sh
cargo build --release
BENCH_MIB=4 extra/bench/bench.py run --runs 10 --out bench-results   # about 30 minutes
extra/bench/charts/build.sh bench-results ../raterm.wiki/bench           # tables and charts
```

`--only startup,latency,throughput` and `--terminals raterm,alacritty`
select what to run; results append to `bench-results/results.jsonl`, so a run
on another screen (at 120 Hz for instance) adds to the same report.
