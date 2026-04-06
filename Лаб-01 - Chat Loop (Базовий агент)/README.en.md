# Lab 1 — Chat Loop: The Basic Agent

**Repo step:** `00-chat-loop`  
**Duration:** ~1 hour  
**Level:** Beginner

---

## 🎯 Objective

Understand the foundation of any AI agent: an LLM is just a function `messages → response`. Everything else is a wrapper around this.

---

## 📖 Key Concepts

- **ChatLoop** — infinite cycle: input → LLM → output
- **Session** — container for message history
- **Message history** — why does the LLM always receive the full history?

---

## ✅ Tasks

### 1. Run the basic agent
```bash
cd build-your-own-openclaw/00-chat-loop
uv run my-bot chat
```
Have a conversation: ask something, then ask "What did I ask you earlier?" — the agent remembers within the session.

### 2. Explore the code

Find in `src/mybot/cli/chat.py`:
- `ChatLoop` class — how is the main loop organized?
- `Session` class — where is message history stored?
- How are messages passed to the LLM?

### 3. Modification (on your own)

Add a `system` prompt with the agent's personality. Find where the messages list is initialized and add:
```python
{"role": "system", "content": "You are a helpful assistant named Pickle. Be concise and to the point."}
```
Verify: did the behavior change?

---

## 💬 Discussion Questions

1. Why is it important to send the **entire** message history each time, rather than just the last message?
2. What happens when history becomes very long? (hint: context window limit)
3. How does an LLM agent differ from a traditional chatbot with if/else logic?

---

## 📎 References
- [Step 00 code](https://github.com/czl9707/build-your-own-openclaw/tree/main/00-chat-loop)
- [Anthropic: Messages API](https://docs.anthropic.com/en/api/messages)
