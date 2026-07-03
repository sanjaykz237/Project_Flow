# Permission Engine

Version: 2.0

Status:
Core Platform Specification

Priority:
P0 (Critical)

Owner:
Platform Security Team

Reviewers:
Security Team
Runtime Team
Enterprise Team

Related Documents

- SECURITY_ENGINE.md
- AUTHENTICATION.md
- EVENT_BUS.md
- MCP_RUNTIME.md
- PLUGIN_ENGINE.md
- ARTIFACT_ENGINE.md

---

# Executive Summary

The Permission Engine is responsible for determining **who can perform which action on which resource under what conditions**.

Unlike traditional RBAC systems, AI-OS combines multiple authorization models.

Supported Models

✓ RBAC (Role Based)

✓ ABAC (Attribute Based)

✓ Capability Based

✓ Resource Policies

✓ Temporary Permissions

✓ Delegated Permissions

✓ Runtime Permissions

Every request must pass through this engine before execution.

---

# Philosophy

Authentication answers

```
Who are you?
```

Authorization answers

```
What are you allowed to do?
```

Permission Engine answers

```
Can this exact action happen
right now
on this resource
under this context?
```

---

# High Level Architecture

```
                User

                  │

                  ▼

          Authentication

                  │

                  ▼

          Permission Engine

                  │

      ┌───────────┼─────────────┐

      ▼           ▼             ▼

 Resource     Capability      Policy

      │           │             │

      └───────────┼─────────────┘

                  ▼

          Runtime Decision

                  │

        Allow / Deny / Prompt
```

---

# Permission Layers

```
System

↓

Organization

↓

Workspace

↓

Project

↓

Conversation

↓

Artifact

↓

Runtime

↓

Tool

↓

Action
```

Each level can override or inherit permissions according to policy.

---

# Core Concepts

## Subject

The entity requesting an action.

Examples

- User
- Agent
- Plugin
- MCP Server
- Background Worker

---

## Resource

The object being accessed.

Examples

- Project
- Artifact
- Workspace
- Docker Container
- Secret
- Terminal Session

---

## Action

The requested operation.

Examples

Read

Write

Delete

Share

Execute

Deploy

Export

Clone

Install

Update

---

## Context

Additional conditions.

Examples

Current Workspace

Current Project

Time

Device

IP Address

Session Age

Organization

---

# Permission Decision Flow

```
Request

↓

Authenticated?

↓

Resource Exists?

↓

Policy Loaded?

↓

Role Check

↓

Capability Check

↓

Context Check

↓

Allowed?
```

---

# RBAC

Default Roles

```
Owner

Administrator

Developer

Editor

Viewer

Guest
```

Each role maps to a default permission set.

---

# ABAC

Attributes

User

↓

Department

↓

Subscription

↓

Workspace

↓

Project

↓

Location

↓

Device

↓

Time

Policies evaluate these attributes dynamically.

---

# Capability-Based Security

Capabilities are granular runtime permissions.

Examples

```
filesystem.read

filesystem.write

terminal.execute

docker.build

docker.run

browser.open

network.fetch

mcp.execute

artifact.download

memory.search
```

Capabilities are granted only when required.

---

# Resource Policies

Each resource has its own policy.

Example

Project

```
Read

Create Branch

Delete

Deploy

Share

Manage Members
```

Artifact

```
Read

Download

Version

Delete

Publish
```

---

# Temporary Permissions

Example

```
Grant Docker Access

↓

Duration

30 minutes

↓

Automatically Revoked
```

Useful for elevated operations.

---

# Delegated Permissions

Example

```
User

↓

Delegates

↓

AI Agent

↓

Execute Deployment

↓

Only for Project X

↓

Expires in 10 minutes
```

---

# Permission Inheritance

```
Organization

↓

Workspace

↓

Project

↓

Artifact
```

Inherited permissions may be restricted but not automatically expanded.

---

# Runtime Permission Checks

Every tool execution performs

```
User Permission

↓

Workspace Permission

↓

Project Permission

↓

Tool Capability

↓

Policy Evaluation

↓

Execution
```

---

# Plugin Permissions

Example Manifest

```json
{
  "permissions":[
    "terminal.execute",
    "filesystem.read",
    "docker.run"
  ]
}
```

At installation

↓

User Approval

↓

Granted

↓

Stored

---

# MCP Permissions

Each MCP Server declares

```
Capabilities

↓

Filesystem

↓

Git

↓

Docker

↓

Browser

↓

Terminal
```

Permission prompts appear before first use.

---

# Permission Prompt

```
Docker Assistant

requests

docker.run

Allow?

[Allow Once]

[Always Allow]

[Deny]
```

---

# APIs

```ts
permission.check()

permission.grant()

permission.revoke()

permission.list()

permission.delegate()

permission.evaluate()

permission.audit()
```

---

# Events

PermissionGranted

PermissionRevoked

PermissionDenied

PermissionDelegated

PermissionExpired

PermissionPromptShown

PolicyUpdated

---

# Audit Logging

Every permission decision records

Timestamp

Subject

Resource

Action

Decision

Reason

Workspace

Trace ID

---

# Folder Structure

```
permission/

engine/

policies/

capabilities/

roles/

delegation/

runtime/

audit/

providers/

tests/
```

---

# Performance Goals

Permission Check

<2 ms

Policy Evaluation

<5 ms

Capability Resolution

<2 ms

Audit Logging

<10 ms

---

# Security Rules

✓ Deny by default.

✓ Grant least privilege.

✓ Time-limit elevated access.

✓ Log every permission change.

✓ Validate every runtime action.

✓ Never trust client-side permission checks.

---

# Best Practices

✓ Keep permissions granular.

✓ Separate authentication from authorization.

✓ Prefer capabilities over broad roles.

✓ Avoid wildcard permissions.

✓ Review policies regularly.

✓ Support emergency revocation.

---

# Future Roadmap

Phase 1

RBAC

↓

Phase 2

ABAC

↓

Phase 3

Capability Tokens

↓

Phase 4

Policy-as-Code

↓

Phase 5

AI Risk-Based Authorization

↓

Phase 6

Enterprise Governance

---

# Definition of Done

The Permission Engine is complete when

✓ Every action is authorized.

✓ RBAC and ABAC work together.

✓ Capability checks are enforced.

✓ Plugins and MCP servers request explicit permissions.

✓ Temporary and delegated permissions are supported.

✓ Audit logs capture every decision.

✓ Performance targets are achieved.