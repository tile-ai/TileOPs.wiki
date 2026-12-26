# Perf Tracker 2026-12-25

Nightly run [51620203072](https://github.com/tile-ai/TileOPs/actions/runs/51620203072), commit [`3ef4fca2e`](https://github.com/tile-ai/TileOPs/commit/3ef4fca2eb1d1f36808d7a900a2a903cf1c65c82), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:408a17617c406585f4ee01f4a05b3bb68d5171a686aabe02dbd8fbb6b7e49c31`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 2 of 213 |
| Rows behind | 3 of 2034 |
| By label | P0 0, P1 1, P2 0, P3 1, P4 0 |
| Failed rows | 0 |

Since nightly run [51375852849](https://github.com/tile-ai/TileOPs/actions/runs/51375852849):

- Newly behind: `GQADenseWithLSEFwdOp`
- Caught up: none
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GQADenseWithLSEFwdOp](#gqadensewithlsefwdop) | attention | P1 | 0.7598 | 1 of 5 | 1 |
| 2 | [GEMMFwdOp](#gemmfwdop) | gemm | P3 | 0.9302 | 2 of 44 | 30 |

## Rows behind

### GQADenseWithLSEFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-3.2-1b-long-bfloat16` | 134.401 | fa3 | 102.113 | 0.7598 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-router-4k-bfloat16-float32` | 18.112 | cublaslt-best | 16.848 | 0.9302 |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.737 | cublaslt-best | 51.169 | 0.9703 |

