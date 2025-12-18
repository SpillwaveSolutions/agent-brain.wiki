# BM25 Hybrid Retrieval Specification

**Feature Branch**: `100-bm25-hybrid-retrieval`
**Created**: 2025-12-18
**Status**: ✅ COMPLETED - All Tasks Implemented
**Input**: Product Roadmap Phase 2

## Overview

This specification outlines the implementation of BM25 keyword search and hybrid retrieval capabilities for Doc-Serve, enabling users to search documents using exact term matching, semantic similarity, or a combination of both approaches.

## User Scenarios & Testing

### User Story 1 - Query with BM25 Keyword Search (Priority: P1) ✅ COMPLETED

A user wants to search documents using exact keyword matching for precise technical queries like function names, error codes, or specific terms.

**Why this priority**: BM25 enables precise term matching that vector search may miss. Essential for technical documentation where exact strings matter.

**Independent Test**: POST query with `mode=bm25` and verify exact keyword matches appear first in results.

**Acceptance Scenarios**:

1. **Given** documents are indexed, **When** I POST to `/query` with `mode=bm25` and query "RecursiveCharacterTextSplitter", **Then** results containing the exact term appear first with high BM25 scores
2. **Given** documents indexed with code examples, **When** I query for "ERROR_CODE_404", **Then** exact matches are returned regardless of semantic meaning
3. **Given** no BM25 index exists, **When** I POST a BM25 query, **Then** I receive a 503 error indicating BM25 index not ready
4. **Given** documents indexed, **When** I query for a term not in any document, **Then** I receive an empty results array

---

### User Story 2 - Hybrid Search with Relative Score Fusion (Priority: P1) ✅ COMPLETED

A user wants the best of both semantic and keyword search, combining vector similarity with BM25 term matching using Relative Score Fusion.

**Why this priority**: Hybrid search provides the most robust retrieval quality by leveraging both approaches. This is the recommended default mode.

**Independent Test**: POST query with `mode=hybrid` and verify results combine both vector and BM25 rankings intelligently.

**Acceptance Scenarios**:

1. **Given** documents indexed, **When** I POST to `/query` with `mode=hybrid`, **Then** results blend vector and BM25 rankings using Relative Score Fusion
2. **Given** a query with both semantic meaning and exact terms, **When** I use hybrid mode, **Then** documents matching both criteria rank highest
3. **Given** hybrid mode query, **When** I examine response metadata, **Then** I see separate `vector_score` and `bm25_score` fields plus combined `score`
4. **Given** default query without mode specified, **When** I POST to `/query`, **Then** hybrid mode is used by default

---

### User Story 3 - Alpha Weight Configuration (Priority: P2) ✅ COMPLETED

A user wants to tune the balance between vector and keyword search in hybrid mode to optimize for their specific use case.

**Why this priority**: Different use cases benefit from different balances. Technical docs may favor BM25, conceptual docs may favor vector.

**Independent Test**: POST queries with different alpha values and verify score weighting changes accordingly.

**Acceptance Scenarios**:

1. **Given** hybrid mode, **When** I set `alpha=1.0`, **Then** results are 100% vector-weighted
2. **Given** hybrid mode, **When** I set `alpha=0.0`, **Then** results are 100% BM25-weighted
3. **Given** hybrid mode, **When** I set `alpha=0.5`, **Then** results are equally balanced between vector and BM25
4. **Given** invalid alpha value like `1.5`, **When** I POST query, **Then** I receive a 422 validation error

---

### User Story 4 - CLI Search Mode Selection (Priority: P2) ✅ COMPLETED

A user wants to select search modes and configure alpha weighting through the CLI tool.

**Why this priority**: CLI users need access to all search capabilities for automation and testing.

**Independent Test**: Run `doc-svr-ctl query "text" --mode bm25` and check results.

**Acceptance Scenarios**:

1. **Given** CLI tool installed, **When** I run `doc-svr-ctl query "test" --mode bm25`, **Then** results use BM25 scoring
2. **Given** CLI tool, **When** I run `doc-svr-ctl query "test" --mode hybrid --alpha 0.8`, **Then** results use 80% vector, 20% BM25 weighting
3. **Given** CLI tool, **When** I run `doc-svr-ctl query "test" --scores`, **Then** output includes individual vector and BM25 scores
4. **Given** invalid mode like `--mode invalid`, **When** I run CLI command, **Then** I receive an error message

---

### User Story 5 - Enhanced Scoring Metadata (Priority: P3) ✅ COMPLETED

A user wants to see individual scores for vector and BM25 components in hybrid search results.

**Why this priority**: Debugging and transparency - users need to understand how results are scored.

**Independent Test**: Verify `vector_score` and `bm25_score` are present in API response.

**Acceptance Scenarios**:

1. **Given** hybrid mode query, **When** I examine response, **Then** each result includes `vector_score` and `bm25_score` fields
2. **Given** vector-only mode query, **When** I examine response, **Then** `bm25_score` is `null` and `vector_score` has a value
3. **Given** BM25-only mode query, **When** I examine response, **Then** `vector_score` is `null` and `bm25_score` has a value
4. **Given** CLI with `--scores` flag, **When** I run query, **Then** individual scores are displayed in terminal output

## Technical Implementation

### Architecture Changes

#### New Components
- `BM25IndexManager`: Manages BM25 index persistence and loading
- Enhanced `QueryService`: Support for BM25 and hybrid query execution
- Updated `QueryRequest`/`QueryResult` models with new fields
- CLI enhancements with new command-line options

#### Modified Components
- `IndexingService`: Now builds both vector and BM25 indexes
- `/query` API endpoint: Routes to appropriate query handler
- CLI query command: Supports mode selection and alpha weighting

### API Changes

#### Request Changes
```json
{
  "query": "search terms",
  "mode": "hybrid",  // "vector" | "bm25" | "hybrid" (default: "hybrid")
  "alpha": 0.5,      // 0.0-1.0 (default: 0.5)
  "top_k": 5,
  "threshold": 0.7
}
```

#### Response Changes
```json
{
  "results": [
    {
      "text": "...",
      "source": "docs/guide.md",
      "score": 0.85,
      "vector_score": 0.72,    // NEW: individual vector score
      "bm25_score": 0.95,      // NEW: individual BM25 score
      "chunk_id": "chunk_123",
      "metadata": {...}
    }
  ],
  "query_time_ms": 145.2,
  "total_results": 1
}
```

### CLI Changes

#### New Options
- `--mode {vector,bm25,hybrid}`: Select search mode (default: hybrid)
- `--alpha FLOAT`: Alpha weighting for hybrid mode (0.0-1.0, default: 0.5)
- `--scores`: Display individual vector and BM25 scores

#### Examples
```bash
# Keyword search for exact terms
doc-svr-ctl query "AuthenticationError" --mode bm25

# Hybrid search with custom weighting
doc-svr-ctl query "api authentication" --mode hybrid --alpha 0.7

# Show detailed scoring
doc-svr-ctl query "search terms" --scores
```

### Implementation Details

#### Fusion Algorithm
Uses **Relative Score Fusion** with configurable weights:
- `retriever_weights = [alpha, 1-alpha]`
- Alpha = 1.0: Pure vector search
- Alpha = 0.0: Pure BM25 search
- Alpha = 0.5: Balanced hybrid (recommended default)

#### Index Persistence
- BM25 index saved to `./bm25_index/` directory
- Persists across server restarts
- Minimal storage overhead (< 50% of vector index size)

#### Performance Characteristics
- BM25 queries: < 1ms latency
- Hybrid queries: ~2-3ms latency (negligible overhead)
- Index build: ~10-20% additional time during document ingestion

### Testing Strategy

#### Unit Tests
- `test_bm25_retrieval.py`: BM25 algorithm correctness
- `test_hybrid_fusion.py`: Fusion logic validation

#### Integration Tests
- `test_bm25_api.py`: API endpoint validation
- `test_hybrid_api.py`: Hybrid mode end-to-end
- `test_alpha_weighting.py`: Alpha parameter validation
- `test_cli_query_modes.py`: CLI functionality

#### Coverage Requirements
- Server code: > 50% coverage (achieved: 68.36%)
- CLI code: > 50% coverage (achieved: 76.19%)
- All new features fully tested

### Quality Assurance

#### Pre-commit Requirements
```bash
task pr-qa-gate  # Mandatory before any push
```
Runs: linting, type checking, testing, coverage validation

#### Code Standards
- **Linting**: Ruff (Python linter/formatter)
- **Type Checking**: mypy (strict mode)
- **Testing**: pytest with coverage reporting
- **Documentation**: Inline docstrings + external docs

### Deployment Considerations

#### Backward Compatibility
- Existing vector-only queries work unchanged
- Default behavior remains hybrid search
- No breaking changes to existing API contracts

#### Migration Path
- No migration required for existing users
- New features are additive
- Old behavior preserved as defaults

#### Monitoring
- Query latency metrics available via `/health` endpoints
- Index status reporting for both vector and BM25 indexes
- Error handling for missing indexes or invalid parameters

## Success Metrics

✅ **All Tasks Completed**: 28/28 SDD tasks marked complete
✅ **Zero Breaking Changes**: Existing functionality preserved
✅ **Performance Targets Met**: Query latency < 5ms, index overhead < 50%
✅ **Test Coverage Achieved**: 68% server, 76% CLI coverage
✅ **Documentation Updated**: User guides, API docs, CLI help
✅ **Quality Gates Passed**: All linting, type checking, and testing

## Related Documents

- **[Tasks](BM25-Hybrid-Retrieval-Tasks)**: Complete task breakdown with implementation details
- **[Plan](BM25-Hybrid-Retrieval-Plan)**: Implementation planning and rationale
- **[Quickstart](BM25-Hybrid-Retrieval-Quickstart)**: Usage examples and validation
- **[Research](BM25-Hybrid-Retrieval-Research)**: Technical research and decisions
- **[Data Model](BM25-Hybrid-Retrieval-Data-Model)**: Schema and data structure changes