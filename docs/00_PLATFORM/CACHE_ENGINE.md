# Cache Engine

Version: 2.0

Status:
Core Platform Specification

Priority:
P0 (Critical)

Owner:
Platform Infrastructure Team

Reviewers:
Backend Team
Runtime Team
AI Team
Performance Team

Related Documents

- QUERY_BUS.md
- MEMORY_ENGINE.md
- SEARCH_ENGINE.md
- ARTIFACT_ENGINE.md
- PLATFORM_ARCHITECTURE.md

---

# Executive Summary

The Cache Engine is responsible for making AI-OS extremely fast.

Without caching:

- AI calls become expensive
- Database queries increase
- Search becomes slower
- MCP responses become repetitive
- Large projects feel sluggish

The Cache Engine provides multiple cache layers, intelligent invalidation, distributed synchronization, and AI-aware caching.

---

# Vision

Think of the Cache Engine as a combination of:

- Redis
- Cloudflare Cache
- Browser Cache
- React Query
- VS Code File Cache
- AI Prompt Cache

All working together.

---

# Design Goals

✓ Low Latency

✓ Cost Reduction

✓ Distributed

✓ Observable

✓ Consistent

✓ AI Optimized

✓ Multi Layer

✓ Self Healing

---

# Cache Hierarchy

```
                    User

                      │

                      ▼

               Browser Cache

                      │

                      ▼

             React Query Cache

                      │

                      ▼

            Workspace Memory Cache

                      │

                      ▼

                 Redis Cluster

                      │

                      ▼

             PostgreSQL / Storage
```

---

# Cache Layers

## L1 Cache

Location

Browser Memory

Technology

React

Zustand

JavaScript Map

TTL

Seconds

Purpose

Instant UI response.

---

## L2 Cache

Location

Workspace Runtime

Technology

Node.js Memory

LRU Cache

Purpose

Fast backend access.

---

## L3 Cache

Technology

Redis Cluster

Purpose

Shared distributed cache.

---

## L4 Cache

CDN

Cloudflare

AWS CloudFront

Static Assets

Images

Videos

Artifacts

---

# Cache Categories

User Cache

Workspace Cache

Project Cache

Conversation Cache

Memory Cache

Embedding Cache

Artifact Cache

Search Cache

AI Response Cache

Prompt Cache

Docker Cache

Marketplace Cache

Plugin Cache

Configuration Cache

---

# Cache Object

```ts
interface CacheItem<T>{

key:string

value:T

ttl:number

createdAt:Date

expiresAt:Date

tags:string[]

version:number

}
```

---

# Cache Key Format

```
workspace:123

project:45

conversation:abc

artifact:xyz

search:docker

memory:user123

embedding:987

model:gpt5
```

Keys must be deterministic.

---

# Read Flow

```
Request

↓

L1

↓

Hit?

↓

Return

↓

Miss

↓

L2

↓

Miss

↓

Redis

↓

Miss

↓

Database

↓

Store

↓

Return
```

---

# Write Flow

```
Database

↓

Redis

↓

Workspace

↓

Browser

↓

UI Refresh
```

Uses Write-Through strategy by default.

---

# Cache Strategies

Read Through

Write Through

Write Back

Write Around

Refresh Ahead

Cache Aside

Different modules may choose different strategies.

---

# TTL Policy

Authentication

5 min

Workspace

30 sec

Projects

60 sec

Marketplace

10 min

Search

2 min

Embeddings

24 hr

AI Responses

1 hr

Static Assets

30 days

---

# Cache Invalidation

Triggers

Project Updated

↓

Conversation Deleted

↓

Artifact Changed

↓

Permission Updated

↓

Workspace Deleted

↓

Theme Changed

Invalidation is event-driven.

---

# Event Integration

```
ArtifactUpdated

↓

Event Bus

↓

Cache Engine

↓

Invalidate Keys

↓

Broadcast

↓

Refresh
```

---

# AI Response Cache

Before sending a model request

↓

Check Prompt Hash

↓

Found?

↓

Return Cached Response

↓

Else

↓

Call AI Provider

↓

Store Result

This reduces token usage and cost.

---

# Embedding Cache

Embeddings are expensive.

```
Text

↓

Hash

↓

Cache

↓

Exists?

↓

Reuse
```

Avoid duplicate embedding generation.

---

# Search Cache

Frequently searched queries remain cached.

Example

```
docker

↓

Results

↓

Redis

↓

Return
```

---

# Artifact Cache

Caches

Preview

Thumbnail

Metadata

Download URL

Rendered Markdown

Syntax Highlight

---

# Browser Cache

Uses

ETag

Cache-Control

Last-Modified

Service Worker

IndexedDB

---

# Distributed Cache

Multiple backend nodes

↓

Redis Cluster

↓

Shared State

↓

Pub/Sub

↓

Synchronization

---

# Cache Warming

On startup

↓

Load

Popular Projects

Recent Conversations

Frequently Used Models

Marketplace

Theme

Settings

---

# Cache Eviction

Policy

LRU

LFU

TTL

Priority Based

Memory Pressure

Configurable per cache.

---

# Monitoring

Track

Cache Hit Rate

↓

Miss Rate

↓

Memory Usage

↓

Evictions

↓

Latency

↓

Redis Connections

↓

TTL Expiration

↓

Cache Size

---

# APIs

```ts
cache.get()

cache.set()

cache.delete()

cache.invalidate()

cache.clear()

cache.exists()

cache.refresh()

cache.stats()
```

---

# Events

CacheHit

CacheMiss

CacheExpired

CacheInvalidated

CacheWarmed

CacheEvicted

---

# Folder Structure

```
cache/

engine/

memory/

redis/

browser/

providers/

policies/

warmup/

analytics/

tests/
```

---

# Performance Goals

L1 Lookup

<0.1 ms

L2 Lookup

<1 ms

Redis Lookup

<5 ms

Cache Write

<5 ms

Invalidation

<20 ms

---

# Security

✓ Never cache secrets.

✓ Encrypt sensitive cached values.

✓ Respect workspace isolation.

✓ Invalidate permission-sensitive entries immediately.

✓ Use signed cache keys for shared resources.

---

# Best Practices

✓ Cache expensive operations.

✓ Use deterministic keys.

✓ Prefer event-driven invalidation.

✓ Avoid stale reads.

✓ Monitor hit ratio continuously.

✓ Separate user cache from global cache.

---

# Future Roadmap

Phase 1

Memory Cache

↓

Phase 2

Redis Cluster

↓

Phase 3

Distributed Cache

↓

Phase 4

Edge Cache

↓

Phase 5

AI Predictive Cache

↓

Phase 6

Self-Tuning Cache

---

# Definition of Done

The Cache Engine is complete when

✓ Multi-layer caching works.

✓ Distributed cache is synchronized.

✓ AI responses are cached safely.

✓ Cache invalidation is event-driven.

✓ Performance targets are achieved.

✓ Cache analytics are available.