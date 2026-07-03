# AI-OS Runtime Architecture

Version: 1.0

Status:
Core Architecture

Priority:
Critical (Highest)

Owner:
Platform Architecture Team

Related Documents:

- SYSTEM_ARCHITECTURE.md
- BACKEND_ARCHITECTURE.md
- CHAT_ARCHITECTURE.md
- AGENT_SYSTEM.md
- MCP_ARCHITECTURE.md

---

# Executive Summary

The Runtime Engine is the kernel of AI-OS.

Every action executed inside AI-OS passes through the Runtime.

Examples:

User Prompt

↓

Agent

↓

Workflow

↓

Deployment

↓

Docker Build

↓

Video Generation

↓

Image Generation

↓

Browser Automation

↓

MCP Tool

↓

Terminal Command

↓

Database Query

↓

GitHub Push

Everything is executed by the Runtime.

---

# Vision

Think of AI-OS Runtime as

Operating System Kernel

+

Docker Engine

+

Workflow Engine

+

LangGraph

+

MCP Runtime

+

Task Scheduler

+

Message Queue

+

Artifact Engine

+

Streaming Engine

+

Observability Engine

=

AI Runtime

---

# Runtime Responsibilities

The Runtime must

✓ Accept Work

✓ Plan Work

✓ Execute Work

✓ Retry Work

✓ Pause Work

✓ Resume Work

✓ Cancel Work

✓ Observe Work

✓ Log Work

✓ Stream Progress

✓ Store Outputs

---

# High-Level Architecture

```text
                        User
                         │
                         ▼
                 Conversation Service
                         │
                         ▼
                  Runtime Dispatcher
                         │
 ┌──────────────┬──────────────┬──────────────┐
 ▼              ▼              ▼
Planner     Workflow Engine   Scheduler
 │              │              │
 └──────────────┴──────┬───────┘
                        ▼
                 Execution Graph
                        │
         ┌──────────────┼──────────────┐
         ▼              ▼              ▼
   Agent Runtime   MCP Runtime   Tool Runtime
         │              │              │
         └──────────────┼──────────────┘
                        ▼
                Artifact Runtime
                        │
                        ▼
                 Streaming Engine
                        │
                        ▼
                      Frontend
```

---

# Runtime Layers

```
Request Layer

↓

Planning Layer

↓

Scheduling Layer

↓

Execution Layer

↓

Artifact Layer

↓

Streaming Layer

↓

Persistence Layer
```

---

# Core Components

## Runtime Dispatcher

Responsibilities:

- Receive execution requests
- Assign Request ID
- Create Runtime Context
- Start tracing
- Forward to Planner

---

## Planner

Responsibilities:

- Analyze intent
- Determine required capabilities
- Decide execution order
- Build execution graph

Output:

Execution DAG

---

## Execution Graph

Every request becomes a Directed Acyclic Graph (DAG).

Example:

```text
User Prompt
      │
      ▼
Retrieve Memory
      │
      ▼
Generate Code
      ├──────────────┐
      ▼              ▼
Run Tests       Build Docker
      │              │
      └──────┬───────┘
             ▼
      Push GitHub
             ▼
      Deploy AWS
             ▼
      Generate Report
```

Benefits:

- Parallel execution
- Retry individual nodes
- Checkpointing
- Visualization

---

## Scheduler

Responsibilities:

- Queue tasks
- Prioritize jobs
- Allocate workers
- Retry failures
- Delay execution
- Cron support

Supports:

- Immediate jobs
- Scheduled jobs
- Recurring jobs

---

## Execution Context

Every request has a context.

Fields:

- Request ID
- Trace ID
- User ID
- Project ID
- Conversation ID
- Runtime Variables
- Environment
- Secrets (references only)
- Permissions
- Cancellation Token

The context flows through every runtime component.

---

## Agent Runtime

Responsibilities:

- Execute agent plans
- Coordinate sub-agents
- Manage checkpoints
- Handle retries
- Emit events

---

## MCP Runtime

Responsibilities:

- Discover servers
- Validate tools
- Execute requests
- Normalize outputs
- Capture metrics

The Runtime never calls MCP servers directly from the UI.

All calls pass through this layer.

---

## Tool Runtime

Supports internal capabilities such as:

- Docker
- Git
- Filesystem
- Browser
- Database
- Python execution
- Shell commands

All tools expose a common execution interface.

---

## Artifact Runtime

Responsibilities:

- Detect outputs
- Generate previews
- Store metadata
- Upload binaries
- Emit artifact events

Artifact types include:

- Code
- Image
- Video
- PDF
- Website
- Audio
- ZIP
- Logs

---

## Streaming Engine

Streams:

- LLM tokens
- Workflow progress
- Tool logs
- MCP status
- Artifact generation
- Deployment status

Preferred transports:

1. Server-Sent Events (default)
2. WebSockets (interactive sessions)

---

# Runtime State Machine

```mermaid
stateDiagram-v2

[*] --> Created
Created --> Planned
Planned --> Scheduled
Scheduled --> Running
Running --> Waiting
Waiting --> Running
Running --> Completed
Running --> Failed
Failed --> Retrying
Retrying --> Running
Running --> Cancelled
Completed --> Archived
Cancelled --> Archived
```

---

# Runtime Events

Examples:

- RequestCreated
- PlanGenerated
- MemoryRetrieved
- ToolStarted
- ToolCompleted
- MCPRequestSent
- MCPResponseReceived
- ArtifactCreated
- WorkflowCompleted
- RuntimeFailed

Every event includes:

- Timestamp
- Trace ID
- Request ID
- Correlation ID
- Payload

---

# Retry Policy

Default strategy:

- Exponential backoff
- Max retries configurable
- Idempotent operations only

Failures classified as:

- Retryable
- Non-retryable
- User action required

---

# Cancellation

Users can cancel:

- Chat generation
- Agent execution
- Workflow
- Docker build
- Deployment
- MCP request

Cancellation propagates through the execution graph using the runtime context.

---

# Checkpointing

Long-running workflows periodically save state.

Benefits:

- Resume after failure
- Pause and continue
- Fault tolerance

Checkpoint contents:

- Current node
- Completed nodes
- Variables
- Partial artifacts

---

# Security

The Runtime enforces:

- Capability-based permissions
- Secret isolation
- Tenant isolation
- Execution quotas
- Resource limits
- Audit logging

---

# Observability

Every runtime execution records:

- Request ID
- Trace ID
- Runtime duration
- Queue wait time
- Execution time
- Tool latency
- MCP latency
- Token usage
- Artifact count
- Failure reason

Integrations:

- OpenTelemetry
- Prometheus
- Grafana
- Loki

---

# Performance Goals

- Runtime startup < 50 ms
- Scheduler latency < 20 ms
- Event propagation < 10 ms
- Streaming update interval ≤ 100 ms
- Horizontal worker scaling supported

---

# Future Evolution

Phase 1:
Single Runtime

↓

Phase 2:
Distributed Workers

↓

Phase 3:
Multi-node Runtime

↓

Phase 4:
Multi-region Runtime

↓

Phase 5:
Enterprise AI Grid

The Runtime architecture is intentionally designed to evolve without changing public APIs.