# Performance tables

The measures behind the charts of [Performance](Performance), where the
setup and the method are: medians over 5 runs (2 for the scrollback,
3 for vtebench).

## Throughput

| workload | MiB | raterm | gnome-terminal | terminator | alacritty | kitty | foot | raterm / gnome-terminal | raterm / terminator | raterm / alacritty | raterm / kitty | raterm / foot |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ascii | 4.1 | 0.115 s (35.3 MiB/s) | 0.097 s (41.8 MiB/s) | 0.094 s (42.9 MiB/s) | 0.119 s (34.1 MiB/s) | 0.067 s (60.2 MiB/s) | 0.086 s (47 MiB/s) | ×1.2 | ×1.2 | ×1.0 | ×1.7 | ×1.3 |
| short lines | 3.9 | 0.249 s (15.6 MiB/s) | 0.315 s (12.4 MiB/s) | 0.281 s (13.9 MiB/s) | 0.217 s (17.9 MiB/s) | 0.233 s (16.7 MiB/s) | 0.206 s (18.9 MiB/s) | ×0.8 | ×0.9 | ×1.1 | ×1.1 | ×1.2 |
| 256 colors | 4.0 | 0.118 s (34.3 MiB/s) | 0.117 s (34.6 MiB/s) | 0.121 s (33.3 MiB/s) | 0.118 s (34.2 MiB/s) | 0.147 s (27.4 MiB/s) | 0.085 s (47.6 MiB/s) | ×1.0 | ×1.0 | ×1.0 | ×0.8 | ×1.4 |
| truecolor | 4.0 | 0.092 s (43.5 MiB/s) | 0.102 s (39.5 MiB/s) | 0.091 s (44.3 MiB/s) | 0.087 s (46.3 MiB/s) | 0.084 s (47.9 MiB/s) | 0.085 s (47.4 MiB/s) | ×0.9 | ×1.0 | ×1.1 | ×1.1 | ×1.1 |
| unicode | 4.1 | 0.137 s (29.6 MiB/s) | 0.151 s (26.9 MiB/s) | 0.161 s (25.2 MiB/s) | 0.118 s (34.5 MiB/s) | 0.117 s (34.8 MiB/s) | 0.120 s (33.9 MiB/s) | ×0.9 | ×0.9 | ×1.2 | ×1.2 | ×1.1 |
| cursor motion | 4.5 | 0.082 s (54.7 MiB/s) | 0.100 s (44.8 MiB/s) | 0.086 s (52.2 MiB/s) | 0.085 s (53.1 MiB/s) | 0.116 s (38.8 MiB/s) | 0.063 s (71.1 MiB/s) | ×0.8 | ×1.0 | ×1.0 | ×0.7 | ×1.3 |

| workload | terminal | drained (s) | displayed (s) | CPU (s) | PSS after (MiB) |
|---|---|---|---|---|---|
| ascii | raterm | 0.080 | 0.115 | 0.09 | 55 |
| ascii | gnome-terminal | 0.048 | 0.097 | 0.06 | 27 |
| ascii | terminator | 0.056 | 0.094 | 0.06 | 50 |
| ascii | alacritty | 0.074 | 0.119 | 0.08 | 118 |
| ascii | kitty | 0.042 | 0.067 | 0.07 | 191 |
| ascii | foot | 0.042 | 0.086 | 0.06 | 40 |
| short lines | raterm | 0.210 | 0.249 | 0.23 | 54 |
| short lines | gnome-terminal | 0.244 | 0.315 | 0.22 | 26 |
| short lines | terminator | 0.230 | 0.281 | 0.22 | 49 |
| short lines | alacritty | 0.174 | 0.217 | 0.17 | 118 |
| short lines | kitty | 0.196 | 0.233 | 0.34 | 189 |
| short lines | foot | 0.159 | 0.206 | 0.19 | 40 |
| 256 colors | raterm | 0.078 | 0.118 | 0.09 | 60 |
| 256 colors | gnome-terminal | 0.057 | 0.117 | 0.07 | 28 |
| 256 colors | terminator | 0.074 | 0.121 | 0.07 | 50 |
| 256 colors | alacritty | 0.069 | 0.118 | 0.07 | 118 |
| 256 colors | kitty | 0.104 | 0.147 | 0.12 | 189 |
| 256 colors | foot | 0.039 | 0.085 | 0.06 | 40 |
| truecolor | raterm | 0.056 | 0.092 | 0.06 | 60 |
| truecolor | gnome-terminal | 0.050 | 0.102 | 0.06 | 28 |
| truecolor | terminator | 0.046 | 0.091 | 0.05 | 49 |
| truecolor | alacritty | 0.053 | 0.087 | 0.05 | 118 |
| truecolor | kitty | 0.063 | 0.084 | 0.08 | 189 |
| truecolor | foot | 0.037 | 0.085 | 0.06 | 38 |
| unicode | raterm | 0.105 | 0.137 | 0.12 | 67 |
| unicode | gnome-terminal | 0.098 | 0.151 | 0.10 | 33 |
| unicode | terminator | 0.090 | 0.161 | 0.11 | 55 |
| unicode | alacritty | 0.064 | 0.118 | 0.08 | 120 |
| unicode | kitty | 0.094 | 0.117 | 0.12 | 193 |
| unicode | foot | 0.071 | 0.120 | 0.10 | 44 |
| cursor motion | raterm | 0.046 | 0.082 | 0.06 | 51 |
| cursor motion | gnome-terminal | 0.015 | 0.100 | 0.04 | 30 |
| cursor motion | terminator | 0.014 | 0.086 | 0.04 | 52 |
| cursor motion | alacritty | 0.039 | 0.085 | 0.04 | 83 |
| cursor motion | kitty | 0.084 | 0.116 | 0.10 | 136 |
| cursor motion | foot | 0.024 | 0.063 | 0.04 | 8 |

## vtebench

| benchmark (ms) | raterm | gnome-terminal | terminator | alacritty | kitty | foot | raterm / fastest other |
|---|---|---|---|---|---|---|---|
| cursor_motion | 11.0 | 5.0 | 6.0 | 11.0 | 59.0 | 9.0 | ×2.2 |
| dense_cells | 30.0 | 67.0 | 65.0 | 34.0 | 86.0 | 30.0 | ×1.0 |
| light_cells | 6.0 | 1.0 | 1.0 | 7.0 | 4.0 | 5.0 | ×6.0 |
| medium_cells | 7.0 | 3.0 | 3.0 | 8.0 | 22.0 | 7.0 | ×2.3 |
| scrolling | 150.0 | 167.0 | 169.0 | 122.0 | 144.0 | 125.0 | ×1.2 |
| scrolling_bottom_region | 131.0 | 160.0 | 160.5 | 123.0 | 128.0 | 125.0 | ×1.1 |
| scrolling_bottom_small_region | 131.0 | 163.0 | 167.0 | 123.0 | 128.0 | 126.0 | ×1.1 |
| scrolling_fullscreen | 13.0 | 10.5 | 11.0 | 7.0 | 13.0 | 5.0 | ×2.6 |
| scrolling_top_region | 131.5 | 184.0 | 184.0 | 123.0 | 127.0 | 126.0 | ×1.1 |
| scrolling_top_small_region | 130.0 | 172.0 | 173.0 | 124.0 | 128.0 | 125.5 | ×1.0 |
| sync_medium_cells | 8.0 | 3.0 | 3.0 | 8.0 | 36.0 | 9.0 | ×2.7 |
| unicode | 6.0 | 2.0 | 2.0 | 7.0 | 6.0 | 11.0 | ×3.0 |

## Latency

| setup | min (ms) | median (ms) | p90 (ms) | max (ms) | samples |
|---|---|---|---|---|---|
| raterm @ 60 Hz | 1.0 | 9.8 | 17.6 | 25.1 | 300 |
| gnome-terminal @ 60 Hz | 1.3 | 10.2 | 17.6 | 27.2 | 300 |
| terminator @ 60 Hz | 1.2 | 10.9 | 18.1 | 25.4 | 300 |
| alacritty @ 60 Hz | 1.2 | 9.7 | 17.4 | 20.8 | 300 |
| kitty @ 60 Hz | 0.7 | 10.1 | 17.0 | 22.4 | 300 |
| foot @ 60 Hz | 1.0 | 9.7 | 16.4 | 23.4 | 300 |

## Startup and memory

| terminal | window mapped (ms) | first frame (ms) | idle PSS (MiB) | idle RSS (MiB) | processes |
|---|---|---|---|---|---|
| raterm | 109 | 150 | 46 | 164 | 1 |
| gnome-terminal | 158 | 201 | 25 | 80 | 4 |
| terminator | 247 | 305 | 48 | 97 | 4 |
| alacritty | 120 | 159 | 79 | 250 | 1 |
| kitty | 91 | 260 | 136 | 328 | 3 |
| foot | 32 | 76 | 8 | 20 | 1 |

## Scrollback

| terminal | lines | filled in (s) | PSS (MiB) | latency (ms) | 4 MiB more (s) | runs |
|---|---|---|---|---|---|---|
| raterm | 10,000 | 0.1 | 54 | 10.3 | 0.13 | 2 |
| raterm | 100,000 | 0.2 | 79 | 8.5 | 0.15 | 2 |
| raterm | 1,000,000 | 1.2 | 328 | 9.8 | 0.17 | 2 |
| gnome-terminal | 10,000 | 0.1 | 26 | 10.9 | 0.16 | 2 |
| gnome-terminal | 100,000 | 0.2 | 28 | 10.7 | 0.10 | 2 |
| gnome-terminal | 1,000,000 | 1.0 | 29 | 9.8 | 0.13 | 2 |
| terminator | 10,000 | 0.1 | 48 | 10.6 | 0.13 | 2 |
| terminator | 100,000 | 0.2 | 51 | 11.8 | 0.13 | 2 |
| terminator | 1,000,000 | 1.1 | 52 | 10.1 | 0.12 | 2 |
| alacritty | 10,000 | 0.1 | 119 | 11.4 | 0.10 | 2 |
| alacritty | 100,000 | 0.4 | 476 | 13.3 | 0.09 | 2 |
| kitty | 10,000 | 0.1 | 191 | 11.5 | 0.09 | 2 |
| kitty | 100,000 | 0.2 | 662 | 9.6 | 0.10 | 2 |
| kitty | 1,000,000 | 1.2 | 5364 | 13.2 | 0.09 | 2 |
| foot | 10,000 | 0.1 | 28 | 8.8 | 0.10 | 2 |
| foot | 100,000 | 0.2 | 210 | 10.8 | 0.10 | 2 |
| foot | 1,000,000 | 1.0 | 2029 | 9.9 | 0.10 | 2 |

## Blocks

| blocks | PSS before (MiB) | PSS with blocks (MiB) | RSS (MiB) | processes | runs |
|---|---|---|---|---|---|
| 20 | 46 | 245 | 757 | 3 | 5 |
| 200 | 46 | 244 | 756 | 3 | 5 |

## Since the first measures

raterm's time to display 4 MiB, on Oct 20, 2026 and now:

| workload | Oct 20 (s) | now (s) | faster |
|---|---|---|---|
| ascii | 10.25 | 0.12 | ×89 |
| short lines | 84.73 | 0.25 | ×340 |
| 256 colors | 10.46 | 0.12 | ×89 |
| truecolor | 4.54 | 0.09 | ×49 |
| unicode | 12.41 | 0.14 | ×91 |
| cursor motion | 2.28 | 0.08 | ×28 |
