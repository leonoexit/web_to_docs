# Claude Code Settings: Complete Overview

## Core Configuration System

Claude Code employs a hierarchical settings structure accessible via the `/config` command. The system uses `settings.json` files at three levels: user (`~/.claude/settings.json`), project (`.claude/settings.json` and `.claude/settings.local.json`), and enterprise-managed (`managed-settings.json`).

## Permission Framework

The permissions system controls tool access through three mechanisms:

- **Allow lists**: Grant specific tool permissions
- **Deny lists**: Block sensitive file access and dangerous operations
- **Ask mode**: Request confirmation before executing flagged actions

As noted in the documentation, "Bash patterns are prefix matches" rather than regex patterns, which has important security implications.

## Configuration Hierarchy

Settings follow this precedence order from highest to lowest authority:

1. Enterprise managed policies
2. Command-line arguments
3. Local project settings
4. Shared project settings
5. User settings

## Key Settings Categories

**Authentication & API**: `apiKeyHelper`, `apiKeyForceRefresh`, custom headers, and multi-cloud provider support (Bedrock, Vertex, Azure AI Foundry)

**Behavioral Controls**: Model selection, output styles, status line customization, and hook configuration

**MCP Servers**: Approval settings for model context protocol servers with separate allowlists and denylists

**Sandbox Configuration**: Advanced isolation options for bash commands, including Unix socket access and proxy settings

## Plugin System

Plugins extend functionality through custom commands, agents, and hooks. Configuration includes:

- `enabledPlugins`: Per-plugin enable/disable switches
- `extraKnownMarketplaces`: Additional plugin sources with GitHub, Git, and local filesystem options

## Environment Variables

The system supports approximately 40 environment variables controlling authentication, model behavior, timeouts, and telemetry. Variables can be configured directly in `settings.json` under the `env` key.

## Available Tools

Claude Code accesses 11 primary tools including Bash execution, file operations (Read, Edit, Write), search capabilities (Grep, WebSearch), and specialized tools like NotebookEdit and TodoWrite. Each tool respects configured permission rules.
