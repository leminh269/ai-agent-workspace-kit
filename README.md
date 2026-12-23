# AI Agent Workspace Kit (`ai-agent-workspace-kit`)

**Bilingual (EN / VI) Cross-Agent Starter Kit for Safe Git Workflow (`wip` ↔ `main`), Shared Team Context, and Seamless Multi-Platform Handoff.**

> *Bộ khung chuẩn hoá quy trình **Lưu Nháp (`/save-wip`) ↔ Lưu Chính Thức (`/publish-official`)** và **Sổ Bàn Giao Ngữ Cảnh (`knowledge/handoff/`)** dùng chung cho mọi AI Agent (**Antigravity, Claude Code, Cursor, Hermes, Codex...**) — áp dụng mượt mà cho cả **Team làm chung dự án** lẫn **Cá nhân đổi nhiều máy / nhiều nền tảng**.*

---

## Why This Kit? / Tại Sao Nên Dùng Bộ Khung Này?

1. **Zero Lost Context Across Machines & AI Agents / Không mất ngữ cảnh khi đổi máy hay đổi AI Agent:**
   Start a task on **Antigravity Desktop**, run `/save-wip`, and continue seamlessly on **Claude Code, Hermes, Cursor, or Antigravity Web** — the next Agent reads `AGENTS.md` / `CLAUDE.md`, scans `origin/wip/*`, and picks up right where you left off.
2. **Conflict-Free Team Collaboration / Team làm chung không đụng độ file:**
   Every ongoing task lives on its own branch (`wip/<member>-<slug>`) with its own handoff card (`knowledge/handoff/<member>-<slug>.md`). Multiple team members and AI Agents can work in parallel with **0% merge conflict**.
3. **Strict Dev vs Production Guardrail / Bảo vệ nhánh `main` chặt chẽ:**
   Unfinished drafts never touch `main`. Promoting to `main` requires `/publish-official` with an explicit diff review & confirmation gate.
4. **Single Source of Truth / Một bộ não duy nhất cho mọi Agent:**
   All rules live in [`AGENTS.md`](./AGENTS.md) and reusable SOPs live in [`.agents/skills/`](./.agents/skills/). [`CLAUDE.md`](./CLAUDE.md) automatically points Claude Code to the exact same files — edit once, sync everywhere.

---

## Architecture / Kiến Trúc Hoạt Động

```mermaid
flowchart LR
    START["New Session\n(Any Machine / Any AI Agent)"] --> CHECK["git fetch --prune\nRead AGENTS.md + origin/wip/*\n+ knowledge/handoff/"]
    CHECK --> WORK["Work on wip/<slug>\nor wip/<member>-<slug>"]
    WORK -- "/save-wip\n(Lưu nháp)" --> PUSH["Update knowledge/handoff/<slug>.md\nPush to wip/... (Never touch main)"]
    WORK -- "/publish-official\n(Lưu chính thức)" --> GATE["Review Diff + Confirm\nRemove temp handoff\nPR -> Merge to main"]
```

---

## Repository Structure / Cấu Trúc Thư Mục

```text
ai-agent-workspace-kit/
├── README.md                              # Overview + 1-Click Bootstrap Prompt
├── AGENTS.md                              # Core rules (Antigravity, Codex, Cursor, Hermes...)
├── CLAUDE.md                              # Pointer to AGENTS.md & .agents/skills/ (Claude Code)
├── .gitignore                             # Blocks .env, secrets, tmp/, exports/, raw data
├── knowledge/
│   ├── index.md                           # Source-of-Truth map (Drive, Notion, Docs, DBs)
│   └── handoff/
│       ├── README.md                      # How conflict-free handoff cards work
│       └── _template.md                   # Standard WIP handoff card template
└── .agents/
    └── skills/
        ├── save-wip/SKILL.md              # /save-wip ("lưu nháp")
        └── publish-official/SKILL.md      # /publish-official ("lưu chính thức")
```

---

## Quick Start / Bắt Đầu Trong 60 Giây

### Option 1: Start a New Team or Personal Workspace (Tạo dự án mới)
1. Click **"Use this template"** (or fork/clone this repo) to create a **Private** GitHub repository for your team or personal workspace.
2. Invite your teammates to that Private repository (if working as a team).
3. Connect any AI Agent (**Antigravity, Claude Code, Cursor, Hermes, Codex**) to that repo — it will immediately share the exact same rules, skills, and handoff workflow.

### Option 2: Install into an Existing Repo via AI Agent (Cài vào repo có sẵn bằng 1 Prompt)
Copy the prompt below and send it to **any AI Agent** inside your target repository:

```text
Please study the workflow and structure from https://github.com/leminh269/ai-agent-workspace-kit
and set it up cleanly inside my current repository:

1. Inspect my existing repo first. Do NOT overwrite existing project rules or data.
2. Add or merge the operating rules from `AGENTS.md` (Session Start check for `origin/wip/*` & `knowledge/handoff/`, strict WIP vs `main` separation, security guardrails, and mandatory End-of-Session reminder).
3. Add `CLAUDE.md` pointing to `AGENTS.md` and `.agents/skills/` so Claude Code and other agents share the same Single Source of Truth.
4. Create `knowledge/handoff/README.md`, `knowledge/handoff/_template.md`, and `knowledge/index.md` (if not already present).
5. Install the two skills: `.agents/skills/save-wip/SKILL.md` and `.agents/skills/publish-official/SKILL.md`.
6. Update `.gitignore` to ensure `.env*`, `tmp/`, `exports/`, and secret/key files are ignored.
7. Do all changes on a new branch `wip/setup-agent-workspace-kit`, verify everything cleanly, and report back when ready to `/publish-official`.
```

---

## 30-Second Security Checklist / Lưu Ý Bảo Mật Trước Khi Dùng Thật

- **Always keep real project workspaces `Private`:** Treat `ai-agent-workspace-kit` as a clean public template only. Never commit company data, Drive IDs, database credentials, or `.env` files into a public repo.
- **Enable Branch Protection on `main`:** On your working repo → **Settings → Branches → Add branch protection rule** for `main` → check **"Require a pull request before merging"**. This protects `main` at the GitHub level even if someone forgets a rule.
