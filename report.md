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
| luxor | `luxor-macos-26-small` | 26.0 (25.0 to 27.0) | 4.9 (4.2 to 5.1) | – | – | 31,211 (31,202 to 33,695) | 13,696 (13,655 to 16,963) | 11,848 (11,708 to 14,521) | 98,332 (96,516 to 134,633) | 59,141 (58,889 to 77,062) | – | 415 (361 to 542) | 3.9 (3.1 to 3.9) | 4.6 (3.3 to 6.3) | – | – | **20.0 (18.4 to 20.1)** | $0.0280 ($0.0253 to $0.0280) |
| luxor | `luxor-ubuntu-medium-4c-8g` | **6.0 (5.0 to 6.0)** | **2.5 (2.5 to 2.7)** | 6,926 (6,845 to 6,929) | 27,083 (26,831 to 27,238) | **42,644 (42,308 to 42,856)** | **35,304 (35,233 to 35,676)** | **18,674 (18,616 to 18,856)** | **878,120 (864,411 to 881,732)** | **723,067 (718,408 to 730,578)** | 165,542 (157,464 to 168,334) | **546 (230 to 656)** | **2.3 (1.9 to 2.3)** | **2.9 (2.7 to 3.1)** | 9.9 (9.9 to 9.9) | 3.7 (3.6 to 3.7) | 23.1 (22.7 to 23.2) | **$0.0032 ($0.0031 to $0.0032)** |
