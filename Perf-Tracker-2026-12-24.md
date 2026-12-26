# Perf Tracker 2026-12-24

Nightly run [51375852849](https://github.com/tile-ai/TileOPs/actions/runs/51375852849), commit [`91b3d477f`](https://github.com/tile-ai/TileOPs/commit/91b3d477f70f060144fe5bdc1555955d67bddf70), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:408a17617c406585f4ee01f4a05b3bb68d5171a686aabe02dbd8fbb6b7e49c31`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

**What was measured or compared changed since the previous nightly:**

- `baseline_l2_flush, 31 rows`: `None` -> `triton-read-evict-last-2x-l2-drained`
- `baseline_l2_flush, 569 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `baseline_timing, 600 rows`: `None` -> `cupti`
- `deepgemm_l2_flush, 18 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `deepgemm_timing, 18 rows`: `None` -> `cupti`
- `flashinfer-cutlass_l2_flush, 44 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `flashinfer-cutlass_timing, 44 rows`: `None` -> `cupti`
- `flashinfer_l2_flush, 7 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `flashinfer_timing, 7 rows`: `None` -> `cupti`
- `quack_l2_flush, 5 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `quack_timing, 5 rows`: `None` -> `cupti`
- `staged_l2_flush, 4 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `staged_timing, 4 rows`: `None` -> `cupti`
- `tilekernels_l2_flush, 27 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `tilekernels_timing, 27 rows`: `None` -> `cupti`
- `tileops_l2_flush, 602 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `tileops_timing, 602 rows`: `None` -> `cupti`
- `torch-compile_l2_flush, 454 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `torch-compile_timing, 454 rows`: `None` -> `cupti`
- `torch-cublas_l2_flush, 5 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `torch-cublas_timing, 5 rows`: `None` -> `cupti`
- `torch-cufft_l2_flush, 10 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `torch-cufft_timing, 10 rows`: `None` -> `cupti`
- `torch-grouped-mm_l2_flush, 14 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `torch-grouped-mm_timing, 14 rows`: `None` -> `cupti`
- `torch-ref_l2_flush, 27 rows`: `None` -> `triton-read-evict-last-2x-l2-drained`
- `torch-ref_l2_flush, 50 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `torch-ref_timing, 77 rows`: `None` -> `cupti`
- `torch_l2_flush, 17 rows`: `None` -> `triton-read-evict-last-2x-l2-drained`
- `torch_l2_flush, 399 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `torch_timing, 416 rows`: `None` -> `cupti`
- `vllm-triton_l2_flush, 11 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `vllm-triton_timing, 11 rows`: `None` -> `cupti`
- `vllm_l2_flush, 101 rows`: `None` -> `triton-read-evict-last-2x-l2-held`
- `vllm_timing, 101 rows`: `None` -> `cupti`

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 1 of 212 |
| Rows behind | 1 of 2026 |
| By label | P0 0, P1 0, P2 0, P3 0, P4 1 |
| Failed rows | 0 |

Since nightly run [51103277031](https://github.com/tile-ai/TileOPs/actions/runs/51103277031):

- Newly behind: none
- Caught up: none
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9679 | 1 of 43 | 30 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.864 | cublaslt-best | 51.168 | 0.9679 |

