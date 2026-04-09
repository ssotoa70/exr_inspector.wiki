# Troubleshooting

## Build Issues

### "client version 1.38 is too old"
vastde embeds Docker client API 1.38; Docker Desktop v4.40+ requires 1.40.
**Fix:** Add `{"min-api-version": "1.38"}` to Docker Engine config.

### "skip_image_validation: Extra inputs are not permitted"
Bug in vastde v5.5.0-dev against VMS 5.4.
**Fix:** Use vastde v5.4.1 or create function via VMS UI.

### "run-image does not exist on the daemon"
CNB run image not cached. **Fix:**
```bash
docker pull --platform linux/amd64 docker.io/paketobuildpacks/run-jammy-full:0.1.76
docker tag docker.io/paketobuildpacks/run-jammy-full:0.1.76 \
  110450271409.dkr.ecr.eu-west-1.amazonaws.com/docker.io/paketobuildpacks/run-jammy-full:0.1.76
```

## Deployment Issues

### RevisionMissing
Container fails to start on K8s.
- **Missing Dockerfile.fix layer** - apply it after `vastde functions build`
- **Cached old image** - use unique version tags, not `:latest`
- **Local revision** - uncheck "Make local revision" in VMS UI

### Pipeline 500 on create
Bug in vastde v5.4.1 pipeline API. **Fix:** Create pipeline via VMS UI.

### Pipeline stuck InProgress
Normal for first deploy (pulling ~1.7GB image). Wait 5-10 minutes.

## Runtime Issues

### OpenImageIO: NOT AVAILABLE
Python bindings missing. **Fix:** Ensure `requirements.txt` has `OpenImageIO>=2.2`.

### ConnectionResetError after ~35 files
VastDB session created per-event. **Fix (v1.3.0):** Session reused from `init()`.

### TabularMismatchColumnType
Schema mismatch between DDL and insert. **Fix:** Use a new schema name (auto-created fresh).

### 403 on DataBase insert
- Check identity policy has `s3:Tabular*` on the DB bucket
- Check `S3_ENDPOINT` has no trailing slash (causes `//` in URL)

### file_path_normalized stores `/workspace/<filename>` instead of VAST view path
`_normalize_path()` was calling `pathlib.Path.resolve()` which resolved the path against the container filesystem (`/workspace/`).
**Fixed** in commit `d590baa`: `_normalize_path()` now does pure string normalization (lowercase, forward slashes, no trailing slash) without touching the filesystem. `handler()` now reads `elementpath` from event extensions and uses it as `file_path` so the VAST view path is stored.
**If you have stale rows:** query `files` where `file_path_normalized LIKE '/workspace/%'` and re-ingest those files to generate correct entries.

### frame_number is NULL
Filename doesn't match pattern `[._](\d{3,8})\.exr$`.
Matches: `pixar_0001.exr`, `beauty.1001.exr`
No match: `pixar.exr`, `frame1.exr`

## Monitoring

```bash
vastde pipelines list                              # Status
vastde logs get $PIPELINE --since 5m               # Recent logs
vastde logs get $PIPELINE --since 30m --severity ERROR  # Errors only
vastde logs tail $PIPELINE                         # Live tail
```
