---
name: publish-official
description: >-
  Promote verified work from a `wip/...` (or feature) branch into the official
  `main` branch on GitHub via Pull Request, clean up the temporary handoff card
  and merged branch, and sync all agents/teammates. Trigger on `/publish-official`,
  "publish official", "lưu chính thức", "chốt bản chính thức", or "đưa lên production".
---

# Publish Official — Chốt Bản Chính Thức (`main`)

This skill safely promotes verified changes into the official `main` branch via Pull Request, preventing accidental pushes of unfinished drafts to production.

*(Skill này giúp đưa kết quả đã kiểm tra thành công vào bản chính thức `main` một cách an toàn qua Pull Request, chống nhầm lẫn với bản nháp.)*

---

## Workflow / Quy Trình Thực Hiện

### 1. Review & Mandatory Confirmation Gate / Kiểm tra & Xin xác nhận (Bắt buộc)
- Identify the active `wip/...` (or feature) branch containing the changes to promote.
- Summarize concisely (in the user's language) the list of files and key changes about to be merged into `main`.
- Verify no secrets, `.env` files, or raw data exports are included in the diff.
- **Ask for explicit confirmation once** before merging into `main` (unless the user already confirmed the exact diff right before):
  > *"Confirm promoting these changes into the **official branch (`main`)**? / Bạn xác nhận đưa các thay đổi trên vào **bản chính thức (`main`)** chứ?"*

### 2. Clean Up Temporary Handoff Card / Dọn phiếu bàn giao tạm
- Remove the branch's temporary WIP handoff file `knowledge/handoff/<slug>.md` (if present) and commit that cleanup on the `wip/...` branch so `main` stays clean and future sessions are not reminded of completed tasks.
- Push the latest commit on `wip/<slug>`.

### 3. Open & Merge Pull Request into `main` / Mở & Gộp PR vào `main`
- Create a Pull Request from `wip/<slug>` into `main` (or reuse an existing open PR) using `gh pr create` (or GitHub MCP).
- Merge the PR into `main` and delete the merged `wip/<slug>` branch (`gh pr merge --squash --delete-branch`, or standard merge if required by repo rules).
- If the repository has GitHub Branch Protection requiring a teammate's approval, post the PR link clearly and let the user know it is ready for review & merge.

### 4. Final Report / Báo cáo hoàn tất
Reply concisely in the user's language:
- Share the merged Pull Request link / commit URL on `main`.
- Confirm that the official version is now synced across all team members, machines, and AI Agents (**Antigravity, Claude Code, Cursor, Hermes, Codex**).
