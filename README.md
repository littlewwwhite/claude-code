> **Disclaimer / 免责声明**
>
> This repository was analyzed and documented entirely by **Claude Code (Opus 4.6)** — yes, Claude analyzing its own source code ("tasting its own soup / 原汤化原食"). This project is provided **solely for educational and research purposes** under fair use principles. No proprietary source code has been modified, repackaged for redistribution, or used to create competing products. All intellectual property rights remain with **Anthropic, PBC**. If Anthropic considers any content in this repository to be infringing, please [open an issue](../../issues) or contact the maintainer and it will be promptly removed. **Use at your own risk — the maintainer assumes no liability.**
>
> 本仓库的全部分析和文档均由 **Claude Code（Opus 4.6）** 自行完成 — 没错，Claude 在分析自己的源码（"原汤化原食"）。本项目**仅供教育和研究用途**，基于合理使用原则。未对任何专有源码进行修改、重新打包分发或用于创建竞品。所有知识产权归 **Anthropic, PBC** 所有。如果 Anthropic 认为本仓库中的任何内容构成侵权，请 [提交 Issue](../../issues) 或联系维护者，相关内容将立即删除。**使用风险自负，维护者不承担任何责任。**

---

# Claude Code Source Code Analysis

**English | [简体中文](./README.zh-CN.md)**

> **Extracted from Claude Code v2.1.87** — Anthropic's AI-powered terminal coding assistant.
>
> This repository contains the TypeScript source code extracted from the compiled Bun binary.
> All code is the intellectual property of Anthropic. This project is for **educational and research purposes only**.

## What is Claude Code?

Claude Code is a CLI tool that puts an AI assistant (Claude) directly in your terminal. It can read/write files, execute shell commands, search codebases, manage git workflows, and coordinate multi-agent tasks — all through natural language.

**The Claude Agent SDK (`claude-agent-sdk-python` / `claude-agent-sdk-typescript`) is merely a thin subprocess wrapper around this codebase.** The SDK spawns the Claude Code binary as a child process and communicates via JSON streams over stdin/stdout. All real logic — tool execution, permission enforcement, security sandboxing, prompt construction, UI rendering — lives here.

```
┌─────────────────────────────────────┐
│         Your Application            │
├─────────────────────────────────────┤
│  Agent SDK (thin wrapper)           │  ← Open source, ~15 files
│  subprocess spawn + JSON parser     │
├─────────────────────────────────────┤
│  Claude Code CLI (this codebase)    │  ← 1,884 files, 512K lines
│  Tools / Permissions / Security /   │
│  UI / MCP / Agent / Query Engine    │
└─────────────────────────────────────┘
```

## Codebase Stats

| Metric | Value |
|--------|-------|
| TypeScript/TSX files | 1,884 |
| Lines of code | 512,664 |
| Total size | 33 MB |
| Runtime | Bun (compiled to single Mach-O binary) |
| UI framework | Ink (React for terminal) |
| Feature flags | 87 compile-time gates via `bun:bundle` |

---

## Architecture Overview

```
                          ┌──────────────────┐
                          │  entrypoints/    │
                          │  cli.tsx         │  ← Binary entry point
                          └────────┬─────────┘
                                   │
                          ┌────────▼─────────┐
                          │    main.tsx       │  ← Command router & initialization
                          └────────┬─────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                     │
     ┌────────▼────────┐ ┌────────▼────────┐  ┌────────▼────────┐
     │   commands/     │ │  query.ts        │  │  bridge/        │
     │   100+ slash    │ │  Query Engine    │  │  Remote dev     │
     │   commands      │ │  (core loop)     │  │  protocol       │
     └─────────────────┘ └────────┬─────────┘  └─────────────────┘
                                  │
                    ┌─────────────┼─────────────┐
                    │             │              │
           ┌───────▼──────┐ ┌───▼────┐  ┌──────▼───────┐
           │   tools/     │ │ hooks/ │  │  services/   │
           │   30+ tools  │ │ React  │  │  API / MCP / │
           │   Bash/File/ │ │ hooks  │  │  Analytics / │
           │   Agent/MCP  │ │        │  │  OAuth       │
           └───────┬──────┘ └────────┘  └──────────────┘
                   │
        ┌──────────┼──────────┐
        │          │          │
  ┌─────▼────┐ ┌──▼───┐ ┌───▼────────┐
  │permissions│ │tasks/│ │ ink/       │
  │  system   │ │Shell │ │ Terminal   │
  │           │ │Agent │ │ UI engine  │
  └──────────┘ │Remote│ └────────────┘
               └──────┘
```

---

## Directory Structure

### Core Engine

| Directory | Size | Files | Description |
|-----------|------|-------|-------------|
| [`src/entrypoints/`](#entrypoints) | 168K | 8 | CLI bootstrap, SDK mode entry, fast paths (`--version`) |
| [`src/main.tsx`](#maintsx) | 785K | 1 | **Command router**: auth init, GrowthBook, command registration, REPL launch |
| [`src/query.ts`](#queryts) | 67K | 1 | **Query Engine**: the core message loop — sends prompts to Claude API, executes tools, manages conversation |
| [`src/Tool.ts`](#toolts) | 29K | 1 | Tool interface definition (schema, permissions, rendering, lifecycle) |
| [`src/tools.ts`](#toolsts) | 17K | 1 | Tool registry — assembles all available tools with feature-flag gating |

### Tool System

| Directory | Size | Files | Description |
|-----------|------|-------|-------------|
| `src/tools/BashTool/` | 557K | 18 | Shell command execution with **industrial-grade security** (100K lines of injection prevention) |
| `src/tools/AgentTool/` | 200K+ | 20+ | Subagent spawning, worktree isolation, multi-agent coordination |
| `src/tools/FileEditTool/` | — | — | Surgical file editing via exact string matching |
| `src/tools/FileReadTool/` | — | — | File reading with image/PDF/notebook support |
| `src/tools/FileWriteTool/` | — | — | File creation with encoding detection |
| `src/tools/GlobTool/` | — | — | Fast file pattern matching |
| `src/tools/GrepTool/` | — | — | Ripgrep-powered content search |
| `src/tools/MCPTool/` | — | — | Dynamic MCP server tool wrapper |
| `src/tools/WebFetchTool/` | — | — | URL fetching with AI-powered content extraction |
| `src/tools/WebSearchTool/` | — | — | Web search integration |
| `src/tools/SkillTool/` | — | — | Extensible skill execution system |
| `src/tools/ToolSearchTool/` | — | — | Deferred tool loading (lazy schema resolution) |
| `src/tools/NotebookEditTool/` | — | — | Jupyter notebook cell editing |
| `src/tools/TaskCreateTool/` | — | — | Task creation for progress tracking |
| `src/tools/SendMessageTool/` | — | — | Inter-agent messaging |
| `src/tools/TeamCreateTool/` | — | — | Agent swarm team creation |

### User Interface

| Directory | Size | Files | Description |
|-----------|------|-------|-------------|
| `src/ink/` | 1.2M | 96 | **Custom terminal UI engine**: React reconciler + Yoga flexbox layout + ANSI rendering |
| `src/components/` | 9.9M | 389 | React components: messages, input, permissions dialogs, settings, tasks |
| `src/screens/` | 1.0M | 3 | Full-screen UIs: onboarding wizard, settings, session resume |
| `src/hooks/` | 1.4M | 104 | React hooks: permission checks, settings sync, notifications |

### Services

| Directory | Size | Files | Description |
|-----------|------|-------|-------------|
| `src/services/api/` | — | — | Claude API client, streaming, retries, error handling |
| `src/services/mcp/` | — | — | **MCP protocol client**: server lifecycle, tool discovery, OAuth, resources |
| `src/services/analytics/` | — | — | Telemetry + GrowthBook feature flags (A/B testing) |
| `src/services/oauth/` | — | — | OAuth 2.0 authentication flow |
| `src/services/plugins/` | — | — | Plugin discovery, marketplace, loading |
| `src/services/lsp/` | — | — | Language Server Protocol for IDE integration |
| `src/services/compact/` | — | — | Conversation auto-compaction (context window management) |
| `src/services/policyLimits/` | — | — | Rate limiting and usage policy enforcement |
| `src/services/SessionMemory/` | — | — | Cross-session memory system |

### Infrastructure

| Directory | Size | Files | Description |
|-----------|------|-------|-------------|
| `src/utils/` | 7.6M | 564 | Cross-cutting utilities (the largest directory) |
| `src/utils/permissions/` | — | 20+ | **Permission engine**: multi-layer rule evaluation state machine |
| `src/utils/bash/` | — | — | Shell command parsing, AST analysis, security validation |
| `src/utils/sandbox/` | — | — | macOS sandbox (Seatbelt) integration |
| `src/commands/` | 2.9M | 207 | 100+ slash commands (`/model`, `/compact`, `/vim`, `/hooks`, etc.) |
| `src/bridge/` | 532K | 31 | Remote development session protocol (Claude Code Remote) |
| `src/tasks/` | 344K | 12 | Task system: shell tasks, agent tasks, remote tasks |
| `src/state/` | 72K | 6 | Zustand store + React context for centralized state |
| `src/types/` | 128K | 11 | Shared TypeScript type definitions |
| `src/constants/` | 160K | 21 | Product constants, OAuth config, **system prompt construction** |
| `src/skills/` | 200K | 20 | Skill system for extensible agent capabilities |
| `src/cli/` | 524K | 19 | CLI transport and session management |
| `src/migrations/` | 44K | 11 | Settings/data schema migrations |

---

## Deep Dive: Key Modules

### 1. Query Engine (`query.ts`) — The Heart

This is the core message loop that drives every Claude Code interaction:

```
User Input
    │
    ▼
┌─────────────────────────────────────────────┐
│              query() main loop              │
│                                             │
│  1. Build system prompt (prompts.ts)        │
│  2. Attach context (CLAUDE.md, memories)    │
│  3. Call Claude API (streaming)             │
│  4. Parse response stream                  │
│     │                                       │
│     ├─► Text block → render to terminal     │
│     │                                       │
│     └─► Tool use block                      │
│         │                                   │
│         ├─► Pre-tool hooks                  │
│         ├─► Permission check                │
│         ├─► Execute tool                    │
│         ├─► Post-tool hooks                 │
│         └─► Append result, loop back to 3   │
│                                             │
│  5. Auto-compact if context too large       │
│  6. Return terminal/continue signal         │
└─────────────────────────────────────────────┘
```

Key responsibilities:
- **Streaming API calls** with retry and fallback logic
- **Tool execution orchestration** — parallel execution for concurrency-safe tools
- **Auto-compaction** — automatically summarizes conversation when approaching context limits
- **Token budget tracking** — monitors usage against limits
- **Hook system** — pre/post tool use hooks for user customization

### 2. Tool System (`Tool.ts` + `tools/`)

Every tool follows the same interface:

```typescript
interface Tool {
  name: string
  description: string               // Sent to Claude as tool description
  inputSchema: ZodSchema            // Validated via Zod v4

  call(args, context, canUseTool)   // Execute the tool
  checkPermissions(args)            // Multi-layer permission check

  renderToolUseMessage()            // How to display "using tool..."
  renderToolResultMessage()         // How to display the result

  isReadOnly: boolean               // Can it modify state?
  isDestructive: boolean            // Is it hard to undo?
  isConcurrencySafe: boolean        // Safe to run in parallel?
}
```

Tools are assembled dynamically in `tools.ts`:
- **Always available**: Bash, FileRead, FileEdit, FileWrite, Glob, Grep, Agent, WebFetch
- **Feature-gated**: Sleep, Cron, Monitor, PushNotification (via `bun:bundle` feature flags)
- **Internal-only**: REPL, SuggestBackgroundPR (gated by `USER_TYPE === 'ant'`)
- **Dynamic**: MCP tools registered at runtime from connected servers

### 3. Bash Security (`tools/BashTool/bashSecurity.ts`) — 100K Lines of Defense

The most security-critical module. Protects against:

- **Command injection** via `$()`, backticks, process substitution
- **Zsh-specific attacks**: equals expansion (`=curl`), glob qualifiers
- **PowerShell syntax** injection (defense in depth)
- **Heredoc-in-substitution** attacks
- **Path traversal** and symlink exploitation
- **Encoding-based bypasses**

```
User prompt: "run ls"
    │
    ▼
┌─ bashSecurity.ts ─────────────────────────┐
│  1. Shell quote parsing & validation       │
│  2. Tree-sitter AST analysis               │
│  3. Dangerous pattern detection            │
│  4. Command substitution blocking          │
│  5. Path validation & traversal check      │
│  6. Permission rule matching               │
│  7. Sandbox decision (macOS Seatbelt)      │
│  8. Read-only constraint enforcement       │
└────────────────────────────────────────────┘
    │
    ▼
  Execute (or reject)
```

### 4. Permission Model (`utils/permissions/`)

A multi-layer state machine with 20+ source files:

```
Permission Request
    │
    ▼
┌─ Layer 1: Permission Mode ─────────────────┐
│  default | acceptEdits | plan | dontAsk |   │
│  bypassPermissions                          │
├─ Layer 2: Explicit Rules ──────────────────┤
│  From: CLAUDE.md, .claude/settings.json,    │
│        remote managed settings, CLI flags    │
├─ Layer 3: Tool-specific Logic ─────────────┤
│  Each tool has checkPermissions() method     │
├─ Layer 4: Denial Tracking ─────────────────┤
│  Remembers user denials within session       │
├─ Layer 5: User Prompt ─────────────────────┤
│  Interactive approval dialog (last resort)   │
└─────────────────────────────────────────────┘
    │
    ▼
  allow | deny | ask user
```

### 5. Agent System (`tools/AgentTool/`)

Claude Code can spawn sub-agents to handle complex tasks:

```
Main Agent
    │
    ├─► AgentTool.call({ type: "Explore" })
    │       │
    │       └─► Spawns LocalAgentTask
    │           - Independent message thread
    │           - Restricted tool set
    │           - Own query engine instance
    │           - Returns summary to parent
    │
    ├─► AgentTool.call({ isolation: "worktree" })
    │       │
    │       └─► Creates git worktree
    │           - Isolated filesystem copy
    │           - Can make changes without affecting main
    │           - Changes merged back if successful
    │
    └─► TeamCreateTool (Agent Swarms)
            │
            └─► Multiple named agents
                - Addressable via SendMessage
                - Coordinator mode orchestration
```

Built-in agent types:
- **general-purpose**: Full tool access for complex tasks
- **Explore**: Read-only codebase exploration (no edit/write)
- **Plan**: Architecture planning (no edit/write)
- **Verification**: Post-completion verification agent

### 6. Terminal UI Engine (`ink/`)

A custom React reconciler that renders to ANSI terminals:

```
React Components (JSX)
    │
    ▼
ink.tsx (React reconciler)
    │
    ▼
Yoga layout engine (CSS flexbox)
    │
    ▼
render-node-to-output.ts
    │
    ▼
ANSI escape sequences → Terminal
```

Features:
- Full CSS flexbox layout via Yoga
- Text wrapping, truncation, ellipsis
- 256-color and true-color support
- Hyperlink support (OSC 8)
- Focus management and keyboard navigation
- Selection and copy support
- Inline images (iTerm2 protocol)

### 7. System Prompt Construction (`constants/prompts.ts`)

The system prompt sent to Claude is dynamically assembled from sections:

```
┌─ Static (globally cacheable) ──────────────┐
│  • Role introduction                        │
│  • Cyber risk instructions                  │
│  • System behavior rules                    │
│  • Task execution guidelines                │
│  • Tool usage instructions                  │
│  • Tone and style rules                     │
│  • Output efficiency rules                  │
├─ DYNAMIC_BOUNDARY ─────────────────────────┤
│  • Environment details (OS, shell, model)   │
│  • Available tools and their prompts        │
│  • CLAUDE.md file contents                  │
│  • MCP server instructions                  │
│  • Memory system context                    │
│  • Skill definitions                        │
│  • Language preference                      │
│  • Output style configuration               │
└─────────────────────────────────────────────┘
```

The boundary marker enables **prompt caching** — static content is cached across requests, dynamic content is recomputed each turn.

### 8. MCP Integration (`services/mcp/`)

Production-grade Model Context Protocol client:

```
┌─ MCP Server Lifecycle ─────────────────────┐
│                                             │
│  Config (.claude.json / --mcp-config)       │
│      │                                      │
│      ▼                                      │
│  Start transport (stdio / SSE / HTTP)       │
│      │                                      │
│      ▼                                      │
│  Initialize handshake                       │
│      │                                      │
│      ▼                                      │
│  Discover tools → register as Tool objects  │
│  Discover resources → ListMcpResources      │
│      │                                      │
│      ▼                                      │
│  On tool call:                              │
│    MCPTool → mcp__{server}__{tool}()        │
│    Handle structured content                │
│    Apply permission rules                   │
│                                             │
│  Auth: OAuth flow for authenticated servers │
└─────────────────────────────────────────────┘
```

---

## Feature Flag System

Claude Code uses 87 compile-time feature flags via `bun:bundle`:

```typescript
import { feature } from 'bun:bundle'

// At compile time, feature('X') resolves to true or false
// Dead code elimination removes unreachable branches
if (feature('KAIROS')) {
  // Assistant mode code — only in internal builds
}
```

Key feature categories:

| Category | Flags | Purpose |
|----------|-------|---------|
| **Assistant mode** | `KAIROS`, `KAIROS_BRIEF`, `KAIROS_CHANNELS`, `KAIROS_DREAM` | Long-running assistant with proactive behavior |
| **Multi-agent** | `COORDINATOR_MODE`, `TEAMMEM`, `FORK_SUBAGENT` | Agent swarm coordination |
| **Voice** | `VOICE_MODE` | Voice input/output |
| **Remote** | `BRIDGE_MODE`, `SSH_REMOTE`, `CCR_MIRROR` | Remote development |
| **Context** | `CONTEXT_COLLAPSE`, `REACTIVE_COMPACT`, `CACHED_MICROCOMPACT` | Context window optimization |
| **Security** | `TREE_SITTER_BASH`, `BASH_CLASSIFIER` | Enhanced command analysis |
| **Proactive** | `PROACTIVE`, `AGENT_TRIGGERS`, `WORKFLOW_SCRIPTS` | Background tasks and automation |
| **Internal** | `ABLATION_BASELINE`, `DUMP_SYSTEM_PROMPT`, `ENHANCED_TELEMETRY_BETA` | A/B testing and debugging |

External builds (what users install) have most flags set to `false`, stripping internal-only code.

---

## Data Flow: From User Input to Response

```
1. User types prompt in terminal
       │
2. PromptInput component captures input
       │
3. processUserInput() in interactiveHelpers.tsx
       │
       ├─► Slash command? → commands/{name}/index.ts
       │
       └─► Regular prompt? → query()
               │
4. query.ts: Build system prompt
       │
5. query.ts: Call Claude API (streaming)
       │
6. Parse streaming response
       │
       ├─► thinking block → display (if extended thinking enabled)
       │
       ├─► text block → render markdown in terminal
       │
       └─► tool_use block
               │
7. Tool execution pipeline:
       │
       ├─► Find tool by name (tools.ts)
       ├─► Run pre-tool hooks
       ├─► Check permissions (utils/permissions/)
       │       │
       │       ├─► Allowed → proceed
       │       ├─► Denied → skip, inform Claude
       │       └─► Ask → show permission dialog
       │
       ├─► Execute tool.call()
       ├─► Run post-tool hooks
       └─► Append tool result to messages
               │
8. Loop back to step 5 (Claude sees tool result)
       │
9. Claude returns final text (no more tool calls)
       │
10. Display response, wait for next input
```

---

## Startup Sequence

```
cli.tsx
  │
  ├─► Fast path: --version → print and exit (zero imports)
  ├─► Fast path: --dump-system-prompt → print and exit
  ├─► Bridge mode: --bridge → bridgeMain.ts
  ├─► Daemon worker: --daemon-worker → daemon.ts
  │
  └─► Normal path:
        │
        main.tsx
          │
          ├─► profileCheckpoint('main_tsx_entry')
          ├─► startMdmRawRead()          // MDM settings (parallel)
          ├─► startKeychainPrefetch()     // OAuth tokens (parallel)
          │
          ├─► init()
          │     ├─► setupGracefulShutdown()
          │     ├─► configureGlobalAgents() // proxy
          │     ├─► applySafeConfigEnvironmentVariables()
          │     ├─► initializeOpenTelemetry()
          │     └─► populateOAuthAccountInfo()
          │
          ├─► Register 100+ commands via Commander.js
          ├─► Parse CLI arguments
          ├─► Initialize GrowthBook (feature flags)
          ├─► Fetch bootstrap data
          │
          └─► launchRepl()
                │
                └─► Ink render loop
                    └─► <App> component with providers
```

---

## Notable Design Patterns

### 1. Compile-Time Dead Code Elimination
```typescript
// bun:bundle feature() is resolved at compile time
// Entire code branches are stripped from the binary
const module = feature('KAIROS')
  ? require('./assistant/index.js')
  : null
```

### 2. Lazy Module Loading
```typescript
// Break circular dependencies with runtime require()
const getTeammateUtils = () =>
  require('./utils/teammate.js') as typeof import('./utils/teammate.js')
```

### 3. Zod v4 Schema Validation
```typescript
// Every tool input is validated at runtime
const inputSchema = z.object({
  command: z.string().describe("The bash command to execute"),
  timeout: z.number().optional(),
})
```

### 4. System Prompt Cache Boundary
```typescript
// Static content is cached across API calls
// Dynamic content (tools, settings) is appended after boundary
export const SYSTEM_PROMPT_DYNAMIC_BOUNDARY = '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'
```

### 5. Permission Mode Cascade
```
bypassPermissions → dontAsk → acceptEdits → default → plan
     (allow all)     (allow)    (allow edits)  (ask)   (read-only)
```

---

## Interesting Internal Details

### Anthropic-Internal vs External Builds
```typescript
// Ant-only features gated by USER_TYPE
if (process.env.USER_TYPE === 'ant') {
  // REPLTool, SuggestBackgroundPRTool
  // Extra system prompt sections for internal users
  // Different comment-writing guidelines
}
```

### Model Configuration
```typescript
// Hardcoded model family in prompts.ts
const CLAUDE_4_5_OR_4_6_MODEL_IDS = {
  opus: 'claude-opus-4-6',
  sonnet: 'claude-sonnet-4-6',
  haiku: 'claude-haiku-4-5-20251001',
}
```

### The `MACRO` System
```typescript
// Build-time macros inlined by Bun compiler
console.log(`${MACRO.VERSION} (Claude Code)`)
// MACRO.ISSUES_EXPLAINER → link to GitHub issues
```

---

## How This Relates to the Agent SDK

```
Agent SDK (Python/TypeScript)
    │
    │  subprocess.spawn("claude", [
    │    "--output-format", "stream-json",
    │    "--input-format", "stream-json",
    │    "--verbose",
    │    ...options
    │  ])
    │
    ▼
This codebase (cli.tsx → main.tsx → query.ts → tools)
    │
    ▼
Claude API (api.anthropic.com)
```

The SDK provides:
- Process lifecycle management
- JSON stream parsing
- Type-safe options
- Async iterator interface

This codebase provides **everything else**.

---

## Legal Notice

This source code is the intellectual property of **Anthropic, PBC**.
It was extracted from the compiled Claude Code binary for educational analysis.

- **Not for commercial use**
- **Not for redistribution** as a competing product
- **Not affiliated with or endorsed by** Anthropic
- Use of Claude Code is governed by [Anthropic's Terms of Service](https://www.anthropic.com/terms)

This repository exists solely to help the developer community understand
how production-grade AI coding assistants are architected.
