# Lab 4 — Persistence: Memory Between Sessions

**Repo step:** `03-persistence`  
**Duration:** ~1 hour  
**Level:** Intermediate

---

## 🎯 Objective

Implement state persistence between agent sessions — the first step toward a truly "remembering" agent.

---

## 📖 Key Concepts

- **Session state** — what needs to persist between sessions?
- **Serialization** — how to store message history (JSON, SQLite)?
- **Session ID** — how to identify and restore a session?

---

## ✅ Tasks

### 1. Without persistence
```bash
cd build-your-own-openclaw/00-chat-loop
uv run my-bot chat
# Say: "My name is Alex"
# Exit: Ctrl+C
uv run my-bot chat
# Ask: "What is my name?"
```
The agent doesn't remember. Why?

### 2. With persistence
```bash
cd build-your-own-openclaw/03-persistence
uv run my-bot chat
# Same: say your name, exit, start again
```
Find where history is stored. What format?

### 3. Analysis

- Where and how does serialization/deserialization happen?
- What happens if the file is corrupted?
- Loading strategy: full history or last N messages?

---

## 💬 Discussion Questions

1. What data **should** be stored, what **should not** (privacy)?
2. How do you balance privacy and continuity?
3. Why can long stored history become a problem? (hint: next lab)

---

## 📎 References
- [Step 03 code](https://github.com/czl9707/build-your-own-openclaw/tree/main/03-persistence)
