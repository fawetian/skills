---
name: skill-creator
description: 用于创建高质量技能（Skill）的指南。当用户想要创建新技能（或更新现有技能），以通过专门知识、工作流或工具集成来扩展 Claude 能力时使用。
license: Complete terms in LICENSE.txt
---


# Skill Creator

本技能提供创建高质量技能的指导。

## 关于技能（Skills）

技能是模块化、可自包含的“能力包”，通过提供专门知识、工作流与工具来扩展 Claude 的能力。你可以把它们理解为某个领域/任务的“上手指南”：它们将 Claude 从通用智能体变成具备流程化知识的专精智能体，而这些程序性知识不可能由任何单个模型在权重里完整记住。

### 技能能提供什么

1. 专门工作流：针对特定领域的多步流程
2. 工具集成：如何处理特定文件格式或 API 的指令
3. 领域知识：公司特定知识、schema、业务逻辑
4. 资源打包：脚本、参考文档与资产文件，用于复杂且重复的任务

## 核心原则

### 简洁最重要

上下文窗口是公共资源。技能要与 Claude 还需要的其他内容共享上下文：系统提示词、对话历史、其他技能的元数据，以及用户的真实请求。

**默认假设：Claude 已经很聪明。** 只添加 Claude 本就不知道的上下文。对每段信息都进行质疑：“Claude 真的需要这段解释吗？”、“这段文字的价值是否值得它占用的 token 成本？”

能用简短示例说明的，就不要用冗长解释。

### 设定合适的自由度（Degrees of Freedom）

根据任务的脆弱性与可变性，选择合适的具体程度：

**高自由度（文本指令）**：当存在多种有效路径、决策依赖上下文、或更适合用经验法则指导时使用。

**中等自由度（伪代码或带参数脚本）**：当存在偏好的实现模式、允许一定变体、或配置会影响行为时使用。

**低自由度（具体脚本、参数很少）**：当操作脆弱且容易出错、必须高度一致、或必须遵循固定顺序时使用。

可以把 Claude 想象成在探索一条路径：两侧悬崖的窄桥需要明确护栏（低自由度）；开阔的草地允许多条路线（高自由度）。

### 技能的构成（Anatomy of a Skill）

每个技能都包含一个必需的 `SKILL.md` 文件，以及可选的资源文件：

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter metadata (required)
│   │   ├── name: (required)
│   │   └── description: (required)
│   └── Markdown instructions (required)
└── Bundled Resources (optional)
    ├── scripts/          - Executable code (Python/Bash/etc.)
    ├── references/       - Documentation intended to be loaded into context as needed
    └── assets/           - Files used in output (templates, icons, fonts, etc.)
```

#### SKILL.md（必需）

每个 `SKILL.md` 由两部分组成：

- **Frontmatter**（YAML）：包含 `name` 与 `description` 字段。Claude 只会读取这些字段来判断何时触发技能，因此必须把“技能做什么、何时使用”写得清晰且覆盖全面。
- **正文**（Markdown）：技能的使用说明与指导。只有在技能触发之后才会加载（也可能不加载）。

#### 打包资源（可选）

##### 脚本（`scripts/`）

用于需要确定性可靠性、或会反复重写的任务的可执行代码（Python/Bash 等）。

- **何时加入**：同一段代码反复出现、或需要确定性可靠性时
- **示例**：用于 PDF 旋转任务的 `scripts/rotate_pdf.py`
- **收益**：token 更省、结果确定、可在不加载到上下文的情况下执行
- **注意**：脚本仍可能需要被 Claude 读取以便打补丁或做环境相关调整

##### 参考资料（`references/`）

用于按需加载到上下文里，帮助 Claude 理解与决策的文档/资料。

- **何时加入**：当 Claude 在工作时应参考某些文档
- **示例**：`references/finance.md`（财务 schema）、`references/mnda.md`（公司 NDA 模板）、`references/policies.md`（公司政策）、`references/api_docs.md`（API 规范）
- **适用场景**：数据库 schema、API 文档、领域知识、公司政策、详细工作流指南
- **收益**：让 `SKILL.md` 保持精简，仅在需要时才加载
- **最佳实践**：文件很大（>10k 字）时，在 `SKILL.md` 中提供 grep/搜索模式，便于定位
- **避免重复**：信息应在 `SKILL.md` 与 reference 文件二选一；详细信息优先放到 reference，让 `SKILL.md` 更轻量

##### 资产（`assets/`）

用于输出的文件（模板、图标、字体等）。

- **示例**：PPT/报告模板、品牌素材、脚手架项目、默认配置等

## 上下文加载规则（很重要）

技能内容会按不同阶段被加载到上下文中：

1. **Frontmatter** - 始终在上下文中（~100 词）
2. **SKILL.md 正文** - 技能触发时加载（建议 <5k 词）
3. **打包资源** - Claude 认为需要时才加载（理论不限；脚本也可直接执行而无需读入上下文）

## 渐进式披露（Progressive Disclosure）模式

尽量让 `SKILL.md` 正文只包含必要内容，并保持在 500 行以内，避免上下文膨胀。接近该限制时就拆分到独立文件。拆分后，务必在 `SKILL.md` 中明确引用并说明何时需要阅读这些文件，避免“文件存在但不知道要用”的情况。

**关键原则：** 当一个技能支持多种变体、框架或选项时，把核心工作流与选择指导留在 `SKILL.md`；把变体细节（模式、示例、配置）移到独立 reference 文件。

**模式 1：高层指南 + 引用**

```markdown
# PDF Processing

## Quick start

Extract text with pdfplumber:
[code example]

## Advanced features

- **Form filling**: See [FORMS.md](FORMS.md) for complete guide
- **API reference**: See [REFERENCE.md](REFERENCE.md) for all methods
- **Examples**: See [EXAMPLES.md](EXAMPLES.md) for common patterns
```

Claude 只会在需要时加载 FORMS.md、REFERENCE.md 或 EXAMPLES.md。

**模式 2：按领域组织**

对于覆盖多个领域的技能，按领域拆分内容，避免加载无关上下文：

```
bigquery-skill/
├── SKILL.md (overview and navigation)
└── reference/
    ├── finance.md (revenue, billing metrics)
    ├── sales.md (opportunities, pipeline)
    ├── product.md (API usage, features)
    └── marketing.md (campaigns, attribution)
```

当用户询问销售指标时，Claude 只读取 sales.md。

类似地，对于支持多个云厂商/变体的技能，可以按变体组织：

```
cloud-deploy/
├── SKILL.md (workflow + provider selection)
└── references/
    ├── aws.md (AWS deployment patterns)
    ├── gcp.md (GCP deployment patterns)
    └── azure.md (Azure deployment patterns)
```

当用户选择 AWS 时，Claude 只读取 aws.md。

**模式 3：条件化细节**

展示基础内容，并链接到高级内容：

```markdown
# DOCX Processing

## Creating documents

Use docx-js for new documents. See [DOCX-JS.md](DOCX-JS.md).

## Editing documents

For simple edits, modify the XML directly.

**For tracked changes**: See [REDLINING.md](REDLINING.md)
**For OOXML details**: See [OOXML.md](OOXML.md)
```

只有当用户需要这些能力时，Claude 才读取 REDLINING.md 或 OOXML.md。

**重要指南：**

- **避免过深的引用链**：reference 文件层级尽量只比 `SKILL.md` 深一层；所有 reference 文件都应从 `SKILL.md` 直接链接到。
- **结构化长文件**：reference 文件超过 100 行时，在顶部加目录（TOC），便于预览范围与快速定位。

## 创建技能的流程

创建技能通常包含以下步骤：

1. 用具体例子理解技能需求
2. 规划可复用的技能内容（脚本、参考资料、资产）
3. 初始化技能（运行 init_skill.py）
4. 编辑技能（实现资源并撰写 SKILL.md）
5. 打包技能（运行 package_skill.py）
6. 在真实使用中迭代

按顺序执行这些步骤；只有在明确不适用时才跳过。

### 第 1 步：用具体例子理解技能

只有当技能的使用模式已经非常清晰时才跳过；即便是维护现有技能，该步骤也常常很有价值。

要做出有效技能，先把“技能会如何被使用”的具体例子弄清楚。这些例子可以来自用户提供，也可以由你生成并用用户反馈校验。

例如，做一个 image-editor 技能时，可以问：

- “image-editor 技能需要支持哪些功能？编辑、旋转，还有什么？”
- “你能给一些你会怎么用它的例子吗？”
- “我能想到用户会说：‘去掉红眼’、‘把图旋转一下’。你还会怎么提需求？”
- “用户会说什么样的话来触发这个技能？”

为了避免一次提太多问题压垮用户，尽量在单条消息里只问最关键的问题，再根据回答追问补充。

当你对技能要支持的功能边界有了清晰认识时，结束该步骤。

### 第 2 步：规划可复用的技能内容

把具体例子变成有效技能时，需要逐个例子分析：

1. 如果从零开始要怎么完成这个例子
2. 哪些脚本、参考资料或资产能帮助反复执行这些流程

示例：设计 `pdf-editor` 技能来处理“帮我把 PDF 旋转一下”这类请求时，分析可得：

1. 每次旋转 PDF 都要重复写同样的代码
2. 适合在技能中放一个 `scripts/rotate_pdf.py`

示例：设计 `frontend-webapp-builder` 技能来处理“做一个 todo app”或“做一个步数仪表盘”这类请求时，分析可得：

1. 前端 WebApp 往往每次都要写相似的 HTML/React 样板
2. 适合放一个包含样板项目文件的 `assets/hello-world/` 模板目录

示例：设计 `big-query` 技能来处理“今天有多少用户登录？”这类请求时，分析可得：

1. 每次查询都要重新发现表结构与关系
2. 适合放一个记录表结构的 `references/schema.md`

因此，逐个例子分析并产出一份“可复用资源清单”：scripts、references、assets。

### 第 3 步：初始化技能

现在可以开始真正创建技能了。

只有当技能目录已经存在，且你只需要迭代或打包时才跳过此步，并继续下一步。

当从零创建新技能时，始终运行 `init_skill.py`。它会生成一个包含必需结构的技能模板目录，让创建过程更高效且更可靠。

用法：

```bash
scripts/init_skill.py <skill-name> --path <output-directory>
```

该脚本会：

- 在指定路径创建技能目录
- 生成带正确 frontmatter 与 TODO 占位符的 SKILL.md 模板
- 创建示例资源目录：`scripts/`、`references/`、`assets/`
- 在每个目录放入示例文件（可自定义或删除）

初始化后，根据需要定制或删除生成的 SKILL.md 与示例文件。

### 第 4 步：编辑技能

编辑（新生成或已存在的）技能时，记住：这个技能是给另一个 Claude 实例使用的。只放入对 Claude 有帮助且不显而易见的信息。思考哪些程序性知识、领域细节或可复用资产，能让另一个 Claude 更高效、更可靠地完成任务。

#### 学习成熟的设计模式

根据技能需求，参考这些指南：

- **多步流程**：参见 `references/workflows.zh-CN.md`（顺序工作流与条件分支）
- **固定输出格式/质量标准**：参见 `references/output-patterns.zh-CN.md`（模板与示例模式）

这些文件总结了有效技能设计的最佳实践。

#### 先实现可复用资源

从上一步识别出的可复用资源开始：`scripts/`、`references/`、`assets/`。注意这可能需要用户输入。例如在实现 `brand-guidelines` 技能时，用户可能需要提供品牌资产/模板放到 `assets/`，或提供文档放到 `references/`。

新增脚本必须通过实际运行来测试，确保无 bug 且输出符合预期。如果脚本很多且高度相似，只需挑代表性样本测试，以在进度与可信度间平衡。

任何不需要的示例文件与目录都应删除。初始化脚本会创建示例结构，但大多数技能并不需要全部示例内容。

#### 更新 SKILL.md

**写作规范：** 始终使用祈使/不定式表达方式（例如“执行/生成/检查/不要……”）。

##### Frontmatter

编写包含 `name` 与 `description` 的 YAML frontmatter：

- `name`：技能名称
- `description`：技能的主要触发机制，帮助 Claude 理解何时应使用该技能。
  - 需要同时包含“技能做什么”与“触发时机/上下文”。
  - 所有“何时使用”的信息都写在这里——不要写在正文里。正文只会在触发后加载，所以正文中的 “When to Use This Skill” 对触发并无帮助。
  - `docx` 技能的示例描述："Comprehensive document creation, editing, and analysis with support for tracked changes, comments, formatting preservation, and text extraction. Use when Claude needs to work with professional documents (.docx files) for: (1) Creating new documents, (2) Modifying or editing content, (3) Working with tracked changes, (4) Adding comments, or any other document tasks"

不要在 YAML frontmatter 里加入任何其他字段。

##### 正文

编写技能的使用说明，以及如何使用它的打包资源。

### 第 5 步：打包技能

技能开发完成后，需要将其打包为可分发的 `.skill` 文件，以便分享给用户。打包前会自动进行校验，确保满足所有要求：

```bash
scripts/package_skill.py <path/to/skill-folder>
```

也可以指定输出目录：

```bash
scripts/package_skill.py <path/to/skill-folder> ./dist
```

打包脚本会：

1. **校验**技能，自动检查：

   - YAML frontmatter 格式与必填字段
   - 技能命名规范与目录结构
   - description 的完整性与质量
   - 文件组织方式与资源引用

2. **打包**：校验通过则生成以技能命名的 `.skill` 文件（例如 `my-skill.skill`），其中包含所有文件并保持正确目录结构。`.skill` 本质上是一个后缀为 `.skill` 的 zip 文件。

若校验失败，脚本会报告错误并退出，不会生成包。修复后重新运行打包命令即可。

### 第 6 步：迭代

在真实任务中测试技能后，用户通常会提出改进请求，往往发生在使用后、上下文还新鲜的时候。

**迭代工作流：**

1. 用技能处理真实任务
2. 观察卡点或低效点
3. 识别应更新的 SKILL.md 或资源文件
4. 实施变更并再次测试

