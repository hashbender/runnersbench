# Runner benchmark report

Benchmark version 5. 6 samples from 1 workflow run(s). Benchmark values are medians across samples, with the lowest to highest sample in brackets; the best median in each column is bold.

## Runners

| Provider | Label | CPU | vCPUs | Memory (GiB) | Disk (GB) | Virtualization | Location | Network | Samples |
|---|---|---|---|---|---|---|---|---|---|
| luxor | `luxor-macos-26-small` | Apple M4 Pro (Virtual)<br>Apple M5 Pro (Virtual) | 4 | 8.0 | 449 | apple | Seattle, US | AS19538 Luxor | 3 |
| luxor | `luxor-ubuntu-medium-4c-8g` | AMD Ryzen 9 9950X 16-Core Processor | 4 | 7.8 | 156 | kvm | Seattle, US | AS19538 Luxor | 3 |

## Benchmarks

| Provider | Label | Queue (s) | Package install (s) | CPU 1 thread (events/s) | CPU all threads (events/s) | Memory (MiB/s) | Seq read (MB/s) | Seq write (MB/s) | 4k rand read (IOPS) | 4k rand write (IOPS) | fsync writes (/s) | Download (MB/s) | Cache save 1 GB (s) | Cache restore 1 GB (s) | Docker build, no cache (s) | Docker build, cached (s) | Redis build (s) | $ per Redis build |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| luxor | `luxor-macos-26-small` | 27.0 | 5.0 (4.9 to 5.4) | – | – | 30,828 (30,784 to 31,863) | 13,680 (13,640 to 13,697) | 11,827 (11,819 to 12,046) | 97,704 (97,128 to 148,204) | 60,203 (59,287 to 90,514) | – | 179 (97.6 to 472) | 3.8 (3.7 to 3.8) | 3.3 (2.6 to 4.1) | – | – | **19.7 (17.8 to 20.2)** | $0.0267 ($0.0240 to $0.0280) |
| luxor | `luxor-ubuntu-medium-4c-8g` | **7.0 (6.0 to 7.0)** | **2.3 (2.3 to 2.4)** | 6,863 (6,840 to 6,906) | 26,751 (26,609 to 27,103) | **42,530 (42,416 to 42,536)** | **33,564 (32,934 to 36,738)** | **16,937 (16,791 to 18,001)** | **620,926 (596,111 to 666,646)** | **540,555 (517,110 to 551,586)** | 29,945 (14,594 to 38,498) | **450 (447 to 545)** | **3.3 (3.3 to 3.3)** | **1.7 (1.7 to 1.8)** | 10.9 (10.7 to 10.9) | 4.8 (4.8 to 5.0) | 23.6 (23.4 to 23.7) | **$0.0032** |
