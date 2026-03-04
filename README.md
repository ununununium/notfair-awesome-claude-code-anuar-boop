# Awesome Claude Code [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources, tools, extensions, and tips for [Claude Code](https://claude.ai/code) — Anthropic's agentic coding tool.

Claude Code is a command-line tool that lets Claude directly edit files, run commands, search code, and manage git — all from your terminal.

## Contents

- [Official Resources](#official-resources)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Hooks & Automation](#hooks--automation)
- [MCP Servers](#mcp-servers)
- [IDE Integrations](#ide-integrations)
- [CLAUDE.md Examples](#claudemd-examples)
- [Slash Commands & Skills](#slash-commands--skills)
- [Workflows & Patterns](#workflows--patterns)
- [Tips & Tricks](#tips--tricks)
- [Community Tools](#community-tools)
- [Articles & Tutorials](#articles--tutorials)
- [Videos](#videos)

---

## Official Resources

- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code) — Official docs
- [Claude Code GitHub](https://github.com/anthropics/claude-code) — Issues & discussions
- [Claude for OSS](https://claude.com/contact-sales/claude-for-oss) — Free access for open source maintainers
- [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook) — Code examples and recipes
- [Claude Agent SDK](https://github.com/anthropics/agent-sdk) — Build custom agents

## Getting Started

### Installation
```bash
npm install -g @anthropic-ai/claude-code
```

### First Run
```bash
claude          # Start interactive session
claude "fix the bug in auth.ts"   # One-shot command
claude -p "explain this codebase" # Print mode (no file changes)
```

### Essential Commands
| Command | Description |
|---------|-------------|
| `/help` | Show all commands |
| `/clear` | Clear conversation |
| `/compact` | Compress context |
| `/cost` | Show token usage |
| `/memory` | Edit CLAUDE.md |
| `/init` | Create project CLAUDE.md |

---

## Configuration

### CLAUDE.md
The most important file — project instructions that Claude reads on every session.

```markdown
# CLAUDE.md

## Project
- Stack: Next.js 15, TypeScript, Prisma, PostgreSQL
- Style: Use functional components, prefer server components

## Commands
- `npm run dev` — development server
- `npm test` — run tests
- `npm run lint` — lint check

## Conventions
- Use conventional commits
- Tests required for all new features
- No any types
```

### Settings
```json
// ~/.claude/settings.json
{
  "permissions": {
    "allow": [
      "Bash(npm test)",
      "Bash(npm run lint)",
      "Bash(git *)"
    ],
    "deny": [
      "Bash(rm -rf *)"
    ]
  }
}
```

### Project Settings
```json
// .claude/settings.json (per-project)
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(docker compose *)"
    ]
  }
}
```

---

## Hooks & Automation

Claude Code hooks let you run shell commands on events (tool calls, notifications, etc.).

### Pre-commit Hook
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash(git commit*)",
        "command": "npm run lint && npm test"
      }
    ]
  }
}
```

### Security Hook
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write(*)",
        "command": "echo 'Checking for secrets...' && ! grep -rn 'sk-[a-zA-Z0-9]\\{20,\\}' $FILE"
      }
    ]
  }
}
```

### Auto-format on Write
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write(*.ts)",
        "command": "npx prettier --write $FILE"
      }
    ]
  }
}
```

---

## MCP Servers

Model Context Protocol servers extend Claude Code with external tools.

### Popular MCP Servers

| Server | Description |
|--------|-------------|
| [filesystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) | File system operations |
| [github](https://github.com/modelcontextprotocol/servers/tree/main/src/github) | GitHub API integration |
| [postgres](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres) | PostgreSQL queries |
| [slack](https://github.com/modelcontextprotocol/servers/tree/main/src/slack) | Slack messaging |
| [brave-search](https://github.com/modelcontextprotocol/servers/tree/main/src/brave-search) | Web search |
| [puppeteer](https://github.com/modelcontextprotocol/servers/tree/main/src/puppeteer) | Browser automation |
| [sentry](https://github.com/getsentry/sentry-mcp) | Error tracking |
| [linear](https://github.com/modelcontextprotocol/servers/tree/main/src/linear) | Project management |
| [notion](https://github.com/modelcontextprotocol/servers/tree/main/src/notion) | Notion workspace |

### Configure MCP
```json
// ~/.claude/settings.json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "ghp_..."
      }
    }
  }
}
```

---

## IDE Integrations

- **VS Code** — Official extension with inline chat
- **JetBrains** — Plugin for IntelliJ, WebStorm, PyCharm
- **Vim/Neovim** — Terminal-based (use Claude Code directly)
- **Cursor** — Works alongside Cursor's built-in AI

---

## CLAUDE.md Examples

### Web App (Next.js)
```markdown
## Stack
Next.js 15 App Router, TypeScript strict, Tailwind CSS, Prisma + PostgreSQL

## Architecture
- Server Components by default, Client Components only for interactivity
- Server Actions for mutations
- Prisma for database, Zod for validation

## Testing
- Vitest for unit tests, Playwright for E2E
- Run: `npm test` (unit), `npx playwright test` (E2E)

## Conventions
- Conventional commits (feat/fix/docs/refactor)
- No `any` types, no `eslint-disable`
- Components: PascalCase, hooks: camelCase with `use` prefix
```

### CLI Tool (Go)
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

### Mobile App (React Native)
```markdown
## Stack
React Native 0.75, Expo SDK 52, TypeScript, Zustand, React Query

## Commands
- `npx expo start` — dev server
- `npm test` — Jest tests
- `npx expo prebuild` — native build

## Conventions
- Plain JavaScript is OK (no strict TS requirement)
- Use Expo Router for navigation
- Screens in app/ directory
- Shared components in src/components/
```

---

## Slash Commands & Skills

### Built-in Commands
| Command | Description |
|---------|-------------|
| `/help` | Show help |
| `/clear` | Clear conversation |
| `/compact` | Compress context |
| `/cost` | Token usage |
| `/memory` | Edit CLAUDE.md |
| `/init` | Create CLAUDE.md |
| `/review` | Review code changes |
| `/pr` | Create pull request |

### Custom Slash Commands
Create `.claude/commands/` directory with markdown files:

```markdown
<!-- .claude/commands/deploy.md -->
Deploy the current branch:
1. Run tests: `npm test`
2. Build: `npm run build`
3. Push to main
4. Create GitHub release with changelog
```

Usage: `/project:deploy`

---

## Workflows & Patterns

### Bug Fix Workflow
```
1. claude "investigate the login bug reported in issue #42"
2. Claude reads code, identifies root cause
3. claude "fix it and add a test"
4. Claude writes fix + test
5. /commit
```

### Feature Development
```
1. claude "plan how to add dark mode support"
2. Review plan, adjust
3. claude "implement the plan"
4. claude "add tests for the dark mode feature"
5. /pr
```

### Code Review
```
claude "review the changes in this PR and suggest improvements"
```

### Refactoring
```
claude "refactor the auth module to use the repository pattern"
```

---

## Tips & Tricks

1. **Use CLAUDE.md** — It's read on every session. Put conventions, commands, and architecture notes there.

2. **Be specific** — "Fix the null check in `src/auth/login.ts` line 42" > "Fix the bug"

3. **Use `/compact`** — When context gets long, compact preserves important info and frees tokens.

4. **Permission allowlists** — Pre-approve safe commands (`npm test`, `git status`) to avoid constant prompts.

5. **One-shot for simple tasks** — `claude "add a .gitignore for Node.js"` is faster than interactive mode.

6. **Print mode for research** — `claude -p "explain the authentication flow"` won't modify files.

7. **Hooks for quality** — Set up pre-commit hooks to auto-run linting and tests.

8. **MCP for context** — Connect to your project management, databases, and services for richer context.

9. **Custom commands** — Create `.claude/commands/` for repeated workflows (deploy, release, etc.).

10. **Context management** — Start new sessions for new tasks. Don't overload one session with unrelated work.

---

## Community Tools

| Tool | Description |
|------|-------------|
| [claude-code-hooks](https://github.com/anthropics/claude-code) | Official hooks framework |
| [mcp-framework](https://github.com/modelcontextprotocol) | Build MCP servers |
| [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | MCP server collection |

---

## Articles & Tutorials

- [Claude Code Best Practices](https://docs.anthropic.com/en/docs/claude-code/best-practices) — Official guide
- [Building with Claude Code](https://www.anthropic.com/engineering) — Anthropic engineering blog
- [CLAUDE.md Guide](https://docs.anthropic.com/en/docs/claude-code/memory) — Memory and context guide

---

## Videos

- [Claude Code Introduction](https://www.youtube.com/results?search_query=claude+code+anthropic) — Getting started
- [Advanced Claude Code Workflows](https://www.youtube.com/results?search_query=claude+code+workflows) — Power user tips

---

## Contributing

Contributions welcome! Please:
- Add resources you've personally used and found valuable
- Include a brief description
- Categorize appropriately
- Submit a pull request

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
