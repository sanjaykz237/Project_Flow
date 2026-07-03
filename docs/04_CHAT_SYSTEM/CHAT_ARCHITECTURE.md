# Chat System Architecture

Version: 1.0

Status:
Draft

Owner:
Architecture Team

---

# Overview

The Chat System is the orchestration layer of AI-OS.

It is responsible for converting user intent into AI actions.

Unlike traditional chat applications, AI-OS Chat coordinates:

- Multiple LLM Providers
- MCP Servers
- AI Agents
- Workflows
- Memory
- Artifacts
- Projects
- Tool Calls
- Streaming
- Notifications

Every prompt passes through this architecture.

---

# Design Goals

The architecture must be:

- Modular
- Observable
- Scalable
- Extensible
- Fault Tolerant
- Provider Independent

---

# High-Level Architecture

```

┌────────────────────────────────────────────┐
│ User │
└────────────────────────────────────────────┘
│
▼
┌────────────────────────────────────────────┐
│ Chat UI │
└────────────────────────────────────────────┘
│
▼
┌────────────────────────────────────────────┐
│ Conversation Service │
└────────────────────────────────────────────┘
│
▼
┌────────────────────────────────────────────┐
│ Planner │
└────────────────────────────────────────────┘
│
├───────────────┬───────────────┬──────────────┐
▼ ▼ ▼
Memory Tool Router LLM
│ │ │
▼ ▼ ▼
Vector DB MCP Providers
│ │
▼ ▼
Artifacts Streaming
│
▼
Chat Renderer








## Normal Text


Perfect. From now on I'm writing these documents as if they were for a **Google/OpenAI-level engineering team**, not just project notes.

One change before we continue:

> **Chat Architecture is one of the most important documents in the entire project.** It should not be only 5–10 pages. It should eventually become **40–60 pages** with C4 diagrams, sequence diagrams, state machines, API contracts, component diagrams, streaming lifecycle, MCP integration, artifacts, memory, and scalability.

Today's document is **Part 1**. Later we'll expand it.

---

# 📄 File 10

**Filename**

```text
docs/04_CHAT_SYSTEM/CHAT_ARCHITECTURE.md
```

````md
# Chat System Architecture

Version: 1.0

Status:
Draft

Owner:
Architecture Team

---

# Overview

The Chat System is the orchestration layer of AI-OS.

It is responsible for converting user intent into AI actions.

Unlike traditional chat applications, AI-OS Chat coordinates:

- Multiple LLM Providers
- MCP Servers
- AI Agents
- Workflows
- Memory
- Artifacts
- Projects
- Tool Calls
- Streaming
- Notifications

Every prompt passes through this architecture.

---

# Design Goals

The architecture must be:

- Modular
- Observable
- Scalable
- Extensible
- Fault Tolerant
- Provider Independent

---

# High-Level Architecture

```

┌────────────────────────────────────────────┐
│ User │
└────────────────────────────────────────────┘
│
▼
┌────────────────────────────────────────────┐
│ Chat UI │
└────────────────────────────────────────────┘
│
▼
┌────────────────────────────────────────────┐
│ Conversation Service │
└────────────────────────────────────────────┘
│
▼
┌────────────────────────────────────────────┐
│ Planner │
└────────────────────────────────────────────┘
│
├───────────────┬───────────────┬──────────────┐
▼ ▼ ▼
Memory Tool Router LLM
│ │ │
▼ ▼ ▼
Vector DB MCP Providers
│ │
▼ ▼
Artifacts Streaming
│
▼
Chat Renderer

````

---

# Layered Architecture

```
Presentation Layer

↓

Application Layer

↓

Orchestration Layer

↓

Execution Layer

↓

Infrastructure Layer
```

---

# Layer 1

Presentation

Responsibilities

* Chat Interface
* Streaming
* Markdown
* Code Viewer
* Images
* Videos
* Terminal

No business logic.

---

# Layer 2

Application

Responsibilities

Conversation

Projects

History

Messages

Sessions

Authentication

---

# Layer 3

Orchestration

Responsibilities

Planner

Reasoner

Tool Selection

Memory Retrieval

Prompt Construction

Agent Execution

This is the "brain."

---

# Layer 4

Execution

Responsibilities

MCP

Tools

LLMs

Docker

Browser

GitHub

Databases

Filesystem

---

# Layer 5

Infrastructure

Responsibilities

Redis

RabbitMQ

Postgres

Qdrant

Storage

Monitoring

Logging

Docker

---

# Request Lifecycle

Every prompt follows the same lifecycle.

```
User Prompt

↓

Validation

↓

Conversation Lookup

↓

Memory Retrieval

↓

Planner

↓

Tool Decision

↓

LLM

↓

Streaming

↓

Artifacts

↓

Persistence

↓

UI Update
```

---

# Detailed Flow

```mermaid
sequenceDiagram

User->>Frontend: Prompt

Frontend->>Backend: POST /chat

Backend->>Conversation: Load Conversation

Conversation->>Memory: Retrieve Context

Memory-->>Conversation: Context

Conversation->>Planner: Build Execution Plan

Planner->>Tool Router: Tool Decision

Tool Router->>MCP: Execute

MCP-->>Tool Router: Result

Planner->>LLM: Final Prompt

LLM-->>Planner: Tokens

Planner-->>Streaming Engine: Stream Response

Streaming Engine-->>Frontend: SSE/WebSocket

Frontend-->>User: Render Response

Backend->>Database: Save Conversation

```

---

# Conversation Lifecycle

```
Created

↓

Active

↓

Streaming

↓

Completed

↓

Archived

↓

Deleted
```

Every conversation has a lifecycle.

---

# Planner Responsibilities

The planner decides

Should we

Search Memory?

↓

Call MCP?

↓

Generate Image?

↓

Generate Video?

↓

Call Docker?

↓

Use Browser?

↓

Respond Directly?

---

# Tool Router

Responsibilities

Receive

↓

Validate

↓

Permission Check

↓

Execute

↓

Retry

↓

Collect Output

↓

Normalize Result

---

# MCP Manager

Responsibilities

Installed Servers

↓

Discovery

↓

Capability Detection

↓

Authentication

↓

Execution

↓

Logging

↓

Metrics

↓

Retry

---

# Memory Layer

Conversation Memory

↓

Project Memory

↓

Semantic Memory

↓

Knowledge Base

↓

User Preferences

↓

Long-Term Memory

---

# Artifact Pipeline

```
LLM Output

↓

Artifact Detection

↓

Artifact Generator

↓

Storage

↓

Metadata

↓

Preview

↓

Chat Rendering
```

---

# Streaming Pipeline

```
LLM

↓

Token

↓

Chunk

↓

Queue

↓

Frontend

↓

Markdown Parser

↓

Syntax Highlight

↓

Render
```

---

# Component Responsibilities

## Chat UI

Rendering only.

---

## Conversation Service

Owns

Messages

History

Sessions

Projects

---

## Planner

Decision making.

---

## Tool Router

Executes tools.

---

## Memory

Context retrieval.

---

## Artifact Manager

Stores generated files.

---

## Streaming Engine

Real-time updates.

---

# Failure Handling

Possible failures

LLM timeout

↓

MCP unavailable

↓

Memory failure

↓

Storage unavailable

↓

Network disconnect

Each failure should

Retry

↓

Fallback

↓

Notify User

↓

Log Error

---

# Scalability

Frontend

Horizontal Scaling

↓

Backend

Stateless

↓

Redis

Shared Cache

↓

RabbitMQ

Queue

↓

Workers

↓

Database

---

# Security

Authentication

Authorization

Input Validation

Rate Limiting

Secret Management

Encrypted Storage

Audit Logs

---

# Observability

Every request generates

Request ID

Conversation ID

Trace ID

User ID

Project ID

Execution Time

Token Usage

Tool Usage

Errors

Latency

---

# Future Expansion

This architecture supports

AI Agents

Multi-Agent Collaboration

Workflow Engine

Voice

Desktop

Mobile

Plugin SDK

Marketplace

Self Hosting

Enterprise Edition

without redesigning the chat engine.

````

---

# ✅ Completed

Generated:

- ✅ README.md
- ✅ PROJECT_VISION.md
- ✅ PROJECT_ROADMAP.md
- ✅ TASKS (README + Phase 00–03)
- ✅ CHAT_SYSTEM README
- ✅ **CHAT_ARCHITECTURE.md (Part 1)**

---

## 📊 Progress

```text
██████████████████████████████████████████████████████████□□□□□□□□

Completed:
10 / ~100 planned documents
```

## 🚀 Important Upgrade (Starting Next)

After writing this, I can already see another improvement.

The current architecture is **service-oriented**, but your platform is evolving into an **AI Operating System**, which should use an **event-driven architecture**.

That means from the next document onward, I'll redesign the platform around:

- Event Bus
- Message Queue
- Domain Events
- Command Bus
- CQRS (where useful)
- Event Sourcing (selectively)
- Background Workers
- Real-time Streams
- Artifact Events
- MCP Events
- Agent Events

This is a more scalable architecture for long-running AI tasks (video generation, code execution, Docker jobs, MCP workflows) than synchronous request/response alone.

**Next file:** `docs/04_CHAT_SYSTEM/CHAT_FRONTEND.md` will define the complete Next.js chat frontend, including every component (chat timeline, prompt box, artifact cards, iframe viewer, terminal, MCP request/response cards, image/video viewers, drag-and-drop uploads, streaming renderer, keyboard shortcuts, mobile behavior, accessibility, and state management).
````
