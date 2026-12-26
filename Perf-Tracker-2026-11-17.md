# Perf Tracker 2026-11-17

Nightly run [44029082887](https://github.com/tile-ai/TileOPs/actions/runs/44029082887), commit [`c1f39c805`](https://github.com/tile-ai/TileOPs/commit/c1f39c805736a2262e3f9c43a0a83a9ace5640ca), NVIDIA H200, CUDA 13.2, driver 580.178.04, torch 2.13.0+cu132, TileLang 0.1.12, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:5c574e21c3fe62d4da0592cb0d039b5221d37636003bfe82ad4eacd5461be934`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 15 of 207 |
| Rows behind | 29 of 2295 |
| By label | P0 1, P1 1, P2 4, P3 2, P4 7 |
| Failed rows | 0 |

Since nightly run [43978222167](https://github.com/tile-ai/TileOPs/actions/runs/43978222167):

- Newly behind: `AvgPool1dFwdOp`, `ClampFwdOp`, `ConcatFwdOp`, `GQAVarlenFwdOp`, `INT8DequantPerTensorFwdOp`, `LogicalAndFwdOp`, `LongRoPEFwdOp`, `MLAKVCacheWriteFwdOp`
- Caught up: none
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFP8FwdOp](#gemmfp8fwdop) | gemm | P0 | 0.4578 | 9 of 50 | 2 |
| 2 | [RoPEFwdOp](#ropefwdop) | rope | P1 | 0.7381 | 2 of 7 | 2 |
| 3 | [MLAKVCacheWriteFwdOp](#mlakvcachewritefwdop) | attention | P2 | 0.8074 | 1 of 10 | 1 |
| 4 | [GEMMW4A16FwdOp](#gemmw4a16fwdop) | gemm | P2 | 0.8547 | 3 of 57 | 2 |
| 5 | [LongRoPEFwdOp](#longropefwdop) | rope | P2 | 0.8723 | 2 of 4 | 1 |
| 6 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P2 | 0.8835 | 1 of 111 | 2 |
| 7 | [ConcatFwdOp](#concatfwdop) | indexing | P3 | 0.9014 | 3 of 10 | 1 |
| 8 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P3 | 0.9105 | 1 of 66 | 1 |
| 9 | [ErfFwdOp](#erffwdop) | elementwise | P4 | 0.9849 | 1 of 5 | 2 |
| 10 | [AvgPool1dFwdOp](#avgpool1dfwdop) | pool | P4 | 0.9854 | 1 of 4 | 1 |
| 11 | [LogicalAndFwdOp](#logicalandfwdop) | elementwise | P4 | 0.9856 | 1 of 18 | 1 |
| 12 | [INT8DequantPerTensorFwdOp](#int8dequantpertensorfwdop) | quantization | P4 | 0.9865 | 1 of 7 | 1 |
| 13 | [SignFwdOp](#signfwdop) | elementwise | P4 | 0.9887 | 1 of 5 | 2 |
| 14 | [ClampFwdOp](#clampfwdop) | elementwise | P4 | 0.9896 | 1 of 25 | 1 |
| 15 | [IsinfFwdOp](#isinffwdop) | elementwise | P4 | 0.9897 | 1 of 5 | 2 |

## Rows behind

### GEMMFP8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-qkv-b16-float8_e4m3fn-bfloat16` | 52.000 | torch-scaled-mm | 23.808 | 0.4578 |
| `qwen3-32b-qkv-b16-float8_e4m3fn-bfloat16` | 38.064 | flashinfer-fp8-blockscale-sm90 | 19.009 | 0.4994 |
| `qwen3-8b-qkv-b8-float8_e4m3fn-bfloat16` | 19.200 | flashinfer-fp8-blockscale-sm90 | 12.400 | 0.6459 |
| `qwen3-8b-gate-up-b8-float8_e4m3fn-bfloat16` | 41.440 | deepgemm | 29.248 | 0.7058 |
| `llama-70b-qkv-tp8-b16-float8_e4m3fn-bfloat16` | 11.776 | torch-scaled-mm | 8.353 | 0.7093 |
| `qwen3-32b-qkv-b8-float8_e4m3fn-bfloat16` | 24.224 | flashinfer-fp8-blockscale-sm90 | 19.232 | 0.7939 |
| `llama-8b-qkv-b16-float8_e4m3fn-bfloat16` | 11.952 | torch-scaled-mm | 9.632 | 0.8059 |
| `qwen3-8b-o-b16-float8_e4m3fn-bfloat16` | 14.080 | flashinfer-fp8-blockscale-sm90 | 11.568 | 0.8216 |
| `qwen3-8b-down-b8-float8_e4m3fn-bfloat16` | 26.352 | flashinfer-fp8-blockscale-sm90 | 22.335 | 0.8476 |

### RoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `gptj-6b-prefill-float16-int64-float16` | 18.208 | vllm | 13.440 | 0.7381 |
| `gptj-6b-decode-b32-float16-int64-float16` | 2.688 | torch-compile | 2.336 | 0.8690 |

### MLAKVCacheWriteFwdOp

Benchmark `benchmarks.ops.bench_mla_cache_write`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-decode-bfloat16-bfloat16` | 3.329 | vllm | 2.688 | 0.8074 |

### GEMMW4A16FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v3-q-b-tp8-b33-float16` | 7.263 | torch-dequantized-matmul | 6.208 | 0.8547 |
| `ds-v3-q-b-tp8-b32-float16` | 6.209 | torch-dequantized-matmul | 6.080 | 0.9792 |
| `prefill-mlp-up-float16` | 98.784 | torch-dequantized-matmul | 97.088 | 0.9828 |

### LongRoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `phi3-128k-decode-f32-float32-int64-int32-float32` | 3.008 | torch-compile | 2.624 | 0.8723 |
| `phi3-mini-128k-decode-bfloat16-int64-int64-bfloat16` | 2.496 | torch-compile | 2.368 | 0.9487 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-down-tp8-b32` | 11.808 | vllm | 10.432 | 0.8835 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `uneven-cols-bfloat16.float16.bfloat16` | 26.304 | torch-compile | 23.711 | 0.9014 |
| `uneven-cols-bfloat16.bfloat16.bfloat16` | 16.416 | torch-compile | 15.936 | 0.9708 |
| `uneven-rows-float16.float32.float16.float16` | 14.560 | torch-compile | 14.144 | 0.9714 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-vision-16k-bfloat16` | 3162.080 | fa3 | 2878.960 | 0.9105 |

### ErfFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 31.664 | torch | 31.184 | 0.9849 |

### AvgPool1dFwdOp

Benchmark `benchmarks.ops.bench_pool`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `audio-downsample-float32` | 4.384 | torch-compile | 4.320 | 0.9854 |

### LogicalAndFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `linear-bias-bfloat16` | 4.416 | torch-compile | 4.353 | 0.9856 |

### INT8DequantPerTensorFwdOp

Benchmark `benchmarks.ops.bench_int8_dequant`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3-32b-prefill-float32` | 52.063 | torch-compile | 51.360 | 0.9865 |

### SignFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `256M-bfloat16` | 255.280 | torch-compile | 252.401 | 0.9887 |

### ClampFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-number-float32` | 30.784 | torch-compile | 30.464 | 0.9896 |

### IsinfFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-bfloat16` | 12.416 | torch-compile | 12.288 | 0.9897 |

