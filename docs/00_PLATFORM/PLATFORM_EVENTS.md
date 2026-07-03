# Platform Events

Version: 3.0

Status:
Production Ready Specification

Priority:
P0 (Mission Critical)

Owner:
Platform Team

Reviewers:
Backend Team
Frontend Team
Runtime Team
SRE Team

Related Documents

- EVENT_BUS.md
- OBSERVABILITY_ENGINE.md
- LOGGING_ENGINE.md
- PLATFORM_ARCHITECTURE.md
- RUNTIME_ARCHITECTURE.md

---

# Executive Summary

Every action inside AI-OS generates an Event.

The Platform Events system is responsible for allowing every service to communicate without directly depending on another service.

Instead of

```
Service A

↓

Call Service B

↓

Call Service C

↓

Call Service D
```

AI-OS uses

```
Service A

↓

Publish Event

↓

Event Bus

↓

Interested Services Receive Event
```

This creates a loosely coupled architecture.

---

# Design Principles

✓ Event Driven

✓ Loosely Coupled

✓ Observable

✓ Replayable

✓ Fault Tolerant

✓ Distributed

✓ Versioned

✓ Auditable

---

# High-Level Architecture

```
Application

↓

Event Publisher

↓

Platform Event Bus

↓

Message Broker

↓

Subscribers

↓

Business Logic

↓

Observability
```

---

# Event Lifecycle

```
Action

↓

Create Event

↓

Validate

↓

Serialize

↓

Publish

↓

Broker

↓

Subscribers

↓

Acknowledge

↓

Archive
```

---

# Event Structure

```ts
interface PlatformEvent{

id:string

name:string

version:string

timestamp:Date

source:string

workspaceId:string

projectId:string

traceId:string

correlationId:string

actor:string

payload:any

metadata:any

}
```

---

# Event Categories

Authentication

Authorization

Workspace

Project

Conversation

Message

Artifact

Agent

Memory

Search

Deployment

Docker

Terminal

Marketplace

Plugin

MCP

Billing

Monitoring

Security

Notifications

---

# Naming Convention

```
resource.action
```

Examples

```
workspace.created

workspace.deleted

project.updated

artifact.generated

artifact.deleted

memory.created

memory.updated

chat.message.sent

chat.message.deleted

docker.image.built

docker.container.started

deployment.completed

deployment.failed

mcp.server.connected

mcp.server.disconnected

plugin.installed

plugin.updated
```

---

# Event Versioning

```
workspace.created.v1

↓

workspace.created.v2
```

Consumers decide supported versions.

Never break old consumers.

---

# Delivery Guarantees

Supported

At Most Once

At Least Once

Exactly Once (Future)

Default

At Least Once

---

# Event Broker

Supported Providers

Redis Streams

RabbitMQ

Apache Kafka

NATS

Google Pub/Sub

AWS SNS/SQS

Azure Service Bus

---

# Event Routing

```
Publisher

↓

Topic

↓

Broker

↓

Subscribers
```

Example

```
artifact.generated

↓

Thumbnail Worker

↓

Indexer

↓

Notification Service

↓

Audit Service
```

---

# Event Topics

```
workspace.*

project.*

artifact.*

agent.*

memory.*

chat.*

docker.*

deployment.*

plugin.*

mcp.*

billing.*

system.*
```

Wildcard subscriptions supported.

---

# Event Ordering

Ordering guaranteed

Per Aggregate

Examples

```
workspace-1

↓

Event 1

↓

Event 2

↓

Event 3
```

Global ordering is not guaranteed.

---

# Event Replay

Events remain stored.

Replay

```
Event Store

↓

Replay

↓

Subscriber

↓

Recover State
```

Useful for

Recovery

Analytics

Debugging

Migration

---

# Dead Letter Queue

Failed Events

↓

Retry

↓

Retry

↓

Retry

↓

Dead Letter Queue

↓

Manual Investigation

---

# Event Metadata

Every event contains

Event ID

Version

Source

Timestamp

User

Workspace

Project

Correlation ID

Trace ID

Retry Count

Priority

---

# Event Priority

Critical

High

Normal

Low

Background

Critical events bypass batching.

---

# Event Security

Every event

Validated

Signed (future)

Encrypted (optional)

Authorized

Audited

Sensitive payloads masked.

---

# Event Retention

Critical

2 Years

Audit

7 Years

Operational

90 Days

Analytics

180 Days

Configurable.

---

# Event APIs

```ts
event.publish()

event.subscribe()

event.unsubscribe()

event.replay()

event.validate()

event.retry()

event.archive()
```

---

# Events Produced

Examples

Workspace

```
workspace.created

workspace.deleted

workspace.updated
```

Artifacts

```
artifact.created

artifact.updated

artifact.shared

artifact.deleted
```

Runtime

```
runtime.started

runtime.completed

runtime.failed
```

AI

```
model.request.started

model.request.completed

model.request.failed
```

---

# Monitoring

Track

Published Events

↓

Failed Events

↓

Retries

↓

Latency

↓

Subscriber Health

↓

Broker Health

↓

Dead Letters

↓

Replay Count

---

# ADR-001

Decision

Use event-driven architecture instead of synchronous communication.

Reason

Loose coupling

Scalability

Resilience

---

# ADR-002

Decision

Use versioned events.

Reason

Backward compatibility.

---

# Failure Scenarios

Broker Down

↓

Retry

↓

Persist

↓

Replay Later

---

Subscriber Offline

↓

Queue Events

↓

Replay

↓

Recover

---

Poison Message

↓

Dead Letter Queue

↓

Alert

↓

Manual Review

---

# Folder Structure

```
events/

bus/

broker/

publishers/

subscribers/

contracts/

schemas/

routing/

replay/

dead-letter/

tests/
```

---

# Production Checklist

✓ Versioned Events

✓ Event Validation

✓ Retry Policy

✓ Dead Letter Queue

✓ Monitoring

✓ Replay

✓ Audit

✓ Security

✓ Documentation

---

# Performance Goals

Publish

<5 ms

Subscribe

<2 ms

Broker Latency

<10 ms

Replay

Streaming

Validation

<1 ms

---

# Future Roadmap

Phase 1

Redis Streams

↓

Phase 2

Kafka

↓

Phase 3

Event Sourcing

↓

Phase 4

CQRS

↓

Phase 5

Cross-region Event Mesh

↓

Phase 6

Global Event Platform

---

# Definition of Done

The Platform Events system is complete when

✓ All services communicate through events.

✓ Events are versioned.

✓ Delivery guarantees are implemented.

✓ Replay works.

✓ Dead Letter Queue works.

✓ Monitoring is available.

✓ Performance targets are achieved.