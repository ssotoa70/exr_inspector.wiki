# Configuration

All configuration via environment variables in the pipeline deployment.

## S3 Access

| Variable | Description |
|----------|-------------|
| `S3_ENDPOINT` | VAST S3 data VIP (e.g., `http://$DATA_VIP`) |
| `S3_ACCESS_KEY` | S3 access key |
| `S3_SECRET_KEY` | S3 secret key |

## VAST DataBase

| Variable | Description | Default |
|----------|-------------|---------|
| `VAST_DB_ENDPOINT` | DataBase endpoint | Falls back to `S3_ENDPOINT` |
| `VAST_DB_ACCESS_KEY` | DataBase access key | Falls back to `S3_ACCESS_KEY` |
| `VAST_DB_SECRET_KEY` | DataBase secret key | Falls back to `S3_SECRET_KEY` |
| `VAST_DB_BUCKET` | Database-enabled bucket | `exr-data` |
| `VAST_DB_SCHEMA` | Schema name (auto-created) | `exr_metadata` |

## Deployment Resources

| Resource | Min | Max | Notes |
|----------|-----|-----|-------|
| Concurrency | 5 | 20 | Parallel pods |
| CPU | 100m | 1000m | I/O bound workload |
| Memory | 256Mi | 512Mi | Headers + PyArrow |
| Ephemeral Disk | 50Mi | - | Temp header files |
| RPS Factor | 10 | - | Autoscaling trigger |
| Delivery | unordered | - | Concurrent processing |
| Log Level | WARNING | - | Reduce volume at scale |
| Timeout | 30s | - | Per-event timeout |

## Trigger Settings

| Setting | Value |
|---------|-------|
| Type | Element |
| Event | ElementCreated (ObjectCreated:*) |
| Source | S3 bucket for EXR ingestion |
| Suffix | `.exr` |

## Security

- Credentials loaded once in `init()`, reused per-request
- Secrets masked in logs (first 4 / last 4 chars)
- Events never contain credentials
- Pipeline env vars encrypted at rest by VAST
