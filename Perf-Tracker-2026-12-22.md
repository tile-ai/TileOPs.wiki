# Perf Tracker 2026-12-22

Nightly run [50840552099](https://github.com/tile-ai/TileOPs/actions/runs/50840552099), commit [`f4f61560c`](https://github.com/tile-ai/TileOPs/commit/f4f61560ce89d90ebab5857dcc3cd96a71914b29), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:408a17617c406585f4ee01f4a05b3bb68d5171a686aabe02dbd8fbb6b7e49c31`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 3 of 211 |
| Rows behind | 3 of 2015 |
| By label | P0 0, P1 0, P2 0, P3 0, P4 3 |
| Failed rows | 0 |

Since nightly run [50647307130](https://github.com/tile-ai/TileOPs/actions/runs/50647307130):

- Newly behind: `WhereFwdOp`
- Caught up: `RoPECosSinFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9706 | 1 of 43 | 30 |
| 2 | [WhereFwdOp](#wherefwdop) | elementwise | P4 | 0.9783 | 1 of 5 | 1 |
| 3 | [SignFwdOp](#signfwdop) | elementwise | P4 | 0.9896 | 1 of 3 | 2 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.720 | cublaslt-best | 51.168 | 0.9706 |

### WhereFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 48.673 | torch-compile | 47.616 | 0.9783 |

### SignFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `256M-bfloat16` | 255.665 | torch-compile | 253.009 | 0.9896 |

