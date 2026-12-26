# Perf Tracker 2026-12-11

Nightly run [48587200186](https://github.com/tile-ai/TileOPs/actions/runs/48587200186), commit [`09459d1c9`](https://github.com/tile-ai/TileOPs/commit/09459d1c970188ba2051dc5c378fa9a6b212b367), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 7 of 216 |
| Rows behind | 9 of 2004 |
| By label | P0 1, P1 1, P2 0, P3 0, P4 5 |
| Failed rows | 0 |

Since nightly run [48343486719](https://github.com/tile-ai/TileOPs/actions/runs/48343486719):

- Newly behind: `GQAVarlenFwdOp`, `WhereFwdOp`
- Caught up: none
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [ArgmaxFwdOp](#argmaxfwdop) | reduction | P0 | 0.3355 | 1 of 5 | 2 |
| 2 | [GEMMFwdOp](#gemmfwdop) | gemm | P1 | 0.7155 | 3 of 41 | 29 |
| 3 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9720 | 1 of 45 | 24 |
| 4 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P4 | 0.9797 | 1 of 111 | 24 |
| 5 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9857 | 1 of 13 | 30 |
| 6 | [WhereFwdOp](#wherefwdop) | elementwise | P4 | 0.9897 | 1 of 5 | 1 |
| 7 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P4 | 0.9898 | 1 of 37 | 1 |

## Rows behind

### ArgmaxFwdOp

Benchmark `benchmarks.ops.bench_argreduce`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-2-lm-head-bfloat16` | 9.825 | flaggems | 3.296 | 0.3355 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-12k-bfloat16-float32` | 107.377 | cublaslt-best | 76.833 | 0.7155 |
| `ds-v4-flash-comp-1024-6k-bfloat16-float32` | 97.472 | cublaslt-best | 76.033 | 0.7800 |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.785 | cublaslt-best | 51.456 | 0.9748 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.131 | fa3 | 439.459 | 0.9720 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1314.090 | vllm | 1287.400 | 0.9797 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.360 | flash-attn | 30.911 | 0.9857 |

### WhereFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 48.352 | torch-compile | 47.856 | 0.9897 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-chunk-decodes-bfloat16` | 207.745 | fa3 | 205.633 | 0.9898 |

