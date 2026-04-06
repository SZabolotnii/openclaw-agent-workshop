# Lab 3 — Skills: Modular Capabilities

**Repo step:** `02-skills`  
**Duration:** ~1 hour  
**Level:** Intermediate

---

## 🎯 Objective

Understand the Skills mechanism — lazily-loaded instructions that transform a general agent into a specialist.

---

## 📖 Key Concepts

- **SKILL.md** — frontmatter (name, description) + body (instructions)
- **Lazy loading** — a skill is loaded only when needed
- **Progressive disclosure**: metadata (always) → body (on trigger) → resources (on demand)
- **Two approaches:** skill tool (tutorial) vs system prompt injection (production OpenClaw)

---

## ✅ Tasks

### 1. Explore existing skills
```bash
cd build-your-own-openclaw/02-skills
uv run my-bot chat
```
- "What skills do you have available?" — how does the agent respond?
- Activate `skill-creator`: "Create a skill to tell jokes"
- Find in `default_workspace/skills/` how existing skills are structured

### 2. Compare approaches

Find in `src/mybot/tools/skill_tool.py`:
- How are skills passed via XML in the tool description?
- How does this differ from system prompt injection?

| Parameter | Tool approach (tutorial) | System prompt (OpenClaw) |
|-----------|--------------------------|--------------------------|
| Discovery | XML in tool description | Injected into system prompt |
| Loading | Tool call | `read` tool |
| Overhead | Extra tool slot | Extra prompt tokens |

### 3. Create your own skill

Create `default_workspace/skills/weather-stub/SKILL.md`:
```markdown
---
name: weather-stub
description: Get weather information for a city. Use when user asks about weather, temperature, or forecast.
---

# Weather Stub

Demo skill. For real weather data, use wttr.in:

```bash
curl wttr.in/{city}?format=3
```

Respond with the city name and note this is a demo.
```

Test: "What's the weather in London?"

---

## 💬 Discussion Questions

1. Why is the `description` in the frontmatter more important than the body?
2. When should you move instructions to `references/` instead of the body?
3. How do skills scale from 5 to 50? What changes?

---

## 📎 References
- [Step 02 code](https://github.com/czl9707/build-your-own-openclaw/tree/main/02-skills)
- [OpenClaw skills spec](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
