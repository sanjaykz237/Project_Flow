# Frontend Architecture

Version: 2.0

Status:
Master Frontend Architecture

Owner:
Frontend Architecture Team

Related Documents:

- SYSTEM_ARCHITECTURE.md
- DESIGN_SYSTEM.md
- WORKSPACE_ARCHITECTURE.md
- CHAT_FRONTEND.md

---

# Executive Summary

The AI-OS frontend is not a collection of pages.

It is a desktop-grade application running inside the browser.

Its responsibilities include:

- Rendering Workspace
- Managing Layout
- Displaying AI Conversations
- Rendering Artifacts
- Managing Projects
- Rendering MCP Outputs
- Executing User Commands
- Synchronizing State
- Providing Real-time Updates

The frontend should feel closer to:

- VS Code
- Cursor
- Figma
- Docker Desktop
- Claude Desktop

than to a normal website.

---

# Architecture Goals

The frontend must be:

✓ Modular

✓ Type-safe

✓ Accessible

✓ Responsive

✓ Themeable

✓ Extensible

✓ Fast

✓ Offline-friendly

✓ Plugin-ready

✓ Developer-friendly

---

# Technology Stack

Framework

Next.js (App Router)

Language

TypeScript

Styling

Tailwind CSS

Component Library

shadcn/ui

Animation

Framer Motion

State

Zustand

Server State

TanStack Query

Forms

React Hook Form + Zod

Tables

TanStack Table

Terminal

xterm.js

Editor

Monaco Editor

Charts

Recharts

Markdown

react-markdown

Code Highlighting

Shiki

Drag & Drop

dnd-kit

Virtualization

TanStack Virtual

Icons

Lucide React

---

# Frontend Layers

```text
Presentation Layer
│
├── Layout Engine
├── Workspace Engine
├── Feature Modules
├── Shared Components
├── Design System
├── Providers
└── Infrastructure
```

---

# Folder Structure

```text
frontend/

app/
│
├── (auth)/
├── (workspace)/
├── dashboard/
├── projects/
├── marketplace/
├── settings/
└── api/

components/
│
├── ui/
├── workspace/
├── chat/
├── artifact/
├── terminal/
├── viewer/
├── inspector/
├── forms/
└── layout/

features/
│
├── auth/
├── chat/
├── workspace/
├── projects/
├── marketplace/
├── memory/
├── agents/
├── mcp/
├── deployment/
└── artifacts/

hooks/
providers/
services/
store/
types/
utils/
styles/
```

---

# Workspace Engine

The Workspace Engine manages:

- Dock Layout
- Split Views
- Floating Panels
- Panel Registry
- Active Project
- Active Conversation
- Theme
- Keyboard Shortcuts

```
Workspace
│
├── Sidebar
├── TopBar
├── MainPanel
├── Inspector
└── BottomDock
```

---

# Routing Strategy

Use Next.js App Router.

Example:

```text
/
├── login
├── register
├── workspace
│   ├── chat
│   ├── projects
│   ├── agents
│   ├── marketplace
│   ├── memory
│   └── deployments
├── settings
└── profile
```

---

# Feature-Based Architecture

Each feature owns its UI, hooks, API layer, and state.

Example:

```text
features/chat/

components/
hooks/
services/
types/
store/
utils/
tests/
README.md
```

Benefits:

- High cohesion
- Low coupling
- Easier testing
- Easier extraction

---

# Global State

Use Zustand only for client UI state.

Stores:

- Theme
- Layout
- Active Project
- Open Panels
- Notifications
- User Preferences

Avoid storing server data in Zustand.

---

# Server State

Use TanStack Query for:

- Conversations
- Projects
- Artifacts
- Marketplace
- Agents
- MCP Servers

Benefits:

- Caching
- Refetching
- Optimistic updates
- Background synchronization

---

# Component Architecture

```text
Page
│
├── Feature
│
├── Shared Component
│
└── UI Primitive
```

Never import Feature A directly into Feature B.

Communicate through services or shared abstractions.

---

# Design System

All UI components must be built on top of the shared design system.

Rules:

- No duplicate buttons
- No duplicate dialogs
- Shared spacing scale
- Shared typography
- Shared motion tokens

---

# Artifact Rendering

Every artifact type has a dedicated renderer.

```text
ArtifactRenderer
│
├── MarkdownViewer
├── CodeViewer
├── ImageViewer
├── VideoPlayer
├── AudioPlayer
├── PDFViewer
├── WebsitePreview
├── JSONTree
├── Spreadsheet
└── DownloadCard
```

The renderer selects the appropriate component automatically.

---

# Real-Time Communication

Preferred transports:

1. Server-Sent Events (SSE) for AI streaming
2. WebSockets for interactive sessions (terminal, collaboration)

The frontend should gracefully reconnect after transient failures.

---

# Error Handling

Global Error Boundary

↓

Feature Error Boundary

↓

Component Fallback

↓

User Notification

All unexpected errors should be logged with a request ID.

---

# Performance Strategy

Requirements:

- Route-level code splitting
- Lazy-loaded viewers
- Virtualized lists
- Memoized expensive components
- Image optimization
- Font optimization
- Suspense boundaries

Performance budget:

- Initial JS < 250 KB (target)
- First Contentful Paint < 2 s (fast connection)
- Interaction latency < 100 ms for UI operations

---

# Accessibility

Requirements:

- WCAG 2.2 AA
- Keyboard-first navigation
- Screen reader labels
- High contrast support (future)
- Reduced motion preference

---

# Security

Frontend responsibilities:

- Secure token storage strategy
- CSRF protection (where applicable)
- Content Security Policy awareness
- XSS-safe rendering
- File upload validation

Never expose secrets in client bundles.

---

# Testing Strategy

Unit Tests

- Components
- Hooks
- Utilities

Integration Tests

- Feature modules
- API interactions

End-to-End

- Authentication
- Chat
- Workspace
- Marketplace

Recommended tools:

- Vitest
- React Testing Library
- Playwright

---

# Deployment

Build pipeline:

Developer

↓

Pull Request

↓

Lint

↓

Tests

↓

Type Check

↓

Build

↓

Preview Deployment

↓

Production

---

# Future Enhancements

- Plugin UI SDK
- Desktop wrapper (Electron/Tauri)
- Offline workspace
- Collaborative editing
- AI-assisted UI customization
- Multi-window support

---

# Definition of Done

The Frontend Architecture is considered complete when:

- Every feature follows the documented folder structure.
- State ownership is clearly defined.
- Design System is the only source of UI primitives.
- Performance and accessibility goals are met.
- Real-time communication is reliable.
- The frontend can grow with new modules without structural redesign.