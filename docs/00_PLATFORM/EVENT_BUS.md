# Event Bus Engine

Version: 1.0

Status:
Core Platform

Priority:
P0 (Critical)

Owner:
Platform Team

Related Documents

- PLATFORM_ARCHITECTURE.md
- RUNTIME_ARCHITECTURE.md
- COMMAND_BUS.md
- QUERY_BUS.md
- OBSERVABILITY_ENGINE.md

---

# Executive Summary

The Event Bus is the communication backbone of AI-OS.

Every module communicates through events instead of calling each other directly.

Instead of

Chat

↓

Memory

↓

Notification

↓

Analytics

↓

Search

We use

Chat

↓

Event Bus

↓

Memory

↓

Notification

↓

Analytics

↓

Search

This creates a loosely coupled architecture.

---

# Why Event Bus?

Without Event Bus

```
Chat

↓

Memory

↓

Notification

↓

Marketplace

↓

Timeline

↓

Logs

↓

Analytics
```

Every module depends on every other module.

If one changes, multiple services break.

---

With Event Bus

```
Chat

↓

Publish Event

↓

──────────────────────────

Event Bus

──────────────────────────

↓

Memory

↓

Notifications

↓

Timeline

↓

Analytics

↓

Marketplace

↓

Search Index
```

Modules become independent.

---

# Design Goals

✓ Loose Coupling

✓ High Scalability

✓ Retry Support

✓ Event Replay

✓ Auditability

✓ Background Processing

✓ Real-time Streaming

---

# Architecture

```text
                 Publisher
                     │
                     ▼
              Event Bus Engine
                     │
     ┌───────────────┼────────────────┐
     ▼               ▼                ▼
Subscriber A   Subscriber B   Subscriber C
```

---

# Event Structure

Every event contains

```ts
interface PlatformEvent {

id:string

type:string

version:number

timestamp:Date

requestId:string

traceId:string

userId:string

projectId:string

source:string

payload:any

metadata:any

}
```

---

# Event Categories

## Workspace

WorkspaceCreated

WorkspaceOpened

WorkspaceClosed

WorkspaceSaved

WorkspaceDeleted

---

## Chat

ConversationCreated

ConversationDeleted

MessageSent

MessageReceived

StreamingStarted

StreamingFinished

---

## Runtime

ExecutionStarted

ExecutionPaused

ExecutionResumed

ExecutionCancelled

ExecutionCompleted

ExecutionFailed

---

## Artifact

ArtifactCreated

ArtifactUpdated

ArtifactIndexed

ArtifactDeleted

ArtifactDownloaded

---

## MCP

ServerInstalled

ServerRemoved

ToolExecuted

ToolFailed

ToolTimedOut

---

## Agent

AgentStarted

AgentCompleted

AgentPaused

AgentFailed

AgentCheckpointCreated

---

## Deployment

DeploymentStarted

DeploymentCompleted

DeploymentFailed

DockerBuildStarted

DockerBuildCompleted

---

# Event Lifecycle

```
Created

↓

Validated

↓

Published

↓

Queued

↓

Delivered

↓

Processed

↓

Archived
```

---

# Event Flow

```mermaid
flowchart LR

A[Chat]

-->

B(Event Bus)

B

-->

C[Memory]

B

-->

D[Notifications]

B

-->

E[Analytics]

B

-->

F[Timeline]

B

-->

G[Marketplace]
```

---

# Publishers

Every module can publish events.

Examples

Chat

Workspace

Marketplace

Agent Runtime

Docker Runtime

Deployment Engine

Memory Engine

Artifact Engine

---

# Subscribers

Subscribers register interest.

Example

```ts
subscribe(

"ArtifactCreated",

ArtifactIndexer

)
```

---

# Dead Letter Queue

If an event fails repeatedly

↓

Move to

Dead Letter Queue

↓

Notify Administrator

↓

Retry Later

---

# Retry Policy

Default

Exponential Backoff

1 sec

↓

2 sec

↓

5 sec

↓

10 sec

↓

30 sec

↓

Dead Letter Queue

---

# Event Versioning

Every event has

Version

```
ConversationCreated

v1

ConversationCreated

v2

ConversationCreated

v3
```

Consumers choose supported versions.

---

# Ordering

Guarantees

Within same aggregate

↓

Ordered

Across different aggregates

↓

Best Effort

---

# Persistence

Store

ID

Timestamp

Payload

Metadata

Trace ID

Correlation ID

Status

Retry Count

---

# Security

Events must never expose

Passwords

Secrets

API Keys

JWT Tokens

Sensitive Files

Personally Identifiable Information

---

# Monitoring

Track

Publish Rate

Processing Time

Subscriber Latency

Failures

Retries

Queue Size

Dead Letters

---

# Performance Targets

Publish

< 5 ms

Delivery

< 20 ms

Subscriber Latency

< 100 ms

Dead Letter

< 1%

---

# Future

Kafka

NATS

Redis Streams

RabbitMQ

Cloud Pub/Sub

AWS EventBridge

Azure Service Bus

---

# Definition of Done

The Event Bus is complete when

✓ Modules communicate only through events where appropriate.

✓ Events are versioned.

✓ Retry works.

✓ Dead Letter Queue works.

✓ Metrics exist.

✓ Replay is supported.

✓ Tracing works.