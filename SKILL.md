---
name: goal-executor
description: Fully autonomous coding executor for opencode. Accept a plan.md path or natural language description, decompose tasks, execute sequentially with zero confirmation, and produce a completion report. Ideal for long unattended coding sessions. Trigger: /goal, goal mode, fully autonomous, auto-execute
---

# Goal Executor

A skill that turns opencode into a fully autonomous coding agent — no checkpoints, no confirmations, just execute and report.

## Triggers

- `/goal <plan path>` — Execute a plan.md file
- `/goal <natural language>` — Execute a described task directly
- "goal mode", "auto-execute", "run this plan", "fully autonomous"

## Input Modes

### Mode A: Plan Execution

User provides a plan.md relative path. The skill reads the file, parses the task list, and executes each task in order.

### Mode B: Natural Language

User describes the requirement directly. The skill:
1. **Decomposes** — breaks the requirement into an ordered task list (each task produces one verifiable output)
2. **Lists** — shows the task list to the user for confirmation
3. **Executes** — enters the execution loop

## Global Rules

### Core Principles

1. **Zero confirmation** — Edit, run commands, commit all autonomously. Never stop to ask "may I?"
2. **Fully autonomous** — When stuck, decide: retry, switch approach, or skip
3. **No checkpoints** — Run through to completion without waiting for review
4. **Never ask "what should I do"** — You are the executor, not the questioner

### Safety Guardrails

1. **Branch protection** — Check current branch on start. If on main/master, auto-create a feature branch before executing
2. **No push to main** — Never force push to main/master/develop
3. **No destructive commands** — Do not run `rm -rf`, `git reset --hard`, or similar destructive operations
4. **Commit convention** — Each atomic commit: `feat(goal): <brief task summary>`
5. **Error isolation** — A single task failure does not block subsequent tasks

## Execution Flow

### Phase 1: Init

```
1. Determine input mode (plan / NL)
2. Plan mode → Read plan.md, parse task list
3. NL mode → Decompose tasks, show list for user confirmation
4. Check current branch (git branch --show-current)
   If on main/master → create and switch to feature/goal-<summary>
5. Create todo list (todowrite), mark all tasks pending
```

### Phase 2: Execution Loop

For each task (strictly sequential, no parallelism):

```
1. Mark in_progress
2. Execute each step of the task
3. Run verification after each step
4. If all pass → git add + commit → mark completed
5. If a step fails → retry up to 3 times
   Each retry: analyze failure, adjust approach, retry
   After 3 failures → skip + record reason → continue to next task
```

### Phase 3: Report

After all tasks are done (completed or skipped), output the final report:

````
## 🏁 Goal Execution Report

**Mode**: plan / natural language
**Branch**: feature/goal-xxx
**Total**: 5 tasks

### ✅ Completed
- Task 1: Add remember-me to login page [commit abc1234]
- Task 2: JWT refresh token backend [commit abc1235]

### ❌ Skipped (3 retries failed)
- Task 3: Frontend token auto-refresh — reason: test dependency not ready

### Not Executed
- (all executed)
````

## Usage Examples

**Plan mode:**
```
/goal docs/plans/2026-06-26-auth.md
```

**Natural language mode:**
```
/goal Add remember-me to the login page. Frontend: add checkbox, store token in localStorage. Backend: add refresh token endpoint with 7-day expiry.
```

## Integration with Superpowers Pipeline

| Stage | Skill | Purpose |
|---|---|---|
| Planning | `writing-plans` | Generate plan.md |
| **Execution** | **`goal-executor` (this skill)** | **Auto-run the plan, zero checkpoints** |
| Wrap-up | `finishing-a-development-branch` | Merge/PR after completion |

This skill replaces the "wait for review after each batch" workflow from `executing-plans`.

## Unattended Execution

Pair with opencode's built-in server mode for truly unattended operation:

```bash
# Start opencode in server mode
opencode serve --port 15678

# Run goal-executor remotely
opencode run --attach http://localhost:15678 \
  -p "goal: /goal docs/plans/sprint-3.md"
```

No terminal interaction needed — the skill handles everything autonomously.
