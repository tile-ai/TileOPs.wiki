# Perf Tracker 2026-12-09

Nightly run [48100502320](https://github.com/tile-ai/TileOPs/actions/runs/48100502320), commit [`6ff7b5643`](https://github.com/tile-ai/TileOPs/commit/6ff7b56438fab24c61fa990559c25b444c39e6d2), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 7 of 215 |
| Rows behind | 8 of 1995 |
| By label | P0 0, P1 0, P2 0, P3 0, P4 7 |
| Failed rows | 0 |

Since nightly run [47861001510](https://github.com/tile-ai/TileOPs/actions/runs/47861001510):

- Newly behind: `BitwiseXorFwdOp`, `SignFwdOp`
- Caught up: `AminFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9683 | 2 of 13 | 28 |
| 2 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9709 | 1 of 38 | 27 |
| 3 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9733 | 1 of 45 | 22 |
| 4 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P4 | 0.9804 | 1 of 111 | 22 |
| 5 | [BitwiseXorFwdOp](#bitwisexorfwdop) | elementwise | P4 | 0.9870 | 1 of 13 | 1 |
| 6 | [GEMMFP8FwdOp](#gemmfp8fwdop) | gemm | P4 | 0.9891 | 1 of 57 | 2 |
| 7 | [SignFwdOp](#signfwdop) | elementwise | P4 | 0.9899 | 1 of 3 | 1 |

## Rows behind

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.296 | flash-attn | 30.912 | 0.9877 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.816 | cublaslt-best | 51.279 | 0.9709 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.256 | fa3 | 440.160 | 0.9733 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1310.690 | vllm | 1285.060 | 0.9804 |

### BitwiseXorFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `cnn-feat-broadcast-int64` | 47.857 | torch-compile | 47.232 | 0.9870 |

### GEMMFP8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-qkv-b16-float8_e4m3fn-bfloat16` | 23.328 | torch-scaled-mm | 23.073 | 0.9891 |

### SignFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `256M-bfloat16` | 255.553 | torch-compile | 252.961 | 0.9899 |

