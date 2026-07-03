# Platform API

Version: 3.0

Status:
Production Ready Specification

Priority:
P0 (Mission Critical)

Owner:
Platform API Team

Reviewers:
Backend Team
Frontend Team
SDK Team
Security Team

Related Documents

- SECURITY_ENGINE.md
- PLATFORM_EVENTS.md
- OBSERVABILITY_ENGINE.md
- AUTHENTICATION.md
- PERMISSION_ENGINE.md

---

# Executive Summary

The Platform API is the official communication layer of AI-OS.

Every client communicates through this layer.

Clients

- Web
- Desktop
- Mobile
- CLI
- SDKs
- MCP Servers
- AI Agents
- Third-party Applications

The Platform API provides a unified, versioned, secure, and observable interface.

---

# Design Principles

✓ API First

✓ Versioned

✓ Secure

✓ Consistent

✓ Typed

✓ Discoverable

✓ Observable

✓ Backward Compatible

---

# API Architecture

```
                Clients

   Web  CLI  Mobile Desktop SDK

              │

              ▼

         API Gateway

              │

    ┌─────────┼─────────┐

    ▼         ▼         ▼

 REST      GraphQL     WebSocket

    │         │         │

    └─────────┼─────────┘

              ▼

        Service Layer

              ▼

      Runtime / Storage
```

---

# Supported Protocols

REST

GraphQL

WebSocket

Server Sent Events

gRPC (Internal)

MCP Protocol

Webhook

---

# API Versioning

```
/api/v1

/api/v2

/api/v3
```

Rules

- Never break existing versions.
- Deprecate before removal.
- Minimum support window: 18 months.

---

# URL Structure

```
/api/v1/workspaces

/api/v1/projects

/api/v1/conversations

/api/v1/messages

/api/v1/artifacts

/api/v1/memory

/api/v1/search

/api/v1/agents

/api/v1/mcp

/api/v1/runtime

/api/v1/deployments
```

---

# HTTP Methods

GET

Retrieve

POST

Create

PUT

Replace

PATCH

Partial Update

DELETE

Remove

OPTIONS

Capabilities

HEAD

Metadata

---

# Standard Response

```json
{
  "success": true,
  "data": {},
  "meta": {},
  "links": {}
}
```

---

# Error Response

RFC 9457 Problem Details

```json
{
  "type": "https://api.ai-os.dev/errors/not-found",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "Project does not exist.",
  "instance": "/api/v1/projects/123",
  "traceId": "tr_001"
}
```

---

# Authentication

Supported

JWT

OAuth 2.1

OpenID Connect

API Keys

Personal Access Tokens

Service Accounts

---

# Authorization

Every endpoint validates

Authentication

↓

Workspace Access

↓

Project Access

↓

Permission Engine

↓

Capability Check

↓

Execution

---

# Pagination

Cursor Based

Example

```
GET /messages?cursor=abc123&limit=50
```

Response

```json
{
  "data": [],
  "nextCursor": "xyz456",
  "hasMore": true
}
```

---

# Filtering

Examples

```
?status=running

?owner=sanjay

?workspace=demo

?createdAfter=2026-07-01
```

---

# Sorting

```
?sort=createdAt

?order=desc
```

Multiple sort fields supported.

---

# Field Selection

```
GET /projects?fields=id,name,status
```

Reduces payload size.

---

# Search

```
GET /search?q=docker

GET /search?q=memory&type=artifact
```

Supports

Keyword

Semantic

Hybrid

---

# Batch Operations

Example

```http
POST /artifacts/batch-delete
```

Payload

```json
{
  "ids":[
    "a1",
    "a2",
    "a3"
  ]
}
```

---

# Idempotency

Supported for

POST

PATCH

DELETE

Header

```
Idempotency-Key
```

Prevents duplicate execution.

---

# Rate Limiting

Headers

```
X-RateLimit-Limit

X-RateLimit-Remaining

Retry-After
```

Policies

Anonymous

100/hr

Authenticated

5000/hr

Enterprise

Unlimited (Configurable)

---

# WebSocket API

Endpoint

```
/ws
```

Channels

Workspace

Conversation

Runtime

Deployment

Logs

Notifications

Terminal

Events

---

# Server Sent Events

Endpoint

```
/events
```

Streaming

AI Responses

Logs

Deployments

Notifications

Metrics

---

# GraphQL

Endpoint

```
/graphql
```

Supports

Queries

Mutations

Subscriptions

Persisted Queries

---

# MCP API

Endpoints

```
/api/v1/mcp/servers

/api/v1/mcp/tools

/api/v1/mcp/resources

/api/v1/mcp/prompts
```

---

# OpenAPI

Standard

OpenAPI 3.1

Generated

YAML

JSON

SDK

Documentation

---

# SDK Generation

Generated automatically

TypeScript

Python

Go

Java

C#

Rust

Dart

Swift

Kotlin

---

# Headers

Required

Authorization

X-Workspace-ID

X-Request-ID

X-Correlation-ID

Optional

Idempotency-Key

Accept-Language

X-Client-Version

---

# APIs

Major Domains

Authentication

Workspace

Projects

Artifacts

Memory

Agents

MCP

Marketplace

Runtime

Deployment

Billing

Settings

Notifications

Search

Monitoring

---

# Monitoring

Track

Latency

↓

Error Rate

↓

Success Rate

↓

Requests/sec

↓

Payload Size

↓

Top Endpoints

↓

Slow Queries

↓

Rate Limit Violations

---

# Security

✓ HTTPS Only

✓ JWT Validation

✓ Permission Checks

✓ Input Validation

✓ Output Encoding

✓ CORS Policy

✓ CSP

✓ Audit Logging

---

# ADR-001

Decision

REST for CRUD.

Reason

Simplicity

Caching

Tooling

---

# ADR-002

Decision

GraphQL for complex frontend queries.

Reason

Reduces over-fetching.

---

# ADR-003

Decision

WebSockets for realtime.

Reason

Bidirectional communication.

---

# Testing Strategy

Unit Tests

Integration Tests

Contract Tests

Load Tests

Chaos Tests

Security Tests

Fuzz Tests

---

# Production Checklist

✓ OpenAPI Published

✓ SDK Generated

✓ Authentication Enabled

✓ Rate Limiting Enabled

✓ Monitoring Enabled

✓ Versioning Policy Defined

✓ Documentation Published

✓ Backward Compatibility Verified

---

# Folder Structure

```
api/

gateway/

rest/

graphql/

websocket/

sse/

mcp/

middleware/

schemas/

openapi/

sdk/

tests/
```

---

# Performance Goals

Gateway Latency

<10 ms

REST Response

<100 ms

GraphQL Query

<200 ms

WebSocket Delivery

<50 ms

SSE Latency

<100 ms

---

# Future Roadmap

Phase 1

REST API

↓

Phase 2

GraphQL Gateway

↓

Phase 3

Unified API Gateway

↓

Phase 4

Edge APIs

↓

Phase 5

Global Multi-region APIs

↓

Phase 6

AI-native API Platform

---

# Definition of Done

The Platform API is complete when

✓ REST APIs are standardized.

✓ GraphQL gateway is operational.

✓ WebSockets and SSE support realtime features.

✓ OpenAPI documentation is generated.

✓ SDKs are generated automatically.

✓ Authentication and authorization are enforced.

✓ Performance and security targets are achieved.