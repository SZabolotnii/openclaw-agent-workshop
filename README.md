# OpenClaw Agent Workshop 🦞🤖

[![База](https://img.shields.io/badge/База-build--your--own--openclaw-orange)](https://github.com/czl9707/build-your-own-openclaw)
[![Мова](https://img.shields.io/badge/Мова-Українська-blue)](#)
[![🇬🇧 EN](https://img.shields.io/badge/🇬🇧%20EN-README.en.md-lightgrey)](README.en.md)
[![Ліцензія](https://img.shields.io/badge/Ліцензія-MIT-green)](LICENSE)

Практичний курс з побудови AI-агентів з нуля на базі архітектури [OpenClaw](https://github.com/openclaw/openclaw).

**7 лабораторних робіт** — від простого chat loop до мультиагентної оркестрації.

---

## 🎯 Концепція курсу

Більшість курсів з AI показують *як використовувати* агентів. Цей курс показує *як вони влаштовані* зсередини.

Кожна лабораторна додає один новий шар складності — так само, як будується реальна production-система:

```
chat-loop → tools → skills → persistence → compaction → channels → multi-agent
```

Після завершення курсу ви **думатимете як оркестратор**, а не як користувач моделі.

---

## 🛠️ Підготовка середовища

### Вимоги
- Python 3.10+
- [uv](https://docs.astral.sh/uv/) (рекомендовано) або pip
- API ключ: OpenAI / Anthropic / будь-який [LiteLLM-сумісний](https://docs.litellm.ai/docs/providers) провайдер

### Клонування базового репозиторію

```bash
git clone https://github.com/czl9707/build-your-own-openclaw
cd build-your-own-openclaw

# Налаштування (один раз для всіх лаб)
cp default_workspace/config.example.yaml default_workspace/config.user.yaml
# Відредагуйте config.user.yaml: додайте API ключ
```

---

## 📚 Структура курсу

| # | Лабораторна | Крок репо | Ключова концепція | Час |
|---|-------------|-----------|-------------------|-----|
| 1 | [Chat Loop](./Лаб-01%20-%20Chat%20Loop%20(Базовий%20агент)/) | `00-chat-loop` | LLM як функція, message history | ~1 год |
| 2 | [Tools](./Лаб-02%20-%20Tools%20(Агент%20що%20діє)/) | `01-tools` | Tool-calling loop, BaseTool | ~1 год |
| 3 | [Skills](./Лаб-03%20-%20Skills%20(SKILL.md%20механіка)/) | `02-skills` | SKILL.md, lazy loading | ~1 год |
| 4 | [Persistence](./Лаб-04%20-%20Persistence%20(Пам'ять%20між%20сесіями)/) | `03-persistence` | Збереження стану між сесіями | ~1 год |
| 5 | [Compaction](./Лаб-05%20-%20Compaction%20(Управління%20контекстом)/) | `05-compaction` | Context window management | ~1 год |
| 6 | [Event-Driven & Channels](./Лаб-06%20-%20Event-Driven%20та%20Channels/) | `07, 09` | Event bus, multi-platform | ~1 год |
| 7 | [Multi-Agent & Cron](./Лаб-07%20-%20Multi-Agent%20та%20Cron%20(Оркестрація)/) | `11, 12` | Routing, scheduling, orchestration | ~1 год |

**Загальний обсяг:** ~7 годин практики

---

## 🔬 Архітектурна еволюція

```
Лаб 1          Лаб 2          Лаб 3-4        Лаб 5          Лаб 6          Лаб 7
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│  Chat   │    │  Chat   │    │  Chat   │    │  Chat   │    │Gateway  │    │ Router  │
│  Loop   │ → │ + Tools │ → │+Skills  │ → │+Compact │ → │+Channels│ → │+Agents  │
│         │    │         │    │+Memory  │    │         │    │         │    │+Cron    │
└─────────┘    └─────────┘    └─────────┘    └─────────┘    └─────────┘    └─────────┘
```

---

## 📂 Матеріали до кожної лабораторної

Кожна директорія містить:
- `README.md` — завдання, пояснення, питання для обговорення
- `ЗАВДАННЯ.md` — покроковий план виконання

---

## 🎓 Підсумковий проєкт (опціонально)

Студенти реалізують власного агента з:
- Мінімум 2 власних skills
- 1 cron job
- Multi-agent routing (2+ агенти)

---

## 🔗 Корисні посилання

| Ресурс | Посилання |
|--------|-----------|
| Базовий репозиторій | https://github.com/czl9707/build-your-own-openclaw |
| Reference implementation (pickle-bot) | https://github.com/czl9707/pickle-bot |
| OpenClaw (production) | https://github.com/openclaw/openclaw |
| LiteLLM providers | https://docs.litellm.ai/docs/providers |
| OpenClaw docs | https://docs.openclaw.ai |
| awesome-openclaw | https://github.com/alvinunreal/awesome-openclaw |

---

## 📖 Суміжні курси

Цей курс є практичним доповненням до теоретичного курсу **[LLM Agents for Software Engineering](https://github.com/ChSBC/llm-agents-software-eng)** (Модулі 5-6: Software Engineering Agents).

---

*Розроблено: Сергій Заболотній, доктор технічних наук, професор*  
*На базі: [czl9707/build-your-own-openclaw](https://github.com/czl9707/build-your-own-openclaw) (MIT License)*
