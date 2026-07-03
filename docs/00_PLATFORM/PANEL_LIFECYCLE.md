# Panel Lifecycle

Version: 1.0

Status:
Implementation Specification

Priority:
P0 (Critical)

Owner:
Frontend Platform Team

Related Documents

- PANEL_ENGINE.md
- WINDOW_MANAGER.md
- WORKSPACE_ENGINE.md
- PLATFORM_ARCHITECTURE.md
- EVENT_BUS.md

---

# Executive Summary

Every visible element inside AI-OS is a Panel.

Examples

- Chat
- Terminal
- Image Viewer
- PDF Viewer
- Video Player
- MCP Inspector
- Agent Builder
- Workflow Builder
- Deployment Monitor
- Logs Viewer

Every panel follows one standard lifecycle.

No exceptions.

This guarantees:

- Predictable behavior
- Better performance
- Easier debugging
- Plugin compatibility
- Workspace persistence

---

# Design Goals

✓ One lifecycle

✓ Lazy loading

✓ State persistence

✓ Background execution

✓ Fast switching

✓ Crash recovery

✓ Plugin compatibility

✓ Low memory usage

---

# Panel State Machine

```text
                 Create
                    │
                    ▼
              Initializing
                    │
                    ▼
                Mounting
                    │
                    ▼
                 Rendered
                    │
        ┌───────────┼────────────┐
        ▼           ▼            ▼
     Focused    Background    Hidden
        │           │            │
        └───────────┼────────────┘
                    ▼
               Suspended
                    │
                    ▼
              Restoring
                    │
                    ▼
                Focused
                    │
                    ▼
                Destroyed
```

---

# Complete Lifecycle

```
Created

↓

Initializing

↓

Loading Data

↓

Mounting

↓

Rendering

↓

Ready

↓

Focused

↓

Background

↓

Hidden

↓

Suspended

↓

Restored

↓

Destroyed
```

---

# State Definitions

## Created

Panel object exists.

Nothing loaded.

Memory usage

Minimal.

---

## Initializing

Tasks

Register panel

Load configuration

Restore preferences

Assign ID

Connect Event Bus

---

## Loading

Resources loaded

Examples

API

Images

Markdown

Video Metadata

Conversation

Database

---

## Mounted

React component mounted.

DOM exists.

Listeners attached.

---

## Rendered

Visible on screen.

User interaction enabled.

Animations begin.

---

## Focused

Active panel.

Receives

Keyboard

Mouse

Clipboard

Shortcuts

Streaming Updates

Only one panel is focused.

---

## Background

Visible

Not active

Streaming optional

Heavy rendering paused

---

## Hidden

Panel exists

Not rendered

State preserved

Consumes minimal resources

---

## Suspended

Resources released.

Examples

Monaco disposed

Video paused

WebSocket disconnected

Terminal frozen

Memory snapshot stored.

---

## Restoring

Reload

State

↓

Connections

↓

Streaming

↓

UI

↓

Focused

---

## Destroyed

Everything removed.

Resources freed.

Events detached.

Memory reclaimed.

---

# Lifecycle Hooks

Each panel implements

```ts
interface PanelLifecycle{

onCreate()

onInitialize()

onLoad()

onMount()

onRender()

onFocus()

onBlur()

onHide()

onSuspend()

onRestore()

onDestroy()

}
```

---

# Resource Management

Allocated

↓

Tracked

↓

Released

Resources

Memory

Network

DOM

WebSocket

Timers

Workers

GPU

---

# Memory Strategy

Focused

100%

Background

40%

Hidden

10%

Suspended

Snapshot only

Destroyed

0%

---

# State Persistence

Persist

Scroll Position

Selection

Cursor

Zoom

Tabs

Filters

Sort Order

Panel Size

Custom Layout

---

# Restoration Example

```
Image Viewer

↓

Zoom = 180%

↓

Selected Tool = Crop

↓

Scroll Position

↓

Restore

↓

Exactly same state
```

---

# Crash Recovery

Unexpected Error

↓

Save Snapshot

↓

Destroy Component

↓

Restart Panel

↓

Restore Snapshot

↓

Notify User

No workspace restart required.

---

# Event Integration

Events

PanelCreated

PanelMounted

PanelFocused

PanelBlurred

PanelHidden

PanelSuspended

PanelRestored

PanelDestroyed

All events published through Event Bus.

---

# Plugin Panels

Every third-party panel follows the same lifecycle.

```ts
class MyPluginPanel{

onMount(){}

onFocus(){}

onDestroy(){}

}
```

The platform guarantees compatibility.

---

# Performance Strategy

Lazy Load

↓

Code Split

↓

Virtualization

↓

Memoization

↓

Resource Cleanup

↓

Suspension

↓

Garbage Collection

---

# Background Policies

Allowed

Receive Events

Cache Updates

State Sync

Not Allowed

Heavy Rendering

Video Playback

GPU Tasks

Expensive Animations

---

# Focus Manager

Only one panel

↓

Focused

Others

↓

Background

Keyboard shortcuts always target the focused panel.

---

# APIs

```ts
panel.create()

panel.mount()

panel.focus()

panel.blur()

panel.hide()

panel.suspend()

panel.restore()

panel.destroy()
```

---

# Folder Structure

```
panel/

lifecycle/

hooks/

manager/

state/

snapshot/

recovery/

events/

tests/
```

---

# Monitoring

Track

Mount Time

↓

Render Time

↓

Focus Changes

↓

Suspend Count

↓

Restore Time

↓

Memory Usage

↓

Crash Count

↓

Destroy Time

---

# Performance Targets

Create

<5 ms

Mount

<20 ms

Render

<50 ms

Suspend

<10 ms

Restore

<30 ms

Destroy

<10 ms

---

# Best Practices

✓ Never lose user state.

✓ Suspend instead of destroying.

✓ Free unused resources.

✓ Restore instantly.

✓ Publish lifecycle events.

✓ Keep hooks lightweight.

✓ Separate UI from business logic.

---

# Future

Shared Panels

↓

Collaborative Panels

↓

Remote Panels

↓

Cloud Workspace

↓

AI-managed Layout

↓

Multi-window Synchronization

---

# Definition of Done

The Panel Lifecycle is complete when

✓ Every panel follows the same lifecycle.

✓ State persistence works.

✓ Crash recovery restores user state.

✓ Resources are released correctly.

✓ Plugin panels integrate without custom code.

✓ Performance goals are met.

✓ Lifecycle events are observable.