# Claude Code MCP Integration Guide

## Overview
Claude Code connects to external tools and data sources through the Model Context Protocol (MCP), an open standard for AI-tool integrations. This enables access to hundreds of tools, databases, and APIs.

## Core Capabilities
With MCP servers connected, Claude Code can:
- Implement features from issue trackers and create pull requests
- Analyze monitoring data from error tracking systems
- Query databases using natural language
- Integrate design files into workflows
- Automate multi-step processes across platforms

## Installation Methods

**Three transport options exist:**

1. **HTTP Servers** (Recommended): Cloud-based services using remote endpoints
   - "Basic syntax: `claude mcp add --transport http <name> <url>`"

2. **SSE Servers** (Deprecated): Server-Sent Events for remote connections
   - "Basic syntax: `claude mcp add --transport sse <name> <url>`"

3. **Stdio Servers**: Local processes for system-level access
   - "Basic syntax: `claude mcp add --transport stdio <name> <command>`"
   - Requires `--` separator between Claude flags and server commands

## Configuration Management

**Scope hierarchy determines accessibility:**
- **Local**: Project-specific, private configurations (default)
- **Project**: Team-shared via `.mcp.json` file in version control
- **User**: Cross-project access for personal utilities

**Essential commands:**
- `claude mcp list` - View all configured servers
- `claude mcp get <name>` - Server details
- `claude mcp remove <name>` - Delete configuration
- `/mcp` - Check status within Claude Code

## Security Considerations

The documentation emphasizes: "Use third party MCP servers at your own risk - Anthropic has not verified correctness or security of all servers." Users should verify trustworthiness before installation, especially for servers handling untrusted content.

## Authentication

OAuth 2.0 support for cloud services. Users authenticate via `/mcp` command within Claude Code, with tokens stored securely and auto-refreshed.

## Enterprise Features

Administrators can deploy centralized configurations via `managed-mcp.json` to control server access organization-wide, including allowlists and denylists.

## Advanced Features

- **Resource references**: Use `@server:protocol://path` syntax in prompts
- **MCP prompts**: Servers expose slash commands like `/mcp__servername__promptname`
- **Output management**: Configurable token limits (default 25,000) via `MAX_MCP_OUTPUT_TOKENS`

## Popular Integrations

The guide lists 40+ pre-configured servers across categories: project management, payments, infrastructure, databases, design tools, and automation platforms.
