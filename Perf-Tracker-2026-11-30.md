# Perf Tracker 2026-11-30

Nightly run [46329566720](https://github.com/tile-ai/TileOPs/actions/runs/46329566720), commit [`0b53509b2`](https://github.com/tile-ai/TileOPs/commit/0b53509b23100b49bcae2a400c1550fa3dd752ba), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

**What was measured or compared changed since the previous nightly:**

- `driver`: `580.178.04` -> `610.57.04`

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 11 of 212 |
| Rows behind | 42 of 1965 |
| By label | P0 0, P1 1, P2 2, P3 0, P4 8 |
| Failed rows | 0 |

Since nightly run [46243596762](https://github.com/tile-ai/TileOPs/actions/runs/46243596762):

- Newly behind: `BitwiseXorFwdOp`, `Conv2dFwdOp`, `WhereFwdOp`
- Caught up: `GQAVarlenFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFP8FwdOp](#gemmfp8fwdop) | gemm | P1 | 0.7196 | 18 of 55 | 2 |
| 2 | [MoEGroupedGEMMMXFP4FwdOp](#moegroupedgemmmxfp4fwdop) | moe | P2 | 0.8424 | 1 of 15 | 7 |
| 3 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P2 | 0.8915 | 12 of 111 | 12 |
| 4 | [ConcatFwdOp](#concatfwdop) | indexing | P4 | 0.9511 | 1 of 10 | 19 |
| 5 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9683 | 2 of 13 | 18 |
| 6 | [GDNFwdOp](#gdnfwdop) | linear_attention | P4 | 0.9708 | 2 of 75 | 12 |
| 7 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9724 | 1 of 45 | 12 |
| 8 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9752 | 2 of 32 | 17 |
| 9 | [WhereFwdOp](#wherefwdop) | elementwise | P4 | 0.9836 | 1 of 5 | 1 |
| 10 | [Conv2dFwdOp](#conv2dfwdop) | convolution | P4 | 0.9846 | 1 of 27 | 1 |
| 11 | [BitwiseXorFwdOp](#bitwisexorfwdop) | elementwise | P4 | 0.9857 | 1 of 13 | 1 |

## Rows behind

### GEMMFP8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v3-prefill-o-proj-2d-float8_e4m3fn-bfloat16` | 946.502 | deepgemm | 681.060 | 0.7196 |
| `dsv4-flash-o-b-4k-float8_e4m3fn-bfloat16` | 276.882 | deepgemm | 206.817 | 0.7469 |
| `ds-v3-prefill-mlp-up-2d-float8_e4m3fn-bfloat16` | 242.946 | deepgemm | 183.234 | 0.7542 |
| `dsv4-flash-shared-w13-4k-float8_e4m3fn-bfloat16` | 143.392 | deepgemm | 110.561 | 0.7710 |
| `ds-v3-prefill-q-b-2d-float8_e4m3fn-bfloat16` | 324.146 | deepgemm | 257.024 | 0.7929 |
| `ds-v3-prefill-down-2d-float8_e4m3fn-bfloat16` | 128.961 | deepgemm | 103.088 | 0.7994 |
| `dsv4-flash-shared-w2-4k-float8_e4m3fn-bfloat16` | 76.064 | deepgemm | 60.992 | 0.8018 |
| `ds-v3-prefill-o-proj-float8_e4m3fn-bfloat16` | 1356.200 | deepgemm | 1097.990 | 0.8096 |
| `dsv4-flash-q-b-4k-float8_e4m3fn-bfloat16` | 291.425 | deepgemm | 238.401 | 0.8181 |
| `ds-v3-prefill-qkv-a-2d-float8_e4m3fn-bfloat16` | 130.016 | deepgemm | 106.944 | 0.8225 |
| `dsv4-flash-q-a-4k-float8_e4m3fn-bfloat16` | 39.505 | deepgemm | 32.608 | 0.8254 |
| `dsv4-flash-index-q-b-4k-float8_e4m3fn-bfloat16` | 77.057 | deepgemm | 65.282 | 0.8472 |
| `dsv4-flash-kv-4k-float8_e4m3fn-bfloat16` | 22.352 | deepgemm | 19.328 | 0.8647 |
| `ds-v3-kv-a-m4096-s128-float8_e4m3fn-bfloat16` | 46.144 | deepgemm | 40.032 | 0.8675 |
| `ds-v3-kv-a-m4096-s1-float8_e4m3fn-bfloat16` | 64.992 | deepgemm | 58.080 | 0.8936 |
| `ds-v3-kv-b-m4096-s128-float8_e4m3fn-bfloat16` | 158.945 | deepgemm | 144.305 | 0.9079 |
| `ds-v3-o-proj-m128-s128-float8_e4m3fn-bfloat16` | 42.368 | flashinfer-fp8-blockscale-sm90 | 41.040 | 0.9687 |
| `ds-v3-prefill-qkv-a-blk-float8_e4m3fn-bfloat16` | 192.033 | deepgemm | 187.745 | 0.9777 |

### MoEGroupedGEMMMXFP4FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_mxfp4`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-b1-pre512-down-float8_e8m0fnu` | 545.748 | vllm-triton | 459.715 | 0.8424 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1449.330 | vllm | 1292.050 | 0.8915 |
| `llama-70b-up-4k` | 1509.110 | vllm | 1347.030 | 0.8926 |
| `ds-r1-down-4k` | 828.952 | vllm | 740.362 | 0.8931 |
| `ds-r1-down-b1024` | 241.406 | vllm | 216.558 | 0.8971 |
| `ds-r1-up-4k` | 859.608 | vllm | 777.689 | 0.9047 |
| `ds-r1-down-b512` | 117.183 | vllm | 109.583 | 0.9351 |
| `ds-r1-down-b385` | 115.391 | vllm | 108.719 | 0.9422 |
| `llama-8b-up-b128` | 24.383 | vllm | 23.104 | 0.9475 |
| `llama-70b-down-tp8-b256` | 21.760 | vllm | 20.704 | 0.9515 |
| `ds-r1-down-tp8-4k` | 125.984 | vllm | 119.887 | 0.9516 |
| `ds-r1-down-tp8-b256` | 15.616 | vllm | 15.168 | 0.9713 |
| `ds-r1-down-tp8-b193` | 15.456 | vllm | 15.104 | 0.9772 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen36-mtp-draft-bfloat16.bfloat16` | 1.952 | torch-compile | 1.857 | 0.9511 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.264 | flash-attn | 30.912 | 0.9887 |

### GDNFwdOp

Benchmark `benchmarks.ops.bench_gdn`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-dec-pool-bfloat16` | 69.729 | vllm | 67.696 | 0.9708 |
| `qwen3.6-27b-dec-pool-bfloat16` | 102.816 | vllm | 100.929 | 0.9816 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 451.937 | fa3 | 439.457 | 0.9724 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.800 | cublaslt-best | 51.489 | 0.9752 |
| `ds-v4-flash-comp-1024-bfloat16-float32` | 100.417 | cublaslt-best | 99.393 | 0.9898 |

### WhereFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-float32` | 48.672 | torch-compile | 47.872 | 0.9836 |

### Conv2dFwdOp

Benchmark `benchmarks.ops.bench_convolution`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `bottleneck-reduce-float16` | 4.225 | torch | 4.160 | 0.9846 |

### BitwiseXorFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `cnn-feat-broadcast-int64` | 48.016 | torch-compile | 47.328 | 0.9857 |

