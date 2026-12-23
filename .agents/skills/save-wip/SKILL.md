---
name: save-wip
description: >-
  Save all Work-In-Progress (WIP) changes to a dedicated `wip/...` GitHub branch
  and update a conflict-free handoff card under `knowledge/handoff/` for seamless
  cross-machine, cross-agent (Antigravity, Claude Code, Cursor, Hermes), and team
  collaboration. Trigger on `/save-wip`, "save wip", "lưu nháp", "tạm dừng", or
  "chuyển máy / chuyển platform / chuyển agent".
---

# Save WIP — Lưu Nháp & Bàn Giao Ngữ Cảnh

This skill lets both technical and non-technical users safely save unfinished work to GitHub **without touching the official `main` branch**, preserving full context for any AI Agent or teammate to resume later.

*(Skill này giúp lưu an toàn toàn bộ công việc đang làm dở lên nhánh nháp trên GitHub mà **không đụng vào `main`**, giữ trọn ngữ cảnh khi đổi máy, đổi AI Agent hoặc bàn giao cho đồng nghiệp.)*

---

## Workflow / Quy Trình Thực Hiện

### 1. Summarize Current Context / Tổng hợp ngữ cảnh từ hội thoại
Extract concise, actionable state:
- **Task / Đầu việc:** Short, clear title of what is being worked on.
- **Owner / Người phụ trách:** Current user (or git `user.name`).
- **Completed / Đã xong:** Bullet list of finished steps/files.
- **Next Steps / Bước tiếp theo:** Exact next action so any Agent (Antigravity, Claude Code, Hermes, Cursor, etc.) can resume without re-explaining.
- **Related Resources / Tài nguyên liên quan:** Any linked Google Drive files, Notion docs, PRs, or staging DB tables (never include secrets).

### 2. Select or Create a `wip/...` Branch / Chọn hoặc tạo nhánh nháp
- **Never push directly to `main`.**
- Check the current Git branch (`git branch --show-current`):
  - If already on a `wip/...` branch, stay on it.
  - If on `main` (or another base branch), create a new branch from `main`:
    - Solo: `wip/<short-slug>` (e.g., `wip/onboarding-guide`)
    - Team: `wip/<member>-<short-slug>` (e.g., `wip/minh-onboarding-guide`)

### 3. Write Conflict-Free Handoff Card / Cập nhật phiếu bàn giao
Create or update `knowledge/handoff/<slug>.md` (matching the branch name after `wip/`, using `knowledge/handoff/_template.md`):

```markdown
# WIP Handoff — <Task Title>

- **Status / Trạng thái:** IN_PROGRESS
- **Task / Đầu việc:** <Short description>
- **Owner / Người phụ trách:** <User name>
- **WIP Branch / Nhánh GitHub:** `wip/<slug>`
- **Last Updated By / Cập nhật cuối:** <Agent & Platform> (<YYYY-MM-DD HH:MM TZ>)
- **Completed / Đã xong:**
  - <Bullet 1>
- **Next Steps / Bước tiếp theo:**
  - <Exact next action>
- **Related Resources / Tài nguyên liên quan:**
  - <Links/IDs if any, no secrets>
```

### 4. Commit & Push to GitHub / Đẩy bản nháp lên GitHub
- Verify no secrets or ignored raw files are staged (`git status`).
- Commit modified files + `knowledge/handoff/<slug>.md` with a clear message (e.g., `wip: save handoff for <slug>`).
- Push to `origin wip/<slug>` via `git push -u origin wip/<slug>` (or GitHub MCP if shell git is unavailable).

### 5. Concise Confirmation / Phản hồi ngắn gọn cho người dùng
Reply concisely in the user's language (avoid unnecessary Git jargon):
- Confirm the draft is safely saved on branch `wip/<slug>`.
- Remind them that when opening a new session on **any machine, platform, or AI Agent** (Antigravity Desktop/Web, Claude Code, Cursor, Hermes, etc.) connected to this repo, the Agent will automatically detect the handoff card and resume right where they left off.
