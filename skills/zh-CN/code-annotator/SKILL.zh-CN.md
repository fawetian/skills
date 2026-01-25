---
name: code-annotator
description: 自动为项目代码添加中文注释，帮助学习和理解代码。当用户提供项目目录并要求注释代码、分析项目架构、或生成学习教程时使用此 skill。
source: self
---


# Code Annotator

为项目代码添加中文注释，生成项目分析文档和学习教程。

## 触发条件

当用户请求以下任务时激活此 skill：
- 为项目/代码添加注释
- 分析项目架构并生成文档
- 生成代码学习教程
- 帮助理解某个开源项目

## 执行流程

### Phase 1: 项目分析

1. 使用 Explore agent 分析项目的整体架构
2. 识别主要模块、入口文件、核心组件
3. 在项目根目录创建 `docs/` 文件夹
4. 生成 `docs/PROJECT_OVERVIEW.md`：
   - 项目简介
   - 技术栈
   - 目录结构说明
   - 核心模块介绍
   - 数据流/架构图（如适用）
5. 生成 `docs/LEARNING_GUIDE.md`：
   - 推荐的学习顺序
   - 关键概念解释
   - 从哪个文件开始阅读
   - 学习路径建议

### Phase 2: 文件扫描

扫描项目中的所有源代码文件，**排除以下内容**：

```
# 测试文件
*_test.*, *_spec.*, test_*.*, *Test.*, *Spec.*
__tests__/, tests/, test/, spec/

# 依赖和构建目录
node_modules/, vendor/, dist/, build/, out/
.next/, .nuxt/, .output/, __pycache__/, .cache/
target/, bin/, obj/, packages/

# 配置文件
*.json, *.yaml, *.yml, *.toml, *.ini, *.env*
*.config.js, *.config.ts, *.rc, *.lock

# 文档和资源
*.md, *.mdx, *.txt, *.rst, *.html
assets/, images/, public/, static/, fonts/
*.png, *.jpg, *.jpeg, *.gif, *.svg, *.ico
*.css, *.scss, *.less (除非是核心样式逻辑)

# 其他
.git/, .idea/, .vscode/, *.log, *.map
```

生成 `docs/FILES.md`：列出所有待注释的源代码文件路径。

### Phase 3: 注释规划

基于 FILES.md 创建 `docs/ANNOTATION_PLAN.md`：

```markdown
# 注释进度

## 统计
- 总文件数: X
- 已完成: 0
- 进行中: 0
- 待处理: X

## 文件列表

| 状态 | 文件路径 | 备注 |
|------|----------|------|
| ⏳ | src/index.ts | |
| ⏳ | src/utils/helper.ts | |
...
```

状态标记：
- ⏳ 待处理
- 🔄 进行中
- ✅ 已完成
- ❌ 失败（附原因）

### Phase 4: 并发注释

**CRITICAL: 自动执行策略**

```
执行注释任务时必须持续运行直到完成：
- 不要在每个文件后询问用户是否继续
- 不要在批次之间暂停等待确认
- 只有在遇到无法恢复的错误时才停止
- 通过更新 ANNOTATION_PLAN.md 来报告进度
```

执行步骤：

1. 使用 TodoWrite 创建注释任务列表
2. 使用 Task 工具并发启动多个注释 agent（每批 3-5 个文件）
3. 每个 agent 负责注释一个文件
4. 每完成一个文件，立即更新 ANNOTATION_PLAN.md 中的状态
5. 自动继续下一批，直到所有文件完成

### Phase 5: 完成

1. 更新 ANNOTATION_PLAN.md，标记所有任务完成
2. 输出完成摘要：
   - 总文件数
   - 成功注释数
   - 失败数（如有）
   - 耗时统计

## 注释规范

### 注释粒度（三层结构）

**第一层：文件头注释**

在文件开头添加，说明文件整体用途：

```python
"""
@file 文件名
@description 文件用途的简要说明
@module 所属模块（如适用）

主要功能：
- 功能点1
- 功能点2

依赖关系：
- 依赖的模块或文件
"""
```

**第二层：类/函数注释**

每个类和函数都需要添加文档字符串：

```python
def function_name(param1: str, param2: int) -> dict:
    """
    函数的简要说明（一句话概括作用）

    详细说明（如果需要，解释函数的工作原理、使用场景等）

    Args:
        param1: 参数1的说明
        param2: 参数2的说明

    Returns:
        返回值的说明，包括数据结构

    Raises:
        可能抛出的异常（如适用）

    Example:
        >>> function_name("test", 123)
        {"result": "success"}
    """
```

**第三层：函数内部逻辑注释**

对于复杂的业务逻辑、算法、或不易理解的代码段：

```python
def complex_function():
    # ========== 第一步：数据预处理 ==========
    # 从配置中获取参数，如果未设置则使用默认值
    config = get_config()

    # 验证输入数据的有效性
    # 这里需要检查 X 和 Y，因为后续计算依赖这两个值
    if not validate(data):
        return None

    # ========== 第二步：核心计算 ==========
    # 使用动态规划算法计算最优路径
    # 时间复杂度 O(n^2)，空间复杂度 O(n)
    for i in range(n):
        # 状态转移：dp[i] = max(dp[i-1], dp[i-2] + value[i])
        dp[i] = max(dp[i-1], dp[i-2] + values[i])

    # ========== 第三步：结果处理 ==========
    # 将计算结果格式化为 API 响应格式
    return format_response(result)
```

### 内部逻辑注释的重点

1. **分段标记** - 用 `# ========== 段落名 ==========` 分隔主要逻辑块
2. **解释 Why** - 说明为什么这样做，而不仅仅是做什么
3. **标注复杂度** - 对于算法，标注时间/空间复杂度
4. **条件分支** - 解释每个 if/else 分支的业务含义
5. **循环逻辑** - 说明循环的目的和终止条件
6. **异常处理** - 解释为什么捕获特定异常
7. **魔法数字** - 解释硬编码的数值含义
8. **边界条件** - 标注特殊情况的处理

### 注释密度指南

| 代码类型 | 注释密度 |
|----------|----------|
| 简单的 getter/setter | 仅函数文档字符串 |
| 普通业务逻辑 | 每个主要步骤一条注释 |
| 复杂算法 | 每 3-5 行一条注释 |
| 关键业务流程 | 详细的分段注释 |

### 注释语言

所有注释使用**中文**编写。

### 英文注释处理

**在添加注释的同时，检测并转换现有的英文注释为中文：**

1. **识别英文注释** - 扫描文件中所有现有注释（单行注释、多行注释、文档字符串）
2. **翻译规则**：
   - 保持注释的原始位置和格式
   - 翻译内容要准确传达原意，符合中文表达习惯
   - 技术术语可保留英文，如 `API`、`HTTP`、`JSON` 等
   - 代码示例中的变量名、函数名保持不变
3. **特殊处理**：
   - `TODO`、`FIXME`、`NOTE`、`HACK`、`XXX` 等标记保留英文，后面的说明翻译为中文
   - 版权声明（Copyright）保持原样不翻译
   - 许可证信息（License）保持原样不翻译
   - `@param`、`@return`、`@throws` 等文档标签保留，描述部分翻译为中文

**示例转换：**

```python
# Before
# This function calculates the total price including tax
def calculate_total(price, tax_rate):
    """
    Calculate the total price with tax.

    Args:
        price: The base price of the item
        tax_rate: The tax rate as a decimal (e.g., 0.1 for 10%)

    Returns:
        The total price including tax
    """
    # TODO: Add support for multiple tax rates
    return price * (1 + tax_rate)

# After
# 计算包含税费的总价
def calculate_total(price, tax_rate):
    """
    计算含税总价

    Args:
        price: 商品的基础价格
        tax_rate: 税率，以小数表示（例如 0.1 表示 10%）

    Returns:
        包含税费的总价
    """
    # TODO: 添加对多种税率的支持
    return price * (1 + tax_rate)
```

### 注释原则

1. **解释 Why，而非 What** - 代码本身说明做什么，注释解释为什么
2. **保持简洁** - 避免冗长的注释，但不要省略关键信息
3. **与代码同步** - 注释要准确反映代码行为
4. **标注重要信息** - 边界条件、特殊处理、已知问题
5. **帮助初学者** - 假设读者不熟悉这个项目，注释要能帮助他们理解

## 示例

### 输入

```
请为 /path/to/my-project 添加注释
```

### 输出结构

```
my-project/
├── docs/
│   ├── PROJECT_OVERVIEW.md    # 项目架构介绍
│   ├── LEARNING_GUIDE.md      # 初学者学习教程
│   ├── FILES.md               # 源代码文件清单
│   └── ANNOTATION_PLAN.md     # 注释进度追踪
├── src/
│   ├── index.ts               # (已添加注释)
│   └── ...
└── ...
```

## 错误处理

- 单个文件注释失败时，记录错误原因并继续处理其他文件
- 在 ANNOTATION_PLAN.md 中标记失败的文件及原因
- 最终报告中汇总所有错误
