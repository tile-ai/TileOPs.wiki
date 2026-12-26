# Perf Tracker 2026-12-08

Nightly run [47861001510](https://github.com/tile-ai/TileOPs/actions/runs/47861001510), commit [`6b0dc46e3`](https://github.com/tile-ai/TileOPs/commit/6b0dc46e3e1c0636630e2d4c755b1edcccd84c8e), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 6 of 214 |
| Rows behind | 11 of 1985 |
| By label | P0 0, P1 0, P2 0, P3 0, P4 6 |
| Failed rows | 0 |

Since nightly run [47759668883](https://github.com/tile-ai/TileOPs/actions/runs/47759668883):

- Newly behind: `AminFwdOp`, `GEMMFP8FwdOp`
- Caught up: `ConcatFwdOp`, `GQAVarlenFwdOp`, `SignFwdOp`, `WhereFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P4 | 0.9567 | 5 of 111 | 21 |
| 2 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9683 | 2 of 13 | 27 |
| 3 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9722 | 1 of 45 | 21 |
| 4 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9745 | 1 of 38 | 26 |
| 5 | [GEMMFP8FwdOp](#gemmfp8fwdop) | gemm | P4 | 0.9856 | 1 of 57 | 1 |
| 6 | [AminFwdOp](#aminfwdop) | reduction | P4 | 0.9894 | 1 of 4 | 1 |

## Rows behind

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1347.610 | vllm | 1289.270 | 0.9567 |
| `ds-r1-down-4k` | 768.334 | vllm | 740.668 | 0.9640 |
| `ds-r1-down-b1024` | 223.924 | vllm | 216.787 | 0.9681 |
| `llama-70b-up-4k` | 1391.960 | vllm | 1351.650 | 0.9710 |
| `ds-r1-up-4k` | 790.446 | vllm | 781.486 | 0.9887 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.296 | flash-attn | 30.912 | 0.9877 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.000 | fa3 | 439.425 | 0.9722 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.704 | cublaslt-best | 51.361 | 0.9745 |

### GEMMFP8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-qkv-b16-float8_e4m3fn-bfloat16` | 23.360 | torch-scaled-mm | 23.024 | 0.9856 |

### AminFwdOp

Benchmark `benchmarks.ops.bench_reduce`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `mlp-intermediate-float32` | 21.184 | torch-compile | 20.960 | 0.9894 |

