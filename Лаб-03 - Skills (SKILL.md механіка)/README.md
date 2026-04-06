# Лабораторна 3 — Skills: Модульні можливості

**Крок репо:** `02-skills`  
**Час:** ~1 година  
**Рівень:** Середній

---

## 🎯 Мета

Зрозуміти механізм Skills — ліниво завантажуваних інструкцій, що перетворюють загального агента на спеціаліста.

---

## 📖 Ключові концепції

- **SKILL.md** — frontmatter (name, description) + body (інструкції)
- **Lazy loading** — skill завантажується лише коли потрібен
- **Progressive disclosure**: metadata (завжди) → body (при тригері) → resources (на запит)
- **Два підходи:** skill tool (tutorial) vs system prompt injection (production OpenClaw)

---

## ✅ Завдання

### 1. Дослідження існуючих skills
```bash
cd build-your-own-openclaw/02-skills
uv run my-bot chat
```

- "What skills do you have available?" — як агент відповідає?
- Активуйте `skill-creator`: "Create a skill to tell jokes"
- Знайдіть у `default_workspace/skills/` як влаштовані існуючі skills

### 2. Порівняння підходів

Знайдіть у `src/mybot/tools/skill_tool.py`:
- Як skills передаються через XML в description tool?
- Чим це відрізняється від system prompt injection?

| Параметр | Tool підхід (tutorial) | System prompt (OpenClaw) |
|----------|----------------------|--------------------------|
| Discovery | XML в tool description | Inject в system prompt |
| Loading | Tool call | `read` tool |
| Overhead | Extra tool slot | Extra prompt tokens |

### 3. Створення власного skill

Створіть `default_workspace/skills/weather-stub/SKILL.md`:

```markdown
---
name: weather-stub
description: Get weather information for a city. Use when user asks about weather, temperature, or forecast.
---

# Weather Stub

This is a demo skill. For real weather data, use wttr.in:

```bash
curl wttr.in/{city}?format=3
```

Respond with the city name and note that this is a demo implementation.
```

Перевірте: "What's the weather in Kyiv?"

---

## 💬 Питання для обговорення

1. Чому `description` у frontmatter важливіший за body?
2. Коли варто виносити інструкції в `references/` замість body?
3. Як skills масштабуються з 5 до 50 штук? Що змінюється?

---

## 📎 Посилання

- [Код кроку 02](https://github.com/czl9707/build-your-own-openclaw/tree/main/02-skills)
- [OpenClaw skills spec](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
