# Lab 5 — Compaction: Context Window Management

**Repo step:** `05-compaction`  
**Duration:** ~1 hour  
**Level:** Intermediate

---

## 🎯 Objective

Learn to manage the limited context window — a critical skill for production agents.

---

## 📖 Key Concepts

- **Context window** — fixed token limit for LLM input
- **Compaction** — compressing history without losing essential information
- **Strategies:** sliding window, summarization, graph-based memory

---

## ✅ Tasks

### 1. Reproduce the problem
```bash
cd build-your-own-openclaw/03-persistence
uv run my-bot chat
# Have 30+ exchanges on different topics
# Observe: does response time increase?
```

### 2. Compaction in action
```bash
cd build-your-own-openclaw/05-compaction
uv run my-bot chat
# Same long conversation
```

Find the compaction code:
- When does it trigger? (threshold)
- How is "important" vs "compressible" decided?
- Compare history size before/after

### 3. Strategy analysis

| Strategy | Advantages | Disadvantages |
|----------|------------|---------------|
| Sliding window | Simplicity | Old context lost |
| Summarization | Preserves essence | May lose details |
| Graph-based memory | Semantic retrieval | Complex to implement |

Which strategy does the tutorial use? Which does production OpenClaw use?

---

## 💬 Discussion Questions

1. How do you decide what is "important" for compression?
2. Can multiple strategies be combined?
3. How does compaction affect response quality?

---

## 📎 References
- [Step 05 code](https://github.com/czl9707/build-your-own-openclaw/tree/main/05-compaction)
