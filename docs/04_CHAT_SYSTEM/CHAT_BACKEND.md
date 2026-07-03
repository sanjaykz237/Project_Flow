# Chat Backend Architecture

Version: 1.0

Status:
Architecture

Owner:
Backend Team

Priority:
Critical

---

# Overview

The Chat Backend is the orchestration engine of AI-OS.

Unlike a normal chatbot backend, it does far more than forwarding prompts to an LLM.

It is responsible for:

- Conversation lifecycle
- Streaming
- Multi-model routing
- Agent orchestration
- MCP execution
- Memory retrieval
- Artifact generation
- Workflow execution
- Security
- Observability

The backend must remain provider-independent and highly extensible.

---

# Design Principles

## Provider Agnostic

The application should not depend directly on any LLM vendor.

Instead:

```

Chat Service

↓

Provider Interface

↓

OpenAI

Anthropic

Gemini

Ollama

HuggingFace

Local Models

```

Changing providers should require zero changes to business logic.

---

## Event Driven

Instead of synchronous execution:

```

Prompt

↓

Planner

↓

Event Bus

↓

Workers

↓

Streaming

↓

Artifacts

↓

Client

```

Long-running jobs (video generation, browser automation, Docker builds, MCP workflows) become asynchronous.

---

## Domain Driven Design

The backend is divided into domains.

```

Conversation

Project

Workspace

Artifact

Memory

Agent

Marketplace

Authentication

Deployment

MCP

```

Each domain owns:

- Models
- Services
- Repositories
- Events
- APIs

---

# Backend Folder Structure

```text
backend/

app/
│
├── api/
├── core/
├── domains/
│   ├── conversation/
│   ├── project/
│   ├── workspace/
│   ├── artifact/
│   ├── memory/
│   ├── agent/
│   ├── marketplace/
│   ├── mcp/
│   ├── deployment/
│   └── auth/
│
├── infrastructure/
│   ├── database/
│   ├── cache/
│   ├── queue/
│   ├── storage/
│   ├── llm/
│   └── monitoring/
│
├── workers/
├── events/
├── shared/
└── tests/
```

---

# Core Services

## Conversation Service

Responsibilities:

- Create conversations
- Append messages
- Context window management
- Summarization
- Conversation metadata

---

## Planner Service

Responsibilities:

- Analyze user intent
- Decide execution path
- Invoke memory
- Select tools
- Trigger MCP
- Generate execution plan

---

## Tool Router

Responsibilities:

- Validate tool permissions
- Route to MCP or internal tools
- Normalize outputs
- Retry failures

---

## MCP Manager

Responsibilities:

- Discover installed servers
- Health checks
- Execute tools
- Manage transports
- Handle authentication
- Collect metrics

---

## Memory Service

Layers:

- Conversation Memory
- Project Memory
- User Memory
- Semantic Memory
- Long-term Memory

Uses Qdrant for vector retrieval.

---

## Artifact Service

Stores:

- Images
- Videos
- Audio
- HTML
- Markdown
- ZIP
- PDFs
- Docker Logs
- Generated Websites

Every artifact has:

- ID
- Type
- Owner
- Project
- Metadata
- Version
- Preview URL
- Storage URL

---

## Streaming Service

Responsibilities:

- Stream LLM tokens
- Stream MCP events
- Stream worker progress
- Stream artifact updates

Preferred transport:

- Server-Sent Events (default)
- WebSockets (interactive sessions)

---

# Request Flow

```mermaid
sequenceDiagram

participant U as User
participant FE as Frontend
participant API as FastAPI
participant Planner
participant Memory
participant Router
participant MCP
participant LLM
participant Artifact
participant DB

U->>FE: Send Prompt
FE->>API: POST /chat
API->>Planner: Analyze Intent
Planner->>Memory: Retrieve Context
Memory-->>Planner: Relevant Chunks
Planner->>Router: Determine Tools
Router->>MCP: Execute (if needed)
MCP-->>Router: Tool Output
Planner->>LLM: Final Prompt
LLM-->>API: Streaming Tokens
API-->>FE: SSE Stream
API->>Artifact: Save Outputs
API->>DB: Persist Conversation
```

---

# Database Models

Conversation

- id
- project_id
- user_id
- title
- summary
- created_at
- updated_at

---

Message

- id
- conversation_id
- role
- content
- model
- token_count
- latency
- created_at

---

Artifact

- id
- conversation_id
- type
- storage_path
- metadata
- version

---

ToolExecution

- id
- tool_name
- provider
- request
- response
- status
- duration_ms

---

# API Endpoints

Authentication

```
POST   /api/auth/login
POST   /api/auth/register
POST   /api/auth/refresh
GET    /api/auth/me
```

Conversation

```
GET    /api/chat
POST   /api/chat
GET    /api/chat/{id}
DELETE /api/chat/{id}
```

Streaming

```
GET /api/chat/{id}/stream
```

Artifacts

```
GET /api/artifacts
GET /api/artifacts/{id}
DELETE /api/artifacts/{id}
```

MCP

```
GET  /api/mcp/servers
POST /api/mcp/install
POST /api/mcp/run
```

---

# Background Workers

Workers handle:

- Video generation
- Image generation
- Large file indexing
- RAG ingestion
- Docker builds
- Deployment
- MCP tasks
- Scheduled agents

Queue:

RabbitMQ

Worker Framework:

Celery (initial)

---

# Error Handling

Categories:

- Validation Error
- Authentication Error
- Authorization Error
- Provider Error
- MCP Error
- Storage Error
- Timeout
- Rate Limit

Every error includes:

- Error Code
- Request ID
- Trace ID
- Suggested Action

---

# Observability

Every request records:

- Request ID
- Trace ID
- User ID
- Project ID
- Conversation ID
- Model
- Token Usage
- Latency
- Tool Calls
- Errors

Integrations:

- Prometheus
- Grafana
- OpenTelemetry
- Loki

---

# Security

- JWT Authentication
- RBAC
- Secrets Management
- Rate Limiting
- Input Validation
- Output Sanitization
- Audit Logging

---

# Definition of Done

The Chat Backend is complete when:

- Conversations persist reliably
- Streaming is stable
- Multiple LLM providers are supported
- MCP execution is integrated
- Memory retrieval works
- Artifacts are stored automatically
- Background workers execute asynchronously
- Metrics and traces are available
- APIs are fully documented