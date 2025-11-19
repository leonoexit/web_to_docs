# Google Antigravity - Getting Started Guide

## System Requirements

### Operating Systems

**macOS**
- macOS versions with Apple security update support
- Typically: current and two previous versions
- Minimum: Version 12 (Monterey)
- Note: X86 is NOT supported (Apple Silicon only)

**Windows**
- Windows 10 (64-bit)
- Windows 11 recommended

**Linux**
- glibc >= 2.28
- glibcxx >= 3.4.25
- Compatible distributions:
  - Ubuntu 20.04 or later
  - Debian 10 or later
  - Fedora 36 or later
  - RHEL 8 or later

### Hardware Requirements

- **RAM**: 4GB+ recommended (8GB+ for optimal performance)
- **Storage**: Sufficient space for IDE and project files
- **Internet**: Required (no offline functionality)

### Prerequisites

- Google Account (required for authentication)
- Basic programming knowledge recommended
- Familiarity with command-line interfaces helpful

## Installation

### Download

1. Visit **antigravity.google/download**
2. Select your operating system
3. Download the installer

### Installation by Platform

**macOS**
- Download the .dmg installer
- Open the installer and drag to Applications folder
- Launch Antigravity from Applications

**Windows**
- Download the .exe installer
- Run the installer with administrator privileges
- Follow the installation wizard
- Launch from Start Menu or Desktop shortcut

**Linux - Debian/Ubuntu**
```bash
# Installation command will be provided at download page
# Example format (actual commands may vary):
sudo dpkg -i antigravity-*.deb
```

**Linux - RPM-based (Fedora, RHEL)**
```bash
# Installation command will be provided at download page
# Example format (actual commands may vary):
sudo rpm -i antigravity-*.rpm
```

## Initial Setup

### 1. Launch Antigravity

Open the application from your applications menu or command line.

### 2. Authentication

- Sign in with your Google Account
- Grant necessary permissions for the IDE
- Complete the authentication flow

### 3. Interface Overview

Upon first launch, you'll see:
- **Agent Manager** - Dashboard for managing AI agents
- **Editor** - Code editing interface
- **Terminal** - Integrated terminal panel
- **Browser Preview** - Embedded Chrome browser

## First Steps

### Opening the Agent Manager

**From Editor:**
- Click the button on the top bar, OR
- Use keyboard shortcut: **Cmd + E** (Mac) / **Ctrl + E** (Windows/Linux)

### Creating Your First Project

1. **Start a New Agent Session**
   - Open the Agent Manager
   - Describe your project in natural language
   - Example: "Create a React todo app with local storage"

2. **Review the Plan**
   - Agent will create a task list and implementation plan
   - Review the artifacts generated
   - Provide feedback or approve the plan

3. **Watch the Agent Work**
   - Agent will execute the plan across editor, terminal, and browser
   - Monitor progress through artifacts
   - See real-time updates in all three surfaces

4. **Validate Results**
   - Review code in the editor
   - Check browser preview for UI/UX
   - Run tests in terminal
   - Examine screenshots and recordings

### Basic Workflow

```
1. Describe Task → 2. Agent Plans → 3. Agent Executes → 4. Review Artifacts → 5. Provide Feedback → 6. Agent Refines
```

## Interface Navigation

### Multi-Pane Layout

**Natural Language Prompt Window**
- Enter high-level task descriptions
- Ask questions about your codebase
- Request changes or improvements

**Code Editor**
- View and edit generated code
- Traditional IDE features available
- Syntax highlighting and autocomplete

**Terminal Panel**
- Execute commands manually
- Monitor agent's terminal operations
- Run custom scripts

**Browser Preview**
- Test web applications in real-time
- View agent-captured screenshots
- Watch recorded browser interactions

### Keyboard Shortcuts

- **Cmd/Ctrl + E** - Open/Close Agent Manager
- Additional shortcuts available in preferences (check within IDE)

## Tips for Success

### Writing Effective Prompts

**Be Specific**
- ❌ "Build a website"
- ✓ "Build a React e-commerce website with product listing, cart, and checkout pages using Tailwind CSS"

**Provide Context**
- Mention technologies, frameworks, or patterns you prefer
- Specify any constraints or requirements
- Reference existing code structure if applicable

**Break Down Complex Tasks**
- Start with high-level features
- Let the agent create subtasks
- Provide feedback iteratively

### Best Practices

1. **Review Artifacts Regularly**
   - Don't let agents run unchecked for too long
   - Validate plans before full execution
   - Catch issues early through screenshots and recordings

2. **Use Comments for Feedback**
   - Leave specific comments on artifacts
   - Point out issues or suggest improvements
   - Agents incorporate feedback without disrupting workflow

3. **Leverage Knowledge Retention**
   - Agents learn from previous sessions
   - Reference past work for consistency
   - Build on established patterns

4. **Start Small**
   - Begin with simpler projects to understand capabilities
   - Gradually tackle more complex applications
   - Learn the agent's strengths and limitations

## Recommended Learning Path

### Phase 1: Exploration (Day 1-2)
- Install and set up Antigravity
- Build a simple "Hello World" web app
- Explore the three surfaces (editor, terminal, browser)
- Review artifacts generated by agents

### Phase 2: Simple Projects (Week 1)
- Build a todo application
- Create a portfolio website
- Develop a simple API
- Practice giving feedback through artifacts

### Phase 3: Intermediate Projects (Week 2-3)
- Full-stack application with database
- Integration with external APIs
- Implement authentication
- Deploy to cloud platform

### Phase 4: Advanced Usage (Week 4+)
- Manage multiple agents simultaneously
- Complex microservices architecture
- Automated testing and CI/CD
- Large-scale refactoring projects

## Video Tutorial

Google provides an official **14-minute video tutorial** on YouTube by product engineer Kevin Hou demonstrating:
- Basic interface navigation
- Creating a flight tracker application
- Agent workflow from start to finish
- Best practices and tips

Search for: **"Learn the basics of Google Antigravity"** on YouTube

## Getting Help

### During Public Preview

- **Rate Limits**: Generous limits refresh every 5 hours
- **Support**: Available through Google Cloud support channels
- **Community**: Developer forums and discussions
- **Documentation**: antigravity.google/docs

### Common Issues

**Agent Overload Errors**
- May occur during high-traffic periods (launch phase)
- Wait a few minutes and retry
- Consider using off-peak hours

**Performance Optimization**
- Close unused agent sessions
- Monitor system resources
- Ensure stable internet connection

## Next Steps

Once comfortable with basics:
1. Explore advanced agent configurations
2. Try different AI models (Claude, GPT-4o)
3. Integrate with existing projects
4. Experiment with Mission Control for multi-agent workflows
5. Join the developer community to share experiences

For detailed feature documentation, see: **02_features_and_capabilities.md**
For technical architecture details, see: **04_architecture.md**
