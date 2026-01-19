# 发现与决策（Findings & Decisions）
<!--
  WHAT: 任务的知识库。存放你发现与做出的所有决定。
  WHY: 上下文窗口有限。该文件是你的“外部记忆”——持久且近乎无限。
  WHEN: 任何发现之后都要更新，尤其是在 2 次 view/browser/search 操作之后（2-动作规则）。
-->

## Requirements（需求）
<!--
  WHAT: 用户的诉求拆解成具体需求点。
  WHY: 让需求始终可见，避免忘记要交付什么。
  WHEN: 在 Phase 1（需求与调研）期间填写。
  EXAMPLE:
    - Command-line interface
    - Add tasks
    - List all tasks
    - Delete tasks
    - Python implementation
-->
<!-- 从用户请求中整理 -->
-

## Research Findings（调研发现）
<!--
  WHAT: 来自网页搜索、文档阅读或探索的关键结论。
  WHY: 多模态信息（图片、浏览器结果）不会稳定保留。要立刻写下来。
  WHEN: 每做完 2 次 view/browser/search 操作后，就更新本节（2-动作规则）。
  EXAMPLE:
    - Python's argparse module supports subcommands for clean CLI design
    - JSON module handles file persistence easily
    - Standard pattern: python script.py <command> [args]
-->
<!-- 探索过程中得到的关键结论 -->
-

## Technical Decisions（技术决策）
<!--
  WHAT: 你做出的架构/实现选择，以及理由。
  WHY: 你会忘记当初为什么这么选。这个表能保留知识。
  WHEN: 每当做出重要技术选择就更新。
  EXAMPLE:
    | Use JSON for storage | Simple, human-readable, built-in Python support |
    | argparse with subcommands | Clean CLI: python todo.py add "task" |
-->
<!-- 已做出的决策与理由 -->
| Decision | Rationale |
|----------|-----------|
|          |           |

## Issues Encountered（遇到的问题）
<!--
  WHAT: 你遇到的阻塞/问题，以及如何解决。
  WHY: 类似 task_plan.md 的错误表，但更偏向“问题层面”（不只是代码报错）。
  WHEN: 遇到阻塞或意外挑战时记录。
  EXAMPLE:
    | Empty file causes JSONDecodeError | Added explicit empty file check before json.load() |
-->
<!-- 问题与解决方式 -->
| Issue | Resolution |
|-------|------------|
|       |            |

## Resources（资源）
<!--
  WHAT: 你发现的有用链接、文件路径、API 参考等。
  WHY: 方便后续快速回看，不要把重要链接丢在上下文里。
  WHEN: 发现有用资源时就添加。
  EXAMPLE:
    - Python argparse docs: https://docs.python.org/3/library/argparse.html
    - Project structure: src/main.py, src/utils.py
-->
<!-- URL、文件路径、API 参考 -->
-

## Visual/Browser Findings（视觉/浏览器发现）
<!--
  WHAT: 你从图片、PDF 或浏览器结果里学到的信息。
  WHY: 关键——视觉/多模态内容不会稳定留在上下文中，必须转成文本。
  WHEN: 看完图片或浏览器结果后立刻写，不要等！
  EXAMPLE:
    - Screenshot shows login form has email and password fields
    - Browser shows API returns JSON with "status" and "data" keys
-->
<!-- 关键：每做完 2 次 view/browser 操作就更新 -->
<!-- 多模态内容必须立刻转成文本 -->
-

---
<!--
  REMINDER: 2-动作规则
  每做完 2 次 view/browser/search 操作后，你必须更新这个文件。
  这能防止上下文重置时丢失视觉信息。
-->
*每做完 2 次 view/browser/search 操作后更新本文件*
*避免视觉信息丢失*

