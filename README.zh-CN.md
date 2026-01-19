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

## 技能来源

本仓库中的技能来自不同来源：

| 来源 | 说明 |
|------|------|
| `self` | 自己编写的技能 |
| `anthropic/skills` | [Anthropic 官方技能](https://github.com/anthropics/skills) |
| `community` | 开源社区贡献 |

每个技能的 `SKILL.md` 前置元数据（frontmatter）中都包含 `source` 字段，用于记录其来源。

## SKILL.md 格式

```markdown
---
name: skill-name
description: What this skill does and when to use it
source: anthropic/skills | self | <github-url>
---

# Skill Instructions

[Instructions that Claude will follow]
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
Use skill-creator to create a new skill for [your use case]
```

## 参考

- [What are skills?](https://support.claude.com/en/articles/12512176-what-are-skills)
- [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [How to create custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Agent Skills Specification](https://agentskills.io/specification)

