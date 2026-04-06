# Лабораторна 7 — Multi-Agent & Cron: Оркестрація

**Кроки репо:** `11-multi-agent-routing`, `12-cron-heartbeat`  
**Час:** ~1 година  
**Рівень:** Просунутий

---

## 🎯 Мета

Побудувати систему з кількох спеціалізованих агентів і запланованими задачами — фінальна архітектура курсу.

---

## 📖 Ключові концепції

- **RoutingTable** — правила маршрутизації повідомлень до агентів
- **AgentLoader** — динамічне завантаження агентів з `AGENT.md`
- **CronDef** — визначення розкладу в `CRON.md`
- **CronWorker** — фоновий воркер що запускає cron jobs
- **Agent dispatch** — агент делегує підзадачі іншому агенту

---

## ✅ Завдання

### 1. Multi-Agent Routing
```bash
cd build-your-own-openclaw/11-multi-agent-routing
uv run my-bot serve
```

Створіть два агенти в `default_workspace/agents/`:

**agents/main/AGENT.md** — загальний агент  
**agents/coder/AGENT.md** — агент для коду:
```markdown
---
name: coder
description: A specialized coding assistant
---
You are an expert Python developer. Help with code, debugging, and architecture.
```

Налаштуйте routing: як RoutingTable вирішує куди відправити повідомлення?

### 2. Cron Jobs
```bash
cd build-your-own-openclaw/12-cron-heartbeat
uv run my-bot serve
```

Через `cron-ops` skill створіть розклад:
- Щохвилинний звіт: "Кожну хвилину виводь поточний час"
- Одноразовий reminder через 5 хвилин

Знайдіть у коді `CronWorker` — як він перевіряє due jobs?

### 3. Підсумкова діаграма

Намалюйте повну архітектуру системи що ви побудували за 7 лабораторних:

```
[User] → [Channel] → [EventBus] → [Router] → [Agent A / Agent B]
                                      ↑              ↓
                               [CronWorker]    [Skills / Tools / Memory]
```

---

## 💬 Питання для обговорення

1. Як координуються агенти без центрального контролера?
2. Що таке «orchestrator mindset» і як він відрізняється від «user mindset»?
3. Яка різниця між cron heartbeat (tutorial) і production cron (OpenClaw)?

---

## 🎓 Підсумковий проєкт

Реалізуйте власного агента на базі pickle-bot з:
- 2+ custom skills
- 1 cron job  
- Multi-agent routing (2 агенти)
- Звіт: "Що я змінив і чому"

---

## 📎 Посилання
- [Крок 11](https://github.com/czl9707/build-your-own-openclaw/tree/main/11-multi-agent-routing)
- [Крок 12](https://github.com/czl9707/build-your-own-openclaw/tree/main/12-cron-heartbeat)
- [pickle-bot reference](https://github.com/czl9707/pickle-bot)
