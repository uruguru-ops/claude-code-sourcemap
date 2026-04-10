# CLAUDE.md

This repository contains the **extracted source maps** from Claude Code v0.2.8, Anthropic's CLI-based agentic coding tool. It is a read-only archive of the original source — not an active development project.

> **Note:** This is NOT the actively developed fork. The fork lives at https://github.com/dnakov/anon-kode

## Repository Structure

```
.
├── cli.mjs              # Bundled CLI entrypoint (~1400 lines, minified)
├── yoga.wasm            # Yoga layout engine (used by Ink for terminal UI)
├── src/                 # Extracted TypeScript source (the main codebase)
│   ├── entrypoints/     # Application entry points
│   │   ├── cli.tsx      # Main CLI entrypoint (Commander.js + Ink)
│   │   └── mcp.ts       # MCP server mode entrypoint
│   ├── tools/           # Tool implementations (16 tools)
│   ├── commands/        # Slash command implementations
│   ├── components/      # Ink (React) terminal UI components
│   ├── screens/         # Full-screen UI views (REPL, Doctor, etc.)
│   ├── hooks/           # React hooks for terminal UI
│   ├── services/        # External service integrations
│   ├── constants/       # Prompts, keys, feature flags
│   ├── utils/           # Shared utilities
│   ├── commands.ts      # Command registry and dispatch
│   ├── tools.ts         # Tool registry
│   ├── query.ts         # Core message/query loop
│   ├── context.ts       # Context gathering (CLAUDE.md, git, directory)
│   ├── permissions.ts   # Tool permission system
│   ├── cost-tracker.ts  # API cost tracking
│   ├── messages.ts      # Global message state
│   └── history.ts       # Command history
└── vendor/              # Vendored dependencies
    ├── sdk/             # @anthropic-ai/sdk (bundled)
    └── ripgrep/         # ripgrep binaries (multi-platform)
```

## Architecture

### Core Flow

1. **`src/entrypoints/cli.tsx`** — Main entry. Uses Commander.js for CLI arg parsing, renders the Ink-based REPL.
2. **`src/screens/REPL.tsx`** — The interactive REPL loop. Manages messages, tool use, permissions, and the query cycle.
3. **`src/query.ts`** — Core query/response loop. Sends messages to the Claude API, processes tool use blocks, handles binary feedback.
4. **`src/services/claude.ts`** — Anthropic API client. Handles streaming, retries, cost calculation, and supports Bedrock/Vertex backends.
5. **`src/context.ts`** — Gathers session context (git status, directory structure, CLAUDE.md files, README).

### Tool System

Each tool lives in `src/tools/<ToolName>/` with this structure:
- `<ToolName>.tsx` — Tool definition (name, schema, description, call, permissions, validation)
- `prompt.ts` — System prompt fragment for the tool
- `utils.ts` — Tool-specific helpers (optional)

**Available tools:** Agent, Architect, Bash, FileEdit, FileRead, FileWrite, Glob, Grep, LS, MCPTool, MemoryRead, MemoryWrite, NotebookEdit, NotebookRead, StickerRequest, Think

Tools are registered in `src/tools.ts` via `getAllTools()` and `getTools()`. The `Tool` interface (from `src/Tool.js`) defines the contract: `name`, `inputSchema` (zod), `description()`, `call()`, `needsPermissions()`, `isEnabled()`, `isReadOnly()`, `validateInput()`.

### Command System

Slash commands live in `src/commands/`. Three types:
- **`prompt`** — Sends a prompt to Claude (e.g., `/review`, `/pr_comments`)
- **`local`** — Runs locally and returns text (e.g., `/clear`, `/compact`, `/cost`)
- **`local-jsx`** — Renders Ink JSX (e.g., `/bug`, `/help`, `/login`)

Commands are registered in `src/commands.ts`.

### Permission System

`src/permissions.ts` controls tool access:
- Read-only tools need no permission
- Bash commands are checked against safe-list and approved prefix patterns
- File edit tools use session-scoped write permissions
- Persistent permissions stored in project config (`allowedTools`)

### UI Layer

Built with **Ink** (React for terminal). Key components:
- `src/components/PromptInput.tsx` — User input handling
- `src/components/Message.tsx` — Message rendering
- `src/components/permissions/` — Permission request dialogs
- `src/screens/REPL.tsx` — Main interactive screen

### MCP (Model Context Protocol)

- **Client** (`src/services/mcpClient.ts`) — Connects to external MCP servers for additional tools/commands
- **Server** (`src/entrypoints/mcp.ts`) — Exposes Claude Code's tools as an MCP server

### Configuration

Managed via `src/utils/config.ts`:
- **Global config** — `~/.claude/` (API keys, user preferences, auto-updater settings)
- **Project config** — Per-project settings (allowed tools, MCP servers, context, history)

## Key Technologies

- **TypeScript** with `.tsx` extensions (JSX for Ink components)
- **Ink** (v5) — React-based terminal UI framework
- **Commander.js** (`@commander-js/extra-typings`) — CLI argument parsing
- **Zod** — Schema validation for tool inputs
- **@anthropic-ai/sdk** — Claude API client (vendored in `vendor/sdk/`)
- **@modelcontextprotocol/sdk** — MCP client/server
- **lodash-es** — Utility functions
- **chalk** — Terminal color output
- **Statsig** — Feature flags and experiments

## Important Conventions

- Source files use `.ts` and `.tsx` extensions; imports use `.js` suffix (ESM convention)
- `MACRO.VERSION` and `MACRO.ISSUES_EXPLAINER` are build-time constants replaced during bundling
- `process.env.USER_TYPE` gates internal-only features (`'ant'` for Anthropic employees, `'SWE_BENCH'` for benchmarks)
- Memoization via `lodash-es/memoize` is used extensively for expensive context-gathering operations
- The codebase references an internal codename "tengu" / "denim" / "chihuahua" for various internal components
- No package.json, tsconfig, or build system — this is extracted source, not a buildable project
- The `cli.mjs` is the original bundled artifact; `src/` is the source-mapped extraction
