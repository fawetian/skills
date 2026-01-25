# 我的 Claude 技能集

[English](README.md) | [中文](README.zh-CN.md)

这是一个用于日常使用的 Claude 技能个人合集。技能（skill）是一组指令、脚本与资源文件夹，Claude 会按需动态加载，以提升在特定任务上的表现。

## 目录结构

```
skills/
├── skills/           # 所有技能文件夹
│   └── <skill-name>/
│       ├── SKILL.md  # 技能主文件（必需）
│       └── ...       # 辅助文件（可选）
├── spec/             # Agent Skills 规范参考
├── template/         # 新建技能的模板
└── README.md
```

## 可用技能

| 技能 | 描述 | 来源 |
|------|------|------|
| **agent-browser** | 自动化浏览器交互，用于网页测试、表单填充、截图和数据提取。在需要导航网站、与网页交互、填充表单、截图、测试网络应用或提取信息时使用。 | `anthropic/skills` |
| **code-annotator** | 自动为项目代码添加中文注释，帮助学习和理解代码。分析项目架构、生成学习教程。 | `self` |
| **code-review** | 基于多智能体并结合置信度评分的拉取请求自动化代码审查。 | `anthropics/claude-plugins-official` |
| **code-simplifier** | 简化和改进代码，提高清晰度、一致性和可维护性，同时保留所有功能。专注于最近修改的代码，除非另有说明。 | `anthropics/claude-plugins-official` |
| **commit-commands** | 使用简单命令简化提交、推送与创建 PR 的 git 工作流。 | `anthropics/claude-plugins-official` |
| **connect** | 将 Claude 连接到任何应用。发送电子邮件、创建问题、发布消息、更新数据库 - 在 Gmail、Slack、GitHub、Notion 和 1000+ 服务中采取实际行动。 | `anthropic/skills` |
| **doc-coauthoring** | 指导用户通过结构化工作流进行文档共同创作。在编写文档、提案、技术规范、决策文档或类似结构化内容时使用。 | `anthropic/skills` |
| **mcp-builder** | 创建高质量 MCP（模型上下文协议）服务器的指南，使 LLM 能够通过设计良好的工具与外部服务交互。 | `anthropic/skills` |
| **planning-with-files** | 实现 Manus 风格的基于文件的规划，用于复杂任务。创建 task_plan.md、findings.md 和 progress.md。用于复杂多步骤任务、研究项目或任何需要 >5 个工具调用的任务。 | `self` |
| **product-requirements** | 交互式产品经理技能，用于需求收集、分析和 PRD 生成。当用户请求产品需求、功能规范、PRD 创建时触发。 | `anthropic/skills` |
| **ralph-loop** | 通过 Ralph Wiggum 技术实现的自我引用式循环迭代开发。 | `anthropics/claude-plugins-official` |
| **skill-creator** | 创建有效技能的指南，这些技能通过专业知识、工作流或工具集成来扩展 Claude 的功能。 | `anthropic/skills` |

## 技能来源

本仓库中的技能来自不同来源：

| 来源 | 说明 |
|------|------|
| `self` | 自己编写的技能 |
| `anthropic/skills` | [Anthropic 官方技能](https://github.com/anthropics/skills) |
| `anthropics/claude-plugins-official` | [Claude 官方插件](https://github.com/anthropics/claude-plugins-official) |
| `community` | 开源社区贡献 |

每个技能的 `SKILL.md` 前置元数据（frontmatter）中都包含 `source` 字段，用于记录其来源。

## SKILL.md 格式

```markdown
---
name: skill-name
description: 该技能做什么，以及何时使用
source: anthropic/skills | self | <github-url>
---

# 技能说明

[Claude 会遵循的指令]
```

## 使用方式

### 在 Claude Code 中

将此仓库注册为插件市场：

```
/plugin marketplace add <your-github-username>/skills
```

也可以在对话中直接提到技能名来使用对应技能。

### 创建新技能

使用 `skill-creator` 技能：

```
使用 skill-creator 为你的场景创建新技能
```

## 参考

- [什么是 skills？](https://support.claude.com/en/articles/12512176-what-are-skills)
- [在 Claude 中使用 skills](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [如何创建自定义 skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Agent Skills 规范](https://agentskills.io/specification)
