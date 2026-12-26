# Perf Tracker 2026-11-24

Nightly run [45211655276](https://github.com/tile-ai/TileOPs/actions/runs/45211655276), commit [`cba1671de`](https://github.com/tile-ai/TileOPs/commit/cba1671dec860a346d435b438df68640206a4cac), NVIDIA H200, CUDA 13.2, driver 580.178.04, torch 2.14.0+cu132, TileLang 0.1.15, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:880389f021af563ed683f3b10199ee696bc471ea0a23abfe040c15922f9adbdd`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

**What was measured or compared changed since the previous nightly:**

- `baseline_l2_flush, 5 rows`: `triton-read-2x-l2-drained` -> `triton-read-2x-l2-held`
- `tilekernels_l2_flush, 32 rows`: `None` -> `triton-read-2x-l2-held`
- `tilekernels_timing, 32 rows`: `None` -> `cupti`

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 25 of 212 |
| Rows behind | 51 of 1970 |
| By label | P0 2, P1 1, P2 2, P3 4, P4 16 |
| Failed rows | 0 |

Since nightly run [45107834555](https://github.com/tile-ai/TileOPs/actions/runs/45107834555):

- Newly behind: `AnyFwdOp`, `CausalConv1dUpdateFwdOp`, `EmbeddingFwdOp`, `INT8DequantPerTensorFwdOp`, `IsfiniteFwdOp`, `PagedKVCacheWriteFwdOp`, `SmoothQuantFwdOp`, `SumFwdOp`, `TopPMaskFwdOp`
- Caught up: `FusedAddRMSNormFwdOp`, `GELUAndMulFwdOp`, `PagedKVCacheGatherFwdOp`, `SSDRecurrentFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [TopPMaskFwdOp](#toppmaskfwdop) | sampling | P0 | 0.2635 | 2 of 9 | 1 |
| 2 | [CausalConv1dUpdateFwdOp](#causalconv1dupdatefwdop) | mamba | P0 | 0.4437 | 2 of 12 | 1 |
| 3 | [MoEGroupedGEMMMXFP4FwdOp](#moegroupedgemmmxfp4fwdop) | moe | P1 | 0.5938 | 5 of 9 | 7 |
| 4 | [MoEGroupedGEMMFP8FwdOp](#moegroupedgemmfp8fwdop) | moe | P2 | 0.8141 | 4 of 18 | 2 |
| 5 | [RoPEFwdOp](#ropefwdop) | rope | P2 | 0.8349 | 1 of 7 | 10 |
| 6 | [PagedKVCacheWriteFwdOp](#pagedkvcachewritefwdop) | attention | P3 | 0.9107 | 2 of 6 | 1 |
| 7 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P3 | 0.9420 | 5 of 13 | 8 |
| 8 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P3 | 0.9444 | 5 of 111 | 2 |
| 9 | [ConcatFwdOp](#concatfwdop) | indexing | P3 | 0.9481 | 3 of 10 | 9 |
| 10 | [KDAFwdOp](#kdafwdop) | linear_attention | P4 | 0.9511 | 6 of 58 | 2 |
| 11 | [SumFwdOp](#sumfwdop) | reduction | P4 | 0.9668 | 1 of 7 | 1 |
| 12 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9710 | 1 of 43 | 2 |
| 13 | [GDNFwdOp](#gdnfwdop) | linear_attention | P4 | 0.9725 | 2 of 75 | 2 |
| 14 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9727 | 1 of 32 | 7 |
| 15 | [EmbeddingFwdOp](#embeddingfwdop) | indexing | P4 | 0.9731 | 1 of 12 | 1 |
| 16 | [AvgPool1dFwdOp](#avgpool1dfwdop) | pool | P4 | 0.9783 | 1 of 4 | 9 |
| 17 | [AnyFwdOp](#anyfwdop) | reduction | P4 | 0.9821 | 1 of 10 | 1 |
| 18 | [Conv2dFwdOp](#conv2dfwdop) | convolution | P4 | 0.9824 | 1 of 27 | 2 |
| 19 | [FP8QuantPerTokenGroupFwdOp](#fp8quantpertokengroupfwdop) | quantization | P4 | 0.9833 | 1 of 14 | 2 |
| 20 | [INT8DequantPerTensorFwdOp](#int8dequantpertensorfwdop) | quantization | P4 | 0.9847 | 1 of 7 | 1 |
| 21 | [IsinfFwdOp](#isinffwdop) | elementwise | P4 | 0.9871 | 1 of 3 | 3 |
| 22 | [SmoothQuantFwdOp](#smoothquantfwdop) | quantization | P4 | 0.9877 | 1 of 6 | 1 |
| 23 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P4 | 0.9890 | 1 of 37 | 2 |
| 24 | [IsfiniteFwdOp](#isfinitefwdop) | elementwise | P4 | 0.9896 | 1 of 3 | 1 |
| 25 | [ClampFwdOp](#clampfwdop) | elementwise | P4 | 0.9899 | 1 of 16 | 2 |

## Rows behind

### TopPMaskFwdOp

Benchmark `benchmarks.ops.bench_top_p_mask`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-b1-float32` | 28.416 | vllm | 7.488 | 0.2635 |
| `llama-8b-b1-bfloat16` | 18.336 | vllm | 9.760 | 0.5323 |

### CausalConv1dUpdateFwdOp

Benchmark `benchmarks.ops.bench_mamba`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.8-flash-ple-dec-bfloat16-bfloat16` | 23.183 | vllm | 10.287 | 0.4437 |
| `glm-5.3-flash-dec-pool-bfloat16-float32` | 19.359 | vllm | 18.560 | 0.9587 |

### MoEGroupedGEMMMXFP4FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_mxfp4`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-ep8-32k-down-float8_e8m0fnu` | 591.488 | moe-grouped-gemm-fp8 | 351.200 | 0.5938 |
| `dsv4-ep8-32k-up-float8_e8m0fnu` | 1112.540 | moe-grouped-gemm-fp8 | 717.696 | 0.6451 |
| `dsv4-ep8-4k-down-float8_e8m0fnu` | 111.999 | moe-grouped-gemm-fp8 | 82.656 | 0.7380 |
| `dsv4-ep8-4k-up-float8_e8m0fnu` | 203.456 | moe-grouped-gemm-fp8 | 154.176 | 0.7578 |
| `dsv4-dec-b256-up-float32` | 188.192 | moe-grouped-gemm-fp8 | 142.784 | 0.7587 |

### MoEGroupedGEMMFP8FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_fp8`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3-30b-ep8-skew-down` | 43.552 | deepgemm | 35.456 | 0.8141 |
| `qwen3-235b-dec-b256-down` | 33.088 | deepgemm | 31.231 | 0.9439 |
| `ds-v3-dec-b64-up` | 220.031 | deepgemm | 209.855 | 0.9538 |
| `kimi-k2-dec-b256-down` | 192.495 | deepgemm | 186.895 | 0.9709 |

### RoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `gptj-6b-prefill-float16-int64-float16` | 16.097 | vllm | 13.440 | 0.8349 |

### PagedKVCacheWriteFwdOp

Benchmark `benchmarks.ops.bench_paged_cache_write`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-decode-bfloat16-bfloat16` | 3.216 | flashinfer | 2.929 | 0.9107 |
| `gpt-oss-120b-bfloat16-bfloat16` | 3.328 | flashinfer | 3.137 | 0.9426 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-decode-bfloat16-float32-float32-int32` | 2.208 | torch-compile | 2.080 | 0.9420 |
| `llama3-8b-decode-bfloat16-float32-float32-int64` | 2.271 | torch-compile | 2.176 | 0.9582 |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |
| `varlen-offsets-bfloat16-bfloat16-bfloat16-int32-int32` | 21.377 | flash-attn | 20.833 | 0.9746 |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.552 | flash-attn | 30.912 | 0.9797 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1359.050 | vllm | 1283.490 | 0.9444 |
| `ds-r1-down-4k` | 776.803 | vllm | 739.540 | 0.9520 |
| `ds-r1-down-b1024` | 226.609 | vllm | 216.497 | 0.9554 |
| `ds-r1-up-4k` | 795.269 | vllm | 776.981 | 0.9770 |
| `llama-70b-up-4k` | 1388.900 | vllm | 1361.570 | 0.9803 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen36-mtp-decode-4-bfloat16.bfloat16` | 1.215 | torch-compile | 1.152 | 0.9481 |
| `uneven-cols-bfloat16.float16.bfloat16` | 24.703 | torch-compile | 23.662 | 0.9579 |
| `narrow-rows-float16.float16` | 5.504 | torch-compile | 5.408 | 0.9826 |

### KDAFwdOp

Benchmark `benchmarks.ops.bench_kda`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `kda-tp1-decode-b64-bfloat16` | 75.169 | fla | 71.490 | 0.9511 |
| `kda-tp1-decode-b128-bfloat16` | 143.667 | fla | 137.699 | 0.9585 |
| `kda-tp1-decode-b32-bfloat16` | 39.313 | fla | 37.904 | 0.9642 |
| `glm-5.3-flash-pf-pool-bfloat16` | 583.533 | vllm-kimi | 562.701 | 0.9643 |
| `kda-tp8-decode-b256-bfloat16` | 39.200 | fla | 37.889 | 0.9665 |
| `kda-tp1-decode-b256-bfloat16` | 280.422 | fla | 276.966 | 0.9877 |

### SumFwdOp

Benchmark `benchmarks.ops.bench_reduce`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `hidden-state-dim0-bfloat16` | 7.712 | torch-compile | 7.456 | 0.9668 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.543 | fa3 | 439.407 | 0.9710 |

### GDNFwdOp

Benchmark `benchmarks.ops.bench_gdn`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-dec-pool-bfloat16` | 69.889 | vllm | 67.970 | 0.9725 |
| `qwen3.6-27b-dec-pool-bfloat16` | 103.139 | vllm | 100.867 | 0.9780 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.800 | cublaslt-best | 51.361 | 0.9727 |

### EmbeddingFwdOp

Benchmark `benchmarks.ops.bench_embedding`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ngram-table-64bit-int64-bfloat16` | 2.401 | torch-compile | 2.336 | 0.9731 |

### AvgPool1dFwdOp

Benchmark `benchmarks.ops.bench_pool`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `audio-downsample-float32` | 4.416 | torch-compile | 4.320 | 0.9783 |

### AnyFwdOp

Benchmark `benchmarks.ops.bench_logical_reduce`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `mask-validation-4k-float32` | 1.792 | torch-compile | 1.760 | 0.9821 |

### Conv2dFwdOp

Benchmark `benchmarks.ops.bench_convolution`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `deeplabv3-aspp-float16` | 81.947 | torch-compile | 80.507 | 0.9824 |

### FP8QuantPerTokenGroupFwdOp

Benchmark `benchmarks.ops.bench_fp8_quant`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `kv-index-flat-ctx-chunk-bfloat16-float32` | 1.920 | torch-compile | 1.888 | 0.9833 |

### INT8DequantPerTensorFwdOp

Benchmark `benchmarks.ops.bench_int8_dequant`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3-32b-prefill-float32` | 52.193 | torch-compile | 51.394 | 0.9847 |

### IsinfFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-bfloat16` | 12.448 | torch-compile | 12.288 | 0.9871 |

### SmoothQuantFwdOp

Benchmark `benchmarks.ops.bench_smooth_quant`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-decode-bfloat16` | 2.592 | torch-compile | 2.560 | 0.9877 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-chunk-decodes-bfloat16` | 207.376 | fa3 | 205.105 | 0.9890 |

### IsfiniteFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-bfloat16` | 12.255 | torch-compile | 12.128 | 0.9896 |

### ClampFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `cnn-feat-channel-bounds-bfloat16` | 12.672 | torch-compile | 12.544 | 0.9899 |

