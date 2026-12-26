# Perf Tracker 2026-12-14

Nightly run [49131228575](https://github.com/tile-ai/TileOPs/actions/runs/49131228575), commit [`d525bae62`](https://github.com/tile-ai/TileOPs/commit/d525bae628d8af443b3a81acbc65b6210e8da6af), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

**What was measured or compared changed since the previous nightly:**

- `baseline_l2_flush, 7 rows`: `None` -> `triton-read-evict-last-2x-l2-drained`
- `baseline_l2_flush, 122 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `baseline_timing, 129 rows`: `None` -> `cupti`
- `fla_l2_flush, 2 rows`: `None` -> `triton-read-evict-last-2x-l2-drained`
- `fla_l2_flush, 7 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `fla_timing, 9 rows`: `None` -> `cupti`
- `flaggems_l2_flush, 31 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `flaggems_timing, 31 rows`: `None` -> `cupti`
- `flashinfer-bmm-fp8_l2_flush, 10 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `flashinfer-bmm-fp8_timing, 10 rows`: `None` -> `cupti`
- `flashmla_l2_flush, 20 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `flashmla_timing, 20 rows`: `None` -> `cupti`
- `quack_l2_flush, 9 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `quack_timing, 9 rows`: `None` -> `cupti`
- `tilekernels_l2_flush, 7 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `tilekernels_timing, 7 rows`: `None` -> `cupti`
- `tileops_l2_flush, 129 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `tileops_timing, 129 rows`: `None` -> `cupti`
- `torch-autograd_l2_flush, 6 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `torch-autograd_timing, 6 rows`: `None` -> `cupti`
- `torch-compile_l2_flush, 72 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `torch-compile_timing, 72 rows`: `None` -> `cupti`
- `torch-cublas_l2_flush, 9 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `torch-cublas_timing, 9 rows`: `None` -> `cupti`
- `torch-cudnn_l2_flush, 8 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `torch-cudnn_timing, 8 rows`: `None` -> `cupti`
- `torch-dequantized-matmul_l2_flush, 3 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `torch-dequantized-matmul_timing, 3 rows`: `None` -> `cupti`
- `torch-fp32-ref_l2_flush, 10 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `torch-fp32-ref_timing, 10 rows`: `None` -> `cupti`
- `torch-native-batch-norm_l2_flush, 6 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `torch-native-batch-norm_timing, 6 rows`: `None` -> `cupti`
- `torch_l2_flush, 5 rows`: `None` -> `triton-read-evict-last-2x-l2-drained`
- `torch_l2_flush, 59 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `torch_timing, 64 rows`: `None` -> `cupti`

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 6 of 212 |
| Rows behind | 6 of 1990 |
| By label | P0 0, P1 0, P2 0, P3 0, P4 6 |
| Failed rows | 0 |

Since nightly run [48994829508](https://github.com/tile-ai/TileOPs/actions/runs/48994829508):

- Newly behind: `AmaxFwdOp`, `AminFwdOp`, `GQAVarlenFwdOp`, `SignFwdOp`
- Caught up: `BitwiseOrFwdOp`, `GEMMFP8FwdOp`, `GEMMW4A8FwdOp`, `GQAPagedFwdOp`, `LerpFwdOp`, `MaximumFwdOp`, `MinimumFwdOp`, `WhereFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9709 | 1 of 41 | 30 |
| 2 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9877 | 1 of 13 | 30 |
| 3 | [SignFwdOp](#signfwdop) | elementwise | P4 | 0.9882 | 1 of 3 | 1 |
| 4 | [AmaxFwdOp](#amaxfwdop) | reduction | P4 | 0.9894 | 1 of 4 | 1 |
| 5 | [AminFwdOp](#aminfwdop) | reduction | P4 | 0.9894 | 1 of 4 | 1 |
| 6 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P4 | 0.9898 | 1 of 37 | 1 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.818 | cublaslt-best | 51.282 | 0.9709 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.329 | flash-attn | 30.944 | 0.9877 |

### SignFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `256M-bfloat16` | 255.649 | torch-compile | 252.641 | 0.9882 |

### AmaxFwdOp

Benchmark `benchmarks.ops.bench_reduce`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `mlp-intermediate-float32` | 21.184 | torch-compile | 20.960 | 0.9894 |

### AminFwdOp

Benchmark `benchmarks.ops.bench_reduce`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `mlp-intermediate-float32` | 21.184 | torch-compile | 20.960 | 0.9894 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-chunk-decodes-bfloat16` | 207.756 | fa3 | 205.627 | 0.9898 |

