# Session Engine

Version: 2.0

Status:
Core Platform Specification

Priority:
P0 (Critical)

Owner:
Platform Infrastructure Team

Reviewers:
Security Team
Frontend Team
Backend Team

Related Documents

- SECURITY_ENGINE.md
- AUTHENTICATION.md
- WORKSPACE_ENGINE.md
- RUNTIME_ARCHITECTURE.md
- CACHE_ENGINE.md

---

# Executive Summary

The Session Engine manages every active interaction inside AI-OS.

Unlike traditional web applications where a session only represents a logged-in user, AI-OS manages multiple independent session types simultaneously.

Examples

- User Session
- Workspace Session
- Browser Session
- Terminal Session
- MCP Session
- Agent Session
- Runtime Session
- Deployment Session
- Collaboration Session

Every session has its own lifecycle, permissions, state, timeout policy, and recovery mechanism.

---

# Design Goals

✓ Secure

✓ Persistent

✓ Distributed

✓ Recoverable

✓ Observable

✓ Multi-device

✓ Multi-workspace

✓ Real-time

---

# High-Level Architecture

```text
                  User

                    │

                    ▼

           Authentication Engine

                    │

                    ▼

             Session Engine

                    │

      ┌─────────────┼─────────────┐

      ▼             ▼             ▼

 User Session   Workspace      Runtime

                    │

      ┌─────────────┼─────────────┐

      ▼             ▼             ▼

Terminal      MCP Session      Agent

                    │

                    ▼

             Storage + Redis
```

---

# Session Types

## User Session

Represents

Authenticated user.

Contains

User ID

JWT

Refresh Token

Device

Browser

IP Address

Organization

Workspace

---

## Workspace Session

Represents

Current workspace.

Stores

Layout

Panels

Theme

Active Project

Open Files

Focused Panel

Temporary State

---

## Runtime Session

Represents

Running execution.

Examples

Workflow

Deployment

Code Generation

Reasoning Task

Docker Build

---

## Agent Session

Stores

Planning

Memory

Execution Graph

Intermediate Results

Context

---

## MCP Session

Maintains

Connected Server

Capabilities

Transport

Authentication

Heartbeat

Request Queue

---

## Terminal Session

Stores

Working Directory

Environment Variables

PTY

History

Processes

Terminal Size

---

## Collaboration Session (Future)

Stores

Connected Users

Presence

Cursor

Selections

Comments

Locks

---

# Session Object

```ts
interface Session {

id:string

type:string

userId:string

workspaceId:string

deviceId:string

ipAddress:string

userAgent:string

status:string

createdAt:Date

expiresAt:Date

metadata:any

}
```

---

# Session Lifecycle

```text
Created

↓

Authenticated

↓

Initialized

↓

Active

↓

Idle

↓

Paused

↓

Restored

↓

Expired

↓

Destroyed
```

---

# Authentication Flow

```text
Login

↓

JWT

↓

Refresh Token

↓

Create Session

↓

Store Redis

↓

Return Client
```

---

# Session Storage

Primary

Redis

Persistent

PostgreSQL

Local

Encrypted Browser Storage

Temporary

Memory Cache

---

# Multi-device Sessions

One user may have

Desktop

↓

Laptop

↓

Tablet

↓

Phone

↓

Desktop App

Each has its own session.

---

# Multi-workspace Sessions

Example

Workspace A

↓

Workspace B

↓

Workspace C

Each workspace has isolated state.

---

# Idle Detection

Default

15 Minutes

↓

Warning

↓

User Activity?

↓

No

↓

Lock Workspace

↓

Re-authentication Required

Configurable by organization.

---

# Session Recovery

Browser Crash

↓

Restore Session

↓

Restore Layout

↓

Reconnect Runtime

↓

Reconnect MCP

↓

Resume Terminal

↓

Continue

---

# Heartbeat

Every session sends heartbeat.

Default

30 seconds

Missing heartbeat

↓

Mark Suspicious

↓

Grace Period

↓

Terminate

---

# Session Synchronization

```
Device A

↓

Redis Pub/Sub

↓

Device B

↓

Update Session
```

Examples

Logout

Workspace Change

Permission Update

Token Refresh

---

# Session Security

Each session stores

Session Token

Refresh Token

Fingerprint

Device ID

IP History

Location

Last Activity

Risk Score

---

# Session Rotation

Refresh Token

↓

Generate New

↓

Invalidate Previous

↓

Store

↓

Continue

Prevents replay attacks.

---

# Session Locking

Triggers

Manual Lock

↓

Idle Timeout

↓

Security Policy

↓

Admin Action

↓

Risk Detection

---

# Session Analytics

Track

Session Count

↓

Concurrent Users

↓

Average Duration

↓

Idle Time

↓

Device Types

↓

Geographic Regions

↓

Unexpected Logouts

↓

Recovery Success

---

# APIs

```ts
session.create()

session.refresh()

session.lock()

session.unlock()

session.destroy()

session.restore()

session.validate()

session.list()

session.revoke()
```

---

# Events

SessionCreated

SessionExpired

SessionRecovered

SessionLocked

SessionUnlocked

SessionDestroyed

SessionRefreshed

SuspiciousActivityDetected

---

# Folder Structure

```
session/

engine/

auth/

storage/

heartbeat/

recovery/

sync/

security/

analytics/

tests/
```

---

# Performance Goals

Session Validation

<2 ms

Session Creation

<20 ms

Recovery

<100 ms

Heartbeat Processing

<5 ms

Token Refresh

<30 ms

---

# Security

✓ Rotate refresh tokens.

✓ Encrypt session data.

✓ Detect suspicious devices.

✓ Support remote logout.

✓ Enforce organization policies.

✓ Prevent session fixation.

✓ Log every session event.

---

# Best Practices

✓ Keep sessions short-lived.

✓ Persist only required state.

✓ Support seamless recovery.

✓ Separate authentication from session management.

✓ Synchronize across devices.

✓ Validate on every sensitive action.

---

# Future Roadmap

Phase 1

User Sessions

↓

Phase 2

Workspace Sessions

↓

Phase 3

Runtime Sessions

↓

Phase 4

Multi-device Sync

↓

Phase 5

Collaborative Sessions

↓

Phase 6

Global Enterprise Session Mesh

---

# Definition of Done

The Session Engine is complete when

✓ User authentication integrates with sessions.

✓ Workspace state is recoverable.

✓ Multi-device synchronization works.

✓ Session recovery restores user context.

✓ Idle detection and locking function correctly.

✓ Session analytics are available.

✓ Security policies are enforced.