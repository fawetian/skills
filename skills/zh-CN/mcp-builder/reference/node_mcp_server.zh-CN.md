# Node/TypeScript MCP Server 实现指南


## 概览

本文档提供使用 MCP TypeScript SDK 实现 MCP server 的 Node/TypeScript 侧最佳实践与示例：项目结构、server 初始化、用 `registerTool` 注册工具、Zod 输入校验、错误处理、分页、以及质量检查清单。

---

## 快速参考

### 常用导入
```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/streamableHttp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import express from "express";
import { z } from "zod";
```

### Server 初始化
```typescript
const server = new McpServer({
  name: "service-mcp-server",
  version: "1.0.0"
});
```

### 工具注册模式（registerTool）
```typescript
server.registerTool(
  "tool_name",
  {
    title: "Tool Display Name",
    description: "What the tool does",
    inputSchema: { param: z.string() },
    outputSchema: { result: z.string() }
  },
  async ({ param }) => {
    const output = { result: `Processed: ${param}` };
    return {
      content: [{ type: "text", text: JSON.stringify(output) }],
      structuredContent: output // 建议：为结构化数据提供 structuredContent
    };
  }
);
```

---

## MCP TypeScript SDK：只用现代 API

TypeScript SDK 提供：
- `McpServer` 初始化 server
- `registerTool` 注册工具
- Zod schema 做运行时输入校验
- 类型安全的 handler 实现

**重要：只用现代 API：**
- **推荐**：`server.registerTool()`、`server.registerResource()`、`server.registerPrompt()`
- **不要用**：老的 `server.tool()`、`server.setRequestHandler(ListToolsRequestSchema, ...)` 或手动 handler 注册

---

## Server 命名规范

Node/TypeScript MCP server 必须使用如下模式：
- **格式**：`{service}-mcp-server`（小写 + 连字符）
- **示例**：`github-mcp-server`、`jira-mcp-server`、`stripe-mcp-server`

命名应当：
- 通用（不绑定具体功能）
- 能描述所集成服务/API
- 从任务描述中易于推断
- 不包含版本号或日期

---

## 推荐项目结构

```
{service}-mcp-server/
├── package.json
├── tsconfig.json
├── README.md
├── src/
│   ├── index.ts          # 入口：初始化 McpServer
│   ├── types.ts          # 类型与接口
│   ├── tools/            # tool 实现（按领域拆分）
│   ├── services/         # API client 与共享工具
│   ├── schemas/          # Zod schema
│   └── constants.ts      # 常量（API_URL、CHARACTER_LIMIT 等）
└── dist/                 # 构建产物（入口 dist/index.js）
```

---

## Tool 命名与设计

### Tool 命名

使用 snake_case（动词开头、语义明确），并带服务前缀以避免冲突：
- 用 `slack_send_message` 而不是 `send_message`
- 用 `github_create_issue` 而不是 `create_issue`
- 用 `asana_list_tasks` 而不是 `list_tasks`

### Tool 配置与输入校验

关键要求：
- 输入使用 Zod，并尽量 `.strict()` 禁止多余字段
- `title`、`description`、`inputSchema`、`annotations` 明确填写（不要指望从注释/JSDoc 自动提取）
- 处理函数参数与返回值尽量显式类型化

### 输出格式（Markdown vs JSON）与结构化数据

建议工具支持多种输出格式（常见做法：输入参数里加 `response_format`）。

返回值建议同时提供：
- `content`: 面向人类/LLM 的文本（Markdown/JSON 字符串）
- `structuredContent`: 结构化对象（便于 client 程序化处理）

---

## 分页（Pagination）

列表类工具必须分页：
- 尊重 `limit`
- 提供 `offset`/cursor
- 返回 `has_more`、`next_offset`/`next_cursor`、`total_count`
- 默认 20-50 条

并尽量提供过滤条件，避免返回巨大列表淹没上下文。

---

## 错误处理

错误信息要“可执行”：
- 指出错误原因（权限/未找到/限流/超时等）
- 给出建议（例如调整 filter、缩小范围、检查 ID、稍后重试）
- 不泄露内部实现细节与敏感信息

建议统一封装错误处理函数，确保所有工具行为一致。

---

## Transport 选择

常见选择：
- **stdio**：本地集成、命令行工具（注意：不要向 stdout 打日志，用 stderr）
- **Streamable HTTP**：远程部署、多客户端场景（更适合云端服务）

---

## 构建与运行

在运行前始终先构建 TypeScript：

```bash
npm run build
npm start
npm run dev
```

`npm run build` 必须成功，才能认为实现完成。

---

## 质量检查清单（Quality Checklist）

在交付 Node/TypeScript MCP server 前，至少确保：

### 战略设计
- [ ] 工具能支持完整工作流，而不只是端点包装
- [ ] 工具命名贴近自然任务拆分
- [ ] 输出格式利于节省上下文（少而精、可分页）
- [ ] 合适处使用人类可读标识
- [ ] 错误信息能指导正确使用

### 实现质量
- [ ] 实现最重要、最有价值的工具（聚焦）
- [ ] 全部工具用 `registerTool` 注册，配置完整
- [ ] 每个工具包含 `title`、`description`、`inputSchema`、`annotations`
- [ ] annotations 合理（readOnlyHint、destructiveHint、idempotentHint、openWorldHint）
- [ ] Zod schema 运行时校验（建议 `.strict()`），约束与错误信息清晰
- [ ] 工具描述包含输入/输出类型与返回示例（必要时包含 schema 说明）
- [ ] 错误信息清晰、可执行、具有教育性

### TypeScript 质量
- [ ] 为所有数据结构定义接口/类型
- [ ] tsconfig 开启严格模式
- [ ] 避免 `any`；用 `unknown` 或正确类型替代
- [ ] async 函数显式 `Promise<T>` 返回类型
- [ ] 错误处理使用正确的 type guard（例如 `z.ZodError`）

### 进阶特性（按需）
- [ ] 合理注册 resources
- [ ] transport 选择合理（stdio / streamable HTTP）
- [ ] 动态能力使用通知（notifications）
- [ ] SDK 接口保持类型安全

### 项目配置
- [ ] package.json 依赖齐全
- [ ] build 产物输出到 dist/
- [ ] 入口为 dist/index.js
- [ ] server name 符合 `{service}-mcp-server`
- [ ] tsconfig 严格模式配置正确

### 代码质量
- [ ] 分页实现正确
- [ ] 大响应有 CHARACTER_LIMIT 并在截断时给出提示
- [ ] 对可能很大的结果提供过滤条件
- [ ] 网络操作处理超时/连接错误
- [ ] 通用逻辑抽成可复用函数
- [ ] 类似操作返回结构一致

### 测试与构建
- [ ] `npm run build` 无错误
- [ ] dist/index.js 已生成且可执行
- [ ] server 可运行：`node dist/index.js --help`
- [ ] import 均可解析
- [ ] 示例 tool 调用符合预期

