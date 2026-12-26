# Perf Tracker 2026-12-06

Nightly run [47539408075](https://github.com/tile-ai/TileOPs/actions/runs/47539408075), commit [`138e557d5`](https://github.com/tile-ai/TileOPs/commit/138e557d576dc566f9890a8de81994fd58d522da), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 9 of 214 |
| Rows behind | 17 of 1985 |
| By label | P0 0, P1 1, P2 0, P3 0, P4 8 |
| Failed rows | 0 |

Since nightly run [47371087931](https://github.com/tile-ai/TileOPs/actions/runs/47371087931):

- Newly behind: `EmbeddingFwdOp`, `GEMMFP8FwdOp`, `LogFwdOp`
- Caught up: `GQAVarlenFwdOp`, `WhereFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P1 | 0.6939 | 2 of 38 | 23 |
| 2 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P4 | 0.9527 | 5 of 111 | 18 |
| 3 | [ConcatFwdOp](#concatfwdop) | indexing | P4 | 0.9672 | 2 of 10 | 25 |
| 4 | [GDNFwdOp](#gdnfwdop) | linear_attention | P4 | 0.9675 | 2 of 75 | 18 |
| 5 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9683 | 2 of 13 | 24 |
| 6 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9711 | 1 of 45 | 18 |
| 7 | [LogFwdOp](#logfwdop) | elementwise | P4 | 0.9870 | 1 of 3 | 1 |
| 8 | [EmbeddingFwdOp](#embeddingfwdop) | indexing | P4 | 0.9873 | 1 of 12 | 1 |
| 9 | [GEMMFP8FwdOp](#gemmfp8fwdop) | gemm | P4 | 0.9890 | 1 of 57 | 1 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `glm-5.3-flash-router-2k-bfloat16-float32` | 18.816 | cublaslt-best | 13.056 | 0.6939 |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.704 | cublaslt-best | 51.360 | 0.9745 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1345.970 | vllm | 1282.310 | 0.9527 |
| `ds-r1-down-4k` | 766.675 | vllm | 740.947 | 0.9664 |
| `ds-r1-down-b1024` | 223.302 | vllm | 216.326 | 0.9688 |
| `llama-70b-up-4k` | 1384.360 | vllm | 1352.820 | 0.9772 |
| `ds-r1-up-4k` | 787.795 | vllm | 777.698 | 0.9872 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen36-mtp-draft-bfloat16.bfloat16` | 1.952 | torch-compile | 1.888 | 0.9672 |
| `uneven-rows-bfloat16.bfloat16.bfloat16.bfloat16` | 8.928 | torch-compile | 8.832 | 0.9892 |

### GDNFwdOp

Benchmark `benchmarks.ops.bench_gdn`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-dec-pool-bfloat16` | 69.857 | vllm | 67.585 | 0.9675 |
| `qwen3.6-27b-dec-pool-bfloat16` | 102.850 | vllm | 100.610 | 0.9782 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.281 | flash-attn | 30.912 | 0.9882 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.419 | fa3 | 439.332 | 0.9711 |

### LogFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 32.031 | torch-compile | 31.615 | 0.9870 |

### EmbeddingFwdOp

Benchmark `benchmarks.ops.bench_embedding`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ngram-table-64bit-int64-bfloat16` | 2.528 | torch-compile | 2.496 | 0.9873 |

### GEMMFP8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-qkv-b16-float8_e4m3fn-bfloat16` | 23.328 | torch-scaled-mm | 23.071 | 0.9890 |

