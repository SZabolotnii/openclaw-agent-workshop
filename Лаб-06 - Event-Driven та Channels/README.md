# Лабораторна 6 — Event-Driven & Channels: Агент поза CLI

**Кроки репо:** `07-event-driven`, `09-channels`  
**Час:** ~1 година  
**Рівень:** Просунутий

---

## 🎯 Мета

Перейти від CLI-агента до event-driven архітектури, що підтримує множину платформ (Telegram, web, API).

---

## 📖 Ключові концепції

- **Event bus** — повідомлення як події, а не синхронні виклики
- **DispatchEvent / DispatchResultEvent** — внутрішні події системи
- **Channel** — адаптер для конкретної платформи (CLI, WebSocket, Telegram...)
- **Adapter pattern** — `RawMessage → StandardMessage`

---

## ✅ Завдання

### 1. Event-Driven архітектура
```bash
cd build-your-own-openclaw/07-event-driven
uv run my-bot serve &  # фоновий сервер
```

Знайдіть у коді:
- Як `DispatchEvent` рухається від channel до agent?
- Де агент публікує `DispatchResultEvent`?
- Намалюйте діаграму потоку: user → channel → event → agent → event → channel → user

### 2. Channels
```bash
cd build-your-own-openclaw/09-channels
uv run my-bot serve
```

Вивчіть `StandardMessage` інтерфейс:
```python
interface StandardMessage:
    userId: str       # Unified user ID
    content: str      # Message content  
    timestamp: int    # Timestamp
    metadata: any     # Platform-specific data
```

Як різні платформи конвертують в цей формат?

### 3. Підключення через WebSocket (крок 10)
```bash
cd build-your-own-openclaw/10-websocket
uv run my-bot serve
# Підключіться через wscat або браузерну консоль
```

---

## 💬 Питання для обговорення

1. Чому event-driven краще для multi-platform ніж синхронні виклики?
2. Що таке backpressure? Як воно проявляється в chat системах?
3. Як Channel pattern спрощує додавання нових платформ?

---

## 📎 Посилання
- [Крок 07](https://github.com/czl9707/build-your-own-openclaw/tree/main/07-event-driven)
- [Крок 09](https://github.com/czl9707/build-your-own-openclaw/tree/main/09-channels)
