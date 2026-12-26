# Perf Tracker 2026-12-21

Nightly run [50647307130](https://github.com/tile-ai/TileOPs/actions/runs/50647307130), commit [`92e532a89`](https://github.com/tile-ai/TileOPs/commit/92e532a891e5df870cb5b29765bf578951c72b88), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:408a17617c406585f4ee01f4a05b3bb68d5171a686aabe02dbd8fbb6b7e49c31`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 3 of 211 |
| Rows behind | 3 of 2015 |
| By label | P0 0, P1 0, P2 0, P3 0, P4 3 |
| Failed rows | 0 |

Since nightly run [50508232441](https://github.com/tile-ai/TileOPs/actions/runs/50508232441):

- Newly behind: `SignFwdOp`
- Caught up: `BitwiseXorFwdOp`, `IndexedExpertGateUpFP8FwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9745 | 1 of 43 | 30 |
| 2 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9867 | 1 of 13 | 30 |
| 3 | [SignFwdOp](#signfwdop) | elementwise | P4 | 0.9895 | 1 of 3 | 1 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.673 | cublaslt-best | 51.329 | 0.9745 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.328 | flash-attn | 30.912 | 0.9867 |

### SignFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `256M-bfloat16` | 255.505 | torch-compile | 252.817 | 0.9895 |

