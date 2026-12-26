# Perf Tracker 2026-11-19

Nightly run [44342241159](https://github.com/tile-ai/TileOPs/actions/runs/44342241159), commit [`6500073cf`](https://github.com/tile-ai/TileOPs/commit/6500073cfea91f55e3aa9e503438dae39d292bf6), NVIDIA H200, CUDA 13.2, driver 580.178.04, torch 2.13.0+cu132, TileLang 0.1.12, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:5c574e21c3fe62d4da0592cb0d039b5221d37636003bfe82ad4eacd5461be934`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

**What was measured or compared changed since the previous nightly:**

- `vllm_l2_flush, 9 rows`: `None` -> `triton-read-2x-l2-held`
- `vllm_timing, 9 rows`: `None` -> `cupti`

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 15 of 207 |
| Rows behind | 33 of 2345 |
| By label | P0 3, P1 0, P2 3, P3 4, P4 5 |
| Failed rows | 0 |

Since nightly run [44226998638](https://github.com/tile-ai/TileOPs/actions/runs/44226998638):

- Newly behind: `EmbeddingFwdOp`, `LogicalAndFwdOp`, `RMSNormFwdOp`
- Caught up: `ClampFwdOp`, `SignFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P0 | 0.3828 | 4 of 34 | 2 |
| 2 | [KDAFwdOp](#kdafwdop) | linear_attention | P0 | 0.4101 | 1 of 59 | 2 |
| 3 | [MoEGroupedGEMMMXFP4FwdOp](#moegroupedgemmmxfp4fwdop) | moe | P0 | 0.4881 | 6 of 9 | 2 |
| 4 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P2 | 0.8059 | 3 of 14 | 3 |
| 5 | [RoPEFwdOp](#ropefwdop) | rope | P2 | 0.8118 | 2 of 7 | 5 |
| 6 | [LongRoPEFwdOp](#longropefwdop) | rope | P2 | 0.8723 | 2 of 4 | 4 |
| 7 | [ConcatFwdOp](#concatfwdop) | indexing | P3 | 0.9003 | 5 of 10 | 4 |
| 8 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P3 | 0.9114 | 1 of 66 | 2 |
| 9 | [GEMMW4A16FwdOp](#gemmw4a16fwdop) | gemm | P3 | 0.9238 | 2 of 57 | 5 |
| 10 | [RMSNormFwdOp](#rmsnormfwdop) | norm | P3 | 0.9394 | 1 of 40 | 1 |
| 11 | [EmbeddingFwdOp](#embeddingfwdop) | indexing | P4 | 0.9697 | 2 of 12 | 1 |
| 12 | [AvgPool1dFwdOp](#avgpool1dfwdop) | pool | P4 | 0.9819 | 1 of 4 | 4 |
| 13 | [ErfFwdOp](#erffwdop) | elementwise | P4 | 0.9848 | 1 of 5 | 2 |
| 14 | [LogicalAndFwdOp](#logicalandfwdop) | elementwise | P4 | 0.9857 | 1 of 18 | 1 |
| 15 | [IsinfFwdOp](#isinffwdop) | elementwise | P4 | 0.9884 | 1 of 5 | 2 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `glm-5.3-flash-router-pf-bfloat16-float32` | 83.427 | cublaslt-best | 31.937 | 0.3828 |
| `ds-v4-flash-comp-512-bfloat16-float32` | 56.610 | cublaslt-best | 51.346 | 0.9070 |
| `ds-v4-flash-router-pf-bfloat16-float32` | 29.457 | cublaslt-best | 29.026 | 0.9854 |
| `ds-v4-flash-comp-1024-bfloat16-float32` | 100.149 | cublaslt-best | 98.820 | 0.9867 |

### KDAFwdOp

Benchmark `benchmarks.ops.bench_kda`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `glm-5.3-flash-pf-pool-bfloat16` | 1385.390 | vllm-kimi | 568.190 | 0.4101 |

### MoEGroupedGEMMMXFP4FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_mxfp4`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-ep8-32k-up-float8_e8m0fnu` | 1404.400 | moe-grouped-gemm-fp8 | 685.547 | 0.4881 |
| `dsv4-ep8-32k-down-float8_e8m0fnu` | 701.546 | moe-grouped-gemm-fp8 | 342.533 | 0.4883 |
| `dsv4-ep8-4k-up-float8_e8m0fnu` | 249.779 | moe-grouped-gemm-fp8 | 153.922 | 0.6162 |
| `dsv4-ep8-4k-down-float8_e8m0fnu` | 129.570 | moe-grouped-gemm-fp8 | 81.937 | 0.6324 |
| `dsv4-dec-b256-up-float32` | 184.931 | moe-grouped-gemm-fp8 | 138.562 | 0.7493 |
| `dsv4-dec-b256-down-float8_e8m0fnu` | 75.842 | moe-grouped-gemm-fp8 | 73.905 | 0.9745 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-decode-bfloat16-float32-float32-int32` | 2.303 | torch-compile | 1.856 | 0.8059 |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.080 | flash-attn | 1.952 | 0.9385 |
| `llama3-8b-decode-bfloat16-float32-float32-int64` | 2.272 | torch-compile | 2.176 | 0.9577 |

### RoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `gptj-6b-prefill-float16-int64-float16` | 16.576 | vllm | 13.457 | 0.8118 |
| `gptj-6b-decode-b32-float16-int64-float16` | 2.656 | torch-compile | 2.336 | 0.8795 |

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
| `uneven-cols-bfloat16.float16.bfloat16` | 26.303 | torch-compile | 23.680 | 0.9003 |
| `qwen36-mtp-decode-4-bfloat16.bfloat16` | 1.216 | torch-compile | 1.120 | 0.9211 |
| `qwen36-mtp-draft-bfloat16.bfloat16` | 1.823 | torch-compile | 1.759 | 0.9649 |
| `uneven-cols-bfloat16.bfloat16.bfloat16` | 16.448 | torch-compile | 15.936 | 0.9689 |
| `uneven-rows-float16.float32.float16.float16` | 14.592 | torch-compile | 14.145 | 0.9693 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-vision-16k-bfloat16` | 3162.120 | fa3 | 2881.830 | 0.9114 |

### GEMMW4A16FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v3-q-b-tp8-b33-float16` | 6.720 | torch-dequantized-matmul | 6.208 | 0.9238 |
| `prefill-mlp-up-float16` | 98.624 | torch-dequantized-matmul | 97.440 | 0.9880 |

### RMSNormFwdOp

Benchmark `benchmarks.ops.bench_norm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-decode-bfloat16` | 2.112 | transformers | 1.984 | 0.9394 |

### EmbeddingFwdOp

Benchmark `benchmarks.ops.bench_embedding`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-prefill-int64-bfloat16` | 9.504 | torch-compile | 9.216 | 0.9697 |
| `dsv4-flash-tid2eid-int64-int64` | 2.016 | torch-compile | 1.984 | 0.9841 |

### AvgPool1dFwdOp

Benchmark `benchmarks.ops.bench_pool`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `audio-downsample-float32` | 4.399 | torch-compile | 4.320 | 0.9819 |

### ErfFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 31.585 | torch | 31.104 | 0.9848 |

### LogicalAndFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `linear-bias-float16` | 4.416 | torch-compile | 4.353 | 0.9857 |

### IsinfFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-bfloat16` | 12.448 | torch-compile | 12.304 | 0.9884 |

