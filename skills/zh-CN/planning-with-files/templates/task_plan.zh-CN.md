# Task Plan: [简要描述]
<!--
  WHAT: 这是整个任务的路线图。把它当作你“磁盘上的工作记忆”。
  WHY: 50+ 次工具调用之后，最初目标很容易被遗忘。这个文件让目标保持新鲜。
  WHEN: 在开始任何工作之前先创建它。每完成一个阶段就更新一次。
-->

## Goal
<!--
  WHAT: 用一句清晰的话描述你要达成的目标。
  WHY: 这是你的北极星。反复阅读它能让你始终聚焦最终状态。
  EXAMPLE: "Create a Python CLI todo app with add, list, and delete functionality."
-->
[用一句话描述最终要交付的状态]

## Current Phase
<!--
  WHAT: 当前在做哪个阶段（例如 "Phase 1"、"Phase 3"）。
  WHY: 快速定位你在任务中的位置。推进时记得更新它。
-->
Phase 1

## Phases
<!--
  WHAT: 将任务拆成 3-7 个逻辑阶段。每个阶段都应可独立完成。
  WHY: 分阶段能避免被任务压垮，并让进度可视化。
  WHEN: 每完成一个阶段就更新状态：pending → in_progress → complete
-->

### Phase 1: 需求与调研
<!--
  WHAT: 弄清要做什么，并收集初始信息。
  WHY: 不理解就开干只会浪费时间。该阶段用于防止无效努力。
-->
- [ ] 理解用户意图
- [ ] 识别约束与需求
- [ ] 将发现记录到 findings.md
- **Status:** in_progress
<!--
  STATUS VALUES:
  - pending: 未开始
  - in_progress: 正在进行
  - complete: 已完成
-->

### Phase 2: 规划与结构
<!--
  WHAT: 决定如何解决问题，以及采用什么结构。
  WHY: 好的规划能避免返工。把决策与理由写下来，防止之后忘记。
-->
- [ ] 定义技术方案
- [ ] 如有需要，创建项目结构
- [ ] 记录关键决策与理由
- **Status:** pending

### Phase 3: 实现
<!--
  WHAT: 真正开始构建/创建/编写解决方案。
  WHY: 主要工作发生在这里。必要时拆分更小的子任务。
-->
- [ ] 按计划逐步执行
- [ ] 先把代码写入文件，再执行
- [ ] 增量测试
- **Status:** pending

### Phase 4: 测试与验证
<!--
  WHAT: 验证功能是否满足需求。
  WHY: 尽早发现问题能节省大量时间。把测试结果记录到 progress.md。
-->
- [ ] 验证所有需求已满足
- [ ] 将测试结果记录到 progress.md
- [ ] 修复发现的问题
- **Status:** pending

### Phase 5: 交付
<!--
  WHAT: 最终检查并交付给用户。
  WHY: 确保没有遗漏，交付物完整。
-->
- [ ] 复查所有输出文件
- [ ] 确认交付物完整
- [ ] 交付给用户
- **Status:** pending

## Key Questions
<!--
  WHAT: 任务过程中需要回答的关键问题。
  WHY: 这些问题会引导你的调研与决策。边做边填写答案。
  EXAMPLE:
    1. Should tasks persist between sessions? (Yes - need file storage)
    2. What format for storing tasks? (JSON file)
-->
1. [需要回答的问题]
2. [需要回答的问题]

## Decisions Made
<!--
  WHAT: 已做出的技术/设计决策，以及背后的理由。
  WHY: 你会忘记当初为什么这么选。这个表用于帮助回忆与解释。
  WHEN: 每当做出重要选择（技术、方案、结构）就更新。
  EXAMPLE:
    | Use JSON for storage | Simple, human-readable, built-in Python support |
-->
| Decision | Rationale |
|----------|-----------|
|          |           |

## Errors Encountered
<!--
  WHAT: 记录遇到的每个错误、尝试次数、以及如何解决。
  WHY: 记录错误能避免重复踩坑，这是学习的关键。
  WHEN: 一旦发生错误就立刻添加，即使你很快修好了也要写。
  EXAMPLE:
    | FileNotFoundError | 1 | Check if file exists, create empty list if not |
    | JSONDecodeError | 2 | Handle empty file case explicitly |
-->
| Error | Attempt | Resolution |
|-------|---------|------------|
|       | 1       |            |

## Notes
<!--
  REMINDERS:
  - 推进时更新阶段状态：pending → in_progress → complete
  - 重大决策前重读本计划（操控注意力）
  - 记录所有错误（避免重复）
  - 不要重复失败动作，要改变策略
-->
- 推进时更新阶段状态：pending → in_progress → complete
- 重大决策前重读本计划（操控注意力）
- 记录所有错误（避免重复）

