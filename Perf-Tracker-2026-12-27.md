# Perf Tracker 2026-12-27

Nightly run [51971955150](https://github.com/tile-ai/TileOPs/actions/runs/51971955150), commit [`08c48ade4`](https://github.com/tile-ai/TileOPs/commit/08c48ade431b385ebb8b4e687f60f4a335a9f7a8), NVIDIA H200, CUDA 13.2, driver 610.57.04, torch 2.14.0+cu132, TileLang 0.1.16, image `ghcr.io/tile-ai/tileops-ci-runner@sha256:408a17617c406585f4ee01f4a05b3bb68d5171a686aabe02dbd8fbb6b7e49c31`. Times are CUPTI `device_busy_ms`.

A row is behind when its fastest comparator's time over TileOPs' time is below 0.99. A row whose fastest comparator takes under 10 us is behind only if it was also below that ratio the night before. An op is labelled by its worst row: P0 < 0.50, P1 < 0.80, P2 < 0.90, P3 < 0.95, P4 < 0.99.

## Summary

| Measure | Value |
| --- | --- |
| Ops behind | 1 of 213 |
| Rows behind | 2 of 2042 |
| By label | P0 0, P1 0, P2 0, P3 0, P4 1 |
| Failed rows | 0 |

Since nightly run [51811083499](https://github.com/tile-ai/TileOPs/actions/runs/51811083499):

- Newly behind: none
- Caught up: `SignFwdOp`, `WhereFwdOp`
- Not measured tonight: none

## Queue

Nightlies behind counts the consecutive nightlies, up to 30, in which the op had a row behind.

| # | Op | Category | Label | Worst ratio | Rows behind | Nightlies behind |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [GEMMFwdOp](#gemmfwdop) | gemm | P4 | 0.9501 | 2 of 44 | 30 |

## Rows behind

### GEMMFwdOp

Benchmark `benchmarks.ops.bench_gemm`.

| Workload | TileOPs (us) | Fastest comparator | Comparator (us) | Ratio |
| --- | ---: | --- | ---: | ---: |
| `ds-v4-flash-router-4k-bfloat16-float32` | 17.984 | cublaslt-best | 17.087 | 0.9501 |
| `ds-v4-flash-comp-512-bfloat16-float32` | 52.928 | cublaslt-best | 51.184 | 0.9670 |

