# Perf Tracker 2026-12-18

Nightly run [50095409126](https://github.com/tile-ai/TileOPs/actions/runs/50095409126), commit [`1d3ce31f0`](https://github.com/tile-ai/TileOPs/commit/1d3ce31f08af520788350a8fc8b130d227403592), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:408a17617c406585f4ee01f4a05b3bb68d5171a686aabe02dbd8fbb6b7e49c31`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 4 of 210 |
| Rows behind | 4 of 2003 |
| By label | P0 0, P1 0, P2 0, P3 0, P4 4 |
| Failed rows | 0 |

Since nightly run [49840094874](https://github.com/tile-ai/TileOPs/actions/runs/49840094874):

- Newly behind: `WhereFwdOp`
- Caught up: none
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9691 | 1 of 41 | 30 |
| 2 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9867 | 1 of 13 | 30 |
| 3 | [WhereFwdOp](#wherefwdop) | elementwise | P4 | 0.9868 | 1 of 5 | 1 |
| 4 | [GEMMFP8FwdOp](#gemmfp8fwdop) | gemm | P4 | 0.9877 | 1 of 57 | 4 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.833 | cublaslt-best | 51.201 | 0.9691 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.329 | flash-attn | 30.912 | 0.9867 |

### WhereFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 48.448 | torch | 47.808 | 0.9868 |

### GEMMFP8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-qkv-b16-float8_e4m3fn-bfloat16` | 23.328 | torch-scaled-mm | 23.040 | 0.9877 |

