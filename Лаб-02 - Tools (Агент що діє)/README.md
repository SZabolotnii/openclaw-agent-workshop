# Лабораторна 2 — Tools: Агент що діє

**Крок репо:** `01-tools`  
**Час:** ~1 година  
**Рівень:** Початковий

---

## 🎯 Мета

Навчити агента не лише говорити, але й **діяти** — читати файли, виконувати команди, взаємодіяти з системою.

---

## 📖 Ключові концепції

- **BaseTool** — абстракція інструменту (name, description, parameters, execute)
- **Tool-calling loop** — агент вирішує *сам* коли і що викликати
- **Stop reasons** — `end_turn` vs `tool_use`
- **Tool result** — результат потрапляє назад в history

---

## ✅ Завдання

### 1. Запуск та дослідження
```bash
cd build-your-own-openclaw/01-tools
uv run my-bot chat
```

Спробуйте:
- "Створи файл test.txt з текстом 'Hello'"
- "Прочитай файл test.txt"
- "Виконай команду `ls -la`"

### 2. Аналіз tool-calling loop

Знайдіть у коді:
- Де агент отримує список доступних tools?
- Що відбувається коли `stop_reason == "tool_use"`?
- Як tool result додається в message history?

Намалюйте діаграму: `user input → LLM → tool call → tool result → LLM → response`

### 3. Створення власного інструменту

Реалізуйте `GetTimeTool` що повертає поточний час:

```python
class GetTimeTool(BaseTool):
    name = "get_time"
    description = "Get the current date and time"
    parameters = {}
    
    async def execute(self, session, **kwargs) -> str:
        from datetime import datetime
        return datetime.now().strftime("%Y-%m-%d %H:%M:%S")
```

Зареєструйте і перевірте: "Котра зараз година?"

---

## 💬 Питання для обговорення

1. Як агент "знає" коли треба викликати tool, а коли відповісти напряму?
2. Що якщо tool повертає помилку? Як агент реагує?
3. Чому `description` у BaseTool критично важливий?

---

## 📎 Посилання

- [Код кроку 01](https://github.com/czl9707/build-your-own-openclaw/tree/main/01-tools)
- [Anthropic: Tool use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
