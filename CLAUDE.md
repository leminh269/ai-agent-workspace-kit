# CLAUDE.md — Cross-Agent Pointer

> **Single Source of Truth:** All operating rules, Git WIP/Official workflows, handoff protocols, and reusable skills for this repository live in [`AGENTS.md`](./AGENTS.md) and [`.agents/skills/`](./.agents/skills/).

## Required Instructions for Claude Code
1. **Read [`AGENTS.md`](./AGENTS.md) completely** at the start of every session and follow all rules strictly (especially Section 3: Session Start Protocol, Section 4: WIP vs `main` separation, and Section 5: End-of-Session Reminder).
2. **Skills location:** When the user invokes `/save-wip`, `/publish-official`, or asks to save draft / publish official, read and execute the matching `SKILL.md` under `.agents/skills/`.
3. **Context & Handoff:** Consult `knowledge/index.md` and `knowledge/handoff/` before starting work.
