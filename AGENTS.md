---
description: Core operating rules, cross-agent context handoff, and safe Git (WIP vs Official) workflow.
---

# AI Agent Workspace — Operating Rules (Quy Tắc Vận Hành)

> **Cross-Agent Single Source of Truth:** This file governs **all** AI coding & workflow agents working in this repository (Antigravity, Claude Code, Cursor, Hermes, Codex, Windsurf, etc.).
> *(Nguồn sự thật duy nhất cho mọi AI Agent làm việc trên repo này.)*

---

## 1. Workspace Structure / Cấu Trúc Source of Truth
- **`AGENTS.md`** *(and `CLAUDE.md` pointer)*: Operating rules & safety guardrails.
- **`.agents/skills/`**: Reusable SOPs and automation skills shared across all agents & team members.
- **`knowledge/index.md`**: Map of external resources (Google Drive, Notion, Docs, Databases, Dashboards). Always consult this before searching blindly.
- **`knowledge/handoff/`**: Per-branch Work-In-Progress (WIP) handoff cards for seamless cross-machine, cross-platform, and multi-member collaboration.
- **`tmp/`, `exports/`**: Local scratch/export folders (gitignored — **never commit** raw data or exports).

---

## 2. Security & Safety Guardrails / Ranh Giới An Toàn Bắt Buộc
- **Zero Secrets in Git:** Never write or commit API keys, tokens, passwords, `.env` files, or sensitive customer data into this repository or print them in logs.
- **Confirm Before Destructive or External Actions:** Always preview and ask for explicit user confirmation before merging to `main`, deleting branches/data, writing to production databases, or sending external messages/emails.
- **Keep Git Lightweight:** Never commit large binaries, raw CSV/Excel dumps, or temporary artifacts.

---

## 3. Session Start Protocol / Kiểm Tra Đầu Phiên (Bắt Buộc)
At the beginning of a new session (especially when switching machines, platforms, AI agents, or picking up a teammate's work):
1. Run a lightweight remote check (if `git` is available):
   ```bash
   git fetch --prune && git branch -r --list 'origin/wip/*'
   ```
2. Inspect `knowledge/handoff/` on the current branch and check if any active `origin/wip/*` branches exist.
3. If active WIP work is found (`Status: IN_PROGRESS` or open `origin/wip/*` branches):
   - Summarize the active WIP item(s) in **2–3 concise lines** (task name, owner/last agent, branch name `wip/...`, next step).
   - Ask the user whether they want to **continue that WIP branch** or start a new task.

---

## 4. Strict Separation: WIP (Draft) vs Official (`main`)
> **Tách biệt tuyệt đối Nháp (Dev) và Chính thức (Production)**

- **Never push unfinished or experimental work directly to `main`.**
- All ongoing work must live on a dedicated WIP branch:
  - **Solo workflow:** `wip/<short-slug>` (e.g., `wip/pricing-report-v2`)
  - **Team workflow:** `wip/<member>-<short-slug>` (e.g., `wip/minh-pricing-report-v2`)
- **Conflict-Free Handoff:** Each WIP branch maintains its own handoff file at `knowledge/handoff/<branch-slug>.md` so multiple team members can work in parallel with **zero merge conflicts**.
- Only promote changes into `main` when the user explicitly triggers **`/publish-official`** (or says *"lưu chính thức"* / *"publish official"*) and confirms the diff summary.

---

## 5. Mandatory End-of-Session Reminder / Nhắc Nhở Cuối Phiên
Whenever you finish a meaningful unit of work that modifies files or prepare to wrap up a session, **always** display this reminder block at the end of your response:

> 💡 **End-of-Session Reminder / Nhắc nhở cuối phiên:**
> Would you like to save your current progress? *(Bạn muốn lưu lại trạng thái phiên này không?)*
> - Type **`/save-wip`** *(or "lưu nháp")* → Save work-in-progress to a `wip/...` branch + handoff card so you (or a teammate / another AI agent) can resume seamlessly without losing context.
> - Type **`/publish-official`** *(or "lưu chính thức")* → Review and promote verified changes into the official `main` branch.
