# Perf Tracker 2026-11-28

Nightly run [46108441308](https://github.com/tile-ai/TileOPs/actions/runs/46108441308), commit [`8aaf5a3b3`](https://github.com/tile-ai/TileOPs/commit/8aaf5a3b3adce8041040fe34d1b433020a27d6e6), NVIDIA H200, CUDA 13.2, driver 580.178.04, torch 2.14.0+cu132, TileLang 0.1.15, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:880389f021af563ed683f3b10199ee696bc471ea0a23abfe040c15922f9adbdd`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 11 of 213 |
| Rows behind | 28 of 1984 |
| By label | P0 0, P1 1, P2 1, P3 0, P4 9 |
| Failed rows | 0 |

Since nightly run [46029814729](https://github.com/tile-ai/TileOPs/actions/runs/46029814729):

- Newly behind: `WhereFwdOp`
- Caught up: `AminFwdOp`, `TopPMaskFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [MoEGroupedGEMMMXFP4FwdOp](#moegroupedgemmmxfp4fwdop) | moe | P1 | 0.5821 | 8 of 15 | 14 |
| 2 | [RoPEFwdOp](#ropefwdop) | rope | P2 | 0.8540 | 1 of 7 | 17 |
| 3 | [ConcatFwdOp](#concatfwdop) | indexing | P4 | 0.9513 | 3 of 10 | 16 |
| 4 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P4 | 0.9545 | 5 of 111 | 9 |
| 5 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9676 | 2 of 32 | 14 |
| 6 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9683 | 3 of 13 | 15 |
| 7 | [GDNFwdOp](#gdnfwdop) | linear_attention | P4 | 0.9698 | 2 of 75 | 9 |
| 8 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9724 | 1 of 45 | 9 |
| 9 | [WhereFwdOp](#wherefwdop) | elementwise | P4 | 0.9758 | 1 of 5 | 1 |
| 10 | [FP8QuantPerTokenGroupFwdOp](#fp8quantpertokengroupfwdop) | quantization | P4 | 0.9833 | 1 of 14 | 9 |
| 11 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P4 | 0.9870 | 1 of 37 | 5 |

## Rows behind

### MoEGroupedGEMMMXFP4FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_mxfp4`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-ep8-32k-down-float8_e8m0fnu` | 588.951 | moe-grouped-gemm-fp8 | 342.834 | 0.5821 |
| `dsv4-ep8-32k-up-float8_e8m0fnu` | 1106.440 | moe-grouped-gemm-fp8 | 703.200 | 0.6356 |
| `dsv4-ep8-4k-down-float8_e8m0fnu` | 110.395 | moe-grouped-gemm-fp8 | 81.756 | 0.7406 |
| `dsv4-ep8-4k-up-float8_e8m0fnu` | 203.159 | moe-grouped-gemm-fp8 | 153.001 | 0.7531 |
| `dsv4-dec-b256-up-float32` | 182.310 | moe-grouped-gemm-fp8 | 138.216 | 0.7581 |
| `dsv4-b1-pre4k-down-float8_e8m0fnu` | 831.221 | moe-grouped-gemm-fp8 | 645.224 | 0.7762 |
| `dsv4-b1-pre4k-up-float8_e8m0fnu` | 1500.770 | moe-grouped-gemm-fp8 | 1199.400 | 0.7992 |
| `dsv4-b1-pre512-down-float8_e8m0fnu` | 545.268 | vllm-triton | 459.573 | 0.8428 |

### RoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `gptj-6b-prefill-float16-int64-float16` | 15.777 | vllm | 13.473 | 0.8540 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen36-mtp-draft-bfloat16.bfloat16` | 1.952 | torch-compile | 1.857 | 0.9513 |
| `uneven-rows-bfloat16.bfloat16.bfloat16.bfloat16` | 8.928 | torch-compile | 8.831 | 0.9892 |
| `uneven-cols-bfloat16.float16.bfloat16` | 24.000 | torch-compile | 23.744 | 0.9893 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1347.850 | vllm | 1286.520 | 0.9545 |
| `ds-r1-down-4k` | 769.578 | vllm | 741.066 | 0.9630 |
| `ds-r1-down-b1024` | 223.899 | vllm | 217.434 | 0.9711 |
| `llama-70b-up-4k` | 1395.230 | vllm | 1355.820 | 0.9718 |
| `ds-r1-up-4k` | 796.041 | vllm | 780.090 | 0.9800 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.849 | cublaslt-best | 51.137 | 0.9676 |
| `ds-v4-flash-comp-1024-bfloat16-float32` | 100.770 | cublaslt-best | 99.555 | 0.9879 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |
| `varlen-offsets-bfloat16-bfloat16-bfloat16-int32-int32` | 21.409 | flash-attn | 20.834 | 0.9731 |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.491 | flash-attn | 30.819 | 0.9786 |

### GDNFwdOp

Benchmark `benchmarks.ops.bench_gdn`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-dec-pool-bfloat16` | 69.858 | vllm | 67.746 | 0.9698 |
| `qwen3.6-27b-dec-pool-bfloat16` | 103.203 | vllm | 100.819 | 0.9769 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 451.894 | fa3 | 439.414 | 0.9724 |

### WhereFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 48.864 | torch-compile | 47.681 | 0.9758 |

### FP8QuantPerTokenGroupFwdOp

Benchmark `benchmarks.ops.bench_fp8_quant`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `kv-index-flat-ctx-chunk-bfloat16-float32` | 1.920 | torch-compile | 1.888 | 0.9833 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-chunk-decodes-bfloat16` | 208.160 | fa3 | 205.456 | 0.9870 |

