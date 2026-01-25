---
name: ralph-loop
description: 通过 Ralph Wiggum 技术实现的自我引用式循环迭代开发。
source: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/ralph-loop
---

# Ralph Loop

Ralph Loop 实现了 Ralph Wiggum 技术：在连续循环中执行任务，每次迭代都将相同的提示重新输入，并让模型通过文件与 git 历史看到之前的工作。

## /ralph-loop

通过运行本技能中的设置脚本，在当前会话启动 Ralph loop：

```bash
scripts/setup-ralph-loop.sh PROMPT [--max-iterations N] [--completion-promise TEXT]
```

完成设置后，开始处理任务。当你尝试退出时，停止钩子会把相同的提示再次输入，进入下一轮迭代。

关键规则：如果设置了完成承诺，只有在该承诺完全且毫无疑问为真时才能输出它。

### 选项

- `--max-iterations <n>`：在自动停止之前的最大迭代次数。
- `--completion-promise <text>`：完成承诺的短语。

### 完成承诺

要标记完成，输出：

```
<promise>YOUR_PROMISE</promise>
```

不要用错误的承诺来结束循环。

## /cancel-ralph

取消激活的 Ralph loop（移除循环状态文件）：

1. 检查 `.claude/ralph-loop.local.md` 是否存在。
2. 若不存在，回复：“No active Ralph loop found.”
3. 若存在：
   - 读取它以获取 `iteration: N`。
   - 删除该文件。
   - 回复：“Cancelled Ralph loop (was at iteration N)”

## /ralph-help

解释 Ralph Loop 是什么以及如何使用，需包含：

- 核心循环概念及其自我引用的原因。
- 可用命令：`/ralph-loop` 与 `/cancel-ralph`。
- 示例：
  - `/ralph-loop "Refactor the cache layer" --max-iterations 20`
  - `/ralph-loop "Add tests" --completion-promise "TESTS COMPLETE"`
- 何时使用、何时不使用。
- 链接：
  - https://ghuntley.com/ralph/
  - https://github.com/mikeyobrien/ralph-orchestrator

## 文件

- `.claude/ralph-loop.local.md`：由设置脚本创建的循环状态文件。
- `hooks/stop-hook.sh`：执行循环的停止钩子。
- `scripts/setup-ralph-loop.sh`：初始化循环状态的设置脚本。
