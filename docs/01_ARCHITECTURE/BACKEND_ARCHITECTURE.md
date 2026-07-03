# Backend Architecture

Version: 3.0

Status:
Master Backend Architecture

Priority:
Critical

Owner:
Backend Architecture Team

Related Documents

- SYSTEM_ARCHITECTURE.md
- CHAT_ARCHITECTURE.md
- DATABASE_ARCHITECTURE.md
- MCP_ARCHITECTURE.md
- AGENT_SYSTEM.md

---

# Executive Summary

The AI-OS Backend is **not** a traditional REST backend.

It is an **AI Runtime Platform** responsible for:

- Executing conversations
- Running AI agents
- Managing MCP servers
- Executing workflows
- Coordinating tools
- Managing artifacts
- Streaming events
- Maintaining memory
- Scheduling long-running tasks

The backend must support synchronous and asynchronous execution while remaining modular, observable, and provider-independent.

---

# Core Principles

## 1. Domain-Driven Design (DDD)

The backend is organized by business domains rather than technical layers.

Each domain owns:

- Models
- APIs
- Services
- Repositories
- Events
- Policies

---

## 2. Modular Monolith First

Initial deployment:

```
Single FastAPI Application

↓

Independent Domains

↓

Shared Infrastructure
```

Future evolution:

```
Modular Monolith

↓

Service Extraction

↓

Microservices
```

---

## 3. Event-Driven Architecture

Every important action emits an event.

Example:

```
PromptReceived

↓

PlannerStarted

↓

MemoryRetrieved

↓

ToolExecuted

↓

ArtifactCreated

↓

ConversationCompleted
```

Events enable:

- Background processing
- Observability
- Retry mechanisms
- Notifications
- Analytics

---

# Runtime Layers

```
┌─────────────────────────────┐
│ API Gateway                 │
└─────────────────────────────┘
              │
┌─────────────────────────────┐
│ Application Layer           │
└─────────────────────────────┘
              │
┌─────────────────────────────┐
│ Runtime Layer               │
│ - Planner                   │
│ - Agent Runtime             │
│ - Tool Router               │
│ - MCP Runtime               │
│ - Workflow Engine           │
└─────────────────────────────┘
              │
┌─────────────────────────────┐
│ Domain Layer                │
└─────────────────────────────┘
              │
┌─────────────────────────────┐
│ Infrastructure Layer        │
└─────────────────────────────┘
```

---

# Domain Map

```
Authentication
│
Projects
│
Workspace
│
Chat
│
Artifacts
│
Memory
│
Agents
│
MCP
│
Marketplace
│
Deployments
│
Notifications
│
Billing
│
Analytics
```

Each domain is isolated behind clear interfaces.

---

# Runtime Components

## Conversation Runtime

Responsibilities:

- Conversation lifecycle
- Context window management
- Summarization
- Persistence

---

## Planner Runtime

Responsibilities:

- Intent analysis
- Task decomposition
- Execution planning
- Tool selection

Output:

Execution Graph

---

## Agent Runtime

Responsibilities:

- Execute plans
- Coordinate workers
- Handle retries
- Manage checkpoints

Supports:

- Single-agent
- Multi-agent (future)

---

## MCP Runtime

Responsibilities:

- Discover servers
- Validate capabilities
- Execute tools
- Normalize responses
- Retry transient failures

---

## Workflow Runtime

Responsibilities:

- Execute DAGs
- Parallel tasks
- Conditional branches
- Scheduling
- Resumable execution

---

## Artifact Runtime

Responsibilities:

- Detect generated outputs
- Store metadata
- Upload binaries
- Create previews
- Version artifacts

---

## Memory Runtime

Responsibilities:

- Conversation memory
- Project memory
- Semantic retrieval
- Long-term memory
- User preferences

---

# Request Lifecycle

```mermaid
sequenceDiagram

participant User
participant API
participant Planner
participant Memory
participant Agent
participant MCP
participant Artifact
participant DB

User->>API: Prompt
API->>Planner: Analyze Intent
Planner->>Memory: Retrieve Context
Memory-->>Planner: Relevant Data
Planner->>Agent: Execution Graph
Agent->>MCP: Execute Tool(s)
MCP-->>Agent: Results
Agent->>Artifact: Persist Outputs
Artifact-->>DB: Store Metadata
Agent-->>API: Final Response
API-->>User: Stream Response
```

---

# Folder Structure

```text
backend/

app/
│
├── api/
├── domains/
│   ├── auth/
│   ├── chat/
│   ├── workspace/
│   ├── projects/
│   ├── artifacts/
│   ├── memory/
│   ├── agents/
│   ├── mcp/
│   ├── marketplace/
│   ├── deployment/
│   └── notifications/
│
├── runtime/
│   ├── planner/
│   ├── workflows/
│   ├── streaming/
│   ├── scheduler/
│   ├── execution/
│   └── events/
│
├── infrastructure/
├── workers/
├── shared/
└── tests/
```

---

# API Strategy

External clients communicate only with the API layer.

The API layer delegates to application services, which invoke runtime components and domain logic.

Avoid exposing infrastructure details directly.

---

# Background Processing

Use RabbitMQ + Celery (initially).

Typical jobs:

- Image generation
- Video rendering
- Document indexing
- Deployment
- Docker builds
- MCP executions
- Scheduled workflows

Long-running tasks should return a job ID immediately and stream progress updates through SSE/WebSockets.

---

# Dependency Injection

Use FastAPI's dependency injection for:

- Database sessions
- Current user
- Configuration
- Provider selection
- Repositories

Avoid global singletons except for immutable configuration.

---

# Error Handling

Standard error envelope:

```json
{
  "error": {
    "code": "MCP_TIMEOUT",
    "message": "The MCP server did not respond within the configured timeout.",
    "request_id": "req_12345",
    "trace_id": "trace_67890",
    "retryable": true
  }
}
```

All errors should be:

- Logged
- Correlated with trace IDs
- Classified
- Actionable

---

# Observability

Every request emits:

- Request ID
- Trace ID
- Conversation ID
- Project ID
- User ID
- Model
- Token usage
- Tool calls
- Runtime duration

Integrations:

- OpenTelemetry
- Prometheus
- Grafana
- Loki

---

# Security

Requirements:

- JWT authentication
- Role-Based Access Control (RBAC)
- Input validation
- Output sanitization
- Secrets management
- Audit logging
- Rate limiting
- Least privilege for infrastructure services

---

# Scalability

The backend must support:

- Horizontal API scaling
- Worker autoscaling
- Queue-based processing
- Read replicas (future)
- Multi-region deployments (future)

Modules should be extractable into independent services without breaking API contracts.

---

# Definition of Done

The Backend Architecture is complete when:

- Domain boundaries are documented.
- Runtime components are defined.
- Event-driven execution model is specified.
- Infrastructure dependencies are isolated.
- Observability and security requirements are documented.
- The architecture supports future evolution from a modular monolith to distributed services with minimal refactoring.