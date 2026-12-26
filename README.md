# codex-session-resume

A lightweight global skill for **OpenAI Codex** (and compatible Agent Skills tools) designed to survive **5-hour usage limit resets** without burning your fresh token budget re-indexing the codebase.

## Why?
When Codex hits its 5-hour rate limit, starting a new session usually forces the agent to re-read files, explore directories, and rebuild context—wasting up to 20–30% of your new window. `session-resume` creates a surgical `.codex/HANDOFF.md` snapshot before you pause and resumes at the exact file and line number when your limit resets.

## Global Installation

Copy the `session-resume` folder into your global Codex skills directory:

**Linux / macOS / Git Bash:**
```bash
mkdir -p ~/.codex/skills
cp -r session-resume ~/.codex/skills/
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path "\$env:USERPROFILE\.codex\skills"
Copy-Item -Recurse -Force "session-resume" "\$env:USERPROFILE\.codex\skills\"
```

*(Optional)* Add a trigger rule to your global `~/.codex/AGENTS.md`:
```markdown
- Always use the `session-resume` skill when I say "checkpoint" or "resume".
```

## Usage

**1. Before your limit runs out:**
> `Checkpoint before limit reset`
*(Generates `.codex/HANDOFF.md` with git state, exact stopping line, and next 3 steps.)*

**2. Five hours later (in a brand-new session):**
> `Resume`
*(Reads only `HANDOFF.md` and the active file, then immediately executes Step 1.)*

## License
MIT
