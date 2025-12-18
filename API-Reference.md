# API Reference

## Base URL

```
http://127.0.0.1:8000
```

Configure via environment variable: `DOC_SERVE_URL`

---

## Health Endpoints

### GET /health

Check server health status.

**Response:**

```json
{
  "status": "healthy | indexing | degraded | unhealthy",
  "message": "Server is running and ready for queries",
  "version": "1.0.0",
  "timestamp": "2024-12-15T10:00:00Z"
}
```

**Status Values:**
- `healthy` - Server ready for queries
- `indexing` - Indexing in progress, queries may fail
- `degraded` - Server up but some services unavailable
- `unhealthy` - Server not operational

---

### GET /health/status

Get detailed indexing status.

**Response:**

```json
{
  "total_documents": 100,
  "total_chunks": 500,
  "indexing_in_progress": false,
  "current_job_id": null,
  "progress_percent": 0.0,
  "last_indexed_at": "2024-12-15T10:00:00Z",
  "vector_store_ready": true,
  "bm25_index_ready": true
}
```

---

## Query Endpoints

### POST /query

Search indexed documents using semantic, keyword, or hybrid retrieval.

**Request Body:**

```json
{
  "query": "your search query",
  "mode": "hybrid",
  "alpha": 0.5,
  "top_k": 5,
  "threshold": 0.7
}
```

**Parameters:**

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `query` | string | Yes | - | Search query text |
| `mode` | string | No | `"hybrid"` | Search mode: `"vector"`, `"bm25"`, or `"hybrid"` |
| `alpha` | float | No | `0.5` | Hybrid weighting (0.0 = pure BM25, 1.0 = pure vector) |
| `top_k` | int | No | `5` | Maximum results to return (1-50) |
| `threshold` | float | No | `0.7` | Minimum similarity score (0.0-1.0) |

**Search Modes:**

- **`"hybrid"`** (default): Combines vector semantic search + BM25 keyword search
- **`"vector"`**: Pure semantic similarity search
- **`"bm25"`**: Pure keyword/exact term matching

**Alpha Weighting:**
- `1.0`: 100% vector search (semantic only)
- `0.5`: 50% vector + 50% BM25 (balanced hybrid)
- `0.0`: 100% BM25 search (keyword only)

**Response:**

```json
{
  "results": [
    {
      "text": "Document chunk text content...",
      "source": "/path/to/document.md",
      "score": 0.85,
      "vector_score": 0.72,
      "bm25_score": 0.95,
      "chunk_id": "chunk_123abc",
      "metadata": {
        "file_name": "document.md",
        "chunk_index": 0,
        "total_chunks": 5,
        "file_size": 10240,
        "creation_date": "2024-12-15",
        "last_modified_date": "2024-12-15",
        "doc_id": "/path/to/document.md"
      }
    }
  ],
  "query_time_ms": 45.2,
  "total_results": 1
}
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `results` | array | Search results (see below) |
| `query_time_ms` | float | Query execution time in milliseconds |
| `total_results` | int | Number of results returned |

**Result Object:**

| Field | Type | Description |
|-------|------|-------------|
| `text` | string | Document chunk content |
| `source` | string | Full path to source document |
| `score` | float | Combined relevance score |
| `vector_score` | float/null | Individual vector similarity score |
| `bm25_score` | float/null | Individual BM25 keyword score |
| `chunk_id` | string | Unique chunk identifier |
| `metadata` | object | Document metadata (see below) |

**Metadata Object:**

| Field | Type | Description |
|-------|------|-------------|
| `file_name` | string | Base filename |
| `chunk_index` | int | Chunk position in document |
| `total_chunks` | int | Total chunks in document |
| `file_size` | int | File size in bytes |
| `creation_date` | string | File creation date (ISO 8601) |
| `last_modified_date` | string | File modification date (ISO 8601) |
| `doc_id` | string | Unique document identifier |

**Examples:**

```bash
# Hybrid search (default)
curl -X POST http://localhost:8000/query/ \
  -H "Content-Type: application/json" \
  -d '{"query": "authentication"}'

# BM25 keyword search
curl -X POST http://localhost:8000/query/ \
  -H "Content-Type: application/json" \
  -d '{"query": "AuthenticationError", "mode": "bm25"}'

# Weighted hybrid search
curl -X POST http://localhost:8000/query/ \
  -H "Content-Type: application/json" \
  -d '{"query": "api authentication", "mode": "hybrid", "alpha": 0.7}'
```

---

### GET /query/count

Get total number of indexed documents and chunks.

**Response:**

```json
{
  "total_documents": 25,
  "total_chunks": 125
}
```

---

## Indexing Endpoints

### POST /index

Start indexing documents from specified paths.

**Request Body:**

```json
{
  "paths": ["/path/to/docs", "/another/path"],
  "recursive": true,
  "chunk_size": 512,
  "overlap": 50
}
```

**Parameters:**

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `paths` | array | Yes | - | Array of file/directory paths to index |
| `recursive` | bool | No | `true` | Recursively scan subdirectories |
| `chunk_size` | int | No | `512` | Token size for text chunks |
| `overlap` | int | No | `50` | Token overlap between chunks |

**Response:**

```json
{
  "job_id": "job_123abc",
  "status": "started",
  "message": "Indexing started for 2 paths",
  "estimated_duration": "2-5 minutes"
}
```

---

### POST /index/add

Add additional documents to existing index without clearing.

**Request Body:** Same as `/index`

**Response:** Same as `/index`

---

### DELETE /index

Clear all indexed data (documents and vectors).

**Response:**

```json
{
  "message": "Index cleared successfully",
  "documents_removed": 25,
  "chunks_removed": 125
}
```

---

## Error Responses

All endpoints return standard HTTP status codes:

- `200` - Success
- `400` - Bad Request (invalid parameters)
- `422` - Validation Error (invalid data format)
- `500` - Internal Server Error
- `503` - Service Unavailable (indexing in progress)

**Error Response Format:**

```json
{
  "detail": "Error message describing the issue"
}
```

**Validation Error Format:**

```json
{
  "detail": [
    {
      "loc": ["body", "alpha"],
      "msg": "ensure this value is less than or equal to 1.0",
      "type": "value_error.const"
    }
  ]
}
```

---

## Rate Limiting

- Query endpoints: 100 requests per minute per IP
- Indexing endpoints: 10 requests per hour per IP

Rate limit headers are included in responses:
- `X-RateLimit-Limit`: Maximum requests allowed
- `X-RateLimit-Remaining`: Requests remaining in window
- `X-RateLimit-Reset`: Time when limit resets (Unix timestamp)

---

## Authentication

Currently no authentication required. Configure API keys for external access:

- `OPENAI_API_KEY`: Required for embeddings (vector search)
- `ANTHROPIC_API_KEY`: Required for summarization features

---

## Content Types

- **Request**: `application/json`
- **Response**: `application/json`
- **Encoding**: UTF-8

---

## Versioning

API version is included in `/health` response. Current version: `1.0.0`

Breaking changes will increment major version. Backward compatibility maintained within major versions.