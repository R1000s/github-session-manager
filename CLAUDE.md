# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## Project Overview

GitHub Session Manager is a session management system for AI-assisted development. It provides automated session tracking, documentation, and git workflow management through Claude Code slash commands.

## Session Management Commands

### `/session-start`
Initializes a new development session:
- Checks git repository status and configuration
- Syncs with remote if behind
- Reviews previous session notes from `notes/sessions.md`
- Creates notes structure if missing
- Presents context from previous session

### `/session-close`
Closes the current development session:
- Creates comprehensive summary of all work done
- Updates `notes/sessions.md` with detailed session log
- Reviews and updates core documentation
- Commits all changes with meaningful commit message
- Asks for confirmation before pushing
- Handles edge cases gracefully

## Architecture

### Session Notes Structure
- **`notes/sessions.md`**: Main session log file containing chronological entries
- Each session entry includes: date/time, summary, changes made, key decisions, and next steps
- Serves as project memory across sessions
- Auto-created on first use

### Slash Commands
- **Global location:** `~/.claude/commands/` (works in any project)
- Markdown files with front-matter metadata
- Contain detailed prompts for Claude Code to follow

## Installation

Commands should be copied to `~/.claude/commands/` for global availability across all projects.
