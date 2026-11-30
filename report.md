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
| luxor | `luxor-macos-26-small` | 26.0 (25.0 to 26.0) | 5.2 (4.9 to 5.4) | – | – | 30,963 (30,933 to 33,160) | 13,618 (13,613 to 17,030) | 11,823 (11,641 to 14,896) | 96,974 (96,484 to 132,446) | 59,463 (59,450 to 76,721) | – | 274 (96.7 to 379) | 4.0 (3.1 to 4.0) | 3.4 (3.0 to 4.0) | – | – | **19.6 (18.4 to 20.2)** | $0.0267 ($0.0253 to $0.0280) |
| luxor | `luxor-ubuntu-medium-4c-8g` | **7.0 (6.0 to 7.0)** | **2.5 (2.3 to 2.7)** | 6,901 (6,793 to 6,935) | 26,693 (26,371 to 26,977) | **42,173 (41,884 to 42,948)** | **33,639 (32,075 to 41,536)** | **16,644 (16,391 to 18,782)** | **653,260 (645,270 to 655,938)** | **594,208 (556,750 to 627,354)** | 34,411 (24,532 to 40,834) | **605 (598 to 616)** | **3.2 (3.2 to 3.3)** | **1.7 (1.7 to 1.8)** | 11.0 (10.8 to 11.2) | 5.1 (5.0 to 5.2) | 23.7 (23.4 to 23.8) | **$0.0032** |
