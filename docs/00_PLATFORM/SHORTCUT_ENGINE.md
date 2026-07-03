# Shortcut Engine

Version: 1.0

Status:
Implementation Specification

Priority:
P0 (Critical)

Owner:
Frontend Platform Team

Related Documents

- WORKSPACE_ENGINE.md
- COMMAND_SYSTEM.md
- PANEL_ENGINE.md
- WINDOW_MANAGER.md
- PLATFORM_ARCHITECTURE.md

---

# Executive Summary

The Shortcut Engine provides a unified keyboard interaction system for AI-OS.

Every shortcut, command, panel action, workflow trigger, and plugin action is managed through this engine.

The objective is to make AI-OS feel like professional desktop software such as:

- VS Code
- Cursor
- JetBrains IDEs
- Figma
- Raycast
- Obsidian

---

# Goals

✓ Keyboard First

✓ Context Aware

✓ User Configurable

✓ Plugin Extensible

✓ Cross Platform

✓ Accessible

✓ Conflict Detection

✓ Runtime Registration

---

# Philosophy

Everything executable should be accessible through a keyboard shortcut.

Examples

```
Open Chat

Open Terminal

Search Files

Open Marketplace

Split Editor

Deploy Project

Run Workflow

Open Memory

Execute MCP Tool

Open Artifact
```

No mouse should be required.

---

# Architecture

```
Keyboard

↓

Shortcut Listener

↓

Shortcut Engine

↓

Context Resolver

↓

Command Dispatcher

↓

Command Bus

↓

Application
```

---

# Components

```
Shortcut Engine

│

├── Listener

├── Parser

├── Context Resolver

├── Keymap Loader

├── Conflict Resolver

├── Registry

├── Dispatcher

├── Recorder

└── Settings
```

---

# Shortcut Object

```ts
interface Shortcut{

id:string

name:string

keys:string[]

command:string

context:string

enabled:boolean

priority:number

source:"system"|"plugin"|"user"

}
```

---

# Shortcut Categories

Workspace

Panels

Navigation

Editor

Chat

Terminal

Marketplace

Artifacts

Runtime

Deployments

Debugging

Search

Window

Plugins

---

# Example Shortcuts

Workspace

```
Ctrl + N

New Workspace
```

---

Search

```
Ctrl + P

Quick Open
```

---

Command Palette

```
Ctrl + Shift + P
```

---

Terminal

```
Ctrl + `
```

---

Split Editor

```
Ctrl + \
```

---

Close Panel

```
Ctrl + W
```

---

Settings

```
Ctrl + ,
```

---

# Multi-Key Chords

Supported

```
Ctrl + K

Ctrl + S
```

Workflow

```
Press Ctrl + K

↓

Wait 1 second

↓

Press Ctrl + S

↓

Open Shortcut Settings
```

---

# Context Awareness

Shortcuts behave differently depending on focus.

Example

Chat Focused

```
Enter

↓

Send Message
```

Editor Focused

```
Enter

↓

New Line
```

Terminal Focused

```
Enter

↓

Execute Command
```

---

# Keymaps

Supported

VS Code

Cursor

JetBrains

Emacs

Vim

Default

Users may switch keymaps globally.

---

# User Customization

Users can

Assign

Remove

Replace

Disable

Reset

Import

Export

All shortcuts.

---

# Plugin Registration

Plugins may register shortcuts.

```ts
registerShortcut({

id:"docker.build",

keys:["Ctrl","Shift","B"],

command:"docker.build"

})
```

---

# Conflict Detection

When duplicate shortcuts exist

```
New Shortcut

↓

Existing Shortcut?

↓

Yes

↓

Warn User

↓

Choose Action

Replace

Cancel

Keep Both
```

---

# Accessibility

Supports

Sticky Keys

Screen Readers

High Contrast

Alternative Keybindings

Reduced Motion

One-Hand Mode (future)

---

# Runtime Registration

Modules can dynamically add shortcuts.

Example

```
Workflow Builder Opened

↓

Register Workflow Shortcuts

↓

Workflow Closed

↓

Remove Shortcuts
```

---

# Shortcut Settings

Each shortcut stores

Name

Command

Keys

Category

Source

Description

Enabled

Context

Priority

---

# APIs

```ts
shortcut.register()

shortcut.unregister()

shortcut.execute()

shortcut.disable()

shortcut.enable()

shortcut.export()

shortcut.import()

shortcut.reset()
```

---

# Events

ShortcutRegistered

ShortcutExecuted

ShortcutConflict

ShortcutDisabled

ShortcutEnabled

ShortcutUpdated

---

# Folder Structure

```
shortcuts/

engine/

parser/

listener/

registry/

keymaps/

settings/

conflicts/

events/

tests/
```

---

# Performance Goals

Key Detection

<1 ms

Command Dispatch

<5 ms

Conflict Check

<2 ms

Shortcut Registration

<2 ms

---

# Best Practices

✓ Keep shortcuts consistent.

✓ Prefer industry-standard bindings.

✓ Allow user overrides.

✓ Avoid duplicate bindings.

✓ Register shortcuts lazily.

✓ Respect focused context.

✓ Provide discoverability through Command Palette.

---

# Future

Voice Commands

↓

Gesture Shortcuts

↓

AI-generated Keymaps

↓

Adaptive Shortcuts

↓

Workspace-specific Shortcuts

↓

Cloud-synced Keybindings

---

# Definition of Done

The Shortcut Engine is complete when

✓ Keyboard-first navigation works.

✓ Context-aware shortcuts function correctly.

✓ Users can customize keybindings.

✓ Plugins can register shortcuts.

✓ Conflict detection prevents duplicate bindings.

✓ Performance targets are achieved.