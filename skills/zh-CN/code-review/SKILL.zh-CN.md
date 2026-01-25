---
name: code-review
description: 基于多智能体并结合置信度评分的拉取请求自动化代码审查。
source: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review
---

# Code Review

当用户请求 /code-review 或希望进行自动化 PR 审查时使用该技能。

## 工作流程

1. 资格检查（Haiku 代理）：
   - 若 PR 已关闭、是草稿、很小或自动生成，或已被你审查过，则跳过。
2. 收集指导（Haiku 代理）：
   - 返回相关 CLAUDE.md 文件的路径：根目录的 CLAUDE.md，以及 PR 涉及目录下的任何 CLAUDE.md。
3. 总结变更（Haiku 代理）。
4. 独立审查（5 个并行 Sonnet 代理）。每个代理返回问题与理由：
   - 代理 1：CLAUDE.md 合规性。
   - 代理 2：仅基于 diff 的明显 bug（避免额外上下文）。
   - 代理 3：git blame 或历史上下文。
   - 代理 4：此前涉及这些文件的 PR。
   - 代理 5：修改文件中的代码注释。
5. 置信度评分（每个问题并行 Haiku 评分）：
   - 使用以下标准为每个问题打分 0-100：
     - 0：完全不确定。误报或已存在的问题。
     - 25：较不确定。可能真实，也可能误报。
     - 50：中等确定。真实但较小或不太可能。
     - 75：高度确定。真实、重要，或在 CLAUDE.md 中明确要求。
     - 100：绝对确定。一定真实且频繁出现。
   - 对于 CLAUDE.md 问题，确认该指导明确指出该问题。
6. 过滤掉评分 < 80 的问题。若没有剩余问题，不发表评论。
7. 在发布前重新检查资格（Haiku 代理）。
8. 使用 `gh` 发布简短审查评论：
   - 不使用 emoji。
   - 为每个问题附上完整 SHA 和行范围链接。

## 避免的误报

- 已存在的问题或 PR 变更范围之外的代码。
- 看起来像 bug 但实际上不是的问题。
- 细枝末节或风格问题（除非 CLAUDE.md 明确要求）。
- 会被 lint、类型检查或 CI 捕获的问题（导入、格式、类型错误等）。
- 一般性的质量问题，除非 CLAUDE.md 明确要求。
- 代码中明确忽略的事项（lint ignore 注释）。
- 与 PR 目标一致的有意行为变更。

## 注意事项

- 不运行构建、测试或类型检查。
- 使用 `gh` 进行 GitHub 交互。
- 先列一个 todo 清单。
- 引用并链接每个问题。

## 评论格式

当仍有问题时：

```
### Code review

Found N issues:

1. <brief description> (CLAUDE.md says "<...>" or bug rationale)

<https://github.com/owner/repo/blob/<full-sha>/path/file.ext#Lx-Ly>

2. ...

Generated with [Claude Code](https://claude.ai/code)

<sub>- If this code review was useful, please react with +1. Otherwise, react with -1.</sub>
```

如果过滤后没有问题，别评论。若被要求仍要评论，使用：

```
### Code review

No issues found. Checked for bugs and CLAUDE.md compliance.

Generated with [Claude Code](https://claude.ai/code)
```

## 链接格式要求

- 使用完整的 git SHA。
- 使用 `#Lstart-Lend`，并至少包含一行上下文。
- 使用该 PR 所在仓库名。
