# AI-OS System Architecture

Version: 2.0

Status:
Master Architecture

Priority:
Critical

Owner:
Chief Architect

---

# Table of Contents

1. Introduction
2. Goals
3. Architecture Principles
4. System Overview
5. Layers
6. Domain Architecture
7. Workspace
8. AI Engine
9. MCP
10. Marketplace
11. Deployment
12. Infrastructure
13. Future Evolution

---

# Introduction

AI-OS is **NOT**

- another chatbot

- another IDE

- another MCP client

- another marketplace

AI-OS is an **AI Operating System**.

Every feature exists inside one unified platform.

---

# Vision

Imagine combining

```

ChatGPT

+

Claude Desktop

+

Cursor

+

VS Code

+

Docker Desktop

+

GitHub

+

Notion

+

Figma

+

Raycast

+

MCP Marketplace

+

Open WebUI

=

AI Operating System

```

---

# Architecture Principles

## 1

Everything is a Workspace.

---

## 2

Everything is an Artifact.

---

## 3

Everything is an Event.

---

## 4

Everything is a Project.

---

## 5

Everything is Observable.

---

## 6

Everything is Extensible.

---

# High Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     AI-OS Frontend                          │
│                                                             │
│ Next.js + React + Tailwind + Motion + Zustand              │
└─────────────────────────────────────────────────────────────┘
                          │
──────────────────────── API ────────────────────────────────
                          │
┌─────────────────────────────────────────────────────────────┐
│                     API Gateway                             │
└─────────────────────────────────────────────────────────────┘
                          │
──────────────────── Application Layer ──────────────────────

 Conversation Domain

 Workspace Domain

 Project Domain

 MCP Domain

 Marketplace Domain

 Memory Domain

 Artifact Domain

 Agent Domain

 Deployment Domain

 Notification Domain

 Billing Domain

──────────────────── Infrastructure Layer ───────────────────

 PostgreSQL

 Redis

 RabbitMQ

 Qdrant

 S3

 Docker

 Kubernetes

 Monitoring

──────────────────── External Providers ─────────────────────

 OpenAI

 Anthropic

 Gemini

 Ollama

 HuggingFace

 GitHub

 Docker

 AWS

 Stripe

 Email

 OAuth

 MCP Servers
```

---

# C4 Context Diagram

```mermaid
flowchart LR

User

-->

Frontend

-->

Backend

Backend

-->

PostgreSQL

Backend

-->

Redis

Backend

-->

RabbitMQ

Backend

-->

Qdrant

Backend

-->

ObjectStorage

Backend

-->

LLMProviders

Backend

-->

MCPServers
```

---

# Layered Architecture

```
Presentation Layer

↓

Workspace Layer

↓

Application Layer

↓

Domain Layer

↓

Infrastructure Layer

↓

External Services
```

---

# Presentation Layer

Contains

- Dashboard
- Chat
- Marketplace
- Agents
- Projects
- Files
- Deployments
- Terminal
- Artifact Viewers

Responsibilities

Rendering only.

No business logic.

---

# Workspace Layer

The Workspace manages

- Panels
- Tabs
- Docking
- Navigation
- Keyboard Shortcuts
- Layout Persistence
- Theme

Everything visible belongs here.

---

# Application Layer

Responsibilities

- Request validation
- Authentication
- Authorization
- DTO Mapping
- Use Cases
- API Endpoints

---

# Domain Layer

The heart of AI-OS.

Domains

Authentication

Projects

Workspace

Chat

Memory

Artifact

Marketplace

MCP

Agents

Deployment

Billing

Notifications

Each domain owns

Models

Repositories

Events

Services

Policies

---

# Infrastructure Layer

Contains

Database

Cache

Queue

Monitoring

Storage

Logging

Email

Docker

Cloud

---

# Event Driven Architecture

Every important action emits an event.

Example

```
Prompt Sent

↓

Conversation Created

↓

Planner Started

↓

Memory Retrieved

↓

MCP Executed

↓

Artifacts Generated

↓

Conversation Saved

↓

Notification Created
```

Benefits

Loose coupling

Scalability

Observability

Background processing

---

# Workspace Architecture

Workspace

↓

Sidebar

↓

Panels

↓

Inspector

↓

Bottom Dock

↓

Notifications

↓

Command Palette

Future modules plug into this layout without redesign.

---

# AI Engine

The AI Engine contains

Planner

↓

Memory

↓

Prompt Builder

↓

Model Router

↓

Tool Router

↓

Agent Manager

↓

Artifact Manager

↓

Streaming

---

# MCP Layer

Responsibilities

Discovery

Installation

Execution

Permissions

Updates

Metrics

Health

Marketplace Integration

---

# Marketplace Layer

Supports

Servers

Agents

Prompts

Templates

Themes

Extensions

SDKs

Workflows

Future:

Paid marketplace

---

# Deployment Layer

Supports

Docker

Compose

Kubernetes

AWS

Cloudflare

GitHub Actions

Terraform

Monitoring

---

# Observability

Every request records

Trace ID

Conversation ID

Project ID

Request ID

Latency

Token Usage

MCP Calls

Errors

Artifacts

---

# Security

Authentication

Authorization

RBAC

Rate Limiting

Secrets

Encryption

Audit Logs

Security Headers

---

# Scalability

The architecture supports

Horizontal API scaling

Worker autoscaling

Read replicas

Vector database scaling

CDN

Object storage

Microservice extraction

---

# Future Evolution

Phase 1

Modular Monolith

↓

Phase 2

Service Modules

↓

Phase 3

Microservices

↓

Phase 4

Multi-region

↓

Phase 5

Enterprise SaaS

↓

Phase 6

AI Ecosystem Platform

---

# Architecture Decision

The first production release will use a **Modular Monolith** with **Domain-Driven Design (DDD)** and an **Event-Driven Architecture**.

This provides a simpler deployment model while keeping clear boundaries between domains, allowing individual modules to be extracted into microservices later if scaling or organizational needs require it.

---

# Related Documents

- PROJECT_VISION.md
- PROJECT_ROADMAP.md
- CHAT_ARCHITECTURE.md
- DATABASE_ARCHITECTURE.md
- FRONTEND_ARCHITECTURE.md
- BACKEND_ARCHITECTURE.md