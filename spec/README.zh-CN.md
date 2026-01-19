# Agent Skills 规范

[English](README.md) | [中文](README.zh-CN.md)

完整规范地址： https://agentskills.io/specification

## 快速参考

### 必填 Frontmatter

```yaml
---
name: skill-name        # 唯一标识（小写、连字符）
description: ...        # 技能做什么，以及何时使用
---
```

### 可选 Frontmatter

```yaml
---
source: anthropic/skills | self | <url>  # 技能来源
license: Apache-2.0                       # 如适用，填写许可证
---
```

