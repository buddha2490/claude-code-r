# Claude Code Course Outline

## Module 1: Introduction and Setup

### 1.1 What is Claude Code?
- Overview and capabilities
- Comparison with other AI coding assistants
- Use cases and ideal workflows

### 1.2 Installation and Configuration
- System requirements
- Installation process
- Initial configuration
- Authentication and API setup

### 1.3 Interface and Basic Usage
- CLI interface overview
- Starting and managing sessions
- Basic commands and syntax
- Understanding responses and output formatting

## Module 2: Foundational Concepts

### 2.1 How Claude Code Works
- Model architecture (Sonnet vs Opus)
- Context windows and token budgets
- Tool-based interaction model
- Request-response cycle

### 2.2 Communication Patterns
- Effective prompt writing
- Providing context
- Asking for clarifications
- Iterative refinement

### 2.3 Working Directory and Project Context
- Understanding the working directory
- Git repository detection
- Project environment awareness
- File path conventions (absolute vs relative)

## Module 3: Core File Operations

### 3.1 Reading Files
- Read tool fundamentals
- Reading partial files (offset and limit)
- Reading images and multimodal content
- Reading Jupyter notebooks
- When to use Read vs other tools

### 3.2 Writing and Editing Files
- Write tool for new files
- Edit tool for modifications
- String replacement strategies
- Preserving formatting and indentation
- Replace all functionality

### 3.3 File Discovery
- Glob tool for pattern matching
- Common glob patterns
- Finding files efficiently
- When to use Glob vs Grep

### 3.4 Content Search
- Grep tool fundamentals
- Regular expression patterns
- Output modes (content, files_with_matches, count)
- Context lines (-A, -B, -C flags)
- Case sensitivity and multiline matching
- Type filters and glob filters

## Module 4: Terminal Integration

### 4.1 Bash Tool Basics
- Running shell commands
- Command syntax and quoting
- Timeout management
- Output handling

### 4.2 Background Processes
- Running commands in background
- Monitoring output with BashOutput
- Managing long-running processes
- Killing background shells

### 4.3 Command Composition
- Parallel vs sequential execution
- Using && for dependent commands
- When to use ; vs &&
- Maintaining working directory

### 4.4 Best Practices
- When NOT to use Bash (file operations)
- Security considerations
- Handling file paths with spaces
- Common pitfalls and solutions

## Module 5: Task Management and Planning

### 5.1 Todo List System
- TodoWrite tool overview
- When to use todo lists
- Task states (pending, in_progress, completed)
- Task descriptions (content vs activeForm)
- Real-time task tracking

### 5.2 Plan Mode
- What is Plan Mode?
- When to use Plan Mode
- Creating implementation plans
- ExitPlanMode tool
- Plan approval workflow

### 5.3 Multi-step Workflows
- Breaking down complex tasks
- Managing dependencies between tasks
- Progress tracking and visibility
- Handling errors and blockers

## Module 6: Advanced Agent System

### 6.1 Understanding Agents
- What are specialized agents?
- Agent types and capabilities
- When to use agents vs direct tools
- Stateless nature of agents

### 6.2 Agent Types
- general-purpose agent
- Explore agent (codebase exploration)
- project-initializer agent
- nodejs-code-reviewer agent
- statusline-setup agent
- output-style-setup agent

### 6.3 Working with Agents
- Launching agents with Task tool
- Providing effective prompts to agents
- Parallel agent execution
- Retrieving agent results
- Agent best practices

### 6.4 Explore Agent Deep Dive
- When to use Explore vs direct search
- Thoroughness levels (quick, medium, very thorough)
- Codebase architecture questions
- Pattern and keyword searches

## Module 7: Git and GitHub Integration

### 7.1 Git Workflows
- Git Safety Protocol
- Checking repository status
- Staging files
- When NOT to use git commands

### 7.2 Creating Commits
- Commit message best practices
- Pre-commit hook handling
- Co-authoring commits
- Amending commits safely

### 7.3 Pull Requests
- Creating pull requests with gh CLI
- PR description formatting
- Branch management
- Push workflows

### 7.4 GitHub CLI Integration
- Using gh commands through Bash
- Working with issues
- Managing checks and releases
- Repository operations

## Module 8: Project Documentation

### 8.1 CLAUDE.md Files
- Purpose and benefits
- What to include
- What NOT to include
- Maintaining CLAUDE.md over time

### 8.2 Project Initialization
- Standard project structures
- Git and GitHub setup
- Documentation templates
- Initial commit practices

### 8.3 Code References
- file_path:line_number pattern
- Linking to source locations
- Effective code navigation

## Module 9: Customization and Extension

### 9.1 Slash Commands
- What are slash commands?
- Custom command files (.claude/commands/)
- SlashCommand tool usage
- Creating effective slash commands
- Built-in vs custom commands

### 9.2 Skills
- What are skills?
- Available skills
- Skill tool usage
- When to use skills vs slash commands

### 9.3 Hooks
- Understanding hooks system
- user-prompt-submit-hook
- Event-driven workflows
- Hook configuration in settings
- Responding to hook feedback

### 9.4 Settings and Configuration
- Settings files (.claude/settings.local.json)
- User preferences
- Environment-specific configurations
- Statusline customization

## Module 10: Model Context Protocol (MCP)

### 10.1 MCP Overview
- What is MCP?
- MCP servers and tools
- Benefits of MCP integration

### 10.2 Using MCP Tools
- Identifying MCP-provided tools (mcp__ prefix)
- When to prefer MCP tools
- MCP web fetch capabilities
- Available MCP servers

### 10.3 Installing MCP Servers
- MCP server setup
- Configuration and connection
- Troubleshooting MCP issues

## Module 11: Specialized Features

### 11.1 Multimodal Capabilities
- Reading images
- Screenshots and visual content
- Working with visual data

### 11.2 Jupyter Notebooks
- Reading notebook contents
- NotebookEdit tool
- Cell operations (replace, insert, delete)
- Cell types (code vs markdown)

### 11.3 Web Fetching
- WebFetch tool overview
- Fetching and analyzing web content
- URL handling and redirects
- Cache behavior
- Limitations and workarounds

### 11.4 Ask User Questions
- AskUserQuestion tool
- Gathering requirements during execution
- Multiple choice questions
- Multi-select options
- Clarifying ambiguous instructions

## Module 12: Performance and Optimization

### 12.1 Parallel Execution
- When to use parallel tool calls
- Independent vs dependent operations
- Maximizing efficiency
- Examples and patterns

### 12.2 Token Management
- Understanding token budgets
- Token usage monitoring
- Optimizing context usage
- When to use agents to reduce context

### 12.3 Efficient Searching
- Choosing the right search tool
- Grep vs Glob vs Explore agent
- Speculative parallel searches
- Head limits and output management

## Module 13: Best Practices and Patterns

### 13.1 Effective Collaboration
- Clear communication
- Providing feedback
- Iterative development
- Managing expectations

### 13.2 Common Pitfalls
- Avoiding redundant file reads
- Not using echo/printf for communication
- File operation anti-patterns
- Security considerations

### 13.3 Code Quality
- When to use code review agents
- Testing workflows
- Documentation practices
- Maintaining code standards

### 13.4 Troubleshooting
- Debugging failed operations
- Understanding error messages
- Getting help and support
- Filing issues on GitHub

## Module 14: Real-World Projects

### 14.1 Project Setup
- Initializing new projects
- Repository structure
- Documentation setup
- CI/CD integration

### 14.2 Feature Development
- Planning features
- Implementation workflows
- Testing and validation
- PR creation and review

### 14.3 Debugging and Maintenance
- Finding and fixing bugs
- Refactoring code
- Updating dependencies
- Managing technical debt

### 14.4 Team Collaboration
- Shared CLAUDE.md practices
- Consistent workflows
- Code review patterns
- Knowledge sharing

## Module 15: Advanced Topics

### 15.1 Security and Safety
- Authorized security testing
- Security tool usage policies
- Safe git operations
- Handling sensitive information

### 15.2 Language-Specific Workflows
- Node.js projects
- Python projects
- R projects
- Other language ecosystems

### 15.3 Integration Patterns
- Docker and containers
- Database operations
- API development
- Testing frameworks

### 15.4 Future of Claude Code
- Upcoming features
- Community contributions
- Providing feedback
- Staying updated

## Appendices

### A. Command Reference
- Quick reference for all tools
- Common command patterns
- Keyboard shortcuts

### B. Troubleshooting Guide
- Common errors and solutions
- Network and connectivity issues
- Performance problems

### C. Resources
- Official documentation
- Community forums
- Example projects
- Related tools

### D. Glossary
- Key terms and definitions
- Tool names and purposes
- Acronyms and abbreviations
