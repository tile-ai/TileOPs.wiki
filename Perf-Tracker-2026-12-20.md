# Perf Tracker 2026-12-20

Nightly run [50508232441](https://github.com/tile-ai/TileOPs/actions/runs/50508232441), commit [`1fb8fd579`](https://github.com/tile-ai/TileOPs/commit/1fb8fd579eea71f80b4ea9a5782495bffdfbdf1c), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:408a17617c406585f4ee01f4a05b3bb68d5171a686aabe02dbd8fbb6b7e49c31`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 4 of 213 |
| Rows behind | 6 of 2019 |
| By label | P0 0, P1 0, P2 0, P3 1, P4 3 |
| Failed rows | 0 |

Since nightly run [50332921282](https://github.com/tile-ai/TileOPs/actions/runs/50332921282):

- Newly behind: `BitwiseXorFwdOp`
- Caught up: `EmbeddingFwdOp`, `GEMMFP8FwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [IndexedExpertGateUpFP8FwdOp](#indexedexpertgateupfp8fwdop) | moe | P3 | 0.9156 | 3 of 3 | 2 |
| 2 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9745 | 1 of 43 | 30 |
| 3 | [BitwiseXorFwdOp](#bitwisexorfwdop) | elementwise | P4 | 0.9827 | 1 of 13 | 1 |
| 4 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9857 | 1 of 13 | 30 |

## Rows behind

### IndexedExpertGateUpFP8FwdOp

Benchmark `benchmarks.ops.bench_indexed_fp8_expert`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3-235b-b1-dec` | 32.609 | staged | 29.856 | 0.9156 |
| `ds-v3-b1-dec` | 65.569 | staged | 60.961 | 0.9297 |
| `glm5-b1-dec` | 37.952 | staged | 37.488 | 0.9878 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.768 | cublaslt-best | 51.424 | 0.9745 |

### BitwiseXorFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `cnn-feat-broadcast-int64` | 48.096 | torch-compile | 47.264 | 0.9827 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.296 | flash-attn | 30.848 | 0.9857 |

