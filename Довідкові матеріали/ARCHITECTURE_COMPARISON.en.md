# Architecture Comparison: Tutorial vs Production OpenClaw

## Key Differences

| Component | Tutorial (pickle-bot) | Production OpenClaw / Ayona |
|-----------|----------------------|------------------------------|
| **Skills** | Dedicated `skill` tool (XML schema) | System prompt injection + `read` tool |
| **Template variables** | Not supported (`{{var}}`) | Supported |
| **HTTP API** | WebSocket only (`/ws`) | Full REST API |
| **Memory** | Specialized `cookie` agent | Knowledge graph + BM25 + E5 embeddings |
| **Routing** | Regex bindings by source | Multi-channel with provider plugins |
| **Config** | YAML file | Hot-reload JSON + env vars |

## Intentional Simplifications (GAP.md)

The repository contains `GAP.md` — an honest list of what was **intentionally omitted** for educational clarity. This is a hallmark of a good teaching project: explicitly documenting where the real system is more complex.

## Memory Approaches (Lab 7)

| Approach | Description | When to Use |
|----------|-------------|-------------|
| **Specialized Agent** (tutorial) | Dedicated `cookie` agent via dispatch | Simple RAG over files |
| **Direct Tools** | Memory tools in main agent | Small systems |
| **Skill-Based** | CLI tools (grep, sed) | Lightweight text search |
| **Vector Database** | Semantic search (FAISS, Chroma) | Production, semantic retrieval |

## Architectural Patterns from Code

### Skills: two approaches (step 02)
```python
# Tutorial: dedicated tool
@tool(name="skill", description=f"Load skill. {skills_xml}")
async def skill_tool(skill_name: str, session) -> str:
    return skill_loader.load_skill(skill_name).content

# OpenClaw/Ayona: inject into system prompt → agent reads SKILL.md via read tool
```

### Multi-agent routing (step 11)
```python
class RoutingTable:
    def route(self, source: str) -> AgentDef:
        # Regex bindings with tiered specificity
        # More specific patterns win over general ones
```

### Cron definition (step 12)
```markdown
---
name: Daily Summary
agent: pickle
schedule: "0 9 * * *"   # standard cron format
one_off: false           # true = run once then delete
---
Check inbox and send a summary via post_message.
```
