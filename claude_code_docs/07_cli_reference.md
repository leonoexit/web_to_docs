# Claude Code CLI Reference

## Core Commands

The CLI offers several interaction modes:

- **Interactive REPL**: Start with `claude` or `claude "query"` for an initial prompt
- **Print Mode**: Use `-p` flag to query and exit immediately
- **Piped Input**: Process files via `cat file | claude -p "query"`
- **Session Management**: Continue previous work with `-c` or resume by ID with `-r`
- **Updates**: Run `claude update` for the latest version
- **MCP Configuration**: Use `claude mcp` to set up Model Context Protocol servers

## Key Flags

**Behavior Customization:**
- `--add-dir` - Expand accessible working directories
- `--agents` - Define custom subagents via JSON configuration
- `--allowedTools` / `--disallowedTools` - Control tool permissions
- `--permission-mode` - Set initial permission handling approach

**Output Control:**
- `--print` / `-p` - Non-interactive response delivery
- `--output-format` - Choose between text, JSON, or stream-JSON formats
- `--json-schema` - Enforce structured output validation
- `--verbose` - Enable detailed turn-by-turn logging

**System Prompt Options:**
Three mutually-exclusive approaches exist. The `--append-system-prompt` method "adds specific instructions while keeping default Claude Code behavior," making it suitable for most scenarios. `--system-prompt` provides "complete control," while `--system-prompt-file` loads prompts from external files.

**Advanced Features:**
- `--max-turns` - Limit agentic iterations
- `--model` - Specify model version (sonnet, opus, haiku)
- `--include-partial-messages` - Capture streaming events
- `--dangerously-skip-permissions` - Bypass consent checks
