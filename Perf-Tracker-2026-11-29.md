# Perf Tracker 2026-11-29

Nightly run [46243596762](https://github.com/tile-ai/TileOPs/actions/runs/46243596762), commit [`71525360b`](https://github.com/tile-ai/TileOPs/commit/71525360b2253081e2b45907f1f10b0c26d3c50e), NVIDIA H200, CUDA 13.2, driver 580.178.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

**What was measured or compared changed since the previous nightly:**

- `image`: `ghcr.io/tile-ai/tileops-ci-runner@sha256:880389f021af563ed683f3b10199ee696bc471ea0a23abfe040c15922f9adbdd` -> `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`
- `image_digest`: `sha256:880389f021af563ed683f3b10199ee696bc471ea0a23abfe040c15922f9adbdd` -> `None`
- `tilelang`: `0.1.15` -> `0.1.16`
- `fla-core`: `0.5.2` -> `0.6.0`
- `flash-linear-attention`: `0.5.2` -> `0.6.0`
- `nvmath-python`: `1.0.0` -> `1.0.1`
- `tilelang`: `0.1.15` -> `0.1.16`

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 9 of 212 |
| Rows behind | 39 of 1965 |
| By label | P0 0, P1 1, P2 2, P3 0, P4 6 |
| Failed rows | 0 |

Since nightly run [46162799270](https://github.com/tile-ai/TileOPs/actions/runs/46162799270):

- Newly behind: `GEMMFP8FwdOp`
- Caught up: `BitwiseXorFwdOp`, `FP8QuantPerTokenGroupFwdOp`, `FusedAddRMSNormFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFP8FwdOp](#gemmfp8fwdop) | gemm | P1 | 0.7189 | 18 of 55 | 1 |
| 2 | [MoEGroupedGEMMMXFP4FwdOp](#moegroupedgemmmxfp4fwdop) | moe | P2 | 0.8436 | 1 of 15 | 6 |
| 3 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P2 | 0.8833 | 12 of 111 | 11 |
| 4 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9668 | 2 of 32 | 16 |
| 5 | [ConcatFwdOp](#concatfwdop) | indexing | P4 | 0.9672 | 1 of 10 | 18 |
| 6 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9683 | 1 of 13 | 17 |
| 7 | [GDNFwdOp](#gdnfwdop) | linear_attention | P4 | 0.9716 | 2 of 75 | 11 |
| 8 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9737 | 1 of 45 | 11 |
| 9 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P4 | 0.9857 | 1 of 37 | 7 |

## Rows behind

### GEMMFP8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v3-prefill-o-proj-2d-float8_e4m3fn-bfloat16` | 943.674 | deepgemm | 678.395 | 0.7189 |
| `dsv4-flash-o-b-4k-float8_e4m3fn-bfloat16` | 276.542 | deepgemm | 206.895 | 0.7482 |
| `ds-v3-prefill-mlp-up-2d-float8_e4m3fn-bfloat16` | 242.943 | deepgemm | 182.879 | 0.7528 |
| `dsv4-flash-shared-w13-4k-float8_e4m3fn-bfloat16` | 143.007 | deepgemm | 110.047 | 0.7695 |
| `ds-v3-prefill-q-b-2d-float8_e4m3fn-bfloat16` | 324.158 | deepgemm | 256.398 | 0.7910 |
| `ds-v3-prefill-down-2d-float8_e4m3fn-bfloat16` | 129.071 | deepgemm | 102.783 | 0.7963 |
| `dsv4-flash-shared-w2-4k-float8_e4m3fn-bfloat16` | 76.256 | deepgemm | 60.958 | 0.7994 |
| `ds-v3-prefill-o-proj-float8_e4m3fn-bfloat16` | 1356.020 | deepgemm | 1096.250 | 0.8084 |
| `dsv4-flash-q-b-4k-float8_e4m3fn-bfloat16` | 290.623 | deepgemm | 238.319 | 0.8200 |
| `ds-v3-prefill-qkv-a-2d-float8_e4m3fn-bfloat16` | 129.151 | deepgemm | 106.495 | 0.8246 |
| `dsv4-flash-q-a-4k-float8_e4m3fn-bfloat16` | 39.266 | deepgemm | 32.674 | 0.8321 |
| `dsv4-flash-index-q-b-4k-float8_e4m3fn-bfloat16` | 77.055 | deepgemm | 65.280 | 0.8472 |
| `dsv4-flash-kv-4k-float8_e4m3fn-bfloat16` | 22.337 | deepgemm | 19.233 | 0.8610 |
| `ds-v3-kv-a-m4096-s128-float8_e4m3fn-bfloat16` | 46.047 | deepgemm | 40.096 | 0.8708 |
| `ds-v3-kv-a-m4096-s1-float8_e4m3fn-bfloat16` | 64.992 | deepgemm | 58.079 | 0.8936 |
| `ds-v3-kv-b-m4096-s128-float8_e4m3fn-bfloat16` | 159.008 | deepgemm | 144.671 | 0.9098 |
| `ds-v3-o-proj-m128-s128-float8_e4m3fn-bfloat16` | 42.255 | flashinfer-fp8-blockscale-sm90 | 41.056 | 0.9716 |
| `ds-v3-prefill-qkv-a-blk-float8_e4m3fn-bfloat16` | 191.966 | deepgemm | 188.239 | 0.9806 |

### MoEGroupedGEMMMXFP4FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_mxfp4`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-b1-pre512-down-float8_e8m0fnu` | 545.139 | vllm-triton | 459.906 | 0.8436 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1451.090 | vllm | 1281.770 | 0.8833 |
| `ds-r1-down-4k` | 827.451 | vllm | 739.961 | 0.8943 |
| `ds-r1-down-b1024` | 240.579 | vllm | 216.514 | 0.9000 |
| `llama-70b-up-4k` | 1508.530 | vllm | 1358.580 | 0.9006 |
| `ds-r1-up-4k` | 859.466 | vllm | 776.233 | 0.9032 |
| `ds-r1-down-b512` | 116.897 | vllm | 109.313 | 0.9351 |
| `ds-r1-down-b385` | 115.249 | vllm | 108.001 | 0.9371 |
| `llama-8b-up-b128` | 24.384 | vllm | 23.168 | 0.9501 |
| `llama-70b-down-tp8-b256` | 21.760 | vllm | 20.704 | 0.9515 |
| `ds-r1-down-tp8-4k` | 125.601 | vllm | 119.665 | 0.9527 |
| `ds-r1-down-tp8-b256` | 15.488 | vllm | 15.136 | 0.9773 |
| `ds-r1-down-tp8-b193` | 15.424 | vllm | 15.104 | 0.9793 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.960 | cublaslt-best | 51.200 | 0.9668 |
| `ds-v4-flash-comp-1024-bfloat16-float32` | 100.735 | cublaslt-best | 99.423 | 0.9870 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen36-mtp-draft-bfloat16.bfloat16` | 1.952 | torch-compile | 1.888 | 0.9672 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |

### GDNFwdOp

Benchmark `benchmarks.ops.bench_gdn`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-dec-pool-bfloat16` | 69.758 | vllm | 67.775 | 0.9716 |
| `qwen3.6-27b-dec-pool-bfloat16` | 102.237 | vllm | 100.989 | 0.9878 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.254 | fa3 | 440.352 | 0.9737 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-chunk-decodes-bfloat16` | 208.762 | fa3 | 205.770 | 0.9857 |

