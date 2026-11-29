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
| luxor | `luxor-macos-26-small` | 28.0 (26.0 to 28.0) | 5.7 (5.3 to 5.8) | – | – | 29,807 (29,804 to 33,683) | 13,531 (12,628 to 16,871) | **11,860 (11,275 to 14,706)** | 97,777 (96,847 to 133,107) | 59,214 (58,718 to 77,142) | – | 313 (149 to 361) | **3.3 (2.5 to 3.4)** | 2.6 (2.5 to 3.1) | – | – | **19.7 (18.3 to 20.2)** | $0.0267 ($0.0253 to $0.0280) |
| luxor | `luxor-ubuntu-medium-4c-8g` | **7.0 (6.0 to 7.0)** | **5.6 (5.6 to 5.6)** | 6,818 (6,807 to 6,935) | 26,607 (26,534 to 26,918) | **42,146 (41,862 to 42,428)** | **37,369 (30,938 to 38,787)** | 3,689 (3,684 to 3,739) | **672,895 (660,168 to 682,483)** | **651,497 (561,389 to 670,708)** | 32,825 (27,147 to 37,111) | **739 (619 to 837)** | 3.4 (2.9 to 3.5) | **1.7 (1.6 to 2.1)** | 11.0 (10.9 to 11.1) | 4.9 (4.8 to 5.0) | 23.8 (23.7 to 23.8) | **$0.0032** |
