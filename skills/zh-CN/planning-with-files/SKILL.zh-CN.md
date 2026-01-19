---
name: planning-with-files
version: "2.0.1"
description: 为复杂任务实现 Manus 风格的“基于文件的计划”。创建 task_plan.md、findings.md、progress.md。适用于复杂多步任务、研究项目，或任何预计需要 >5 次工具调用的任务。
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, WebFetch, WebSearch
hooks:
  PreToolUse:
    - matcher: "Write|Edit|Bash"
      hooks:
        - type: command
          command: "cat task_plan.md 2>/dev/null | head -30 || true"
  Stop:
    - hooks:
        - type: command
          command: "${CLAUDE_PLUGIN_ROOT}/scripts/check-complete.sh"
---


# 用文件做规划（Planning with Files）

像 Manus 那样工作：用持久化的 Markdown 文件作为你的“磁盘工作记忆”。

## 重要：文件放在哪里

使用该技能时：

- **模板**存放在技能目录 `${CLAUDE_PLUGIN_ROOT}/templates/`
- **你的规划文件**（`task_plan.md`、`findings.md`、`progress.md`）应创建在**你的项目目录**——也就是你正在工作的工程根目录

| 位置 | 放什么 |
|----------|-----------------|
| 技能目录（`${CLAUDE_PLUGIN_ROOT}/`） | 模板、脚本、参考文档 |
| 项目目录 | `task_plan.md`、`findings.md`、`progress.md` |

这样你的规划文件会和代码放在一起，而不是埋在技能安装目录里。

## 快速开始

开始任何复杂任务之前：

1. 在项目目录**创建 `task_plan.md`** —— 参考 [templates/task_plan.md](../../planning-with-files/templates/task_plan.md)（也可看中文模板 [templates/task_plan.zh-CN.md](templates/task_plan.zh-CN.md)）
2. 在项目目录**创建 `findings.md`** —— 参考 [templates/findings.md](../../planning-with-files/templates/findings.md)（中文： [templates/findings.zh-CN.md](templates/findings.zh-CN.md)）
3. 在项目目录**创建 `progress.md`** —— 参考 [templates/progress.md](../../planning-with-files/templates/progress.md)（中文： [templates/progress.zh-CN.md](templates/progress.zh-CN.md)）
4. **重大决策前先重读计划** —— 把目标刷新到注意力窗口
5. **每个阶段后更新** —— 标记完成、记录错误

> 注意：这三个规划文件都应创建在当前工作目录（项目根目录），不要创建在技能安装目录。

## 核心模式

```
上下文窗口 = 内存（易失、有限）
文件系统 = 磁盘（持久、近乎无限）

→ 重要信息写到磁盘里。
```

## 文件用途

| 文件 | 用途 | 何时更新 |
|------|---------|----------------|
| `task_plan.md` | 阶段、进度、决策 | 每个阶段结束后 |
| `findings.md` | 调研结果、发现 | 任何发现之后 |
| `progress.md` | 会话日志、测试结果 | 会话过程中持续更新 |

## 关键规则

### 1. 先建计划
没有 `task_plan.md` 不要开始复杂任务。不可协商。

### 2. 2-动作规则（2-Action Rule）
> “每做完 2 次 view/browser/search 操作后，立刻把关键结论写入文本文件。”

防止视觉/多模态信息在上下文中丢失。

### 3. 决策前先读
重大决策前先读计划文件，把目标保持在注意力窗口里。

### 4. 行动后更新
完成任一阶段后：
- 标记阶段状态：`in_progress` → `complete`
- 记录遇到的任何错误
- 记录新建/修改的文件

### 5. 记录所有错误
每个错误都写入计划文件。这样会持续积累知识，避免重复踩坑。

```markdown
## Errors Encountered
| Error | Attempt | Resolution |
|-------|---------|------------|
| FileNotFoundError | 1 | Created default config |
| API timeout | 2 | Added retry logic |
```

### 6. 永不重复失败
```
if action_failed:
    next_action != same_action
```
记录你尝试过什么，并改变策略。

## 3 次失败协议（3-Strike Error Protocol）

```
ATTEMPT 1: Diagnose & Fix
  → Read error carefully
  → Identify root cause
  → Apply targeted fix

ATTEMPT 2: Alternative Approach
  → Same error? Try different method
  → Different tool? Different library?
  → NEVER repeat exact same failing action

ATTEMPT 3: Broader Rethink
  → Question assumptions
  → Search for solutions
  → Consider updating the plan

AFTER 3 FAILURES: Escalate to User
  → Explain what you tried
  → Share the specific error
  → Ask for guidance
```

## 读/写决策矩阵

| 场景 | 动作 | 原因 |
|-----------|--------|--------|
| 刚写完一个文件 | 不要读 | 内容还在上下文中 |
| 看过图片/PDF | 立刻写 findings | 多模态信息容易丢 |
| 浏览器返回数据 | 写入文件 | 截图不会持久化 |
| 开始新阶段 | 读 plan/findings | 上下文可能变旧 |
| 发生错误 | 读相关文件 | 修复需要当前状态 |
| 间隔一段时间恢复 | 读三份规划文件 | 恢复现场 |

## 5 问重启测试（5-Question Reboot Test）

如果你能回答这些问题，说明上下文管理很稳：

| 问题 | 答案来源 |
|----------|---------------|
| 我在哪？ | task_plan.md 当前阶段 |
| 我要去哪？ | 剩余阶段 |
| 目标是什么？ | 计划里的 Goal |
| 我学到了什么？ | findings.md |
| 我做了什么？ | progress.md |

## 何时使用这种模式

**适用于：**
- 多步骤任务（3+ 步）
- 调研任务
- 构建/创建项目
- 会涉及大量工具调用的任务
- 任何需要组织与跟踪的工作

**可跳过：**
- 简单问题
- 单文件小改
- 快速查一眼

## 模板

复制这些模板开始：

- [templates/task_plan.md](../../planning-with-files/templates/task_plan.md) — 阶段跟踪
- [templates/findings.md](../../planning-with-files/templates/findings.md) — 调研/发现沉淀
- [templates/progress.md](../../planning-with-files/templates/progress.md) — 会话日志

（中文模板： [templates/task_plan.zh-CN.md](templates/task_plan.zh-CN.md)、[templates/findings.zh-CN.md](templates/findings.zh-CN.md)、[templates/progress.zh-CN.md](templates/progress.zh-CN.md)）

## 脚本

用于自动化的辅助脚本：

- `scripts/init-session.sh` — 初始化三份规划文件
- `scripts/check-complete.sh` — 校验所有阶段是否完成

## 高级主题

- **Manus 原则：** 参见 [reference.md](../../planning-with-files/reference.md)（中文： [reference.zh-CN.md](reference.zh-CN.md)）
- **真实示例：** 参见 [examples.md](../../planning-with-files/examples.md)（中文： [examples.zh-CN.md](examples.zh-CN.md)）

## 反模式（Anti-Patterns）

| 不要做 | 改为做 |
|-------|------------|
| 用 TodoWrite 作为持久化 | 创建 task_plan.md |
| 只说一次目标就忘了 | 决策前重读计划 |
| 把错误藏起来默默重试 | 把错误记录到计划里 |
| 把所有内容塞进上下文 | 把大内容写到文件 |
| 一上来就开始执行 | 先创建计划文件 |
| 重复失败动作 | 记录尝试并改变策略 |
| 在技能目录里建文件 | 在项目目录里建文件 |

