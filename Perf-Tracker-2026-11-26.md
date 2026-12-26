# Perf Tracker 2026-11-26

Nightly run [45728538481](https://github.com/tile-ai/TileOPs/actions/runs/45728538481), commit [`5befcde6f`](https://github.com/tile-ai/TileOPs/commit/5befcde6f3ab9cde9be63eb5942af19d2110b120), NVIDIA H200, CUDA 13.2, driver 580.178.04, torch 2.14.0+cu132, TileLang 0.1.15, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:880389f021af563ed683f3b10199ee696bc471ea0a23abfe040c15922f9adbdd`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 14 of 212 |
| Rows behind | 31 of 1970 |
| By label | P0 0, P1 2, P2 1, P3 3, P4 8 |
| Failed rows | 0 |

Since nightly run [45432155223](https://github.com/tile-ai/TileOPs/actions/runs/45432155223):

- Newly behind: `RsqrtFwdOp`
- Caught up: `GQAVarlenFwdOp`, `INT8DequantPerTensorFwdOp`, `IsinfFwdOp`, `WhereFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [TopPMaskFwdOp](#toppmaskfwdop) | sampling | P1 | 0.5088 | 2 of 9 | 3 |
| 2 | [MoEGroupedGEMMMXFP4FwdOp](#moegroupedgemmmxfp4fwdop) | moe | P1 | 0.5768 | 6 of 9 | 9 |
| 3 | [RoPEFwdOp](#ropefwdop) | rope | P2 | 0.8390 | 1 of 7 | 12 |
| 4 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P3 | 0.9278 | 5 of 13 | 10 |
| 5 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P3 | 0.9472 | 5 of 111 | 4 |
| 6 | [ConcatFwdOp](#concatfwdop) | indexing | P3 | 0.9481 | 2 of 10 | 11 |
| 7 | [GDNFwdOp](#gdnfwdop) | linear_attention | P4 | 0.9652 | 1 of 75 | 4 |
| 8 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9716 | 2 of 32 | 9 |
| 9 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9723 | 1 of 43 | 4 |
| 10 | [EmbeddingFwdOp](#embeddingfwdop) | indexing | P4 | 0.9738 | 2 of 12 | 3 |
| 11 | [AvgPool1dFwdOp](#avgpool1dfwdop) | pool | P4 | 0.9783 | 1 of 4 | 11 |
| 12 | [FP8QuantPerTokenGroupFwdOp](#fp8quantpertokengroupfwdop) | quantization | P4 | 0.9839 | 1 of 14 | 4 |
| 13 | [SmoothQuantFwdOp](#smoothquantfwdop) | quantization | P4 | 0.9875 | 1 of 6 | 3 |
| 14 | [RsqrtFwdOp](#rsqrtfwdop) | elementwise | P4 | 0.9897 | 1 of 3 | 1 |

## Rows behind

### TopPMaskFwdOp

Benchmark `benchmarks.ops.bench_top_p_mask`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-b1-float32` | 14.720 | vllm | 7.489 | 0.5088 |
| `llama-8b-b1-bfloat16` | 10.400 | vllm | 9.696 | 0.9323 |

### MoEGroupedGEMMMXFP4FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_mxfp4`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-ep8-32k-down-float8_e8m0fnu` | 590.632 | moe-grouped-gemm-fp8 | 340.651 | 0.5768 |
| `dsv4-ep8-32k-up-float8_e8m0fnu` | 1112.720 | moe-grouped-gemm-fp8 | 700.279 | 0.6293 |
| `dsv4-dec-b256-up-float32` | 188.893 | moe-grouped-gemm-fp8 | 138.462 | 0.7330 |
| `dsv4-ep8-4k-down-float8_e8m0fnu` | 111.278 | moe-grouped-gemm-fp8 | 82.111 | 0.7379 |
| `dsv4-ep8-4k-up-float8_e8m0fnu` | 203.806 | moe-grouped-gemm-fp8 | 154.110 | 0.7562 |
| `dsv4-dec-b256-down-float8_e8m0fnu` | 76.415 | moe-grouped-gemm-fp8 | 73.951 | 0.9678 |

### RoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `gptj-6b-prefill-float16-int64-float16` | 16.096 | vllm | 13.504 | 0.8390 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-decode-bfloat16-float32-float32-int32` | 2.208 | torch-compile | 2.048 | 0.9278 |
| `llama3-8b-decode-bfloat16-float32-float32-int64` | 2.271 | torch-compile | 2.176 | 0.9582 |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |
| `varlen-offsets-bfloat16-bfloat16-bfloat16-int32-int32` | 21.440 | flash-attn | 20.864 | 0.9731 |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.489 | flash-attn | 30.848 | 0.9797 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-r1-down-b1024` | 228.002 | vllm | 215.969 | 0.9472 |
| `llama-70b-down-4k` | 1355.980 | vllm | 1284.940 | 0.9476 |
| `ds-r1-down-4k` | 775.414 | vllm | 736.309 | 0.9496 |
| `ds-r1-up-4k` | 794.854 | vllm | 774.438 | 0.9743 |
| `llama-70b-up-4k` | 1388.970 | vllm | 1353.500 | 0.9745 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen36-mtp-decode-4-bfloat16.bfloat16` | 1.215 | torch-compile | 1.152 | 0.9481 |
| `uneven-cols-bfloat16.float16.bfloat16` | 24.064 | torch-compile | 23.680 | 0.9840 |

### GDNFwdOp

Benchmark `benchmarks.ops.bench_gdn`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-dec-pool-bfloat16` | 70.288 | vllm | 67.840 | 0.9652 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.929 | cublaslt-best | 51.424 | 0.9716 |
| `ds-v4-flash-comp-1024-bfloat16-float32` | 100.033 | cublaslt-best | 99.009 | 0.9898 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.287 | fa3 | 439.744 | 0.9723 |

### EmbeddingFwdOp

Benchmark `benchmarks.ops.bench_embedding`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ngram-table-64bit-int64-bfloat16` | 2.400 | torch-compile | 2.337 | 0.9738 |
| `qwen3.8-flash-prefill-int64-bfloat16` | 11.104 | torch-compile | 10.977 | 0.9886 |

### AvgPool1dFwdOp

Benchmark `benchmarks.ops.bench_pool`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `audio-downsample-float32` | 4.416 | torch-compile | 4.320 | 0.9783 |

### FP8QuantPerTokenGroupFwdOp

Benchmark `benchmarks.ops.bench_fp8_quant`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `kv-index-flat-ctx-chunk-bfloat16-float32` | 1.920 | torch-compile | 1.889 | 0.9839 |

### SmoothQuantFwdOp

Benchmark `benchmarks.ops.bench_smooth_quant`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-decode-bfloat16` | 2.593 | torch-compile | 2.560 | 0.9875 |

### RsqrtFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 30.848 | torch-compile | 30.529 | 0.9897 |

