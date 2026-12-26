# Perf Tracker 2026-11-20

Nightly run [44561107027](https://github.com/tile-ai/TileOPs/actions/runs/44561107027), commit [`b56ba82fe`](https://github.com/tile-ai/TileOPs/commit/b56ba82fe7d4d45e4e4bf6b1b212903279e50656), NVIDIA H200, CUDA 13.2, driver 580.178.04, torch 2.13.0+cu132, TileLang 0.1.12, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:5c574e21c3fe62d4da0592cb0d039b5221d37636003bfe82ad4eacd5461be934`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 17 of 212 |
| Rows behind | 35 of 2391 |
| By label | P0 0, P1 2, P2 5, P3 2, P4 8 |
| Failed rows | 0 |

Since nightly run [44342241159](https://github.com/tile-ai/TileOPs/actions/runs/44342241159):

- Newly behind: `DSAPagedFwdOp`, `FusedTopKFwdOp`, `SignFwdOp`
- Caught up: `GQAVarlenFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [MoEGroupedGEMMMXFP4FwdOp](#moegroupedgemmmxfp4fwdop) | moe | P1 | 0.5167 | 6 of 9 | 3 |
| 2 | [KDAFwdOp](#kdafwdop) | linear_attention | P1 | 0.6937 | 1 of 59 | 3 |
| 3 | [RoPEFwdOp](#ropefwdop) | rope | P2 | 0.8112 | 1 of 7 | 6 |
| 4 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P2 | 0.8112 | 3 of 14 | 4 |
| 5 | [DSAPagedFwdOp](#dsapagedfwdop) | attention | P2 | 0.8170 | 3 of 8 | 1 |
| 6 | [LongRoPEFwdOp](#longropefwdop) | rope | P2 | 0.8721 | 2 of 4 | 5 |
| 7 | [FusedTopKFwdOp](#fusedtopkfwdop) | moe | P2 | 0.8955 | 1 of 23 | 1 |
| 8 | [ConcatFwdOp](#concatfwdop) | indexing | P3 | 0.9002 | 5 of 10 | 5 |
| 9 | [RMSNormFwdOp](#rmsnormfwdop) | norm | P3 | 0.9394 | 1 of 40 | 2 |
| 10 | [EmbeddingFwdOp](#embeddingfwdop) | indexing | P4 | 0.9631 | 2 of 12 | 2 |
| 11 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9737 | 4 of 34 | 3 |
| 12 | [GEMMW4A16FwdOp](#gemmw4a16fwdop) | gemm | P4 | 0.9826 | 1 of 57 | 6 |
| 13 | [AvgPool1dFwdOp](#avgpool1dfwdop) | pool | P4 | 0.9854 | 1 of 4 | 5 |
| 14 | [LogicalAndFwdOp](#logicalandfwdop) | elementwise | P4 | 0.9855 | 1 of 18 | 2 |
| 15 | [ErfFwdOp](#erffwdop) | elementwise | P4 | 0.9858 | 1 of 5 | 3 |
| 16 | [SignFwdOp](#signfwdop) | elementwise | P4 | 0.9885 | 1 of 5 | 1 |
| 17 | [IsinfFwdOp](#isinffwdop) | elementwise | P4 | 0.9898 | 1 of 5 | 3 |

## Rows behind

### MoEGroupedGEMMMXFP4FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_mxfp4`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-ep8-32k-down-float8_e8m0fnu` | 664.449 | moe-grouped-gemm-fp8 | 343.296 | 0.5167 |
| `dsv4-ep8-32k-up-float8_e8m0fnu` | 1275.070 | moe-grouped-gemm-fp8 | 689.072 | 0.5404 |
| `dsv4-ep8-4k-down-float8_e8m0fnu` | 120.256 | moe-grouped-gemm-fp8 | 81.904 | 0.6811 |
| `dsv4-ep8-4k-up-float8_e8m0fnu` | 223.969 | moe-grouped-gemm-fp8 | 154.160 | 0.6883 |
| `dsv4-dec-b256-up-float32` | 184.753 | moe-grouped-gemm-fp8 | 138.720 | 0.7508 |
| `dsv4-dec-b256-down-float8_e8m0fnu` | 75.664 | moe-grouped-gemm-fp8 | 73.968 | 0.9776 |

### KDAFwdOp

Benchmark `benchmarks.ops.bench_kda`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `glm-5.3-flash-pf-pool-bfloat16` | 819.478 | vllm-kimi | 568.442 | 0.6937 |

### RoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `gptj-6b-prefill-float16-int64-float16` | 16.608 | vllm | 13.472 | 0.8112 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-decode-bfloat16-float32-float32-int32` | 2.288 | torch-compile | 1.856 | 0.8112 |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.080 | flash-attn | 1.952 | 0.9385 |
| `llama3-8b-decode-bfloat16-float32-float32-int64` | 2.272 | torch-compile | 2.176 | 0.9577 |

### DSAPagedFwdOp

Benchmark `benchmarks.ops.bench_dsa_paged`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-hca-b64-bfloat16` | 24.480 | flashmla | 20.000 | 0.8170 |
| `dsv4-flash-csa-b64-bfloat16` | 32.992 | flashmla | 28.241 | 0.8560 |
| `dsv4-flash-csa-mtp-bfloat16` | 27.264 | flashmla | 26.624 | 0.9765 |

### LongRoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `phi3-128k-decode-f32-float32-int64-int32-float32` | 3.009 | torch-compile | 2.624 | 0.8721 |
| `phi3-mini-128k-decode-bfloat16-int64-int64-bfloat16` | 2.497 | torch-compile | 2.368 | 0.9483 |

### FusedTopKFwdOp

Benchmark `benchmarks.ops.bench_fused_topk`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-t32768-float32` | 56.352 | vllm | 50.464 | 0.8955 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `uneven-cols-bfloat16.float16.bfloat16` | 26.305 | torch-compile | 23.680 | 0.9002 |
| `qwen36-mtp-decode-4-bfloat16.bfloat16` | 1.216 | torch-compile | 1.120 | 0.9211 |
| `qwen36-mtp-draft-bfloat16.bfloat16` | 1.824 | torch-compile | 1.759 | 0.9644 |
| `uneven-rows-float16.float32.float16.float16` | 14.624 | torch-compile | 14.145 | 0.9672 |
| `uneven-cols-bfloat16.bfloat16.bfloat16` | 16.416 | torch-compile | 15.936 | 0.9708 |

### RMSNormFwdOp

Benchmark `benchmarks.ops.bench_norm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-decode-bfloat16` | 2.112 | transformers | 1.984 | 0.9394 |

### EmbeddingFwdOp

Benchmark `benchmarks.ops.bench_embedding`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-prefill-int64-bfloat16` | 9.536 | torch-compile | 9.184 | 0.9631 |
| `dsv4-flash-tid2eid-int64-int64` | 2.016 | torch-compile | 1.984 | 0.9841 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.817 | cublaslt-best | 51.425 | 0.9737 |
| `glm-5.3-flash-router-pf-bfloat16-float32` | 32.544 | cublaslt-best | 31.872 | 0.9794 |
| `ds-v4-flash-router-pf-bfloat16-float32` | 29.456 | cublaslt-best | 29.089 | 0.9875 |
| `ds-v4-flash-comp-1024-bfloat16-float32` | 99.905 | cublaslt-best | 98.769 | 0.9886 |

### GEMMW4A16FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `prefill-mlp-up-float16` | 98.532 | torch-dequantized-matmul | 96.821 | 0.9826 |

### AvgPool1dFwdOp

Benchmark `benchmarks.ops.bench_pool`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `audio-downsample-float32` | 4.385 | torch-compile | 4.321 | 0.9854 |

### LogicalAndFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `linear-bias-float16` | 4.416 | torch-compile | 4.352 | 0.9855 |

### ErfFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 31.520 | torch | 31.072 | 0.9858 |

### SignFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `256M-bfloat16` | 255.423 | torch-compile | 252.495 | 0.9885 |

### IsinfFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-bfloat16` | 12.447 | torch-compile | 12.320 | 0.9898 |

