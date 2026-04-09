# Database Schema

Four tables auto-created in VAST DataBase on first invocation.

## files

| Column | Type | Description |
|--------|------|-------------|
| `file_id` | STRING | SHA256-based unique identifier |
| `file_path` | STRING | S3 object key |
| `file_path_normalized` | STRING | VAST view path from `elementpath` extension, lowercased with forward slashes, used for deduplication |
| `header_hash` | STRING | SHA256 of header structure |
| `size_bytes` | INT64 | Full file size |
| `mtime` | STRING | Modification time (ISO 8601) |
| `multipart_count` | INT32 | Number of subimages |
| `is_deep` | BOOL | True if any part has deep data |
| `metadata_embedding` | FLOAT32[384] | Vector embedding for similarity search |
| `frame_number` | INT32 | Parsed from filename (e.g., 1001 from `beauty_1001.exr`) |
| `inspection_timestamp` | STRING | First inspection time |
| `inspection_count` | INT32 | Number of inspections |
| `last_inspected` | STRING | Most recent inspection |

## parts

| Column | Type | Description |
|--------|------|-------------|
| `file_id` | STRING | FK to files |
| `file_path` | STRING | Denormalized |
| `part_index` | INT32 | Subimage index |
| `width` | INT32 | Data window width (pixels) |
| `height` | INT32 | Data window height (pixels) |
| `display_width` | INT32 | Display window width |
| `display_height` | INT32 | Display window height |
| `data_x_offset` | INT32 | Data window X origin |
| `data_y_offset` | INT32 | Data window Y origin |
| `part_name` | STRING | Part name (e.g., `beauty`) |
| `view_name` | STRING | Stereo view (e.g., `left`) |
| `multi_view` | BOOL | Multi-view flag |
| `data_window` | STRING | JSON bounding box |
| `display_window` | STRING | JSON bounding box |
| `pixel_aspect_ratio` | FLOAT32 | Pixel w/h ratio |
| `line_order` | STRING | Scanline ordering |
| `compression` | STRING | ZIP, PIZ, DWAA, etc. |
| `color_space` | STRING | e.g., `lin_rec709_scene`, `ACEScg` |
| `render_software` | STRING | e.g., `Arnold 7.2.1` |
| `is_tiled` | BOOL | Tiled storage flag |
| `tile_width` | INT32 | Tile width |
| `tile_height` | INT32 | Tile height |
| `tile_depth` | INT32 | Tile depth (volumetric) |
| `is_deep` | BOOL | Deep data flag |

## channels

| Column | Type | Description |
|--------|------|-------------|
| `file_id` | STRING | FK to files |
| `file_path` | STRING | Denormalized |
| `part_index` | INT32 | Subimage index |
| `channel_name` | STRING | Full name (e.g., `beauty.R`) |
| `layer_name` | STRING | Layer (e.g., `beauty`) |
| `component_name` | STRING | Component (e.g., `R`) |
| `channel_type` | STRING | HALF, FLOAT, UINT |
| `x_sampling` | INT32 | Horizontal subsampling |
| `y_sampling` | INT32 | Vertical subsampling |
| `channel_fingerprint` | FLOAT32[128] | Vector for channel similarity |

## attributes

| Column | Type | Description |
|--------|------|-------------|
| `file_id` | STRING | FK to files |
| `file_path` | STRING | Denormalized |
| `part_index` | INT32 | Subimage index |
| `attr_name` | STRING | Attribute name |
| `attr_type` | STRING | OIIO type descriptor |
| `value_json` | STRING | JSON-serialized value |
| `value_text` | STRING | Text value (strings) |
| `value_int` | INT64 | Integer value |
| `value_float` | FLOAT64 | Float value |

## Querying (vastdb SDK)

```python
import vastdb
session = vastdb.connect(endpoint='http://$DATA_VIP', access='$KEY', secret='$SECRET')

with session.transaction() as tx:
    schema = tx.bucket('$DB_BUCKET').schema('$SCHEMA')
    files = schema.table('files').select().read_all().to_pandas()
    parts = schema.table('parts').select().read_all().to_pandas()
    channels = schema.table('channels').select().read_all().to_pandas()
```

## Idempotent Upsert

Re-ingesting the same files does NOT create duplicates:

| Scenario | Result |
|----------|--------|
| New file | INSERT all 4 tables |
| Same file re-ingested (unchanged) | UPDATE `last_inspected` + increment `inspection_count` |
| Same file re-ingested (modified) | New `file_id` (different `header_hash`) -> INSERT as new |

The `file_id` is deterministic: `SHA256(path + mtime + header_hash)`.

## Vector Similarity Search (ADBC)

```sql
SELECT file_path, size_bytes
FROM "$DB_BUCKET/$SCHEMA"."files"
ORDER BY array_cosine_distance(metadata_embedding, $QUERY_VECTOR::FLOAT[384])
LIMIT 10;
```
