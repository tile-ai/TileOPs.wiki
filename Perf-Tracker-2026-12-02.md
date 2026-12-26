# Perf Tracker 2026-12-02

Nightly run [46685867740](https://github.com/tile-ai/TileOPs/actions/runs/46685867740), commit [`13ae83671`](https://github.com/tile-ai/TileOPs/commit/13ae8367130031e4084651a80566e11a4950dfb8), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 10 of 214 |
| Rows behind | 18 of 1980 |
| By label | P0 0, P1 0, P2 0, P3 0, P4 10 |
| Failed rows | 0 |

Since nightly run [46456831877](https://github.com/tile-ai/TileOPs/actions/runs/46456831877):

- Newly behind: `ProdFwdOp`, `SignFwdOp`, `WhereFwdOp`
- Caught up: `Conv2dFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P4 | 0.9557 | 5 of 111 | 14 |
| 2 | [ConcatFwdOp](#concatfwdop) | indexing | P4 | 0.9672 | 2 of 10 | 21 |
| 3 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9683 | 2 of 13 | 20 |
| 4 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9695 | 2 of 34 | 19 |
| 5 | [GDNFwdOp](#gdnfwdop) | linear_attention | P4 | 0.9725 | 2 of 75 | 14 |
| 6 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9727 | 1 of 45 | 14 |
| 7 | [WhereFwdOp](#wherefwdop) | elementwise | P4 | 0.9796 | 1 of 5 | 1 |
| 8 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P4 | 0.9879 | 1 of 37 | 2 |
| 9 | [SignFwdOp](#signfwdop) | elementwise | P4 | 0.9889 | 1 of 3 | 1 |
| 10 | [ProdFwdOp](#prodfwdop) | reduction | P4 | 0.9894 | 1 of 5 | 1 |

## Rows behind

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1344.900 | vllm | 1285.380 | 0.9557 |
| `ds-r1-down-4k` | 766.099 | vllm | 737.491 | 0.9627 |
| `ds-r1-down-b1024` | 223.585 | vllm | 216.769 | 0.9695 |
| `ds-r1-up-4k` | 791.683 | vllm | 778.402 | 0.9832 |
| `llama-70b-up-4k` | 1385.110 | vllm | 1363.840 | 0.9846 |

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

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.912 | cublaslt-best | 51.296 | 0.9695 |
| `ds-v4-flash-comp-1024-bfloat16-float32` | 100.608 | cublaslt-best | 99.456 | 0.9885 |

### GDNFwdOp

Benchmark `benchmarks.ops.bench_gdn`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-dec-pool-bfloat16` | 69.792 | vllm | 67.873 | 0.9725 |
| `qwen3.6-27b-dec-pool-bfloat16` | 102.593 | vllm | 100.800 | 0.9825 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.069 | fa3 | 439.748 | 0.9727 |

### WhereFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 48.672 | torch-compile | 47.681 | 0.9796 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-chunk-decodes-bfloat16` | 208.163 | fa3 | 205.635 | 0.9879 |

### SignFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `256M-bfloat16` | 255.601 | torch-compile | 252.770 | 0.9889 |

### ProdFwdOp

Benchmark `benchmarks.ops.bench_reduce`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `mlp-intermediate-float32` | 21.120 | torch-compile | 20.896 | 0.9894 |

