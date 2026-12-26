# Perf Tracker 2026-12-19

Nightly run [50332921282](https://github.com/tile-ai/TileOPs/actions/runs/50332921282), commit [`a8c7e9ac3`](https://github.com/tile-ai/TileOPs/commit/a8c7e9ac391ac448aaa05ae2ce3baec8f03d3f78), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:408a17617c406585f4ee01f4a05b3bb68d5171a686aabe02dbd8fbb6b7e49c31`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 5 of 213 |
| Rows behind | 7 of 2017 |
| By label | P0 0, P1 0, P2 0, P3 1, P4 4 |
| Failed rows | 0 |

Since nightly run [50095409126](https://github.com/tile-ai/TileOPs/actions/runs/50095409126):

- Newly behind: `EmbeddingFwdOp`, `IndexedExpertGateUpFP8FwdOp`
- Caught up: `WhereFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [IndexedExpertGateUpFP8FwdOp](#indexedexpertgateupfp8fwdop) | moe | P3 | 0.9127 | 3 of 3 | 1 |
| 2 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9691 | 1 of 41 | 30 |
| 3 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9857 | 1 of 13 | 30 |
| 4 | [EmbeddingFwdOp](#embeddingfwdop) | indexing | P4 | 0.9873 | 1 of 12 | 1 |
| 5 | [GEMMFP8FwdOp](#gemmfp8fwdop) | gemm | P4 | 0.9890 | 1 of 57 | 5 |

## Rows behind

### IndexedExpertGateUpFP8FwdOp

Benchmark `benchmarks.ops.bench_indexed_fp8_expert`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3-235b-b1-dec` | 32.608 | staged | 29.760 | 0.9127 |
| `ds-v3-b1-dec` | 65.552 | staged | 60.961 | 0.9300 |
| `glm5-b1-dec` | 37.888 | staged | 37.409 | 0.9874 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.864 | cublaslt-best | 51.233 | 0.9691 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.328 | flash-attn | 30.880 | 0.9857 |

### EmbeddingFwdOp

Benchmark `benchmarks.ops.bench_embedding`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ngram-table-64bit-int64-bfloat16` | 2.528 | torch-compile | 2.496 | 0.9873 |

### GEMMFP8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-qkv-b16-float8_e4m3fn-bfloat16` | 23.328 | torch-scaled-mm | 23.072 | 0.9890 |

