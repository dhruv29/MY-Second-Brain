# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is a **Second Brain workshop starter kit** — a collection of Claude Code custom commands and skills for building a personalized AI second brain. There is no application code here yet; the repo provides the scaffolding to generate and then build a personalized second brain system.

## Custom Commands

Located in `.claude/commands/`:

| Command | Purpose |
|---------|---------|
| `/init-project` | Set up a new second brain project (env, deps, DB, migrations, dev server) |
| `/commit` | Create an atomic git commit with conventional commit format |
| `/create-prd` | Generate a Product Requirements Document from conversation context |
| `/core_piv_loop/prime` | Load project context by analyzing structure and recent git history |
| `/core_piv_loop/prime-tools` | Load agent tool docstring patterns from Module 3 for tool development |
| `/core_piv_loop/plan-feature` | Plan a feature before implementing |
| `/core_piv_loop/execute` | Execute a planned feature |
| `/github_bug_fix/rca` | Root cause analysis for a GitHub issue |
| `/github_bug_fix/implement-fix` | Implement a fix after RCA |
| `/validation/validate` | Run full validation: pytest, mypy, pyright, ruff, and local server smoke test |
| `/validation/code-review` | Technical code review on recently changed files (pre-commit) |
| `/validation/code-review-fix` | Apply fixes identified by code-review |
| `/validation/system-review` | Analyze implementation against plan for process improvements |
| `/validation/execution-report` | Generate a report of execution results |
| `/content-ideation/*` | Generate content ideas for LinkedIn, YouTube, X, or Shorts |

## Key Skill

`.claude/skills/create-second-brain-prd/` — The primary skill in this repo.

**The requirements file is pre-filled** at `.claude/skills/create-second-brain-prd/my-second-brain-requirements.md` with Dhruv's configuration (Gmail, Google Calendar, Slack, GitHub, Google Drive, Obsidian; Advisor proactivity level; macOS + Local + VPS; vault name: `MyMemory`).

**To generate the PRD:**
```
/create-second-brain-prd .claude/skills/create-second-brain-prd/my-second-brain-requirements.md
```

The skill reads `.claude/skills/create-second-brain-prd/references/architecture-reference.md` as its blueprint and researches all selected platforms before writing the PRD.

The skill generates a phased PRD at `.agent/plans/second-brain-prd.md` covering: Foundation → Hooks → Memory Search (RAG) → Integrations → Skills → Proactive Systems (Heartbeat + Reflection) → Chat Interface → Security Hardening → Deployment.

## PRD Generation — Key Design Decisions

When the `create-second-brain-prd` skill runs, it **must research** every platform/tool in the requirements before writing the PRD. Do not assume SDK knowledge — research auth patterns, rate limits, and pagination for each selected integration.

Critical architecture components the PRD always includes:
- **BOOTSTRAP.md**: First-run onboarding script, deleted after completion
- **memory_flush.py**: Background Agent SDK script (no tools, pure reasoning) for intelligent session summarization — spawned by PreCompact and SessionEnd hooks
- **Hook recursion prevention**: All Agent SDK sessions set `CLAUDE_INVOKED_BY` env var; hooks skip if set
- **shared.py**: Cross-platform file locking, retry with backoff, atomic state writes
- **State diffing**: `build_snapshot()` / `diff_snapshot()` in the heartbeat to prevent notification fatigue
- **Pre-flight guardrail agent**: Semantic injection check before the main heartbeat agent processes external data
- **block-secrets.py hook**: Blocks LLM access to .env files and credential files
- **concat-both git merge driver**: Required for vault sync on Local + VPS deployments to avoid daily log conflicts

## Validation Commands (for generated projects)

Once a second brain project is built using `/init-project`, these commands apply:

```bash
uv run pytest -v              # Run tests (expect ~34 tests)
uv run mypy app/              # Type check
uv run pyright app/           # Type check (second pass)
uv run ruff check .           # Lint
uv run uvicorn app.main:app --reload --port 8123  # Dev server
```

The `/validation/validate` command runs all of the above automatically and produces a health report.

## Completed Phases
- Phase 1: Foundation — vault seeded, memory files created, 8 wiki stubs, BOOTSTRAP ready (2026-04-19)

## Build Commands
```bash
# Validate vault structure
find MyMemory/ -type f -name "*.md" | sort

# Check wiki index is up to date
cat MyMemory/Memory/wiki/index.md

# View wiki log
cat MyMemory/Memory/wiki/log.md
```
