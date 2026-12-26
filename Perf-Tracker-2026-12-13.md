# Perf Tracker 2026-12-13

Nightly run [48994829508](https://github.com/tile-ai/TileOPs/actions/runs/48994829508), commit [`a0ed4f839`](https://github.com/tile-ai/TileOPs/commit/a0ed4f8397d33d63a110479ad45ff34fd75bce19), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner:cuda13.2-torch2.14-tilelang0.1.16`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

**What was measured or compared changed since the previous nightly:**

- `baseline_l2_flush, 7 rows`: `triton-read-evict-last-2x-l2-drained` -> `None`
- `baseline_l2_flush, 122 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `baseline_timing, 129 rows`: `cupti` -> `None`
- `fla_l2_flush, 2 rows`: `triton-read-evict-last-2x-l2-drained` -> `None`
- `fla_l2_flush, 7 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `fla_timing, 9 rows`: `cupti` -> `None`
- `flaggems_l2_flush, 31 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `flaggems_timing, 31 rows`: `cupti` -> `None`
- `flashinfer-bmm-fp8_l2_flush, 10 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `flashinfer-bmm-fp8_timing, 10 rows`: `cupti` -> `None`
- `flashmla_l2_flush, 20 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `flashmla_timing, 20 rows`: `cupti` -> `None`
- `quack_l2_flush, 9 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `quack_timing, 9 rows`: `cupti` -> `None`
- `tileops_l2_flush, 129 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `tileops_timing, 129 rows`: `cupti` -> `None`
- `torch-autograd_l2_flush, 6 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `torch-autograd_timing, 6 rows`: `cupti` -> `None`
- `torch-compile_l2_flush, 72 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `torch-compile_timing, 72 rows`: `cupti` -> `None`
- `torch-cublas_l2_flush, 9 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `torch-cublas_timing, 9 rows`: `cupti` -> `None`
- `torch-cudnn_l2_flush, 8 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `torch-cudnn_timing, 8 rows`: `cupti` -> `None`
- `torch-dequantized-matmul_l2_flush, 3 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `torch-dequantized-matmul_timing, 3 rows`: `cupti` -> `None`
- `torch-fp32-ref_l2_flush, 10 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `torch-fp32-ref_timing, 10 rows`: `cupti` -> `None`
- `torch-native-batch-norm_l2_flush, 6 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `torch-native-batch-norm_timing, 6 rows`: `cupti` -> `None`
- `torch_l2_flush, 5 rows`: `triton-read-evict-last-2x-l2-drained` -> `None`
- `torch_l2_flush, 59 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `torch_timing, 64 rows`: `cupti` -> `None`

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 10 of 206 |
| Rows behind | 11 of 1887 |
| By label | P0 0, P1 0, P2 0, P3 0, P4 10 |
| Failed rows | 129 |

Since nightly run [48819999292](https://github.com/tile-ai/TileOPs/actions/runs/48819999292):

- Newly behind: `BitwiseOrFwdOp`, `GEMMFP8FwdOp`, `LerpFwdOp`, `MaximumFwdOp`, `MinimumFwdOp`
- Caught up: `FusedMoEExpertsFwdOp`, `SignFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9650 | 1 of 41 | 30 |
| 2 | [GQAPagedFwdOp](#gqapagedfwdop) | attention | P4 | 0.9720 | 1 of 45 | 26 |
| 3 | [GEMMW4A8FwdOp](#gemmw4a8fwdop) | gemm | P4 | 0.9830 | 1 of 111 | 26 |
| 4 | [MinimumFwdOp](#minimumfwdop) | elementwise | P4 | 0.9839 | 1 of 10 | 1 |
| 5 | [LerpFwdOp](#lerpfwdop) | elementwise | P4 | 0.9846 | 1 of 17 | 1 |
| 6 | [RoPECosSinFwdOp](#ropecossinfwdop) | rope | P4 | 0.9847 | 1 of 13 | 30 |
| 7 | [MaximumFwdOp](#maximumfwdop) | elementwise | P4 | 0.9853 | 1 of 10 | 1 |
| 8 | [WhereFwdOp](#wherefwdop) | elementwise | P4 | 0.9860 | 2 of 5 | 3 |
| 9 | [BitwiseOrFwdOp](#bitwiseorfwdop) | elementwise | P4 | 0.9863 | 1 of 13 | 1 |
| 10 | [GEMMFP8FwdOp](#gemmfp8fwdop) | gemm | P4 | 0.9890 | 1 of 57 | 1 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.992 | cublaslt-best | 51.136 | 0.9650 |

### GQAPagedFwdOp

Benchmark `benchmarks.ops.bench_gqa`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-8b-fp8-prefill-float8_e4m3fn-float8_e4m3fn-bfloat16` | 452.291 | fa3 | 439.636 | 0.9720 |

### GEMMW4A8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-down-4k` | 1304.860 | vllm | 1282.650 | 0.9830 |

### MinimumFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `cnn-feat-broadcast-float32` | 23.969 | torch-compile | 23.584 | 0.9839 |

### LerpFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `cnn-feat-broadcast-float32` | 23.953 | torch-compile | 23.584 | 0.9846 |

### RoPECosSinFwdOp

Benchmark `benchmarks.ops.bench_rope`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama3-8b-prefill-bfloat16-bfloat16-bfloat16` | 31.328 | flash-attn | 30.849 | 0.9847 |

### MaximumFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `cnn-feat-broadcast-float32` | 23.936 | torch-compile | 23.584 | 0.9853 |

### WhereFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `attn-causal-mask-float32` | 63.056 | torch-compile | 62.176 | 0.9860 |
| `16M-float32` | 48.416 | torch-compile | 47.825 | 0.9878 |

### BitwiseOrFwdOp

Benchmark `benchmarks.ops.bench_elementwise`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `cnn-feat-broadcast-int64` | 48.032 | torch-compile | 47.377 | 0.9863 |

### GEMMFP8FwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `llama-70b-qkv-b16-float8_e4m3fn-bfloat16` | 23.328 | torch-scaled-mm | 23.072 | 0.9890 |

## Failed rows

| Op | Benchmark | Workload | Message |
| --- | --- | --- | --- |
| - | `benchmarks.ops.bench_argreduce` | `3d-non-last-axis-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_argreduce` | `3d-non-last-axis-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_argreduce` | `hidden-state-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_argreduce` | `hidden-state-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_argreduce` | `llama-2-lm-head-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_argreduce` | `llama-2-lm-head-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_argreduce` | `llama-8b-lm-head-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_argreduce` | `llama-8b-lm-head-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_argreduce` | `lm-head-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_argreduce` | `lm-head-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_argreduce` | `lm-head-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_batch_norm` | `large-spatial-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_batch_norm` | `large-spatial-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_batch_norm` | `resnet-fc-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_batch_norm` | `resnet-fc-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_batch_norm` | `resnet-stage1-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_batch_norm` | `resnet-stage1-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_batch_norm` | `resnet-stage2-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_batch_norm` | `resnet-stage2-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_batch_norm` | `resnet-stage3-eval-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_batch_norm` | `resnet-stage3-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_batch_norm` | `resnet-stage3-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_batch_norm` | `resnet-stage3-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_batch_norm` | `resnet-stage3-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_batch_norm` | `resnet-stem-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `ds-v4-flash-wo-a-40` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `ds-v4-flash-wo-a-64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `ds-v4-flash-wo-a-decode` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `mha-decode-pv-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `mha-decode-pv-float8_e4m3fn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `mha-decode-pv-nk-float8_e4m3fn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `mha-decode-qk-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `mha-decode-qk-float8_e4m3fn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `mha-decode-qk-nk-float8_e4m3fn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `moe-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `moe-prefill-float8_e4m3fn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `moe-prefill-nk-float8_e4m3fn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `square-128-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `square-1k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `square-1k-float8_e4m3fn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `square-1k-nk-float8_e4m3fn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `square-256-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `square-2k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `square-2k-float8_e4m3fn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `square-2k-nk-float8_e4m3fn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `square-4k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_bmm` | `square-512-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_cumulative` | `few-long-seq-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_cumulative` | `few-long-seq-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_cumulative` | `hidden-state-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_cumulative` | `hidden-state-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_cumulative` | `hidden-state-bfloat16-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_cumulative` | `hidden-state-bfloat16-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_cumulative` | `llama-13b-hidden-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_cumulative` | `llama-13b-hidden-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_cumulative` | `long-seq-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_cumulative` | `long-seq-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_deltanet` | `decode-continued-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_deltanet` | `prefill-12k-continued-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_deltanet` | `prefill-16k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_deltanet` | `prefill-2k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_deltanet` | `prefill-3000-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_deltanet` | `prefill-4k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_deltanet` | `prefill-8k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_deltanet` | `varlen-4x1k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_deltanet` | `varlen-ragged-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_decode` | `ds-v32-kv2k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_decode` | `ds-v32-kv4k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_decode` | `mla-d512-h128-kv8k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_decode` | `mla-d512-h64-kv32k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_decode` | `mla-d512-h64-kv48k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_decode` | `mla-d512-h64-kv64k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_decode` | `mla-d512-h64-kv8k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_decode` | `mla-d576-h128-kv128k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_decode` | `mla-d576-h128-kv32k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_decode` | `mla-d576-h128-kv64k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_decode` | `mla-d576-h128-kv8k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_decode` | `mla-d576-h128-kv96k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_paged` | `ds-v32-32k-uint8` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_paged` | `ds-v32-mtp-128k-uint8` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_paged` | `ds-v32-tp2-1k-uint8` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_paged` | `dsv4-flash-csa-b64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_paged` | `dsv4-flash-csa-mtp-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_paged` | `dsv4-flash-hca-b64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_paged` | `glm-5.3-flash-b64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_dsa_paged` | `glm-5.3-flash-mtp-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-number-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-number-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-number-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `attn-padding-bool-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `attn-padding-mask-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `attn-padding-mask-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `attn-padding-number-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `attn-padding-number-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-deep-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bias-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-bias-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |

