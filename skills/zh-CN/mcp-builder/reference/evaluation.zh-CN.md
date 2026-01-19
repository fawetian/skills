# MCP Server 评估（Evaluation）指南


## 概览

本文档说明如何为 MCP server 创建全面的评估（evaluation）。评估用于测试：LLM 是否能只依赖你提供的工具，在“真实且复杂”的问题上完成检索、推理与验证。

---

## 快速参考

### 评估要求
- 产出 10 个“人类可读”的问题
- 问题必须：**只读（READ-ONLY）**、**相互独立（INDEPENDENT）**、**非破坏（NON-DESTRUCTIVE）**
- 每个问题都应需要多次工具调用（可能是几十次）
- 答案必须是单一、可验证的值
- 答案必须 **稳定（STABLE）**（不会随时间变化）

### 输出格式
```xml
<evaluation>
   <qa_pair>
      <question>Your question here</question>
      <answer>Single verifiable answer</answer>
   </qa_pair>
</evaluation>
```

---

## 评估的目的

衡量 MCP server 质量的关键，不是“实现了多少工具/端点”，而是这些工具的实现（输入/输出 schema、描述、功能边界、错误信息）能否让一个**没有任何额外上下文**、并且**只能访问 MCP server** 的 LLM，回答真实且困难的问题。

---

## 问题（Question）设计准则

### 核心硬性要求

1. **必须相互独立**
   - 任何一个问题不依赖另一个问题的答案
   - 不应假设之前为了某题做过写入操作

2. **只允许非破坏 + 幂等（NON-DESTRUCTIVE + IDEMPOTENT）工具使用**
   - 不应要求通过修改状态来得到答案

3. **必须真实、清晰、简洁、且足够复杂**
   - 应迫使另一个 LLM 使用多个（可能几十个）工具调用/步骤才能解出

### 深度与难度

4. **要求深度探索（deep exploration）**
   - 设计多跳问题（multi-hop）：需要多个子问题与连续工具调用
   - 后续步骤应利用前一步找到的信息

5. **可能需要大量分页**
   - 可能需要翻多页结果
   - 可能需要查询较旧的数据（例如 1-2 年前）来找到“冷门但稳定”的信息
   - 目标是“难”，而不是“靠碰运气”

6. **要求深入理解，而非表层检索**
   - 可以把复杂观点设计成 True/False（但必须可举证）
   - 可以用多选题（A/B/C/D），迫使模型验证多个假设

7. **不能靠直接关键词命中就秒解**
   - 不要在题干里直接给出目标内容中的关键字
   - 用同义词、相关概念、改写方式
   - 要求多次搜索、对多条结果做对比、抽取上下文并推导答案

### Tool 压测目标

8. **应压测工具的返回值与 schema**
   - 有些工具可能返回很大的 JSON 或列表，容易淹没上下文
   - 问题应覆盖多种数据模态：
     - ID 与名称
     - 时间戳与日期时间（年/月/日/秒）
     - 文件 ID/文件名/扩展名/mimetype
     - URL、GID 等
   - 检验工具是否能返回足够有用的数据形态

9. **多数问题应贴近真实人类用例**
   - 即“人类在 LLM 辅助下会真正想完成的信息检索任务”

10. **允许（甚至鼓励）每题需要几十次工具调用**
   - 挑战上下文受限的 LLM
   - 也会反过来推动工具更懂得“少返回、可分页、可过滤”

11. **可包含一定歧义**
   - 让 LLM 需要做工具选择与路径决策
   - 允许模型可能误判
   - 但即便存在歧义，依然必须保证有唯一、可验证的正确答案

### 稳定性

12. **答案必须不会随时间变化**
   - 不要问依赖“当前状态”的问题，例如：
     - 某帖子当前 reaction 数
     - 某线程当前回复数
     - 某频道当前成员数

13. **不要让 server 的局限限制你出题**
   - 可以出非常难、非常复杂的问题
   - 其中一些可能因为工具不足而无法解出——这本身就是评估结果
   - 问题也可以要求特定输出格式（datetime vs epoch、JSON vs Markdown）

---

## 答案（Answer）准则

### 可验证性

1. **必须可用“字符串直接比对”验证**
   - 若答案格式可能有多种写法，请在题目里明确格式要求
   - 示例：“Use YYYY/MM/DD.”、“Respond True or False.”、“Answer A, B, C, or D and nothing else.”
   - 答案应是单一可验证值，例如：
     - 用户概念：user id / username / display name / first name / last name / email / phone
     - 频道概念：channel id / channel name / channel topic
     - 消息概念：message id / message string / timestamp / month / day / year
     - URL、标题、数值、布尔、文件名、扩展名、单选题选项等

2. **尽量偏好人类可读答案**
   - 例如姓名、日期时间、文件名、短字符串、URL、true/false、A/B/C/D
   - 相比不透明 ID（ID 也可用，但不应占多数）

3. **必须稳定且无歧义**
   - 基于“已完成/已结束/不会变”的事实（closed concepts）
   - 必要时限定固定时间窗，避免非平稳答案
   - 题干要足够具体，避免未来新增内容导致歧义

4. **不要让答案成为复杂结构**
   - 不要是列表/复杂对象/长自然语言
   - 除非该结构能被严格、稳定地以字符串比对验证（并且可现实复现）

---

## 评估创建流程

### 步骤 1：查阅目标 API 文档

阅读目标服务的 API 文档以理解：
- 可用端点与功能
- 若存在歧义，补充 web 信息
- 尽可能并行（多子任务）
- 确保每个子智能体只读“文件系统中的文档”或“网页文档”

### 步骤 2：检查 MCP 工具列表（不调用工具）

列出 MCP server 提供的工具：
- 直接检查 server 的工具列表
- 理解输入/输出 schema、docstring/description
- 此阶段不要调用工具

### 步骤 3：建立理解（多轮迭代）

重复步骤 1/2，直到你有足够理解：
- 迭代多次
- 思考你想出的任务类型
- 细化对工具边界的理解
- **任何时候都不要阅读 MCP server 的实现代码**
- 依靠直觉与理解去设计“真实且非常具有挑战”的任务

### 步骤 4：只读探索内容（开始调用工具）

在理解 API 与工具后，开始用工具做只读探索：
- 只使用 READ-ONLY、NON-DESTRUCTIVE 操作
- 目标：找出用于出题的具体对象（用户/频道/消息/项目/任务等）
- 不要调用会修改状态的工具
- 不阅读 server 实现代码
- 用多子智能体并行做独立探索
- 每个子智能体只做 READ-ONLY、NON-DESTRUCTIVE、IDEMPOTENT 操作
- 小心：某些工具可能返回大量数据导致上下文爆掉
- 用**小步、增量、目标明确**的探索调用
- 所有探索调用都用 `limit`（建议 <10）
- 使用分页

### 步骤 5：生成 10 个任务问题

根据探索到的内容，创建 10 个可读问题：
- 另一个 LLM 应可用 MCP 工具解出
- 遵守所有问题/答案准则

---

## 输出格式

每个 QA 对包含 question 与 answer。输出为 XML：

```xml
<evaluation>
   <qa_pair>
      <question>Find the project created in Q2 2024 with the highest number of completed tasks. What is the project name?</question>
      <answer>Website Redesign</answer>
   </qa_pair>
   <qa_pair>
      <question>Search for issues labeled as "bug" that were closed in March 2024. Which user closed the most issues? Provide their username.</question>
      <answer>sarah_dev</answer>
   </qa_pair>
   <qa_pair>
      <question>Look for pull requests that modified files in the /api directory and were merged between January 1 and January 31, 2024. How many different contributors worked on these PRs?</question>
      <answer>7</answer>
   </qa_pair>
   <qa_pair>
      <question>Find the repository with the most stars that was created before 2023. What is the repository name?</question>
      <answer>data-pipeline</answer>
   </qa_pair>
</evaluation>
```

---

## 示例

### 好问题（Good Questions）

**示例 1：多跳深度探索（GitHub MCP）**
```xml
<qa_pair>
   <question>Find the repository that was archived in Q3 2023 and had previously been the most forked project in the organization. What was the primary programming language used in that repository?</question>
   <answer>Python</answer>
</qa_pair>
```

好在：
- 需要多次搜索才能定位归档仓库
- 需要比较“归档前 fork 数最多”的仓库
- 需要查仓库详情获得语言
- 答案简单可验证
- 基于历史数据，稳定不变

**示例 2：不靠关键词命中、需要理解上下文（项目管理 MCP）**
```xml
<qa_pair>
   <question>Locate the initiative focused on improving customer onboarding that was completed in late 2023. The project lead created a retrospective document after completion. What was the lead's role title at that time?</question>
   <answer>Product Manager</answer>
</qa_pair>
```

好在：
- 不直接给出项目名（用描述代替）
- 需要在特定时间范围内找已完成项目
- 需要识别负责人及其角色
- 需要从复盘文档里抽取上下文

**示例 3：复杂聚合（Issue Tracker MCP）**
```xml
<qa_pair>
   <question>Among all bugs reported in January 2024 that were marked as critical priority, which assignee resolved the highest percentage of their assigned bugs within 48 hours? Provide the assignee's username.</question>
   <answer>alex_eng</answer>
</qa_pair>
```

好在：
- 需要按日期/优先级/状态过滤
- 需要按 assignee 分组并计算比例
- 需要处理时间戳（48 小时窗口）
- 会压测分页

**示例 4：跨数据类型综合（CRM MCP）**
```xml
<qa_pair>
   <question>Find the account that upgraded from the Starter to Enterprise plan in Q4 2023 and had the highest annual contract value. What industry does this account operate in?</question>
   <answer>Healthcare</answer>
</qa_pair>
```

好在：
- 需要理解订阅档位变更
- 需要定位特定时间范围内的升级事件
- 需要比较合同金额并再取行业字段

### 坏问题（Poor Questions）

**示例 1：答案会变**
```xml
<qa_pair>
   <question>How many open issues are currently assigned to the engineering team?</question>
   <answer>47</answer>
</qa_pair>
```

坏在：依赖“当前状态”，issue 会变化。

**示例 2：关键词秒解**
```xml
<qa_pair>
   <question>Find the pull request with title "Add authentication feature" and tell me who created it.</question>
   <answer>developer123</answer>
</qa_pair>
```

坏在：可用标题关键词直接搜到，不需要探索与推理。

**示例 3：答案格式不可稳定比对（列表）**
```xml
<qa_pair>
   <question>List all the repositories that have Python as their primary language.</question>
   <answer>repo1, repo2, repo3, data-pipeline, ml-tools</answer>
</qa_pair>
```

坏在：列表顺序与格式不稳定，难以做字符串比对。更好的问法是“数量”或“最高/最早/最大”等单值。

---

## 验证流程

生成评估后：

1. **检查 XML**，确认 schema 正确
2. **并行解题**：对每个问题，用 MCP 工具自己解一遍以得到正确答案
3. **标记任何写入/破坏性操作**（若题目需要写入则不合格）
4. **把所有正确答案填回 XML**，替换错误答案
5. **删除任何需要 WRITE/DESTRUCTIVE 的 `<qa_pair>`**

建议并行解题避免上下文耗尽，最后统一汇总写回文件。

---

## 创建高质量评估的技巧

1. 先认真思考并规划再出题
2. 有机会就并行，既加速也更利于上下文管理
3. 聚焦真实人类用例
4. 故意出“很难”的题，压测 server 极限
5. 用历史数据与闭环概念保证稳定性
6. 通过自己解题验证答案
7. 迭代打磨题目与工具设计

---

# 运行评估（Running Evaluations）

创建评估 XML 后，可用仓库自带的 evaluation harness 测试 MCP server。

## 安装

1. **安装依赖**

   ```bash
   pip install -r scripts/requirements.txt
   ```

   或手动安装：
   ```bash
   pip install anthropic mcp
   ```

2. **设置 API Key**

   ```bash
   export ANTHROPIC_API_KEY=your_api_key_here
   ```

## 评估文件格式

评估文件使用 XML，包含多个 `<qa_pair>`：

```xml
<evaluation>
   <qa_pair>
      <question>Find the project created in Q2 2024 with the highest number of completed tasks. What is the project name?</question>
      <answer>Website Redesign</answer>
   </qa_pair>
   <qa_pair>
      <question>Search for issues labeled as "bug" that were closed in March 2024. Which user closed the most issues? Provide their username.</question>
      <answer>sarah_dev</answer>
   </qa_pair>
</evaluation>
```

## 运行方式

评估脚本 `scripts/evaluation.py` 支持 3 种 transport：

**重要：**
- **stdio**：脚本会自动启动并管理 MCP server 进程；不要手动启动 server。
- **sse/http**：你需要先启动 MCP server；脚本会连接到指定 URL。

### 1）本地 STDIO Server

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_mcp_server.py \
  evaluation.xml
```

带环境变量：
```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_mcp_server.py \
  -e API_KEY=abc123 \
  -e DEBUG=true \
  evaluation.xml
```

### 2）SSE（Server-Sent Events）

（需要你先启动 server）

```bash
python scripts/evaluation.py \
  -t sse \
  -u https://example.com/mcp \
  -H "Authorization: Bearer token123" \
  -H "X-Custom-Header: value" \
  evaluation.xml
```

### 3）HTTP（Streamable HTTP）

（需要你先启动 server）

```bash
python scripts/evaluation.py \
  -t http \
  -u https://example.com/mcp \
  -H "Authorization: Bearer token123" \
  evaluation.xml
```

## 命令行参数

```
usage: evaluation.py [-h] [-t {stdio,sse,http}] [-m MODEL] [-c COMMAND]
                     [-a ARGS [ARGS ...]] [-e ENV [ENV ...]] [-u URL]
                     [-H HEADERS [HEADERS ...]] [-o OUTPUT]
                     eval_file

positional arguments:
  eval_file             Path to evaluation XML file

optional arguments:
  -h, --help            Show help message
  -t, --transport       Transport type: stdio, sse, or http (default: stdio)
  -m, --model           Claude model to use (default: claude-3-7-sonnet-20250219)
  -o, --output          Output file for report (default: print to stdout)

stdio options:
  -c, --command         Command to run MCP server (e.g., python, node)
  -a, --args            Arguments for the command (e.g., server.py)
  -e, --env             Environment variables in KEY=VALUE format

sse/http options:
  -u, --url             MCP server URL
  -H, --header          HTTP headers in 'Key: Value' format
```

## 输出报告内容

评估脚本会生成详细报告，包括：

- **汇总统计**：
  - Accuracy（正确/总数）
  - 平均任务耗时
  - 平均每题工具调用数
  - 总工具调用数

- **逐题结果**：
  - 题目与期望答案
  - 智能体实际答案
  - 是否正确（✅/❌）
  - 耗时与工具调用详情
  - 智能体的解题思路摘要
  - 对工具的反馈

### 保存报告到文件

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_server.py \
  -o evaluation_report.md \
  evaluation.xml
```

## 完整示例流程

1. **创建评估文件**（`my_evaluation.xml`）：

```xml
<evaluation>
   <qa_pair>
      <question>Find the user who created the most issues in January 2024. What is their username?</question>
      <answer>alice_developer</answer>
   </qa_pair>
   <qa_pair>
      <question>Among all pull requests merged in Q1 2024, which repository had the highest number? Provide the repository name.</question>
      <answer>backend-api</answer>
   </qa_pair>
   <qa_pair>
      <question>Find the project that was completed in December 2023 and had the longest duration from start to finish. How many days did it take?</question>
      <answer>127</answer>
   </qa_pair>
</evaluation>
```

2. **安装依赖**：

```bash
pip install -r scripts/requirements.txt
export ANTHROPIC_API_KEY=your_api_key
```

3. **运行评估**：

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a github_mcp_server.py \
  -e GITHUB_TOKEN=ghp_xxx \
  -o github_eval_report.md \
  my_evaluation.xml
```

4. **在 `github_eval_report.md` 中查看报告**：
   - 哪些题通过/失败
   - 智能体对工具的反馈
   - 需要改进的点
   - 迭代 MCP server 设计

## 排障（Troubleshooting）

### 连接错误

出现连接错误时：
- **STDIO**：检查 command 与 args 是否正确
- **SSE/HTTP**：检查 URL 是否可访问、headers 是否正确
- 确保所需 API key 已在环境变量或 headers 中设置

### 准确率低

如果很多题失败：
- 阅读逐题反馈
- 检查工具描述是否清晰且覆盖全面
- 确认输入参数文档完整
- 检查工具是否返回过多/过少数据
- 确认分页正确
- 优化错误信息的可执行性

### 超时

如果频繁超时：
- 使用更强模型（例如 `claude-3-7-sonnet-20250219`）
- 检查是否返回太多数据
- 校验分页是否生效
- 适当简化过于复杂的问题

