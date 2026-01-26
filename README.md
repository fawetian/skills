# My Claude Skills

[English](README.md) | [中文](README.zh-CN.md)

Personal collection of Claude skills for daily use. Skills are folders of instructions, scripts, and resources that Claude loads dynamically to improve performance on specialized tasks.

## Directory Structure

```
skills/
├── skills/           # All skill folders
│   └── <skill-name>/
│       ├── SKILL.md  # Main skill file (required)
│       └── ...       # Supporting files (optional)
├── spec/             # Agent Skills specification reference
├── template/         # Skill template for creating new skills
└── README.md
```

## Available Skills

| Skill | Description | Source |
|-------|-------------|--------|
| **agent-browser** | Automates browser interactions for web testing, form filling, screenshots, and data extraction. Use when navigating websites, interacting with web pages, filling forms, taking screenshots, testing web applications, or extracting information. | `anthropic/skills` |
| **code-annotator** | Automatically adds Chinese annotations to project code to aid learning and understanding. Analyzes the project architecture and generates a learning guide. | `self` |
| **code-review** | Automated code review for pull requests using multiple specialized agents with confidence-based scoring. | `anthropics/claude-plugins-official` |
| **code-simplifier** | Simplifies and refines code for clarity, consistency, and maintainability while preserving all functionality. Focuses on recently modified code unless instructed otherwise. | `anthropics/claude-plugins-official` |
| **commit-commands** | Streamline your git workflow with simple commands for committing, pushing, and creating pull requests. | `anthropics/claude-plugins-official` |
| **connect** | Connect Claude to any app. Send emails, create issues, post messages, update databases - take real actions across Gmail, Slack, GitHub, Notion, and 1000+ services. | `anthropic/skills` |
| **doc-coauthoring** | Guide users through a structured workflow for co-authoring documentation. Use when writing documentation, proposals, technical specs, decision docs, or similar structured content. | `anthropic/skills` |
| **mcp-builder** | Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools. | `anthropic/skills` |
| **planning-with-files** | Implements Manus-style file-based planning for complex tasks. Creates task_plan.md, findings.md, and progress.md. Use for complex multi-step tasks, research projects, or any task requiring >5 tool calls. | `self` |
| **product-requirements** | Interactive Product Owner skill for requirements gathering, analysis, and PRD generation. Triggers when users request product requirements, feature specification, PRD creation. | `anthropic/skills` |
| **ralph-loop** | Continuous self-referential AI loops for interactive iterative development, implementing the Ralph Wiggum technique. | `anthropics/claude-plugins-official` |
| **skill-creator** | Guide for creating effective skills that extend Claude's capabilities with specialized knowledge, workflows, or tool integrations. | `anthropic/skills` |

## Skill Sources

Skills in this repository come from various sources:

| Source | Description |
|--------|-------------|
| `self` | Self-written skills |
| `anthropic/skills` | [Official Anthropic skills](https://github.com/anthropics/skills) |
| `anthropics/claude-plugins-official` | [Official Claude plugins](https://github.com/anthropics/claude-plugins-official) |
| `community` | Open source community contributions |

Each skill's `SKILL.md` frontmatter includes a `source` field to track origin.

## SKILL.md Format

```markdown
---
name: skill-name
description: What this skill does and when to use it
source: anthropic/skills | self | <github-url>
---

# Skill Instructions

[Instructions that Claude will follow]
```

## Usage

### In Claude Code

Register this repository as a plugin marketplace:

```
/plugin marketplace add <your-github-username>/skills
```

Or directly use skills by mentioning them in conversation.

### Creating New Skills

Use the `skill-creator` skill:

```
Use skill-creator to create a new skill for [your use case]
```

## References

- [What are skills?](https://support.claude.com/en/articles/12512176-what-are-skills)
- [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [How to create custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Agent Skills Specification](https://agentskills.io/specification)
