# Perf Tracker 2026-12-03

Nightly run [46921522843](https://github.com/tile-ai/TileOPs/actions/runs/46921522843), commit [`6241cab84`](https://github.com/tile-ai/TileOPs/commit/6241cab84965d39c0ea48e199310d4a4a46abb0d), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 8 of 214 |
| Rows behind | 17 of 1984 |
| By label | P0 0, P1 1, P2 0, P3 0, P4 7 |
| Failed rows | 0 |

Since nightly run [46685867740](https://github.com/tile-ai/TileOPs/actions/runs/46685867740):

- Newly behind: `IsfiniteFwdOp`
- Caught up: `ProdFwdOp`, `SignFwdOp`, `WhereFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P1 | 0.6934 | 3 of 38 | 20 |
| 2 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P4 | 0.9558 | 5 of 111 | 15 |
| 3 | [GDNFwdOp](#gdnfwdop) | linear_attention | P4 | 0.9643 | 2 of 75 | 15 |
| 4 | [ConcatFwdOp](#concatfwdop) | indexing | P4 | 0.9672 | 2 of 10 | 22 |
| 5 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9683 | 2 of 13 | 21 |
| 6 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9720 | 1 of 45 | 15 |
| 7 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P4 | 0.9882 | 1 of 37 | 3 |
| 8 | [IsfiniteFwdOp](#isfinitefwdop) | elementwise | P4 | 0.9897 | 1 of 3 | 1 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `glm-5.3-flash-router-2k-bfloat16-float32` | 18.784 | cublaslt-best | 13.025 | 0.6934 |
| `ds-v4-flash-comp-512-bfloat16-float32` | 53.025 | cublaslt-best | 51.345 | 0.9683 |
| `ds-v4-flash-comp-1024-bfloat16-float32` | 100.976 | cublaslt-best | 99.648 | 0.9869 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-r1-down-4k` | 771.099 | vllm | 737.035 | 0.9558 |
| `llama-70b-down-4k` | 1348.970 | vllm | 1291.610 | 0.9575 |
| `ds-r1-down-b1024` | 225.087 | vllm | 217.151 | 0.9647 |
| `llama-70b-up-4k` | 1389.800 | vllm | 1357.610 | 0.9768 |
| `ds-r1-up-4k` | 789.244 | vllm | 776.956 | 0.9844 |

### GDNFwdOp

Benchmark `benchmarks.ops.bench_gdn`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-dec-pool-bfloat16` | 70.000 | vllm | 67.504 | 0.9643 |
| `qwen3.6-27b-dec-pool-bfloat16` | 102.721 | vllm | 100.609 | 0.9794 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen36-mtp-draft-bfloat16.bfloat16` | 1.952 | torch-compile | 1.888 | 0.9672 |
| `uneven-rows-bfloat16.bfloat16.bfloat16.bfloat16` | 8.896 | torch-compile | 8.768 | 0.9856 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.296 | flash-attn | 30.849 | 0.9857 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.001 | fa3 | 439.361 | 0.9720 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-chunk-decodes-bfloat16` | 208.032 | fa3 | 205.569 | 0.9882 |

### IsfiniteFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-bfloat16` | 12.255 | torch-compile | 12.129 | 0.9897 |

