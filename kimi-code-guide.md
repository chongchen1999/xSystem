# Kimi Code CLI 使用指南：由浅入深

> 版本：基于官方文档 `https://moonshotai.github.io/kimi-cli/zh/` 整理  
> 适用对象：希望从入门到精通掌握 Kimi Code CLI 的开发者

---

## 目录

1. [Kimi Code CLI 是什么](#1-kimi-code-cli-是什么)
2. [安装与首次运行](#2-安装与首次运行)
3. [四种运行模式](#3-四种运行模式)
4. [命令行启动参数](#4-命令行启动参数)
5. [斜杠命令速查](#5-斜杠命令速查)
6. [Skills：把提示词和规范固化下来](#6-skills把提示词和规范固化下来)
7. [MCP：连接外部工具与数据源](#7-mcp连接外部工具与数据源)
8. [Plan 模式：先规划，后动手](#8-plan-模式先规划后动手)
9. [Sub-agent：拆分复杂任务](#9-sub-agent拆分复杂任务)
10. [自定义 Agent](#10-自定义-agent)
11. [高级组合工作流](#11-高级组合工作流)
12. [安全与审批机制](#12-安全与审批机制)
13. [参考与延伸阅读](#13-参考与延伸阅读)

---

## 1. Kimi Code CLI 是什么

Kimi Code CLI 是由 Moonshot AI 推出的终端级 AI 编程助手。它在命令行中提供一个交互式 Shell，可以：

- 读取、写入、修改项目文件
- 执行 Shell 命令（编译、测试、部署等）
- 搜索代码库、抓取网页、调用网络搜索
- 通过 **Skills** 固化团队规范
- 通过 **MCP** 连接外部工具（数据库、浏览器、GitHub 等）
- 通过 **Plan 模式** 先做方案再执行
- 通过 **Sub-agent** 拆分复杂任务并行处理

你可以把它理解为一个常驻终端的“AI  teammate”，既能聊天，也能真正改代码、跑命令。

---

## 2. 安装与首次运行

### 2.1 安装

官方推荐使用 `uv` 安装：

```bash
# 通过 uv 安装（推荐）
uv tool install kimi-cli

# 或直接通过 pip
pip install kimi-cli
```

安装完成后，执行：

```bash
kimi --version
```

### 2.2 登录与配置

```bash
kimi login
```

执行后会选择平台：

- **Kimi Code**：自动打开浏览器 OAuth 登录
- **其他平台**：输入 API 密钥并选择可用模型

配置会保存到 `~/.kimi/config.toml`。

### 2.3 第一次启动

```bash
# 进入当前目录的交互式 Shell
kimi

# 指定工作目录
kimi -w /path/to/project
```

启动后，你会进入一个类似聊天工具的终端界面。底部状态栏会显示当前模型、YOLO/AFK/Plan 模式状态、MCP 连接状态等。

---

## 3. 四种运行模式

| 模式 | 命令 | 适用场景 |
|------|------|---------|
| **Shell 模式** | `kimi` | 默认交互模式，适合日常开发 |
| **Print 模式** | `kimi --print` | 非交互式，适合脚本集成 |
| **Web UI 模式** | `kimi web` | 在浏览器中使用 |
| **Wire 模式** | `kimi --wire` | 实验性，程序化集成 |

### 3.1 Shell 模式

最常用的模式。你可以在输入框中打字、粘贴代码、使用斜杠命令、Ctrl+O 调用外部编辑器。

常用快捷键：

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+O` | 用外部编辑器打开当前输入 |
| `Ctrl+C` | 取消当前输入 / 中断生成 |
| `Ctrl+D` | 退出（输入为空时） |
| `Tab` | 斜杠命令补全 |

### 3.2 Print 模式

适合把 Kimi 嵌入脚本：

```bash
# 最简单的单次输出
kimi --print -p "解释什么是 MCP"

# JSONL 流式输出，方便程序解析
kimi --print -p "生成一个 Python 类" --output-format stream-json

# --quiet 是 --print --output-format text --final-message-only 的快捷方式
kimi --quiet -p "总结 README.md"
```

Print 模式会隐式启用 `--afk`，自动执行所有工具调用。

### 3.3 Web UI 模式

```bash
# 默认启动并自动打开浏览器
kimi web

# 指定端口
kimi web --port 8080

# 允许局域网访问
kimi web --host 0.0.0.0
```

### 3.4 Wire 模式

实验性服务器模式，主要用于程序化集成和 Agent Tracing Visualizer。普通用户一般用不到。

---

## 4. 命令行启动参数

`kimi` 命令支持大量启动参数。下面是实用技巧：

### 4.1 工作区与会话

```bash
# 指定工作目录
kimi -w /path/to/project

# 把工作区外的目录也纳入文件工具范围
kimi --add-dir /path/to/shared-lib --add-dir /path/to/docs

# 继续当前工作目录的上一个会话
kimi -C

# 恢复指定会话
kimi -S <session_id>

# 创建新会话
kimi /new
```

### 4.2 模型与 Agent

```bash
# 指定模型
kimi -m kimi-k2

# 使用内置实验 Agent
kimi --agent okabe

# 使用自定义 Agent
kimi --agent-file ./my-agent.yaml
```

### 4.3 单次查询

```bash
# 处理完就退出
kimi -p "给这段代码加注释"

# 进入 Plan 模式的单次查询
kimi -p "我要加一个缓存层" --plan

# Ralph 循环：让 Agent 反复迭代
kimi --max-ralph-iterations 10 -p "持续优化直到测试通过"
```

### 4.4 审批控制

```bash
# 自动批准所有工具调用
kimi --yolo

# 无人值守模式：自动批准 + 自动忽略 AI 的提问
kimi --afk

# Print 模式默认启用 afk
```

### 4.5 Skills 与 MCP

```bash
# 追加额外的 Skills 目录
kimi --skills-dir ./my-skills

# 加载额外的 MCP 配置
kimi --mcp-config-file ./mcp.json
kimi --mcp-config '{"mcpServers": {...}}'
```

### 4.6 常用组合

```bash
# 快速审查代码并自动批准
kimi --yolo -p "审查 src/ 目录的代码质量"

# 在指定项目中以 Plan 模式启动
kimi -w /path/to/project --plan

# 无人值守跑完整测试流程
kimi --afk -p "运行所有测试，如果失败就修复"
```

---

## 5. 斜杠命令速查

斜杠命令以 `/` 开头，在交互式 Shell 中使用。

### 5.1 信息与配置

| 命令 | 作用 |
|------|------|
| `/help` 或 `/h` | 显示帮助、快捷键、斜杠命令 |
| `/version` | 显示版本 |
| `/model` | 切换模型和 Thinking 模式 |
| `/editor` | 设置外部编辑器 |
| `/theme dark` / `/theme light` | 切换主题 |
| `/reload` | 重新加载配置 |
| `/debug` | 显示当前上下文调试信息 |
| `/usage` | 显示 API 用量 |
| `/mcp` | 查看已连接的 MCP 服务器和工具 |

### 5.2 会话管理

| 命令 | 作用 |
|------|------|
| `/new` | 创建新会话 |
| `/sessions` 或 `/resume` | 列出并切换会话 |
| `/title <text>` | 设置会话标题 |
| `/undo` | 回退到某一轮并 fork 新会话重试 |
| `/fork` | 复制当前会话 |
| `/export [path]` | 导出会话为 Markdown |
| `/import <file/session>` | 导入上下文 |
| `/clear` | 清空当前会话 |
| `/compact [提示]` | 手动压缩上下文 |

### 5.3 工作模式

| 命令 | 作用 |
|------|------|
| `/yolo` | 切换自动批准 |
| `/afk` | 切换无人值守模式 |
| `/plan` | 切换 Plan 模式 |
| `/task` | 打开后台任务浏览器 |
| `/add-dir <path>` | 添加额外工作区目录 |
| `/web` | 切换到 Web UI |
| `/vis` | 打开 Agent Tracing Visualizer |

### 5.4 Skills 相关

| 命令 | 作用 |
|------|------|
| `/skill:<name>` | 加载普通 Skill |
| `/flow:<name>` | 执行 Flow Skill |

示例：

```text
/skill:code-style
/skill:git-commits 修复用户登录问题
/flow:code-review
```

### 5.5 斜杠命令补全

输入 `/` 后会弹出命令列表，支持模糊匹配：

- `/ses` → `/sessions`
- `/clog` → `/changelog`
- `/h` → `/help`

---

## 6. Skills：把提示词和规范固化下来

Skills 是 Kimi 最核心的可扩展能力之一。它让你把常用提示词、团队规范、工作流写成 `SKILL.md` 文件，需要时快速调用。

### 6.1 Skill 是什么

一个 Skill 就是一个包含 `SKILL.md` 的目录：

```text
~/.config/agents/skills/my-skill/
├── SKILL.md          # 必需
├── scripts/          # 可选：辅助脚本
├── references/       # 可选：参考文档
└── assets/           # 可选：其他资源
```

`SKILL.md` 格式：

```markdown
---
name: code-style
description: 我的项目代码风格规范
---

## 代码风格

- 使用 4 空格缩进
- 变量名使用 camelCase
- 函数名使用 snake_case
- 每个函数都需要 docstring
- 单行不超过 100 字符
```

### 6.2 Skill 的发现层级

Kimi 会按优先级加载 Skills：

> **Project > User > Extra > Built-in**

| 层级 | 路径 | 说明 |
|------|------|------|
| 项目级 | `.kimi/skills/` 或 `.agents/skills/` | 当前项目生效 |
| 用户级 | `~/.kimi/skills/` 或 `~/.config/agents/skills/` | 所有项目生效 |
| 额外 | `extra_skill_dirs` 配置 | 追加目录 |
| 内置 | 随 Kimi 安装 | 优先级最低 |

**推荐用法：**

- 用户级放通用能力（代码审查、Git 规范、PPT 制作）
- 项目级放仓库专属规范（API 错误码、DTO 命名、目录结构）

### 6.3 创建你的第一个 Skill

```bash
mkdir -p ~/.config/agents/skills/python-project
cat > ~/.config/agents/skills/python-project/SKILL.md << 'EOF'
---
name: python-project
description: Python 项目开发规范
---

## Python 开发规范

- 使用 Python 3.14+
- 使用 ruff 进行格式化和 lint
- 使用 pyright 进行类型检查
- 测试使用 pytest
- 依赖管理使用 uv

代码风格：
- 行长度限制 100 字符
- 使用类型注解
- 公开函数需要 docstring
EOF
```

调用：

```text
/skill:python-project 帮我写一个 FastAPI 路由
```

### 6.4 扁平形式的 Skill

单个 `.md` 文件也能当 Skill：

```text
~/.config/agents/skills/
├── demo-ui-components.md    # name = "demo-ui-components"
└── deploy/
    └── SKILL.md
```

### 6.5 Flow Skill：多轮自动化工作流

Flow Skill 在 `SKILL.md` 中嵌入流程图，调用 `/flow:<name>` 后自动执行多轮对话。

创建方式：

```markdown
---
name: code-review
description: 代码审查工作流
type: flow
---

```mermaid
flowchart TD
  A([BEGIN]) --> B[分析代码变更，列出所有修改的文件和功能]
  B --> C{代码质量是否达标？}
  C -->|是| D[生成代码审查报告]
  C -->|否| E[列出问题并提出改进建议]
  E --> B
  D --> F([END])
```
```

执行：

```text
/flow:code-review
```

**流程图规则：**

- 必须有一个 `BEGIN` 节点和一个 `END` 节点
- 普通节点的文本会作为提示词发给 Agent
- 分支节点需要 Agent 输出 `<choice>分支名</choice>` 来选择下一步
- 支持 Mermaid 和 D2 两种格式

**注意：** 用 `/skill:code-review` 只是加载内容，不会自动执行流程。

### 6.6 Skill 最佳实践

1. **控制长度**：`SKILL.md` 建议 500 行以内，详细内容放 `references/`
2. **描述清晰**：`description` 会出现在系统提示中，决定 AI 是否读取它
3. **分层管理**：项目级覆盖用户级，避免把项目专属规范写成通用 Skill
4. **用示例说话**：提供输入输出示例、边界情况说明
5. **避免过度使用**：普通对话中 AI 会自动判断是否需要读取 Skill，不必每次都手动调用

---

## 7. MCP：连接外部工具与数据源

MCP（Model Context Protocol）是一个开放协议，让 AI 能安全地与外部工具和数据源交互。

### 7.1 MCP 能做什么

- 查询数据库（PostgreSQL、MySQL、SQLite 等）
- 控制浏览器（自动化测试、抓取动态页面）
- 调用第三方服务（GitHub、Linear、Notion、Slack 等）
- 访问文档库、知识库、代码索引服务

### 7.2 添加 MCP 服务器

#### HTTP 服务器

```bash
# 基本用法
kimi mcp add --transport http context7 https://mcp.context7.com/mcp

# 带 Header
kimi mcp add --transport http context7 https://mcp.context7.com/mcp \
  --header "CONTEXT7_API_KEY: your-key"

# OAuth 认证
kimi mcp add --transport http --auth oauth linear https://mcp.linear.app/mcp
```

#### 本地 stdio 服务器

```bash
kimi mcp add --transport stdio chrome-devtools -- npx chrome-devtools-mcp@latest
```

#### 管理命令

```bash
kimi mcp list          # 列出服务器
kimi mcp auth linear   # OAuth 授权
kimi mcp test context7 # 测试连通性
kimi mcp remove context7
```

### 7.3 MCP 配置文件

配置保存在 `~/.kimi/mcp.json`：

```json
{
  "mcpServers": {
    "context7": {
      "url": "https://mcp.context7.com/mcp",
      "headers": {
        "CONTEXT7_API_KEY": "your-key"
      }
    },
    "chrome-devtools": {
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest"],
      "env": {
        "SOME_VAR": "value"
      }
    }
  }
}
```

### 7.4 临时加载配置

```bash
# 从文件加载
kimi --mcp-config-file /path/to/mcp.json

# 直接传 JSON
kimi --mcp-config '{"mcpServers": {"test": {"url": "https://..."}}}'
```

### 7.5 会话中查看 MCP 状态

```text
/mcp
```

输出会显示：

- 每个服务器的连接状态
- 每个服务器提供的工具列表

### 7.6 MCP 安全注意事项

1. **审批机制**：MCP 工具调用默认需要用户审批（YOLO/AFK 模式下自动批准）
2. **提示词注入风险**：工具返回的内容可能包含恶意指令，只连接可信服务器
3. **OAuth token 存储位置**：`~/.kimi/mcp-oauth/`
4. **升级兼容性**：从旧版本升级后，OAuth token 不会自动迁移，可能需要重新授权

### 7.7 典型 MCP 工作流

```text
1. 配置 Context7 MCP 获取项目文档索引
2. 问 Kimi："这个函数的业务逻辑是什么？"
3. Kimi 调用 Context7 工具查询相关文档
4. Kimi 基于文档回答你的问题
```

---

## 8. Plan 模式：先规划，后动手

Plan 模式适合新功能开发、架构调整、大规模重构等需要先想清楚再写代码的场景。

### 8.1 Plan 模式的核心规则

进入 Plan 模式后：

- AI 只能使用**只读工具**（`ReadFile`、`Grep`、`Glob`、`SearchWeb`、`FetchURL` 等）
- 不能执行 Shell 命令
- 不能写入或修改文件
- 最终把方案写入 plan 文件，提交给用户审批

### 8.2 进入 Plan 模式

```bash
# 启动即进入
kimi --plan

# 单次查询进入
kimi -p "我要加一个缓存层" --plan
```

会话中切换：

```text
/plan
/plan on
/plan off
/plan view     # 查看当前方案
/plan clear    # 清空方案
```

配置文件中设置默认进入：

```toml
default_plan_mode = true
```

### 8.3 Plan 模式的工作流程

```text
1. 用户提出需求
2. AI 调用 EnterPlanMode（或用户手动开启）
3. AI 用只读工具探索代码库
4. AI 把方案写入 plan 文件
5. AI 调用 ExitPlanMode 提交审批
6. 用户选择：执行某条路径 / 拒绝 / 要求修改
7. 退出 Plan 模式后，AI 按选定方案执行
```

### 8.4 提供多个方案路径

如果存在多个可选实施方案，AI 会在 `ExitPlanMode` 中列出 2-3 个选项：

```text
选项 A：用 Redis 做分布式缓存（推荐）
选项 B：用本地内存缓存，简单快速
选项 C：先不改架构，仅在查询层加临时缓存
```

你只能选择其中一条执行。

### 8.5 Plan 模式与 YOLO/AFK 的关系

- `EnterPlanMode` 在 YOLO/AFK 下会自动批准进入
- 但 `ExitPlanMode` 仍然会把方案展示给你审批，不会自动执行

### 8.6 Plan 模式最佳实践

1. **需求模糊时先开 Plan**：避免 AI 盲目改代码
2. **要求 AI 写明风险点**：改动文件清单、潜在风险、回滚策略
3. **多方案比较**：让 AI 给出多个方案，评估后再执行
4. **审批前检查**：用 `/plan view` 再看一遍方案
5. **复杂任务拆分**：大方案可以拆成多个子任务，分别进入 Plan 模式

---

## 9. Sub-agent：拆分复杂任务

Sub-agent 是 Kimi 处理复杂任务的关键机制。主 Agent 可以启动多个子 Agent，每个子 Agent 在独立上下文中运行，完成后返回结果。

### 9.1 为什么要用 Sub-agent

- **隔离上下文**：避免污染主 Agent 的对话历史
- **并行处理**：多个子 Agent 同时调查不同模块
- **专业化分工**：不同子 Agent 负责不同角色（coder、reviewer、planner）
- **持久上下文**：子 Agent 实例可以多次恢复，保留历史

### 9.2 三种内置子 Agent

| 类型 | 用途 | 可用工具 |
|------|------|---------|
| `coder` | 通用软件工程 | 读写文件、Shell、搜索 |
| `explore` | 只读代码探索 | 搜索、阅读、总结（无写入） |
| `plan` | 实现规划 | 只读分析（无 Shell、无写入） |

### 9.3 何时使用哪种 Sub-agent

| 场景 | 推荐类型 |
|------|---------|
| 修改代码、跑测试、生成文件 | `coder` |
| 调查代码库结构、定位问题 | `explore` |
| 制定实现方案、架构设计 | `plan` |

### 9.4 使用示例

```text
用 explore agent 调查这个仓库的认证模块是怎么实现的
```

```text
同时：
1. 用 explore agent 调查数据库迁移流程
2. 用 explore agent 调查 API 认证流程
3. 用 explore agent 调查前端路由结构
```

```text
用 coder agent 实现用户登录接口，先读相关文件再动手
```

### 9.5 Sub-agent 的运行方式

- 通过 `Agent` 工具启动
- 每个子 Agent 有独立 `agent_id`
- 上下文存储在会话目录的 `subagents/<agent_id>/`
- 支持 `run_in_background=true` 在后台运行
- 支持 `resume` 恢复已有实例

### 9.6 Sub-agent 的限制

- **不能嵌套**：子 Agent 不能再创建自己的子 Agent
- 只有根 Agent 能调用 `Agent` 工具
- 子 Agent 超时默认 15 分钟（后台）或无限制（前台）

### 9.7 自定义 Sub-agent

在自定义 Agent 文件中定义：

```yaml
version: 1
agent:
  extend: default
  subagents:
    coder:
      path: ./coder-sub.yaml
      description: "处理编码任务"
    reviewer:
      path: ./reviewer-sub.yaml
      description: "代码审查专家"
```

子 Agent 文件通常继承主 Agent：

```yaml
# coder-sub.yaml
version: 1
agent:
  extend: ./agent.yaml
  system_prompt_args:
    ROLE_ADDITIONAL: |
      你现在作为子 Agent 运行，专注于编码实现...
```

---

## 10. 自定义 Agent

Agent 定义了 AI 的行为方式，包括系统提示词、可用工具和子 Agent。

### 10.1 内置 Agent

| Agent | 特点 |
|-------|------|
| `default` | 默认，适合大多数场景 |
| `okabe` | 实验性，额外启用 `SendDMail` 工具 |

启动时选择：

```bash
kimi --agent okabe
```

### 10.2 创建自定义 Agent

创建 `my-agent.yaml`：

```yaml
version: 1
agent:
  name: my-agent
  system_prompt_path: ./system.md
  tools:
    - "kimi_cli.tools.shell:Shell"
    - "kimi_cli.tools.file:ReadFile"
    - "kimi_cli.tools.file:WriteFile"
```

使用：

```bash
kimi --agent-file /path/to/my-agent.yaml
```

### 10.3 继承与覆盖

```yaml
version: 1
agent:
  extend: default
  system_prompt_path: ./my-prompt.md
  exclude_tools:
    - "kimi_cli.tools.web:SearchWeb"
    - "kimi_cli.tools.web:FetchURL"
```

### 10.4 系统提示词模板变量

系统提示词文件是 Markdown 模板，支持 `${VAR}` 和 Jinja2 的 `{% include %}`：

| 变量 | 说明 |
|------|------|
| `${KIMI_NOW}` | 当前时间（ISO 格式） |
| `${KIMI_WORK_DIR}` | 工作目录路径 |
| `${KIMI_WORK_DIR_LS}` | 工作目录文件列表 |
| `${KIMI_AGENTS_MD}` | 合并后的 `AGENTS.md` 内容 |
| `${KIMI_SKILLS}` | 加载的 Skills 列表 |
| `${KIMI_ADDITIONAL_DIRS_INFO}` | 额外添加的目录信息 |

自定义变量：

```yaml
agent:
  system_prompt_args:
    MY_VAR: "自定义值"
```

在 `system.md` 中使用：

```markdown
# My Agent

当前时间：${KIMI_NOW}
自定义值：${MY_VAR}
```

---

## 11. 高级组合工作流

### 11.1 代码审查工作流

```text
1. /yolo
2. /flow:code-review
3. 根据审查报告，派 coder sub-agent 修复问题
4. 再次 /flow:code-review 验证
```

### 11.2 新功能开发工作流

```text
1. 进入 Plan 模式：/plan
2. 让 AI 分析需求、探索代码库
3. 审批 AI 提交的实现方案
4. 派 coder sub-agent 按方案实现
5. 派 explore sub-agent 验证改动
6. 运行测试，修复失败项
```

### 11.3 多模块并行调查

```text
同时启动 3 个 explore sub-agent：
- 调查认证模块
- 调查数据库层
- 调查前端状态管理

主 Agent 汇总三人结果，给出重构建议
```

### 11.4 无人值守批量处理

```bash
kimi --afk -p "读取 docs/ 下所有 md 文件，生成一份 FAQ"
```

### 11.5 MCP + Skill 组合

```text
1. 配置文档 MCP 服务器（如 Context7）
2. 创建 Skill：doc-query，定义如何调用 MCP 查询文档
3. /skill:doc-query "这个接口的限流策略是什么？"
```

---

## 12. 安全与审批机制

### 12.1 需要审批的操作

| 操作 | 审批要求 |
|------|---------|
| Shell 命令执行 | 每次执行 |
| 文件写入/编辑 | 每次操作 |
| MCP 工具调用 | 每次调用 |
| 停止后台任务 | 每次停止 |

### 12.2 三种自动化模式

| 模式 | 特点 | 风险 |
|------|------|------|
| 默认 | 每次操作都需确认 | 最安全 |
| `/yolo` | 自动批准工具调用，但仍会收到 AI 提问 | 中等 |
| `/afk` | 自动批准 + 自动忽略 AI 提问 | 最高 |

**警告**：YOLO 和 AFK 只在完全信任 AI 和外部环境时使用。

### 12.3 工作区边界

- 文件操作通常在工作目录（及 `--add-dir` 添加的目录）内进行
- 读取工作区外文件需要绝对路径
- 写入工作区外文件需要绝对路径 + 审批

### 12.4 敏感文件保护

以下文件即使明确要求也不会被读取：

- `.env` 文件
- SSH 私钥
- 云凭据文件
- 其他被系统判定为敏感的文件

### 12.5 最佳安全实践

1. 默认模式下仔细审查每个 Shell 命令
2. 写文件前检查路径和内容
3. 不轻易对不熟悉的 MCP 服务器开 YOLO/AFK
4. 重要操作前先 `/fork` 保存会话分支
5. 定期用 `/export` 备份关键会话

---

## 13. 参考与延伸阅读

- 官方文档首页：https://moonshotai.github.io/kimi-cli/
- 中文文档索引：https://moonshotai.github.io/kimi-cli/zh/
- 安装与入门：https://moonshotai.github.io/kimi-cli/zh/guides/getting-started.md
- 配置文件：https://moonshotai.github.io/kimi-cli/zh/configuration/config-files.md
- 平台与模型：https://moonshotai.github.io/kimi-cli/zh/configuration/providers.md
- 环境变量：https://moonshotai.github.io/kimi-cli/zh/configuration/env-vars.md
- 斜杠命令：https://moonshotai.github.io/kimi-cli/zh/reference/slash-commands.md
- CLI 参数：https://moonshotai.github.io/kimi-cli/zh/reference/kimi-command.md
- MCP：https://moonshotai.github.io/kimi-cli/zh/customization/mcp.md
- Agent 与子 Agent：https://moonshotai.github.io/kimi-cli/zh/customization/agents.md
- Skills：https://moonshotai.github.io/kimi-cli/zh/customization/skills.md
- Agent Skills 开放格式：https://agentskills.io/
- MCP 协议官网：https://modelcontextprotocol.io/
- GitHub 仓库：https://github.com/MoonshotAI/kimi-cli

---

## 附录：常见命令速查表

```bash
# 安装与登录
uv tool install kimi-cli
kimi login
kimi --version

# 启动
kimi
kimi -w /path/to/project
kimi --plan
kimi -m kimi-k2

# 单次查询
kimi -p "解释这段代码"
kimi --print -p "生成一个函数"
kimi --quiet -p "总结 README.md"

# 会话
kimi -C
kimi -S <session_id>

# 审批
kimi --yolo
kimi --afk

# Skills
kimi --skills-dir ./my-skills

# MCP
kimi mcp add --transport http name url
kimi mcp list
kimi mcp test name
kimi mcp remove name
```

---

*文档整理完成。如有遗漏或需要针对某个章节展开更深入的示例，可以继续补充。*
