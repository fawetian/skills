# 参考：Manus 上下文工程原则


本技能基于 Manus 的上下文工程原则。Manus 是一家 AI 智能体公司，2025 年 12 月以 20 亿美元被 Meta 收购。

## Manus 的 6 条原则

### 原则 1：围绕 KV-Cache 设计

> “KV-cache 命中率是生产级 AI 智能体最重要的单一指标。”

**统计：**
- ~100:1 的输入/输出 token 比
- 缓存 token：$0.30/MTok vs 非缓存：$3/MTok
- 成本相差 10 倍！

**落地做法：**
- 保持提示词前缀稳定（只改一个 token 都会让缓存失效）
- 系统提示词里不要放时间戳
- 让上下文保持“只追加（append-only）”，并采用确定性的序列化方式

### 原则 2：遮蔽（Mask），不要移除（Remove）

不要动态移除工具（会破坏 KV-cache）。改用 logit masking。

**最佳实践：** 使用一致的动作前缀（例如 `browser_`、`shell_`、`file_`），更方便做 masking。

### 原则 3：文件系统作为外部记忆

> “Markdown 是我在磁盘上的‘工作记忆’。”

**公式：**
```
Context Window = RAM (volatile, limited)
Filesystem = Disk (persistent, unlimited)
```

**压缩必须可还原：**
- 即便丢弃网页内容，也要保留 URL
- 丢弃文档内容时也要保留文件路径
- 不要丢掉指向完整数据的“指针”

### 原则 4：通过“复述”操控注意力

> “在任务过程中持续创建/更新 todo.md，把全局计划推入模型最近的注意力跨度。”

**问题：** 大约 50 次工具调用之后，模型会忘记最初目标（“lost in the middle”）。

**解决：** 每次关键决策前重读 `task_plan.md`，让目标回到注意力窗口。

```
上下文开头：[最初目标 - 很远，容易被忘]
...很多次工具调用...
上下文末尾：[刚读过 task_plan.md - 获得注意力！]
```

### 原则 5：把“错误的东西”也留在上下文里

> “把走过的弯路留在上下文里。”

**原因：**
- 失败动作与堆栈信息能让模型隐式更新信念
- 降低重复犯错
- 错误恢复是“真正智能体行为”最清晰的信号之一

### 原则 6：不要被 Few-shot 套牢

> “统一性会滋生脆弱性。”

**问题：** 重复的 action-observation 对会导致漂移与幻觉。

**解决：** 引入可控的变化：
- 轻微改变措辞
- 不要盲目复制粘贴模式
- 在重复任务上做校准

---

## 3 种上下文工程策略

基于 Lance Martin 对 Manus 架构的分析。

### 策略 1：上下文缩减（Context Reduction）

**压缩（Compaction）：**
```
工具结果有两种表示：
├── FULL: 原始完整内容（存到文件系统）
└── COMPACT: 只保留引用/文件路径

规则：
- 对“旧（stale）”的工具结果进行 compaction
- 对“最近（recent）”的结果保持 FULL（用于指导下一步决策）
```

**摘要（Summarization）：**
- 当 compaction 的收益开始递减时使用
- 使用完整工具结果生成摘要
- 产出标准化的摘要对象

### 策略 2：上下文隔离（多智能体）

**架构：**
```
┌─────────────────────────────────┐
│         PLANNER AGENT           │
│  └─ Assigns tasks to sub-agents │
├─────────────────────────────────┤
│       KNOWLEDGE MANAGER         │
│  └─ Reviews conversations       │
│  └─ Determines filesystem store │
├─────────────────────────────────┤
│      EXECUTOR SUB-AGENTS        │
│  └─ Perform assigned tasks      │
│  └─ Have own context windows    │
└─────────────────────────────────┘
```

**关键洞察：** Manus 最初用 `todo.md` 做任务规划，但发现约 33% 的动作都消耗在更新它上。后来改为专门的 planner agent 去调度 executor 子智能体。

### 策略 3：上下文卸载（Context Offloading）

**工具设计：**
- 全部工具函数 <20 个，保持原子性
- 完整结果存到文件系统，而不是塞进上下文
- 用 `glob` 和 `grep` 做搜索
- 渐进式披露：只在需要时加载信息

---

## 智能体循环（Agent Loop）

Manus 以一个持续的 7 步循环运行：

```
┌─────────────────────────────────────────┐
│  1. ANALYZE CONTEXT                      │
│     - Understand user intent             │
│     - Assess current state               │
│     - Review recent observations         │
├─────────────────────────────────────────┤
│  2. THINK                                │
│     - Should I update the plan?          │
│     - What's the next logical action?    │
│     - Are there blockers?                │
├─────────────────────────────────────────┤
│  3. SELECT TOOL                          │
│     - Choose ONE tool                    │
│     - Ensure parameters available        │
├─────────────────────────────────────────┤
│  4. EXECUTE ACTION                       │
│     - Tool runs in sandbox               │
├─────────────────────────────────────────┤
│  5. RECEIVE OBSERVATION                  │
│     - Result appended to context         │
├─────────────────────────────────────────┤
│  6. ITERATE                              │
│     - Return to step 1                   │
│     - Continue until complete            │
├─────────────────────────────────────────┤
│  7. DELIVER OUTCOME                      │
│     - Send results to user               │
│     - Attach all relevant files          │
└─────────────────────────────────────────┘
```

---

## Manus 会创建的文件类型

| 文件 | 用途 | 何时创建 | 何时更新 |
|------|---------|--------------|--------------|
| `task_plan.md` | 阶段跟踪、进度 | 任务开始 | 完成阶段后 |
| `findings.md` | 发现与决策 | 任何发现后 | 查看图片/PDF 后 |
| `progress.md` | 会话日志、完成情况 | 断点处 | 会话过程中 |
| 代码文件 | 实现 | 执行前写入 | 出错后修正 |

---

## 关键约束

- **单动作执行：** 每回合只做 1 次工具调用，不并行。
- **计划必需：** 智能体必须始终知道：目标、当前阶段、剩余阶段。
- **文件即记忆：** 上下文易失；文件系统持久。
- **永不重复失败：** 如果动作失败，下一步必须不同。
- **沟通也是工具：** 消息类型可用 `info`（进度）、`ask`（阻塞）、`result`（最终结果）。

---

## Manus 统计

| 指标 | 数值 |
|--------|-------|
| 单任务平均工具调用数 | ~50 |
| 输入/输出 token 比 | 100:1 |
| 收购价格 | $2 billion |
| 达到 $100M 年收入时间 | 8 months |
| 上线以来框架重构次数 | 5 times |

---

## 关键引述

> "Context window = RAM (volatile, limited). Filesystem = Disk (persistent, unlimited). Anything important gets written to disk."

> "if action_failed: next_action != same_action. Track what you tried. Mutate the approach."

> "Error recovery is one of the clearest signals of TRUE agentic behavior."

> "KV-cache hit rate is the single most important metric for a production-stage AI agent."

> "Leave the wrong turns in the context."

---

## 来源

基于 Manus 的官方上下文工程文档：
https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus

