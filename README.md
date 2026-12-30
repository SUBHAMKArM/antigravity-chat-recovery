# Antigravity Chat Recovery & Low-Token Context Guide

A **zero-secret**, practical playbook for **Google Antigravity** users covering two critical problems:
1. **Recovering corrupted chats / SQLite conversation databases (`*.db`)** without losing healthy history.
2. **Keeping active conversations small** (archiving old data into separate files) so **compaction stays safe** and **token usage drops dramatically**.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Zero Secrets](https://img.shields.io/badge/Security-Zero%20Secrets%20or%20DBs-success.svg)](.gitignore)

---

## Guides Included

| File | What It Covers |
|---|---|
| **[CHAT_RECOVERY_GUIDE.md](CHAT_RECOVERY_GUIDE.md)** | Step-by-step recovery for `database disk image is malformed`, infinite loaders, torn WAL / B-Tree corruption, cold backups, streaming `fetchmany()` salvage, integrity checks, atomic swap, and `transcript.jsonl` appendix export. |
| **[CONTEXT_COMPACTION_GUIDE.md](CONTEXT_COMPACTION_GUIDE.md)** | How to keep current conversations small and token-efficient: archive offloading (`archive/`), TOC-only brain parsing, compact state handoff files (`*_STATE.md`), targeted keyword search, and when to use `/compact` or `+ New Conversation`. |
| **[.gitignore](.gitignore)** | Blocks `*.db`, `*.db-wal`, `*.db-shm`, `.env*`, `*.log`, and recovery backups from ever being committed. |

---

## Quick Rule of Thumb
- **Old history → `archive/`** (read on demand only).
- **Current chat → small & focused** (use a compact state `.md` file when switching threads).
- **Never force-kill** Antigravity / `language_server` while a turn is writing to SQLite.
- **Always take a cold backup + SHA-256** before repairing any `.db` file.

---

## License
MIT License — see [LICENSE](LICENSE).
