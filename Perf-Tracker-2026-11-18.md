# Perf Tracker 2026-11-18

Nightly run [44226998638](https://github.com/tile-ai/TileOPs/actions/runs/44226998638), commit [`6626acd0f`](https://github.com/tile-ai/TileOPs/commit/6626acd0f887f45c88a2dbdc7b8dc6e42db13f3a), NVIDIA H200, CUDA 13.2, driver 580.178.04, torch 2.13.0+cu132, TileLang 0.1.12, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:5c574e21c3fe62d4da0592cb0d039b5221d37636003bfe82ad4eacd5461be934`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

**What was measured or compared changed since the previous nightly:**

- `baseline_l2_flush, 216 rows`: `None` -> `triton-read-2x-l2-drained`
- `baseline_l2_flush, 1353 rows`: `None` -> `triton-read-2x-l2-held`
- `baseline_timing, 1569 rows`: `None` -> `cupti`
- `cublaslt-best_l2_flush, 30 rows`: `None` -> `triton-read-2x-l2-held`
- `cublaslt-best_timing, 30 rows`: `None` -> `cupti`
- `deepgemm_l2_flush, 109 rows`: `None` -> `triton-read-2x-l2-held`
- `deepgemm_timing, 109 rows`: `None` -> `cupti`
- `deepspeed_l2_flush, 8 rows`: `None` -> `triton-read-2x-l2-held`
- `deepspeed_timing, 8 rows`: `None` -> `cupti`
- `fa3_l2_flush, 170 rows`: `None` -> `triton-read-2x-l2-held`
- `fa3_timing, 170 rows`: `None` -> `cupti`
- `fast-hadamard-transform_l2_flush, 7 rows`: `None` -> `triton-read-2x-l2-held`
- `fast-hadamard-transform_timing, 7 rows`: `None` -> `cupti`
- `fla_l2_flush, 49 rows`: `None` -> `triton-read-2x-l2-drained`
- `fla_l2_flush, 160 rows`: `None` -> `triton-read-2x-l2-held`
- `fla_timing, 209 rows`: `None` -> `cupti`
- `flaggems_l2_flush, 69 rows`: `None` -> `triton-read-2x-l2-held`
- `flaggems_timing, 69 rows`: `None` -> `cupti`
- `flash-attn_l2_flush, 7 rows`: `None` -> `triton-read-2x-l2-held`
- `flash-attn_timing, 7 rows`: `None` -> `cupti`
- `flashinfer-cutlass_l2_flush, 54 rows`: `None` -> `triton-read-2x-l2-held`
- `flashinfer-cutlass_timing, 54 rows`: `None` -> `cupti`
- `flashinfer-decode_l2_flush, 11 rows`: `None` -> `triton-read-2x-l2-held`
- `flashinfer-decode_timing, 11 rows`: `None` -> `cupti`
- `flashinfer-fp8-blockscale-sm90_l2_flush, 23 rows`: `None` -> `triton-read-2x-l2-held`
- `flashinfer-fp8-blockscale-sm90_timing, 23 rows`: `None` -> `cupti`
- `flashinfer-native_l2_flush, 5 rows`: `None` -> `triton-read-2x-l2-held`
- `flashinfer-native_timing, 5 rows`: `None` -> `cupti`
- `flashinfer-paged-sink_l2_flush, 6 rows`: `None` -> `triton-read-2x-l2-held`
- `flashinfer-paged-sink_timing, 6 rows`: `None` -> `cupti`
- `flashinfer-segment-mlp_l2_flush, 8 rows`: `None` -> `triton-read-2x-l2-held`
- `flashinfer-segment-mlp_timing, 8 rows`: `None` -> `cupti`
- `flashinfer_l2_flush, 337 rows`: `None` -> `triton-read-2x-l2-held`
- `flashinfer_timing, 337 rows`: `None` -> `cupti`
- `flashmla_l2_flush, 49 rows`: `None` -> `triton-read-2x-l2-held`
- `flashmla_timing, 49 rows`: `None` -> `cupti`
- `hadacore_l2_flush, 6 rows`: `None` -> `triton-read-2x-l2-held`
- `hadacore_timing, 6 rows`: `None` -> `cupti`
- `mamba_l2_flush, 9 rows`: `None` -> `triton-read-2x-l2-held`
- `mamba_timing, 9 rows`: `None` -> `cupti`
- `quack_l2_flush, 111 rows`: `None` -> `triton-read-2x-l2-held`
- `quack_timing, 111 rows`: `None` -> `cupti`
- `staged_l2_flush, 8 rows`: `None` -> `triton-read-2x-l2-held`
- `staged_timing, 8 rows`: `None` -> `cupti`
- `tileops_l2_flush, 1571 rows`: `None` -> `triton-read-2x-l2-held`
- `tileops_timing, 1571 rows`: `None` -> `cupti`
- `torch-compile_l2_flush, 1 rows`: `None` -> `triton-read-2x-l2-drained`
- `torch-compile_l2_flush, 822 rows`: `None` -> `triton-read-2x-l2-held`
- `torch-compile_timing, 823 rows`: `None` -> `cupti`
- `torch-cublas_l2_flush, 40 rows`: `None` -> `triton-read-2x-l2-held`
- `torch-cublas_timing, 40 rows`: `None` -> `cupti`
- `torch-cufft_l2_flush, 10 rows`: `None` -> `triton-read-2x-l2-held`
- `torch-cufft_timing, 10 rows`: `None` -> `cupti`
- `torch-fp32-ref_l2_flush, 50 rows`: `None` -> `triton-read-2x-l2-held`
- `torch-fp32-ref_timing, 50 rows`: `None` -> `cupti`
- `torch-gather_l2_flush, 1 rows`: `None` -> `triton-read-2x-l2-held`
- `torch-gather_timing, 1 rows`: `None` -> `cupti`
- `torch-grouped-mm_l2_flush, 5 rows`: `None` -> `triton-read-2x-l2-drained`
- `torch-grouped-mm_l2_flush, 21 rows`: `None` -> `triton-read-2x-l2-held`
- `torch-grouped-mm_timing, 26 rows`: `None` -> `cupti`
- `torch-ref_l2_flush, 169 rows`: `None` -> `triton-read-2x-l2-drained`
- `torch-ref_l2_flush, 227 rows`: `None` -> `triton-read-2x-l2-held`
- `torch-ref_timing, 396 rows`: `None` -> `cupti`
- `torch-scaled-mm_l2_flush, 11 rows`: `None` -> `triton-read-2x-l2-held`
- `torch-scaled-mm_timing, 11 rows`: `None` -> `cupti`
- `torch-sdpa_l2_flush, 2 rows`: `None` -> `triton-read-2x-l2-held`
- `torch-sdpa_timing, 2 rows`: `None` -> `cupti`
- `torch_l2_flush, 11 rows`: `None` -> `triton-read-2x-l2-drained`
- `torch_l2_flush, 590 rows`: `None` -> `triton-read-2x-l2-held`
- `torch_timing, 601 rows`: `None` -> `cupti`
- `transformers_l2_flush, 12 rows`: `None` -> `triton-read-2x-l2-held`
- `transformers_timing, 12 rows`: `None` -> `cupti`
- `triton_l2_flush, 12 rows`: `None` -> `triton-read-2x-l2-held`
- `triton_timing, 12 rows`: `None` -> `cupti`
- `vllm-cp-gather_l2_flush, 5 rows`: `None` -> `triton-read-2x-l2-held`
- `vllm-cp-gather_timing, 5 rows`: `None` -> `cupti`
- `vllm-cuda_l2_flush, 8 rows`: `None` -> `triton-read-2x-l2-held`
- `vllm-cuda_timing, 8 rows`: `None` -> `cupti`
- `vllm-kimi_l2_flush, 2 rows`: `None` -> `triton-read-2x-l2-held`
- `vllm-kimi_timing, 2 rows`: `None` -> `cupti`
- `vllm-mtp_l2_flush, 2 rows`: `None` -> `triton-read-2x-l2-held`
- `vllm-mtp_timing, 2 rows`: `None` -> `cupti`
- `vllm-native_l2_flush, 5 rows`: `None` -> `triton-read-2x-l2-held`
- `vllm-native_timing, 5 rows`: `None` -> `cupti`
- `vllm-triton_l2_flush, 19 rows`: `None` -> `triton-read-2x-l2-held`
- `vllm-triton_timing, 19 rows`: `None` -> `cupti`
- `vllm_l2_flush, 256 rows`: `None` -> `triton-read-2x-l2-held`
- `vllm_timing, 256 rows`: `None` -> `cupti`

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 14 of 208 |
| Rows behind | 30 of 2330 |
| By label | P0 3, P1 0, P2 3, P3 3, P4 5 |
| Failed rows | 0 |

Since nightly run [44132191906](https://github.com/tile-ai/TileOPs/actions/runs/44132191906):

- Newly behind: `ClampFwdOp`, `ErfFwdOp`, `GEMMFwdOp`, `GQAVarlenFwdOp`, `IsinfFwdOp`, `KDAFwdOp`, `MoEGroupedGEMMMXFP4FwdOp`, `SignFwdOp`
- Caught up: `GEMMW4A8FwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P0 | 0.3815 | 3 of 34 | 1 |
| 2 | [KDAFwdOp](#kdafwdop) | linear_attention | P0 | 0.4088 | 1 of 59 | 1 |
| 3 | [MoEGroupedGEMMMXFP4FwdOp](#moegroupedgemmmxfp4fwdop) | moe | P0 | 0.4877 | 6 of 9 | 1 |
| 4 | [RoPEFwdOp](#ropefwdop) | rope | P2 | 0.8162 | 2 of 7 | 4 |
| 5 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P2 | 0.8165 | 3 of 14 | 2 |
| 6 | [LongRoPEFwdOp](#longropefwdop) | rope | P2 | 0.8723 | 2 of 4 | 3 |
| 7 | [ConcatFwdOp](#concatfwdop) | indexing | P3 | 0.9020 | 5 of 10 | 3 |
| 8 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P3 | 0.9110 | 1 of 66 | 1 |
| 9 | [GEMMW4A16FwdOp](#gemmw4a16fwdop) | gemm | P3 | 0.9282 | 2 of 57 | 4 |
| 10 | [AvgPool1dFwdOp](#avgpool1dfwdop) | pool | P4 | 0.9786 | 1 of 4 | 3 |
| 11 | [ErfFwdOp](#erffwdop) | elementwise | P4 | 0.9834 | 1 of 5 | 1 |
| 12 | [IsinfFwdOp](#isinffwdop) | elementwise | P4 | 0.9871 | 1 of 5 | 1 |
| 13 | [ClampFwdOp](#clampfwdop) | elementwise | P4 | 0.9886 | 1 of 25 | 1 |
| 14 | [SignFwdOp](#signfwdop) | elementwise | P4 | 0.9888 | 1 of 5 | 1 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `glm-5.3-flash-router-pf-bfloat16-float32` | 83.549 | cublaslt-best | 31.871 | 0.3815 |
| `ds-v4-flash-comp-512-bfloat16-float32` | 56.862 | cublaslt-best | 51.230 | 0.9010 |
| `ds-v4-flash-router-pf-bfloat16-float32` | 29.343 | cublaslt-best | 29.023 | 0.9891 |

### KDAFwdOp

Benchmark `benchmarks.ops.bench_kda`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `glm-5.3-flash-pf-pool-bfloat16` | 1392.160 | vllm-kimi | 569.145 | 0.4088 |

### MoEGroupedGEMMMXFP4FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_mxfp4`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-ep8-32k-down-float8_e8m0fnu` | 703.256 | moe-grouped-gemm-fp8 | 343.012 | 0.4877 |
| `dsv4-ep8-32k-up-float8_e8m0fnu` | 1404.210 | moe-grouped-gemm-fp8 | 689.431 | 0.4910 |
| `dsv4-ep8-4k-up-float8_e8m0fnu` | 249.155 | moe-grouped-gemm-fp8 | 153.906 | 0.6177 |
| `dsv4-ep8-4k-down-float8_e8m0fnu` | 129.761 | moe-grouped-gemm-fp8 | 81.953 | 0.6316 |
| `dsv4-dec-b256-up-float32` | 184.899 | moe-grouped-gemm-fp8 | 138.466 | 0.7489 |
| `dsv4-dec-b256-down-float8_e8m0fnu` | 75.552 | moe-grouped-gemm-fp8 | 73.873 | 0.9778 |

### RoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `gptj-6b-prefill-float16-int64-float16` | 16.544 | vllm | 13.503 | 0.8162 |
| `gptj-6b-decode-b32-float16-int64-float16` | 2.656 | torch-compile | 2.336 | 0.8795 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-decode-bfloat16-float32-float32-int32` | 2.273 | torch-compile | 1.856 | 0.8165 |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.080 | flash-attn | 1.952 | 0.9385 |
| `llama3-8b-decode-bfloat16-float32-float32-int64` | 2.303 | torch-compile | 2.176 | 0.9449 |

### LongRoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `phi3-128k-decode-f32-float32-int64-int32-float32` | 3.008 | torch-compile | 2.624 | 0.8723 |
| `phi3-mini-128k-decode-bfloat16-int64-int64-bfloat16` | 2.496 | torch-compile | 2.368 | 0.9487 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `uneven-cols-bfloat16.float16.bfloat16` | 26.287 | torch-compile | 23.712 | 0.9020 |
| `qwen36-mtp-decode-4-bfloat16.bfloat16` | 1.216 | torch-compile | 1.120 | 0.9211 |
| `qwen36-mtp-draft-bfloat16.bfloat16` | 1.793 | torch-compile | 1.728 | 0.9637 |
| `uneven-cols-bfloat16.bfloat16.bfloat16` | 16.416 | torch-compile | 15.904 | 0.9688 |
| `uneven-rows-float16.float32.float16.float16` | 14.607 | torch-compile | 14.175 | 0.9704 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-vision-16k-bfloat16` | 3162.910 | fa3 | 2881.430 | 0.9110 |

### GEMMW4A16FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v3-q-b-tp8-b33-float16` | 6.689 | torch-dequantized-matmul | 6.209 | 0.9282 |
| `prefill-mlp-up-float16` | 98.693 | torch-dequantized-matmul | 97.000 | 0.9828 |

### AvgPool1dFwdOp

Benchmark `benchmarks.ops.bench_pool`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `audio-downsample-float32` | 4.415 | torch-compile | 4.321 | 0.9786 |

### ErfFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 31.712 | torch | 31.184 | 0.9834 |

### IsinfFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-bfloat16` | 12.448 | torch-compile | 12.288 | 0.9871 |

### ClampFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-max-only-float32` | 44.801 | torch-compile | 44.289 | 0.9886 |

### SignFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `256M-bfloat16` | 255.265 | torch-compile | 252.416 | 0.9888 |

