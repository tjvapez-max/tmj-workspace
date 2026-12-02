# MASTER REFERENCE — TMJ.WBOX Architecture

## Governing Principle

**One authoritative source. Controlled working copies. Traceable changes. Reliable handovers.**

This principle ensures that work can be resumed at any point without losing history, context, or progress.

## System Components

### 1. Authoritative Source (GitHub)

This repository (	mj-workspace) holds:
- Project continuity templates
- Agent definitions
- System documentation
- Synchronization procedures

**GitHub is the source of truth.** It is never updated blindly; every change is a deliberate commit with a clear message.

### 2. Working Copies (Your Laptop)

Your laptop holds synchronized copies of:
- Project resume cards
- Agent definitions
- Handover records
- Current project state

**Work happens on your laptop.** Changes are committed back to GitHub deliberately, using git push.

### 3. Git History

Every commit to GitHub records:
- What changed
- When it changed
- Why it changed (commit message)
- Who changed it

**Git history is your audit trail.** It allows you to understand work progression and recover from mistakes.

### 4. Resume Card

The five-box PROJECT_RESUME_CARD captures:
1. **What is this?** — Project name and purpose
2. **Why does it matter?** — How it connects to your work
3. **Where was I up to?** — Last concrete things you did
4. **What's missing?** — Blockers and open questions
5. **What do I do next?** — Precise next actions

**The resume card is your handover checkpoint.** When you stop work, fill it in. When you resume, read it first.

## Workflow: Synchronization and Handover

### Pulling (Getting Latest from GitHub)

`ash
cd ~/tmj-workspace
git pull origin main
`

This brings the latest versions of all files from the authoritative source to your laptop.

### Working Locally

- Make changes to files on your laptop
- Create or update resume cards in handovers/
- Record your project state in handovers/CURRENT.md

### Committing Back to GitHub

`ash
git add .
git commit -m "Brief description of what changed and why"
git push origin main
`

This records your changes in git history and updates the authoritative source.

## File Organization

`
tmj-workspace/
├── README.md                           # This repository's purpose and quick start
├── MASTER_REFERENCE.md                 # This file (governing principles)
├── PROJECT_RESUME_CARD.md              # Template for project handovers
├── .github/
│   └── agents/
│       └── focused-coding-agent/
│           └── agent.md                # Focused Coding Agent definition
├── docs/
│   ├── ARCHITECTURE.md                 # Detailed system design and principles
│   └── SYNC_AND_HANDOVER.md            # How to use this repository day-to-day
└── handovers/
    ├── CURRENT.md                      # Your current project state
    └── [PROJECT_NAME].md               # Resume cards for each project
`

## Key Principle: Deliberate Synchronization

This system does not assume automatic cloud sync. Instead:

1. **You decide when to pull** from GitHub to your laptop
2. **You decide when to push** changes back to GitHub
3. **You record your state** in resume cards before stopping work
4. **You read your state** in resume cards before resuming work

This gives you full control and ensures no work is lost due to sync conflicts or forgotten context.

## Connection to TMJ.WBOX Architecture

This repository implements the **HANDSHAKE** layer of the larger TMJ.WBOX framework:

- **TMJ FOUNDATION** — Principles and original source material
- **LOCAL WORKSPACE** — Projects, coding agents, resume cards (on your laptop)
- **HANDSHAKE** — Controlled file transfer, versioning, validation (this repository)
- **SHARED REPOSITORY** — Portable, version-controlled project material
- **RESUME ANYWHERE** — Continue from the last recorded project state

---

**Last Updated:** December 2, 2026  
**Status:** Authoritative
