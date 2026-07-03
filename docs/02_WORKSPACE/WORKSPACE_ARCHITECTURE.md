# Workspace Architecture

Version: 3.0

Status:
Core Platform

Priority:
Critical

Owner:
Frontend Architecture Team

Related Documents

- SYSTEM_ARCHITECTURE.md
- FRONTEND_ARCHITECTURE.md
- RUNTIME_ARCHITECTURE.md
- CHAT_FRONTEND.md

---

# Executive Summary

The Workspace is the Desktop Environment of AI-OS.

It is **not a page**.

It is **not a dashboard**.

It is a complete operating environment where users create, organize, execute, inspect, and manage AI work.

Every feature inside AI-OS exists inside the Workspace.

---

# Workspace Philosophy

Everything is a Workspace Object.

Examples

Project

Conversation

Artifact

Agent

Workflow

Deployment

Terminal

Browser

Memory

MCP Server

Notification

Every object can appear as a panel.

---

# Design Goals

The Workspace should feel like:

✓ VS Code

✓ Cursor

✓ Docker Desktop

✓ Figma

✓ Raycast

✓ Linear

✓ Claude Desktop

✓ ChatGPT

Combined into one experience.

---

# High-Level Architecture

```text
                    Workspace
                         │
 ┌──────────────┬─────────┴─────────┬──────────────┐
 │              │                   │              │
 ▼              ▼                   ▼              ▼
Sidebar     Main Canvas       Inspector      Bottom Dock
 │              │                   │              │
 │              │                   │              │
Projects    Workspace Panels   Metadata      Terminal
Chats       Chat Panel         Tool Calls    Jobs
Agents      Image Viewer       Logs          Downloads
Marketplace Video Player       Timeline      Notifications
Memory      PDF Viewer         Metrics       Background Tasks
Deployments Browser Preview    Properties    Queue Status
```

---

# Core Regions

## Top Navigation

Purpose

Global navigation and quick actions.

Components

- Logo
- Project Switcher
- Global Search
- Command Palette
- Notifications
- User Profile
- Theme Switcher

---

## Left Sidebar

Purpose

Navigation between major platform modules.

Sections

Dashboard

Projects

Chat

Agents

Marketplace

Artifacts

Memory

Deployments

Settings

Favorites

Recent

Pinned

---

## Main Workspace

The active working area.

Supports:

- Multi-tab editing
- Split views
- Floating panels
- Dockable panels
- Fullscreen mode

Everything displayed inside AI-OS renders here.

---

## Inspector

Context-sensitive information.

Shows

Metadata

↓

Execution Logs

↓

Tool Calls

↓

MCP Details

↓

Token Usage

↓

Performance

↓

Permissions

---

## Bottom Dock

Persistent utilities.

Contains

Terminal

Jobs

Downloads

Background Tasks

Notifications

Logs

Console

---

# Workspace Object Model

```text
Workspace
│
├── Projects
│
├── Panels
│   ├── Chat
│   ├── Terminal
│   ├── Image Viewer
│   ├── Video Player
│   ├── Website Preview
│   ├── JSON Viewer
│   ├── PDF Viewer
│   ├── Markdown Viewer
│   └── Workflow Builder
│
├── Inspector
│
└── Dock
```

---

# Panel System

Every panel implements the same interface.

```ts
interface WorkspacePanel {
  id: string
  title: string
  icon: string
  type: string

  open()

  close()

  minimize()

  maximize()

  focus()

  resize()

  serialize()

  restore()
}
```

Benefits

- Consistent behavior
- Plugin support
- Layout persistence

---

# Docking Engine

Supported layouts

Single Panel

↓

Horizontal Split

↓

Vertical Split

↓

Grid

↓

Floating Window

↓

Fullscreen

Panels can be:

- Dragged
- Resized
- Reordered
- Detached
- Reattached

---

# Workspace State

Persist:

- Open projects
- Active conversation
- Panel layout
- Dock positions
- Window sizes
- Inspector visibility
- Active terminal
- Theme

Future:

Cloud synchronization.

---

# Command Palette

Shortcut

Ctrl + K

Supports:

- Open Project
- Switch Chat
- Search MCP
- Run Workflow
- Open Terminal
- Install Server
- Search Files
- Execute Commands

Inspired by:

- Raycast
- VS Code
- Cursor

---

# Search System

Global Search indexes:

- Conversations
- Projects
- Files
- Artifacts
- Agents
- MCP Servers
- Workflows
- Deployments

Search results open directly in the appropriate panel.

---

# Workspace Events

Examples

WorkspaceOpened

PanelCreated

PanelClosed

PanelFocused

PanelMoved

PanelResized

ProjectChanged

ConversationOpened

ArtifactSelected

InspectorUpdated

All events are emitted through the Runtime Event Bus.

---

# Plugin Registration

Future modules register themselves.

```ts
registerPanel({
  id: "video-viewer",
  title: "Video",
  icon: "video",
  component: VideoViewer
})
```

The Workspace discovers available panels at runtime.

---

# Accessibility

Requirements

- Keyboard-first navigation
- Focus management
- Screen reader support
- High contrast compatibility
- Reduced motion support

---

# Performance

Requirements

- Lazy-load inactive panels
- Virtualize large lists
- Memoize expensive renders
- Preserve background state
- Fast panel switching (<50 ms target)

---

# Security

Panels receive only the permissions they require.

Sensitive operations (terminal, deployments, secrets) require explicit authorization and server-side enforcement.

---

# Future Evolution

Phase 1

Static Workspace

↓

Phase 2

Dockable Workspace

↓

Phase 3

Plugin Workspace

↓

Phase 4

Collaborative Workspace

↓

Phase 5

Multi-window Workspace

↓

Phase 6

Desktop Workspace

---

# Definition of Done

The Workspace Architecture is complete when:

- Every feature is represented as a panel.
- Layouts can be saved and restored.
- Panels share a common lifecycle.
- Plugins can register new panels.
- Keyboard navigation covers all primary actions.
- The Workspace supports future modules without structural redesign.