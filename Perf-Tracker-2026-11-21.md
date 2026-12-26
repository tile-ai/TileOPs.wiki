# Perf Tracker 2026-11-21

Nightly run [44769039141](https://github.com/tile-ai/TileOPs/actions/runs/44769039141), commit [`2485b534e`](https://github.com/tile-ai/TileOPs/commit/2485b534ec2a8ed51a59a0eaaffbf37fb1ec5158), NVIDIA H200, CUDA 13.2, driver 580.178.04, torch 2.13.0+cu132, TileLang 0.1.12, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:5c574e21c3fe62d4da0592cb0d039b5221d37636003bfe82ad4eacd5461be934`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 11 of 212 |
| Rows behind | 27 of 2391 |
| By label | P0 0, P1 1, P2 4, P3 1, P4 5 |
| Failed rows | 0 |

Since nightly run [44561107027](https://github.com/tile-ai/TileOPs/actions/runs/44561107027):

- Newly behind: none
- Caught up: `DSAPagedFwdOp`, `GEMMW4A16FwdOp`, `IsinfFwdOp`, `KDAFwdOp`, `RMSNormFwdOp`, `SignFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [MoEGroupedGEMMMXFP4FwdOp](#moegroupedgemmmxfp4fwdop) | moe | P1 | 0.5424 | 6 of 9 | 4 |
| 2 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P2 | 0.8169 | 3 of 14 | 5 |
| 3 | [RoPEFwdOp](#ropefwdop) | rope | P2 | 0.8557 | 1 of 7 | 7 |
| 4 | [LongRoPEFwdOp](#longropefwdop) | rope | P2 | 0.8723 | 2 of 4 | 6 |
| 5 | [FusedTopKFwdOp](#fusedtopkfwdop) | moe | P2 | 0.8938 | 1 of 23 | 2 |
| 6 | [ConcatFwdOp](#concatfwdop) | indexing | P3 | 0.9008 | 5 of 10 | 6 |
| 7 | [EmbeddingFwdOp](#embeddingfwdop) | indexing | P4 | 0.9631 | 2 of 12 | 3 |
| 8 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9757 | 4 of 34 | 4 |
| 9 | [AvgPool1dFwdOp](#avgpool1dfwdop) | pool | P4 | 0.9785 | 1 of 4 | 6 |
| 10 | [ErfFwdOp](#erffwdop) | elementwise | P4 | 0.9848 | 1 of 5 | 4 |
| 11 | [LogicalAndFwdOp](#logicalandfwdop) | elementwise | P4 | 0.9856 | 1 of 18 | 3 |

## Rows behind

### MoEGroupedGEMMMXFP4FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_mxfp4`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-ep8-32k-down-float8_e8m0fnu` | 631.051 | moe-grouped-gemm-fp8 | 342.311 | 0.5424 |
| `dsv4-ep8-32k-up-float8_e8m0fnu` | 1193.510 | moe-grouped-gemm-fp8 | 690.592 | 0.5786 |
| `dsv4-ep8-4k-down-float8_e8m0fnu` | 114.328 | moe-grouped-gemm-fp8 | 81.942 | 0.7167 |
| `dsv4-ep8-4k-up-float8_e8m0fnu` | 210.160 | moe-grouped-gemm-fp8 | 154.300 | 0.7342 |
| `dsv4-dec-b256-up-float32` | 184.912 | moe-grouped-gemm-fp8 | 138.428 | 0.7486 |
| `dsv4-dec-b256-down-float8_e8m0fnu` | 75.623 | moe-grouped-gemm-fp8 | 73.798 | 0.9759 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-decode-bfloat16-float32-float32-int32` | 2.272 | torch-compile | 1.856 | 0.8169 |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.080 | flash-attn | 1.952 | 0.9385 |
| `llama3-8b-decode-bfloat16-float32-float32-int64` | 2.272 | torch-compile | 2.176 | 0.9577 |

### RoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `gptj-6b-prefill-float16-int64-float16` | 15.742 | vllm | 13.471 | 0.8557 |

### LongRoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `phi3-128k-decode-f32-float32-int64-int32-float32` | 3.008 | torch-compile | 2.624 | 0.8723 |
| `phi3-mini-128k-decode-bfloat16-int64-int64-bfloat16` | 2.496 | torch-compile | 2.368 | 0.9487 |

### FusedTopKFwdOp

Benchmark `benchmarks.ops.bench_fused_topk`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-t32768-float32` | 56.321 | vllm | 50.337 | 0.8938 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `uneven-cols-bfloat16.float16.bfloat16` | 26.288 | torch-compile | 23.680 | 0.9008 |
| `qwen36-mtp-decode-4-bfloat16.bfloat16` | 1.216 | torch-compile | 1.120 | 0.9211 |
| `qwen36-mtp-draft-bfloat16.bfloat16` | 1.823 | torch-compile | 1.760 | 0.9654 |
| `uneven-cols-bfloat16.bfloat16.bfloat16` | 16.480 | torch-compile | 15.936 | 0.9670 |
| `uneven-rows-float16.float32.float16.float16` | 14.624 | torch-compile | 14.176 | 0.9694 |

### EmbeddingFwdOp

Benchmark `benchmarks.ops.bench_embedding`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-prefill-int64-bfloat16` | 9.536 | torch-compile | 9.184 | 0.9631 |
| `dsv4-flash-tid2eid-int64-int64` | 2.015 | torch-compile | 1.985 | 0.9851 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.696 | cublaslt-best | 51.416 | 0.9757 |
| `glm-5.3-flash-router-pf-bfloat16-float32` | 32.476 | cublaslt-best | 31.869 | 0.9813 |
| `ds-v4-flash-comp-1024-bfloat16-float32` | 100.240 | cublaslt-best | 99.088 | 0.9885 |
| `ds-v4-flash-router-pf-bfloat16-float32` | 29.403 | cublaslt-best | 29.083 | 0.9891 |

### AvgPool1dFwdOp

Benchmark `benchmarks.ops.bench_pool`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `audio-downsample-float32` | 4.415 | torch-compile | 4.320 | 0.9785 |

### ErfFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 31.585 | torch | 31.104 | 0.9848 |

### LogicalAndFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `linear-bias-bfloat16` | 4.416 | torch-compile | 4.353 | 0.9856 |

