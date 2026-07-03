# Database System

Version: 1.0

Status:
Architecture

Owner:
Backend Team

---

# Overview

The Database System is the foundation of AI-OS.

Unlike traditional CRUD applications, AI-OS stores multiple categories of information:

- Users
- Organizations
- Projects
- Conversations
- Messages
- Artifacts
- AI Agents
- Workflows
- MCP Servers
- Marketplace
- Memory
- Vector Embeddings
- Deployments
- Notifications
- Billing
- Audit Logs

The architecture is designed for enterprise scalability while remaining simple enough to run locally with Docker Compose.

---

# Database Philosophy

AI-OS uses a **polyglot persistence** strategy.

Different storage technologies are chosen based on the nature of the data rather than forcing everything into a single database.

```
                    AI-OS
                      │
      ┌───────────────┼────────────────┐
      │               │                │
      ▼               ▼                ▼
 PostgreSQL       Redis           Qdrant
(Relational)    (Cache/Queue)   (Vectors)
      │
      ▼
 Object Storage
(S3 / MinIO)
```

---

# Storage Responsibilities

## PostgreSQL

Stores structured relational data.

Examples:

- Users
- Projects
- Conversations
- Messages
- MCP Servers
- Marketplace
- Billing
- Settings

---

## Redis

Stores temporary and high-speed data.

Examples:

- Sessions
- Cache
- Rate Limits
- Streaming Buffers
- Background Job State

---

## RabbitMQ

Handles asynchronous communication.

Examples:

- Video generation
- Image generation
- Docker builds
- Deployment jobs
- MCP execution
- Notifications

---

## Qdrant

Stores vector embeddings.

Examples:

- Conversation embeddings
- Knowledge Base
- Uploaded Documents
- Project Memory
- Long-term Memory

---

## Object Storage

Stores binary artifacts.

Examples:

- Images
- Videos
- PDFs
- ZIP files
- Generated websites
- Docker logs
- Audio

---

# Database Goals

The database must support:

- Multi-tenancy
- Horizontal scalability
- Soft deletes
- Audit history
- Versioning
- Search
- Analytics
- Event sourcing (selected domains)
- High availability

---

# Core Domains

The database is organized by domain.

```
Authentication

Projects

Workspace

Chat

Artifacts

Memory

Agents

Marketplace

MCP

Deployments

Monitoring

Billing

Notifications
```

Each domain owns its own schema, repositories, and migrations.

---

# Database Modules

```
05_DATABASE/

README.md

DATABASE_ARCHITECTURE.md

ER_DIAGRAM.md

POSTGRES_DESIGN.md

REDIS_DESIGN.md

RABBITMQ_DESIGN.md

VECTOR_DATABASE.md

OBJECT_STORAGE.md

BACKUP_STRATEGY.md

MIGRATIONS.md

PERFORMANCE.md
```

---

# High-Level Entity Relationships

```
User
 │
 ├── Organizations
 │
 ├── Projects
 │      │
 │      ├── Conversations
 │      │      │
 │      │      ├── Messages
 │      │      ├── Artifacts
 │      │      ├── Tool Executions
 │      │      └── Memory References
 │      │
 │      ├── Agents
 │      ├── Workflows
 │      ├── Deployments
 │      └── MCP Servers
 │
 └── Notifications
```

---

# Database Design Principles

## Single Source of Truth

Each entity has one authoritative owner.

---

## Domain Ownership

Conversation tables belong to the Chat domain.

Marketplace tables belong to the Marketplace domain.

Avoid cross-domain write operations whenever possible.

---

## Immutable Audit Trail

Critical events are never overwritten.

Examples:

- Authentication
- Billing
- Deployments
- Tool executions

Instead:

- append new records
- preserve history
- enable auditing

---

## Soft Deletes

Records are marked as deleted instead of permanently removed.

Fields:

- deleted_at
- deleted_by

Benefits:

- Recovery
- Compliance
- Auditability

---

## Versioning

Important entities support version history.

Examples:

- Prompt Templates
- Workflows
- MCP Configurations
- Artifacts
- Documents

---

# Performance Strategy

The platform should remain responsive even with:

- Millions of messages
- Thousands of projects
- Large artifact collections
- Millions of embeddings

Strategies include:

- Proper indexing
- Table partitioning
- Materialized views
- Read replicas (future)
- Redis caching
- Asynchronous workers

---

# Security

Database security includes:

- Row-level authorization
- Encrypted secrets
- Password hashing
- Secret rotation
- Audit logging
- Backup encryption
- Least privilege database users

---

# Migration Strategy

Migrations are managed through Alembic.

Rules:

- Never modify old migrations.
- Every schema change is versioned.
- Rollback paths are documented.
- Production migrations are tested before release.

---

# Backup Strategy

The complete strategy is documented separately.

Requirements:

- Daily backups
- Point-in-time recovery
- Automated verification
- Off-site storage
- Disaster recovery testing

---

# Future Expansion

The database architecture supports future modules without redesign.

Examples:

- Enterprise Organizations
- Multi-region deployments
- Plugin Marketplace
- AI Billing
- Desktop Sync
- Mobile Sync
- Real-time Collaboration
- Analytics Warehouse

---

# Definition of Done

The Database System is complete when:

- Every domain has a documented schema.
- Entity relationships are defined.
- Migrations are version-controlled.
- Backup strategy exists.
- Performance strategy is documented.
- Security model is approved.
- Scalability requirements are satisfied.