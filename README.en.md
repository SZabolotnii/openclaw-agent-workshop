# OpenClaw Agent Workshop 🦞🤖

[![Base](https://img.shields.io/badge/Base-build--your--own--openclaw-orange)](https://github.com/czl9707/build-your-own-openclaw)
[![Language](https://img.shields.io/badge/Language-English-blue)](#)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![🇺🇦 UA](https://img.shields.io/badge/🇺🇦%20UA-README.md-yellow)](README.md)

A hands-on workshop for building AI agents from scratch, based on the [OpenClaw](https://github.com/openclaw/openclaw) architecture.

**7 progressive labs** — from a simple chat loop to full multi-agent orchestration.

---

## 🎯 Course Concept

Most AI courses teach you *how to use* agents. This workshop teaches you *how they work* from the inside.

Each lab adds exactly one new layer of complexity — mirroring how real production systems are built:

```
chat-loop → tools → skills → persistence → compaction → channels → multi-agent
```

By the end of this workshop, you will **think like an orchestrator**, not just a model user.

---

## 🛠️ Setup

### Requirements
- Python 3.10+
- [uv](https://docs.astral.sh/uv/) (recommended) or pip
- API key: OpenAI / Anthropic / any [LiteLLM-compatible](https://docs.litellm.ai/docs/providers) provider

### Clone the base repository

```bash
git clone https://github.com/czl9707/build-your-own-openclaw
cd build-your-own-openclaw

cp default_workspace/config.example.yaml default_workspace/config.user.yaml
# Edit config.user.yaml: add your API key
```

---

## 📚 Course Structure

| # | Lab | Repo Step | Key Concept | Time |
|---|-----|-----------|-------------|------|
| 1 | [Chat Loop](./Лаб-01%20-%20Chat%20Loop%20(Базовий%20агент)/README.en.md) | `00-chat-loop` | LLM as a function, message history | ~1h |
| 2 | [Tools](./Лаб-02%20-%20Tools%20(Агент%20що%20діє)/README.en.md) | `01-tools` | Tool-calling loop, BaseTool | ~1h |
| 3 | [Skills](./Лаб-03%20-%20Skills%20(SKILL.md%20механіка)/README.en.md) | `02-skills` | SKILL.md, lazy loading | ~1h |
| 4 | [Persistence](./Лаб-04%20-%20Persistence%20(Пам'ять%20між%20сесіями)/README.en.md) | `03-persistence` | State preservation between sessions | ~1h |
| 5 | [Compaction](./Лаб-05%20-%20Compaction%20(Управління%20контекстом)/README.en.md) | `05-compaction` | Context window management | ~1h |
| 6 | [Event-Driven & Channels](./Лаб-06%20-%20Event-Driven%20та%20Channels/README.en.md) | `07, 09` | Event bus, multi-platform support | ~1h |
| 7 | [Multi-Agent & Cron](./Лаб-07%20-%20Multi-Agent%20та%20Cron%20(Оркестрація)/README.en.md) | `11, 12` | Routing, scheduling, orchestration | ~1h |

**Total:** ~7 hours of hands-on practice

---

## 🔬 Architecture Evolution

```
Lab 1          Lab 2          Labs 3-4       Lab 5          Lab 6          Lab 7
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│  Chat   │    │  Chat   │    │  Chat   │    │  Chat   │    │Gateway  │    │ Router  │
│  Loop   │ → │ + Tools │ → │+Skills  │ → │+Compact │ → │+Channels│ → │+Agents  │
│         │    │         │    │+Memory  │    │         │    │         │    │+Cron    │
└─────────┘    └─────────┘    └─────────┘    └─────────┘    └─────────┘    └─────────┘
```

---

## 🔗 Resources

| Resource | Link |
|----------|------|
| Base repository | https://github.com/czl9707/build-your-own-openclaw |
| Reference implementation (pickle-bot) | https://github.com/czl9707/pickle-bot |
| OpenClaw (production) | https://github.com/openclaw/openclaw |
| LiteLLM providers | https://docs.litellm.ai/docs/providers |
| OpenClaw docs | https://docs.openclaw.ai |
| awesome-openclaw | https://github.com/alvinunreal/awesome-openclaw |

---

## 📖 Related Courses

This workshop is the hands-on companion to **[LLM Agents for Software Engineering](https://github.com/ChSBC/llm-agents-software-eng)** (Modules 5–6).

---

*Developed by: Serhii Zabolotnii, Doctor of Technical Sciences, Professor*  
*Based on: [czl9707/build-your-own-openclaw](https://github.com/czl9707/build-your-own-openclaw) (MIT License)*
