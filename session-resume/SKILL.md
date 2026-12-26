---
name: session-resume
description: Save and restore project state across 5-hour Codex rate-limit resets without wasting tokens on full-repo scans. Use when approaching rate limits ("checkpoint", "save state") or resuming work in a fresh session ("resume", "continue").
---

# Skill: Seamless Session Resume (Rate-Limit Recovery)

This global skill preserves exact working context before a 5-hour usage limit resets and restores it cleanly in a new session with minimal token overhead.

## Trigger Conditions
1. **Checkpoint Mode:** The user states the limit is close, asks to "save state", "checkpoint", "pause", or finishes a major milestone.
2. **Resume Mode:** A new session starts after a reset, or the user says "resume", "continue", "pick up where we left off", or "status".

---

## Workflow 1: Checkpoint (Before Rate Limit Hits)
When asked to save progress:
1. Run `git status -s` and `git diff --stat` to capture uncommitted work.
2. Check if `.codex/` or `.codex/HANDOFF.md` is ignored by Git (`git check-ignore -q .codex/HANDOFF.md`). If not, check if `.gitignore` exists and suggest or append `.codex/HANDOFF.md` to `.gitignore` so state files never pollute commits.
3. Create or overwrite `.codex/HANDOFF.md` in the current project root using the strict, token-efficient template below.

### `.codex/HANDOFF.md` Template
```markdown
# HANDOFF STATE
- **Timestamp:** [YYYY-MM-DD HH:MM]
- **Branch:** [current git branch]
- **Uncommitted changes:** [Yes/No — brief summary]

## 1. Active Goal
[1-2 sentences describing the exact feature, bugfix, or task in progress]

## 2. Completed (Do Not Redo)
- `[path/to/file]`: [what is implemented and verified]

## 3. Exact Stopping Point
- **File:** `[path/to/file:line_number]`
- **Status:** [e.g., partial implementation / failing test / pending refactor]
- **Context:** [concise technical note on what needs to happen next]

## 4. Next 3 Atomic Steps
1. [Immediate first action to execute upon resume]
2. [Second action]
3. [Third action]

## 5. Constraints & Gotchas
- [Critical rules, workarounds, or env quirks to keep in mind]
```

4. Confirm to the user in 2 lines that the checkpoint is saved and safe for reset.

---

## Workflow 2: Resume (After 5-Hour Limit Reset)
When asked to continue work in a fresh session:
1. **DO NOT scan the entire repository** or read unrelated files.
2. Read `.codex/HANDOFF.md` in the current project root. If it does not exist, notify the user and ask what task to start.
3. Run `git status -s` to verify the workspace matches the handoff state.
4. Read **only** the specific file(s) listed under `## 3. Exact Stopping Point`.
5. Output a brief 3-line status summary:
   > *Context restored from `.codex/HANDOFF.md`. Stopped at `[file:line]`. Starting Step 1: [description].*
6. Immediately begin executing **Step 1** unless the user instructs otherwise.
