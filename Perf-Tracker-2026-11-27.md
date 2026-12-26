# Perf Tracker 2026-11-27

Nightly run [45980033534](https://github.com/tile-ai/TileOPs/actions/runs/45980033534), commit [`2c8775c0c`](https://github.com/tile-ai/TileOPs/commit/2c8775c0c01847331fb3a151c9b9ef3bd720e817), NVIDIA H200, CUDA 13.2, driver 580.178.04, torch 2.14.0+cu132, TileLang 0.1.15, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:880389f021af563ed683f3b10199ee696bc471ea0a23abfe040c15922f9adbdd`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 11 of 212 |
| Rows behind | 27 of 1976 |
| By label | P0 0, P1 2, P2 1, P3 0, P4 8 |
| Failed rows | 0 |

Since nightly run [45914449720](https://github.com/tile-ai/TileOPs/actions/runs/45914449720):

- Newly behind: none
- Caught up: `BitwiseXorFwdOp`, `EmbeddingFwdOp`, `WhereFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [TopPMaskFwdOp](#toppmaskfwdop) | sampling | P1 | 0.5143 | 2 of 9 | 6 |
| 2 | [MoEGroupedGEMMMXFP4FwdOp](#moegroupedgemmmxfp4fwdop) | moe | P1 | 0.5830 | 7 of 11 | 12 |
| 3 | [RoPEFwdOp](#ropefwdop) | rope | P2 | 0.8505 | 1 of 7 | 15 |
| 4 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P4 | 0.9597 | 5 of 111 | 7 |
| 5 | [GDNFwdOp](#gdnfwdop) | linear_attention | P4 | 0.9619 | 2 of 75 | 7 |
| 6 | [ConcatFwdOp](#concatfwdop) | indexing | P4 | 0.9672 | 3 of 10 | 14 |
| 7 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9683 | 3 of 13 | 13 |
| 8 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9721 | 1 of 32 | 12 |
| 9 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9728 | 1 of 44 | 7 |
| 10 | [FP8QuantPerTokenGroupFwdOp](#fp8quantpertokengroupfwdop) | quantization | P4 | 0.9833 | 1 of 14 | 7 |
| 11 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P4 | 0.9860 | 1 of 37 | 3 |

## Rows behind

### TopPMaskFwdOp

Benchmark `benchmarks.ops.bench_top_p_mask`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-b1-float32` | 14.560 | vllm | 7.488 | 0.5143 |
| `llama-8b-b1-bfloat16` | 9.887 | vllm | 9.664 | 0.9774 |

### MoEGroupedGEMMMXFP4FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_mxfp4`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-ep8-32k-down-float8_e8m0fnu` | 588.672 | moe-grouped-gemm-fp8 | 343.216 | 0.5830 |
| `dsv4-ep8-32k-up-float8_e8m0fnu` | 1108.230 | moe-grouped-gemm-fp8 | 689.744 | 0.6224 |
| `dsv4-b1-dec-e256-up-float8_e8m0fnu` | 46.848 | vllm | 31.471 | 0.6718 |
| `dsv4-b1-dec-e256-down-float8_e8m0fnu` | 28.320 | vllm-triton | 20.161 | 0.7119 |
| `dsv4-ep8-4k-down-float8_e8m0fnu` | 110.432 | moe-grouped-gemm-fp8 | 81.824 | 0.7409 |
| `dsv4-ep8-4k-up-float8_e8m0fnu` | 203.232 | moe-grouped-gemm-fp8 | 153.888 | 0.7572 |
| `dsv4-dec-b256-up-float32` | 182.720 | moe-grouped-gemm-fp8 | 138.368 | 0.7573 |

### RoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `gptj-6b-prefill-float16-int64-float16` | 15.840 | vllm | 13.473 | 0.8505 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1345.050 | vllm | 1290.780 | 0.9597 |
| `ds-r1-down-b1024` | 224.166 | vllm | 215.926 | 0.9632 |
| `ds-r1-down-4k` | 767.632 | vllm | 742.622 | 0.9674 |
| `llama-70b-up-4k` | 1387.720 | vllm | 1350.650 | 0.9733 |
| `ds-r1-up-4k` | 791.440 | vllm | 777.967 | 0.9830 |

### GDNFwdOp

Benchmark `benchmarks.ops.bench_gdn`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-dec-pool-bfloat16` | 70.180 | vllm | 67.507 | 0.9619 |
| `qwen3.6-27b-dec-pool-bfloat16` | 102.246 | vllm | 101.190 | 0.9897 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen36-mtp-draft-bfloat16.bfloat16` | 1.952 | torch-compile | 1.888 | 0.9672 |
| `uneven-rows-bfloat16.bfloat16.bfloat16.bfloat16` | 8.928 | torch-compile | 8.801 | 0.9858 |
| `uneven-cols-bfloat16.float16.bfloat16` | 24.032 | torch-compile | 23.712 | 0.9867 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |
| `varlen-offsets-bfloat16-bfloat16-bfloat16-int32-int32` | 21.375 | flash-attn | 20.864 | 0.9761 |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.456 | flash-attn | 30.832 | 0.9802 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.706 | cublaslt-best | 51.233 | 0.9721 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 451.917 | fa3 | 439.628 | 0.9728 |

### FP8QuantPerTokenGroupFwdOp

Benchmark `benchmarks.ops.bench_fp8_quant`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `kv-index-flat-ctx-chunk-bfloat16-float32` | 1.920 | torch-compile | 1.888 | 0.9833 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-chunk-decodes-bfloat16` | 208.414 | fa3 | 205.502 | 0.9860 |

