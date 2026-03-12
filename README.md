# memex

> A terminal-native coding agent with persistent memory, resumable sessions, and scheduled jobs.

**One-sentence positioning:** A stateful coding agent runtime — Claude Code + memory + scheduled jobs + remote control.

---

## What Problem It Solves

Current coding agents are useful inside a session, but weak across time:

- They forget user preferences and project setup
- They don't proactively run recurring tasks
- They need the user to manually restart and restate context every session
- They have no stable task/job model

Memex solves this by adding persistent memory, resumable sessions, scheduled execution, and controlled autonomy.

---

## Core Features

| Feature | Description |
|---|---|
| Terminal execution | Real shell sessions via `node-pty`, not a simulation |
| Persistent memory | Three-bucket memory: profile, project, episodic |
| Resumable sessions | Pick up any task from where it left off |
| Scheduler | One-time, recurring, retry, and watch jobs |
| Multi-interface | CLI, Telegram, and web chat — all backed by one runtime |
| Approval gates | Sensitive actions require explicit user approval |

---

## Architecture

```
Client (CLI / Telegram / Web)
  ↓
API Layer (Fastify)
  ↓
Agent Runtime (task loop)
  ↓
Terminal Executor | Memory System | Scheduler
  ↓
Result → streamed back to client → summary stored in memory
```

### Agent Loop

1. Receive task
2. Build context: task state + project summary + retrieved memories
3. Model decides next action
4. Execute via Terminal Executor
5. Feed result back
6. Repeat until done / blocked / needs approval
7. Save summary to memory, mark task complete

---

## Memory Design

Memory is curated and small — not a transcript dump.

- **Profile memory** — user preferences, tool choices, approval preferences
- **Project memory** — stack, test commands, deploy commands, file structure
- **Episodic memory** — summaries of past tasks with timestamps and outcomes

Retrieval: filter by project → task type → recency/relevance. Inject a shortlist, not everything.

---

## Safety Model

| Class | Policy | Examples |
|---|---|---|
| Safe Read | Auto-allow | `ls`, `cat`, `git status`, reading logs |
| Safe Write | Allow in workspace | file edits, create branch, run tests |
| Sensitive | Require approval | `git push`, deploy, `rm`, env changes |
| Blocked | Never | Destructive system commands, secret exfiltration |

---

## Tech Stack

- **Backend:** Node.js + TypeScript
- **API:** Fastify
- **DB:** Postgres + Prisma
- **Queue/Scheduler:** BullMQ + Redis
- **Terminal:** node-pty
- **Web UI:** Next.js
- **Telegram:** Telegram Bot API

---

## Build Order

1. [Terminal Executor](../../issues/1)
2. [Task & Session State Machine](../../issues/2)
3. [Agent Runtime](../../issues/3)
4. [Structured Memory System](../../issues/4)
5. [Scheduler](../../issues/5)
6. [Interfaces: CLI + Telegram + Web](../../issues/6)

---

## MVP Scope

**In:**
- Accept tasks from CLI, Telegram, or web
- Execute work in a real terminal
- Save structured memory across sessions
- Resume task context
- Run scheduled/recurring jobs
- Approval gates for dangerous actions

**Out (for now):**
- Multi-agent orchestration
- Raw conversation storage as memory
- Autonomous internet crawling
- Complex browser automation
- Fully automatic deployments
