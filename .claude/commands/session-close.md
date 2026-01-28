---
description: Close the development session with comprehensive summary, notes, and git commit
---

You are closing a development session. Follow these steps systematically:

## 1. Session Summary
Review the entire conversation history and create a comprehensive summary including:
- What was discussed and decided
- What changes were made (files created, modified, deleted)
- Key technical decisions and why they were made
- Any problems encountered and how they were solved
- Current state of the project
- Next steps or TODOs identified

## 2. Update Session Notes
Ensure the notes structure exists:
- If the `notes/` directory doesn't exist, create it
- If `notes/sessions.md` doesn't exist, create it with a header:
  ```markdown
  # Session Notes

  This file contains chronological session logs for this project. Each session entry is created automatically by `/session-close`.

  ---
  ```

Append to `notes/sessions.md` with:
- Date and timestamp
- Session summary (from step 1)
- File changes made during this session
- Key learnings or insights
- Links to specific commits

Format:
```markdown
## Session: YYYY-MM-DD HH:MM

### Summary
[Comprehensive summary here]

### Changes Made
- File: path/to/file - [description]
- File: path/to/file2 - [description]

### Key Decisions
- [Decision 1 and rationale]
- [Decision 2 and rationale]

### Next Steps
- [ ] [Action item 1]
- [ ] [Action item 2]

---
```

## 3. Check Core Documentation Files
Review and update if needed:
- **CLAUDE.md**: Update with new commands, architecture changes, or development practices discovered this session
- **README.md**: Update if functionality changed or new setup steps added
- Any other relevant documentation files

## 4. Git Commit and Push
After ensuring all changes are documented:

### Check for changes
1. Run `git status` to see all changes
2. If there are no changes to commit:
   - Inform the user "No changes to commit this session"
   - Skip to step 5 (Final Report)
3. Run `git diff` to review changes

### Commit
4. Create a meaningful commit message that:
   - Summarizes what was accomplished
   - References key changes
   - Is clear for future reference
5. Stage and commit all changes with the summary
6. Use the standard commit format with Claude Code attribution

### Push (with user confirmation)
7. Check if a remote is configured (`git remote -v`)
   - If no remote: Skip push, inform user "No remote configured - changes committed locally only"
8. Ask the user: "Ready to push to remote? (yes/no)"
   - If yes: Push to remote
   - If no: Inform user changes are committed locally and can be pushed later with `git push`
9. If push fails:
   - Check for common issues (authentication, network, branch protection)
   - Inform user of the error and suggest solutions
   - Confirm changes are still committed locally

## 5. Final Report
Provide the user with:
- Confirmation of what was committed
- Summary of session notes created
- Any documentation updated
- The commit hash and push status
- A brief "session closed" confirmation

Be thorough but efficient. The goal is to ensure nothing is lost and the project state is fully documented for future sessions.