---
name: mcp-builder
description: 创建高质量 MCP（Model Context Protocol）服务器的指南，让 LLM 能通过设计良好的工具与外部服务交互。适用于构建用于集成外部 API/服务的 MCP server，无论是 Python（FastMCP）还是 Node/TypeScript（MCP SDK）。
license: Complete terms in LICENSE.txt
---


# MCP Server 开发指南

## 概览

创建 MCP（Model Context Protocol）服务器，让 LLM 通过设计良好的工具与外部服务交互。MCP server 的质量不在于“工具数量是否齐全”，而在于它是否真的能让 LLM 高效完成真实世界任务。

---

# 流程

## 高层工作流

打造高质量 MCP server 通常包含 4 个阶段：

### 阶段 1：深入调研与规划

#### 1.1 理解现代 MCP 设计

**API 覆盖 vs 工作流工具：**
在“全面覆盖 API 端点”和“提供更高层的工作流工具”之间做平衡。工作流工具在某些任务上更省心；全面覆盖则给予智能体更强的组合能力。不同 client 的表现也不同——有的 client 擅长用代码执行把基础工具组合起来，有的更适合直接调用高层工作流。拿不准时，优先做全面 API 覆盖。

**工具命名与可发现性：**
清晰、描述性强的工具名能让智能体更快找到正确工具。使用一致前缀（例如 `github_create_issue`、`github_list_repos`）与动作导向命名。

**上下文管理：**
智能体更喜欢简洁的工具描述，并且需要分页/过滤能力。设计返回“聚焦、相关”的数据。部分 client 支持代码执行，可帮助智能体过滤与处理数据。

**可执行的错误信息：**
错误信息应给出具体建议与下一步动作，引导智能体自助修复。

#### 1.2 学习 MCP 协议文档

**浏览 MCP 规范：**

先从 sitemap 找到相关页面：`https://modelcontextprotocol.io/sitemap.xml`

然后用 `.md` 后缀抓取 Markdown 格式页面（例如 `https://modelcontextprotocol.io/specification/draft.md`）。

重点阅读：
- 规范概览与架构
- 传输机制（streamable HTTP、stdio）
- tool/resource/prompt 的定义

#### 1.3 学习框架文档

**推荐技术栈：**
- **语言**：TypeScript（SDK 质量高；许多执行环境兼容性更好；并且模型更擅长生成 TypeScript 代码，静态类型与 lint 工具也更成熟）
- **传输**：远程 server 用 Streamable HTTP（无状态 JSON，更易扩展与维护）；本地 server 用 stdio

**加载框架文档：**

- **MCP Best Practices**：[📋 Best Practices](../../mcp-builder/reference/mcp_best_practices.md)（中文：[Best Practices](./reference/mcp_best_practices.zh-CN.md)）- 核心准则

**TypeScript（推荐）：**
- **TypeScript SDK**：用 WebFetch 加载 `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md`
- [⚡ TypeScript 指南](../../mcp-builder/reference/node_mcp_server.md)（中文：[node_mcp_server.zh-CN.md](./reference/node_mcp_server.zh-CN.md)）- 模式与示例

**Python：**
- **Python SDK**：用 WebFetch 加载 `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`
- [🐍 Python 指南](../../mcp-builder/reference/python_mcp_server.md)（中文：[python_mcp_server.zh-CN.md](./reference/python_mcp_server.zh-CN.md)）- 模式与示例

#### 1.4 规划实现

**理解 API：**
阅读服务的 API 文档，识别关键端点、认证方式与数据模型。必要时使用 web search / WebFetch。

**选择工具：**
优先实现全面的 API 覆盖。从最常用操作开始，列出要实现的端点。

---

### 阶段 2：实现

#### 2.1 搭建项目结构

参考语言指南进行初始化：
- [⚡ TypeScript 指南](../../mcp-builder/reference/node_mcp_server.md) - 项目结构、package.json、tsconfig.json
- [🐍 Python 指南](../../mcp-builder/reference/python_mcp_server.md) - 模块组织、依赖管理

#### 2.2 实现基础设施

创建共享工具与能力：
- 带认证的 API client
- 错误处理辅助方法
- 响应格式化（JSON/Markdown）
- 分页支持

#### 2.3 实现工具（Tools）

针对每个工具：

**输入 Schema：**
- TypeScript 用 Zod，Python 用 Pydantic
- 写清约束与描述
- 在字段描述中加入示例

**输出 Schema：**
- 尽可能定义 `outputSchema` 以提供结构化数据
- TypeScript SDK 可在响应中使用 `structuredContent`
- 便于 client 理解与处理输出

**工具描述：**
- 简洁总结功能
- 参数说明
- 返回类型 schema

**实现细节：**
- I/O 使用 async/await
- 可靠的错误处理，并提供可执行的修复建议
- 可分页的地方一定分页
- 使用现代 SDK 时，尽量同时返回 text content 与结构化数据

**注解（Annotations）：**
- `readOnlyHint`: true/false
- `destructiveHint`: true/false
- `idempotentHint`: true/false
- `openWorldHint`: true/false

---

### 阶段 3：代码审查与测试

#### 3.1 代码质量

检查：
- 无重复代码（DRY）
- 错误处理一致
- 类型覆盖完整
- 工具描述清晰

#### 3.2 构建与测试

**TypeScript：**
- 运行 `npm run build` 验证可编译
- 用 MCP Inspector 测试：`npx @modelcontextprotocol/inspector`

**Python：**
- 验证语法：`python -m py_compile your_server.py`
- 用 MCP Inspector 测试

详细测试方法与质量清单见语言指南。

---

### 阶段 4：创建评估（Evaluations）

实现完成后，为 MCP server 创建全面评估来验证效果。

**加载 [✅ Evaluation Guide](../../mcp-builder/reference/evaluation.md)（中文：[evaluation.zh-CN.md](./reference/evaluation.zh-CN.md)）查看完整评估指南。**

#### 4.1 评估目的

评估用于测试：LLM 是否能仅凭 MCP server 提供的工具，回答真实、复杂的问题。

#### 4.2 创建 10 个评估问题

建议遵循评估指南中的流程：

1. **检查工具**：列出可用工具并理解能力边界
2. **探索内容**：用只读操作探索可用数据
3. **生成问题**：创建 10 个复杂且真实的问题
4. **验证答案**：你先自己做一遍，确认答案唯一且可验证

#### 4.3 评估问题要求

每个问题应满足：
- **独立**：不依赖其他问题
- **只读**：不需要破坏性操作
- **复杂**：需要多次工具调用与深入探索
- **真实**：贴近真实使用场景
- **可验证**：答案唯一，可用字符串比对验证
- **稳定**：答案不会随时间变化

#### 4.4 输出格式

用如下 XML 结构：

```xml
<evaluation>
  <qa_pair>
    <question>Find discussions about AI model launches with animal codenames. One model needed a specific safety designation that uses the format ASL-X. What number X was being determined for the model named after a spotted wild cat?</question>
    <answer>3</answer>
  </qa_pair>
<!-- More qa_pairs... -->
</evaluation>
```

---

# 参考文件

## 文档库

开发过程中按需加载以下资源：

### MCP 核心文档（优先加载）
- **MCP 协议**：先从 `https://modelcontextprotocol.io/sitemap.xml` 开始，再抓取 `.md` 页面
- [📋 MCP Best Practices](../../mcp-builder/reference/mcp_best_practices.md)（中文：[mcp_best_practices.zh-CN.md](./reference/mcp_best_practices.zh-CN.md)）- 通用准则（命名、响应格式、分页、传输、安全、错误处理等）

### SDK 文档（阶段 1/2 加载）
- **Python SDK**：`https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`
- **TypeScript SDK**：`https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md`

### 语言实现指南（阶段 2 加载）
- [🐍 Python 实现指南](../../mcp-builder/reference/python_mcp_server.md)（中文：[python_mcp_server.zh-CN.md](./reference/python_mcp_server.zh-CN.md)）- Python/FastMCP 全指南
- [⚡ TypeScript 实现指南](../../mcp-builder/reference/node_mcp_server.md)（中文：[node_mcp_server.zh-CN.md](./reference/node_mcp_server.zh-CN.md)）- TypeScript 全指南

### 评估指南（阶段 4 加载）
- [✅ Evaluation Guide](../../mcp-builder/reference/evaluation.md)（中文：[evaluation.zh-CN.md](./reference/evaluation.zh-CN.md)）- 评估题目的设计、答案验证、XML 格式、示例与脚本说明
