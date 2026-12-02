# TMJ.WBOX — Workspace Architecture & Continuity

**Authoritative source for workspace structure, project continuity templates, agent definitions, and synchronization procedures.**

## Core Principle

**One authoritative source. Controlled working copies. Traceable changes. Reliable handovers.**

- **GitHub** = authoritative versions (this repository)
- **Laptop** = working copies (synchronized via git pull)
- **Git history** = change record and audit trail
- **Resume card** = handover checkpoint at each pause point

## Purpose

Preserve work progress across sessions without losing history or context. Enable reliable handovers between sessions, devices, and collaborators.

## Quick Start

### Pull Latest to Your Laptop

```bash
cd ~/tmj-workspace
git pull origin main
```

### Create a Resume Card for Your Project

Copy PROJECT_RESUME_CARD.md and fill in the five sections:

1. **What is this?** — Project name and purpose
2. **Why does it matter?** — How it connects to your work
3. **Where was I up to?** — Last concrete things you did
4. **What's missing?** — Blockers and open questions
5. **What do I do next?** — Precise next actions

Save it in handovers/PROJECT_NAME.md.

### Sync Your Work Back

After making changes locally:

```bash
git add .
git commit -m "Describe your changes"
git push origin main
```

## Directory Structure

```
tmj-workspace/
├── README.md                 # This file
├── MASTER_REFERENCE.md       # Architecture and governing principles
├── PROJECT_RESUME_CARD.md    # Template for project continuity
├── .github/
│   └── agents/
│       └── focused-coding-agent/
│           └── agent.md      # Focused Coding Agent definition
├── docs/
│   ├── ARCHITECTURE.md       # Detailed system design
│   └── SYNC_AND_HANDOVER.md  # Synchronization workflow
└── handovers/
    └── CURRENT.md            # Latest project state and next actions
```

## Files in This Repository

| File | Purpose |
|------|---------|
| \MASTER_REFERENCE.md\ | Governing principles and architecture |
| \PROJECT_RESUME_CARD.md\ | Template for project handovers |
| \.github/agents/focused-coding-agent/agent.md\ | Focused Coding Agent definition |
| \docs/ARCHITECTURE.md\ | Detailed system design |
| \docs/SYNC_AND_HANDOVER.md\ | Synchronization and handover workflow |
| \handovers/CURRENT.md\ | Active project state and next steps |

## Next Steps

1. **Read** \MASTER_REFERENCE.md\ to understand the architecture
2. **Read** \docs/SYNC_AND_HANDOVER.md\ to learn synchronization workflow
3. **Copy** \PROJECT_RESUME_CARD.md\ for each new project
4. **Record** your current project state in \handovers/CURRENT.md\

---

**Authority:** Authoritative source for TMJ.WBOX workspace structure
