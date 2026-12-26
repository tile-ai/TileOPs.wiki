# Perf Tracker 2026-12-05

Nightly run [47371087931](https://github.com/tile-ai/TileOPs/actions/runs/47371087931), commit [`617aa99c5`](https://github.com/tile-ai/TileOPs/commit/617aa99c594268fb93bc6f14028f93a7cab62c8a), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 8 of 214 |
| Rows behind | 17 of 1985 |
| By label | P0 0, P1 1, P2 0, P3 0, P4 7 |
| Failed rows | 0 |

Since nightly run [47248615405](https://github.com/tile-ai/TileOPs/actions/runs/47248615405):

- Newly behind: `GQAVarlenFwdOp`, `WhereFwdOp`
- Caught up: none
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P1 | 0.6939 | 3 of 38 | 22 |
| 2 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P4 | 0.9547 | 5 of 111 | 17 |
| 3 | [GDNFwdOp](#gdnfwdop) | linear_attention | P4 | 0.9654 | 2 of 75 | 17 |
| 4 | [ConcatFwdOp](#concatfwdop) | indexing | P4 | 0.9672 | 2 of 10 | 24 |
| 5 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9683 | 2 of 13 | 23 |
| 6 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9721 | 1 of 45 | 17 |
| 7 | [WhereFwdOp](#wherefwdop) | elementwise | P4 | 0.9867 | 1 of 5 | 1 |
| 8 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P4 | 0.9883 | 1 of 37 | 1 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `glm-5.3-flash-router-2k-bfloat16-float32` | 18.816 | cublaslt-best | 13.057 | 0.6939 |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.705 | cublaslt-best | 51.392 | 0.9751 |
| `ds-v4-flash-comp-1024-bfloat16-float32` | 100.689 | cublaslt-best | 99.457 | 0.9878 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1349.990 | vllm | 1288.840 | 0.9547 |
| `ds-r1-down-4k` | 768.195 | vllm | 738.339 | 0.9611 |
| `ds-r1-down-b1024` | 224.577 | vllm | 216.625 | 0.9646 |
| `llama-70b-up-4k` | 1383.380 | vllm | 1349.830 | 0.9757 |
| `ds-r1-up-4k` | 790.515 | vllm | 779.907 | 0.9866 |

### GDNFwdOp

Benchmark `benchmarks.ops.bench_gdn`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-dec-pool-bfloat16` | 69.873 | vllm | 67.456 | 0.9654 |
| `qwen3.6-27b-dec-pool-bfloat16` | 102.784 | vllm | 100.560 | 0.9784 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen36-mtp-draft-bfloat16.bfloat16` | 1.952 | torch-compile | 1.888 | 0.9672 |
| `uneven-rows-bfloat16.bfloat16.bfloat16.bfloat16` | 8.928 | torch-compile | 8.832 | 0.9892 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.296 | flash-attn | 30.880 | 0.9867 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.173 | fa3 | 439.549 | 0.9721 |

### WhereFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 48.289 | torch-compile | 47.648 | 0.9867 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-chunk-decodes-bfloat16` | 207.905 | fa3 | 205.474 | 0.9883 |

