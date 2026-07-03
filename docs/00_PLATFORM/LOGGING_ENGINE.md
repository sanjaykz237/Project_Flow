# Logging Engine

Version: 3.0

Status:
Production Ready Specification

Priority:
P0 (Critical)

Owner:
Platform Infrastructure Team

Reviewers:
SRE Team
Security Team
Platform Team

Related Documents

- OBSERVABILITY_ENGINE.md
- EVENT_BUS.md
- SECURITY_ENGINE.md
- PLATFORM_ARCHITECTURE.md
- SESSION_ENGINE.md

---

# Executive Summary

The Logging Engine provides centralized, structured, secure, searchable, and correlated logging for every component inside AI-OS.

Logging is not just printing messages.

Logs are business records.

Every action performed inside AI-OS should produce meaningful, structured logs that allow engineers to understand:

- What happened
- Who performed the action
- Which service handled it
- Which workspace it belonged to
- Which AI provider executed it
- Which MCP server participated
- How long it took
- Why it failed

---

# Vision

Logging should feel like

Grafana Loki

+

Elastic Stack

+

Datadog

+

OpenTelemetry

+

CloudWatch

+

Splunk

↓

One Unified Logging Platform

---

# Goals

✓ Structured Logging

✓ Correlated Logging

✓ Searchable

✓ Secure

✓ High Performance

✓ Low Storage Cost

✓ Long-term Retention

✓ Compliance Ready

---

# Logging Architecture

```text
                Application

                     │

                     ▼

            Logging Middleware

                     │

                     ▼

            Structured Logger

                     │

        ┌────────────┼─────────────┐

        ▼            ▼             ▼

     Console       File        OTLP Export

                     │

                     ▼

              Log Aggregator

                     │

                     ▼

                 Grafana Loki

                     │

                     ▼

                 Grafana UI
```

---

# Logging Pipeline

```
Application

↓

Logger

↓

Formatter

↓

Enrichment

↓

Transport

↓

Aggregator

↓

Indexer

↓

Retention

↓

Dashboard
```

---

# Log Categories

Application

↓

Runtime

↓

Authentication

↓

Authorization

↓

Workspace

↓

Projects

↓

Conversation

↓

Agent

↓

MCP

↓

Docker

↓

Deployment

↓

Marketplace

↓

Billing

↓

Security

↓

Audit

↓

Performance

↓

Infrastructure

---

# Log Levels

TRACE

DEBUG

INFO

NOTICE

WARN

ERROR

CRITICAL

ALERT

EMERGENCY

Production

↓

INFO

Development

↓

DEBUG

---

# Log Format

Every log follows a standard schema.

```json
{
  "timestamp":"2026-07-03T10:15:42Z",
  "level":"INFO",
  "service":"runtime",
  "component":"agent",
  "traceId":"tr_123",
  "spanId":"sp_456",
  "requestId":"req_789",
  "userId":"usr_001",
  "workspaceId":"ws_100",
  "projectId":"proj_88",
  "message":"Agent execution completed",
  "durationMs":421,
  "metadata":{}
}
```

---

# Required Fields

Timestamp

Level

Service

Component

Environment

Version

Trace ID

Request ID

User ID

Workspace ID

Project ID

Correlation ID

Message

Duration

Metadata

---

# Correlation IDs

Every request receives

```
Request

↓

Request ID

↓

Trace ID

↓

Span ID

↓

Child Spans
```

Every log generated during the request carries these IDs.

---

# Example

```
API Request

↓

Gateway

↓

Planner

↓

Agent Runtime

↓

MCP Runtime

↓

Docker Runtime

↓

Database

↓

Response
```

One searchable trace.

---

# Logging Middleware

Responsibilities

Generate IDs

↓

Inject Context

↓

Capture Errors

↓

Measure Duration

↓

Publish Log

---

# Sensitive Data Rules

Never log

Passwords

API Keys

OAuth Tokens

JWT

Private Keys

Secrets

Credit Cards

OTP Codes

Personal Documents

Logs must redact sensitive values before storage.

---

# Log Enrichment

Automatically attach

Environment

↓

Git Commit

↓

Version

↓

Hostname

↓

Container ID

↓

Region

↓

Availability Zone

↓

Build Number

↓

Deployment Version

---

# Storage Strategy

Hot

7 Days

↓

Warm

30 Days

↓

Cold

180 Days

↓

Archive

2 Years

Configurable by compliance policy.

---

# Log Rotation

Rotate

Daily

OR

500 MB

Compress

↓

Archive

↓

Delete after retention

---

# Search

Users can search

Trace ID

Request ID

User ID

Workspace

Service

Component

Level

Date Range

Keyword

Regular Expression

---

# APIs

```ts
logger.trace()

logger.debug()

logger.info()

logger.notice()

logger.warn()

logger.error()

logger.critical()

logger.audit()
```

---

# Audit Logs

Separate immutable stream.

Examples

Login

Logout

Permission Change

Role Update

Deployment

Secret Access

Billing

Plugin Install

MCP Installation

Artifact Download

Audit logs cannot be modified.

---

# Error Logging

Every exception includes

Exception Type

↓

Stack Trace

↓

Request Context

↓

User Context

↓

Workspace

↓

Runtime

↓

Recovery Action

---

# Performance Logging

Track

Response Time

↓

Database Time

↓

AI Latency

↓

Cache Time

↓

Render Time

↓

Token Usage

↓

Streaming Time

---

# Sampling

High-volume logs

↓

Sampled

Low-volume logs

↓

Stored completely

Critical logs

↓

Always stored

---

# Folder Structure

```
logging/

engine/

middleware/

formatter/

transports/

loki/

console/

audit/

sampling/

retention/

redaction/

tests/
```

---

# ADR-001

Decision

Use structured JSON logs instead of plain text.

Reason

Machine-readable

Searchable

Compatible with OpenTelemetry

---

# ADR-002

Decision

Use Trace IDs across all services.

Reason

Complete request reconstruction.

---

# Failure Scenarios

## Loki Unavailable

↓

Store locally

↓

Retry upload

↓

Alert SRE

---

## Disk Full

↓

Rotate aggressively

↓

Upload immediately

↓

Raise Critical Alert

---

## Log Flood

↓

Enable Sampling

↓

Throttle Debug Logs

↓

Protect Storage

---

# Testing Strategy

Unit Tests

✓ Formatter

✓ Redaction

✓ Context Injection

Integration Tests

✓ Loki

✓ OTLP

✓ Grafana

Load Tests

✓ 100,000 logs/sec

Chaos Tests

✓ Storage Failure

✓ Network Failure

---

# Production Checklist

✓ JSON logs

✓ Trace IDs

✓ Correlation IDs

✓ Redaction

✓ Rotation

✓ Retention

✓ Compression

✓ Immutable audit logs

✓ Dashboard

✓ Alerts

---

# Performance Goals

Log Creation

<1 ms

Formatting

<0.5 ms

Transport

Async

Search

<100 ms

Retention Cleanup

Background

---

# Future

AI Log Summaries

↓

Automatic Root Cause Detection

↓

Log Clustering

↓

Security Anomaly Detection

↓

Natural Language Log Search

↓

Predictive Failure Detection

---

# Definition of Done

The Logging Engine is complete when

✓ Every service produces structured logs.

✓ Logs are correlated with traces.

✓ Sensitive data is redacted.

✓ Audit logs are immutable.

✓ Search is fast.

✓ Retention policies work.

✓ Production monitoring integrates with Grafana Loki.

✓ Performance targets are achieved.