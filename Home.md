
![Agent Brain, Intelligent Memory for AI Coding Agents](https://github.com/user-attachments/assets/214e90f7-bb6c-40c4-a57d-1ef8f10c757f)

---

# Agent Brain

A production-grade RAG (Retrieval-Augmented Generation) document indexing and semantic search system designed for AI agents and applications.

## Overview

Agent Brain is a monorepo containing four packages:

| Package | Description |
|---------|-------------|
| **agent-brain-server** | FastAPI REST API for document indexing and semantic search |
| **agent-brain-cli** | Command-line interface for managing the server |
| **agent-brain-skill** | Claude Code skill for AI-powered documentation queries |
| **agent-brain-plugin** | Claude Code plugin with 24 commands, 3 agents, and 2 skills |

## Key Features

<img width="1815" height="1045" alt="image" src="https://github.com/user-attachments/assets/eee77ecc-7334-4324-ba7c-c64b501baf52" />
<img width="1468" height="1075" alt="image" src="https://github.com/user-attachments/assets/a95a0493-c70d-4ce9-ada2-6f94ae00deb4" />
<img width="1824" height="1051" alt="image" src="https://github.com/user-attachments/assets/a5978c9a-a987-448f-a5f3-3e1a636e2752" />
<img width="1865" height="1045" alt="image" src="https://github.com/user-attachments/assets/aa1e9e20-acab-42b8-8cfc-cbedb1240a77" />
<img width="1865" height="1045" alt="image" src="https://github.com/user-attachments/assets/4280bb11-bd66-43fd-94dc-a112ebf5914e" />
<img width="1865" height="1045" alt="image" src="https://github.com/user-attachments/assets/c913b3a5-80f9-46bc-ae63-2a08456ded4f" />
<img width="1865" height="1045" alt="image" src="https://github.com/user-attachments/assets/8229ca70-d03c-433b-9a29-c74cd718d60a" />
<img width="1865" height="1045" alt="image" src="https://github.com/user-attachments/assets/5cea240e-7604-4929-bcfe-9a12a96ffdb2" />
<img width="1865" height="1045" alt="image" src="https://github.com/user-attachments/assets/f44473a5-7c96-45ed-bc12-4bd1cc18f335" />
<img width="1865" height="1045" alt="image" src="https://github.com/user-attachments/assets/36bba301-c620-4d8b-9924-7c65f042e0eb" />
<img width="1865" height="1045" alt="image" src="https://github.com/user-attachments/assets/e2aeb891-cfe7-412b-a239-08d801f5eaaa" />
<img width="1865" height="1045" alt="image" src="https://github.com/user-attachments/assets/425ea7d6-548a-4f17-abdd-ba1cb4d047c6" />
<img width="1865" height="1045" alt="image" src="https://github.com/user-attachments/assets/94fb8bee-afb7-413f-8db1-1209d32ea1aa" />
<img width="1865" height="1045" alt="image" src="https://github.com/user-attachments/assets/91302634-a074-47e0-bed8-e60387fa3394" />



### Search Capabilities
- **Hybrid Search**: Combines semantic (Vector) + keyword (BM25) with tunable alpha weighting
- **GraphRAG** (NEW): Knowledge graph-based retrieval with entity relationships
- **Multi-Mode Search**: VECTOR, BM25, HYBRID, GRAPH, and MULTI (RRF fusion)
- **AST-Aware Code Indexing**: 9+ languages with tree-sitter parsing


### Pluggable Providers (NEW)
- **Embedding Providers**: OpenAI, Ollama, Cohere
- **Summarization Providers**: Anthropic, OpenAI, Gemini, Grok, Ollama
- **Fully Local Mode**: Run completely offline with Ollama

### Architecture
- **Multi-Instance Architecture**: Per-project isolation with automatic port allocation
- **Singleton Services**: Shared service instances for efficiency
- **Async Throughout**: All I/O operations are async for performance

### Integration
- **REST API**: Full OpenAPI-documented REST interface
- **Claude Code Plugin**: 24 commands for complete workflow integration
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

### Provider Configuration
- [[Agent-Skill-Provider-Configuration]] - Configure embedding and summarization providers
- [[Agent-Skill-Installation-Guide]] - Installation and setup
- [[Agent-Skill-Interactive-Setup]] - Interactive setup guide
- [[Agent-Skill-Version-Management]] - Version management

### Plugin & Skill
- [[Plugin-Guide]] - Complete plugin documentation
- [[Plugin-README]] - Plugin installation guide
- [[Agent-Skill-Definition]] - Claude Code skill definition
- [[Agent-Skill-Integration-Guide]] - Integration patterns
- [[Agent-Skill-Server-Discovery-Guide]] - Server auto-discovery
- [[Agent-Skill-Troubleshooting-Guide]] - Troubleshooting guide

---

## Plugin Commands

### Search Commands
| Command | Description |
|---------|-------------|
| [[Command-Search]] | Multi-mode search with automatic mode selection |
| [[Command-Semantic]] | Pure vector/semantic search |
| [[Command-Keyword]] | Alias for BM25 keyword search |
| [[Command-BM25]] | BM25 keyword search |
| [[Command-Vector]] | Vector (semantic) search |
| [[Command-Hybrid]] | Hybrid search (BM25 + Vector) |
| [[Command-Graph]] | GraphRAG knowledge graph search |
| [[Command-Multi]] | Multi-mode RRF fusion search |

### Server Management Commands
| Command | Description |
|---------|-------------|
| [[Command-Start]] | Start the Agent Brain server |
| [[Command-Stop]] | Stop the running server |
| [[Command-Status]] | Check server status |
| [[Command-List]] | List running Agent Brain instances |
| [[Command-Index]] | Index documents or code |
| [[Command-Reset]] | Reset/clear the index |

### Setup & Configuration Commands
| Command | Description |
|---------|-------------|
| [[Command-Init]] | Initialize project for Agent Brain |
| [[Command-Install]] | Install Agent Brain CLI |
| [[Command-Setup]] | Interactive setup wizard |
| [[Command-Config]] | Configure settings |
| [[Command-Verify]] | Verify configuration |
| [[Command-Help]] | Show help |
| [[Command-Version]] | Show version information |

### Provider Configuration Commands
| Command | Description |
|---------|-------------|
| [[Command-Providers]] | List and configure providers |
| [[Command-Embeddings]] | Configure embedding provider |
| [[Command-Summarizer]] | Configure summarization provider |

---

## Plugin Agents

| Agent | Description |
|-------|-------------|
| [[Agent-Search-Assistant]] | Intelligent search assistant for complex queries |
| [[Agent-Setup-Assistant]] | Guided setup and configuration assistant |
| [[Agent-Research-Assistant]] | Research assistant for deep exploration |

---

## Feature Specifications

### Feature 103 - Pluggable Providers (NEW)
- [[Pluggable-Providers-Spec]] - Pluggable provider specification
- [[Pluggable-Providers-Plan]] - Implementation plan
- [[Pluggable-Providers-Tasks]] - Implementation tasks
- [[Pluggable-Providers-Quickstart]] - Provider quickstart guide
- [[Pluggable-Providers-Research]] - Research notes
- [[Pluggable-Providers-Data-Model]] - Data model

### Feature 109 - Multi-Instance Architecture
- [[Multi-Instance-Architecture-Spec]] - Per-project isolation specification
- [[Multi-Instance-Architecture-Plan]] - Implementation plan
- [[Multi-Instance-Architecture-Tasks]] - Implementation tasks
- [[Multi-Instance-Architecture-Quickstart]] - Quickstart guide
- [[Multi-Instance-Architecture-Research]] - Research notes
- [[Multi-Instance-Architecture-Data-Model]] - Data model

### Feature 113 - GraphRAG Integration
- [[GraphRAG-Integration-Spec]] - Knowledge graph integration specification
- [[GraphRAG-Integration-Plan]] - Implementation plan
- [[GraphRAG-Integration-Tasks]] - Implementation tasks
- [[GraphRAG-Integration-Quickstart]] - Quickstart guide
- [[GraphRAG-Integration-Research]] - Research notes
- [[GraphRAG-Integration-Data-Model]] - Data model

### Feature 114 - Agent Brain Plugin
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

---

## Search Modes

| Mode | Algorithm | Best For |
|------|-----------|----------|
| `VECTOR` | Cosine similarity | Conceptual queries, "how does X work" |
| `BM25` | TF-IDF + BM25 | Exact terms, error messages, symbols |
| `HYBRID` | Vector + BM25 (alpha blend) | General search (default) |
| `GRAPH` | Knowledge graph traversal | Entity relationships |
| `MULTI` | RRF over all modes | Maximum recall |

## Supported Providers

### Embedding Providers
| Provider | Models | Local |
|----------|--------|-------|
| OpenAI | text-embedding-3-large, text-embedding-3-small | No |
| Ollama | nomic-embed-text, mxbai-embed-large | Yes |
| Cohere | embed-english-v3.0, embed-multilingual-v3.0 | No |

### Summarization Providers
| Provider | Models | Local |
|----------|--------|-------|
| Anthropic | claude-haiku-4-5-20251001, claude-sonnet-4-5-20250514 | No |
| OpenAI | gpt-5, gpt-5-mini | No |
| Gemini | gemini-3-flash, gemini-3-pro | No |
| Grok | grok-4, grok-4-fast | No |
| Ollama | llama4:scout, mistral-small3.2, qwen3-coder | Yes |

## Technology Stack

- **Server**: FastAPI + Uvicorn
- **Vector Store**: ChromaDB (HNSW, cosine similarity)
- **BM25 Index**: LlamaIndex BM25Retriever
- **Graph Store**: SimplePropertyGraphStore / Kuzu
- **Embeddings**: OpenAI text-embedding-3-large (3072 dimensions) or Ollama
- **Summarization**: Claude Haiku or Ollama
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
