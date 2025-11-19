# Visual Studio Code Extension for Claude Code

## Overview
Claude Code integrates with Visual Studio Code through a native extension (beta) and CLI integration, enabling developers to leverage AI-assisted coding directly within their IDE.

## VS Code Extension (Beta)

### Core Capabilities
The extension provides a "Dedicated Claude Code sidebar panel accessed via the Spark icon" with several key features:

- **Real-time visualization**: Watch Claude's modifications as they happen through a graphical interface
- **Plan review mode**: "Review and edit Claude's plans before accepting them"
- **Automatic application**: Option to apply changes without manual intervention
- **Extended thinking toggle**: Available in the prompt input area
- **File operations**: "@-mention files or attach files and images using the system file picker"
- **Multi-session support**: Run several conversations simultaneously
- **Command access**: Most CLI slash commands work directly in the extension
- **Conversation management**: Retrieve prior exchanges easily

### Requirements
VS Code version 1.98.0 or higher is necessary for operation.

### Setup Process
Installation involves downloading from the Visual Studio Code Extension Marketplace. Users then click the Spark icon to launch the Claude Code panel and begin prompting as they would in terminal mode.

## Third-Party Provider Configuration

The extension supports Amazon Bedrock, Azure AI Foundry, and Google Vertex AI. Configuration occurs through VS Code settings by adding environment variables for authentication and regional settings.

Key variables include `CLAUDE_CODE_USE_BEDROCK`, `AWS_REGION`, `ANTHROPIC_FOUNDRY_API_KEY`, and model override options like `ANTHROPIC_MODEL`.

## Currently Unavailable Features

Several capabilities remain under development, including "MCP server and Plugin configuration UI," subagents setup, checkpoints, and conversation rewinding. The `/rewind` command and tab completion are also pending implementation.

## Security Guidance

The extension poses potential risks in auto-edit mode. Recommendations include enabling VS Code Restricted Mode for untrusted projects and using manual approval workflows.

## Legacy CLI Integration

Earlier integration allows terminal-based Claude Code to communicate with VS Code, automatically sharing selection context and displaying diffs within the editor rather than the terminal.
