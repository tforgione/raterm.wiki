# Performance tables

The measures behind the charts of [Performance](Performance), where the
setup and the method are: medians over 5 runs (2 for the scrollback).

## Throughput

| workload | MiB | raterm | gnome-terminal | terminator | alacritty | kitty | foot | raterm / gnome-terminal | raterm / terminator | raterm / alacritty | raterm / kitty | raterm / foot |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ascii | 4.1 | 0.160 s (25.4 MiB/s) | 0.103 s (39.5 MiB/s) | 0.117 s (34.6 MiB/s) | 0.117 s (34.7 MiB/s) | 0.083 s (48.9 MiB/s) | 0.084 s (48.1 MiB/s) | ×1.6 | ×1.4 | ×1.4 | ×1.9 | ×1.9 |
| short lines | 3.9 | 0.301 s (13 MiB/s) | 0.280 s (13.9 MiB/s) | 0.286 s (13.6 MiB/s) | 0.217 s (17.9 MiB/s) | 0.217 s (17.9 MiB/s) | 0.214 s (18.2 MiB/s) | ×1.1 | ×1.0 | ×1.4 | ×1.4 | ×1.4 |
| 256 colors | 4.0 | 0.132 s (30.5 MiB/s) | 0.120 s (33.6 MiB/s) | 0.123 s (32.9 MiB/s) | 0.118 s (34.1 MiB/s) | 0.147 s (27.5 MiB/s) | 0.069 s (58.1 MiB/s) | ×1.1 | ×1.1 | ×1.1 | ×0.9 | ×1.9 |
| truecolor | 4.0 | 0.102 s (39.2 MiB/s) | 0.100 s (40.1 MiB/s) | 0.088 s (45.6 MiB/s) | 0.091 s (44.1 MiB/s) | 0.083 s (48.5 MiB/s) | 0.067 s (59.6 MiB/s) | ×1.0 | ×1.2 | ×1.1 | ×1.2 | ×1.5 |
| unicode | 4.1 | 0.152 s (26.7 MiB/s) | 0.144 s (28.2 MiB/s) | 0.151 s (27 MiB/s) | 0.117 s (34.8 MiB/s) | 0.116 s (34.8 MiB/s) | 0.126 s (32.2 MiB/s) | ×1.1 | ×1.0 | ×1.3 | ×1.3 | ×1.2 |
| cursor motion | 4.5 | 0.116 s (38.8 MiB/s) | 0.081 s (55.2 MiB/s) | 0.084 s (53.7 MiB/s) | 0.086 s (52.4 MiB/s) | 0.116 s (38.8 MiB/s) | 0.079 s (57.3 MiB/s) | ×1.4 | ×1.4 | ×1.3 | ×1.0 | ×1.5 |

| workload | terminal | drained (s) | displayed (s) | CPU (s) | PSS after (MiB) |
|---|---|---|---|---|---|
| ascii | raterm | 0.119 | 0.160 | 0.13 | 53 |
| ascii | gnome-terminal | 0.052 | 0.103 | 0.06 | 31 |
| ascii | terminator | 0.059 | 0.117 | 0.06 | 55 |
| ascii | alacritty | 0.067 | 0.117 | 0.07 | 116 |
| ascii | kitty | 0.043 | 0.083 | 0.06 | 189 |
| ascii | foot | 0.041 | 0.084 | 0.07 | 43 |
| short lines | raterm | 0.247 | 0.301 | 0.28 | 52 |
| short lines | gnome-terminal | 0.234 | 0.280 | 0.21 | 29 |
| short lines | terminator | 0.239 | 0.286 | 0.22 | 52 |
| short lines | alacritty | 0.183 | 0.217 | 0.17 | 116 |
| short lines | kitty | 0.193 | 0.217 | 0.33 | 188 |
| short lines | foot | 0.163 | 0.214 | 0.19 | 43 |
| 256 colors | raterm | 0.100 | 0.132 | 0.11 | 58 |
| 256 colors | gnome-terminal | 0.053 | 0.120 | 0.06 | 32 |
| 256 colors | terminator | 0.053 | 0.123 | 0.07 | 54 |
| 256 colors | alacritty | 0.069 | 0.118 | 0.08 | 116 |
| 256 colors | kitty | 0.103 | 0.147 | 0.12 | 188 |
| 256 colors | foot | 0.041 | 0.069 | 0.07 | 43 |
| truecolor | raterm | 0.063 | 0.102 | 0.08 | 58 |
| truecolor | gnome-terminal | 0.027 | 0.100 | 0.05 | 33 |
| truecolor | terminator | 0.021 | 0.088 | 0.05 | 52 |
| truecolor | alacritty | 0.058 | 0.091 | 0.06 | 116 |
| truecolor | kitty | 0.063 | 0.083 | 0.07 | 189 |
| truecolor | foot | 0.036 | 0.067 | 0.06 | 40 |
| unicode | raterm | 0.114 | 0.152 | 0.13 | 69 |
| unicode | gnome-terminal | 0.100 | 0.144 | 0.10 | 40 |
| unicode | terminator | 0.095 | 0.151 | 0.11 | 62 |
| unicode | alacritty | 0.068 | 0.117 | 0.08 | 120 |
| unicode | kitty | 0.095 | 0.116 | 0.12 | 196 |
| unicode | foot | 0.072 | 0.126 | 0.09 | 49 |
| cursor motion | raterm | 0.058 | 0.116 | 0.08 | 49 |
| cursor motion | gnome-terminal | 0.014 | 0.081 | 0.05 | 33 |
| cursor motion | terminator | 0.013 | 0.084 | 0.04 | 55 |
| cursor motion | alacritty | 0.041 | 0.086 | 0.04 | 81 |
| cursor motion | kitty | 0.082 | 0.116 | 0.09 | 136 |
| cursor motion | foot | 0.024 | 0.079 | 0.05 | 10 |

## Latency

| setup | min (ms) | median (ms) | p90 (ms) | max (ms) | samples |
|---|---|---|---|---|---|
| raterm @ 60 Hz | 1.2 | 9.1 | 16.9 | 22.1 | 300 |
| gnome-terminal @ 60 Hz | 1.2 | 10.5 | 17.6 | 23.4 | 300 |
| terminator @ 60 Hz | 1.3 | 11.2 | 17.6 | 23.2 | 300 |
| alacritty @ 60 Hz | 1.4 | 10.0 | 16.7 | 19.5 | 300 |
| kitty @ 60 Hz | 1.0 | 10.1 | 16.6 | 21.3 | 300 |
| foot @ 60 Hz | 1.3 | 9.7 | 16.9 | 21.8 | 300 |

## Startup and memory

| terminal | window mapped (ms) | first frame (ms) | idle PSS (MiB) | idle RSS (MiB) | processes |
|---|---|---|---|---|---|
| raterm | 112 | 149 | 45 | 184 | 1 |
| gnome-terminal | 161 | 200 | 28 | 92 | 4 |
| terminator | 245 | 302 | 50 | 109 | 4 |
| alacritty | 112 | 154 | 77 | 260 | 1 |
| kitty | 92 | 245 | 135 | 341 | 3 |
| foot | 31 | 78 | 10 | 26 | 1 |

## Scrollback

| terminal | lines | filled in (s) | PSS (MiB) | latency (ms) | 4 MiB more (s) | runs |
|---|---|---|---|---|---|---|
| raterm | 10,000 | 0.1 | 52 | 8.3 | 0.18 | 2 |
| raterm | 100,000 | 0.2 | 77 | 11.1 | 0.15 | 2 |
| raterm | 1,000,000 | 1.8 | 326 | 9.4 | 0.16 | 2 |
| gnome-terminal | 10,000 | 0.1 | 29 | 12.5 | 0.11 | 2 |
| gnome-terminal | 100,000 | 0.2 | 32 | 10.9 | 0.10 | 2 |
| gnome-terminal | 1,000,000 | 1.1 | 33 | 11.1 | 0.12 | 2 |
| terminator | 10,000 | 0.1 | 51 | 10.1 | 0.16 | 2 |
| terminator | 100,000 | 0.1 | 53 | 11.3 | 0.13 | 2 |
| terminator | 1,000,000 | 1.0 | 55 | 10.6 | 0.10 | 2 |
| alacritty | 10,000 | 0.1 | 116 | 11.1 | 0.10 | 2 |
| alacritty | 100,000 | 0.4 | 473 | 10.5 | 0.09 | 2 |
| kitty | 10,000 | 0.1 | 188 | 12.3 | 0.08 | 2 |
| kitty | 100,000 | 0.1 | 660 | 9.9 | 0.09 | 2 |
| kitty | 1,000,000 | 1.1 | 5363 | 10.8 | 0.10 | 2 |
| foot | 10,000 | 0.1 | 30 | 7.5 | 0.10 | 2 |
| foot | 100,000 | 0.2 | 212 | 7.9 | 0.09 | 2 |
| foot | 1,000,000 | 1.1 | 2032 | 7.7 | 0.10 | 2 |

## Blocks

| blocks | PSS before (MiB) | PSS with blocks (MiB) | RSS (MiB) | processes | runs |
|---|---|---|---|---|---|
| 20 | 44 | 243 | 804 | 3 | 5 |
| 200 | 44 | 244 | 804 | 3 | 5 |

## Since the first measures

raterm's time to display 4 MiB, on Oct 20, 2026 and now:

| workload | Oct 20 (s) | now (s) | faster |
|---|---|---|---|
| ascii | 10.25 | 0.16 | ×64 |
| short lines | 84.73 | 0.30 | ×282 |
| 256 colors | 10.46 | 0.13 | ×79 |
| truecolor | 4.54 | 0.10 | ×44 |
| unicode | 12.41 | 0.15 | ×82 |
| cursor motion | 2.28 | 0.12 | ×20 |
