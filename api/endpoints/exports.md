# Exports Endpoints

Export a complete, portable ZIP archive of your Penfield account: active memories, knowledge graph relationships, saved context checkpoints, uploaded documents, and stored artifacts.

---

## How Exports Work

Exports run asynchronously in the background in three steps:

1. **Start an export** with [`POST /api/v2/exports`](#create-export). The server returns `202 Accepted` with an export `id` and `status: "pending"`.
2. **Poll the export status** with [`GET /api/v2/exports/{export_id}`](#get-export-status) until `status` is `"ready"`.
3. **Download the ZIP file** with [`GET /api/v2/exports/{export_id}/download`](#download-export).

Key behaviors:

- **Identical to Portal exports:** API exports and exports downloaded from the Penfield Portal use the same producer (`"penfield-api"`, `schema_version: "1.0.0"`) and produce byte-identical `.jsonl` records and file trees.
- **Point-in-time snapshot:** Data is snapshotted when the background worker starts (`snapshot_at` in `manifest.json`), not at the instant `POST /api/v2/exports` returns `202`.
- **One active export per user:** Starting a second export while another is still `"pending"` or `"running"` returns `429 BIZ_RATE_LIMIT_EXCEEDED`.
- **7-day retention:** Completed export archives remain downloadable until `expires_at` (7 days after `created_at`).
- **Keep the export ID:** There is no endpoint that lists or deletes exports (`GET /api/v2/exports` and `DELETE /api/v2/exports/{id}` return `405 Method Not Allowed`). Save the `id` returned when creating the job.

---

## Create Export

Queue a new background export job for the authenticated tenant.

```
POST https://api.penfield.app/api/v2/exports
```

### Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | Yes | `Bearer YOUR_JWT_TOKEN` |
| `Content-Type` | Yes | `application/json` |

### Request Body

Send an empty JSON object:

```json
{}
```

### Response

`202 Accepted`

```json
{
  "status": "success",
  "data": {
    "id": "eb1a500f-a4f9-4e7e-8fe8-d4a936e36685",
    "status": "pending",
    "current_phase": "pending",
    "progress_pct": 0,
    "file_size_bytes": null,
    "manifest_counts": null,
    "error_message": null,
    "created_at": "2026-11-29T17:55:41.680968Z",
    "expires_at": "2026-12-06T17:55:41.680968Z"
  },
  "meta": {
    "timestamp": "2026-11-29T17:55:41.687012+00:00",
    "version": "2.0.0",
    "request_id": "28029cab-2729-4139-a963-7b9aecb2ab18"
  }
}
```

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Export job identifier |
| `status` | string | Job state: `"pending"`, `"running"`, `"ready"`, or `"failed"` |
| `current_phase` | string | Current worker stage as `progress_pct` advances (for example `"pending"`, `"memories"`, `"relationships"`, `"contexts"`, `"documents"`, `"artifacts"`, `"zipping"`, `"uploading"`, `"ready"`) |
| `progress_pct` | integer | Completion percentage (`0` to `100`) |
| `file_size_bytes` | integer or null | Archive size in bytes once `"ready"`, otherwise `null` |
| `manifest_counts` | object or null | Record counts by type once `"ready"`, otherwise `null` |
| `error_message` | string or null | Failure reason if the export failed, otherwise `null` |
| `created_at` | datetime | When the export job was created (UTC) |
| `expires_at` | datetime | When the downloadable archive expires (7 days after `created_at`) |

### Errors

| Status | Code | Description |
|--------|------|-------------|
| 401 | `AUTH_UNAUTHORIZED` | Missing or invalid token |
| 429 | `BIZ_RATE_LIMIT_EXCEEDED` | Another export is already in progress for this user (`Another export is already in progress for this user. Wait for it to complete or expire.`), or the request rate limit was reached |

### Example

```bash
curl -X POST https://api.penfield.app/api/v2/exports \
-H "Authorization: Bearer $JWT_TOKEN" \
-H "Content-Type: application/json" \
-d '{}'
```

---

## Get Export Status

Check the progress of an export job.

```
GET https://api.penfield.app/api/v2/exports/{export_id}
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `export_id` | UUID | Export job identifier returned by [Create Export](#create-export) |

### Response (Ready)

`200 OK`

```json
{
  "status": "success",
  "data": {
    "id": "eb1a500f-a4f9-4e7e-8fe8-d4a936e36685",
    "status": "ready",
    "current_phase": "ready",
    "progress_pct": 100,
    "file_size_bytes": 6073,
    "manifest_counts": {
      "contexts": 1,
      "memories": 5,
      "artifacts": 1,
      "documents": 1,
      "relationships": 3
    },
    "error_message": null,
    "created_at": "2026-11-29T17:55:41.680968Z",
    "expires_at": "2026-12-06T17:55:41.680968Z"
  },
  "meta": {...}
}
```

### Polling Guidance

Poll every 1–2 seconds until `data.status` is `"ready"`, or stop if `data.status` is `"failed"` or `data.error_message` is non-null.

### Errors

| Status | Code | Description |
|--------|------|-------------|
| 401 | `AUTH_UNAUTHORIZED` | Missing or invalid token |
| 404 | `RES_NOT_FOUND` | Export job not found, expired, or belongs to another tenant |

### Example

```bash
curl -X GET https://api.penfield.app/api/v2/exports/eb1a500f-a4f9-4e7e-8fe8-d4a936e36685 \
-H "Authorization: Bearer $JWT_TOKEN"
```

---

## Download Export

Download the completed ZIP archive.

```
GET https://api.penfield.app/api/v2/exports/{export_id}/download
```

### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `export_id` | UUID | Export job identifier |

### Response

`200 OK` — raw binary ZIP stream:

```
Content-Type: application/zip
Content-Disposition: attachment; filename="penfield-export-eb1a500f-a4f9-4e7e-8fe8-d4a936e36685.zip"
```

### Errors

| Status | Code | Description |
|--------|------|-------------|
| 401 | `AUTH_UNAUTHORIZED` | Missing or invalid token |
| 404 | `RES_NOT_FOUND` | Export job not found or expired |
| 425 | `SYS_INTERNAL_ERROR` | Export is still `"pending"` or `"running"` (`Export is not ready (status: pending)`). Poll [Get Export Status](#get-export-status) until `status` is `"ready"` |

### Example

```bash
curl -X GET https://api.penfield.app/api/v2/exports/eb1a500f-a4f9-4e7e-8fe8-d4a936e36685/download \
-H "Authorization: Bearer $JWT_TOKEN" \
-o penfield-export.zip
```

---

## Archive Structure

Every downloaded ZIP archive contains `manifest.json`, five JSON Lines (`.jsonl`) files (one JSON object per line, UTF-8 encoded; empty files have 0 bytes when a category has 0 items), and copies of all stored artifacts and original uploaded documents:

```text
penfield-export-{id}.zip
├── manifest.json
├── memories.jsonl
├── relationships.jsonl
├── contexts.jsonl
├── artifacts.jsonl
├── documents.jsonl
├── artifacts/
│   └── notes/
│       └── asyncio-checklist.md
└── documents/
    └── 3e667c79-0b98-4c6b-8422-f724da507701/
        └── original.md
```

### `manifest.json`

Metadata, timestamps, and item counts for the archive:

```json
{
  "schema_version": "1.0.0",
  "exported_at": "2026-11-29T17:55:44.656880Z",
  "snapshot_at": "2026-11-29T17:55:44.409337Z",
  "source_tenant_id": "pf_0123456789abcdef",
  "source_user_id": "880e8400-e29b-41d4-a716-446655440003",
  "counts": {
    "memories": 5,
    "relationships": 3,
    "contexts": 1,
    "documents": 1,
    "artifacts": 1
  },
  "include_filters": {},
  "producer": "penfield-api"
}
```

If the account has relationships pointing to memories that are no longer active (for example, memories replaced via [Evolve Memory](analysis.md#evolve-memory)), those relationships are omitted from `relationships.jsonl` and `manifest.json` includes `"producer_warnings": {"dangling_relationships": N}`.

### `memories.jsonl`

Contains all **active** non-checkpoint memories in the tenant, including `identity_core` and `personality_trait` records:

```json
{
  "id": "d67fe5f5-7617-466a-bc6b-a465534c1676",
  "content": "Python asyncio runs coroutines cooperatively on a single-threaded event loop.",
  "memory_type": "conversation",
  "source_type": "direct_input",
  "importance": 0.8,
  "confidence": 0.8,
  "user_id": "880e8400-e29b-41d4-a716-446655440003",
  "tags": ["asyncio", "python"],
  "metadata": {},
  "created_at": "2026-11-29T17:55:28.079619Z",
  "updated_at": "2026-11-29T17:55:28.301964Z"
}
```

- Inactive historical versions replaced by [Evolve Memory](analysis.md#evolve-memory) or contradiction resolution are not included in `memories.jsonl`; only the current active version is exported.
- Context checkpoints (`memory_type: "checkpoint"`) are exported in `contexts.jsonl` rather than `memories.jsonl`.
- Document chunks are not duplicated in `memories.jsonl`; the original uploaded files and document metadata are exported in `documents.jsonl` and `documents/`.

### `relationships.jsonl`

Contains all relationships whose source and target memories are both present in the export:

```json
{
  "id": "b3d15c9c-fb31-458b-8376-5efe5ac25fff",
  "from_id": "a856e3de-2148-4b1f-a500-6c9ba2f5c8c5",
  "to_id": "d67fe5f5-7617-466a-bc6b-a465534c1676",
  "relationship_type": "supports",
  "direction_type": "DIRECTED",
  "inverse_type": null,
  "strength": 0.85,
  "confidence": 0.8,
  "is_auto_detected": false,
  "metadata": {},
  "created_by": "880e8400-e29b-41d4-a716-446655440003",
  "created_at": "2026-11-29T17:55:30.249914Z",
  "updated_at": "2026-11-29T17:55:30.249914Z"
}
```

### `contexts.jsonl`

Contains saved context checkpoints (created via MCP `save_context`):

```json
{
  "id": "542b6389-52db-432e-9ea5-076bceeea521",
  "name": "Asyncio Investigation - 2026-11-29",
  "description": "Reviewed event loop stalls. Key note in memory_id: d67fe5f5-7617-466a-bc6b-a465534c1676.",
  "memory_count": 2,
  "memory_ids": [
    "d67fe5f5-7617-466a-bc6b-a465534c1676",
    "a856e3de-2148-4b1f-a500-6c9ba2f5c8c5"
  ],
  "session_id": null,
  "conversation_id": null,
  "checkpoint_metadata": {},
  "created_at": "2026-11-29T17:55:33.444438Z"
}
```

### `artifacts.jsonl` and `artifacts/`

`artifacts.jsonl` lists each artifact's path, MIME type, byte size, and modification timestamp. Each file's raw contents are stored in the archive at `artifacts{path}` (for example, `/notes/asyncio-checklist.md` is stored at `artifacts/notes/asyncio-checklist.md`):

```json
{
  "path": "/notes/asyncio-checklist.md",
  "content_type": "text/markdown",
  "size_bytes": 60,
  "last_modified": "2026-11-29T17:55:34.538000Z"
}
```

### `documents.jsonl` and `documents/`

`documents.jsonl` lists each uploaded document's metadata, and the original uploaded file is stored at `documents/{id}/original.{ext}`:

```json
{
  "id": "3e667c79-0b98-4c6b-8422-f724da507701",
  "filename": "event-loop-guide.md",
  "mime_type": "text/markdown",
  "document_type": null,
  "file_size": 86,
  "chunk_count": 1,
  "tags": [],
  "metadata": {
    "topic": "asyncio",
    "content_type": "text/markdown",
    "upload_timestamp": "2026-11-29T17:55:35.535388+00:00",
    "original_filename": "event-loop-guide.md"
  },
  "uploaded_by": "880e8400-e29b-41d4-a716-446655440003",
  "created_at": "2026-11-29T17:55:35.541825Z",
  "updated_at": "2026-11-29T17:55:36.124787Z"
}
```

---

## Complete Backup Script

```bash
#!/bin/bash
set -euo pipefail

# 1. Start the export job
JOB_ID=$(curl -fsS -X POST "https://api.penfield.app/api/v2/exports" \
  -H "Authorization: Bearer $JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}' | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['id'])")

echo "Started export job: $JOB_ID"

# 2. Poll until ready
while true; do
  RESP=$(curl -fsS -H "Authorization: Bearer $JWT_TOKEN" \
    "https://api.penfield.app/api/v2/exports/$JOB_ID")
  STATUS=$(echo "$RESP" | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['status'])")
  if [ "$STATUS" = "ready" ]; then
    break
  elif [ "$STATUS" = "failed" ]; then
    echo "Export failed: $RESP" >&2
    exit 1
  fi
  sleep 2
done

# 3. Download and verify the ZIP archive
OUT="penfield-export-$JOB_ID.zip"
curl -fsS -H "Authorization: Bearer $JWT_TOKEN" \
  "https://api.penfield.app/api/v2/exports/$JOB_ID/download" \
  -o "$OUT"

unzip -t "$OUT" >/dev/null
echo "Saved verified archive to $OUT"
```
