# ARCHITECTURE — TMJ.WBOX Workspace System

## Overview

The TMJ.WBOX system is designed to preserve work progress across sessions without losing history or context.

It operates on a simple principle: **One authoritative source. Controlled working copies. Traceable changes. Reliable handovers.**

## Three Distinct Locations

### 1. GitHub Repository (Authoritative Source)

**Location:** https://github.com/tjvapez-max/tmj-workspace

**Holds:**
- Project continuity templates
- Agent definitions
- System documentation
- Synchronization procedures
- Complete git history of all changes

**Authority:** This is the source of truth. Everything else is a copy.

### 2. Your Laptop (Working Copies)

**Location:** ~/tmj-workspace

**Holds:**
- Synchronized copies of all repository files
- Current project work and progress
- Resume cards for active and paused projects
- Local changes (before they're committed to GitHub)

**How it works:** You pull latest from GitHub, work locally, commit changes back to GitHub.

### 3. VS Code Profile & Local Folders

**Locations:**
- ~/.copilot/agents/ — User-scoped agent definitions
- ~/.copilot/PROJECT_RESUME_CARD.md — Template (working copy)
- Workspace-level .github/agents/ — Shared agent definitions

**How it works:** These are working copies that may be used by VS Code and other tools, but are not synced to GitHub automatically.

## Why This Matters

If you stop work at any point:
1. **GitHub holds the authoritative record** — No work is lost due to local disk failure
2. **Your resume card records where you stopped** — You don't have to reconstruct context
3. **Git history records what changed** — You can understand your progression and undo mistakes
4. **Your next session starts with a resume card** — You know exactly what to do next

## Connection to Larger Architecture

The tmj-workspace repository implements the **HANDSHAKE** layer of the larger TMJ framework:

`
FOUNDATION (Principles, source material)
    ↓
LOCAL WORKSPACE (Projects, agents, resume cards)
    ↓
HANDSHAKE (GitHub repository, controlled sync)
    ↓
SHARED REPOSITORY (Portable, version-controlled files)
    ↓
RESUME ANYWHERE (Continue from recorded state)
`

Each layer builds on the layer below. The HANDSHAKE layer ensures that work recorded in the LOCAL WORKSPACE can be reliably pulled into the SHARED REPOSITORY and resumed elsewhere.

---

**Last Updated:** December 2, 2026
