# Antigravity Kit

> AI Agent templates with Skills, Agents, and Workflows

<div  align="center">
    <a href="https://unikorn.vn/p/antigravity-kit?ref=unikorn" target="_blank"><img src="https://unikorn.vn/api/widgets/badge/antigravity-kit?theme=dark" alt="Antigravity Kit - Nổi bật trên Unikorn.vn" style="width: 210px; height: 54px;" width="210" height="54" /></a>
    <a href="https://unikorn.vn/p/antigravity-kit?ref=unikorn" target="_blank"><img src="https://unikorn.vn/api/widgets/badge/antigravity-kit/rank?theme=dark&type=daily" alt="Antigravity Kit - Hàng ngày" style="width: 250px; height: 64px;" width="250" height="64" /></a>
    <a href="https://launch.j2team.dev/products/antigravity-kit" target="_blank"><img src="https://launch.j2team.dev/badge/antigravity-kit/dark" alt="Antigravity Kit on J2TEAM Launch" width="250" height="54" /></a>
</div>

## Quick Install

```bash
npx @vudovn/ag-kit init
```

Or install globally:

```bash
npm install -g @vudovn/ag-kit
ag-kit init
```

This installs the `.agent` folder containing all templates into your project.

### ⚠️ Important Note on `.gitignore`
If you are using AI-powered editors like **Cursor** or **Windsurf**, adding the `.agent/` folder to your `.gitignore` may prevent the IDE from indexing the workflows. This results in slash commands (like `/plan`, `/debug`) not appearing in the chat suggestion dropdown.

**Recommended Solution:**
To keep the `.agent/` folder local (not tracked by Git) while maintaining AI functionality:
1. Ensure `.agent/` is **NOT** in your project's `.gitignore`.
2. Instead, add it to your local exclude file: `.git/info/exclude`

## What's Included

| Component     | Count | Description                                                        |
| ------------- | ----- | ------------------------------------------------------------------ |
| **Agents**    | 20    | Specialist AI personas (frontend, backend, security, PM, QA, etc.) |
| **Skills**    | 37    | Domain-specific knowledge modules                                  |
| **Workflows** | 11    | Slash command procedures                                           |

### Agents

| Agent | Description |
| ----- | ----------- |
| `backend-specialist` | Expert backend architect for Node.js, Python, and modern serverless/edge systems |
| `code-archaeologist` | Expert in legacy code, refactoring, and understanding undocumented systems |
| `database-architect` | Expert database architect for schema design, query optimization, and migrations |
| `debugger` | Systematic debugging, root cause analysis, and crash investigation |
| `devops-engineer` | Deployment, server management, CI/CD, and production operations |
| `documentation-writer` | Technical documentation specialist (README, API docs, changelog) |
| `explorer-agent` | Advanced codebase discovery, deep architectural analysis, and proactive research |
| `frontend-specialist` | Senior Frontend Architect for React/Next.js with performance-first mindset |
| `game-developer` | Game development across all platforms (PC, Web, Mobile, VR/AR) |
| `mobile-developer` | Expert in React Native and Flutter mobile development |
| `orchestrator` | Multi-agent coordination and task orchestration |
| `penetration-tester` | Offensive security, penetration testing, and red team operations |
| `performance-optimizer` | Performance optimization, profiling, Core Web Vitals, and bundle optimization |
| `product-manager` | Product requirements, user stories, and acceptance criteria |
| `product-owner` | Strategic facilitator bridging business needs and technical execution |
| `project-planner` | Smart project planning, task breakdown, and dependency graph creation |
| `qa-automation-engineer` | Test automation infrastructure and E2E testing specialist |
| `security-auditor` | Security analysis, vulnerability assessment, and compliance |
| `seo-specialist` | SEO strategy and implementation |
| `test-engineer` | Testing strategy and test implementation |

### Skills

| Skill | Description |
| ----- | ----------- |
| `api-patterns` | API design principles — REST vs GraphQL vs tRPC, response formats, versioning |
| `app-builder` | Full-stack application building orchestrator from natural language requests |
| `architecture` | Architectural decision-making framework, trade-off evaluation, ADR documentation |
| `bash-linux` | Bash/Linux terminal patterns, piping, error handling, scripting |
| `behavioral-modes` | AI operational modes (brainstorm, implement, debug, review, teach, ship) |
| `brainstorming` | Socratic questioning protocol for complex requests and unclear requirements |
| `clean-code` | Pragmatic coding standards — concise, direct, no over-engineering |
| `code-review-checklist` | Code review guidelines covering quality, security, and best practices |
| `database-design` | Database design principles, schema design, indexing, ORM selection |
| `deployment-procedures` | Production deployment workflows, rollback strategies, and verification |
| `documentation-templates` | Documentation templates and structure guidelines |
| `frontend-design` | Design thinking for web UI — components, layouts, color schemes, typography |
| `game-development` | Game development orchestrator for platform-specific routing |
| `geo-fundamentals` | Generative Engine Optimization for AI search engines |
| `i18n-localization` | Internationalization and localization patterns, RTL support |
| `intelligent-routing` | Automatic agent selection and task routing |
| `lint-and-validate` | Automatic quality control, linting, and static analysis |
| `mcp-builder` | MCP (Model Context Protocol) server building principles |
| `mobile-design` | Mobile-first design thinking for iOS and Android apps |
| `nextjs-react-expert` | React and Next.js performance optimization from Vercel Engineering |
| `nodejs-best-practices` | Node.js development principles, async patterns, security, architecture |
| `parallel-agents` | Multi-agent orchestration patterns for independent tasks |
| `performance-profiling` | Performance measurement, analysis, and optimization techniques |
| `plan-writing` | Structured task planning with breakdowns, dependencies, verification |
| `powershell-windows` | PowerShell Windows patterns, operator syntax, error handling |
| `python-patterns` | Python development principles, framework selection, type hints |
| `red-team-tactics` | Red team tactics based on MITRE ATT&CK framework |
| `rust-pro` | Modern Rust 1.75+ with async patterns and advanced type system |
| `seo-fundamentals` | SEO fundamentals, E-E-A-T, Core Web Vitals, Google algorithm principles |
| `server-management` | Server management principles, process management, monitoring, scaling |
| `systematic-debugging` | 4-phase systematic debugging methodology with root cause analysis |
| `tailwind-patterns` | Tailwind CSS v4 principles, container queries, design token architecture |
| `tdd-workflow` | Test-Driven Development workflow — RED-GREEN-REFACTOR cycle |
| `testing-patterns` | Testing patterns — unit, integration, mocking strategies |
| `vulnerability-scanner` | Advanced vulnerability analysis — OWASP 2025, supply chain security |
| `web-design-guidelines` | UI code review for Web Interface Guidelines compliance |
| `webapp-testing` | Web application testing — E2E, Playwright, deep audit strategies |


## Usage

### Using Agents

**No need to mention agents explicitly!** The system automatically detects and applies the right specialist(s):

```
You: "Add JWT authentication"
AI: 🤖 Applying @security-auditor + @backend-specialist...

You: "Fix the dark mode button"
AI: 🤖 Using @frontend-specialist...

You: "Login returns 500 error"
AI: 🤖 Using @debugger for systematic analysis...
```

**How it works:**

- Analyzes your request silently

- Detects domain(s) automatically (frontend, backend, security, etc.)
- Selects the best specialist(s)
- Informs you which expertise is being applied
- You get specialist-level responses without needing to know the system architecture

**Benefits:**

- ✅ Zero learning curve - just describe what you need
- ✅ Always get expert responses
- ✅ Transparent - shows which agent is being used
- ✅ Can still override by mentioning agent explicitly

### Using Workflows

Invoke workflows with slash commands:

| Command          | Description                           |
| ---------------- | ------------------------------------- |
| `/brainstorm`    | Explore options before implementation |
| `/create`        | Create new features or apps           |
| `/debug`         | Systematic debugging                  |
| `/deploy`        | Deploy application                    |
| `/enhance`       | Improve existing code                 |
| `/orchestrate`   | Multi-agent coordination              |
| `/plan`          | Create task breakdown                 |
| `/preview`       | Preview changes locally               |
| `/status`        | Check project status                  |
| `/test`          | Generate and run tests                |
| `/ui-ux-pro-max` | Design with 50 styles                 |

Example:

```
/brainstorm authentication system
/create landing page with hero section
/debug why login fails
```

### Using Skills

Skills are loaded automatically based on task context. The AI reads skill descriptions and applies relevant knowledge.

## CLI Tool

| Command         | Description                               |
| --------------- | ----------------------------------------- |
| `ag-kit init`   | Install `.agent` folder into your project |
| `ag-kit update` | Update to the latest version              |
| `ag-kit status` | Check installation status                 |

### Options

```bash
ag-kit init --force        # Overwrite existing .agent folder
ag-kit init --path ./myapp # Install in specific directory
ag-kit init --branch dev   # Use specific branch
ag-kit init --quiet        # Suppress output (for CI/CD)
ag-kit init --dry-run      # Preview actions without executing
```

## Documentation

- **[Online Docs](https://antigravity-kit.unikorn.vn/docs)** - Browse all documentation online
- **[Web App Example](https://antigravity-kit.unikorn.vn/docs/guide/examples/brainstorm)** - Step-by-step guide to creating a web application
- **[Agent Flow Architecture](AGENT_FLOW.md)** - Comprehensive AI agent workflow documentation
- **[Architecture Guide](.agent/ARCHITECTURE.md)** - System architecture and component overview

## Buy me coffee

<p align="center">
  <a href="https://buymeacoffee.com/vudovn">
    <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee" />
  </a>
</p>

<p align="center"> - or - </p>

<p align="center">
  <img src="https://img.vietqr.io/image/mbbank-0779440918-compact.jpg" alt="Buy me coffee" width="200" />
</p>

## License

MIT © Vudovn
