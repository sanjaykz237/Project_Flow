# Query Bus

Version: 1.0

Status:
Implementation Specification

Priority:
P0 (Critical)

Owner:
Platform Team

Related Documents

- COMMAND_BUS.md
- EVENT_BUS.md
- DATABASE_ARCHITECTURE.md
- CACHE_ENGINE.md
- SEARCH_ENGINE.md

---

# Executive Summary

The Query Bus is responsible for **reading data** from AI-OS.

Unlike the Command Bus, it **never changes state**.

Its only responsibility is to answer questions efficiently.

Examples

- Get Conversation
- List Projects
- Search Artifacts
- Find MCP Servers
- Get Agent Status
- Search Memory

---

# Philosophy

Commands

↓

Write

Queries

↓

Read

Events

↓

Notify

This separation follows **CQRS (Command Query Responsibility Segregation)**.

---

# High-Level Architecture

```
Client

↓

API

↓

Query Bus

↓

Middleware

↓

Authorization

↓

Cache

↓

Read Model

↓

Database

↓

Response
```

---

# Query Interface

```ts
interface Query {

id:string

type:string

timestamp:Date

userId:string

payload:any

metadata:any

}
```

---

# Query Result

```ts
interface QueryResult<T>{

success:boolean

data:T

cached:boolean

executionTime:number

}
```

---

# Query Lifecycle

```
Created

↓

Validate

↓

Authorize

↓

Cache Lookup

↓

Database

↓

Transform

↓

Return
```

---

# Read Model

Unlike Commands,

Queries use optimized read models.

Example

```
Conversation

↓

Messages

↓

Artifacts

↓

Memory

↓

Aggregated View

↓

Frontend
```

Read models may join multiple tables or precompute values to improve performance.

---

# Example Queries

Workspace

```
GetWorkspace

ListWorkspaces

RecentWorkspaces
```

Projects

```
GetProject

ListProjects

SearchProjects
```

Chat

```
GetConversation

ListConversations

SearchMessages
```

Artifacts

```
GetArtifact

ListArtifacts

SearchArtifacts
```

Runtime

```
ExecutionHistory

ExecutionStatus

RunningJobs
```

Marketplace

```
BrowsePlugins

SearchPlugins

PluginDetails
```

---

# Query Handler

Every Query has one Handler.

```
GetProjectQuery

↓

GetProjectHandler
```

---

# Handler Interface

```ts
interface QueryHandler<TQuery,TResult>{

execute(query:TQuery):Promise<TResult>

}
```

---

# Cache Layer

Lookup Order

```
Redis

↓

Memory Cache

↓

Database

↓

Store Result

↓

Return
```

---

# Caching Strategy

TTL

```
Workspace

30 sec

Projects

60 sec

Marketplace

5 min

Settings

30 min
```

Cache invalidation occurs when related Commands succeed.

---

# Filtering

Supported

- Text Search
- Date Range
- Tags
- Labels
- Owners
- Status
- Project

---

# Sorting

Examples

```
Newest

Oldest

Alphabetical

Updated

Popularity

Downloads
```

---

# Pagination

Cursor-based pagination is preferred.

```json
{
  "cursor":"abc123",
  "limit":25,
  "hasNext":true
}
```

Benefits

- Stable ordering
- Better performance
- Infinite scrolling

---

# Search

Supports

- PostgreSQL Full Text Search
- Vector Search (Qdrant)
- Metadata Search
- Hybrid Search

Future

- Elasticsearch
- OpenSearch

---

# Vector Queries

Examples

```
Find Similar Conversations

Find Similar Documents

Semantic Project Search

Memory Retrieval
```

---

# Authorization

Every query validates

- User
- Organization
- Project
- Permissions

Unauthorized fields are never returned.

---

# Monitoring

Metrics

- Query Count
- Cache Hit Rate
- Cache Miss Rate
- Database Time
- Response Size
- Slow Queries

---

# Performance Goals

Simple Query

<20 ms

Cached Query

<5 ms

Complex Search

<150 ms

Vector Search

<200 ms

---

# Folder Structure

```
queries/

workspace/

projects/

chat/

memory/

artifacts/

agents/

mcp/

marketplace/
```

---

# Example

```ts
class GetConversationQuery{

conversationId:string

}
```

---

Handler

```ts
class GetConversationHandler{

execute(query){

// cache

// database

// transform

// return

}

}
```

---

# Best Practices

✓ Never modify data.

✓ Cache aggressively.

✓ Use read models.

✓ Support pagination.

✓ Optimize indexes.

✓ Keep handlers lightweight.

✓ Measure query latency.

---

# Future

Distributed Read Models

↓

GraphQL Gateway

↓

Federated Search

↓

Analytics Warehouse

↓

AI-powered Query Optimization

---

# Definition of Done

The Query Bus is complete when

✓ Queries never modify state.

✓ Read models are optimized.

✓ Cache is integrated.

✓ Authorization works.

✓ Pagination is cursor-based.

✓ Metrics are available.

✓ Slow queries are monitored.