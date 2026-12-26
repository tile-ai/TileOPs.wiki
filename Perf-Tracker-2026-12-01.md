# Perf Tracker 2026-12-01

Nightly run [46456831877](https://github.com/tile-ai/TileOPs/actions/runs/46456831877), commit [`7772234b8`](https://github.com/tile-ai/TileOPs/commit/7772234b83be2d85a7e554402e082396404a526a), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 8 of 214 |
| Rows behind | 23 of 1978 |
| By label | P0 0, P1 0, P2 1, P3 0, P4 7 |
| Failed rows | 0 |

Since nightly run [46329566720](https://github.com/tile-ai/TileOPs/actions/runs/46329566720):

- Newly behind: `GQAVarlenFwdOp`
- Caught up: `BitwiseXorFwdOp`, `GEMMFP8FwdOp`, `MoEGroupedGEMMMXFP4FwdOp`, `WhereFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P2 | 0.8803 | 12 of 111 | 13 |
| 2 | [GDNFwdOp](#gdnfwdop) | linear_attention | P4 | 0.9648 | 2 of 75 | 13 |
| 3 | [ConcatFwdOp](#concatfwdop) | indexing | P4 | 0.9672 | 2 of 10 | 20 |
| 4 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9683 | 2 of 13 | 19 |
| 5 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9697 | 2 of 33 | 18 |
| 6 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9720 | 1 of 45 | 13 |
| 7 | [Conv2dFwdOp](#conv2dfwdop) | convolution | P4 | 0.9770 | 1 of 27 | 2 |
| 8 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P4 | 0.9880 | 1 of 37 | 1 |

## Rows behind

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1454.570 | vllm | 1280.410 | 0.8803 |
| `ds-r1-down-4k` | 832.661 | vllm | 735.316 | 0.8831 |
| `ds-r1-down-b1024` | 240.978 | vllm | 216.193 | 0.8971 |
| `llama-70b-up-4k` | 1505.630 | vllm | 1355.800 | 0.9005 |
| `ds-r1-up-4k` | 860.613 | vllm | 779.428 | 0.9057 |
| `ds-r1-down-b512` | 117.329 | vllm | 109.601 | 0.9341 |
| `ds-r1-down-b385` | 115.200 | vllm | 108.641 | 0.9431 |
| `llama-8b-up-b128` | 24.351 | vllm | 23.136 | 0.9501 |
| `ds-r1-down-tp8-4k` | 125.856 | vllm | 119.777 | 0.9517 |
| `llama-70b-down-tp8-b256` | 21.696 | vllm | 20.703 | 0.9543 |
| `ds-r1-down-tp8-b256` | 15.552 | vllm | 15.105 | 0.9713 |
| `ds-r1-down-tp8-b193` | 15.488 | vllm | 15.104 | 0.9752 |

### GDNFwdOp

Benchmark `benchmarks.ops.bench_gdn`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-dec-pool-bfloat16` | 69.904 | vllm | 67.441 | 0.9648 |
| `qwen3.6-27b-dec-pool-bfloat16` | 102.785 | vllm | 100.577 | 0.9785 |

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
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.833 | cublaslt-best | 51.233 | 0.9697 |
| `ds-v4-flash-comp-1024-bfloat16-float32` | 100.353 | cublaslt-best | 99.201 | 0.9885 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 451.905 | fa3 | 439.265 | 0.9720 |

### Conv2dFwdOp

Benchmark `benchmarks.ops.bench_convolution`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `bottleneck-reduce-float16` | 4.225 | torch | 4.128 | 0.9770 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-chunk-decodes-bfloat16` | 208.159 | fa3 | 205.662 | 0.9880 |

