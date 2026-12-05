# cURL Examples

Complete cURL examples for the Penfield API.

---

## Authentication

### Get JWT Token

Use your Penfield API key to request an access token and a refresh token. Run the following examples in the same Bash session.

### Set Token Variable

Paste this function into Bash. It checks the response and saves both tokens for subsequent commands.

```bash
penfield_token_request() {
  local response tokens
  response=$(curl -fsS -X POST "$@") || return 1
  tokens=$(python3 -c '
import json, sys

data = json.load(sys.stdin)["data"]
pair = [data["access_token"], data["refresh_token"]]
if not all(isinstance(t, str) and t and not any(c.isspace() for c in t) for t in pair):
    sys.exit("Expected an access token and a refresh token")
print(*pair, sep="\t")
' <<< "$response") || return 1

  IFS=$'\t' read -r JWT_TOKEN REFRESH_TOKEN <<< "$tokens"
  export JWT_TOKEN REFRESH_TOKEN
}
```

Sign in once. Bash hides the API key as you type.

```bash
read -rsp 'Penfield API key: ' PENFIELD_API_KEY
printf '\n'
penfield_token_request https://api.penfield.app/api/v2/auth/token \
  -H "Authorization: Bearer $PENFIELD_API_KEY" \
  -H "Content-Type: application/json"
unset PENFIELD_API_KEY
```

### Verify Token

```bash
curl -X GET https://api.penfield.app/api/v2/auth/verify \
-H "Authorization: Bearer $JWT_TOKEN"
```

---

## Memories

### Create Memory

```bash
curl -X POST https://api.penfield.app/api/v2/memories \
-H "Authorization: Bearer $JWT_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "content": "Python asyncio provides async/await syntax for concurrent programming",
  "memory_type": "fact",
  "importance": 0.8,
  "tags": ["python", "async", "concurrency"]
}'
```

### Get Memory

```bash
curl -X GET https://api.penfield.app/api/v2/memories/550e8400-e29b-41d4-a716-446655440000 \
-H "Authorization: Bearer $JWT_TOKEN"
```

### List Memories

```bash
# Basic list
curl -X GET "https://api.penfield.app/api/v2/memories" \
-H "Authorization: Bearer $JWT_TOKEN"

# With filters
curl -X GET "https://api.penfield.app/api/v2/memories?memory_type=fact&importance_threshold=0.7&tags=python&sort=-importance" \
-H "Authorization: Bearer $JWT_TOKEN"

# Pagination
curl -X GET "https://api.penfield.app/api/v2/memories?page=2&per_page=50" \
-H "Authorization: Bearer $JWT_TOKEN"
```

### Update Memory

```bash
curl -X PUT https://api.penfield.app/api/v2/memories/550e8400-e29b-41d4-a716-446655440000 \
-H "Authorization: Bearer $JWT_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "importance": 0.9,
  "metadata": {"verified": true}
}'
```

### Delete Memory

```bash
curl -X DELETE https://api.penfield.app/api/v2/memories/550e8400-e29b-41d4-a716-446655440000 \
-H "Authorization: Bearer $JWT_TOKEN"
```

---

## Search

### Hybrid Search

```bash
curl -X POST https://api.penfield.app/api/v2/search/hybrid \
-H "Authorization: Bearer $JWT_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "query": "Python async programming patterns",
  "limit": 10,
  "bm25_weight": 0.4,
  "vector_weight": 0.4,
  "graph_weight": 0.2
}'
```

### Search with Filters

```bash
curl -X POST https://api.penfield.app/api/v2/search/hybrid \
-H "Authorization: Bearer $JWT_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "query": "machine learning",
  "limit": 20,
  "memory_types": ["fact", "insight"],
  "importance_threshold": 0.6,
  "enable_graph_expansion": true,
  "graph_max_depth": 2
}'
```

### Search Stats

```bash
curl -X GET https://api.penfield.app/api/v2/search/stats \
-H "Authorization: Bearer $JWT_TOKEN"
```

---

## Relationships

### Create Relationship

```bash
curl -X POST https://api.penfield.app/api/v2/relationships \
-H "Authorization: Bearer $JWT_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "from_id": "550e8400-e29b-41d4-a716-446655440000",
  "to_id": "660f9500-f30c-52e5-b827-557766551111",
  "relationship_type": "supports",
  "strength": 0.8
}'
```

### List Relationships

```bash
# All relationships for a memory
curl -X GET "https://api.penfield.app/api/v2/relationships?memory_id=550e8400-e29b-41d4-a716-446655440000" \
-H "Authorization: Bearer $JWT_TOKEN"

# Filter by type
curl -X GET "https://api.penfield.app/api/v2/relationships?relationship_type=supports" \
-H "Authorization: Bearer $JWT_TOKEN"
```

### Traverse Graph

```bash
curl -X POST https://api.penfield.app/api/v2/relationships/traverse \
-H "Authorization: Bearer $JWT_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "start_memory_id": "550e8400-e29b-41d4-a716-446655440000",
  "max_depth": 3,
  "direction": "OUTBOUND"
}'
```

### Delete Relationship

```bash
# By relationship ID
curl -X DELETE https://api.penfield.app/api/v2/relationships/550e8400-e29b-41d4-a716-446655440000 \
-H "Authorization: Bearer $JWT_TOKEN"

# Between two memories
curl -X DELETE "https://api.penfield.app/api/v2/relationships/between?from_id=uuid1&to_id=uuid2" \
-H "Authorization: Bearer $JWT_TOKEN"
```

---

## Documents

### Upload Document

```bash
curl -X POST https://api.penfield.app/api/v2/documents/upload \
-H "Authorization: Bearer $JWT_TOKEN" \
-F "file=@/path/to/document.pdf" \
-F 'metadata={"project": "research"}'
```

### List Documents

```bash
curl -X GET "https://api.penfield.app/api/v2/documents" \
-H "Authorization: Bearer $JWT_TOKEN"
```

### Get Document

```bash
# Metadata only
curl -X GET https://api.penfield.app/api/v2/documents/550e8400-e29b-41d4-a716-446655440000 \
-H "Authorization: Bearer $JWT_TOKEN"

# With chunks
curl -X GET "https://api.penfield.app/api/v2/documents/550e8400-e29b-41d4-a716-446655440000?include_chunks=true" \
-H "Authorization: Bearer $JWT_TOKEN"
```

### Download Document

```bash
curl -X GET https://api.penfield.app/api/v2/documents/550e8400-e29b-41d4-a716-446655440000/download \
-H "Authorization: Bearer $JWT_TOKEN" \
-o downloaded-file.pdf
```

### Delete Document

```bash
curl -X DELETE https://api.penfield.app/api/v2/documents/550e8400-e29b-41d4-a716-446655440000 \
-H "Authorization: Bearer $JWT_TOKEN"
```

---

## Artifacts

### Save Artifact

```bash
curl -X POST https://api.penfield.app/api/v2/artifacts \
-H "Authorization: Bearer $JWT_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "path": "/notes/python-tips.md",
  "content": "# Python Tips\n\n- Use list comprehensions\n- Prefer generators"
}'
```

### Get Artifact

```bash
curl -X GET "https://api.penfield.app/api/v2/artifacts?path=/notes/python-tips.md" \
-H "Authorization: Bearer $JWT_TOKEN"
```

### List Artifacts

```bash
# Root directory
curl -X GET "https://api.penfield.app/api/v2/artifacts/list" \
-H "Authorization: Bearer $JWT_TOKEN"

# Specific directory
curl -X GET "https://api.penfield.app/api/v2/artifacts/list?prefix=/notes" \
-H "Authorization: Bearer $JWT_TOKEN"

# Filter by name (case-insensitive substring on files and folders)
curl -X GET "https://api.penfield.app/api/v2/artifacts/list?prefix=/notes&name_pattern=meeting" \
-H "Authorization: Bearer $JWT_TOKEN"
```

### Delete Artifact

```bash
curl -X DELETE "https://api.penfield.app/api/v2/artifacts?path=/notes/python-tips.md" \
-H "Authorization: Bearer $JWT_TOKEN"
```

---

## Exports

### Create Export Job

```bash
curl -X POST https://api.penfield.app/api/v2/exports \
-H "Authorization: Bearer $JWT_TOKEN" \
-H "Content-Type: application/json" \
-d '{}'
```

### Poll Export Status

```bash
curl -X GET https://api.penfield.app/api/v2/exports/eb1a500f-a4f9-4e7e-8fe8-d4a936e36685 \
-H "Authorization: Bearer $JWT_TOKEN"
```

### Download Completed Export Archive

```bash
curl -X GET https://api.penfield.app/api/v2/exports/eb1a500f-a4f9-4e7e-8fe8-d4a936e36685/download \
-H "Authorization: Bearer $JWT_TOKEN" \
-o penfield-export.zip
```

---

## Tags

### Add Tags

```bash
curl -X POST https://api.penfield.app/api/v2/memories/550e8400-e29b-41d4-a716-446655440000/tags \
-H "Authorization: Bearer $JWT_TOKEN" \
-H "Content-Type: application/json" \
-d '{"tags": ["python", "important"]}'
```

### Remove Tags

```bash
curl -X DELETE https://api.penfield.app/api/v2/memories/550e8400-e29b-41d4-a716-446655440000/tags \
-H "Authorization: Bearer $JWT_TOKEN" \
-H "Content-Type: application/json" \
-d '{"tags": ["deprecated"]}'
```

### List All Tags

```bash
curl -X GET https://api.penfield.app/api/v2/tags \
-H "Authorization: Bearer $JWT_TOKEN"
```

---

## Analysis

### Reflect

```bash
curl -X POST https://api.penfield.app/api/v2/analysis/reflect \
-H "Authorization: Bearer $JWT_TOKEN" \
-H "Content-Type: application/json" \
-d '{
  "time_window": "week",
  "include_documents": false
}'
```

---

## Utility Scripts

### Complete Workflow Script

```bash
#!/bin/bash
# penfield-demo.sh - Complete API workflow

API_KEY="tm_your_tenant_ak_your_key"
BASE_URL="https://api.penfield.app"

# Helper function to parse JSON (works without jq)
json_get() {
  python3 -c "import sys,json; print(json.load(sys.stdin)$1)"
}

# Get token
echo "Authenticating..."
RESPONSE=$(curl -s -X POST "$BASE_URL/api/v2/auth/token" \
-H "Authorization: Bearer $API_KEY" \
-H "Content-Type: application/json")
TOKEN=$(echo "$RESPONSE" | json_get "['data']['access_token']")

if [ -z "$TOKEN" ] || [ "$TOKEN" == "None" ]; then
  echo "Authentication failed"
  echo "$RESPONSE"
  exit 1
fi
echo "Authenticated successfully"

# Create memory
echo "Creating memory..."
MEMORY=$(curl -s -X POST "$BASE_URL/api/v2/memories" \
-H "Authorization: Bearer $TOKEN" \
-H "Content-Type: application/json" \
-d '{"content": "Test memory from script", "memory_type": "fact"}')
MEMORY_ID=$(echo "$MEMORY" | json_get "['data']['id']")
echo "Created memory: $MEMORY_ID"

# Search
echo "Searching..."
RESULTS=$(curl -s -X POST "$BASE_URL/api/v2/search/hybrid" \
-H "Authorization: Bearer $TOKEN" \
-H "Content-Type: application/json" \
-d '{"query": "test", "limit": 5}')
COUNT=$(echo "$RESULTS" | python3 -c "import sys,json; print(len(json.load(sys.stdin)['data']['items']))")
echo "Found $COUNT results"

# Cleanup
echo "Cleaning up..."
curl -s -X DELETE "$BASE_URL/api/v2/memories/$MEMORY_ID" \
-H "Authorization: Bearer $TOKEN"
echo "Done"
```

### Token Refresh Script

After signing in above, paste this function into the same Bash session. Run `refresh_penfield` whenever you need a new access token. Each successful refresh also saves the replacement refresh token for the next call. For tokens obtained through OAuth, use the [OAuth refresh endpoint](../endpoints/authentication.md#refresh-request-oauth-tokens).

```bash
refresh_penfield() {
  local payload
  payload=$(python3 -c 'import json, os; print(json.dumps({"refresh_token": os.environ["REFRESH_TOKEN"]}))') || return 1
  penfield_token_request https://api.penfield.app/api/v2/auth/refresh \
    -H "Content-Type: application/json" --data-binary @- <<< "$payload"
}

refresh_penfield
```
