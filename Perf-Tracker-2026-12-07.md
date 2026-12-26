# Perf Tracker 2026-12-07

Nightly run [47759668883](https://github.com/tile-ai/TileOPs/actions/runs/47759668883), commit [`f02a7ffd9`](https://github.com/tile-ai/TileOPs/commit/f02a7ffd9accff9de752688d32bb8eba80c386eb), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 8 of 214 |
| Rows behind | 14 of 1985 |
| By label | P0 0, P1 0, P2 0, P3 0, P4 8 |
| Failed rows | 0 |

Since nightly run [47670325600](https://github.com/tile-ai/TileOPs/actions/runs/47670325600):

- Newly behind: `SignFwdOp`, `WhereFwdOp`
- Caught up: none
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P4 | 0.9547 | 5 of 111 | 20 |
| 2 | [ConcatFwdOp](#concatfwdop) | indexing | P4 | 0.9672 | 2 of 10 | 27 |
| 3 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9683 | 2 of 13 | 26 |
| 4 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9721 | 1 of 45 | 20 |
| 5 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9775 | 1 of 38 | 25 |
| 6 | [WhereFwdOp](#wherefwdop) | elementwise | P4 | 0.9880 | 1 of 5 | 1 |
| 7 | [SignFwdOp](#signfwdop) | elementwise | P4 | 0.9883 | 1 of 3 | 1 |
| 8 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P4 | 0.9891 | 1 of 37 | 2 |

## Rows behind

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1347.030 | vllm | 1286.060 | 0.9547 |
| `ds-r1-down-4k` | 766.470 | vllm | 739.765 | 0.9652 |
| `ds-r1-down-b1024` | 224.498 | vllm | 216.946 | 0.9664 |
| `llama-70b-up-4k` | 1385.110 | vllm | 1361.340 | 0.9828 |
| `ds-r1-up-4k` | 788.374 | vllm | 779.093 | 0.9882 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen36-mtp-draft-bfloat16.bfloat16` | 1.952 | torch-compile | 1.888 | 0.9672 |
| `uneven-rows-bfloat16.bfloat16.bfloat16.bfloat16` | 8.929 | torch-compile | 8.832 | 0.9891 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.327 | flash-attn | 30.849 | 0.9847 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.180 | fa3 | 439.571 | 0.9721 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.609 | cublaslt-best | 51.425 | 0.9775 |

### WhereFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 48.129 | torch-compile | 47.553 | 0.9880 |

### SignFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `256M-bfloat16` | 255.843 | torch-compile | 252.850 | 0.9883 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-chunk-decodes-bfloat16` | 207.809 | fa3 | 205.554 | 0.9891 |

