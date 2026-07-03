# Platform SDK

Version: 3.0

Status:
Production Ready Specification

Priority:
P0 (Mission Critical)

Owner:
Developer Experience Team

Reviewers:
Platform Team
SDK Team
Runtime Team
AI Team

Related Documents

- PLATFORM_API.md
- MCP_RUNTIME.md
- PLUGIN_ENGINE.md
- AUTHENTICATION.md
- OBSERVABILITY_ENGINE.md

---

# Executive Summary

The AI-OS SDK provides a unified developer experience for interacting with every feature of the platform.

Instead of manually calling REST APIs, handling authentication, retries, streaming, pagination, and errors, developers use high-level SDKs.

The SDK is designed for:

- Internal Platform Developers
- Plugin Developers
- MCP Developers
- AI Agent Developers
- Third-party Integrators
- Enterprise Customers

The SDK should feel similar to:

- OpenAI SDK
- Anthropic SDK
- Vercel AI SDK
- Stripe SDK
- GitHub SDK

---

# Goals

✓ Type Safe

✓ Cross Platform

✓ Auto Generated

✓ Streaming Support

✓ Async First

✓ Modular

✓ Observable

✓ Easy to Extend

---

# Supported Languages

TypeScript

Python

Go

Java

C#

Rust

Swift

Kotlin

PHP

Ruby (Future)

---

# High-Level Architecture

```text
Developer

      │

      ▼

Language SDK

      │

Authentication

      │

Middleware

      │

HTTP/WebSocket Client

      │

Platform API

      │

AI-OS
```

---

# SDK Modules

```
sdk/

auth/

workspace/

projects/

artifacts/

agents/

runtime/

memory/

search/

marketplace/

mcp/

plugins/

terminal/

deployment/

notifications/

settings/
```

Each module is independently importable.

---

# Installation

TypeScript

```bash
npm install @ai-os/sdk
```

Python

```bash
pip install aios-sdk
```

Go

```bash
go get github.com/ai-os/sdk-go
```

Rust

```bash
cargo add aios-sdk
```

---

# Authentication

Example (TypeScript)

```ts
import { AIOSClient } from "@ai-os/sdk"

const client = new AIOSClient({
    apiKey: process.env.AIOS_API_KEY
})
```

OAuth

```ts
client.loginWithOAuth()
```

JWT

```ts
client.loginWithJWT(token)
```

Personal Access Token

```ts
client.login(token)
```

---

# Workspace API

```ts
const workspaces = await client.workspaces.list()

const workspace = await client.workspaces.get(id)

await client.workspaces.create({
    name:"My Workspace"
})
```

---

# Project API

```ts
const project = await client.projects.create({

name:"AI Platform"

})
```

---

# Conversation API

```ts
const chat = await client.chat.create()

await chat.send("Hello")
```

Streaming

```ts
for await(const token of chat.stream()){

console.log(token)

}
```

---

# Artifact API

```ts
await client.artifacts.upload(file)

await client.artifacts.download(id)

await client.artifacts.delete(id)
```

---

# Search API

```ts
await client.search.query({

query:"docker compose"

})
```

Supports

Keyword

Semantic

Hybrid

---

# Memory API

```ts
await client.memory.search({

query:"deployment"

})
```

---

# Runtime API

```ts
await client.runtime.execute({

workflow:"deploy"

})
```

---

# Agent API

```ts
const agent = await client.agents.create({

model:"gpt-5"

})

await agent.run()
```

---

# MCP SDK

```ts
await client.mcp.listServers()

await client.mcp.executeTool({

server:"filesystem",

tool:"read_file"

})
```

---

# Plugin SDK

```ts
client.plugins.install()

client.plugins.list()

client.plugins.update()
```

---

# WebSocket Support

```ts
client.realtime.connect()
```

Events

Workspace

Notifications

Deployments

Logs

Chat

Memory

Terminal

---

# Middleware

Supported

Authentication

Logging

Retry

Rate Limiting

Caching

Telemetry

Compression

Custom Middleware

---

# Retry Policy

Default

3 Retries

Exponential Backoff

Automatic Token Refresh

Idempotency Support

---

# Error Handling

```ts
try{

await client.projects.create()

}

catch(error){

console.log(error.code)

}
```

Error Types

AuthenticationError

PermissionError

ValidationError

TimeoutError

RateLimitError

ServerError

---

# Pagination

```ts
for await(const project of client.projects.list()){

}
```

Cursor handled automatically.

---

# File Upload

```ts
await client.files.upload(file)
```

Supports

Streaming

Progress

Resume

Cancellation

---

# CLI Integration

The SDK powers

```
aios login

aios deploy

aios workspace

aios project

aios agent

aios artifact
```

---

# Observability

Every request records

Request ID

Trace ID

Latency

Retries

Errors

Metrics

Logs

---

# Testing Utilities

Mock Client

Fake Runtime

In-memory Storage

Mock WebSocket

Snapshot Testing

Contract Testing

---

# Folder Structure

```
sdk/

core/

http/

auth/

modules/

middleware/

streaming/

errors/

types/

cli/

examples/

tests/
```

---

# Performance Goals

SDK Initialization

<10 ms

API Call Overhead

<2 ms

Streaming Latency

<50 ms

Authentication

<30 ms

Retry Decision

<1 ms

---

# Security

✓ Token encryption

✓ Secure storage

✓ Automatic refresh

✓ Certificate validation

✓ TLS enforcement

✓ Request signing (future)

---

# ADR-001

Decision

Generate SDKs from OpenAPI.

Reason

Consistency across languages.

---

# ADR-002

Decision

Async-first APIs.

Reason

Streaming and realtime support.

---

# Production Checklist

✓ OpenAPI Generated

✓ Typed Models

✓ Authentication Helpers

✓ Streaming Support

✓ Retry Middleware

✓ Logging Middleware

✓ Testing Utilities

✓ Examples Published

---

# Future Roadmap

Phase 1

TypeScript SDK

↓

Phase 2

Python SDK

↓

Phase 3

Go SDK

↓

Phase 4

Mobile SDKs

↓

Phase 5

Plugin SDK

↓

Phase 6

AI Agent SDK

↓

Phase 7

Enterprise SDK Suite

---

# Definition of Done

The Platform SDK is complete when

✓ SDKs exist for supported languages.

✓ Authentication is simple.

✓ Streaming works.

✓ Automatic retries work.

✓ Error handling is standardized.

✓ CLI uses the same SDK.

✓ SDKs are generated automatically from OpenAPI.