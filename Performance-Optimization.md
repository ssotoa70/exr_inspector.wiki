# Performance Optimization

## Baseline

First live test (v1.2.x): **2.3 files/sec** (~138 files/min), single pod, ordered delivery.

## Optimizations (v1.3.0)

### P0 - Critical (3,000 files/min)

| Change | Impact |
|--------|--------|
| VastDB session reuse in `init()` | Fixes ConnectionResetError, ~2x throughput |
| DDL check in `init()` only | Removes 5 round-trips per event |
| Unordered delivery | Concurrent processing within pods |

### P1 - Scale Out (14,400 files/min)

| Change | Impact |
|--------|--------|
| Concurrency min=5, max=20 | Linear scale-out |
| Eliminate HEAD request | -1 HTTP round-trip per file |
| boto3 pool (25 connections) | Better connection reuse |
| Log level WARNING | Reduce 75K log lines/min |
| RPS factor 10 | Faster autoscaling |

### P2 - Batch Mode (24,000 files/min) — Planned

| Change | Impact |
|--------|--------|
| Batch 50 files per transaction | 50x fewer transactions |
| Event Broker partition tuning | Better distribution |

## Throughput Targets

| Stage | Per Pod | Pods | Files/min |
|-------|---------|------|-----------|
| Baseline | 2.3/s | 1 | ~138 |
| P0 | 10/s | 5 | ~3,000 |
| P0+P1 | 12/s | 20 | ~14,400 |
| P0+P1+P2 | 20/s | 20 | ~24,000 |

## Key Design Choices

1. **S3 Range GET** - 256KB header, not full 2GB file
2. **Session reuse** - S3 + VastDB created once per pod
3. **DDL in init()** - Table check runs once, not per event
4. **No HEAD request** - File size from Content-Range header
5. **Connection pooling** - boto3 pool of 25 with adaptive retries
6. **Unordered delivery** - Events processed concurrently
