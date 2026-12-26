# Perf Tracker 2026-12-15

Nightly run [49328964536](https://github.com/tile-ai/TileOPs/actions/runs/49328964536), commit [`91d19da34`](https://github.com/tile-ai/TileOPs/commit/91d19da34953d71fb6f7da2c5f10a4b7101020f0), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:408a17617c406585f4ee01f4a05b3bb68d5171a686aabe02dbd8fbb6b7e49c31`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

**What was measured or compared changed since the previous nightly:**

- `image`: `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16` -> `ghcr.io/tile-ai/tileops-ci-runner@sha256:408a17617c406585f4ee01f4a05b3bb68d5171a686aabe02dbd8fbb6b7e49c31`
- `image_digest`: `None` -> `sha256:408a17617c406585f4ee01f4a05b3bb68d5171a686aabe02dbd8fbb6b7e49c31`
- `kernels`: `None` -> `0.19.1`
- `pip`: `26.3` -> `26.3.1`
- `tomlkit`: `None` -> `0.15.3`
- `transformers`: `5.22.2` -> `5.27.1`

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 4 of 212 |
| Rows behind | 4 of 1993 |
| By label | P0 0, P1 0, P2 0, P3 0, P4 4 |
| Failed rows | 0 |

Since nightly run [49131228575](https://github.com/tile-ai/TileOPs/actions/runs/49131228575):

- Newly behind: `EmbeddingFwdOp`, `GEMMFP8FwdOp`
- Caught up: `AmaxFwdOp`, `AminFwdOp`, `GQAVarlenFwdOp`, `SignFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9661 | 1 of 41 | 30 |
| 2 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9872 | 1 of 13 | 30 |
| 3 | [EmbeddingFwdOp](#embeddingfwdop) | indexing | P4 | 0.9873 | 1 of 12 | 1 |
| 4 | [GEMMFP8FwdOp](#gemmfp8fwdop) | gemm | P4 | 0.9877 | 1 of 57 | 1 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.928 | cublaslt-best | 51.136 | 0.9661 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.298 | flash-attn | 30.898 | 0.9872 |

### EmbeddingFwdOp

Benchmark `benchmarks.ops.bench_embedding`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ngram-table-64bit-int64-bfloat16` | 2.528 | torch-compile | 2.496 | 0.9873 |

### GEMMFP8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-qkv-b16-float8_e4m3fn-bfloat16` | 23.328 | torch-scaled-mm | 23.040 | 0.9877 |

