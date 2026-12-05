# MCP Integration Guide

Penfield provides a Model Context Protocol (MCP) server for direct integration with AI assistants such as Claude, ChatGPT, Grok, Perplexity, Cursor and other MCP-compatible clients.

---

## Overview

The MCP server exposes Penfield's memory and knowledge graph capabilities as tools that AI assistants can use during conversations. This enables persistent memory across sessions without requiring direct API integration.

---

## Connecting

| | |
|---|---|
| **Server URL** | `https://mcp.penfield.app` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1. You sign in to Penfield in the browser the first time the client connects |
| **Tools** | 17 |

Most AI apps call this a custom connector, a plugin or an app: you paste the server URL and approve the sign-in. Step-by-step guides for each platform are under [Platform Setup](../onboarding/README.md). For a client without a guide, see [Other MCP Clients](../onboarding/other-clients.md), which also lists the technical details.

The MCP server does not accept a raw API key (`tm_..._ak_...`) as its bearer token. Interactive apps sign in with OAuth 2.1, while headless scripts can exchange an API key for a JWT at `POST /api/v2/auth/token` (see [Authentication](../api/endpoints/authentication.md)).

---

## Available Tools

### Initialization Tools

| Tool | Description | API Equivalent |
|------|-------------|----------------|
| `awaken` | Load personality configuration | `GET /api/v2/personality/awakening` |

### Memory Tools

| Tool | Description | API Equivalent |
|------|-------------|----------------|
| `store` | Store a new memory | `POST /api/v2/memories` |
| `recall` | Hybrid search (BM25 + vector + graph) for context retrieval | `POST /api/v2/search/hybrid` |
| `fetch` | Get a specific memory by ID, in citation format | `GET /api/v2/memories/{id}` |
| `search` | Same search as `recall`, returned in the citation format ChatGPT connectors require | `POST /api/v2/search/hybrid` |
| `update_memory` | Update an existing memory | `PUT /api/v2/memories/{id}` |

### Knowledge Graph Tools

| Tool | Description | API Equivalent |
|------|-------------|----------------|
| `connect` | Create relationship between memories | `POST /api/v2/relationships` |
| `disconnect` | Remove a relationship between memories | `DELETE /api/v2/relationships/between` |
| `explore` | Traverse the knowledge graph | `POST /api/v2/relationships/traverse` |

### Context Management Tools

| Tool | Description | API Equivalent |
|------|-------------|----------------|
| `save_context` | Create a checkpoint | `POST /api/v2/memories` (type: checkpoint) |
| `restore_context` | Recall a checkpoint | `GET /api/v2/memories` + fetch |
| `list_contexts` | List saved checkpoints | `GET /api/v2/memories?memory_type=checkpoint` |
| `reflect` | Analyze recent memories | `POST /api/v2/analysis/reflect` |

### Storage Tools

| Tool | Description | API Equivalent |
|------|-------------|----------------|
| `save_artifact` | Store a file | `POST /api/v2/artifacts` |
| `retrieve_artifact` | Get a stored file | `GET /api/v2/artifacts` |
| `list_artifacts` | List stored files | `GET /api/v2/artifacts/list` |
| `delete_artifact` | Remove a stored file | `DELETE /api/v2/artifacts` |

---

## Tool Parameters

> **Note:** MCP tool parameters use different names than the REST API. The MCP server maps them internally:
>
> - MCP `from_memory` / `to_memory` → REST API `from_id` / `to_id`
> - MCP `start_memory` → REST API `start_memory_id`
> - MCP `memory_id` → REST API `id` (in path)
>
> This documentation shows MCP parameter names. For direct REST API usage, see the [API documentation](../api/README.md).

### awaken

Load the user's personality briefing at the start of a conversation.

**Parameters:** None

```json
{}
```

**Response:**
```json
{
  "success": true,
  "message": "Awakening complete - personality loaded",
  "briefing": "=== AWAKENING BRIEFING ===\n..."
}
```

---

### store

Store a new memory with automatic type detection.

```json
{
  "content": "Python async uses asyncio for concurrent operations",
  "tags": ["python", "async"],
  "importance": 0.8
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `content` | string | Yes | Memory content (1-10,000 chars) |
| `tags` | array | No | Tags for categorization |
| `importance` | number | No | 0.0-1.0 (0.5 if omitted) |

**Note:** Memory type is auto-detected from content. Valid types: fact, insight, conversation, correction, reference, task, checkpoint, relationship, strategy.

**Protected types:** `identity_core` and `personality_trait` are managed exclusively through the `/api/v2/personality` endpoints and cannot be created via `store`. The auto-detection will not produce these types.

**Response:**
```json
{
  "success": true,
  "message": "Stored as fact",
  "memory_id": "550e8400-e29b-41d4-a716-446655440000",
  "type": "fact",
  "importance": 0.8,
  "confidence": 0.5
}
```

---

### recall

Hybrid search (BM25 + vector + graph). Use when you need context before responding, resuming a topic, or looking up prior decisions.

```json
{
  "query": "async programming patterns",
  "limit": 20,
  "source_type": "memory",
  "tags": ["python"],
  "start_date": "2026-01-01",
  "end_date": "2026-01-31"
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | Search query |
| `limit` | number | No | Max results (default: 10, max: 100) |
| `source_type` | string | No | Filter: "memory", "document", or null for all |
| `tags` | array | No | Filter by tags (OR logic) |
| `start_date` | string | No | Filter by date (ISO 8601) |
| `end_date` | string | No | Filter by date (ISO 8601) |

**Response:**
```json
{
  "success": true,
  "query": "async programming patterns",
  "found": 2,
  "memories": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "content": "Python async uses asyncio for concurrent operations",
      "type": "fact",
      "relevance": 0.75,
      "created": "2026-01-06T12:00:00.288284Z",
      "tags": ["async", "python"]
    },
    {
      "id": "f8f02a7f-e7e5-494c-b4d4-7fb21479cd09",
      "content": "[# Event Loop Guide]\n\nUse asyncio.TaskGroup for structured concurrency in Python 3.11+.",
      "type": "fact",
      "relevance": 0.28,
      "created": "2026-01-06T12:05:00.000000Z",
      "tags": [],
      "source_type": "document",
      "filename": "event-loop-guide.md",
      "document_id": "3e667c79-0b98-4c6b-8422-f724da507701",
      "content_with_context": "[# Event Loop Guide]\n\nUse asyncio.TaskGroup for structured concurrency in Python 3.11+.",
      "chunk_index": 0,
      "total_chunks": 1
    }
  ]
}
```

**Notes:**

- Memory hits include `id`, `content`, `type`, `relevance`, `created`, and `tags` (for full score breakdowns and `metadata.graph_context`, use [`POST /api/v2/search/hybrid`](../api/endpoints/search.md#hybrid-search)).
- Document chunk hits additionally include `source_type: "document"`, `filename`, `document_id`, `content_with_context`, `chunk_index`, and `total_chunks`.
- Memories linked with `connect` (including `supersedes`) remain active and appear in `recall` results alongside newer memories; only memories replaced through [`POST /api/v2/memories/{id}/evolve`](../api/endpoints/analysis.md#evolve-memory) or contradiction resolution are deactivated and excluded from search.

---

### search

The same hybrid search as `recall`, with the same ranking. It exists because ChatGPT connectors require tools named `search` and `fetch`, and it returns results in the citation format they expect. In other clients, prefer `recall`, which also offers the tag, date and source filters.

```json
{
  "query": "async programming",
  "limit": 10
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | Search query |
| `limit` | number | No | Max results (default: 10, max: 100) |

**Response:**
```json
{
  "results": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "title": "Python async uses asyncio for concurrent operations",
      "url": "https://mcp.penfield.app/memory/550e8400-e29b-41d4-a716-446655440000",
      "text": "Python async uses asyncio for concurrent operations",
      "type": "fact",
      "relevance": 0.68
    }
  ]
}
```

---

### fetch

Get a specific memory by ID. Like `search`, it is part of the tool pair ChatGPT connectors require, and it returns the memory with the citation fields `id`, `title`, `url` and `text`.

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000"
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | UUID | Yes | Memory ID to fetch |

**Response:**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Python async uses asyncio for concurrent operations",
  "url": "https://mcp.penfield.app/memory/550e8400-e29b-41d4-a716-446655440000",
  "text": "Python async uses asyncio for concurrent operations",
  "type": "fact",
  "importance": 0.8,
  "created_at": "2026-01-06T12:00:00.288284Z",
  "tags": ["async", "python"],
  "metadata": {}
}
```

---

### update_memory

Update an existing memory.

```json
{
  "memory_id": "550e8400-e29b-41d4-a716-446655440000",
  "content": "Updated content...",
  "importance": 0.9,
  "tags": ["updated", "important"]
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `memory_id` | UUID | Yes | Memory ID to update |
| `content` | string | No | New content |
| `importance` | number | No | New importance (0-1) |
| `tags` | array | No | New tags (replaces existing) |

**Response:**
```json
{
  "success": true,
  "message": "Memory updated",
  "memory_id": "550e8400-e29b-41d4-a716-446655440000",
  "updated_fields": ["content", "importance", "tags"]
}
```

---

### connect

Create a relationship between two memories.

```json
{
  "from_memory": "uuid-1",
  "to_memory": "uuid-2",
  "relationship_type": "supports",
  "strength": 0.8
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `from_memory` | UUID | Yes | Source memory ID |
| `to_memory` | UUID | Yes | Target memory ID |
| `relationship_type` | enum | Yes | One of 24 relationship types |
| `strength` | number | No | 0.0-1.0 (default: 0.5) |

> **MCP ↔ REST Parameter Mapping:**
>
> - MCP `from_memory` → REST API `from_id`
> - MCP `to_memory` → REST API `to_id`

**Response:**
```json
{
  "success": true,
  "message": "Connected with supports",
  "relationship_id": "b3d15c9c-fb31-458b-8376-5efe5ac25fff",
  "from_id": "uuid-1",
  "to_id": "uuid-2",
  "relationship_type": "supports",
  "strength": 0.8
}
```

---

### disconnect

Remove a relationship between two memories.

```json
{
  "from_memory": "uuid-1",
  "to_memory": "uuid-2"
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `from_memory` | UUID | Yes | Source memory ID |
| `to_memory` | UUID | Yes | Target memory ID |

> **MCP ↔ REST Parameter Mapping:**
>
> - MCP `from_memory` → REST API `from_id`
> - MCP `to_memory` → REST API `to_id`

**API Endpoint:** `DELETE /api/v2/relationships/between?from_id={id}&to_id={id}`

> **Permission:** Requires the `delete` scope.

**Response:**
```json
{
  "success": true,
  "message": "Connection removed",
  "from_id": "uuid-1",
  "to_id": "uuid-2"
}
```

---

### explore

Traverse the knowledge graph from a starting memory.

```json
{
  "start_memory": "550e8400-e29b-41d4-a716-446655440000",
  "max_depth": 3,
  "relationship_types": ["supports", "references"]
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `start_memory` | UUID | Yes | Starting memory ID |
| `max_depth` | number | No | Max traversal depth (default: 3, max: 10) |
| `relationship_types` | array | No | Filter by relationship types |

**Response:**
```json
{
  "success": true,
  "start_memory": "550e8400-e29b-41d4-a716-446655440000",
  "paths_found": 1,
  "max_depth_reached": 1,
  "paths": [
    {
      "nodes": [
        {
          "id": "550e8400-e29b-41d4-a716-446655440000",
          "preview": "Python async uses asyncio for concurrent operations",
          "type": "fact",
          "tags": ["async", "python"]
        },
        {
          "id": "660f9500-f30c-52e5-b827-557766551111",
          "preview": "Blocking I/O inside an async def stalls the event loop...",
          "type": "insight",
          "tags": ["async", "python"]
        }
      ],
      "relationships": [
        {
          "id": "b3d15c9c-fb31-458b-8376-5efe5ac25fff",
          "type": "supports",
          "strength": 0.85
        }
      ],
      "depth": 1
    }
  ]
}
```

**Note:** `explore` traverses connections in either direction (`ANY`) and returns `{id, type, strength}` for each relationship along the path. For explicit `from_id` and `to_id` endpoints on each relationship, use [`POST /api/v2/relationships/traverse`](../api/endpoints/relationships.md#graph-traversal).

---

### reflect

Analyze memory patterns and generate insights.

```json
{
  "time_window": "week",
  "include_documents": false,
  "start_date": "2026-01-01",
  "end_date": "2026-01-07"
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `time_window` | string | No | "recent", "today", "week", "month", "1d", "7d", "30d" or "90d" (default: "recent") |
| `include_documents` | boolean | No | Include document chunks (default: false) |
| `start_date` | string | No | Filter by date (ISO 8601) |
| `end_date` | string | No | Filter by date (ISO 8601) |

**Response:**
```json
{
  "success": true,
  "time_window": "week",
  "memories_analyzed": 2,
  "active_topics": ["python", "asyncio", "concurrency", "taskgroup"],
  "top_memories": [
    {
      "content": "Structured concurrency with TaskGroup cancels sibling tasks cleanly on error.",
      "type": "insight",
      "importance": 0.85,
      "score": 0.62
    }
  ],
  "patterns": [
    {
      "pattern": "High Access Frequency",
      "memory_count": 0,
      "description": "Memories accessed more than 5 times"
    }
  ],
  "insights": [
    {
      "type": "supports",
      "count": 1,
      "description": "1 supports relationships"
    }
  ],
  "contexts": []
}
```

---

### save_context

Create a checkpoint of cognitive state for session handoffs.

```json
{
  "name": "API Investigation",
  "description": "[Session] Found the bug in auth flow. Key discovery in memory_id: 550e8400-e29b-41d4-a716-446655440000. Also see memory: 'JWT validation issue'. Next: test fix."
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Checkpoint name (must be unique per tenant) |
| `description` | string | No | Detailed cognitive handoff description |

**Unique Names:**

Checkpoint names are unique per tenant. Saving with a name that already exists returns an error instead of silently overwriting:

```json
{
  "success": false,
  "error": "Context name 'My Checkpoint' already exists. Use a unique name.",
  "error_code": "DUPLICATE_NAME",
  "operation": "save_context"
}
```

To avoid collisions, include a timestamp or session identifier in the name (e.g., `"Auth Investigation - 2026-02-11"`).

**Memory References in Descriptions**

You can reference memories in the description to link them to the checkpoint. Two formats are supported:

| Format | Reliability | Example |
|--------|-------------|---------|
| `memory_id: UUID` | **Reliable** — direct lookup, always resolves | `memory_id: 550e8400-e29b-41d4-a716-446655440000` |
| `memory: 'phrase'` | **Best-effort** — search + substring matching, may not resolve | `see memory: 'JWT validation issue'` |

Prefer `memory_id: UUID` references whenever you have the UUID. Semantic phrase references use hybrid search with substring matching and may silently fail to resolve if the memory isn't in the top results.

**Response:**

```json
{
  "success": true,
  "message": "Context 'API Investigation' saved",
  "context_id": "uuid",
  "memories_included": 8,
  "name": "API Investigation",
  "references_extracted": 2,
  "references_resolved": 2
}
```

| Field | Description |
|-------|-------------|
| `context_id` | UUID of the created checkpoint memory |
| `memories_included` | Total memories attached to the checkpoint |
| `references_extracted` | Number of memory references parsed from description |
| `references_resolved` | Number of references that matched a memory |
| `unresolved_references` | List of phrases that didn't resolve (only present when > 0) |
| `hint` | Suggestion to use UUID format (only present when there are failures) |

---

### restore_context

Restore a saved checkpoint.

```json
{
  "name": "API Investigation",
  "limit": 20
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Checkpoint name to restore |
| `limit` | number | No | Max memories to return (default: 20) |

**Special case:** `name: "awakening"` loads the user's personality configuration.

**Response:**
```json
{
  "success": true,
  "message": "Context 'API Investigation' restored",
  "context_id": "542b6389-52db-432e-9ea5-076bceeea521",
  "description": "Found the bug in auth flow...",
  "memories_restored": 1,
  "total_memories": 1,
  "memories": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "content": "Python async uses asyncio for concurrent operations",
      "memory_type": "fact",
      "importance": 0.8,
      "confidence": 0.8,
      "source_type": "direct_input",
      "created_at": "2026-01-06T12:00:00.288284Z",
      "updated_at": "2026-01-06T12:00:00.288284Z",
      "tags": ["async", "python"]
    }
  ]
}
```

---

### list_contexts

List saved checkpoints with optional filtering and pagination.

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | integer | `20` | Maximum contexts to return (1-100) |
| `offset` | integer | `0` | Number of contexts to skip (pagination) |
| `name_pattern` | string | - | Filter by name (case-insensitive substring match) |
| `include_descriptions` | boolean | `false` | Include full descriptions in results |

**Example - Basic:**
```json
{
  "limit": 10
}
```

**Example - With filtering:**
```json
{
  "limit": 20,
  "name_pattern": "investigation",
  "include_descriptions": true
}
```

**Response:**
```json
{
  "success": true,
  "total": 3,
  "limit": 20,
  "offset": 0,
  "has_more": false,
  "contexts": [
    {
      "id": "uuid",
      "name": "API Investigation",
      "description": "Detailed context from API debugging session...",
      "memory_count": 15,
      "created": "2026-01-06T12:00:00Z"
    }
  ]
}
```

| Field | Description |
|-------|-------------|
| `total` | Total number of matching contexts |
| `limit` | Page size used |
| `offset` | Number of results skipped |
| `has_more` | Whether more results exist beyond this page |

**Notes:**

- `name_pattern` performs case-insensitive substring matching across all pages
- `include_descriptions` adds full description text (can be large)
- Contexts are ordered by creation date (newest first)
- `total` reflects the full count of matching contexts, regardless of `limit`

---

### save_artifact

Save a file artifact.

```json
{
  "content": "# Notes\n\nContent here...",
  "path": "/project/notes.md"
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `content` | string | Yes | File content |
| `path` | string | Yes | Path starting with / (e.g., /project/file.txt) |

**Path rules:**

- Must start with `/`
- Must specify filename (not directory)
- No path traversal (`..`)
- No hidden files (`.`)
- Max depth: 10 folders (the file name does not count)
- Valid characters: alphanumeric, `-`, `_`, `.`, `/`
- Maximum size: 1MB
- Saving to a path that already exists is refused (`ALREADY_EXISTS`). To replace a file, call `delete_artifact` first

**Response:**
```json
{
  "success": true,
  "message": "Artifact saved successfully",
  "path": "/project/notes.md",
  "artifact_id": "4697d431-7431-45d6-9719-80d95c0e0da5",
  "content_type": "text/markdown",
  "size": 27,
  "storage_path": "artifacts/project/notes.md"
}
```

---

### retrieve_artifact

Get a stored artifact.

```json
{
  "path": "/project/notes.md"
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | Artifact path to retrieve |

**Response:**
```json
{
  "success": true,
  "content": "# Notes\n\nContent here...",
  "path": "/project/notes.md",
  "content_type": "text/markdown",
  "size": 27
}
```

---

### list_artifacts

List artifacts in a directory, with optional name filtering.

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `path_prefix` | string | `/` | Directory prefix to list |
| `name_pattern` | string | - | Filter by name (case-insensitive substring match, applied to both files and folders) |

**Example - Basic:**
```json
{
  "path_prefix": "/project/"
}
```

**Example - With filtering:**
```json
{
  "path_prefix": "/project/",
  "name_pattern": "meeting"
}
```

**Response:**
```json
{
  "success": true,
  "path": "/project",
  "folders": [],
  "files": [
    {
      "name": "notes.md",
      "size": 27,
      "content_type": "text/markdown",
      "last_modified": "2026-01-06T12:00:00.531000+00:00"
    }
  ]
}
```

**Notes:**

- Returns immediate contents only (not recursive)
- `name_pattern` performs case-insensitive substring matching against both file and folder names

---

### delete_artifact

Delete a stored artifact.

```json
{
  "path": "/project/old-notes.md"
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | Artifact path to delete |

> **Permission:** `delete_artifact` requires the `delete` scope.

**Response:**
```json
{
  "success": true,
  "message": "Artifact deleted: /project/old-notes.md"
}
```

#### Using Artifacts Well

Artifacts are file storage: a folder tree for content that is a file rather than a fact. Use them for code, long documents, structured data, diagrams and anything larger than the 10,000 characters a memory can hold.

Artifacts are files, not memories. They do not appear in `recall` or `search` results. An artifact is reached with `retrieve_artifact` and its path, or by browsing with `list_artifacts`.

To make an artifact discoverable, pair it with a memory: after `save_artifact`, call `store` with a short description of what the file contains and its exact path. `recall` then finds the memory, and the path in it leads to the file. Keep that memory up to date when the file is replaced or moved. See [Artifacts](../api/endpoints/artifacts.md#making-artifacts-findable).

---

## Restricted Tool (Not Available via MCP)

This tool is not available via MCP. Use the REST API with an API key that has `delete` permission, or use the Penfield Portal.

### delete_memory

Permanently delete a memory.

**Why restricted:** Memory deletion is a destructive operation. To prevent accidental data loss, it's excluded from MCP tools. Requires `delete` permission on your API key.

**API Endpoint:** `DELETE /api/v2/memories/{id}`

---

## Removed Tools

These tools are no longer offered by the MCP server.

### summarize

**Status:** Removed - use `save_context` instead.

The summarize tool produced statistical summaries rather than useful cognitive handoffs. It has been replaced by `save_context` which preserves narrative context and memory references.

---

### get_storage_access

**Status:** Removed - use Penfield Portal instead.

Direct storage access has been removed for security reasons. Use the [Penfield Portal](https://portal.penfield.app/documents) to manage documents.

---

## Relationship Types

When using `connect`, choose from these 24 relationship types:

### Knowledge Evolution
- `supersedes` - Replaces outdated information
- `updates` - Modifies existing knowledge
- `evolution_of` - Develops from earlier concept

### Evidence & Support
- `supports` - Provides evidence for
- `contradicts` - Challenges existing belief
- `disputes` - Disagrees with

### Hierarchy & Structure
- `parent_of` - Encompasses more specific concept
- `child_of` - Subset of broader concept
- `sibling_of` - Parallel concept at same level
- `composed_of` - Contains component parts
- `part_of` - Belongs to larger structure

### Causation
- `causes` - Leads to effect/outcome
- `influenced_by` - Was shaped by
- `prerequisite_for` - Required for next concept

### Implementation & Testing
- `implements` - Applies theoretical concept
- `documents` - Describes system/process
- `tests` - Verifies or validates
- `example_of` - Demonstrates general principle

### Conversation & Attribution
- `responds_to` - Response to previous statement
- `references` - Refers to or cites
- `inspired_by` - Inspired or motivated by

### Sequence & Flow
- `follows` - Comes after in sequence
- `precedes` - Comes before in sequence

### Dependencies
- `depends_on` - Requires prerequisite

---

## Best Practices

### Memory Storage
1. Store detailed, contextual information
2. Let the system auto-detect memory types
3. Use descriptive tags for organization
4. Include reasoning and evidence in content

### Knowledge Graph
1. Always connect related memories after storing
2. Use specific relationship types (see the 24 available types above)
3. Build chains of evidence with `supports` relationships
4. Track corrections with `supersedes` relationships

### Context Management
1. Save checkpoints at investigation milestones
2. Include detailed descriptions in checkpoints
3. Reference memories by UUID (`memory_id: UUID`) for reliable linking
4. Use meaningful checkpoint names

### Performance
1. Use `recall` with appropriate limits
2. Filter by source_type when searching documents vs memories
3. Limit graph exploration depth for large graphs
4. Use `reflect` sparingly (computationally expensive)

---

## Error Handling

MCP tools return errors in this format:

```json
{
  "success": false,
  "error": "Memory not found",
  "error_code": "NOT_FOUND",
  "operation": "fetch"
}
```

Common error codes:

| Code | Description |
|------|-------------|
| `NOT_FOUND` | Memory or resource doesn't exist |
| `VALIDATION_ERROR` | Invalid parameters |
| `INVALID_PATH` | Invalid artifact path |
| `ALREADY_EXISTS` | An artifact already exists at that path |
| `DUPLICATE_NAME` | `save_context` was called with a name that is already in use |
| `HTTP_400` | The API refused the request, for example `connect` on a relationship that already exists or a memory that does not exist |
| `HTTP_403` | The sign-in does not have the scope the tool needs (`disconnect` and `delete_artifact` need `delete`) |
| `HTTP_404` | The memory was not found (`update_memory`, `explore`) |
| `HTTP_422` | The API rejected a value, for example content over 10,000 characters or more than 10 tags |

`operation` names the tool that failed. Some tools leave it out.

---

## API Mapping Reference

| MCP Tool | HTTP Method | Endpoint |
|----------|-------------|----------|
| `awaken` | GET | `/api/v2/personality/awakening` |
| `store` | POST | `/api/v2/memories` |
| `recall` | POST | `/api/v2/search/hybrid` |
| `search` | POST | `/api/v2/search/hybrid` |
| `fetch` | GET | `/api/v2/memories/{id}` |
| `update_memory` | PUT | `/api/v2/memories/{id}` |
| `connect` | POST | `/api/v2/relationships` |
| `disconnect` | DELETE | `/api/v2/relationships/between` |
| `explore` | POST | `/api/v2/relationships/traverse` |
| `save_context` | POST | `/api/v2/memories` |
| `restore_context` | GET | `/api/v2/memories` |
| `list_contexts` | GET | `/api/v2/memories?memory_type=checkpoint` |
| `reflect` | POST | `/api/v2/analysis/reflect` |
| `save_artifact` | POST | `/api/v2/artifacts` |
| `retrieve_artifact` | GET | `/api/v2/artifacts` |
| `list_artifacts` | GET | `/api/v2/artifacts/list` |
| `delete_artifact` | DELETE | `/api/v2/artifacts` |
