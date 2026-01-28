---
description: Start a new development session with project initialization and setup
---

You are starting a new development session. Follow these steps systematically:

## 1. Project Assessment
Check the current state:
- Is this a git repository? (`git status`)
- Does it have a remote configured? (`git remote -v`)
- **Check if local repo is synced with remote:**
  - Run `git fetch` to update remote tracking branches
  - Check if local branch is behind: `git status` will show "Your branch is behind..."
  - If behind remote, inform user and run `git pull` to sync
  - If there are conflicts, alert user and ask how to proceed
- Are there uncommitted changes from a previous session?
- What core files exist? (README.md, CLAUDE.md, package.json, etc.)

## 2. Initialize Git Repository (if needed)
If not a git repository:
1. Initialize with `git init`
2. Ask the user for:
   - Project name
   - Repository URL (if they want to connect to GitHub)
   - Initial branch name preference (main/master)
3. Configure remote if URL provided
4. Create .gitignore if appropriate for the project type

## 3. Check/Create Core Files
Ensure essential files exist:
- **README.md**: Create if missing, with project name and basic description
- **CLAUDE.md**: Create if missing, with project structure guidance
- **.gitignore**: Create if missing and relevant

Ask the user about the project:
- What programming language/framework?
- What's the purpose of this project?
- Any specific structure or conventions they want to follow?

## 4. Review Previous Session (if applicable)
Check for `notes/sessions.md`:
- If the `notes/` directory doesn't exist, create it
- If `notes/sessions.md` doesn't exist, create it with a header:
  ```markdown
  # Session Notes

  This file contains chronological session logs for this project. Each session entry is created automatically by `/session-close`.

  ---
  ```
- If it exists, read the last session entry
- Identify any pending next steps or TODOs
- Summarize what was last worked on
- Present this to the user so they know where they left off

## 5. Session Initialization
Create a new session entry in `notes/sessions.md`:
```markdown
## Session: YYYY-MM-DD HH:MM

### Starting State
[Brief description of project state at session start]

### Goals for This Session
[Will be filled in based on user's stated objectives]

---
```

## 6. Report to User
Provide:
- Current project status
- Git status and remote configuration
- Summary of previous session (if exists)
- Confirmation that session is initialized and ready
- Ask what they want to work on this session

Be helpful and set up the user for a productive session.