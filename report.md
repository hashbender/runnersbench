# Runner benchmark report

Benchmark version 5. 6 samples from 1 workflow run(s). Benchmark values are medians across samples, with the lowest to highest sample in brackets; the best median in each column is bold.

## Runners

| Provider | Label | CPU | vCPUs | Memory (GiB) | Disk (GB) | Virtualization | Location | Network | Samples |
|---|---|---|---|---|---|---|---|---|---|
| luxor | `luxor-macos-26-small` | Apple M4 Pro (Virtual) | 4 | 8.0 | 449 | apple | Seattle, US | AS19538 Luxor | 3 |
| luxor | `luxor-ubuntu-medium-4c-8g` | AMD Ryzen 9 9950X 16-Core Processor | 4 | 7.8 | 156 | kvm | Seattle, US | AS19538 Luxor | 3 |

## Benchmarks

| Provider | Label | Queue (s) | Package install (s) | CPU 1 thread (events/s) | CPU all threads (events/s) | Memory (MiB/s) | Seq read (MB/s) | Seq write (MB/s) | 4k rand read (IOPS) | 4k rand write (IOPS) | fsync writes (/s) | Download (MB/s) | Cache save 1 GB (s) | Cache restore 1 GB (s) | Docker build, no cache (s) | Docker build, cached (s) | Redis build (s) | $ per Redis build |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| luxor | `luxor-macos-26-small` | 26.0 (25.0 to 26.0) | 4.7 (4.7 to 4.8) | – | – | 30,579 (30,577 to 32,079) | 13,499 (13,489 to 16,742) | 11,848 (11,753 to 14,595) | 98,845 (97,419 to 131,602) | 59,560 (59,035 to 76,318) | – | **322 (107 to 683)** | 3.4 (3.0 to 3.4) | 4.4 (4.3 to 4.5) | – | – | **19.7 (18.8 to 20.1)** | $0.0267 ($0.0253 to $0.0280) |
| luxor | `luxor-ubuntu-medium-4c-8g` | **6.0 (5.0 to 6.0)** | **2.6 (2.6 to 2.6)** | 6,891 (6,879 to 6,922) | 26,884 (26,767 to 26,976) | **42,571 (42,109 to 42,747)** | **36,440 (34,444 to 37,505)** | **17,616 (17,398 to 17,900)** | **891,109 (879,998 to 908,324)** | **715,033 (693,979 to 727,643)** | 173,989 (158,907 to 178,654) | 301 (136 to 636) | **2.1 (2.0 to 2.2)** | **3.2 (2.2 to 3.4)** | 8.6 (8.4 to 8.7) | 3.8 (3.7 to 3.8) | 23.0 (22.9 to 23.3) | **$0.0031 ($0.0031 to $0.0032)** |
