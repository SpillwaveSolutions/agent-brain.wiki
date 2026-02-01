# Agent Brain

A production-grade RAG (Retrieval-Augmented Generation) document indexing and semantic search system designed for AI agents and applications.

## Overview

Agent Brain is a monorepo containing four packages:

| Package | Description |
|---------|-------------|
| **agent-brain-server** | FastAPI REST API for document indexing and semantic search |
| **agent-brain-cli** | Command-line interface for managing the server |
| **agent-brain-skill** | Claude Code skill for AI-powered documentation queries |
| **agent-brain-plugin** | Claude Code plugin with 15 commands, 2 agents, and 2 skills |

## Key Features

### Search Capabilities
- **Hybrid Search**: Combines semantic (Vector) + keyword (BM25) with tunable alpha weighting
- **GraphRAG** (NEW): Knowledge graph-based retrieval with entity relationships
- **Multi-Mode Search**: VECTOR, BM25, HYBRID, GRAPH, and MULTI (RRF fusion)
- **AST-Aware Code Indexing**: 9+ languages with tree-sitter parsing

### Architecture
- **Multi-Instance Architecture**: Per-project isolation with automatic port allocation
- **Singleton Services**: Shared service instances for efficiency
- **Async Throughout**: All I/O operations are async for performance

### Integration
- **REST API**: Full OpenAPI-documented REST interface
- **Claude Code Plugin**: 15 commands for complete workflow integration
- **Knowledge Agents**: Specialized agents for research tasks

## Quick Start

```bash
# Install the CLI
pip install agent-brain-cli

# Initialize project
agent-brain init

# Start server
agent-brain start

# Index your codebase
agent-brain index .

# Query with semantic search
agent-brain query "how does authentication work"

# Query with GraphRAG (requires ENABLE_GRAPH_INDEX=true)
agent-brain query "what uses UserService" --mode graph
```

## Documentation

### Getting Started
- [[User-Guide]] - End-user documentation
- [[Quick-Start]] - Get started quickly
- [[Developer-Guide]] - Development setup guide

### Architecture & Design
- [[Architecture-Overview]] - System architecture overview
- [[Design-Overview]] - Complete design documentation index
- [[Diagrams-Index]] - Index of all 93 architecture diagrams

### Core Architecture
- [[Design-Architecture-Overview]] - C4 diagrams and component architecture
- [[Design-Query-Architecture]] - Query routing and search modes
- [[Design-Storage-Architecture]] - ChromaDB, BM25, and graph storage
- [[Design-Class-Diagrams]] - Service classes and interfaces

### Query System
- [[Design-Query-Sequences]] - Sequence diagrams for all query modes
- [[GraphRAG-Guide]] - Complete GraphRAG explanation

### Indexing System
- [[Design-Indexing-Pipeline]] - Document and code indexing flow
- [[Design-Indexing-Sequences]] - Indexing sequence diagrams
- [[Code-Indexing-Guide]] - AST-aware multi-language indexing

### Deployment
- [[Design-Deployment-Architecture]] - Local, Docker, Kubernetes deployments
- [[Design-Deployment-Diagram]] - PlantUML deployment diagrams
- [[Design-Package-Diagrams]] - Package structure diagrams
- [[Design-Component-Diagrams]] - Component interaction diagrams
- [[Deployment-Guide]] - Deployment options and configuration

### Server & CLI
- [[Design-Server-States]] - Server lifecycle state diagrams
- [[Design-CLI-Sequences]] - CLI command sequence flows
- [[Configuration-Reference]] - All configuration options

### API Reference
- [[API-Reference]] - Complete REST API documentation
- [[Agent-Skill-API-Reference]] - Skill API documentation

### Search Guides
- [[Agent-Skill-Vector-Search-Guide]] - Vector (semantic) search
- [[Agent-Skill-BM25-Search-Guide]] - Keyword search
- [[Agent-Skill-Hybrid-Search-Guide]] - Hybrid search
- [[Agent-Skill-Graph-Search-Guide]] - GraphRAG search

### Plugin & Skill
- [[Plugin-Guide]] - Complete plugin documentation
- [[Plugin-README]] - Plugin installation guide
- [[Agent-Skill-Definition]] - Claude Code skill definition
- [[Agent-Skill-Integration-Guide]] - Integration patterns
- [[Agent-Skill-Server-Discovery-Guide]] - Server auto-discovery
- [[Agent-Skill-Troubleshooting-Guide]] - Troubleshooting guide

### Feature Specifications

#### Feature 109 - Multi-Instance Architecture
- [[Multi-Instance-Architecture-Spec]] - Per-project isolation specification
- [[Multi-Instance-Architecture-Plan]] - Implementation plan
- [[Multi-Instance-Architecture-Tasks]] - Implementation tasks
- [[Multi-Instance-Architecture-Quickstart]] - Quickstart guide
- [[Multi-Instance-Architecture-Research]] - Research notes
- [[Multi-Instance-Architecture-Data-Model]] - Data model

#### Feature 113 - GraphRAG Integration
- [[GraphRAG-Integration-Spec]] - Knowledge graph integration specification
- [[GraphRAG-Integration-Plan]] - Implementation plan
- [[GraphRAG-Integration-Tasks]] - Implementation tasks
- [[GraphRAG-Integration-Quickstart]] - Quickstart guide
- [[GraphRAG-Integration-Research]] - Research notes
- [[GraphRAG-Integration-Data-Model]] - Data model

#### Feature 114 - Agent Brain Plugin
- [[Agent-Brain-Plugin-Spec]] - Plugin specification
- [[Agent-Brain-Plugin-Plan]] - Implementation plan
- [[Agent-Brain-Plugin-Tasks]] - Implementation tasks
- [[Agent-Brain-Plugin-Quickstart]] - Quickstart guide
- [[Agent-Brain-Plugin-Research]] - Research notes
- [[Agent-Brain-Plugin-Data-Model]] - Data model

### Roadmaps & Planning
- [[Product-Roadmap]] - Product roadmap and future plans
- [[Specification-Mapping]] - Feature specification mapping
- [[E2E-Testing-Plan]] - End-to-end testing plan
- [[GraphRAG-Integration-Plan]] - GraphRAG integration plan

### Migration & Legacy
- [[Migration-Guide]] - Migration from doc-serve to Agent Brain
- [[Original-Specification]] - Original project specification

## Search Modes

| Mode | Algorithm | Best For |
|------|-----------|----------|
| `VECTOR` | Cosine similarity | Conceptual queries, "how does X work" |
| `BM25` | TF-IDF + BM25 | Exact terms, error messages, symbols |
| `HYBRID` | Vector + BM25 (alpha blend) | General search (default) |
| `GRAPH` | Knowledge graph traversal | Entity relationships |
| `MULTI` | RRF over all modes | Maximum recall |

## Technology Stack

- **Server**: FastAPI + Uvicorn
- **Vector Store**: ChromaDB (HNSW, cosine similarity)
- **BM25 Index**: LlamaIndex BM25Retriever
- **Graph Store**: SimplePropertyGraphStore / Kuzu
- **Embeddings**: OpenAI text-embedding-3-large (3072 dimensions)
- **Summarization**: Claude Haiku
- **AST Parsing**: tree-sitter (9+ languages)
- **CLI**: Click + Rich
- **Build System**: Poetry

## Contributing

See the [[Developer-Guide]] for setup instructions.

**Before pushing changes**, always run:

```bash
task before-push
```

## License

MIT License - see LICENSE file for details.
