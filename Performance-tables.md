# Performance tables

The measures behind the charts of [Performance](Performance), where the
setup and the method are: medians over 5 runs (2 for the scrollback,
3 for vtebench).

## Throughput

| workload | MiB | raterm | gnome-terminal | terminator | alacritty | kitty | foot | raterm / gnome-terminal | raterm / terminator | raterm / alacritty | raterm / kitty | raterm / foot |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ascii | 4.1 | 0.128 s (31.6 MiB/s) | 0.118 s (34.4 MiB/s) | 0.127 s (32 MiB/s) | 0.118 s (34.5 MiB/s) | 0.082 s (49.3 MiB/s) | 0.085 s (47.9 MiB/s) | ×1.1 | ×1.0 | ×1.1 | ×1.6 | ×1.5 |
| short lines | 3.9 | 0.252 s (15.5 MiB/s) | 0.315 s (12.4 MiB/s) | 0.282 s (13.8 MiB/s) | 0.217 s (17.9 MiB/s) | 0.231 s (16.9 MiB/s) | 0.206 s (18.9 MiB/s) | ×0.8 | ×0.9 | ×1.2 | ×1.1 | ×1.2 |
| 256 colors | 4.0 | 0.122 s (33.1 MiB/s) | 0.121 s (33.3 MiB/s) | 0.131 s (30.7 MiB/s) | 0.116 s (34.7 MiB/s) | 0.148 s (27.2 MiB/s) | 0.073 s (55.6 MiB/s) | ×1.0 | ×0.9 | ×1.0 | ×0.8 | ×1.7 |
| truecolor | 4.0 | 0.118 s (34.1 MiB/s) | 0.117 s (34.3 MiB/s) | 0.117 s (34.3 MiB/s) | 0.117 s (34.4 MiB/s) | 0.084 s (47.6 MiB/s) | 0.069 s (57.8 MiB/s) | ×1.0 | ×1.0 | ×1.0 | ×1.4 | ×1.7 |
| unicode | 4.1 | 0.132 s (30.9 MiB/s) | 0.164 s (24.8 MiB/s) | 0.167 s (24.4 MiB/s) | 0.117 s (34.8 MiB/s) | 0.116 s (35 MiB/s) | 0.116 s (34.9 MiB/s) | ×0.8 | ×0.8 | ×1.1 | ×1.1 | ×1.1 |
| cursor motion | 4.5 | 0.086 s (52.1 MiB/s) | 0.086 s (52.1 MiB/s) | 0.072 s (62.3 MiB/s) | 0.084 s (53.5 MiB/s) | 0.116 s (38.7 MiB/s) | 0.068 s (66.2 MiB/s) | ×1.0 | ×1.2 | ×1.0 | ×0.7 | ×1.3 |

| workload | terminal | drained (s) | displayed (s) | CPU (s) | PSS after (MiB) |
|---|---|---|---|---|---|
| ascii | raterm | 0.085 | 0.128 | 0.11 | 64 |
| ascii | gnome-terminal | 0.051 | 0.118 | 0.06 | 31 |
| ascii | terminator | 0.060 | 0.127 | 0.06 | 54 |
| ascii | alacritty | 0.071 | 0.118 | 0.08 | 123 |
| ascii | kitty | 0.044 | 0.082 | 0.07 | 197 |
| ascii | foot | 0.043 | 0.085 | 0.07 | 42 |
| short lines | raterm | 0.209 | 0.252 | 0.24 | 64 |
| short lines | gnome-terminal | 0.239 | 0.315 | 0.22 | 29 |
| short lines | terminator | 0.236 | 0.282 | 0.22 | 52 |
| short lines | alacritty | 0.174 | 0.217 | 0.16 | 123 |
| short lines | kitty | 0.191 | 0.231 | 0.33 | 196 |
| short lines | foot | 0.163 | 0.206 | 0.20 | 42 |
| 256 colors | raterm | 0.078 | 0.122 | 0.09 | 70 |
| 256 colors | gnome-terminal | 0.060 | 0.121 | 0.07 | 31 |
| 256 colors | terminator | 0.058 | 0.131 | 0.07 | 54 |
| 256 colors | alacritty | 0.058 | 0.116 | 0.06 | 123 |
| 256 colors | kitty | 0.105 | 0.148 | 0.12 | 194 |
| 256 colors | foot | 0.041 | 0.073 | 0.07 | 42 |
| truecolor | raterm | 0.055 | 0.118 | 0.07 | 70 |
| truecolor | gnome-terminal | 0.052 | 0.117 | 0.05 | 32 |
| truecolor | terminator | 0.049 | 0.117 | 0.06 | 51 |
| truecolor | alacritty | 0.064 | 0.117 | 0.06 | 123 |
| truecolor | kitty | 0.064 | 0.084 | 0.08 | 193 |
| truecolor | foot | 0.037 | 0.069 | 0.06 | 39 |
| unicode | raterm | 0.106 | 0.132 | 0.12 | 88 |
| unicode | gnome-terminal | 0.104 | 0.164 | 0.10 | 47 |
| unicode | terminator | 0.102 | 0.167 | 0.10 | 69 |
| unicode | alacritty | 0.062 | 0.117 | 0.07 | 133 |
| unicode | kitty | 0.096 | 0.116 | 0.13 | 209 |
| unicode | foot | 0.069 | 0.116 | 0.09 | 53 |
| cursor motion | raterm | 0.046 | 0.086 | 0.06 | 61 |
| cursor motion | gnome-terminal | 0.013 | 0.086 | 0.04 | 33 |
| cursor motion | terminator | 0.013 | 0.072 | 0.04 | 55 |
| cursor motion | alacritty | 0.038 | 0.084 | 0.04 | 88 |
| cursor motion | kitty | 0.079 | 0.116 | 0.09 | 138 |
| cursor motion | foot | 0.027 | 0.068 | 0.05 | 9 |

## vtebench

| benchmark (ms) | raterm | gnome-terminal | terminator | alacritty | kitty | foot | raterm / fastest other |
|---|---|---|---|---|---|---|---|
| cursor_motion | 11.0 | 7.0 | 5.0 | 11.0 | 58.0 | 9.0 | ×2.2 |
| dense_cells | 31.0 | 66.0 | 66.0 | 35.0 | 85.0 | 30.0 | ×1.0 |
| light_cells | 6.0 | 1.0 | 1.0 | 7.0 | 4.0 | 5.0 | ×6.0 |
| medium_cells | 7.0 | 3.0 | 3.0 | 8.0 | 22.0 | 7.0 | ×2.3 |
| scrolling | 148.0 | 169.0 | 169.0 | 123.0 | 138.0 | 125.0 | ×1.2 |
| scrolling_bottom_region | 132.0 | 161.0 | 162.0 | 124.0 | 129.0 | 124.0 | ×1.1 |
| scrolling_bottom_small_region | 131.0 | 167.0 | 166.0 | 124.0 | 128.0 | 125.0 | ×1.1 |
| scrolling_fullscreen | 13.0 | 11.0 | 13.0 | 7.0 | 12.0 | 5.0 | ×2.6 |
| scrolling_top_region | 130.0 | 185.0 | 186.0 | 123.0 | 127.0 | 125.5 | ×1.1 |
| scrolling_top_small_region | 130.0 | 174.0 | 174.0 | 124.0 | 128.0 | 125.0 | ×1.0 |
| sync_medium_cells | 8.0 | 3.0 | 3.0 | 8.0 | 36.0 | 9.0 | ×2.7 |
| unicode | 6.0 | 2.0 | 2.0 | 7.0 | 6.0 | 11.0 | ×3.0 |

## Latency

| setup | min (ms) | median (ms) | p90 (ms) | max (ms) | samples |
|---|---|---|---|---|---|
| raterm @ 60 Hz | 1.0 | 9.7 | 16.8 | 22.2 | 300 |
| gnome-terminal @ 60 Hz | 1.2 | 10.9 | 17.6 | 23.7 | 300 |
| terminator @ 60 Hz | 1.2 | 10.0 | 16.7 | 21.1 | 300 |
| alacritty @ 60 Hz | 1.5 | 9.5 | 16.1 | 19.8 | 300 |
| kitty @ 60 Hz | 0.7 | 9.0 | 16.0 | 21.8 | 300 |
| foot @ 60 Hz | 1.1 | 9.9 | 17.2 | 23.6 | 300 |

## Startup and memory

| terminal | window mapped (ms) | first frame (ms) | idle PSS (MiB) | idle RSS (MiB) | processes |
|---|---|---|---|---|---|
| raterm | 107 | 148 | 56 | 184 | 1 |
| gnome-terminal | 161 | 198 | 28 | 88 | 4 |
| terminator | 246 | 289 | 50 | 106 | 4 |
| alacritty | 124 | 169 | 84 | 258 | 1 |
| kitty | 93 | 248 | 140 | 336 | 3 |
| foot | 33 | 79 | 9 | 24 | 1 |

## Scrollback

| terminal | lines | filled in (s) | PSS (MiB) | latency (ms) | 4 MiB more (s) | runs |
|---|---|---|---|---|---|---|
| raterm | 10,000 | 0.1 | 64 | 10.9 | 0.15 | 2 |
| raterm | 100,000 | 0.2 | 89 | 9.4 | 0.16 | 2 |
| raterm | 1,000,000 | 1.3 | 338 | 9.5 | 0.10 | 2 |
| gnome-terminal | 10,000 | 0.1 | 29 | 11.0 | 0.09 | 2 |
| gnome-terminal | 100,000 | 0.1 | 33 | 9.4 | 0.10 | 2 |
| gnome-terminal | 1,000,000 | 1.1 | 32 | 9.0 | 0.10 | 2 |
| terminator | 10,000 | 0.1 | 51 | 10.6 | 0.10 | 2 |
| terminator | 100,000 | 0.2 | 54 | 9.2 | 0.13 | 2 |
| terminator | 1,000,000 | 1.1 | 54 | 10.6 | 0.13 | 2 |
| alacritty | 10,000 | 0.1 | 123 | 12.9 | 0.09 | 2 |
| alacritty | 100,000 | 0.4 | 481 | 9.7 | 0.13 | 2 |
| kitty | 10,000 | 0.1 | 194 | 11.8 | 0.09 | 2 |
| kitty | 100,000 | 0.2 | 668 | 11.8 | 0.10 | 2 |
| kitty | 1,000,000 | 1.1 | 5369 | 8.9 | 0.10 | 2 |
| foot | 10,000 | 0.1 | 29 | 11.6 | 0.10 | 2 |
| foot | 100,000 | 0.2 | 211 | 10.4 | 0.10 | 2 |
| foot | 1,000,000 | 1.1 | 2031 | 11.9 | 0.11 | 2 |

## Blocks

| blocks | PSS before (MiB) | PSS with blocks (MiB) | RSS (MiB) | processes | runs |
|---|---|---|---|---|---|
| 20 | 56 | 473 | 1178 | 3 | 5 |
| 200 | 56 | 481 | 1188 | 3 | 5 |

## Since the first measures

raterm's time to display 4 MiB, on Oct 20, 2026 and now:

| workload | Oct 20 (s) | now (s) | faster |
|---|---|---|---|
| ascii | 10.25 | 0.13 | ×80 |
| short lines | 84.73 | 0.25 | ×337 |
| 256 colors | 10.46 | 0.12 | ×86 |
| truecolor | 4.54 | 0.12 | ×39 |
| unicode | 12.41 | 0.13 | ×94 |
| cursor motion | 2.28 | 0.09 | ×26 |
