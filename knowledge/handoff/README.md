# WIP Handoff Directory (Thư Mục Sổ Bàn Giao)

> This folder stores per-branch **Work-In-Progress (WIP)** handoff cards so you can seamlessly switch machines, platforms, AI Agents (**Antigravity ↔ Claude Code ↔ Cursor ↔ Hermes ↔ Codex**), or hand off tasks across team members with **zero merge conflicts**.
>
> *(Thư mục này lưu các phiếu bàn giao theo từng nhánh `wip/...`, giúp chuyển máy, chuyển nền tảng AI Agent, hoặc bàn giao giữa các thành viên trong team mà **không bao giờ bị xung đột file**.)*

## How It Works / Cách Hoạt Động
1. When saving a draft (`/save-wip`), the Agent creates or updates `knowledge/handoff/<branch-slug>.md` **on that `wip/...` branch** using [`_template.md`](./_template.md).
2. At the start of any new session, the Agent checks `origin/wip/*` and reads active handoff cards to resume context immediately.
3. When promoting to official (`/publish-official`), the completed handoff card is removed before merging into `main`, keeping `main` clean and uncluttered.
