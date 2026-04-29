# exr-inspector

**Serverless EXR metadata extraction for VAST DataEngine.**

exr-inspector is a VAST DataEngine function that automatically extracts metadata, channels (AOVs), and header attributes from OpenEXR files as they are ingested into a VAST S3 bucket. Results are persisted to VAST DataBase with deterministic vector embeddings for similarity search.

## How It Works

```
EXR file uploaded to S3 bucket
  --> VAST DataEngine ElementCreated trigger (.exr suffix filter)
    --> exr-inspector function container
      --> S3 Range GET (first 256KB only - header bytes, not full file)
      --> Parses headers with OpenImageIO (no pixel data transferred)
      --> Computes deterministic vector embeddings
      --> Persists to 4 VAST DataBase tables (auto-created)
      --> Returns structured JSON result
```

Uses S3 Range GET to fetch only the EXR header (~256KB) instead of downloading the full file (10MB-2GB). This enables processing thousands of files concurrently with minimal ephemeral disk and S3 bandwidth.

## What It Extracts

| Scope | Fields |
|-------|--------|
| **File** | Part count, deep flag, file size, modification time, frame number |
| **Parts** | Width, height, display dimensions, data offsets, compression, tiling, color space, render software, pixel aspect ratio, line order |
| **Channels** | Name (AOV layer), layer name, component name, type (HALF/FLOAT/UINT), x/y sampling rates |
| **Attributes** | All EXR header attributes: chromaticities, color space, owner, software, frame rate, timecode, camera matrices, etc. |

## Requirements

- **VAST Cluster** 5.4+ with DataEngine enabled
- **vastde CLI** v5.4.1+
- **Docker** with `min-api-version: "1.38"` in daemon config
- **Python** 3.12 (container runtime)
- **S3 bucket** with DataEngine element trigger configured
- **Database-enabled bucket** for VAST DataBase persistence

## Wiki Pages

- [[Deployment Guide]] - Build, push, and deploy the function
- [[Architecture]] - Event flow, handler design, and design decisions
- [[Database Schema]] - Table definitions, Trino queries, and vector search
- [[Configuration]] - Environment variables reference
- [[Performance Optimization]] - Scaling for production throughput
- [[Troubleshooting]] - Common issues and solutions

> **Looking at multi-format frame metadata or AOV-level grouping?**
> See [`frame-metadata-extractor`](https://github.com/ssotoa70/frame-metadata-extractor)
> — the multi-format (EXR/DPX/TIFF/PNG/TGA/HDR/JPEG2000/Cineon)
> successor that adds first-class AOV records (cryptomatte rollup, light
> groups, stereo views, color-space classification, per-frame size).
> Side-by-side comparison and migration guide:
> [vs exr-inspector](https://github.com/ssotoa70/frame-metadata-extractor/wiki/vs-exr-inspector).

## Quick Start

```bash
git clone https://github.com/ssotoa70/exr_inspector.git
cd exr_inspector
pip install -r functions/exr_inspector/requirements.txt
pytest functions/exr_inspector/test_vast_db_persistence.py -v
```

See [[Deployment Guide]] for full instructions.
