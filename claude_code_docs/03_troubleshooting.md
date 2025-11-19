# Claude Code Troubleshooting Guide

## Installation Issues

**Windows/WSL Problems:**
The guide addresses three main WSL challenges. For OS detection errors, users should "Run `npm config set os linux` before installation" or install with specific flags. Node path issues occur when "WSL environment may be using a Windows installation of Node.js," requiring verification through `which` commands and potential reinstallation via package managers or nvm.

nvm version conflicts arise when both systems have installations. The solution involves ensuring nvm loads properly in shell configurations or adjusting PATH order to prioritize Linux versions.

**Linux/Mac Solutions:**
For permission or command-not-found errors, the guide recommends a "native installation that doesn't depend on npm or Node.js" using curl or PowerShell scripts. Users can alternatively run `claude migrate-installer` to relocate the installation locally without requiring elevated privileges.

## Permissions & Authentication

Authentication problems resolve through logging out (`/logout`), restarting the application, and completing re-authentication. Persistent issues may require "removes your stored authentication information and forces a clean login" by deleting the auth.json configuration file.

## Performance & Stability

High resource consumption can be managed by using `/compact` regularly, restarting between tasks, and adding large directories to `.gitignore`. Unresponsive states typically respond to Ctrl+C interruption.

Search functionality requires system ripgrep installation across various Linux distributions and Windows. WSL users experiencing slow searches should use more specific queries, move projects to Linux filesystems, or consider native Windows execution.

## IDE Integration

JetBrains IDE detection on WSL2 requires either Windows Firewall configuration allowing WSL2 subnet traffic or switching to mirrored networking mode via `.wslconfig`. ESC key issues in JetBrains terminals can be resolved through terminal settings adjustments.

## Markdown Generation

Generated markdown sometimes lacks language tags on code blocks. Solutions include requesting Claude add tags, implementing post-processing hooks, or manually reviewing output.

## Additional Support

Users experiencing unresolved issues can use `/bug` for direct reporting, consult GitHub repositories, run `/doctor` for diagnostics, or ask Claude about its capabilities.
