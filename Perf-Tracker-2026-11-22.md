# Perf Tracker 2026-11-22

Nightly run [44922145739](https://github.com/tile-ai/TileOPs/actions/runs/44922145739), commit [`82548348c`](https://github.com/tile-ai/TileOPs/commit/82548348cf6e8027969f18381ac3d5d487b9ff13), NVIDIA H200, CUDA 13.2, driver 580.178.04, torch 2.13.0+cu132, TileLang 0.1.12, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:5c574e21c3fe62d4da0592cb0d039b5221d37636003bfe82ad4eacd5461be934`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

**What was measured or compared changed since the previous nightly:**

- `torch-ref_l2_flush, 4 rows`: `triton-read-2x-l2-drained` -> `triton-read-2x-l2-held`

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 11 of 212 |
| Rows behind | 33 of 1962 |
| By label | P0 0, P1 1, P2 3, P3 1, P4 6 |
| Failed rows | 0 |

Since nightly run [44769039141](https://github.com/tile-ai/TileOPs/actions/runs/44769039141):

- Newly behind: `FP8LightningIndexerFwdOp`, `INT8DequantPerTensorFwdOp`, `IsinfFwdOp`
- Caught up: `ErfFwdOp`, `FusedTopKFwdOp`, `LogicalAndFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [MoEGroupedGEMMMXFP4FwdOp](#moegroupedgemmmxfp4fwdop) | moe | P1 | 0.5797 | 6 of 9 | 5 |
| 2 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P2 | 0.8227 | 3 of 13 | 6 |
| 3 | [RoPEFwdOp](#ropefwdop) | rope | P2 | 0.8556 | 1 of 7 | 8 |
| 4 | [FP8LightningIndexerFwdOp](#fp8lightningindexerfwdop) | attention | P2 | 0.8761 | 11 of 18 | 1 |
| 5 | [ConcatFwdOp](#concatfwdop) | indexing | P3 | 0.9211 | 3 of 9 | 7 |
| 6 | [LongRoPEFwdOp](#longropefwdop) | rope | P4 | 0.9535 | 2 of 4 | 7 |
| 7 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9750 | 3 of 32 | 5 |
| 8 | [AvgPool1dFwdOp](#avgpool1dfwdop) | pool | P4 | 0.9783 | 1 of 4 | 7 |
| 9 | [EmbeddingFwdOp](#embeddingfwdop) | indexing | P4 | 0.9844 | 1 of 12 | 4 |
| 10 | [IsinfFwdOp](#isinffwdop) | elementwise | P4 | 0.9898 | 1 of 3 | 1 |
| 11 | [INT8DequantPerTensorFwdOp](#int8dequantpertensorfwdop) | quantization | P4 | 0.9898 | 1 of 7 | 1 |

## Rows behind

### MoEGroupedGEMMMXFP4FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_mxfp4`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-ep8-32k-down-float8_e8m0fnu` | 592.419 | moe-grouped-gemm-fp8 | 343.409 | 0.5797 |
| `dsv4-ep8-32k-up-float8_e8m0fnu` | 1116.810 | moe-grouped-gemm-fp8 | 686.435 | 0.6146 |
| `dsv4-ep8-4k-down-float8_e8m0fnu` | 111.296 | moe-grouped-gemm-fp8 | 81.936 | 0.7362 |
| `dsv4-dec-b256-up-float32` | 184.721 | moe-grouped-gemm-fp8 | 138.416 | 0.7493 |
| `dsv4-ep8-4k-up-float8_e8m0fnu` | 204.961 | moe-grouped-gemm-fp8 | 154.305 | 0.7529 |
| `dsv4-dec-b256-down-float8_e8m0fnu` | 75.008 | moe-grouped-gemm-fp8 | 73.825 | 0.9842 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-decode-bfloat16-float32-float32-int64` | 2.256 | torch-compile | 1.856 | 0.8227 |
| `llama3-8b-decode-bfloat16-float32-float32-int32` | 2.240 | torch-compile | 2.080 | 0.9286 |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |

### RoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `gptj-6b-prefill-float16-int64-float16` | 15.745 | vllm | 13.472 | 0.8556 |

### FP8LightningIndexerFwdOp

Benchmark `benchmarks.ops.bench_fp8_lightning_indexer`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `index-q2048-ctx16384-float8_e4m3fn` | 638.866 | deepgemm | 559.713 | 0.8761 |
| `index-q4096-ctx16384-float8_e4m3fn` | 1175.690 | deepgemm | 1041.120 | 0.8855 |
| `index-q2048-ctx8192-float8_e4m3fn` | 300.673 | deepgemm | 270.704 | 0.9003 |
| `index-q4096-ctx8192-float8_e4m3fn` | 503.778 | deepgemm | 466.850 | 0.9267 |
| `index-q2048-ctx4096-float8_e4m3fn` | 133.376 | deepgemm | 125.953 | 0.9443 |
| `index-q2048-ctx65536-float8_e4m3fn` | 2402.280 | deepgemm | 2271.370 | 0.9455 |
| `index-q2048-ctx131072-float8_e4m3fn` | 4803.060 | deepgemm | 4543.200 | 0.9459 |
| `index-q4096-ctx32768-float8_e4m3fn` | 2300.680 | deepgemm | 2176.940 | 0.9462 |
| `index-q4096-ctx131072-float8_e4m3fn` | 9459.970 | deepgemm | 8958.250 | 0.9470 |
| `index-q2048-ctx32768-float8_e4m3fn` | 1198.360 | deepgemm | 1138.400 | 0.9500 |
| `index-q4096-ctx65536-float8_e4m3fn` | 4687.430 | deepgemm | 4456.640 | 0.9508 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen36-mtp-decode-4-bfloat16.bfloat16` | 1.216 | torch-compile | 1.120 | 0.9211 |
| `uneven-cols-bfloat16.float16.bfloat16` | 24.672 | torch-compile | 23.712 | 0.9611 |
| `uneven-cols-bfloat16.bfloat16.bfloat16` | 16.288 | torch-compile | 15.937 | 0.9785 |

### LongRoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `phi3-128k-decode-f32-float32-int64-int32-float32` | 2.752 | torch-compile | 2.624 | 0.9535 |
| `phi3-mini-128k-decode-bfloat16-int64-int64-bfloat16` | 2.465 | torch-compile | 2.368 | 0.9606 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.545 | cublaslt-best | 51.232 | 0.9750 |
| `ds-v4-flash-comp-1024-bfloat16-float32` | 99.969 | cublaslt-best | 98.817 | 0.9885 |
| `ds-v4-flash-router-pf-bfloat16-float32` | 29.440 | cublaslt-best | 29.120 | 0.9891 |

### AvgPool1dFwdOp

Benchmark `benchmarks.ops.bench_pool`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `audio-downsample-float32` | 4.416 | torch-compile | 4.320 | 0.9783 |

### EmbeddingFwdOp

Benchmark `benchmarks.ops.bench_embedding`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-tid2eid-int64-int64` | 2.015 | torch-compile | 1.984 | 0.9844 |

### IsinfFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-bfloat16` | 12.448 | torch-compile | 12.321 | 0.9898 |

### INT8DequantPerTensorFwdOp

Benchmark `benchmarks.ops.bench_int8_dequant`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3-32b-prefill-float32` | 51.824 | torch-compile | 51.296 | 0.9898 |

