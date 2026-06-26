# opencode-goal-executor 🎯

**Fully autonomous coding executor for [opencode](https://opencode.ai).**

Turn your AI coding agent into a self-driving developer — feed it a plan or a natural language goal, and it executes every task sequentially with zero confirmations, handling errors and retries autonomously.

[![opencode](https://img.shields.io/badge/opencode-v1.17%2B-blue?style=flat-square)](https://opencode.ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](https://github.com/TaliesinYang/opencode-goal-executor/pulls)

---

## Why?

Standard opencode workflows require frequent confirmation prompts. For large tasks like "refactor the auth module" or "implement sprint 3", constant back-and-forth kills flow.  

**Goal Executor** changes that: describe what you want once, and let the agent run autonomously — just like `make`, but for code.

## How It Works

```
You: /goal Add remember-me to the login page, refresh token backend...
                │
                ▼
     ┌──────────────────────┐
     │ 1. Decompose          │  ← breaks goal into ordered tasks
     │ 2. Show task list     │  ← you confirm once
     │ 3. Execute loop       │  ← sequential, no confirmations
     │    ├── retry ×3 on fail
     │    └── skip + continue
     │ 4. Final report       │  ← what passed, what failed, commits
     └──────────────────────┘
```

## Installation

```bash
# Clone the repo
git clone https://github.com/TaliesinYang/opencode-goal-executor.git ~/.agents/skills/goal-executor

# Or copy the skill file directly
mkdir -p ~/.agents/skills/goal-executor
cp SKILL.md ~/.agents/skills/goal-executor/
```

Ensure your `opencode.json` or `~/.config/opencode/opencode.json` includes the skills path:

```json
{
  "skills": {
    "paths": ["~/.agents/skills"]
  }
}
```

## Usage

### Plan Mode — best for pre-written specs

Create a `plan.md` first (use the `writing-plans` skill), then:

```
/goal docs/plans/sprint-3.md
```

### Natural Language Mode — best for quick tasks

```
/goal Add a dark mode toggle to the settings page.
  Frontend: toggle switch in Settings panel, persist preference to localStorage.
  Backend: add a user preference API endpoint (PATCH /api/user/preferences).
```

## What Makes It Different

| Feature | Normal opencode | Goal Executor |
|---|---|---|
| Confirmation per step | ✅ Yes | ❌ Zero |
| Auto branch protection | ❌ No | ✅ Creates feature branch |
| Error handling | Stops & asks | Retry ×3 → skip |
| Final report | Manual | ✅ Auto-generated |
| Unattended mode | ❌ No | ✅ Works with `opencode serve` |

## Example Output

```
## 🏁 Goal Execution Report

**Mode**: plan
**Branch**: feature/goal-auth-refactor
**Total**: 3 tasks

### ✅ Completed
- Task 1: Add remember-me checkbox to login form [commit a1b2c3d]
- Task 2: Implement refresh token endpoint [commit e4f5g6h]

### ❌ Skipped (3 retries failed)
- Task 3: Frontend auto-refresh interceptor — reason: test mock server unavailable

### Not Executed
- (all executed)
```

## Unattended Mode

Pair with opencode's built-in server for hands-free execution:

```bash
# Terminal 1: start server
opencode serve --port 15678

# Terminal 2 (or cron): fire and forget
opencode run --attach http://localhost:15678 \
  -p "goal: /goal docs/plans/overnight-refactor.md"
```

## Pipeline Integration

```
writing-plans ──→ goal-executor ──→ finishing-a-development-branch
 (plan ahead)     (auto execute)     (merge/PR)
```

## Safety

Goal Executor is autonomous **by design**, but it respects hard guardrails:

- ✅ Auto-creates feature branches — never works on main/master
- ✅ Atomic commits with descriptive messages
- ✅ Each task is isolated — a failure won't cascade
- ✅ Retry limit (3×) prevents infinite loops
- No `rm -rf`, no `git reset --hard`, no force push

## Requirements

- opencode v1.17+ (for `todowrite` and subagent support)

## Contributing

PRs welcome! This is a community skill — if you have ideas for improvements, error recovery strategies, or new input modes, open an issue or send a PR.

## License

MIT
