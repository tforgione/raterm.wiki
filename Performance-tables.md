# Performance tables

The measures behind the charts of [Performance](Performance), where the
setup and the method are: medians over 5 runs (2 for the scrollback).

## Throughput

| workload | MiB | raterm | gnome-terminal | terminator | alacritty | raterm / gnome-terminal | raterm / terminator | raterm / alacritty |
|---|---|---|---|---|---|---|---|---|
| ascii | 4.1 | 0.164 s (24.7 MiB/s) | 0.114 s (35.7 MiB/s) | 0.115 s (35.2 MiB/s) | 0.118 s (34.5 MiB/s) | ×1.4 | ×1.4 | ×1.4 |
| short lines | 3.9 | 0.280 s (13.9 MiB/s) | 0.282 s (13.8 MiB/s) | 0.287 s (13.6 MiB/s) | 0.216 s (18 MiB/s) | ×1.0 | ×1.0 | ×1.3 |
| 256 colors | 4.0 | 0.179 s (22.5 MiB/s) | 0.131 s (30.8 MiB/s) | 0.131 s (30.8 MiB/s) | 0.116 s (34.7 MiB/s) | ×1.4 | ×1.4 | ×1.5 |
| truecolor | 4.0 | 0.131 s (30.6 MiB/s) | 0.124 s (32.4 MiB/s) | 0.089 s (45.3 MiB/s) | 0.100 s (40 MiB/s) | ×1.1 | ×1.5 | ×1.3 |
| unicode | 4.1 | 0.135 s (30 MiB/s) | 0.174 s (23.3 MiB/s) | 0.149 s (27.2 MiB/s) | 0.117 s (34.6 MiB/s) | ×0.8 | ×0.9 | ×1.2 |
| cursor motion | 4.5 | 0.095 s (47.5 MiB/s) | 0.077 s (58.1 MiB/s) | 0.078 s (57.7 MiB/s) | 0.082 s (54.5 MiB/s) | ×1.2 | ×1.2 | ×1.1 |

| workload | terminal | drained (s) | displayed (s) | CPU (s) | PSS after (MiB) |
|---|---|---|---|---|---|
| ascii | raterm | 0.120 | 0.164 | 0.14 | 57 |
| ascii | gnome-terminal | 0.052 | 0.114 | 0.06 | 29 |
| ascii | terminator | 0.048 | 0.115 | 0.06 | 51 |
| ascii | alacritty | 0.074 | 0.118 | 0.08 | 92 |
| short lines | raterm | 0.240 | 0.280 | 0.26 | 56 |
| short lines | gnome-terminal | 0.236 | 0.282 | 0.21 | 26 |
| short lines | terminator | 0.226 | 0.287 | 0.21 | 49 |
| short lines | alacritty | 0.175 | 0.216 | 0.17 | 92 |
| 256 colors | raterm | 0.118 | 0.179 | 0.14 | 67 |
| 256 colors | gnome-terminal | 0.028 | 0.131 | 0.07 | 29 |
| 256 colors | terminator | 0.075 | 0.131 | 0.07 | 52 |
| 256 colors | alacritty | 0.064 | 0.116 | 0.07 | 92 |
| truecolor | raterm | 0.088 | 0.131 | 0.10 | 69 |
| truecolor | gnome-terminal | 0.021 | 0.124 | 0.05 | 29 |
| truecolor | terminator | 0.033 | 0.089 | 0.05 | 49 |
| truecolor | alacritty | 0.061 | 0.100 | 0.07 | 92 |
| unicode | raterm | 0.108 | 0.135 | 0.13 | 60 |
| unicode | gnome-terminal | 0.074 | 0.174 | 0.11 | 33 |
| unicode | terminator | 0.092 | 0.149 | 0.10 | 56 |
| unicode | alacritty | 0.068 | 0.117 | 0.08 | 94 |
| cursor motion | raterm | 0.058 | 0.095 | 0.08 | 53 |
| cursor motion | gnome-terminal | 0.014 | 0.077 | 0.05 | 30 |
| cursor motion | terminator | 0.013 | 0.078 | 0.04 | 53 |
| cursor motion | alacritty | 0.039 | 0.082 | 0.04 | 57 |

## Latency

| setup | min (ms) | median (ms) | p90 (ms) | max (ms) | samples |
|---|---|---|---|---|---|
| raterm @ 60 Hz | 17.0 | 27.3 | 34.5 | 49.2 | 300 |
| gnome-terminal @ 60 Hz | 15.7 | 22.7 | 29.9 | 33.0 | 300 |
| terminator @ 60 Hz | 15.5 | 22.3 | 30.3 | 34.7 | 300 |
| alacritty @ 60 Hz | 11.3 | 19.0 | 27.1 | 35.4 | 300 |

## Startup and memory

| terminal | window mapped (ms) | first frame (ms) | idle PSS (MiB) | idle RSS (MiB) | processes |
|---|---|---|---|---|---|
| raterm | 114 | 131 | 49 | 162 | 1 |
| gnome-terminal | 169 | 210 | 25 | 74 | 4 |
| terminator | 249 | 300 | 48 | 95 | 4 |
| alacritty | 124 | 167 | 53 | 161 | 1 |

## Scrollback

| terminal | lines | filled in (s) | PSS (MiB) | latency (ms) | 4 MiB more (s) | runs |
|---|---|---|---|---|---|---|
| raterm | 10,000 | 0.1 | 56 | 30.4 | 0.16 | 2 |
| raterm | 100,000 | 0.2 | 86 | 26.5 | 0.17 | 2 |
| raterm | 1,000,000 | 1.8 | 376 | 27.7 | 0.16 | 2 |
| gnome-terminal | 10,000 | 0.1 | 26 | 23.7 | 0.10 | 2 |
| gnome-terminal | 100,000 | 0.2 | 28 | 24.2 | 0.10 | 2 |
| gnome-terminal | 1,000,000 | 1.1 | 29 | 21.2 | 0.14 | 2 |
| terminator | 10,000 | 0.1 | 49 | 22.8 | 0.13 | 2 |
| terminator | 100,000 | 0.2 | 51 | 22.1 | 0.10 | 2 |
| terminator | 1,000,000 | 1.1 | 52 | 22.8 | 0.11 | 2 |
| alacritty | 10,000 | 0.1 | 92 | 21.6 | 0.09 | 2 |
| alacritty | 100,000 | 0.3 | 451 | 20.8 | 0.10 | 2 |

## Blocks

| blocks | PSS before (MiB) | PSS with blocks (MiB) | RSS (MiB) | processes | runs |
|---|---|---|---|---|---|
| 20 | 49 | 240 | 639 | 3 | 5 |
| 200 | 48 | 240 | 640 | 3 | 5 |

## Since the first measures

raterm's time to display 4 MiB, on Oct 20, 2026 and now:

| workload | Oct 20 (s) | now (s) | faster |
|---|---|---|---|
| ascii | 10.25 | 0.16 | ×62 |
| short lines | 84.73 | 0.28 | ×303 |
| 256 colors | 10.46 | 0.18 | ×58 |
| truecolor | 4.54 | 0.13 | ×35 |
| unicode | 12.41 | 0.14 | ×92 |
| cursor motion | 2.28 | 0.09 | ×24 |
