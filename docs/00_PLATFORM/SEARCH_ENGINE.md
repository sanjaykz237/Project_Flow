# Search Engine

Version: 1.0

Status:
Implementation Specification

Priority:
P0 (Critical)

Owner:
Platform Team

Related Documents

- MEMORY_ENGINE.md
- QUERY_BUS.md
- DATABASE_ARCHITECTURE.md
- ARTIFACT_ENGINE.md
- PLATFORM_ARCHITECTURE.md

---

# Executive Summary

The Search Engine is responsible for finding **anything** inside AI-OS.

Unlike a traditional database search, AI-OS supports:

- Keyword Search
- Semantic Search
- Hybrid Search
- Metadata Search
- Full Text Search
- AI Search
- Vector Search

Everything becomes searchable.

---

# Vision

Search should work like

ChatGPT Memory

+

GitHub Search

+

VS Code Search

+

Google

+

Notion Search

+

Cursor Search

↓

One Global Search

---

# Design Goals

✓ Fast

✓ Accurate

✓ Semantic

✓ Multi-source

✓ Multi-tenant

✓ Incremental

✓ AI-powered

✓ Extensible

---

# Search Architecture

```
                      User
                       │
                       ▼
               Search API Gateway
                       │
         ┌─────────────┼──────────────┐
         ▼             ▼              ▼
 Keyword Search   Vector Search   Metadata Search
         │             │              │
         ▼             ▼              ▼
 PostgreSQL        Qdrant        PostgreSQL
         │             │
         └──────┬──────┘
                ▼
          Ranking Engine
                │
                ▼
        Search Response Builder
                │
                ▼
             Frontend
```

---

# Search Domains

The engine indexes

Projects

Conversations

Messages

Artifacts

Images

Videos

PDFs

Code

Markdown

Agents

Marketplace

Workflows

MCP Servers

Deployments

Notifications

Logs

Terminal History

---

# Search Types

## Keyword Search

Uses

PostgreSQL Full Text Search

Example

```
docker compose
```

Returns

Documents containing those words.

---

## Semantic Search

Uses

Qdrant

Embeddings

Example

```
How do I deploy FastAPI?

```

Finds

```
Deploy Python API using Docker
```

Even if exact words differ.

---

## Hybrid Search

Combines

Keyword Score

+

Vector Score

+

Popularity

+

Recency

↓

Final Score

---

# Search Pipeline

```
Query

↓

Normalize

↓

Spell Correction

↓

Synonym Expansion

↓

Intent Detection

↓

Keyword Search

↓

Vector Search

↓

Merge

↓

Ranking

↓

Filters

↓

Results
```

---

# Query Processing

Normalize

↓

Remove Stop Words

↓

Lowercase

↓

Language Detection

↓

Tokenization

↓

Embedding (optional)

---

# Indexing Pipeline

```
New Document

↓

Content Extraction

↓

Metadata Extraction

↓

Chunking

↓

Embedding

↓

Keyword Index

↓

Vector Index

↓

Ready
```

---

# Supported File Types

Markdown

PDF

Word

PowerPoint

CSV

Excel

JSON

YAML

HTML

Images (OCR)

Videos (captions)

Audio (transcripts)

ZIP (metadata)

---

# Metadata Index

Every object stores

ID

Type

Owner

Project

Workspace

Tags

Labels

Created

Updated

Visibility

Permissions

Language

---

# Ranking Formula

```
Final Score

=

0.40 × Vector

+

0.30 × Keyword

+

0.15 × Recency

+

0.10 × Popularity

+

0.05 × User Preference
```

Weights configurable.

---

# Filters

Project

Workspace

Owner

Agent

Type

Tags

Language

Created Date

Modified Date

Visibility

MCP Server

Runtime

Status

---

# Facets

Examples

```
Projects (52)

Conversations (134)

Images (20)

Videos (4)

PDFs (42)

Agents (11)

Servers (8)
```

---

# Suggestions

As user types

↓

Autocomplete

↓

Recent Searches

↓

Trending

↓

AI Suggestions

↓

History

---

# AI Search

The query may be rewritten.

Example

User

```
docker error
```

AI

↓

```
Docker daemon connection failed
```

↓

Better search quality.

---

# Search API

```
GET

/api/search

POST

/api/search/vector

POST

/api/search/hybrid

GET

/api/search/suggestions

GET

/api/search/history
```

---

# Search Result

```json
{
  "type":"conversation",
  "title":"Docker Setup",
  "score":0.94,
  "snippet":"...",
  "project":"AI-OS",
  "url":"/workspace/chat/123"
}
```

---

# Security

Search respects

RBAC

Workspace

Organization

Permissions

Visibility

Private data never appears.

---

# Analytics

Track

Popular Queries

No Result Queries

Average Time

Click-through Rate

Top Projects

Search Latency

Cache Hits

Embedding Cost

---

# Performance Goals

Autocomplete

<20 ms

Keyword Search

<50 ms

Vector Search

<150 ms

Hybrid Search

<250 ms

---

# Future

Multilingual Search

↓

Voice Search

↓

Image Search

↓

Video Search

↓

Cross-workspace Search

↓

Federated Search

↓

AI Agent Search

↓

Knowledge Graph

---

# Folder Structure

```
search/

api/

providers/

postgres/

qdrant/

ranking/

embeddings/

suggestions/

analytics/

tests/
```

---

# Definition of Done

The Search Engine is complete when

✓ Keyword search works.

✓ Semantic search works.

✓ Hybrid ranking works.

✓ Metadata filtering works.

✓ Permissions are enforced.

✓ Suggestions work.

✓ Analytics are collected.

✓ Performance targets are achieved.