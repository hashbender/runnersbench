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
| luxor | `luxor-macos-26-small` | 24.0 (17.0 to 26.0) | **4.9 (4.5 to 7.5)** | – | – | 29,628 (28,939 to 33,358) | 13,709 (13,448 to 16,890) | **12,462 (11,912 to 14,714)** | 103,507 (98,849 to 131,905) | 62,000 (59,588 to 77,406) | – | 320 (282 to 372) | **3.1 (2.5 to 3.3)** | 3.3 (2.4 to 3.7) | – | – | **19.6 (18.5 to 20.7)** | $0.0267 ($0.0253 to $0.0280) |
| luxor | `luxor-ubuntu-medium-4c-8g` | **6.0 (5.0 to 6.0)** | 5.5 (5.5 to 5.5) | 6,879 (6,859 to 6,885) | 26,763 (26,734 to 26,782) | **42,448 (42,282 to 42,569)** | **38,450 (37,593 to 39,656)** | 3,760 (3,741 to 3,769) | **672,826 (645,092 to 683,229)** | **652,838 (642,146 to 658,309)** | 37,393 (22,375 to 37,866) | **450 (387 to 598)** | 3.2 (3.2 to 3.5) | **1.6 (1.5 to 1.9)** | 10.9 (10.8 to 11.0) | 5.1 (5.0 to 5.1) | 23.7 (23.6 to 23.8) | **$0.0032** |
