# Perf Tracker 2026-11-23

Nightly run [45107834555](https://github.com/tile-ai/TileOPs/actions/runs/45107834555), commit [`eef3e5401`](https://github.com/tile-ai/TileOPs/commit/eef3e5401074c2f924995c5a42353f61bc016158), NVIDIA H200, CUDA 13.2, driver 580.178.04, torch 2.14.0+cu132, TileLang 0.1.15, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:880389f021af563ed683f3b10199ee696bc471ea0a23abfe040c15922f9adbdd`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

**What was measured or compared changed since the previous nightly:**

- `image`: `ghcr.io/tile-ai/tileops-ci-runner@sha256:5c574e21c3fe62d4da0592cb0d039b5221d37636003bfe82ad4eacd5461be934` -> `ghcr.io/tile-ai/tileops-ci-runner@sha256:880389f021af563ed683f3b10199ee696bc471ea0a23abfe040c15922f9adbdd`
- `image_digest`: `sha256:5c574e21c3fe62d4da0592cb0d039b5221d37636003bfe82ad4eacd5461be934` -> `sha256:880389f021af563ed683f3b10199ee696bc471ea0a23abfe040c15922f9adbdd`
- `tilelang`: `0.1.12` -> `0.1.15`
- `torch`: `2.13.0+cu132` -> `2.14.0+cu132`
- `aiohttp`: `3.14.3` -> `3.14.5`
- `certifi`: `2026.7.22` -> `2026.11.20`
- `deep_gemm`: `2.1.1+c9f8b34` -> `None`
- `filelock`: `3.32.2` -> `4.3.0`
- `flash_attn`: `2.8.3.post1` -> `2.8.4`
- `flashinfer-python`: `0.6.16.post3` -> `0.7.3`
- `huggingface_hub`: `1.27.0` -> `2.4.0`
- `humming-kernels`: `0.1.10` -> `0.1.19`
- `instanttensor`: `None` -> `0.2.3`
- `mamba_ssm`: `2.3.2.post1` -> `None`
- `mcp`: `2.0.0` -> `2.3.0`
- `mcp-types`: `2.0.0` -> `2.3.0`
- `mistral_common`: `1.11.7` -> `1.13.1`
- `multidict`: `6.7.1` -> `7.2.1`
- `nccl-extensions`: `None` -> `0.2.0`
- `nccl4py`: `0.3.1` -> `0.6.0`
- `nvidia-cuda-nvdisasm`: `13.3.73` -> `None`
- `nvidia-cudnn-cu13`: `9.20.0.48` -> `9.24.0.43`
- `nvidia-cudnn-frontend`: `1.27.0` -> `1.33.0`
- `nvidia-cutlass-dsl`: `4.6.0` -> `4.8.0`
- `nvidia-cutlass-dsl-libs-base`: `4.6.0` -> `4.8.0`
- `nvidia-cutlass-dsl-libs-core`: `4.6.0` -> `4.8.0`
- `nvidia-cutlass-dsl-libs-cu12`: `4.6.0` -> `4.8.0`
- `nvidia-cutlass-dsl-libs-cu13`: `4.6.0` -> `4.8.0`
- `nvidia-nccl-cu13`: `2.29.7` -> `2.30.7`
- `openai-harmony`: `0.0.8` -> `None`
- `opentelemetry-api`: `1.44.0` -> `1.45.2`
- `opentelemetry-exporter-http-transport`: `None` -> `0.66b2`
- `opentelemetry-exporter-otlp`: `1.44.0` -> `1.45.2`
- `opentelemetry-exporter-otlp-common`: `None` -> `0.66b2`
- `opentelemetry-exporter-otlp-proto-common`: `1.44.0` -> `1.45.2`
- `opentelemetry-exporter-otlp-proto-grpc`: `1.44.0` -> `1.45.2`
- `opentelemetry-exporter-otlp-proto-http`: `1.44.0` -> `1.45.2`
- `opentelemetry-proto`: `1.44.0` -> `1.45.2`
- `opentelemetry-sdk`: `1.44.0` -> `1.45.2`
- `opentelemetry-semantic-conventions`: `0.65b0` -> `0.66b2`
- `orjson`: `None` -> `3.13.0`
- `oss-harmony`: `None` -> `0.0.12`
- `pillow`: `12.3.0` -> `13.0.0`
- `pip`: `26.2.1` -> `26.3`
- `pyelftools`: `0.33` -> `None`
- `quack-kernels`: `0.6.1` -> `0.6.5`
- `tile_kernels`: `None` -> `2.1.0`
- `tilelang`: `0.1.12` -> `0.1.15`
- `tokenizers`: `0.22.2` -> `0.23.3`
- `tokenspeed-mla`: `0.1.8` -> `2.0.3`
- `tokenspeed-triton`: `3.8.10.post20260721` -> `3.9.10.post20261028`
- `torch`: `2.13.0+cu132` -> `2.14.0+cu132`
- `torchvision`: `0.28.0+cu132` -> `0.29.0+cu132`
- `transformers`: `5.15.0` -> `5.22.2`
- `triton`: `3.7.1` -> `3.8.0`
- `vllm`: `0.27.1` -> `0.34.0`
- `xgrammar`: `0.2.3` -> `0.2.8`
- `yarl`: `1.24.5` -> `1.25.1`
- `deepgemm_l2_flush, 1 rows`: `triton-read-2x-l2-held` -> `None`
- `deepgemm_timing, 1 rows`: `cupti` -> `None`
- `mamba-state-update_l2_flush, 2 rows`: `triton-read-2x-l2-held` -> `None`
- `mamba-state-update_timing, 2 rows`: `cupti` -> `None`
- `mamba_l2_flush, 43 rows`: `triton-read-2x-l2-held` -> `None`
- `mamba_timing, 43 rows`: `cupti` -> `None`
- `vllm-state-update_l2_flush, 2 rows`: `None` -> `triton-read-2x-l2-held`
- `vllm-state-update_timing, 2 rows`: `None` -> `cupti`
- `vllm_l2_flush, 28 rows`: `None` -> `triton-read-2x-l2-held`
- `vllm_timing, 28 rows`: `None` -> `cupti`

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 20 of 212 |
| Rows behind | 46 of 1963 |
| By label | P0 0, P1 3, P2 4, P3 3, P4 10 |
| Failed rows | 0 |

Since nightly run [44922145739](https://github.com/tile-ai/TileOPs/actions/runs/44922145739):

- Newly behind: `ClampFwdOp`, `Conv2dFwdOp`, `FP8QuantPerTokenGroupFwdOp`, `FusedAddRMSNormFwdOp`, `GDNFwdOp`, `GELUAndMulFwdOp`, `GEMMW4A8FwdOp`, `GQAPagedFwdOp`, `GQAVarlenFwdOp`, `KDAFwdOp`, `MoEGroupedGEMMFP8FwdOp`, `PagedKVCacheGatherFwdOp`, `SSDRecurrentFwdOp`
- Caught up: `EmbeddingFwdOp`, `FP8LightningIndexerFwdOp`, `INT8DequantPerTensorFwdOp`, `LongRoPEFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [MoEGroupedGEMMMXFP4FwdOp](#moegroupedgemmmxfp4fwdop) | moe | P1 | 0.5946 | 8 of 9 | 6 |
| 2 | [PagedKVCacheGatherFwdOp](#pagedkvcachegatherfwdop) | attention | P1 | 0.7807 | 2 of 7 | 1 |
| 3 | [FP8QuantPerTokenGroupFwdOp](#fp8quantpertokengroupfwdop) | quantization | P1 | 0.7983 | 1 of 14 | 1 |
| 4 | [MoEGroupedGEMMFP8FwdOp](#moegroupedgemmfp8fwdop) | moe | P2 | 0.8059 | 4 of 18 | 1 |
| 5 | [RoPEFwdOp](#ropefwdop) | rope | P2 | 0.8351 | 1 of 7 | 9 |
| 6 | [GELUAndMulFwdOp](#geluandmulfwdop) | elementwise | P2 | 0.8764 | 1 of 4 | 1 |
| 7 | [SSDRecurrentFwdOp](#ssdrecurrentfwdop) | mamba | P2 | 0.8863 | 1 of 3 | 1 |
| 8 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P3 | 0.9420 | 5 of 13 | 7 |
| 9 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P3 | 0.9436 | 5 of 111 | 1 |
| 10 | [KDAFwdOp](#kdafwdop) | linear_attention | P3 | 0.9463 | 5 of 58 | 1 |
| 11 | [ConcatFwdOp](#concatfwdop) | indexing | P4 | 0.9572 | 2 of 10 | 8 |
| 12 | [GDNFwdOp](#gdnfwdop) | linear_attention | P4 | 0.9578 | 2 of 75 | 1 |
| 13 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9704 | 1 of 43 | 1 |
| 14 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9757 | 2 of 32 | 6 |
| 15 | [AvgPool1dFwdOp](#avgpool1dfwdop) | pool | P4 | 0.9855 | 1 of 4 | 8 |
| 16 | [IsinfFwdOp](#isinffwdop) | elementwise | P4 | 0.9871 | 1 of 3 | 2 |
| 17 | [Conv2dFwdOp](#conv2dfwdop) | convolution | P4 | 0.9879 | 1 of 27 | 1 |
| 18 | [GQAVarlenFwdOp](#gqavarlenfwdop) | attention | P4 | 0.9885 | 1 of 37 | 1 |
| 19 | [ClampFwdOp](#clampfwdop) | elementwise | P4 | 0.9899 | 1 of 16 | 1 |
| 20 | [FusedAddRMSNormFwdOp](#fusedaddrmsnormfwdop) | norm | P4 | 0.9900 | 1 of 11 | 1 |

## Rows behind

### MoEGroupedGEMMMXFP4FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_mxfp4`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv4-ep8-32k-down-float8_e8m0fnu` | 590.742 | moe-grouped-gemm-fp8 | 351.232 | 0.5946 |
| `dsv4-ep8-32k-up-float8_e8m0fnu` | 1113.260 | moe-grouped-gemm-fp8 | 697.146 | 0.6262 |
| `dsv4-dec-b256-up-float32` | 193.488 | moe-grouped-gemm-fp8 | 142.496 | 0.7365 |
| `dsv4-ep8-4k-down-float8_e8m0fnu` | 111.262 | moe-grouped-gemm-fp8 | 82.517 | 0.7417 |
| `dsv4-ep8-4k-up-float8_e8m0fnu` | 203.895 | moe-grouped-gemm-fp8 | 154.298 | 0.7568 |
| `dsv4-dec-b256-down-float8_e8m0fnu` | 99.739 | vllm | 77.696 | 0.7790 |
| `dsv4-dec-b64-down-float8_e8m0fnu` | 75.776 | vllm | 62.720 | 0.8277 |
| `dsv4-dec-b256-up-float8_e8m0fnu` | 152.032 | vllm | 141.440 | 0.9303 |

### PagedKVCacheGatherFwdOp

Benchmark `benchmarks.ops.bench_paged_cache_gather`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v3-chunk-fp8-float8_e4m3fn-bfloat16` | 80.630 | vllm | 62.949 | 0.7807 |
| `ds-v3-mixed-bfloat16` | 85.446 | vllm | 76.037 | 0.8899 |

### FP8QuantPerTokenGroupFwdOp

Benchmark `benchmarks.ops.bench_fp8_quant`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `dsv3-act-prefill-bfloat16-float32` | 26.656 | torch-compile | 21.280 | 0.7983 |

### MoEGroupedGEMMFP8FwdOp

Benchmark `benchmarks.ops.bench_moe_grouped_gemm_fp8`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3-30b-ep8-skew-down` | 43.679 | deepgemm | 35.200 | 0.8059 |
| `qwen3-235b-dec-b256-down` | 33.024 | deepgemm | 31.184 | 0.9443 |
| `ds-v3-dec-b64-up` | 220.256 | deepgemm | 209.728 | 0.9522 |
| `kimi-k2-dec-b256-down` | 192.528 | deepgemm | 186.784 | 0.9702 |

### RoPEFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `gptj-6b-prefill-float16-int64-float16` | 16.113 | vllm | 13.457 | 0.8351 |

### GELUAndMulFwdOp

Benchmark `benchmarks.ops.bench_fused_gated`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-prefill-tanh-bfloat16` | 46.336 | flashinfer | 40.609 | 0.8764 |

### SSDRecurrentFwdOp

Benchmark `benchmarks.ops.bench_mamba`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `mamba2-780m-float16` | 34.880 | vllm | 30.912 | 0.8863 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-decode-bfloat16-float32-float32-int32` | 2.208 | torch-compile | 2.080 | 0.9420 |
| `dsv4-flash-kv-tail-bfloat16-float32-float32` | 2.016 | flash-attn | 1.952 | 0.9683 |
| `llama3-8b-decode-bfloat16-float32-float32-int64` | 2.240 | torch-compile | 2.176 | 0.9714 |
| `varlen-offsets-bfloat16-bfloat16-bfloat16-int32-int32` | 21.377 | flash-attn | 20.865 | 0.9761 |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.490 | flash-attn | 30.818 | 0.9787 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1358.610 | vllm | 1282.000 | 0.9436 |
| `ds-r1-down-4k` | 771.768 | vllm | 736.600 | 0.9544 |
| `ds-r1-down-b1024` | 225.967 | vllm | 216.014 | 0.9560 |
| `llama-70b-up-4k` | 1392.510 | vllm | 1353.110 | 0.9717 |
| `ds-r1-up-4k` | 789.816 | vllm | 776.057 | 0.9826 |

### KDAFwdOp

Benchmark `benchmarks.ops.bench_kda`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `kda-tp1-decode-b128-bfloat16` | 143.105 | fla | 135.426 | 0.9463 |
| `kda-tp1-decode-b64-bfloat16` | 75.297 | fla | 71.809 | 0.9537 |
| `kda-tp1-decode-b32-bfloat16` | 39.456 | fla | 37.791 | 0.9578 |
| `glm-5.3-flash-pf-pool-bfloat16` | 583.420 | vllm-kimi | 563.341 | 0.9656 |
| `kda-tp8-decode-b256-bfloat16` | 39.104 | fla | 37.794 | 0.9665 |

### ConcatFwdOp

Benchmark `benchmarks.ops.bench_concat`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `uneven-cols-bfloat16.float16.bfloat16` | 24.671 | torch-compile | 23.615 | 0.9572 |
| `qwen36-mtp-decode-4-bfloat16.bfloat16` | 1.185 | torch-compile | 1.152 | 0.9722 |

### GDNFwdOp

Benchmark `benchmarks.ops.bench_gdn`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-dec-pool-bfloat16` | 70.531 | vllm | 67.554 | 0.9578 |
| `qwen3.6-27b-dec-pool-bfloat16` | 103.108 | vllm | 101.316 | 0.9826 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.938 | fa3 | 439.531 | 0.9704 |

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.706 | cublaslt-best | 51.425 | 0.9757 |
| `ds-v4-flash-comp-1024-bfloat16-float32` | 100.130 | cublaslt-best | 99.043 | 0.9891 |

### AvgPool1dFwdOp

Benchmark `benchmarks.ops.bench_pool`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `audio-downsample-float32` | 4.385 | torch-compile | 4.321 | 0.9855 |

### IsinfFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `16M-bfloat16` | 12.448 | torch-compile | 12.288 | 0.9871 |

### Conv2dFwdOp

Benchmark `benchmarks.ops.bench_convolution`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `deeplabv3-aspp-float16` | 81.854 | torch-compile | 80.861 | 0.9879 |

### GQAVarlenFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-chunk-decodes-bfloat16` | 207.714 | fa3 | 205.330 | 0.9885 |

### ClampFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `cnn-feat-channel-bounds-bfloat16` | 12.672 | torch-compile | 12.544 | 0.9899 |

### FusedAddRMSNormFwdOp

Benchmark `benchmarks.ops.bench_norm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `qwen3.6-35b-a3b-prefill-bfloat16` | 16.050 | flashinfer | 15.890 | 0.9900 |

