# Lab 2 — Tools: The Agent That Acts

**Repo step:** `01-tools`  
**Duration:** ~1 hour  
**Level:** Beginner

---

## 🎯 Objective

Teach the agent to not just talk but **act** — read files, execute commands, interact with the system.

---

## 📖 Key Concepts

- **BaseTool** — tool abstraction (name, description, parameters, execute)
- **Tool-calling loop** — the agent decides *itself* when and what to call
- **Stop reasons** — `end_turn` vs `tool_use`
- **Tool result** — the result goes back into message history

---

## ✅ Tasks

### 1. Run and explore
```bash
cd build-your-own-openclaw/01-tools
uv run my-bot chat
```
Try:
- "Create a file test.txt with text 'Hello'"
- "Read the file test.txt"
- "Run the command `ls -la`"

### 2. Analyze the tool-calling loop

Find in the code:
- Where does the agent get the list of available tools?
- What happens when `stop_reason == "tool_use"`?
- How is the tool result added to message history?

Draw a diagram: `user input → LLM → tool call → tool result → LLM → response`

### 3. Create your own tool

Implement a `GetTimeTool` that returns the current time:
```python
class GetTimeTool(BaseTool):
    name = "get_time"
    description = "Get the current date and time"
    parameters = {}

    async def execute(self, session, **kwargs) -> str:
        from datetime import datetime
        return datetime.now().strftime("%Y-%m-%d %H:%M:%S")
```
Register it and verify: "What time is it now?"

---

## 💬 Discussion Questions

1. How does the agent "know" when to call a tool vs answer directly?
2. What if a tool returns an error? How does the agent react?
3. Why is the `description` in BaseTool critically important?

---

## 📎 References
- [Step 01 code](https://github.com/czl9707/build-your-own-openclaw/tree/main/01-tools)
- [Anthropic: Tool use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
