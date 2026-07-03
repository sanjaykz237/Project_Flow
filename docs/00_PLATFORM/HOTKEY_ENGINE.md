# Hotkey Engine

Version: 2.0

Status:
Core Platform Specification

Priority:
P0 (Critical)

Owner:
Frontend Platform Team

Reviewers:
UX Team
Accessibility Team

Related Documents

- SHORTCUT_ENGINE.md
- COMMAND_SYSTEM.md
- PANEL_ENGINE.md
- WINDOW_MANAGER.md
- THEME_ENGINE.md

---

# Executive Summary

The Hotkey Engine converts keyboard input into platform actions.

Unlike the Shortcut Engine, which manages user-visible shortcuts and commands, the Hotkey Engine is responsible for the low-level keyboard processing pipeline.

It handles:

- Keyboard Events
- Key Mapping
- Key Chords
- Key Sequences
- Context Resolution
- Shortcut Dispatch
- Conflict Resolution
- Input Priority
- Reserved System Keys

The Hotkey Engine is the first layer between the browser and AI-OS.

---

# Architecture

```
Keyboard

↓

Browser Event

↓

Hotkey Listener

↓

Key Parser

↓

Normalizer

↓

Context Resolver

↓

Conflict Resolver

↓

Shortcut Engine

↓

Command System

↓

Application
```

---

# Responsibilities

The Hotkey Engine is responsible for

- Listening to keyboard events
- Normalizing keys
- Detecting modifier combinations
- Detecting multi-key sequences
- Preventing duplicate execution
- Managing key repeat
- Ignoring blocked contexts
- Dispatching actions

---

# Event Pipeline

```
keydown

↓

Normalize

↓

Identify Context

↓

Build Key Combination

↓

Find Matching Hotkey

↓

Permission Check

↓

Dispatch

↓

Prevent Default

↓

Log Analytics
```

---

# Keyboard Events

Supported Events

```
keydown

keyup

keypress (legacy compatibility)

compositionstart

compositionend

beforeinput

input
```

IME support is mandatory.

---

# Supported Modifiers

```
Ctrl

Shift

Alt

Meta

Fn (future)

CapsLock

NumLock
```

---

# Key Combination

Examples

```
Ctrl + S

Ctrl + Shift + P

Alt + Enter

Ctrl + K Ctrl + C

Ctrl + K Ctrl + U
```

---

# Chord Detection

Workflow

```
Ctrl + K

↓

Store Pending State

↓

Start Timer

↓

Next Key

↓

Execute

↓

Clear State
```

Default timeout

```
1000 ms
```

Configurable.

---

# Key Normalization

Platform differences

Windows

```
Ctrl
```

macOS

```
Command
```

Linux

```
Ctrl
```

Internally normalized

```
PrimaryModifier
```

---

# Reserved Keys

The engine cannot override browser/system shortcuts unless explicitly supported.

Examples

```
Alt + Tab

Ctrl + Alt + Delete

Cmd + Space

F12

Print Screen
```

---

# Context Resolution

Priority

```
Modal

↓

Command Palette

↓

Focused Panel

↓

Workspace

↓

Global
```

Only the highest-priority context receives the event.

---

# Input Blocking

Hotkeys are ignored when typing into

- Password fields
- Text editors (unless registered)
- Search boxes
- Terminal sessions (configurable)
- Embedded iframes

---

# Conflict Resolution

Priority Order

```
System

↓

Workspace

↓

Plugin

↓

User
```

If multiple hotkeys match

↓

Highest priority wins.

---

# Repeat Handling

Supports

Single Press

↓

Key Hold

↓

Auto Repeat

↓

Repeat Delay

↓

Repeat Rate

---

# Accessibility

Supports

Sticky Keys

Filter Keys

Slow Keys

IME

Screen Readers

Alternative Layouts

---

# Security

Rules

✓ Never capture passwords.

✓ Ignore secure input fields.

✓ Validate plugin registrations.

✓ Restrict global listeners.

✓ Prevent keylogging behavior.

---

# APIs

```ts
hotkey.register()

hotkey.unregister()

hotkey.enable()

hotkey.disable()

hotkey.dispatch()

hotkey.normalize()

hotkey.reset()
```

---

# Events

HotkeyPressed

HotkeyReleased

HotkeyExecuted

HotkeyConflict

HotkeyIgnored

HotkeyBlocked

---

# Performance Goals

Key Detection

<0.5 ms

Normalization

<0.2 ms

Context Resolution

<1 ms

Dispatch

<2 ms

Total Processing

<5 ms

---

# Folder Structure

```
hotkeys/

listener/

parser/

normalizer/

dispatcher/

contexts/

registry/

analytics/

tests/
```

---

# Best Practices

✓ Normalize keys before matching.

✓ Support multiple operating systems.

✓ Respect accessibility features.

✓ Never block browser behavior unnecessarily.

✓ Separate parsing from execution.

✓ Support future input devices.

---

# Future

Voice Shortcuts

↓

Gesture Recognition

↓

Gamepad Support

↓

MIDI Controllers

↓

Eye Tracking

↓

Brain-Computer Interface

---

# Definition of Done

The Hotkey Engine is complete when

✓ Keyboard events are normalized.

✓ Multi-key chords work.

✓ Context resolution is correct.

✓ Accessibility is supported.

✓ Cross-platform behavior is consistent.

✓ Performance targets are met.