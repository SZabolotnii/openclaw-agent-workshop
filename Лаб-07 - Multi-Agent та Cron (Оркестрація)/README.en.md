# Lab 7 — Multi-Agent & Cron: Orchestration

**Repo steps:** `11-multi-agent-routing`, `12-cron-heartbeat`  
**Duration:** ~1 hour  
**Level:** Advanced

---

## 🎯 Objective

Build a system of multiple specialized agents with scheduled tasks — the final architecture of the workshop.

---

## 📖 Key Concepts

- **RoutingTable** — message routing rules to agents
- **AgentLoader** — dynamic agent loading from `AGENT.md`
- **CronDef** — schedule definition in `CRON.md`
- **CronWorker** — background worker that runs cron jobs
- **Agent dispatch** — an agent delegates subtasks to another agent

---

## ✅ Tasks

### 1. Multi-Agent Routing
```bash
cd build-your-own-openclaw/11-multi-agent-routing
uv run my-bot serve
```

Create two agents in `default_workspace/agents/`:

**agents/coder/AGENT.md** — coding specialist:
```markdown
---
name: coder
description: A specialized coding assistant
---
You are an expert Python developer. Help with code, debugging, and architecture.
```

Explore routing: how does `RoutingTable` decide where to send a message?

### 2. Cron Jobs
```bash
cd build-your-own-openclaw/12-cron-heartbeat
uv run my-bot serve
```

Via `cron-ops` skill, create schedules:
- Minute-by-minute report: "Every minute, output the current time"
- One-time reminder in 5 minutes

Find `CronWorker` in the code — how does it check for due jobs?

### 3. Final Architecture Diagram

Draw the complete architecture of the system you built across all 7 labs:

```
[User] → [Channel] → [EventBus] → [Router] → [Agent A / Agent B]
                                      ↑              ↓
                               [CronWorker]    [Skills / Tools / Memory]
```

---

## 💬 Discussion Questions

1. How do agents coordinate without a central controller?
2. What is the "orchestrator mindset" and how does it differ from the "user mindset"?
3. What is the difference between the tutorial cron heartbeat and production OpenClaw cron?

---

## 🎓 Final Project

Implement your own agent based on the pickle-bot template with:
- 2+ custom skills
- 1 cron job
- Multi-agent routing (2 agents)
- Report: "What I changed and why"

---

## 📎 References
- [Step 11](https://github.com/czl9707/build-your-own-openclaw/tree/main/11-multi-agent-routing)
- [Step 12](https://github.com/czl9707/build-your-own-openclaw/tree/main/12-cron-heartbeat)
- [pickle-bot reference](https://github.com/czl9707/pickle-bot)
