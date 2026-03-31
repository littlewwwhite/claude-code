> **Disclaimer / 免责声明**
>
> This repository was analyzed and documented entirely by **Claude Code (Opus 4.6)** — yes, Claude analyzing its own source code ("tasting its own soup / 原汤化原食"). This project is provided **solely for educational and research purposes** under fair use principles. No proprietary source code has been modified, repackaged for redistribution, or used to create competing products. All intellectual property rights remain with **Anthropic, PBC**. If Anthropic considers any content in this repository to be infringing, please [open an issue](../../issues) or contact the maintainer and it will be promptly removed. **Use at your own risk — the maintainer assumes no liability.**
>
> 本仓库的全部分析和文档均由 **Claude Code（Opus 4.6）** 自行完成 — 没错，Claude 在分析自己的源码（"原汤化原食"）。本项目**仅供教育和研究用途**，基于合理使用原则。未对任何专有源码进行修改、重新打包分发或用于创建竞品。所有知识产权归 **Anthropic, PBC** 所有。如果 Anthropic 认为本仓库中的任何内容构成侵权，请 [提交 Issue](../../issues) 或联系维护者，相关内容将立即删除。**使用风险自负，维护者不承担任何责任。**

---

# Claude Code 源码解析

> **提取自 Claude Code v2.1.87** — Anthropic 出品的 AI 终端编程助手。
>
> 本仓库包含从 Bun 编译产物中提取的 TypeScript 源码。
> 所有代码知识产权归 Anthropic 所有。本项目仅用于**教育和研究目的**。

**[English](./README.md) | 简体中文**

## Claude Code 是什么？

Claude Code 是一个将 AI 助手（Claude）直接嵌入终端的 CLI 工具。它可以读写文件、执行 Shell 命令、搜索代码库、管理 Git 工作流、协调多 Agent 任务 — 全部通过自然语言完成。

**Claude Agent SDK（`claude-agent-sdk-python` / `claude-agent-sdk-typescript`）仅仅是对本代码库的一层薄封装。** SDK 以子进程方式启动 Claude Code 二进制文件，通过 stdin/stdout 的 JSON 流通信。所有真正的逻辑 — 工具执行、权限管控、安全沙箱、Prompt 构建、UI 渲染 — 全部在这里。

```
┌─────────────────────────────────────┐
│         你的应用程序                   │
├─────────────────────────────────────┤
│  Agent SDK（薄封装层）                │  ← 开源，约 15 个文件
│  子进程启动 + JSON 流解析              │
├─────────────────────────────────────┤
│  Claude Code CLI（本代码库）           │  ← 1,884 个文件，51.2 万行代码
│  工具 / 权限 / 安全 /                 │
│  UI / MCP / Agent / 查询引擎          │
└─────────────────────────────────────┘
```

## 代码库统计

| 指标 | 数值 |
|------|------|
| TypeScript/TSX 文件数 | 1,884 |
| 代码行数 | 512,664 |
| 总大小 | 33 MB |
| 运行时 | Bun（编译为单个 Mach-O 二进制） |
| UI 框架 | Ink（终端版 React） |
| Feature Flag 数量 | 87 个编译期门控（via `bun:bundle`） |

---

## 架构总览

```
                          ┌──────────────────┐
                          │  entrypoints/    │
                          │  cli.tsx         │  ← 二进制入口
                          └────────┬─────────┘
                                   │
                          ┌────────▼─────────┐
                          │    main.tsx       │  ← 命令路由与初始化
                          └────────┬─────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                     │
     ┌────────▼────────┐ ┌────────▼────────┐  ┌────────▼────────┐
     │   commands/     │ │  query.ts        │  │  bridge/        │
     │   100+ 斜杠     │ │  查询引擎        │  │  远程开发        │
     │   命令          │ │ （核心循环）      │  │  协议            │
     └─────────────────┘ └────────┬─────────┘  └─────────────────┘
                                  │
                    ┌─────────────┼─────────────┐
                    │             │              │
           ┌───────▼──────┐ ┌───▼────┐  ┌──────▼───────┐
           │   tools/     │ │ hooks/ │  │  services/   │
           │   30+ 工具   │ │ React  │  │  API / MCP / │
           │   Bash/文件/ │ │ Hooks  │  │  分析 /       │
           │   Agent/MCP  │ │        │  │  OAuth       │
           └───────┬──────┘ └────────┘  └──────────────┘
                   │
        ┌──────────┼──────────┐
        │          │          │
  ┌─────▼────┐ ┌──▼───┐ ┌───▼────────┐
  │ 权限系统  │ │tasks/│ │ ink/       │
  │          │ │Shell │ │ 终端 UI     │
  │          │ │Agent │ │ 渲染引擎    │
  └──────────┘ │远程  │ └────────────┘
               └──────┘
```

---

## 目录结构

### 核心引擎

| 目录 | 大小 | 文件数 | 说明 |
|------|------|--------|------|
| `src/entrypoints/` | 168K | 8 | CLI 引导启动、SDK 模式入口、快速路径（`--version`） |
| `src/main.tsx` | 785K | 1 | **命令路由器**：认证初始化、GrowthBook、命令注册、REPL 启动 |
| `src/query.ts` | 67K | 1 | **查询引擎**：核心消息循环 — 向 Claude API 发送 Prompt、执行工具、管理对话 |
| `src/Tool.ts` | 29K | 1 | 工具接口定义（Schema、权限、渲染、生命周期） |
| `src/tools.ts` | 17K | 1 | 工具注册中心 — 按 Feature Flag 组装所有可用工具 |

### 工具系统

| 目录 | 大小 | 文件数 | 说明 |
|------|------|--------|------|
| `src/tools/BashTool/` | 557K | 18 | Shell 命令执行，配备**工业级安全防护**（10 万行注入防御代码） |
| `src/tools/AgentTool/` | 200K+ | 20+ | 子 Agent 派生、Worktree 隔离、多 Agent 协作 |
| `src/tools/FileEditTool/` | — | — | 基于精确字符串匹配的外科手术式文件编辑 |
| `src/tools/FileReadTool/` | — | — | 文件读取，支持图片/PDF/Notebook |
| `src/tools/FileWriteTool/` | — | — | 文件创建，自动检测编码 |
| `src/tools/GlobTool/` | — | — | 高速文件模式匹配 |
| `src/tools/GrepTool/` | — | — | 基于 Ripgrep 的内容搜索 |
| `src/tools/MCPTool/` | — | — | 动态 MCP 服务器工具封装 |
| `src/tools/WebFetchTool/` | — | — | URL 抓取 + AI 内容提取 |
| `src/tools/WebSearchTool/` | — | — | Web 搜索集成 |
| `src/tools/SkillTool/` | — | — | 可扩展技能执行系统 |
| `src/tools/ToolSearchTool/` | — | — | 延迟工具加载（懒 Schema 解析） |
| `src/tools/NotebookEditTool/` | — | — | Jupyter Notebook 单元格编辑 |
| `src/tools/TaskCreateTool/` | — | — | 任务创建与进度追踪 |
| `src/tools/SendMessageTool/` | — | — | Agent 间消息传递 |
| `src/tools/TeamCreateTool/` | — | — | Agent 集群团队创建 |

### 用户界面

| 目录 | 大小 | 文件数 | 说明 |
|------|------|--------|------|
| `src/ink/` | 1.2M | 96 | **自定义终端 UI 引擎**：React Reconciler + Yoga Flexbox 布局 + ANSI 渲染 |
| `src/components/` | 9.9M | 389 | React 组件：消息、输入框、权限对话框、设置、任务 |
| `src/screens/` | 1.0M | 3 | 全屏 UI：新手引导向导、设置页、会话恢复 |
| `src/hooks/` | 1.4M | 104 | React Hooks：权限检查、设置同步、通知 |

### 服务层

| 目录 | 大小 | 文件数 | 说明 |
|------|------|--------|------|
| `src/services/api/` | — | — | Claude API 客户端、流式传输、重试、错误处理 |
| `src/services/mcp/` | — | — | **MCP 协议客户端**：服务器生命周期、工具发现、OAuth、资源 |
| `src/services/analytics/` | — | — | 遥测 + GrowthBook Feature Flag（A/B 测试） |
| `src/services/oauth/` | — | — | OAuth 2.0 认证流程 |
| `src/services/plugins/` | — | — | 插件发现、市场、加载 |
| `src/services/lsp/` | — | — | Language Server Protocol（IDE 集成） |
| `src/services/compact/` | — | — | 对话自动压缩（上下文窗口管理） |
| `src/services/policyLimits/` | — | — | 速率限制与使用策略执行 |
| `src/services/SessionMemory/` | — | — | 跨会话记忆系统 |

### 基础设施

| 目录 | 大小 | 文件数 | 说明 |
|------|------|--------|------|
| `src/utils/` | 7.6M | 564 | 横切关注点工具集（最大目录） |
| `src/utils/permissions/` | — | 20+ | **权限引擎**：多层规则评估状态机 |
| `src/utils/bash/` | — | — | Shell 命令解析、AST 分析、安全校验 |
| `src/utils/sandbox/` | — | — | macOS 沙箱（Seatbelt）集成 |
| `src/commands/` | 2.9M | 207 | 100+ 斜杠命令（`/model`、`/compact`、`/vim`、`/hooks` 等） |
| `src/bridge/` | 532K | 31 | 远程开发会话协议（Claude Code Remote） |
| `src/tasks/` | 344K | 12 | 任务系统：Shell 任务、Agent 任务、远程任务 |
| `src/state/` | 72K | 6 | Zustand Store + React Context 集中状态管理 |
| `src/types/` | 128K | 11 | 共享 TypeScript 类型定义 |
| `src/constants/` | 160K | 21 | 产品常量、OAuth 配置、**System Prompt 构建** |
| `src/skills/` | 200K | 20 | 技能系统，可扩展的 Agent 能力 |
| `src/cli/` | 524K | 19 | CLI 传输层与会话管理 |
| `src/migrations/` | 44K | 11 | 设置/数据的 Schema 迁移 |

---

## 核心模块深度解析

### 1. 查询引擎（`query.ts`）— 心脏

这是驱动每次 Claude Code 交互的核心消息循环：

```
用户输入
    │
    ▼
┌─────────────────────────────────────────────┐
│            query() 主循环                    │
│                                             │
│  1. 构建 System Prompt（prompts.ts）         │
│  2. 附加上下文（CLAUDE.md、记忆）            │
│  3. 调用 Claude API（流式）                  │
│  4. 解析响应流                              │
│     │                                       │
│     ├─► text block → 渲染到终端              │
│     │                                       │
│     └─► tool_use block                      │
│         │                                   │
│         ├─► 前置 Hook                       │
│         ├─► 权限检查                        │
│         ├─► 执行工具                        │
│         ├─► 后置 Hook                       │
│         └─► 追加结果，回到步骤 3             │
│                                             │
│  5. 上下文过大时自动压缩                     │
│  6. 返回终止/继续信号                        │
└─────────────────────────────────────────────┘
```

核心职责：
- **流式 API 调用** — 带重试和降级逻辑
- **工具执行编排** — 对并发安全的工具进行并行执行
- **自动压缩** — 接近上下文限制时自动摘要对话
- **Token 预算追踪** — 监控用量是否超限
- **Hook 系统** — 工具使用前/后的用户自定义钩子

### 2. 工具系统（`Tool.ts` + `tools/`）

每个工具遵循统一接口：

```typescript
interface Tool {
  name: string
  description: string               // 发送给 Claude 的工具描述
  inputSchema: ZodSchema            // 通过 Zod v4 运行时校验

  call(args, context, canUseTool)   // 执行工具
  checkPermissions(args)            // 多层权限检查

  renderToolUseMessage()            // 展示 "正在使用工具..."
  renderToolResultMessage()         // 展示执行结果

  isReadOnly: boolean               // 是否只读？
  isDestructive: boolean            // 是否难以撤销？
  isConcurrencySafe: boolean        // 是否可安全并行？
}
```

工具在 `tools.ts` 中动态组装：
- **始终可用**：Bash、FileRead、FileEdit、FileWrite、Glob、Grep、Agent、WebFetch
- **Feature Flag 门控**：Sleep、Cron、Monitor、PushNotification（via `bun:bundle`）
- **仅内部使用**：REPL、SuggestBackgroundPR（通过 `USER_TYPE === 'ant'` 门控）
- **动态注册**：MCP 工具在运行时从已连接的服务器注册

### 3. Bash 安全模块（`tools/BashTool/bashSecurity.ts`）— 10 万行防线

最具安全关键性的模块，防护范围包括：

- **命令注入**：`$()`、反引号、进程替换
- **Zsh 特有攻击**：等号展开（`=curl`）、Glob 限定符
- **PowerShell 语法注入**（纵深防御）
- **Heredoc 内嵌替换攻击**
- **路径遍历**与符号链接利用
- **编码绕过**

```
用户提示："执行 ls"
    │
    ▼
┌─ bashSecurity.ts ─────────────────────────┐
│  1. Shell 引号解析与校验                    │
│  2. Tree-sitter AST 分析                   │
│  3. 危险模式检测                           │
│  4. 命令替换阻断                           │
│  5. 路径校验与遍历检查                      │
│  6. 权限规则匹配                           │
│  7. 沙箱决策（macOS Seatbelt）             │
│  8. 只读约束执行                           │
└────────────────────────────────────────────┘
    │
    ▼
  执行（或拒绝）
```

### 4. 权限模型（`utils/permissions/`）

一个由 20+ 个源文件构成的多层状态机：

```
权限请求
    │
    ▼
┌─ 第 1 层：权限模式 ────────────────────────┐
│  default | acceptEdits | plan | dontAsk |   │
│  bypassPermissions                          │
├─ 第 2 层：显式规则 ────────────────────────┤
│  来源：CLAUDE.md、.claude/settings.json、    │
│        远程托管设置、CLI 参数                 │
├─ 第 3 层：工具特定逻辑 ───────────────────┤
│  每个工具都有 checkPermissions() 方法        │
├─ 第 4 层：拒绝追踪 ───────────────────────┤
│  记住用户在会话内的拒绝决策                   │
├─ 第 5 层：用户提示 ───────────────────────┤
│  交互式审批对话框（最后手段）                 │
└─────────────────────────────────────────────┘
    │
    ▼
  允许 | 拒绝 | 询问用户
```

### 5. Agent 系统（`tools/AgentTool/`）

Claude Code 可以派生子 Agent 处理复杂任务：

```
主 Agent
    │
    ├─► AgentTool.call({ type: "Explore" })
    │       │
    │       └─► 派生 LocalAgentTask
    │           - 独立消息线程
    │           - 受限工具集
    │           - 独立的查询引擎实例
    │           - 将摘要返回父 Agent
    │
    ├─► AgentTool.call({ isolation: "worktree" })
    │       │
    │       └─► 创建 Git Worktree
    │           - 隔离的文件系统副本
    │           - 修改不影响主分支
    │           - 成功后合并回主分支
    │
    └─► TeamCreateTool（Agent 集群）
            │
            └─► 多个命名 Agent
                - 可通过 SendMessage 寻址
                - Coordinator 模式编排
```

内置 Agent 类型：
- **general-purpose**：完整工具访问权限，处理复杂任务
- **Explore**：只读代码库探索（无编辑/写入权限）
- **Plan**：架构规划（无编辑/写入权限）
- **Verification**：完成后的验证 Agent

### 6. 终端 UI 引擎（`ink/`）

一个将 React 渲染到 ANSI 终端的自定义 Reconciler：

```
React 组件（JSX）
    │
    ▼
ink.tsx（React Reconciler）
    │
    ▼
Yoga 布局引擎（CSS Flexbox）
    │
    ▼
render-node-to-output.ts
    │
    ▼
ANSI 转义序列 → 终端输出
```

特性：
- 基于 Yoga 的完整 CSS Flexbox 布局
- 文本换行、截断、省略号
- 256 色和真彩色支持
- 超链接支持（OSC 8）
- 焦点管理与键盘导航
- 选择与复制支持
- 内联图片（iTerm2 协议）

### 7. System Prompt 构建（`constants/prompts.ts`）

发送给 Claude 的 System Prompt 由多个 Section 动态组装：

```
┌─ 静态部分（全局可缓存）────────────────────┐
│  • 角色介绍                                 │
│  • 网络安全风险指令                          │
│  • 系统行为规则                              │
│  • 任务执行指南                              │
│  • 工具使用说明                              │
│  • 语气与风格规则                            │
│  • 输出效率规则                              │
├─ DYNAMIC_BOUNDARY ─────────────────────────┤
│  • 环境信息（OS、Shell、模型）               │
│  • 可用工具及其 Prompt                       │
│  • CLAUDE.md 文件内容                       │
│  • MCP 服务器指令                           │
│  • 记忆系统上下文                           │
│  • 技能定义                                 │
│  • 语言偏好                                 │
│  • 输出风格配置                             │
└─────────────────────────────────────────────┘
```

边界标记启用了 **Prompt 缓存** — 静态内容在请求间缓存，动态内容每轮重新计算。

### 8. MCP 集成（`services/mcp/`）

生产级的 Model Context Protocol 客户端：

```
┌─ MCP 服务器生命周期 ──────────────────────┐
│                                             │
│  配置（.claude.json / --mcp-config）        │
│      │                                      │
│      ▼                                      │
│  启动传输层（stdio / SSE / HTTP）            │
│      │                                      │
│      ▼                                      │
│  初始化握手                                  │
│      │                                      │
│      ▼                                      │
│  发现工具 → 注册为 Tool 对象                 │
│  发现资源 → ListMcpResources                │
│      │                                      │
│      ▼                                      │
│  工具调用时：                                │
│    MCPTool → mcp__{server}__{tool}()        │
│    处理结构化内容                            │
│    应用权限规则                              │
│                                             │
│  认证：支持 OAuth 流程的服务器                │
└─────────────────────────────────────────────┘
```

---

## Feature Flag 系统

Claude Code 使用 87 个编译期 Feature Flag（通过 `bun:bundle`）：

```typescript
import { feature } from 'bun:bundle'

// 编译时，feature('X') 被解析为 true 或 false
// 死代码消除（DCE）会移除不可达分支
if (feature('KAIROS')) {
  // 助手模式代码 — 仅存在于内部构建
}
```

主要 Flag 分类：

| 类别 | Flag | 用途 |
|------|------|------|
| **助手模式** | `KAIROS`、`KAIROS_BRIEF`、`KAIROS_CHANNELS`、`KAIROS_DREAM` | 长期运行的助手，具有主动行为 |
| **多 Agent** | `COORDINATOR_MODE`、`TEAMMEM`、`FORK_SUBAGENT` | Agent 集群协调 |
| **语音** | `VOICE_MODE` | 语音输入/输出 |
| **远程** | `BRIDGE_MODE`、`SSH_REMOTE`、`CCR_MIRROR` | 远程开发 |
| **上下文** | `CONTEXT_COLLAPSE`、`REACTIVE_COMPACT`、`CACHED_MICROCOMPACT` | 上下文窗口优化 |
| **安全** | `TREE_SITTER_BASH`、`BASH_CLASSIFIER` | 增强的命令分析 |
| **主动式** | `PROACTIVE`、`AGENT_TRIGGERS`、`WORKFLOW_SCRIPTS` | 后台任务与自动化 |
| **内部** | `ABLATION_BASELINE`、`DUMP_SYSTEM_PROMPT`、`ENHANCED_TELEMETRY_BETA` | A/B 测试与调试 |

外部构建（用户安装的版本）大多数 Flag 设为 `false`，从而剥离仅限内部使用的代码。

---

## 数据流：从用户输入到响应

```
1. 用户在终端输入 Prompt
       │
2. PromptInput 组件捕获输入
       │
3. processUserInput()（interactiveHelpers.tsx）
       │
       ├─► 斜杠命令？ → commands/{name}/index.ts
       │
       └─► 普通 Prompt？ → query()
               │
4. query.ts：构建 System Prompt
       │
5. query.ts：调用 Claude API（流式）
       │
6. 解析流式响应
       │
       ├─► thinking block → 显示（如启用了扩展思考）
       │
       ├─► text block → 在终端渲染 Markdown
       │
       └─► tool_use block
               │
7. 工具执行管线：
       │
       ├─► 按名称查找工具（tools.ts）
       ├─► 执行前置 Hook
       ├─► 检查权限（utils/permissions/）
       │       │
       │       ├─► 允许 → 继续
       │       ├─► 拒绝 → 跳过，通知 Claude
       │       └─► 待确认 → 显示权限对话框
       │
       ├─► 执行 tool.call()
       ├─► 执行后置 Hook
       └─► 将工具结果追加到消息列表
               │
8. 回到步骤 5（Claude 看到工具结果）
       │
9. Claude 返回最终文本（不再有工具调用）
       │
10. 显示响应，等待下一次输入
```

---

## 启动序列

```
cli.tsx
  │
  ├─► 快速路径：--version → 打印并退出（零 import）
  ├─► 快速路径：--dump-system-prompt → 打印并退出
  ├─► Bridge 模式：--bridge → bridgeMain.ts
  ├─► Daemon Worker：--daemon-worker → daemon.ts
  │
  └─► 正常路径：
        │
        main.tsx
          │
          ├─► profileCheckpoint('main_tsx_entry')
          ├─► startMdmRawRead()          // MDM 设置（并行）
          ├─► startKeychainPrefetch()     // OAuth 令牌（并行）
          │
          ├─► init()
          │     ├─► setupGracefulShutdown()
          │     ├─► configureGlobalAgents()  // 代理
          │     ├─► applySafeConfigEnvironmentVariables()
          │     ├─► initializeOpenTelemetry()
          │     └─► populateOAuthAccountInfo()
          │
          ├─► 通过 Commander.js 注册 100+ 命令
          ├─► 解析 CLI 参数
          ├─► 初始化 GrowthBook（Feature Flag）
          ├─► 获取 Bootstrap 数据
          │
          └─► launchRepl()
                │
                └─► Ink 渲染循环
                    └─► <App> 组件及 Provider 层
```

---

## 值得关注的设计模式

### 1. 编译期死代码消除
```typescript
// bun:bundle 的 feature() 在编译时求值
// 整个代码分支从二进制中被剥离
const module = feature('KAIROS')
  ? require('./assistant/index.js')
  : null
```

### 2. 延迟模块加载
```typescript
// 通过运行时 require() 打破循环依赖
const getTeammateUtils = () =>
  require('./utils/teammate.js') as typeof import('./utils/teammate.js')
```

### 3. Zod v4 Schema 校验
```typescript
// 每个工具的输入在运行时进行校验
const inputSchema = z.object({
  command: z.string().describe("The bash command to execute"),
  timeout: z.number().optional(),
})
```

### 4. System Prompt 缓存边界
```typescript
// 静态内容在 API 调用间缓存
// 动态内容（工具、设置）追加在边界之后
export const SYSTEM_PROMPT_DYNAMIC_BOUNDARY = '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'
```

### 5. 权限模式级联
```
bypassPermissions → dontAsk → acceptEdits → default → plan
   （全部允许）     （允许）   （允许编辑）   （询问）  （只读）
```

---

## 有趣的内部细节

### Anthropic 内部构建 vs 外部构建
```typescript
// 仅内部员工可用的功能，通过 USER_TYPE 门控
if (process.env.USER_TYPE === 'ant') {
  // REPLTool、SuggestBackgroundPRTool
  // 内部用户的额外 System Prompt 段落
  // 不同的代码注释编写指南
}
```

### 模型配置
```typescript
// prompts.ts 中硬编码的模型族
const CLAUDE_4_5_OR_4_6_MODEL_IDS = {
  opus: 'claude-opus-4-6',
  sonnet: 'claude-sonnet-4-6',
  haiku: 'claude-haiku-4-5-20251001',
}
```

### `MACRO` 系统
```typescript
// 由 Bun 编译器在构建时内联的宏
console.log(`${MACRO.VERSION} (Claude Code)`)
// MACRO.ISSUES_EXPLAINER → GitHub Issues 链接
```

---

## 本代码库与 Agent SDK 的关系

```
Agent SDK（Python / TypeScript）
    │
    │  subprocess.spawn("claude", [
    │    "--output-format", "stream-json",
    │    "--input-format", "stream-json",
    │    "--verbose",
    │    ...options
    │  ])
    │
    ▼
本代码库（cli.tsx → main.tsx → query.ts → tools）
    │
    ▼
Claude API（api.anthropic.com）
```

SDK 提供的能力：
- 进程生命周期管理
- JSON 流解析
- 类型安全的选项
- 异步迭代器接口

本代码库提供**所有其他能力**。

---

## 法律声明

本源码知识产权归 **Anthropic, PBC** 所有。
它从 Claude Code 编译产物中提取，用于教育性分析。

- **不得商业使用**
- **不得作为竞品进行二次分发**
- **与 Anthropic 无关联，未获 Anthropic 背书**
- 使用 Claude Code 受 [Anthropic 服务条款](https://www.anthropic.com/terms) 约束

本仓库的存在仅为帮助开发者社区理解生产级 AI 编程助手的架构设计。
