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

## Skill Sources

Skills in this repository come from various sources:

| Source | Description |
|--------|-------------|
| `self` | Self-written skills |
| `anthropic/skills` | [Official Anthropic skills](https://github.com/anthropics/skills) |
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
