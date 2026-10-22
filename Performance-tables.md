# Performance tables

The measures behind the charts of [Performance](Performance), where the
setup and the method are: medians over 5 runs (2 for the scrollback).

## Throughput

| workload | MiB | raterm | gnome-terminal | terminator | alacritty | raterm / gnome-terminal | raterm / terminator | raterm / alacritty |
|---|---|---|---|---|---|---|---|---|
| ascii | 4.1 | 0.162 s (25.1 MiB/s) | 0.111 s (36.5 MiB/s) | 0.118 s (34.3 MiB/s) | 0.116 s (35.1 MiB/s) | ×1.5 | ×1.4 | ×1.4 |
| short lines | 3.9 | 0.278 s (14 MiB/s) | 0.280 s (13.9 MiB/s) | 0.278 s (14 MiB/s) | 0.247 s (15.8 MiB/s) | ×1.0 | ×1.0 | ×1.1 |
| 256 colors | 4.0 | 0.132 s (30.5 MiB/s) | 0.120 s (33.7 MiB/s) | 0.115 s (35 MiB/s) | 0.115 s (35.1 MiB/s) | ×1.1 | ×1.1 | ×1.2 |
| truecolor | 4.0 | 0.112 s (35.9 MiB/s) | 0.097 s (41.3 MiB/s) | 0.088 s (45.5 MiB/s) | 0.115 s (35 MiB/s) | ×1.2 | ×1.3 | ×1.0 |
| unicode | 4.1 | 0.155 s (26.2 MiB/s) | 0.133 s (30.5 MiB/s) | 0.147 s (27.5 MiB/s) | 0.116 s (34.9 MiB/s) | ×1.2 | ×1.0 | ×1.3 |
| cursor motion | 4.5 | 0.110 s (40.8 MiB/s) | 0.096 s (46.9 MiB/s) | 0.081 s (55.5 MiB/s) | 0.082 s (55.2 MiB/s) | ×1.1 | ×1.4 | ×1.4 |

| workload | terminal | drained (s) | displayed (s) | CPU (s) | PSS after (MiB) |
|---|---|---|---|---|---|
| ascii | raterm | 0.113 | 0.162 | 0.13 | 76 |
| ascii | gnome-terminal | 0.057 | 0.111 | 0.06 | 33 |
| ascii | terminator | 0.056 | 0.118 | 0.06 | 54 |
| ascii | alacritty | 0.076 | 0.116 | 0.08 | 189 |
| short lines | raterm | 0.236 | 0.278 | 0.26 | 75 |
| short lines | gnome-terminal | 0.242 | 0.280 | 0.22 | 31 |
| short lines | terminator | 0.231 | 0.278 | 0.22 | 52 |
| short lines | alacritty | 0.189 | 0.247 | 0.17 | 189 |
| 256 colors | raterm | 0.095 | 0.132 | 0.11 | 82 |
| 256 colors | gnome-terminal | 0.062 | 0.120 | 0.07 | 33 |
| 256 colors | terminator | 0.073 | 0.115 | 0.07 | 55 |
| 256 colors | alacritty | 0.066 | 0.115 | 0.07 | 189 |
| truecolor | raterm | 0.070 | 0.112 | 0.08 | 81 |
| truecolor | gnome-terminal | 0.022 | 0.097 | 0.05 | 34 |
| truecolor | terminator | 0.046 | 0.088 | 0.05 | 52 |
| truecolor | alacritty | 0.059 | 0.115 | 0.05 | 189 |
| unicode | raterm | 0.114 | 0.155 | 0.12 | 101 |
| unicode | gnome-terminal | 0.080 | 0.133 | 0.10 | 58 |
| unicode | terminator | 0.083 | 0.147 | 0.11 | 79 |
| unicode | alacritty | 0.071 | 0.116 | 0.08 | 207 |
| cursor motion | raterm | 0.048 | 0.110 | 0.07 | 72 |
| cursor motion | gnome-terminal | 0.014 | 0.096 | 0.04 | 35 |
| cursor motion | terminator | 0.014 | 0.081 | 0.04 | 56 |
| cursor motion | alacritty | 0.038 | 0.082 | 0.04 | 153 |

## Latency

| setup | min (ms) | median (ms) | p90 (ms) | max (ms) | samples |
|---|---|---|---|---|---|
| raterm @ 60 Hz | 1.2 | 9.7 | 16.6 | 21.1 | 300 |
| gnome-terminal @ 60 Hz | 1.4 | 10.8 | 16.8 | 20.6 | 300 |
| terminator @ 60 Hz | 1.5 | 10.9 | 17.6 | 20.8 | 300 |
| alacritty @ 60 Hz | 1.4 | 10.4 | 16.4 | 19.7 | 300 |

## Startup and memory

| terminal | window mapped (ms) | first frame (ms) | idle PSS (MiB) | idle RSS (MiB) | processes |
|---|---|---|---|---|---|
| raterm | 118 | 131 | 67 | 183 | 1 |
| gnome-terminal | 161 | 197 | 30 | 88 | 4 |
| terminator | 252 | 300 | 51 | 105 | 4 |
| alacritty | 120 | 169 | 150 | 258 | 1 |

## Scrollback

| terminal | lines | filled in (s) | PSS (MiB) | latency (ms) | 4 MiB more (s) | runs |
|---|---|---|---|---|---|---|
| raterm | 10,000 | 0.1 | 75 | 10.1 | 0.16 | 2 |
| raterm | 100,000 | 0.2 | 101 | 10.0 | 0.15 | 2 |
| raterm | 1,000,000 | 1.8 | 349 | 12.5 | 0.15 | 2 |
| gnome-terminal | 10,000 | 0.1 | 31 | 11.7 | 0.10 | 2 |
| gnome-terminal | 100,000 | 0.2 | 33 | 9.6 | 0.10 | 2 |
| gnome-terminal | 1,000,000 | 1.1 | 35 | 10.8 | 0.12 | 2 |
| terminator | 10,000 | 0.1 | 52 | 10.0 | 0.10 | 2 |
| terminator | 100,000 | 0.2 | 53 | 9.3 | 0.12 | 2 |
| terminator | 1,000,000 | 1.1 | 55 | 9.8 | 0.13 | 2 |
| alacritty | 10,000 | 0.1 | 189 | 10.8 | 0.12 | 2 |
| alacritty | 100,000 | 0.4 | 546 | 9.9 | 0.09 | 2 |

## Blocks

| blocks | PSS before (MiB) | PSS with blocks (MiB) | RSS (MiB) | processes | runs |
|---|---|---|---|---|---|
| 20 | 67 | 368 | 790 | 3 | 5 |
| 200 | 67 | 368 | 791 | 3 | 5 |

## Since the first measures

raterm's time to display 4 MiB, on Oct 20, 2026 and now:

| workload | Oct 20 (s) | now (s) | faster |
|---|---|---|---|
| ascii | 10.25 | 0.16 | ×63 |
| short lines | 84.73 | 0.28 | ×304 |
| 256 colors | 10.46 | 0.13 | ×79 |
| truecolor | 4.54 | 0.11 | ×41 |
| unicode | 12.41 | 0.15 | ×80 |
| cursor motion | 2.28 | 0.11 | ×21 |
