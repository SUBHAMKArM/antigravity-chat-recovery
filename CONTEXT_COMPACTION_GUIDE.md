# Low-Token Context & Safe Compaction Guide

How to keep **Google Antigravity** conversations small, fast, and cheap on tokens — while preventing compaction corruption on long-running projects.

---

## Core Principle: Separate Old Data from Current Conversation

Every turn in an AI coding session re-sends active conversation history.  
Putting **months of logs, recovery reports, and full docs** into one chat causes:
- Huge token burn on every message
- Slow compaction and UI timeouts
- Higher risk of `HTTP 400` / `HTTP 502` on free cloud APIs or local Ollama
- Greater SQLite corruption exposure if a huge DB is interrupted mid-write

**Solution:** Move old data into separate files (`archive/`) and keep only the active state in the current conversation.

---

## 5-Step Workflow to Keep Chats Small

### 1. Archive Offloading (`archive/`)
Move completed reports, old changelogs, and recovery post-mortems out of your main memory file into an `archive/` folder. Link them from the bottom of your main index file so agents read them **only on demand**.

```text
workspace/
├── PROJECT_BRAIN.md          # Short active index + current state only
├── LEARNING.md               # Rules & patterns (searched by keyword)
├── CURRENT_STATE.md          # Compact handoff for the active task
└── archive/
    ├── OLD_RECOVERY_LOGS.md  # Loaded only when explicitly needed
    └── HISTORY_CHANGELOG.md  # Never re-sent on every chat turn
```

### 2. TOC-Only Parsing
At the top of your main memory file (`PROJECT_BRAIN.md`), keep a short **Table of Contents (TOC)** table with section links. Instruct your agent:
1. Read **only** the TOC first.
2. Jump directly to the single target `##` section.
3. Skip every unrelated section to conserve tokens.

### 3. Compact State Handoff (`*_STATE.md`)
When a conversation gets long (or needs recovery), **do not** reload thousands of old messages in the UI:
1. Save a short summary (goals, completed steps, open bugs, key file paths, next step) into a compact Markdown file (e.g. `TASK_STATE.md`).
2. Start a **`+ New Conversation`**.
3. Tell the new chat: *"Read `TASK_STATE.md` and continue from the next pending step."*

### 4. Targeted Keyword Search (Never Read Giant Files Whole)
For large operational notes (e.g. bug histories or learning logs), search by keyword (`grep` / `Select-String`) and read only the matching lines instead of loading the entire file into context.

### 5. Use `/compact` Early & Start Fresh Chats
- Run `/compact` before a thread gets bloated.
- Start **`+ New Conversation`** when switching features or after a major milestone (especially under 300 messages when using free cloud APIs or small local Ollama models).

---

## Checklist
- [ ] Old completed logs moved to `archive/`
- [ ] Main brain file has a short TOC and concise active sections
- [ ] Current task state saved in a lightweight `.md` handoff file
- [ ] `.env*`, `*.db*`, `*.log`, and backups excluded via `.gitignore`
