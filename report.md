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
| luxor | `luxor-macos-26-small` | 26.0 | 4.8 (4.7 to 4.8) | – | – | 26,470 (26,452 to 30,516) | 12,195 (12,099 to 15,194) | 11,130 (10,225 to 14,434) | 96,049 (95,576 to 102,894) | 58,514 (57,495 to 60,970) | – | **165 (148 to 178)** | 3.4 (3.2 to 3.5) | 4.4 (4.0 to 5.0) | – | – | **19.8 (19.8 to 21.3)** | $0.0267 ($0.0267 to $0.0293) |
| luxor | `luxor-ubuntu-medium-4c-8g` | **7.0** | **2.6 (2.6 to 2.6)** | 6,880 (6,854 to 6,913) | 26,704 (26,674 to 27,028) | **42,452 (42,217 to 42,647)** | **36,979 (35,264 to 37,690)** | **18,130 (16,892 to 18,415)** | **882,590 (879,155 to 888,592)** | **682,577 (675,083 to 683,915)** | 172,085 (168,990 to 172,692) | 158 (109 to 330) | **2.5 (2.5 to 2.6)** | **2.6 (2.0 to 2.9)** | 9.8 (9.4 to 10.0) | 3.8 (3.7 to 3.9) | 23.2 (23.0 to 23.3) | **$0.0032** |
