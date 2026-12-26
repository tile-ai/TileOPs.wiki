# Perf Tracker 2026-12-26

Nightly run [51811083499](https://github.com/tile-ai/TileOPs/actions/runs/51811083499), commit [`6561ceee9`](https://github.com/tile-ai/TileOPs/commit/6561ceee930ffe5082379110a54ca9a1a58914b7), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:408a17617c406585f4ee01f4a05b3bb68d5171a686aabe02dbd8fbb6b7e49c31`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 3 of 213 |
| Rows behind | 4 of 2038 |
| By label | P0 0, P1 0, P2 0, P3 1, P4 2 |
| Failed rows | 0 |

Since nightly run [51620203072](https://github.com/tile-ai/TileOPs/actions/runs/51620203072):

- Newly behind: `SignFwdOp`, `WhereFwdOp`
- Caught up: `GQADenseWithLSEFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P3 | 0.9328 | 2 of 44 | 30 |
| 2 | [WhereFwdOp](#wherefwdop) | elementwise | P4 | 0.9861 | 1 of 5 | 1 |
| 3 | [SignFwdOp](#signfwdop) | elementwise | P4 | 0.9892 | 1 of 3 | 1 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-router-4k-bfloat16-float32` | 18.080 | cublaslt-best | 16.864 | 0.9328 |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.673 | cublaslt-best | 51.489 | 0.9775 |

### WhereFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 48.288 | torch-compile | 47.617 | 0.9861 |

### SignFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `256M-bfloat16` | 255.510 | torch-compile | 252.758 | 0.9892 |

