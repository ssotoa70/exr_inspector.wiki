# Architecture

## Overview

exr-inspector is a stateless serverless function on VAST DataEngine. It processes OpenEXR files as they are ingested into a VAST S3 bucket, extracting structural metadata without reading pixel data.

## Event Flow

```
                    VAST S3 Bucket
                         |
                    [.exr uploaded]
                         v
              DataEngine Element Trigger
            (ElementCreated, suffix: .exr)
                         |
                    [VastEvent]
                         v
               exr-inspector container
              +-------------------------+
              |  init(ctx)              |
              |    - S3 client (boto3)  |
              |    - VastDB session     |
              |    - DDL table check    |
              +-------------------------+
              |  handler(ctx, event)    |
              |    1. Parse VastEvent   |
              |    2. Extract bucket/key|
              |    3. Range GET header  |
              |       (256KB only)      |
              |    4. Inspect EXR       |
              |    5. Persist to DB     |
              |    6. Cleanup temp file |
              +-------------------------+
                    |            |
                    v            v
              VAST S3       VAST DataBase
          (range GET)    (4 tables, vectors)
```

## Handler Lifecycle

### init(ctx) - Container Startup (runs once)

Creates three global resources reused for all requests:
1. **boto3 S3 client** - connection pool (25 connections, adaptive retries)
2. **VastDB session** - persistent TCP connection to VAST DataBase
3. **DDL verification** - schema and tables created if they don't exist

### handler(ctx, event) - Per-Request

1. **Parse event** - `VastEvent` with `event.as_element_event()` extracts `bucket` and `object_key` from `elementpath`
2. **Validate** - Checks `.exr` suffix
3. **Fetch header** - Single S3 Range GET (256KB). File size from `Content-Range` header.
4. **Inspect** - OpenImageIO parses headers from temp file. Iterates subimages.
5. **Persist** - Vector embeddings + PyArrow conversion + VAST DataBase insert
6. **Cleanup** - Deletes ~256KB temp file

## Event Model

```python
if event.type == "Element":
    element_event = event.as_element_event()
    bucket = element_event.bucket          # From elementpath
    key = element_event.object_key         # From elementpath
    # VAST view path — used as file_path stored in DB
    elementpath = element_event.extensions.get("elementpath")
```

`elementpath` is the actual VAST storage path (e.g. `/views/renders/shot010/beauty.0001.exr`). It is used as `file_path` in the database so that `file_path_normalized` reflects the real VAST view path, not a container filesystem path. When `elementpath` is absent (e.g. test invocations via data payload), the S3 object key is used as fallback.

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| **S3 Range GET (256KB)** | Only fetches header, not full file. ~256KB vs ~2GB per pod. |
| **Session reuse in init()** | All connections created once per pod lifetime. |
| **Unordered delivery** | EXR files are independent. Concurrent processing. |
| **Deterministic embeddings** | No ML model dependency in container. |
| **Idempotent upsert** | SELECT before INSERT prevents duplicates on re-ingestion. |
| **Auto-provisioning tables** | Self-contained function. No manual setup. |
| **Denormalized file_path** | Avoids JOINs for common queries. |

## Scalability

| Metric | Per Pod | 20 Pods |
|--------|---------|---------|
| S3 data per file | ~256KB | ~256KB |
| Ephemeral disk | ~256KB | ~5MB total |
| Processing time | <100ms | 5,000 files in ~30s |

See [[Performance Optimization]] for scaling configuration.
