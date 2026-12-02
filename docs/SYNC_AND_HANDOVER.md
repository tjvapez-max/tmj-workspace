# SYNC AND HANDOVER — How to Use This Repository

This document explains the day-to-day workflow for using tmj-workspace to maintain and resume your projects.

## Setup (One Time)

### 1. Clone the Repository

`ash
cd ~
git clone https://github.com/tjvapez-max/tmj-workspace.git
cd tmj-workspace
`

This creates a local copy of the authoritative repository.

### 2. Verify Structure

`ash
ls -la
`

You should see:
- README.md
- MASTER_REFERENCE.md
- PROJECT_RESUME_CARD.md
- docs/
- .github/agents/
- handovers/

## Day-to-Day Workflow

### Starting a New Session

**Step 1: Pull Latest from GitHub**

`ash
cd ~/tmj-workspace
git pull origin main
`

This brings any changes made in other sessions or by collaborators.

**Step 2: Check Current Project State**

`ash
cat handovers/CURRENT.md
`

This resume card tells you:
- What project you're working on
- Why it matters
- Where you left off
- What's blocking you
- What to do next

**Step 3: Resume Work**

Follow the "What do I do next?" section from your resume card. No guessing required.

### During a Session

**Work on your laptop normally.** Make changes to files, run tests, debug, whatever your project needs.

**Record your progress.**  As you complete tasks or discover important information, update handovers/CURRENT.md:

`markdown
## WHERE WAS I UP TO?

- [x] Fixed authentication issue in login form
- [x] Verified tests pass for new code paths
- Found database connection pooling issue (still investigating)
- Updated documentation for new agent behavior
`

### Ending a Session

**Step 1: Update Your Resume Card**

Fill in handovers/CURRENT.md completely:

1. **What is this?** — Make sure it's still accurate
2. **Why does it matter?** — Restate the goal
3. **Where was I up to?** — Describe exactly what you completed
4. **What's missing?** — List blockers and unanswered questions
5. **What do I do next?** — Describe the precise next step

**Example:**

`markdown
# PROJECT RESUME CARD — Focused Coding Agent

## WHAT IS THIS?

Migrate Focused Coding Agent to ~/.copilot/agents for use in Copilot CLI harness.

## WHY DOES IT MATTER?

Needed for workspace consistency. Currently scattered across VS Code profiles. 
Centralizing in .copilot lets it work across sessions without profile syncing.

## WHERE WAS I UP TO?

- Created focused-coding-agent/agent.md in ~/.copilot/agents
- Copied all prompt sections from VS Code source
- Verified YAML frontmatter is valid
- Agent loads in Copilot CLI without errors

## WHAT'S MISSING?

- Runtime test with actual coding task (blocked: no immediate task to test)
- Cleanup of VS Code source file (approval pending)

## WHAT DO I DO NEXT?

- Test agent with a small repository coding task
- If validation succeeds, remove VS Code source file
- Document the working agent in this repository
`

**Step 2: Commit Your Changes**

`ash
cd ~/tmj-workspace
git add .
git commit -m "Update: Focused Coding Agent migration complete, ready for validation"
git push origin main
`

**Use clear commit messages.** Include what changed and why:
- ✅ "Update: Focused Coding Agent migration complete, ready for validation"
- ✅ "Add: Architecture documentation for handover system"
- ❌ "update files"
- ❌ "changes"

**Step 3: Set Your Status**

If you're pausing the project, add a status to your resume card:

`markdown
**Last Updated:** December 2, 2026  
**Status:** Paused - awaiting test execution
`

This tells future-you (or collaborators) why the work stopped.

## Pulling Changes Between Sessions

If you work on multiple machines or collaborate:

`ash
cd ~/tmj-workspace
git pull origin main
`

This safely brings any changes made elsewhere. If there are conflicts, git will tell you.

## Creating New Project Resume Cards

For each new project, copy the template:

`ash
cp PROJECT_RESUME_CARD.md handovers/MY_PROJECT.md
`

Edit it with your project details:

`markdown
# PROJECT RESUME CARD — My New Project

## WHAT IS THIS?

[Description]

## WHY DOES IT MATTER?

[Context]

## WHERE WAS I UP TO?

[Progress]

## WHAT'S MISSING?

[Blockers]

## WHAT DO I DO NEXT?

[Next steps]
`

Then commit it:

`ash
git add handovers/MY_PROJECT.md
git commit -m "Add: New project resume card for My New Project"
git push origin main
`

## Common Git Commands

### See what changed locally (but not committed)

`ash
git status
`

### See all recent commits

`ash
git log --oneline
`

### Undo local changes to a file

`ash
git checkout filename
`

### View a previous version of a file

`ash
git show COMMIT_SHA:filename
`

## Troubleshooting

### "Git says there are conflicts"

If two changes happened to the same file in different sessions:

`ash
git status  # See which files have conflicts
`

Edit the conflicted files manually. They'll have markers like:

`
<<<<<<< HEAD
Your local change
=======
GitHub version
>>>>>>> origin/main
`

Keep the parts you want, remove the markers, then:

`ash
git add .
git commit -m "Merge: Resolved conflict in [filename]"
git push origin main
`

### "I forgot to pull before making changes"

No problem. Git will tell you that your local version conflicts with GitHub. Pull first:

`ash
git pull origin main
`

Resolve any conflicts (see above), then continue working.

### "I want to undo a commit I already pushed"

Don't panic. Git history is preserved. Contact your collaborators or document what happened:

`ash
git log --oneline  # Find the commit to undo
git revert COMMIT_SHA  # Create a new commit that undoes it
git push origin main
`

---

**Last Updated:** December 2, 2026  
**Authority:** Synchronization and handover workflow documentation
