# 进度日志（Progress Log）
<!--
  WHAT: 会话日志——按时间顺序记录你做了什么、什么时候做的、发生了什么。
  WHY: 在 5 问重启测试里回答“我做了什么？”。也方便在中断后恢复现场。
  WHEN: 每完成一个阶段或遇到错误后更新。比 task_plan.md 更细。
-->

## Session: [DATE]
<!--
  WHAT: 本次工作会话的日期。
  WHY: 记录工作发生的时间，便于间隔较久后恢复。
  EXAMPLE: 2026-01-15
-->

### Phase 1: [标题]
<!--
  WHAT: 本阶段采取的行动的详细日志。
  WHY: 提供“做过什么”的上下文，便于恢复或排障。
  WHEN: 做的过程中持续更新，至少在阶段完成时更新。
-->
- **Status:** in_progress
- **Started:** [timestamp]
<!--
  STATUS: 同 task_plan.md（pending、in_progress、complete）
  TIMESTAMP: 开始该阶段的时间（例如 "2026-01-15 10:00"）
-->
- Actions taken:
  <!--
    WHAT: 列出你执行过的具体动作。
    EXAMPLE:
      - Created todo.py with basic structure
      - Implemented add functionality
      - Fixed FileNotFoundError
  -->
  -
- Files created/modified:
  <!--
    WHAT: 你创建或修改了哪些文件。
    WHY: 快速定位触及范围，便于 review 与 debug。
    EXAMPLE:
      - todo.py (created)
      - todos.json (created by app)
      - task_plan.md (updated)
  -->
  -

### Phase 2: [标题]
<!--
  WHAT: 与 Phase 1 相同结构，用于下一阶段。
  WHY: 每个阶段单独记录，进度更清晰。
-->
- **Status:** pending
- Actions taken:
  -
- Files created/modified:
  -

## Test Results（测试结果）
<!--
  WHAT: 记录你运行的测试、输入、预期与实际结果。
  WHY: 用于证明功能已验证，也能帮助发现回归。
  WHEN: 测试过程中持续更新，尤其是在 Phase 4（测试与验证）。
  EXAMPLE:
    | Add task | python todo.py add "Buy milk" | Task added | Task added successfully | ✓ |
    | List tasks | python todo.py list | Shows all tasks | Shows all tasks | ✓ |
-->
| Test | Input | Expected | Actual | Status |
|------|-------|----------|--------|--------|
|      |       |          |        |        |

## Error Log（错误日志）
<!--
  WHAT: 记录每个错误的时间、内容、尝试次数与解决方式。
  WHY: 比 task_plan.md 的错误表更细，有助于复盘与学习。
  WHEN: 出错后立刻写，即使很快修好也要写。
  EXAMPLE:
    | 2026-01-15 10:35 | FileNotFoundError | 1 | Added file existence check |
    | 2026-01-15 10:37 | JSONDecodeError | 2 | Added empty file handling |
-->
<!-- 保留所有错误 - 能避免重复踩坑 -->
| Timestamp | Error | Attempt | Resolution |
|-----------|-------|---------|------------|
|           |       | 1       |            |

## 5 问重启检查（5-Question Reboot Check）
<!--
  WHAT: 5 个问题用来检验你的上下文是否稳固。能回答出来就说明方向没跑偏。
  WHY: 这是“重启测试”——能答完 5 个问题，就能有效恢复工作。
  WHEN: 定期更新，尤其在中断后恢复或上下文重置时。

  THE 5 QUESTIONS:
  1. Where am I? → Current phase in task_plan.md
  2. Where am I going? → Remaining phases
  3. What's the goal? → Goal statement in task_plan.md
  4. What have I learned? → See findings.md
  5. What have I done? → See progress.md (this file)
-->
<!-- 能回答这些就说明上下文稳 -->
| Question | Answer |
|----------|--------|
| Where am I? | Phase X |
| Where am I going? | Remaining phases |
| What's the goal? | [goal statement] |
| What have I learned? | See findings.md |
| What have I done? | See above |

---
<!--
  REMINDER:
  - 每完成一个阶段或遇到错误后更新
  - 尽量详细 - 这是你的“发生了什么”日志
  - 记录错误的时间戳，便于追踪
-->
*每完成一个阶段或遇到错误后更新*

