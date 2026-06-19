# Awesome Claude Code [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources, plugins, tips, and community projects for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) - Anthropic's agentic coding tool that lives in your terminal.

Claude Code is an agentic coding assistant that understands your entire codebase, runs terminal commands, edits files, and creates commits - all from a single CLI interface powered by Claude.

## Contents

- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [CLAUDE.md Examples](#claudemd-examples)
- [MCP Servers](#mcp-servers)
- [Hooks](#hooks)
- [Custom Slash Commands](#custom-slash-commands)
- [Workflows & Patterns](#workflows--patterns)
- [Tips & Tricks](#tips--tricks)
- [SDK & Programmatic Usage](#sdk--programmatic-usage)
- [GitHub Actions](#github-actions)
- [IDE Integration](#ide-integration)
- [Community Tools](#community-tools)
- [Articles & Tutorials](#articles--tutorials)
- [Videos](#videos)
- [Community](#community)

---

## Getting Started

- [Official Documentation](https://docs.anthropic.com/en/docs/claude-code/overview) - Anthropic's official Claude Code docs.
- [Installation Guide](https://docs.anthropic.com/en/docs/claude-code/overview#installation) - Install via `npm install -g @anthropic-ai/claude-code`.
- [Quickstart](https://docs.anthropic.com/en/docs/claude-code/overview#quickstart) - Get up and running in 2 minutes.
- [Best Practices](https://docs.anthropic.com/en/docs/claude-code/overview#best-practices) - Official tips for getting the best results.
- [Claude Code Interactive Tutorial](https://docs.anthropic.com/en/docs/claude-code/tutorials) - Step-by-step tutorial for common tasks.
- [Claude for OSS](https://claude.com/contact-sales/claude-for-oss) - Free access for open source maintainers.
- [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook) - Code examples and recipes.
- [Claude Agent SDK](https://github.com/anthropics/agent-sdk) - Build custom agents.

### First Run

```bash
npm install -g @anthropic-ai/claude-code
claude                              # Start interactive session
claude "fix the bug in auth.ts"     # One-shot command
claude -p "explain this codebase"   # Print mode (no file changes)
```

### Essential Commands

| Command | Description |
|---------|-------------|
| `/help` | Show all commands |
| `/clear` | Clear conversation |
| `/compact` | Compress context to free tokens |
| `/cost` | Show token usage |
| `/memory` | Edit CLAUDE.md |
| `/init` | Create project CLAUDE.md |

---

## Configuration

### Settings Files

| File | Scope | Description |
|------|-------|-------------|
| `~/.claude/settings.json` | Global | User-wide permissions, model, theme |
| `.claude/settings.json` | Project | Checked into git, shared with team |
| `.claude/settings.local.json` | Local | Personal overrides (gitignored) |
| `CLAUDE.md` | Project | Project instructions (checked into git) |
| `~/.claude/CLAUDE.md` | Global | Instructions for all projects |

### Key Settings

```json
{
  "permissions": {
    "allow": [
      "Bash(npm test)",
      "Bash(npm run lint)",
      "Bash(git *)",
      "Read",
      "Glob",
      "Grep"
    ],
    "deny": [
      "Bash(rm -rf *)"
    ]
  }
}
```

### Environment Variables

| Variable | Purpose |
|----------|---------|
| `ANTHROPIC_API_KEY` | API key for direct API usage |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | Max output tokens per response |
| `CLAUDE_CODE_USE_BEDROCK` | Use AWS Bedrock as provider |
| `CLAUDE_CODE_USE_VERTEX` | Use Google Vertex as provider |
| `DISABLE_PROMPT_CACHING` | Disable prompt caching |

---

## CLAUDE.md Examples

CLAUDE.md files are project instruction files that Claude Code reads automatically. They are the primary way to give Claude persistent context about your project.

### Best Practices

- Keep CLAUDE.md concise and actionable - Claude reads it on every session.
- Use hierarchy: `~/.claude/CLAUDE.md` (global) > repo root `CLAUDE.md` > subdirectory `CLAUDE.md`.
- Include: build/test commands, code conventions, architecture overview, common gotchas.
- Avoid: lengthy prose, entire API docs, information Claude can discover itself.

### Starter Template

```markdown
# Project Name

## Build & Test
- `npm run build` - Build the project
- `npm test` - Run all tests
- `npm run test:unit -- path/to/test` - Run a single test

## Architecture
- src/components/ - React components
- src/hooks/ - Custom React hooks
- src/services/ - API service layer

## Conventions
- Use TypeScript strict mode
- Components use PascalCase, utilities use camelCase
- All PRs need tests
- Prefer composition over inheritance
```

### Monorepo Template

```markdown
# Monorepo Name

## Packages
- packages/core - Shared utilities (published to npm)
- packages/web - Next.js web app
- packages/mobile - React Native app
- packages/api - Express API server

## Commands
- `pnpm -F @org/web dev` - Start web dev server
- `pnpm -F @org/api test` - Run API tests
- `pnpm run build:all` - Build everything

## Conventions
- Shared types live in packages/core/types/
- Database migrations: packages/api/migrations/
- Never import from packages/web in packages/core
```

### CLI Tool Template (Go)

```markdown
## Stack
Go 1.22, cobra for CLI, no external dependencies where possible

## Build
- `go build -o bin/tool .`
- `go test ./...`

## Conventions
- Follow Effective Go
- Table-driven tests
- Accept interfaces, return structs
- Use `fmt.Errorf("context: %w", err)` for error wrapping
```

### Mobile App Template (React Native)

```markdown
## Stack
React Native 0.75, Expo SDK 52, TypeScript, Zustand, React Query

## Commands
- `npx expo start` - Dev server
- `npm test` - Jest tests
- `npx expo prebuild` - Native build

## Conventions
- Use Expo Router for navigation
- Screens in app/ directory
- Shared components in src/components/
```

---

## MCP Servers

Model Context Protocol servers extend Claude Code with additional capabilities. Configure in settings or via `claude mcp add`.

### Official / First-Party

| Server | Description |
|--------|-------------|
| [Filesystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) | Enhanced file operations with sandboxing |
| [GitHub](https://github.com/modelcontextprotocol/servers/tree/main/src/github) | GitHub API integration (issues, PRs, repos) |
| [PostgreSQL](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres) | Query PostgreSQL databases directly |
| [Puppeteer](https://github.com/modelcontextprotocol/servers/tree/main/src/puppeteer) | Browser automation and screenshots |
| [Slack](https://github.com/modelcontextprotocol/servers/tree/main/src/slack) | Read and send Slack messages |
| [Brave Search](https://github.com/modelcontextprotocol/servers/tree/main/src/brave-search) | Web search integration |

### Community MCP Servers

| Server | Description |
|--------|-------------|
| [Context7](https://github.com/upstash/context7) | Up-to-date documentation for any library, on-demand |
| [Playwright](https://github.com/anthropics/anthropic-quickstarts/tree/main/mcp-playwright) | Browser automation via Playwright |
| [Supabase](https://github.com/supabase/mcp) | Manage Supabase projects, queries, schema |
| [Linear](https://github.com/linear/linear-mcp) | Manage Linear issues and projects |
| [Sentry](https://github.com/getsentry/sentry-mcp) | Query Sentry error tracking data |
| [Notion](https://github.com/makenotion/notion-mcp) | Read and write Notion pages and databases |
| [Firebase](https://github.com/anthropics/anthropic-quickstarts/tree/main/mcp-firebase) | Firebase project management |
| [Pinecone](https://github.com/pinecone-io/pinecone-mcp) | Vector database operations |
| [Figma](https://github.com/nichochar/open-figma-mcp) | Access Figma design files |
| [val.town](https://docs.val.town/integrations/model-context-protocol/) | Run serverless functions |
| [Neon](https://github.com/neondatabase/mcp-server-neon) | Neon serverless Postgres management |

### Adding MCP Servers

```bash
# Add a server globally
claude mcp add server-name -s user -- npx -y @mcp/server

# Add a server to current project
claude mcp add server-name -- npx -y @mcp/server

# Add with environment variables
claude mcp add server-name -e API_KEY=xxx -- npx -y @mcp/server

# List configured servers
claude mcp list
```

---

## Hooks

Hooks let you run custom scripts before or after Claude Code uses tools. They enable validation, logging, notifications, and custom workflows.

### Hook Types

| Hook | Fires When |
|------|-----------|
| `PreToolUse` | Before any tool execution |
| `PostToolUse` | After any tool execution |
| `Notification` | When Claude produces status messages |
| `Stop` | When Claude finishes a response turn |

### Example: Prevent Editing Config Files

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{
          "type": "command",
          "command": "python3 check_no_config_edit.py \"$TOOL_INPUT\""
        }]
      }
    ]
  }
}
```

### Example: Auto-format After File Edits

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [{
          "type": "command",
          "command": "npx prettier --write \"$(echo $TOOL_INPUT | jq -r '.file_path')\" 2>/dev/null || true"
        }]
      }
    ]
  }
}
```

### Example: Secret Detection

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write(*)",
        "hooks": [{
          "type": "command",
          "command": "! grep -rn 'sk-[a-zA-Z0-9]\\{20,\\}' $FILE"
        }]
      }
    ]
  }
}
```

### Example: Slack Notification on Task Completion

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [{
          "type": "command",
          "command": "curl -s -X POST $SLACK_WEBHOOK -d '{\"text\":\"Claude Code finished a task\"}'"
        }]
      }
    ]
  }
}
```

---

## Custom Slash Commands

Create reusable prompts as slash commands by adding Markdown files to `.claude/commands/`.

### Project Commands (`.claude/commands/`)

```markdown
<!-- .claude/commands/review.md -->
Review the current git diff for:
1. Bugs and logic errors
2. Security vulnerabilities
3. Performance issues
4. Code style violations

Use the project's linting rules and conventions from CLAUDE.md.
Suggest specific fixes with code snippets.
```

```markdown
<!-- .claude/commands/test-gen.md -->
Generate tests for the file: $ARGUMENTS

- Use the project's existing test framework and patterns
- Cover happy paths, edge cases, and error scenarios
- Mock external dependencies
- Follow AAA pattern (Arrange, Act, Assert)
```

```markdown
<!-- .claude/commands/deploy.md -->
Deploy the current branch:
1. Run tests: `npm test`
2. Build: `npm run build`
3. Push to main
4. Create GitHub release with changelog
```

### User Commands (`~/.claude/commands/`)

Available in all projects:

```markdown
<!-- ~/.claude/commands/daily.md -->
Good morning! Here's what I need:
1. `git status` - show me what changed
2. Check for any failing CI on recent PRs
3. Review any open PR review requests
4. List today's TODO items from the codebase
```

### Usage

```
> /review
> /project:test-gen src/utils/parser.js
> /daily
```

---

## Workflows & Patterns

### Test-Driven Development (TDD)

```
Write a failing test for [feature], then implement the minimum code
to make it pass. Follow the red-green-refactor cycle. Run tests after each step.
```

### Bug Investigation

```
There's a bug where [description]. Investigate:
1. Search the codebase for related code
2. Trace the execution flow
3. Identify the root cause
4. Propose a fix with the minimal change needed
5. Write a regression test
```

### Multi-File Refactoring

```
Refactor the authentication module:
1. First read all files in src/auth/
2. Plan the refactoring (show me before doing)
3. Execute changes file by file
4. Run the test suite after each file change
5. If tests fail, fix before proceeding
```

### Headless / Non-Interactive Mode

```bash
# Single prompt, prints result to stdout
claude -p "Explain the architecture of this project"

# Pipe input
git diff | claude -p "Review this diff"

# Continue from last conversation
claude --continue -p "Now add tests for it"

# Max turns for autonomous work
claude -p --max-turns 20 "Fix all lint errors in src/"
```

### Multi-Claude Workflows (SDK)

```javascript
import { Claude } from "@anthropic-ai/claude-code";

// Fan-out pattern: parallel sub-tasks
const results = await Promise.all([
  Claude({ prompt: "Write unit tests for src/auth.js", options: { maxTurns: 10 } }),
  Claude({ prompt: "Write unit tests for src/api.js", options: { maxTurns: 10 } }),
  Claude({ prompt: "Write unit tests for src/db.js", options: { maxTurns: 10 } }),
]);
```

---

## Tips & Tricks

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+C` | Cancel current generation |
| `Ctrl+L` | Clear screen |
| `Escape` | Clear current input / interrupt edit |
| `Up/Down` | Navigate input history |
| `Tab` | Accept autocomplete suggestion |
| `/` | Open slash command menu |

### Useful Flags

```bash
claude --help                           # Show all flags
claude --model opus                     # Use a specific model
claude --continue                       # Continue last conversation
claude --resume                         # Pick a conversation to resume
claude --output-format json             # JSON output (headless mode)
claude --verbose                        # Show tool calls and metadata
claude --dangerously-skip-permissions   # Skip permission prompts (caution!)
claude --allowedTools "Bash(git*)" "Read" "Grep"  # Restrict tools
```

### Prompt Tips

1. **Be specific** - "Fix the login bug where users can't reset password" beats "fix bugs".
2. **Reference files** - "Look at `src/auth/login.js` and fix the validation" beats "fix the login".
3. **Set constraints** - "Use only stdlib, no external deps" avoids unwanted installs.
4. **Chain tasks** - "First write the test, then implement, then verify it passes."
5. **Use extended thinking** - For complex tasks, Claude uses extended thinking automatically.

### Managing Context and Costs

- Use `/compact` to summarize the conversation and reduce context usage.
- Start new sessions for unrelated tasks to avoid context bleed.
- Use `CLAUDE.md` for persistent context instead of repeating instructions.
- Use `--max-turns` in scripts to prevent runaway sessions.

---

## SDK & Programmatic Usage

Claude Code can be used as an SDK in Node.js / TypeScript:

```bash
npm install @anthropic-ai/claude-code
```

```javascript
import { Claude } from "@anthropic-ai/claude-code";

const result = await Claude({
  prompt: "Fix the failing tests",
  options: {
    cwd: "/path/to/project",
    maxTurns: 10,
    allowedTools: ["Read", "Edit", "Bash(npm test)"],
  },
});

console.log(result.stdout);
```

### SDK Features

- Programmatic access to all Claude Code capabilities
- Streaming support via `onMessage` callback
- Conversation management (continue, resume)
- Tool filtering and permission control
- Multi-turn automation with `maxTurns`

---

## GitHub Actions

Use Claude Code in CI/CD pipelines with the official GitHub Action:

```yaml
- name: Claude Code Review
  uses: anthropics/claude-code-action@v1
  with:
    prompt: "Review this PR for bugs and suggest improvements"
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

### Common CI/CD Use Cases

- **PR Review** - Automated code review on pull requests.
- **Issue Triage** - Auto-label and categorize new issues.
- **Test Generation** - Generate tests for changed files.
- **Documentation** - Auto-update docs when code changes.
- **Migration** - Automated codemod and migration assistance.

---

## IDE Integration

- **VS Code** - Open your terminal in VS Code and run `claude` directly. Workspace context is automatically available.
- **JetBrains** - Use Claude Code from the built-in terminal in any JetBrains IDE (IntelliJ, WebStorm, PyCharm).
- **Vim/Neovim** - Terminal-based, use Claude Code directly.
- **tmux/screen** - Works with terminal multiplexers for long-running sessions.

```bash
# Start a named tmux session for Claude
tmux new -s claude
claude

# Detach (Ctrl+B, D) and reattach later
tmux attach -t claude
```

---

## Community Tools

| Tool | Description |
|------|-------------|
| [Claude Code GitHub Action](https://github.com/anthropics/claude-code-action) | Official GitHub Action for CI/CD |
| [Claude Code SDK](https://www.npmjs.com/package/@anthropic-ai/claude-code) | Official Node.js SDK |
| [NotFair](https://github.com/nowork-studio/NotFair) | Open-source Claude Code skills for SEO, GEO, Google Ads, and Meta Ads — connects to live data via Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP |
| [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | Curated MCP server collection |
| [MCP Framework](https://github.com/modelcontextprotocol) | Build your own MCP servers |

---

## Articles & Tutorials

- [Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices) - Anthropic's official best practices guide.
- [Building with the Claude Code SDK](https://docs.anthropic.com/en/docs/claude-code/sdk) - Official SDK documentation.
- [Hooks Documentation](https://docs.anthropic.com/en/docs/claude-code/hooks) - How to use pre/post tool hooks.
- [Multi-Claude Architecture](https://docs.anthropic.com/en/docs/claude-code/sdk#multi-turn-conversations) - Patterns for orchestrating multiple Claude instances.
- [Claude Code Memory with CLAUDE.md](https://docs.anthropic.com/en/docs/claude-code/memory) - How CLAUDE.md files work.
- [Context Engineering Guide](https://github.com/anthropics/anthropic-cookbook/blob/main/misc/prompt_caching.ipynb) - Optimizing context for better results.

---

## Videos

- [Introduction to Claude Code](https://www.youtube.com/watch?v=_RhPnMnJHCo) - Official introduction by Anthropic.
- [Claude Code Tips from Anthropic Engineers](https://www.youtube.com/watch?v=bfHRCaYPMRk) - Advanced tips from the team that built it.

---

## Community

- [Anthropic Discord](https://discord.gg/anthropic) - Official Discord with #claude-code channel.
- [r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/) - Reddit community for Claude discussions.
- [GitHub Discussions](https://github.com/anthropics/claude-code/discussions) - Official discussions and Q&A.

---

## Contributing

Contributions welcome! Please read the contribution guidelines first. Submit a PR with your addition and include a brief description of why it belongs here.

## License

MIT License - see [LICENSE](LICENSE) for details.
