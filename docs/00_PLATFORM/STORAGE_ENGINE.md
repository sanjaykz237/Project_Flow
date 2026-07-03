# Storage Engine

Version: 2.0

Status:
Core Platform Specification

Priority:
P0 (Critical)

Owner:
Platform Infrastructure Team

Reviewers:
Backend Team
DevOps Team
Security Team

Related Documents

- ARTIFACT_ENGINE.md
- CACHE_ENGINE.md
- MEMORY_ENGINE.md
- DATABASE_ARCHITECTURE.md
- PLATFORM_ARCHITECTURE.md

---

# Executive Summary

The Storage Engine is responsible for storing every piece of data generated inside AI-OS.

Unlike a traditional application that stores everything inside a database, AI-OS separates storage by responsibility.

Different types of data have different storage requirements.

Examples

- Structured Data
- Files
- Images
- Videos
- Embeddings
- Logs
- Metrics
- AI Responses
- Docker Images
- Build Cache
- Search Indexes

Each type uses the most appropriate storage backend.

---

# Storage Philosophy

Never use one storage technology for everything.

Choose storage based on data characteristics.

```
Structured Data

↓

PostgreSQL

----------------------

Large Files

↓

MinIO / S3

----------------------

Embeddings

↓

Qdrant

----------------------

Cache

↓

Redis

----------------------

Logs

↓

Loki

----------------------

Metrics

↓

Prometheus

----------------------

Search

↓

PostgreSQL FTS

↓

Future Elasticsearch
```

---

# High-Level Architecture

```text
                    AI-OS

                       │

        ┌──────────────┼──────────────────┐

        ▼              ▼                  ▼

 Metadata        Binary Objects      Runtime Data

        │              │                  │

        ▼              ▼                  ▼

 PostgreSQL      MinIO / S3           Redis

        │              │

        └──────┬───────┘

               ▼

        Storage Gateway

               ▼

        Backup / Restore

               ▼

      Multi-region Replication
```

---

# Storage Layers

```
Application

↓

Storage Gateway

↓

Storage Providers

↓

Physical Storage
```

Applications never communicate directly with storage providers.

Everything goes through Storage Gateway.

---

# Storage Providers

## PostgreSQL

Purpose

Structured Data

Stores

Users

Projects

Workspaces

Permissions

Metadata

Configuration

Audit Logs

Relationships

Indexes

---

## Redis

Purpose

Temporary Data

Stores

Cache

Sessions

Queues

Rate Limits

Locks

Realtime Presence

---

## MinIO / Amazon S3

Purpose

Binary Objects

Stores

Images

Videos

PDFs

ZIP Files

Audio

Documents

Backups

Model Files

---

## Qdrant

Purpose

Semantic Memory

Stores

Embeddings

Vectors

Knowledge Retrieval

Semantic Search

Memory Search

Agent Memory

---

## Loki

Purpose

Logs

Stores

Application Logs

Runtime Logs

Docker Logs

Worker Logs

Audit Logs

---

## Prometheus

Purpose

Metrics

Stores

CPU

Memory

Latency

Requests

Errors

Worker Metrics

GPU Metrics

---

# Storage Object Model

```ts
interface StorageObject{

id:string

provider:string

bucket:string

path:string

checksum:string

size:number

mimeType:string

encrypted:boolean

compressed:boolean

version:number

metadata:any

}
```

---

# Storage Gateway

Responsibilities

Read

Write

Delete

Move

Copy

Compress

Encrypt

Replicate

Version

Sign URLs

---

# Read Flow

```
Application

↓

Storage Gateway

↓

Provider Resolver

↓

Storage Provider

↓

Response
```

---

# Write Flow

```
Upload

↓

Validation

↓

Virus Scan (future)

↓

Compression

↓

Encryption

↓

Store

↓

Metadata

↓

Index

↓

Complete
```

---

# Storage Buckets

Example

```
artifacts/

images/

videos/

documents/

exports/

avatars/

logs/

models/

plugins/

marketplace/

backups/

temp/
```

---

# Object Versioning

Every object supports versions.

```
README.pdf

↓

v1

↓

v2

↓

v3

↓

Restore
```

Old versions remain recoverable.

---

# Compression

Supported

gzip

brotli

zstd

Compression depends on file type.

---

# Encryption

At Rest

AES-256

In Transit

TLS 1.3

Signed URLs

Time Limited

Future

Customer Managed Keys (CMK)

---

# Storage Policies

Cold Storage

↓

Archive

↓

Delete

↓

Retention

↓

Legal Hold

Policies configurable by organization.

---

# Backup Strategy

Daily Incremental

↓

Weekly Full

↓

Monthly Archive

↓

Off-site Backup

↓

Disaster Recovery Test

---

# Disaster Recovery

Recovery Objectives

RPO

<15 minutes

RTO

<30 minutes

Automatic failover planned for enterprise deployments.

---

# Replication

Single Region

↓

Multi Availability Zone

↓

Multi Region

↓

Geo Replication

↓

Cross Cloud (future)

---

# APIs

```ts
storage.upload()

storage.download()

storage.copy()

storage.move()

storage.delete()

storage.restore()

storage.signUrl()

storage.exists()

storage.list()
```

---

# Events

ObjectUploaded

ObjectDownloaded

ObjectDeleted

ObjectRestored

ObjectReplicated

StorageQuotaExceeded

BackupCompleted

---

# Folder Structure

```
storage/

gateway/

providers/

postgres/

redis/

minio/

qdrant/

loki/

prometheus/

backup/

replication/

encryption/

compression/

tests/
```

---

# Monitoring

Track

Storage Usage

↓

Read Latency

↓

Write Latency

↓

Upload Size

↓

Download Size

↓

Replication Delay

↓

Failed Uploads

↓

Bucket Size

↓

Object Count

---

# Performance Goals

Metadata Lookup

<10 ms

Object Upload

Streaming

Download

Streaming

Signed URL

<5 ms

Storage Routing

<2 ms

---

# Security

✓ Encrypt every object.

✓ Scan uploads.

✓ Validate MIME types.

✓ Prevent directory traversal.

✓ Restrict bucket permissions.

✓ Generate temporary URLs.

✓ Log every access.

---

# Best Practices

✓ Separate metadata from binary data.

✓ Never store files in PostgreSQL.

✓ Use immutable object IDs.

✓ Enable versioning.

✓ Encrypt sensitive data.

✓ Compress where beneficial.

✓ Test disaster recovery regularly.

---

# Future Roadmap

Phase 1

Local Storage

↓

Phase 2

MinIO Cluster

↓

Phase 3

Multi-region Storage

↓

Phase 4

CDN Edge Replication

↓

Phase 5

Immutable Object Store

↓

Phase 6

Global Enterprise Storage Mesh

---

# Definition of Done

The Storage Engine is complete when

✓ Storage Gateway abstracts providers.

✓ Metadata and binary storage are separated.

✓ Versioning works.

✓ Encryption is enabled.

✓ Backup and restore are automated.

✓ Replication is configurable.

✓ Performance goals are achieved.