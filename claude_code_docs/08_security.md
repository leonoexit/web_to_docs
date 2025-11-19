# Claude Code Security Overview

## Core Security Architecture

Claude Code implements a **permission-based system** where read-only access is the default. The platform requires explicit user approval for sensitive operations like file editing, test execution, and command running. Users can grant one-time or automatic permissions based on their needs.

## Key Protection Mechanisms

**Sandboxing & Access Control:**
The system confines write operations to the project's starting folder and subdirectories, preventing modifications to parent directories without authorization. Bash commands run in isolated sandboxes with filesystem and network boundaries.

**Against Prompt Injection Attacks:**
Claude Code deploys multiple defenses including a permission system for sensitive tasks, context-aware analysis to spot harmful instructions, input sanitization, and a command blocklist that blocks tools like "curl" and "wget" by default.

**Data Privacy:**
Information retention follows limited windows (details at Anthropic's Privacy Center). Session data access is restricted, and consumer users control training preferences through their privacy settings.

## Operational Safeguards

- Network requests require user approval initially
- Web fetch operations use separate context windows
- First-time codebases and new MCP servers need trust verification
- Suspicious bash commands require manual review despite prior allowlisting
- Complex commands include natural language explanations
- API credentials are encrypted for secure storage

## Windows-Specific Warning

"When running Claude Code on Windows, we recommend against enabling WebDAV...WebDAV may allow Claude Code to trigger network requests to remote hosts, bypassing the permission system."

## Best Practices for Users

1. Review all suggested commands before approval
2. Avoid piping untrusted content directly into Claude
3. Verify changes to critical files
4. Use virtual machines when handling external web services
5. Report suspicious activity via `/bug`
6. Regularly audit permissions with `/permissions`

## Cloud Execution Security

Cloud-based sessions operate within isolated Anthropic-managed virtual machines with limited network access, secure credential handling through scoped proxies, restricted git operations to current branches, and automatic environment cleanup post-session.

## Vulnerability Reporting

Security issues should be reported through Anthropic's HackerOne program without public disclosure, including reproduction steps and allowing adequate remediation time.
