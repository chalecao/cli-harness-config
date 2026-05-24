# CLI Harness Config

用于初始化 AI Agent Harness 工程系统的配置模板库，支持多种 AI CLI 工具快速集成。

## 项目简介

本项目提供了一套完整的 AI Agent Harness 工程配置模板，可以直接复制到不同的 CLI 工具配置目录中使用。通过这套配置，可以为 AI 编程助手建立规范化的工作流程、约束规则和最佳实践。

## 支持的 CLI 工具

目前支持以下 CLI 工具： 

| 工具 | 配置目录 |
|------|----------|
| Qoder | `.qoder/` |
| Trae | `.trae/` |

## 目录结构

```
cli-harness-config/
├── .qoder/                    # Qoder CLI 配置
│   ├── agents/                # 代理配置
│   │   ├── code-review-agent.md
│   │   ├── coding-agent.md
│   │   ├── explore-agent.md
│   │   └── security-reviewer.md
│   ├── commands/              # 命令配置
│   │   ├── init.md            # 初始化命令
│   │   ├── audit.md           # 审计命令
│   │   ├── develop-flow.md    # 开发流程
│   │   └── ...
│   └── skills/                # 技能配置
│       ├── init/              # 初始化技能
│       ├── audit/             # 审计技能
│       ├── brainstorming/     # 头脑风暴
│       ├── test-driven-development/  # TDD 工作流
│       └── ...
└── .trae/                     # Trae CLI 配置（结构同 .qoder）
```

## 核心功能

### 1. 项目初始化 (`harness:init`)
- 自动检测技术栈（TypeScript/Python/Go/Rust 等）
- 生成六层 Harness 结构
- 创建 CLAUDE.md、Hooks、Skills 等核心文件

### 2. 开发工作流支持
- **头脑风暴** (`brainstorming`) - 需求探索和设计
- **编写计划** (`writing-plans`) - 实现前规划
- **TDD 开发** (`test-driven-development`) - 测试驱动开发
- **系统调试** (`systematic-debugging`) - 科学调试流程
- **代码审查** (`requesting-code-review`) - 代码审查请求

### 3. 质量保障
- **审计** (`audit`) - Harness 健康检查
- **验证** (`verification-before-completion`) - 完成前验证
- **演进** (`evolve`) - 持续优化和清理

### 4. 高级功能
- **并行代理** (`dispatching-parallel-agents`) - 多任务并行
- **Git Worktrees** (`using-git-worktrees`) - 隔离工作空间
- **金丝雀部署** (`canary`) - 预发布规划

## 使用方法

### 方法一：直接复制

将对应 CLI 工具的配置目录复制到你的项目根目录：

```bash
# 使用 Qoder
cp -r .qoder /path/to/your/project/

# 使用 Trae
cp -r .trae /path/to/your/project/
```

### 方法二：选择性复制

根据需要复制特定的配置文件：

```bash
# 只复制核心技能
cp -r .qoder/skills/init /path/to/your/project/.qoder/skills/
cp -r .qoder/skills/using-harness /path/to/your/project/.qoder/skills/
```

## Harness 六层架构

| 层级 | 组件 | 职责 |
|------|------|------|
| 1. 记忆层 | `CLAUDE.md` | 静态知识：架构约定、禁止规则、测试命令 |
| 2. 规则层 | `settings.json` | 确定性行为：权限、模型、输出配置 |
| 3. 技能层 | `skills/` + `commands/` | 按需知识和手动触发工作流 |
| 4. 代理层 | `agents/` | 上下文隔离的专用子代理 |
| 5. 钩子层 | `hooks/` | 确定性强制执行 |
| 6. 工具层 | MCP Servers | 能力扩展：外部服务集成 |

## 配置说明

### Skills（技能）

技能是按需加载的知识模块，每个技能包含：
- `SKILL.md` - 技能定义和使用说明
- `evals/evals.json` - 评估配置（可选）
- `UPSTREAM.md` - 上游来源说明（可选）
- `harness-delta.md` - 与上游的差异说明（可选）

### Commands（命令）

命令是手动触发的快捷操作，例如：
- `/init` - 初始化 Harness
- `/audit` - 审计现有配置
- `/review-pr` - PR 代码审查

### Agents（代理）

代理是上下文隔离的专用 AI 实例：
- `coding-agent.md` - 通用编程代理
- `code-review-agent.md` - 代码审查代理
- `explore-agent.md` - 代码探索代理
- `security-reviewer.md` - 安全审查代理

## 最佳实践

1. **渐进式采用** - 先使用核心技能，再根据需要添加其他技能
2. **定期审计** - 使用 `audit` 命令检查配置健康度
3. **持续演进** - 使用 `evolve` 命令清理过时规则
4. **保留上下文** - 通过 `archive` 技能管理历史记录

## 相关资源

- [Harness 工程理念](https://github.com/obra/superpowers) - 基于 superpowers v5.1.0
- [AI Agent 最佳实践](https://docs.anthropic.com/claude/docs) - Claude 官方文档

## 许可证

MIT License
