# Perf Tracker 2026-12-10

Nightly run [48343486719](https://github.com/tile-ai/TileOPs/actions/runs/48343486719), commit [`34d165d82`](https://github.com/tile-ai/TileOPs/commit/34d165d82822d370f329b82c41bd3d33e7bf10cb), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 5 of 215 |
| Rows behind | 5 of 1997 |
| By label | P0 1, P1 0, P2 0, P3 0, P4 4 |
| Failed rows | 0 |

Since nightly run [48100502320](https://github.com/tile-ai/TileOPs/actions/runs/48100502320):

- Newly behind: `ArgmaxFwdOp`
- Caught up: `BitwiseXorFwdOp`, `GEMMFP8FwdOp`, `SignFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [ArgmaxFwdOp](#argmaxfwdop) | reduction | P0 | 0.3422 | 1 of 5 | 1 |
| 2 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9706 | 1 of 38 | 28 |
| 3 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9716 | 1 of 45 | 23 |
| 4 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P4 | 0.9787 | 1 of 111 | 23 |
| 5 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9867 | 1 of 13 | 29 |

## Rows behind

### ArgmaxFwdOp

Benchmark `benchmarks.ops.bench_argreduce`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-2-lm-head-bfloat16` | 9.633 | flaggems | 3.296 | 0.3422 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.866 | cublaslt-best | 51.313 | 0.9706 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.402 | fa3 | 439.536 | 0.9716 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1312.040 | vllm | 1284.150 | 0.9787 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.328 | flash-attn | 30.912 | 0.9867 |

