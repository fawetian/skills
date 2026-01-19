# Agent Skills Specification

[English](README.md) | [中文](README.zh-CN.md)

The full specification is located at: https://agentskills.io/specification

## Quick Reference

### Required Frontmatter

```yaml
---
name: skill-name        # Unique identifier (lowercase, hyphens)
description: ...        # What the skill does and when to use it
---
```

### Optional Frontmatter

```yaml
---
source: anthropic/skills | self | <url>  # Origin of the skill
license: Apache-2.0                       # License if applicable
---
```
