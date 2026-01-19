# MCP Server 最佳实践


## 快速参考

### Server 命名
- **Python**：`{service}_mcp`（例如 `slack_mcp`）
- **Node/TypeScript**：`{service}-mcp-server`（例如 `slack-mcp-server`）

### Tool 命名
- 使用带服务前缀的 snake_case
- 格式：`{service}_{action}_{resource}`
- 示例：`slack_send_message`、`github_create_issue`

### 响应格式
- 同时支持 JSON 与 Markdown
- JSON 便于程序化处理
- Markdown 便于人类阅读

### 分页
- 始终尊重 `limit` 参数
- 返回 `has_more`、`next_offset`、`total_count`
- 默认 20-50 条

### 传输（Transport）
- **Streamable HTTP**：适用于远程 server、多客户端场景
- **stdio**：适用于本地集成、命令行工具
- 避免使用 SSE（已被 Streamable HTTP 取代/不推荐）

---

## Server 命名规范

遵循以下标准化命名模式：

**Python**：`{service}_mcp`（全小写 + 下划线）
- 示例：`slack_mcp`、`github_mcp`、`jira_mcp`

**Node/TypeScript**：`{service}-mcp-server`（全小写 + 连字符）
- 示例：`slack-mcp-server`、`github-mcp-server`、`jira-mcp-server`

命名应当：
- 通用（不绑定到具体功能）
- 能描述所集成的服务/API
- 从任务描述中易于推断
- 不包含版本号

---

## Tool 命名与设计

### Tool 命名

1. **使用 snake_case**：`search_users`、`create_project`、`get_channel_info`
2. **带服务前缀**：考虑你的 MCP server 可能会与其他 MCP server 一起使用
   - 用 `slack_send_message` 而不是 `send_message`
   - 用 `github_create_issue` 而不是 `create_issue`
3. **动作导向**：以动词开头（get、list、search、create 等）
4. **足够具体**：避免过于泛化、容易与其他 server 冲突的命名

### Tool 设计

- Tool 的描述必须狭义且无歧义
- 描述必须与真实功能精确一致
- 提供 tool annotations（readOnlyHint、destructiveHint、idempotentHint、openWorldHint）
- 操作尽量聚焦与原子化

---

## 响应格式（Response Formats）

所有返回数据的工具都应支持多种格式：

### JSON 格式（`response_format="json"`）
- 机器可读的结构化数据
- 包含所有可用字段与元数据
- 字段名与类型保持一致
- 适用于程序化处理

### Markdown 格式（`response_format="markdown"`，通常默认）
- 面向人类的可读格式
- 用标题、列表等结构化表达
- 时间戳转为人类可读格式
- 展示名称，并在括号中附 ID
- 省略冗长元数据

---

## 分页（Pagination）

对于“列表类”工具：

- **始终尊重 `limit` 参数**
- **实现分页**：用 `offset` 或 cursor 分页
- **返回分页元数据**：包含 `has_more`、`next_offset`/`next_cursor`、`total_count`
- **不要把全量结果一次性加载到内存**：大数据集尤其重要
- **默认合理的 limit**：通常 20-50 条

分页响应示例：
```json
{
  "total": 150,
  "count": 20,
  "offset": 0,
  "items": [...],
  "has_more": true,
  "next_offset": 20
}
```

---

## Transport 选项

### Streamable HTTP

**适用：** 远程 server、Web 服务、多客户端场景

**特性：**
- 基于 HTTP 的双向通信
- 支持多个客户端同时连接
- 可作为 Web 服务部署
- 支持 server → client 的通知

**适用场景：**
- 需要同时服务多个客户端
- 云端部署
- 与 Web 应用集成

### stdio

**适用：** 本地集成、命令行工具

**特性：**
- 通过标准输入/输出流通信
- 配置简单，无需网络配置
- 作为 client 的子进程运行

**适用场景：**
- 本地开发环境工具
- 与桌面应用集成
- 单用户、单会话场景

**注意：** stdio server 不要向 stdout 打日志（用 stderr）

### 传输选择

| 维度 | stdio | Streamable HTTP |
|-----------|-------|-----------------|
| **部署** | 本地 | 远程 |
| **客户端数** | 单个 | 多个 |
| **复杂度** | 低 | 中 |
| **实时性** | 否 | 是 |

---

## 安全最佳实践

### 认证与鉴权

**OAuth 2.1：**
- 使用安全的 OAuth 2.1，并使用受信任机构签发的证书
- 请求处理前校验 access token
- 只接受明确为你的 server 签发/面向你的 token

**API Key：**
- API key 存在环境变量里，不要写进代码
- server 启动时校验 key 是否有效
- 认证失败时返回清晰错误信息

### 输入校验

- 清理文件路径，防止目录穿越
- 校验 URL 与外部标识符
- 校验参数大小与范围
- 防止系统调用中的命令注入
- 所有输入都用 schema 校验（Pydantic/Zod）

### 错误处理

- 不要把内部错误细节暴露给 client
- 在服务端记录与安全相关的错误
- 给出有帮助但不过度泄露的信息
- 出错后清理资源

### DNS Rebinding 防护

对于本机运行的 streamable HTTP server：
- 启用 DNS rebinding 防护
- 校验所有连接的 `Origin` header
- 绑定到 `127.0.0.1` 而不是 `0.0.0.0`

---

## Tool 注解（Annotations）

用 annotations 帮 client 理解工具行为：

| Annotation | 类型 | 默认 | 说明 |
|-----------|------|---------|-------------|
| `readOnlyHint` | boolean | false | 工具不会修改环境 |
| `destructiveHint` | boolean | true | 工具可能执行破坏性更新 |
| `idempotentHint` | boolean | false | 相同参数重复调用不会产生额外影响 |
| `openWorldHint` | boolean | true | 工具会与外部实体交互 |

**重要：** annotations 只是提示，不是安全保证。client 不应仅依据 annotations 做安全关键决策。

---

## 错误处理（Error Handling）

- 使用标准 JSON-RPC error code
- 将 tool 错误报告在 result 对象中（而不是协议级错误）
- 错误信息要具体可执行，并给出下一步建议
- 不要暴露内部实现细节
- 出错时正确清理资源

错误处理示例：
```typescript
try {
  const result = performOperation();
  return { content: [{ type: "text", text: result }] };
} catch (error) {
  return {
    isError: true,
    content: [{
      type: "text",
      text: `Error: ${error.message}. Try using filter='active_only' to reduce results.`
    }]
  };
}
```

---

## 测试要求

建议覆盖：

- **功能测试**：有效/无效输入下是否正确执行
- **集成测试**：与外部系统交互是否正常
- **安全测试**：认证、输入清理、限流
- **性能测试**：负载下行为、超时处理
- **错误处理**：错误上报与资源清理是否正确

---

## 文档要求

- 清晰描述所有工具与能力边界
- 每个主要功能至少提供 3 个可运行示例
- 记录安全注意事项
- 说明所需权限与访问级别
- 记录限流与性能特征

