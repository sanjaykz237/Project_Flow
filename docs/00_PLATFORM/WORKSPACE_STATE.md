# Workspace State Engine

Version: 1.0

Status:
Implementation Specification

Priority:
P0 (Critical)

Owner:
Frontend Platform Team

Related Documents

- WORKSPACE_ENGINE.md
- WINDOW_LAYOUT.md
- PANEL_ENGINE.md
- PANEL_LIFECYCLE.md
- FRONTEND_ARCHITECTURE.md

---

# Executive Summary

The Workspace State Engine is the central state management system of AI-OS.

It controls every piece of frontend state while ensuring that UI state, server state, and runtime state remain synchronized without unnecessary re-renders.

The Workspace State Engine must support:

✓ Multiple Projects

✓ Multiple Conversations

✓ Multiple Panels

✓ Workspace Persistence

✓ Undo / Redo

✓ Offline Mode

✓ Cross-tab Sync

✓ Real-time Updates

✓ Plugin State

---

# Goals

The Workspace State Engine must be

- Predictable
- Serializable
- Recoverable
- Observable
- Extensible
- Type-safe
- High Performance

---

# Architecture

```
                 Frontend

                     │

                     ▼

           Workspace State Engine

                     │

 ┌──────────────┬──────────────┬──────────────┐

 ▼              ▼              ▼

UI State     Server State   Runtime State

 │              │              │

 │              │              │

Zustand    React Query     Runtime Events

                     │

                     ▼

             Render Components
```

---

# State Categories

AI-OS separates state into independent domains.

```
Workspace

Layout

Panels

Projects

Chat

Artifacts

Runtime

Notifications

Settings

Authentication

Theme

Marketplace

Memory

Terminal

Search
```

Each domain owns its own store.

---

# State Ownership

Never place everything into one store.

Correct

```
workspaceStore

layoutStore

chatStore

terminalStore

artifactStore
```

Incorrect

```
globalStore
```

---

# Store Structure

```
store/

workspace/

layout/

panel/

chat/

runtime/

artifact/

memory/

notification/

terminal/

theme/

auth/
```

---

# Workspace Store

Example

```ts
interface WorkspaceState {

workspaceId:string

activeProject:string

activeConversation:string

layout:string

openedPanels:string[]

focusedPanel:string

recentProjects:string[]

favorites:string[]

}
```

---

# Layout Store

Stores

Split Ratios

↓

Floating Windows

↓

Panel Positions

↓

Dock State

↓

Sidebar Width

↓

Inspector Width

---

# Panel Store

Stores

```
Opened

Focused

Hidden

Suspended

Destroyed
```

Each panel has independent state.

---

# Chat Store

Stores

Current Conversation

Streaming State

Draft Message

Selected Model

Token Usage

Scroll Position

Typing Status

---

# Runtime Store

Stores

Running Tasks

Queued Tasks

Execution Graph

Worker Status

Cancellation Tokens

Progress

Logs

---

# Artifact Store

Stores

Recently Generated

Opened Files

Preview State

Downloads

Uploads

Selection

Version

---

# Notification Store

Stores

Unread

Read

Archived

Pinned

Muted

Filters

---

# Terminal Store

Stores

Sessions

Tabs

History

Working Directory

Running Process

Scrollback

---

# Theme Store

Stores

Theme

Accent Color

Font Size

Density

Animations

Accessibility

---

# Authentication Store

Stores

Current User

Session

Permissions

Organization

Workspace Access

Feature Flags

---

# Server State

Managed by React Query.

Never duplicated inside Zustand.

Examples

Projects

Artifacts

Marketplace

Agents

Deployments

MCP Servers

Memory Search

---

# Local State

Component-only state remains inside React.

Examples

Dialog Open

Hovered Button

Tooltip

Input Focus

Animation

---

# State Flow

```
User Action

↓

Store Update

↓

UI Render

↓

Server Sync

↓

Event Bus

↓

Subscribers
```

---

# Persistence

Persist

Workspace

↓

Layout

↓

Theme

↓

Sidebar

↓

Recent Files

↓

History

↓

Preferences

Storage

IndexedDB

↓

LocalStorage

↓

Cloud Sync (future)

---

# Undo / Redo

Supported

Workspace

Layout

Panels

Artifacts

Workflow Builder

Prompt Editor

History stored as snapshots.

---

# Cross-tab Synchronization

Uses

BroadcastChannel API

```
Workspace A

↓

Broadcast

↓

Workspace B
```

Examples

Logout

Theme

Workspace Switch

Notifications

---

# Offline Support

Cached

Projects

Artifacts

Settings

Theme

Recent Chats

Layout

When online

↓

Synchronize

---

# Conflict Resolution

Last Write Wins

(default)

Future

Operational Transform

CRDT

Collaborative Editing

---

# State Events

WorkspaceChanged

ProjectChanged

PanelFocused

ConversationOpened

ThemeChanged

ArtifactSelected

NotificationRead

TerminalCreated

---

# DevTools

Support

Time Travel

↓

State Snapshot

↓

Diff Viewer

↓

Performance Metrics

↓

Export State

↓

Import State

---

# APIs

```ts
workspaceStore.get()

workspaceStore.set()

workspaceStore.reset()

workspaceStore.persist()

workspaceStore.restore()

workspaceStore.export()

workspaceStore.import()
```

---

# Folder Structure

```
store/

workspace/

layout/

panel/

chat/

runtime/

artifact/

notification/

memory/

terminal/

auth/

theme/

middleware/

persist/

devtools/

tests/
```

---

# Performance Strategy

Selectors

↓

Memoization

↓

Store Splitting

↓

Lazy Initialization

↓

Structural Sharing

↓

Immutable Updates

---

# Performance Goals

Store Update

<2 ms

Panel Switch

<16 ms

Workspace Restore

<100 ms

Persistence

<20 ms

Cross-tab Sync

<50 ms

---

# Best Practices

✓ Separate UI and server state.

✓ Avoid giant stores.

✓ Persist only necessary data.

✓ Use immutable updates.

✓ Never duplicate server state.

✓ Keep stores feature-based.

✓ Measure render performance.

---

# Future

Cloud Workspace Sync

↓

Collaborative Editing

↓

State Versioning

↓

Workspace Snapshots

↓

AI-assisted Recovery

↓

Cross-device State Sync

↓

Multi-window Synchronization

---

# Definition of Done

The Workspace State Engine is complete when

✓ State is modular.

✓ Persistence works.

✓ Undo/Redo works.

✓ Offline mode functions.

✓ Cross-tab synchronization works.

✓ Performance goals are met.

✓ DevTools support debugging.