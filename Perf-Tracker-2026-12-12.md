# Perf Tracker 2026-12-12

Nightly run [48819999292](https://github.com/tile-ai/TileOPs/actions/runs/48819999292), commit [`4d853a730`](https://github.com/tile-ai/TileOPs/commit/4d853a7303c6fa1dda55c857b560e2f91b7d2b2a), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 7 of 220 |
| Rows behind | 7 of 2016 |
| By label | P0 0, P1 0, P2 0, P3 0, P4 7 |
| Failed rows | 0 |

Since nightly run [48587200186](https://github.com/tile-ai/TileOPs/actions/runs/48587200186):

- Newly behind: `FusedMoEExpertsFwdOp`, `SignFwdOp`
- Caught up: `ArgmaxFwdOp`, `GQAVarlenFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9726 | 1 of 45 | 25 |
| 2 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9734 | 1 of 41 | 30 |
| 3 | [FusedMoEExpertsFwdOp](#fusedmoeexpertsfwdop) | moe | P4 | 0.9798 | 1 of 7 | 1 |
| 4 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P4 | 0.9802 | 1 of 111 | 25 |
| 5 | [WhereFwdOp](#wherefwdop) | elementwise | P4 | 0.9855 | 1 of 5 | 2 |
| 6 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9867 | 1 of 13 | 30 |
| 7 | [SignFwdOp](#signfwdop) | elementwise | P4 | 0.9897 | 1 of 3 | 1 |

## Rows behind

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 451.705 | fa3 | 439.322 | 0.9726 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.896 | cublaslt-best | 51.488 | 0.9734 |

### FusedMoEExpertsFwdOp

Benchmark `benchmarks.ops.bench_fused_moe_experts`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v3-prefill-bfloat16` | 7460.470 | flashinfer-cutlass | 7309.440 | 0.9798 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1308.630 | vllm | 1282.750 | 0.9802 |

### WhereFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 48.544 | torch | 47.840 | 0.9855 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.328 | flash-attn | 30.912 | 0.9867 |

### SignFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `256M-bfloat16` | 255.328 | torch-compile | 252.688 | 0.9897 |

