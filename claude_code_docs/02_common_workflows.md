# Claude Code Common Workflows

This comprehensive guide covers essential workflows for Claude Code users across various development tasks.

## Core Workflows Covered

**Understanding Codebases**: The document explains how to gain quick overviews of project structure by navigating to the root directory, launching Claude Code, and asking high-level questions before diving into specific architectural patterns and data models.

**Bug Fixing**: Users can share error messages with Claude, request fix recommendations, and apply suggested solutions. The guide emphasizes providing reproduction steps and stack traces.

**Code Refactoring**: The workflow involves identifying deprecated API usage, getting modernization recommendations, applying changes safely, and verifying results through testing.

**Specialized Subagents**: Claude Code can automatically delegate tasks to specialized agents or users can explicitly request them. Teams can create custom agents in `.claude/agents/` for sharing.

**Plan Mode**: Described as ideal for "multi-step implementation" and "code exploration," this read-only mode allows safe codebase analysis using `--permission-mode plan` or toggling with Shift+Tab.

**Testing Workflows**: The process covers identifying untested functions, generating test scaffolding, adding edge case tests, and verifying functionality.

**Pull Requests & Documentation**: Users can summarize changes, generate PR descriptions, identify undocumented code, and add proper comments in preferred styles.

**Image Analysis**: Images can be dragged, pasted, or referenced to help analyze UI elements, errors, and design mockups.

**File References**: The `@` symbol quickly includes files or directories without waiting for Claude to read them independently.

**Extended Thinking**: Activated via Tab or specific prompts, this feature enhances reasoning for complex architectural decisions and challenging debugging scenarios.

**Session Resumption**: `--continue` resumes the most recent conversation while `--resume` displays an interactive picker for selecting previous sessions.

**Parallel Sessions**: Git worktrees enable simultaneous independent Claude Code instances with complete isolation.

**Unix Integration**: Claude functions as a command-line utility supporting pipes and structured output formats (text, JSON, stream-JSON).

**Custom Commands**: Teams create reusable slash commands in `.claude/commands/` with optional `$ARGUMENTS` placeholders for flexible inputs.
