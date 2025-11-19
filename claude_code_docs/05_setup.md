# Claude Code Setup Guide

## Core Requirements
The system needs macOS 10.15+, Ubuntu 20.04+/Debian 10+, or Windows 10+ with WSL or Git for Windows. Users require "4GB+ RAM," Node.js 18+, internet connectivity, and residency in an "Anthropic supported country."

## Installation Methods

**Native Installation (Recommended):**
Three approaches are offered—Homebrew for macOS/Linux users, shell scripts for macOS/Linux/WSL, and PowerShell or CMD scripts for Windows environments.

**NPM Alternative:**
Global installation is available via Node.js: `npm install -g @anthropic-ai/claude-code`

## Authentication Options

Three pathways exist: Claude Console (requires "active billing at console.anthropic.com"), Claude App Pro/Max subscriptions for unified access, or enterprise platforms like "Amazon Bedrock, Google Vertex AI, or Azure AI Foundry."

## Windows-Specific Setup

WSL 1 and 2 are both supported. Native Windows users should install Git for Windows and can configure bash paths via environment variables for portable Git installations.

## Updates & Maintenance

The tool features automatic background updates occurring at startup and periodically during operation. Users can disable this via the "DISABLE_AUTOUPDATER" environment variable or manually update using `claude update`.

## Additional Guidance

Running `claude doctor` verifies installation details. The native binary approach eliminates Node.js dependencies and improves updater reliability compared to npm-based installations.
