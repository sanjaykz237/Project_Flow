# Command Bus

Version: 1.0

Status:
Implementation Specification

Priority:
P0 (Critical)

Owner:
Platform Team

Related Documents

- EVENT_BUS.md
- QUERY_BUS.md
- RUNTIME_ARCHITECTURE.md
- PLATFORM_ARCHITECTURE.md

---

# Executive Summary

The Command Bus is responsible for executing actions that modify the state of AI-OS.

Unlike the Event Bus, which announces that something has happened, the Command Bus tells the system to do something.

Think of it as the execution pipeline of AI-OS.

---

# Philosophy

A Command

- Has one sender
- Has one handler
- Changes state
- Can succeed
- Can fail
- Returns a result

Example

User

↓

Create Project

↓

Command Bus

↓

Project Handler

↓

Database

↓

Success

---

# Command vs Event

Command

```
Create Project
```

Event

```
Project Created
```

Commands ask.

Events notify.

---

# Architecture

```
User

↓

API

↓

Command Bus

↓

Middleware

↓

Validation

↓

Authorization

↓

Command Handler

↓

Repository

↓

Database

↓

Event Bus

↓

Subscribers
```

---

# Command Interface

```ts
interface Command{

id:string

type:string

timestamp:Date

userId:string

requestId:string

payload:any

metadata:any

}
```

---

# Command Result

```ts
interface CommandResult{

success:boolean

message:string

data:any

errors:string[]

executionTime:number

}
```

---

# Lifecycle

```
Created

↓

Validated

↓

Authorized

↓

Executed

↓

Committed

↓

Publish Events

↓

Completed
```

---

# Example Commands

Workspace

```
CreateWorkspace

OpenWorkspace

CloseWorkspace

DeleteWorkspace
```

---

Projects

```
CreateProject

RenameProject

DeleteProject

ArchiveProject
```

---

Conversation

```
CreateConversation

SendMessage

DeleteConversation

RenameConversation
```

---

Artifacts

```
GenerateImage

GenerateVideo

ExportPDF

CreateWebsite

BuildDockerImage
```

---

Runtime

```
RunWorkflow

ExecuteAgent

StopExecution

ResumeExecution

CancelExecution
```

---

MCP

```
InstallServer

RemoveServer

ExecuteTool

UpdateServer
```

---

# Command Handler

Every command has exactly one handler.

```
CreateProjectCommand

↓

CreateProjectHandler
```

Never

```
CreateProjectCommand

↓

Handler A

↓

Handler B
```

---

# Handler Interface

```ts
interface CommandHandler<T>{

execute(command:T)

}
```

---

# Middleware Pipeline

```
Command

↓

Authentication

↓

Authorization

↓

Validation

↓

Logging

↓

Rate Limiting

↓

Transaction

↓

Handler

↓

Events
```

---

# Validation

Every command validates

Required fields

↓

Business Rules

↓

Permission

↓

Data Integrity

↓

Domain Constraints

---

# Authorization

Example

```
DeleteProject

↓

Check Owner

↓

Allowed?
```

---

# Transaction

Commands execute inside transactions.

```
Begin

↓

Execute

↓

Commit

↓

Publish Events

↓

Finish
```

If failure

```
Rollback
```

---

# Idempotency

Commands may contain

Idempotency Key

```
abc123
```

If received twice

↓

Ignore duplicate execution.

Useful for

Payments

Deployments

Docker Builds

Marketplace Purchases

---

# Retry

Retryable

```
Network Failure

Timeout

Queue Busy
```

Non Retryable

```
Validation Error

Permission Denied

Duplicate Resource
```

---

# CQRS

The Command Bus handles only writes.

Reads go through Query Bus.

```
Write

↓

Command Bus

Read

↓

Query Bus
```

---

# Saga Support

Long-running workflows use Saga.

Example

```
Deploy

↓

Build

↓

Push Image

↓

Provision Cloud

↓

Start Container

↓

Health Check

↓

Complete
```

Failure

↓

Compensation

Rollback

---

# Monitoring

Metrics

Command Count

↓

Execution Time

↓

Failures

↓

Retries

↓

Transaction Time

↓

Queue Wait

---

# Security

Every command includes

User ID

↓

Role

↓

Permission

↓

Trace ID

↓

Request ID

---

# Folder Structure

```
commands/

workspace/

projects/

chat/

artifacts/

runtime/

deployment/

mcp/

marketplace/
```

---

# Example

```ts
class CreateProjectCommand{

name:string

description:string

organizationId:string

}
```

---

Handler

```ts
class CreateProjectHandler{

execute(command){

// validate

// create

// publish ProjectCreated

}

}
```

---

# Best Practices

✓ One command

↓

One handler

✓ Immutable command

✓ Validation first

✓ Publish events after commit

✓ No UI logic

✓ No database access outside handler

✓ Business rules inside domain

---

# Future

Distributed Command Bus

↓

Cross-region execution

↓

AI-generated Commands

↓

Workflow Commands

↓

Cloud Scheduler

↓

Temporal Integration

---

# Definition of Done

The Command Bus is complete when

✓ Commands are immutable.

✓ One handler per command.

✓ Validation exists.

✓ Authorization exists.

✓ Transactions work.

✓ Events publish after success.

✓ Retries are supported.

✓ Metrics are collected.