# Perf Tracker 2026-12-04

Nightly run [47248615405](https://github.com/tile-ai/TileOPs/actions/runs/47248615405), commit [`6e7ff2d10`](https://github.com/tile-ai/TileOPs/commit/6e7ff2d10b319f60d8ff9b6075a93c67eb70b80c), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 6 of 214 |
| Rows behind | 16 of 1985 |
| By label | P0 0, P1 1, P2 0, P3 0, P4 5 |
| Failed rows | 0 |

Since nightly run [46921522843](https://github.com/tile-ai/TileOPs/actions/runs/46921522843):

- Newly behind: none
- Caught up: `GQAVarlenFwdOp`, `IsfiniteFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P1 | 0.6951 | 3 of 38 | 21 |
| 2 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P4 | 0.9528 | 5 of 111 | 16 |
| 3 | [GDNFwdOp](#gdnfwdop) | linear_attention | P4 | 0.9655 | 2 of 75 | 16 |
| 4 | [ConcatFwdOp](#concatfwdop) | indexing | P4 | 0.9667 | 3 of 10 | 23 |
| 5 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9683 | 2 of 13 | 22 |
| 6 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9720 | 1 of 45 | 16 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `glm-5.3-flash-router-2k-bfloat16-float32` | 18.784 | cublaslt-best | 13.056 | 0.6951 |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.864 | cublaslt-best | 51.136 | 0.9673 |
| `ds-v4-flash-comp-1024-bfloat16-float32` | 100.560 | cublaslt-best | 99.360 | 0.9881 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1346.270 | vllm | 1282.790 | 0.9528 |
| `ds-r1-down-b1024` | 224.464 | vllm | 216.961 | 0.9666 |
| `ds-r1-down-4k` | 766.305 | vllm | 740.929 | 0.9669 |
| `llama-70b-up-4k` | 1382.190 | vllm | 1360.610 | 0.9844 |
| `ds-r1-up-4k` | 787.265 | vllm | 777.953 | 0.9882 |

### GDNFwdOp

Benchmark `benchmarks.ops.bench_gdn`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-dec-pool-bfloat16` | 69.919 | vllm | 67.503 | 0.9655 |
| `qwen3.6-27b-dec-pool-bfloat16` | 102.815 | vllm | 100.655 | 0.9790 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen36-mtp-draft-bfloat16.bfloat16` | 1.952 | torch-compile | 1.887 | 0.9667 |
| `qwen36-mtp-decode-4-bfloat16.bfloat16` | 1.504 | torch-compile | 1.472 | 0.9784 |
| `uneven-rows-bfloat16.bfloat16.bfloat16.bfloat16` | 8.928 | torch-compile | 8.831 | 0.9891 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.233 | flash-attn | 30.912 | 0.9897 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 451.843 | fa3 | 439.171 | 0.9720 |

