# Lab 6 — Event-Driven & Channels: Beyond the CLI

**Repo steps:** `07-event-driven`, `09-channels`  
**Duration:** ~1 hour  
**Level:** Advanced

---

## 🎯 Objective

Move from a CLI agent to an event-driven architecture supporting multiple platforms (Telegram, web, API).

---

## 📖 Key Concepts

- **Event bus** — messages as events, not synchronous calls
- **DispatchEvent / DispatchResultEvent** — internal system events
- **Channel** — adapter for a specific platform (CLI, WebSocket, Telegram...)
- **Adapter pattern** — `RawMessage → StandardMessage`

---

## ✅ Tasks

### 1. Event-driven architecture
```bash
cd build-your-own-openclaw/07-event-driven
uv run my-bot serve &
```

Find in the code:
- How does `DispatchEvent` travel from channel to agent?
- Where does the agent publish `DispatchResultEvent`?
- Draw a flow diagram: `user → channel → event → agent → event → channel → user`

### 2. Channels
```bash
cd build-your-own-openclaw/09-channels
uv run my-bot serve
```

Study the `StandardMessage` interface:
```python
interface StandardMessage:
    userId: str       # Unified user ID
    content: str      # Message content
    timestamp: int    # Timestamp
    metadata: any     # Platform-specific data
```

How do different platforms convert to this format?

### 3. Connect via WebSocket (step 10)
```bash
cd build-your-own-openclaw/10-websocket
uv run my-bot serve
# Connect via wscat or browser console
```

---

## 💬 Discussion Questions

1. Why is event-driven better for multi-platform than synchronous calls?
2. What is backpressure? How does it manifest in chat systems?
3. How does the Channel pattern simplify adding new platforms?

---

## 📎 References
- [Step 07](https://github.com/czl9707/build-your-own-openclaw/tree/main/07-event-driven)
- [Step 09](https://github.com/czl9707/build-your-own-openclaw/tree/main/09-channels)
