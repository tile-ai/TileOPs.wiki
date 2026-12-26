# Perf Tracker 2026-11-25

Nightly run [45432155223](https://github.com/tile-ai/TileOPs/actions/runs/45432155223), commit [`2d8208fa7`](https://github.com/tile-ai/TileOPs/commit/2d8208fa733be7d1cde44c4e04a4f41237a36b71), NVIDIA H200, CUDA 13.2, driver 580.178.04, torch 2.14.0+cu132, TileLang 0.1.15, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:880389f021af563ed683f3b10199ee696bc471ea0a23abfe040c15922f9adbdd`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 17 of 212 |
| Rows behind | 36 of 1970 |
| By label | P0 1, P1 1, P2 1, P3 3, P4 11 |
| Failed rows | 0 |

Since nightly run [45211655276](https://github.com/tile-ai/TileOPs/actions/runs/45211655276):

- Newly behind: `WhereFwdOp`
- Caught up: `AnyFwdOp`, `CausalConv1dUpdateFwdOp`, `ClampFwdOp`, `Conv2dFwdOp`, `IsfiniteFwdOp`, `KDAFwdOp`, `MoEGroupedGEMMFP8FwdOp`, `PagedKVCacheWriteFwdOp`, `SumFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [TopPMaskFwdOp](#toppmaskfwdop) | sampling | P0 | 0.4551 | 2 of 9 | 2 |
| 2 | [MoEGroupedGEMMMXFP4FwdOp](#moegroupedgemmmxfp4fwdop) | moe | P1 | 0.5810 | 6 of 9 | 8 |
| 3 | [RoPEFwdOp](#ropefwdop) | rope | P2 | 0.8331 | 1 of 7 | 11 |
| 4 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P3 | 0.9275 | 5 of 13 | 9 |
| 5 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P3 | 0.9435 | 5 of 111 | 3 |
| 6 | [ConcatFwdOp](#concatfwdop) | indexing | P3 | 0.9478 | 2 of 10 | 10 |
| 7 | [GDNFwdOp](#gdnfwdop) | linear_attention | P4 | 0.9694 | 2 of 75 | 3 |
| 8 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9709 | 1 of 43 | 3 |
| 9 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9730 | 2 of 32 | 8 |
| 10 | [EmbeddingFwdOp](#embeddingfwdop) | indexing | P4 | 0.9733 | 2 of 12 | 2 |
| 11 | [FP8QuantPerTokenGroupFwdOp](#fp8quantpertokengroupfwdop) | quantization | P4 | 0.9787 | 2 of 14 | 3 |
| 12 | [WhereFwdOp](#wherefwdop) | elementwise | P4 | 0.9832 | 1 of 5 | 1 |
| 13 | [AvgPool1dFwdOp](#avgpool1dfwdop) | pool | P4 | 0.9852 | 1 of 4 | 10 |
| 14 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P4 | 0.9868 | 1 of 37 | 3 |
| 15 | [IsinfFwdOp](#isinffwdop) | elementwise | P4 | 0.9872 | 1 of 3 | 4 |
| 16 | [SmoothQuantFwdOp](#smoothquantfwdop) | quantization | P4 | 0.9877 | 1 of 6 | 2 |
| 17 | [INT8DequantPerTensorFwdOp](#int8dequantpertensorfwdop) | quantization | P4 | 0.9899 | 1 of 7 | 2 |

## Rows behind

### TopPMaskFwdOp

Benchmark `benchmarks.ops.bench_top_p_mask`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-b1-float32` | 16.384 | vllm | 7.456 | 0.4551 |
| `llama-8b-b1-bfloat16` | 11.232 | vllm | 9.696 | 0.8632 |

### MoEGroupedGEMMMXFP4FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_mxfp4`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-ep8-32k-down-float8_e8m0fnu` | 590.729 | moe-grouped-gemm-fp8 | 343.238 | 0.5810 |
| `dsv4-ep8-32k-up-float8_e8m0fnu` | 1112.000 | moe-grouped-gemm-fp8 | 698.539 | 0.6282 |
| `dsv4-dec-b256-up-float32` | 188.035 | moe-grouped-gemm-fp8 | 138.370 | 0.7359 |
| `dsv4-ep8-4k-down-float8_e8m0fnu` | 111.010 | moe-grouped-gemm-fp8 | 81.954 | 0.7383 |
| `dsv4-ep8-4k-up-float8_e8m0fnu` | 203.364 | moe-grouped-gemm-fp8 | 153.954 | 0.7570 |
| `dsv4-dec-b256-down-float8_e8m0fnu` | 76.354 | moe-grouped-gemm-fp8 | 74.017 | 0.9694 |

### RoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `gptj-6b-prefill-float16-int64-float16` | 16.096 | vllm | 13.409 | 0.8331 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-decode-bfloat16-float32-float32-int32` | 2.208 | torch-compile | 2.048 | 0.9275 |
| `llama3-8b-decode-bfloat16-float32-float32-int64` | 2.272 | torch-compile | 2.176 | 0.9577 |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |
| `varlen-offsets-bfloat16-bfloat16-bfloat16-int32-int32` | 21.408 | flash-attn | 20.896 | 0.9761 |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.456 | flash-attn | 30.880 | 0.9817 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1357.120 | vllm | 1280.490 | 0.9435 |
| `ds-r1-down-4k` | 772.223 | vllm | 738.735 | 0.9566 |
| `ds-r1-down-b1024` | 226.383 | vllm | 216.639 | 0.9570 |
| `llama-70b-up-4k` | 1396.010 | vllm | 1356.540 | 0.9717 |
| `ds-r1-up-4k` | 793.151 | vllm | 776.863 | 0.9795 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen36-mtp-decode-4-bfloat16.bfloat16` | 1.216 | torch-compile | 1.152 | 0.9478 |
| `uneven-cols-bfloat16.float16.bfloat16` | 24.704 | torch-compile | 23.648 | 0.9573 |

### GDNFwdOp

Benchmark `benchmarks.ops.bench_gdn`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-dec-pool-bfloat16` | 70.047 | vllm | 67.903 | 0.9694 |
| `qwen3.6-27b-dec-pool-bfloat16` | 103.294 | vllm | 101.023 | 0.9780 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.706 | fa3 | 439.523 | 0.9709 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.832 | cublaslt-best | 51.407 | 0.9730 |
| `ds-v3-prefill-o-proj-bfloat16` | 1230.020 | cublaslt-best | 1214.950 | 0.9877 |

### EmbeddingFwdOp

Benchmark `benchmarks.ops.bench_embedding`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ngram-table-64bit-int64-bfloat16` | 2.400 | torch-compile | 2.336 | 0.9733 |
| `dsv4-flash-tid2eid-int64-int64` | 2.016 | torch-compile | 1.984 | 0.9841 |

### FP8QuantPerTokenGroupFwdOp

Benchmark `benchmarks.ops.bench_fp8_quant`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-kv-fq-m1-bfloat16-float32` | 1.504 | tilekernels | 1.472 | 0.9787 |
| `kv-index-flat-ctx-chunk-bfloat16-float32` | 1.920 | torch-compile | 1.888 | 0.9833 |

### WhereFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 48.641 | torch-compile | 47.825 | 0.9832 |

### AvgPool1dFwdOp

Benchmark `benchmarks.ops.bench_pool`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `audio-downsample-float32` | 4.385 | torch-compile | 4.320 | 0.9852 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-chunk-decodes-bfloat16` | 207.746 | fa3 | 204.994 | 0.9868 |

### IsinfFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-bfloat16` | 12.447 | torch-compile | 12.288 | 0.9872 |

### SmoothQuantFwdOp

Benchmark `benchmarks.ops.bench_smooth_quant`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-decode-bfloat16` | 2.592 | torch-compile | 2.560 | 0.9877 |

### INT8DequantPerTensorFwdOp

Benchmark `benchmarks.ops.bench_int8_dequant`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3-32b-prefill-float32` | 52.128 | torch-compile | 51.601 | 0.9899 |

