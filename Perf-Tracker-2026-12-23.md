# Perf Tracker 2026-12-23

Nightly run [51103277031](https://github.com/tile-ai/TileOPs/actions/runs/51103277031), commit [`3d0b27e4f`](https://github.com/tile-ai/TileOPs/commit/3d0b27e4fc197ba7e32b71fedb90d30de52c8be3), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:408a17617c406585f4ee01f4a05b3bb68d5171a686aabe02dbd8fbb6b7e49c31`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

**What was measured or compared changed since the previous nightly:**

- `baseline_l2_flush, 31 rows`: `triton-read-evict-last-2x-l2-drained` -> `None`
- `baseline_l2_flush, 569 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `baseline_timing, 600 rows`: `cupti` -> `None`
- `deepgemm_l2_flush, 18 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `deepgemm_timing, 18 rows`: `cupti` -> `None`
- `flashinfer-cutlass_l2_flush, 44 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `flashinfer-cutlass_timing, 44 rows`: `cupti` -> `None`
- `flashinfer_l2_flush, 7 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `flashinfer_timing, 7 rows`: `cupti` -> `None`
- `quack_l2_flush, 5 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `quack_timing, 5 rows`: `cupti` -> `None`
- `staged_l2_flush, 4 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `staged_timing, 4 rows`: `cupti` -> `None`
- `tilekernels_l2_flush, 27 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `tilekernels_timing, 27 rows`: `cupti` -> `None`
- `tileops_l2_flush, 602 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `tileops_timing, 602 rows`: `cupti` -> `None`
- `torch-compile_l2_flush, 454 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `torch-compile_timing, 454 rows`: `cupti` -> `None`
- `torch-cublas_l2_flush, 5 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `torch-cublas_timing, 5 rows`: `cupti` -> `None`
- `torch-cufft_l2_flush, 10 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `torch-cufft_timing, 10 rows`: `cupti` -> `None`
- `torch-grouped-mm_l2_flush, 14 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `torch-grouped-mm_timing, 14 rows`: `cupti` -> `None`
- `torch-ref_l2_flush, 27 rows`: `triton-read-evict-last-2x-l2-drained` -> `None`
- `torch-ref_l2_flush, 50 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `torch-ref_timing, 77 rows`: `cupti` -> `None`
- `torch_l2_flush, 17 rows`: `triton-read-evict-last-2x-l2-drained` -> `None`
- `torch_l2_flush, 399 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `torch_timing, 416 rows`: `cupti` -> `None`
- `vllm-triton_l2_flush, 11 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `vllm-triton_timing, 11 rows`: `cupti` -> `None`
- `vllm_l2_flush, 101 rows`: `triton-read-evict-last-2x-l2-held` -> `None`
- `vllm_timing, 101 rows`: `cupti` -> `None`

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 1 of 123 |
| Rows behind | 2 of 1421 |
| By label | P0 0, P1 0, P2 0, P3 0, P4 1 |
| Failed rows | 602 |

Since nightly run [50840552099](https://github.com/tile-ai/TileOPs/actions/runs/50840552099):

- Newly behind: none
- Caught up: none
- Not measured tonight: `SignFwdOp`, `WhereFwdOp`

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9680 | 2 of 43 | 30 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.960 | cublaslt-best | 51.264 | 0.9680 |
| `ds-v3-prefill-o-proj-bfloat16` | 1243.490 | cublaslt-best | 1215.750 | 0.9777 |

## Failed rows

| Op | Benchmark | Workload | Message |
| --- | --- | --- | --- |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-int64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-max-only-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-max-only-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-min-only-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-min-only-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-number-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-number-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-number-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-number-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-number-max-only-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-number-min-only-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-scalar-weight-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `16M-scalar-weight-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-max-only-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-min-only-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-number-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `256M-number-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `attn-causal-mask-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `attn-causal-mask-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `attn-padding-bool-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `attn-padding-mask-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `attn-padding-mask-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `attn-padding-number-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `attn-padding-number-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `bounded-conv-feat-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `bounded-hidden-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-int64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-int64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-broadcast-int64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-channel-bounds-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-channel-bounds-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-channel-weight-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-channel-weight-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `cnn-feat-deep-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `flat-prime-length-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `gan-feat-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `gan-feat-deep-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-10k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-4k-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-4k-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-decode-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-int64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-int64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `hidden-state-prefill-int64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-int64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-int64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `linear-bias-int64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bias-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bias-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bias-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-bool` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-int64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-int64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-ffn-int64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-7b-hidden-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-8b-ffn-decode-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-8b-ffn-decode-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-8b-ffn-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `llama-8b-ffn-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `mbv3-se-gate-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `mbv3-se-gate-deep-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `mbv3-stage2-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `mbv3-stage3-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `mlp-hidden-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `mlp-hidden-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `mlp-hidden-wide-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `mlp-hidden-wide-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-bias-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-bias-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-bias-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `phi-2-ffn-int32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `ragged-chan-broadcast-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `snn-fc-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `snn-fc-wide-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `unaligned-row-bias-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `unaligned-same-shape-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `yolo-p3-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_elementwise` | `yolo-p4-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_embedding` | `dsv4-flash-prefill-int64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_embedding` | `dsv4-flash-tid2eid-int64-int64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_embedding` | `glm-5.3-flash-prefill-int64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_embedding` | `llama3-8b-prefill-int32-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_embedding` | `llama3-8b-prefill-int64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_embedding` | `ngram-table-64bit-int64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_embedding` | `qwen3.6-27b-decode-b64-int64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_embedding` | `qwen3.6-27b-prefill-32k-int64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_embedding` | `qwen3.6-27b-prefill-int64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_embedding` | `qwen3.6-35b-a3b-prefill-int64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_embedding` | `qwen3.6-vision-pos-int64-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_embedding` | `qwen3.8-flash-prefill-int64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fft` | `fnet-512-complex64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fft` | `latency-4k-complex64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fft` | `longconv-16k-complex64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fft` | `longconv-64k-complex64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fft` | `scientific-1m-complex128` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fft` | `shortconv-64-complex64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fft` | `spectrogram-1k-b300-complex64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fft` | `spectrogram-1k-complex64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fft` | `throughput-4k-complex128` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fft` | `throughput-4k-complex64` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp4_quant` | `dsv4-flash-idx-k-1k` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp4_quant` | `dsv4-flash-idx-k-3000` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp4_quant` | `dsv4-flash-idx-q-32k` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp4_quant` | `dsv4-flash-idx-q-4k` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp4_quant` | `dsv4-flash-idx-q-t1` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp4_quant` | `dsv4-flash-q-4k-quant` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_index_query` | `dsv4-flash-decode-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_index_query` | `dsv4-flash-prefill-3000-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_index_query` | `dsv4-flash-prefill-32k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_index_query` | `dsv4-flash-prefill-4k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_index_query` | `dsv4-flash-prefill-4k-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `chunk-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `chunk-prefill-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `chunk-prefill-kscale-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `context-chunk-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `ds-v32-decode-b1-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `index-q2048-ctx131072-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `index-q2048-ctx16384-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `index-q2048-ctx32768-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `index-q2048-ctx4096-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `index-q2048-ctx65536-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `index-q2048-ctx8192-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `index-q4096-ctx131072-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `index-q4096-ctx16384-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `index-q4096-ctx32768-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `index-q4096-ctx4096-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `index-q4096-ctx65536-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `index-q4096-ctx8192-float8_e4m3fn` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_lightning_indexer` | `short-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant` | `dsv3-act-decode-out-bfloat16-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant` | `dsv3-act-prefill-bfloat16-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant` | `dsv4-flash-kv-fq-m1-bfloat16-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant` | `dsv4-flash-kv-fq-m4k-bfloat16-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant` | `dsv4-flash-n1024-m4k-bfloat16-float8_e8m0fnu` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant` | `dsv4-flash-n2048-m3000-bfloat16-float8_e8m0fnu` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant` | `dsv4-flash-n4096-m1-bfloat16-float8_e8m0fnu` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant` | `dsv4-flash-n4096-m32k-bfloat16-float8_e8m0fnu` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant` | `dsv4-flash-n4096-m4k-bfloat16-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant` | `dsv4-flash-n4096-m4k-bfloat16-float8_e8m0fnu` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant` | `dsv4-flash-n8192-m4k-bfloat16-float8_e8m0fnu` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant` | `kv-index-flat-4k-float32-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant` | `kv-index-flat-8k-bfloat16-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant` | `kv-index-flat-ctx-chunk-bfloat16-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant_per_block` | `ds-v3-expert-gate-up-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant_per_block` | `ds-v3-expert-gate-up-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant_per_block` | `ds-v3-mlp-down-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant_per_block` | `gpt-oss-expert-down-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant_per_block` | `qwen3-235b-qkv-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fp8_quant_per_block` | `ragged-k-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_gated` | `dsv4-flash-routed-32k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_gated` | `dsv4-flash-routed-4k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_gated` | `dsv4-flash-routed-t1-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_gated` | `dsv4-flash-shared-4k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_gated` | `llama-8b-decode-tanh-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_gated` | `llama-8b-ffn-decode-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_gated` | `llama-8b-ffn-decode-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_gated` | `llama-8b-ffn-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_gated` | `llama-8b-ffn-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_gated` | `llama-8b-prefill-tanh-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_gated` | `qwen3-8b-swiglu-b32-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `ds-v3-grouped-decode-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `ds-v3-grouped-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `ds-v3-grouped-t1-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `ds-v3-grouped-t128-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `ds-v3-grouped-t2048-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `ds-v3-grouped-t32-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `ds-v3-grouped-t4096-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `ds-v3-grouped-t512-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `ds-v3-grouped-t64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `ds-v3-t32-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `ds-v3-t4096-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `glm45-t1-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `glm45-t128-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `glm45-t2048-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `glm45-t32-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `glm45-t32-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `glm45-t4096-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `glm45-t512-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `glm45-t64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `gpt-oss-120b-decode-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `gpt-oss-120b-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `gpt-oss-20b-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `kimi-k2-decode-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `kimi-k2-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `kimi-k2-t1-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `kimi-k2-t1-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `kimi-k2-t128-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `kimi-k2-t2048-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `kimi-k2-t32-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `kimi-k2-t4096-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `kimi-k2-t512-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `kimi-k2-t512-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `kimi-k2-t64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `qwen3-235b-decode-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `qwen3-235b-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `qwen3-235b-t512-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `qwen3-30b-decode-b1-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe` | `qwen3-30b-decode-b32-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe_experts` | `ds-v3-decode-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe_experts` | `ds-v3-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe_experts` | `ds-v3-t1-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe_experts` | `ds-v3-t32-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe_experts` | `ds-v3-t64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe_experts` | `gpt-oss-120b-decode-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe_experts` | `gpt-oss-120b-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe_experts` | `gpt-oss-20b-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe_experts` | `qwen3-235b-decode-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe_experts` | `qwen3-235b-prefill-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_moe_experts` | `qwen3-235b-t32-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_qk_norm_rope` | `glm-4.5-partial-rope-bfloat16-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_qk_norm_rope` | `interleaved-ragged-bfloat16-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_qk_norm_rope` | `interleaved-ragged-float16-float16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_qk_norm_rope` | `qwen3-235b-t4096-bfloat16-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_qk_norm_rope` | `qwen3-8b-t64-bfloat16-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_qk_norm_rope` | `qwen3-8b-t64-float16-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_qk_norm_rope` | `qwen3-8b-t8192-bfloat16-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_qk_norm_rope` | `qwen3.6-27b-decode-bfloat16-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_qk_norm_rope` | `qwen3.6-27b-prefill-bfloat16-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_qk_norm_rope` | `qwen3.6-35b-a3b-decode-bfloat16-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_qk_norm_rope` | `qwen3.6-35b-a3b-prefill-bfloat16-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_qk_norm_rope` | `qwen3.8-flash-decode-bfloat16-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_qk_norm_rope` | `qwen3.8-flash-prefill-bfloat16-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `ds-v3-grouped-t1-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `ds-v3-grouped-t32-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `ds-v3-grouped-t4096-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `ds-v3-grouped-t64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `ds-v3-grouped-t64-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `dsv4-flash-hash-t1-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `dsv4-flash-hash-t4096-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `dsv4-flash-t1-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `dsv4-flash-t32768-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `dsv4-flash-t4096-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `dsv4-flash-t64-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `kimi-k2-t32-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `kimi-k2-t4096-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `kimi-k2-t512-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `kimi-k2-t512-bias-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `kimi-k2-t512-bias-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `qwen3-235b-t32-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `qwen3-235b-t4096-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `qwen3-235b-t512-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `qwen3-235b-t512-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_fused_topk` | `qwen3-8-flash-next-t1-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `decode-2048-k3072` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `decode-2048-r192` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `decode-2048-s2` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `decode-3072-k4096` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `decode-3072-r448` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `decode-3072-s8` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `decode-h24-g3` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `decode-h32-g2` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `decode-k1` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `decode-k10` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `decode-k8` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `flash-next-decode` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `flash-next-decode` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `flash-next-decode` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `flash-next-decode` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `flash-next-decode` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `short-tail` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_decode` | `two-splits` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_pool_compress` | `dsv4-flash-csa-32k-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_pool_compress` | `dsv4-flash-csa-4k-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_pool_compress` | `dsv4-flash-csa-b64-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_pool_compress` | `dsv4-flash-csa-mtp-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_pool_compress` | `dsv4-flash-hca-32k-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_pool_compress` | `dsv4-flash-hca-4k-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_pool_compress` | `dsv4-flash-hca-b64-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_pool_compress` | `dsv4-flash-idx-4k-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_pool_compress` | `dsv4-flash-idx-b64-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_pool_compress` | `glm-5.3-flash-4k-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_pool_compress` | `glm-5.3-flash-b64-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_gated_pool_compress` | `glm-5.3-flash-ragged-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `decode-t32-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `decode-t32-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `decode-t32-bfloat16-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `decode-t32-ids-only-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `ds-v3-decode-down-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `ds-v3-decode-down-bfloat16-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `ds-v3-decode-mlp-up-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `ds-v3-decode-swiglu-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `ds-v3-ep8-masked-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `ds-v3-ep8-t100-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `ds-v3-ep8-t100-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `ds-v3-prefill-down-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `ds-v3-prefill-mlp-up-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `ds-v3-prefill-swiglu-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `dsv4-flash-t1-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `dsv4-flash-t1-float8_e4m3fn-float8_e8m0fnu` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `dsv4-flash-t32768-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `dsv4-flash-t4096-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `dsv4-flash-t4096-float8_e4m3fn-float8_e8m0fnu` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `glm-5.3-flash-t1-float8_e4m3fn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `gpt-oss-120b-t4096-down-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `gpt-oss-120b-t4096-up-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `gpt-oss-120b-t64-down-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `gpt-oss-120b-t64-up-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `gpt-oss-20b-t1024-down-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `gpt-oss-20b-t1024-up-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `prefill-t512-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `prefill-t512-float8_e4m3fn-float32` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `prefill-t512-ids-only-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `qwen3-30b-ep8-b1-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `qwen3-30b-ep8-b1-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `qwen3-30b-ep8-decode-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |
| - | `benchmarks.ops.bench_moe_staged` | `qwen3-30b-ep8-routed256-bfloat16` | torch.AcceleratorError: CUDA error: CUDA-capable device(s) is/are busy or unavailable |

