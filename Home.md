# Doc-Serve

A RAG-based (Retrieval-Augmented Generation) document indexing and semantic search system. Doc-Serve enables AI assistants and applications to query domain-specific documentation using natural language.

## Overview

Doc-Serve is a monorepo containing three packages:

| Package | Description |
|---------|-------------|
| **doc-serve-server** | FastAPI REST API for document indexing and semantic search |
| **doc-svr-ctl** | Command-line interface for managing the server |
| **doc-serve-skill** | Claude Code skill for AI-powered documentation queries |

## Features

- **🔍 Hybrid Search**: Combines semantic meaning (Vector) with exact keyword matching (BM25)
- **🧠 Semantic Search**: Natural language queries using OpenAI embeddings
- **🔤 Keyword Search (BM25)**: Precise term matching for technical documentation, error codes, and function names
- **⚖️ Alpha Weighting**: Tunable balance between semantic and keyword search (0.0-1.0)
- **📊 Scoring Transparency**: Individual vector_score and bm25_score in results
- **🗄️ Vector Store**: ChromaDB for efficient similarity search
- **📄 Context-Aware Chunking**: Intelligent document splitting with overlap
- **💻 Multi-Instance Architecture**: Per-project isolation with auto-port allocation (NEW)
- **🖥️ Code Indexing**: AST-aware chunking for 9+ languages including C# (NEW)
- **🌐 REST API**: Full OpenAPI-documented REST interface
- **💻 CLI Tool**: Comprehensive command-line management with rich output
- **🤖 Claude Integration**: Native Claude Code skill for AI workflows

## Quick Start

### Prerequisites

- Python 3.10+
- [Poetry](https://python-poetry.org/docs/#installation) (dependency management)
- [Task](https://taskfile.dev/installation/) (task runner)
- OpenAI API key
- Anthropic API key

### Installation

```bash
# Clone the repository
git clone https://github.com/spillwave/doc-serve.git
cd doc-serve

# Install all dependencies
task install

# List available commands
task --list
```

### Configuration

```bash
# Copy the example environment file
cp doc-serve-server/.env.example doc-serve-server/.env

# Edit and add your API keys
# OPENAI_API_KEY=sk-your-openai-key
# ANTHROPIC_API_KEY=sk-ant-your-anthropic-key
```

### Running (Multi-Instance Mode - Recommended)

```bash
# Initialize project for doc-serve (creates .claude/doc-serve/)
doc-svr-ctl init

# Start server with auto-port allocation
doc-svr-ctl start --daemon

# Check server status
doc-svr-ctl status

# List all running instances
doc-svr-ctl list
```

The server starts on an automatically assigned port. The actual port is written to `.claude/doc-serve/runtime.json`.

### Running (Legacy Single-Instance Mode)

```bash
# Start development server
task dev

# Check server status
task status

# Open API docs in browser
task docs
```

The server starts at `http://127.0.0.1:8000` with interactive docs at `/docs`.

### Using the CLI

```bash
# Check server status
task status

# Index documents
task index -- /path/to/documents

# Query with different search modes
task query -- "how to configure authentication"           # Hybrid (default)
task query -- "error code 404" --mode bm25               # Keyword search
task query -- "authentication flow" --mode hybrid --alpha 0.8  # Weighted hybrid

# Reset the index
task reset
```

## Search Modes

Doc-Serve supports three powerful search modes:

| Mode | Description | Use Case | Example |
|------|-------------|----------|---------|
| **Hybrid** (default) | Combines semantic and keyword search | General queries, best balance | `task query "api authentication"` |
| **Vector** | Pure semantic similarity | Conceptual questions | `task query "how authentication works"` |
| **BM25** | Pure keyword matching | Function names, error codes | `task query "AuthenticationError" --mode bm25` |

### Alpha Weighting

Control the balance between semantic and keyword search:
- `alpha = 1.0`: Pure semantic search (100% vector)
- `alpha = 0.5`: Balanced hybrid (50% vector, 50% BM25) - **recommended default**
- `alpha = 0.0`: Pure keyword search (100% BM25)

```bash
# Pure semantic search
task query "authentication" --mode hybrid --alpha 1.0

# Balanced hybrid (default)
task query "authentication" --mode hybrid --alpha 0.5

# Pure keyword search
task query "authentication" --mode hybrid --alpha 0.0
```

## Task Commands

All operations use [Task](https://taskfile.dev). Run `task --list` to see all available commands.

| Command | Description |
|---------|-------------|
| `task install` | Install all dependencies |
| `task dev` | Start development server |
| `task test` | Run all tests |
| `task before-push` | Run all checks before pushing |
| `task build` | Build all packages |

## Architecture

```
doc-serve/
├── Taskfile.yml          # Root task runner
├── doc-serve-server/     # FastAPI server
│   ├── Taskfile.yml
│   └── doc_serve_server/
│       ├── api/          # REST endpoints
│       ├── config/       # Settings management
│       ├── indexing/     # Document processing
│       ├── models/       # Pydantic models
│       ├── services/     # Business logic
│       └── storage/      # Vector store
├── doc-svr-ctl/          # CLI tool
│   ├── Taskfile.yml
│   └── doc_svr_ctl/
│       ├── client/       # API client
│       └── commands/     # CLI commands
├── doc-serve-skill/      # Claude skill
│   └── doc-serve/
│       └── SKILL.md      # Skill definition
└── docs/                 # Documentation
```

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check |
| `/health/status` | GET | Detailed indexing status |
| `/query` | POST | Semantic search |
| `/query/count` | GET | Document count |
| `/index` | POST | Start indexing |
| `/index/add` | POST | Add documents incrementally |
| `/index` | DELETE | Clear index |

## Documentation

### Core Guides
- [[User-Guide]] - How to use Doc-Serve
- [[Developer-Guide]] - Setup and contribution guide
- [[Quick-Start]] - Get started quickly

### Feature Documentation
- [[Multi-Instance-Architecture-Spec]] - Per-project isolation with auto-port (Feature 109)
- [[Multi-Instance-Architecture-Quickstart]] - Multi-instance quickstart guide
- [[CSharp-Language-Support-Spec]] - C# code indexing (Feature 110)
- [[Skill-Auto-Discovery-Spec]] - Skill instance discovery (Feature 111)

### Agent Skill Documentation
- [[Agent-Skill-Definition]] - Claude Code skill definition
- [[Agent-Skill-API-Reference]] - Full API documentation
- [[Agent-Skill-BM25-Search-Guide]] - BM25 search guide
- [[Agent-Skill-Vector-Search-Guide]] - Vector search guide
- [[Agent-Skill-Hybrid-Search-Guide]] - Hybrid search guide
- [[Agent-Skill-Server-Discovery-Guide]] - Server discovery guide
- [[Agent-Skill-Integration-Guide]] - Integration guide
- [[Agent-Skill-Troubleshooting-Guide]] - Troubleshooting guide

### Roadmap & Specs
- [[Product-Roadmap]] - Future plans and features
- [[Specification-Mapping]] - Mapping of specs to features
- [[BM25-Hybrid-Retrieval-Spec]] - BM25 hybrid retrieval specification
- [[BM25-Hybrid-Retrieval-Tasks]] - BM25 implementation tasks


## Technology Stack

- **Task Runner**: [Task](https://taskfile.dev)
- **Server**: FastAPI + Uvicorn
- **Vector Store**: ChromaDB
- **Embeddings**: OpenAI text-embedding-3-large
- **Summarization**: Claude Haiku
- **Indexing**: LlamaIndex
- **CLI**: Click + Rich
- **Build System**: Poetry

## Contributing

See the [Developer Guide](docs/DEVELOPERS_GUIDE.md) for setup instructions.

**Before pushing changes**, always run:

```bash
task before-push
```

## License

MIT License - see LICENSE file for details.
