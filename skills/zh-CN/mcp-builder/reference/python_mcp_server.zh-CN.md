# Python MCP Server 实现指南


## 概览

本文档提供使用 MCP Python SDK（FastMCP）实现 MCP server 的 Python 侧最佳实践与示例：server 初始化、工具注册模式、用 Pydantic 做输入校验、错误处理、分页、以及质量检查清单。

---

## 快速参考

### 常用导入
```python
from mcp.server.fastmcp import FastMCP
from pydantic import BaseModel, Field, field_validator, ConfigDict
from typing import Optional, List, Dict, Any
from enum import Enum
import httpx
```

### Server 初始化
```python
mcp = FastMCP("service_mcp")
```

### Tool 注册模式
```python
@mcp.tool(name="tool_name", annotations={...})
async def tool_function(params: InputModel) -> str:
    # Implementation
    pass
```

---

## MCP Python SDK / FastMCP 说明

MCP Python SDK 提供 FastMCP（高层框架），核心特性包括：
- 基于函数签名与 docstring 自动生成 description 与 inputSchema
- 与 Pydantic 模型集成，进行运行时输入校验
- 通过 `@mcp.tool` 装饰器注册工具

**完整 SDK 文档可用 WebFetch 加载：**
`https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`

---

## Server 命名规范

Python MCP server 必须使用如下模式：
- **格式**：`{service}_mcp`（小写 + 下划线）
- **示例**：`github_mcp`、`jira_mcp`、`stripe_mcp`

命名应当：
- 通用（不绑定具体功能）
- 能描述所集成的服务/API
- 从任务描述中易于推断
- 不包含版本号或日期

---

## Tool 设计与实现

### Tool 命名

使用 snake_case，动作导向且尽量具体：
- 示例：`search_users`、`create_project`、`get_channel_info`

**避免命名冲突：** 带服务前缀，避免与其他 server 的工具重名：
- 用 `slack_send_message` 而不是 `send_message`
- 用 `github_create_issue` 而不是 `create_issue`
- 用 `asana_list_tasks` 而不是 `list_tasks`

### FastMCP + Pydantic 的标准结构

核心原则：
- **所有输入参数都用 Pydantic `BaseModel` 描述**（类型 + 约束 + description）
- **尽量不手写“手动校验”**，让 Pydantic 处理
- **annotations 要完整**（readOnlyHint、destructiveHint、idempotentHint、openWorldHint）

（示例代码见英文原文中的完整示例段落。）

---

## Pydantic v2 要点

- 用 `model_config` 代替旧版 `Config`
- 用 `field_validator` 代替旧版 `validator`
- 用 `model_dump()` 代替旧版 `dict()`
- validator 需要 `@classmethod`
- validator 方法必须有类型标注

示例：
```python
from pydantic import BaseModel, Field, field_validator, ConfigDict

class CreateUserInput(BaseModel):
    model_config = ConfigDict(
        str_strip_whitespace=True,
        validate_assignment=True
    )

    name: str = Field(..., description="User's full name", min_length=1, max_length=100)
    email: str = Field(..., description="User's email address", pattern=r'^[\w\.-]+@[\w\.-]+\.\w+$')
    age: int = Field(..., description="User's age", ge=0, le=150)

    @field_validator('email')
    @classmethod
    def validate_email(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("Email cannot be empty")
        return v.lower()
```

---

## 输出格式（Markdown vs JSON）

建议工具支持多种输出格式，常见做法是增加 `response_format` 枚举参数：

```python
from enum import Enum

class ResponseFormat(str, Enum):
    '''Output format for tool responses.'''
    MARKDOWN = "markdown"
    JSON = "json"
```

**Markdown 格式建议：**
- 用标题/列表结构化输出
- 时间戳转人类可读 datetime
- 显示名称，并在括号中附 ID（例如 `@john.doe (U123456)`）
- 省略冗长元数据（例如只展示一个头像 URL）
- 按主题分组

**JSON 格式建议：**
- 返回完整结构化数据，适合程序化处理
- 字段名与类型保持一致
- 包含必要元数据（例如分页信息）

---

## 分页（Pagination）

列表类工具必须分页：
- 尊重 `limit`
- 通过 `offset`（或 cursor）分页
- 返回 `has_more` / `next_offset` / `total`

示例：
```python
class ListInput(BaseModel):
    limit: Optional[int] = Field(default=20, description="Maximum results to return", ge=1, le=100)
    offset: Optional[int] = Field(default=0, description="Number of results to skip for pagination", ge=0)
```

---

## 错误处理

错误信息要“可执行”：告诉使用者该怎么修、下一步是什么；同时不要泄露内部实现细节。

示例：
```python
def _handle_api_error(e: Exception) -> str:
    '''Consistent error formatting across all tools.'''
    if isinstance(e, httpx.HTTPStatusError):
        if e.response.status_code == 404:
            return "Error: Resource not found. Please check the ID is correct."
        elif e.response.status_code == 403:
            return "Error: Permission denied. You don't have access to this resource."
        elif e.response.status_code == 429:
            return "Error: Rate limit exceeded. Please wait before making more requests."
        return f"Error: API request failed with status {e.response.status_code}"
    elif isinstance(e, httpx.TimeoutException):
        return "Error: Request timed out. Please try again."
    return f"Error: Unexpected error occurred: {type(e).__name__}"
```

---

## 共享工具与复用（非常重要）

实现必须优先考虑“可组合、可复用”：
- 把通用逻辑抽成 helper（分页、过滤、字段选择、格式化）
- 共享 API client，而不是每个 tool 都复制一段 httpx 调用
- 统一错误处理
- 把业务逻辑抽成可复用函数
- **不要复制粘贴相似代码**；写第二次时就该抽函数

---

## async/await 与 httpx 使用

所有网络 I/O 必须使用 async/await；httpx client 用 `async with` 做生命周期管理。

```python
async def _make_api_request(endpoint: str, method: str = "GET", **kwargs) -> dict:
    '''Reusable function for all API calls.'''
    async with httpx.AsyncClient() as client:
        response = await client.request(
            method,
            f"{API_BASE_URL}/{endpoint}",
            timeout=30.0,
            **kwargs
        )
        response.raise_for_status()
        return response.json()
```

---

## Tool Docstring 要求

每个 tool 的 docstring 应明确：
- 它做什么、**不做什么**
- 输入参数（字段、约束、含义）
- 返回结构（成功/失败）
- 示例（适用/不适用的场景）
- 错误处理行为（例如 401/403/404/429）

（英文原文包含一个完整 docstring 模板，可直接参考。）

---

## Transport 选项（概念层）

通常：
- 本地开发/桌面集成：stdio
- 远程服务/多客户端：Streamable HTTP

（细节与 Node/TS 版本类似；具体实现以 MCP SDK 文档为准。）

---

## 质量检查清单（Quality Checklist）

在交付 Python MCP server 前，至少确保：

### 战略设计
- [ ] 工具能支持完整工作流，而不只是“端点包装器”
- [ ] 工具命名贴近自然任务拆分
- [ ] 输出格式利于节省上下文（少而精、可分页）
- [ ] 在合适处使用人类可读标识
- [ ] 错误信息能指导正确使用

### 实现质量
- [ ] 实现最重要、最有价值的工具（聚焦）
- [ ] 工具名与文档齐全且清晰
- [ ] 类似操作返回结构一致
- [ ] 所有外部调用都有错误处理
- [ ] server 名称符合 `{service}_mcp`
- [ ] 所有网络操作使用 async/await
- [ ] 通用逻辑抽成可复用函数
- [ ] 输出经过校验与格式化

### Tool 配置
- [ ] 每个工具都在 decorator 中设置 `name` 与 `annotations`
- [ ] annotations 合理（readOnlyHint、destructiveHint、idempotentHint、openWorldHint）
- [ ] 所有工具输入都用 Pydantic BaseModel + Field()
- [ ] Field 类型、描述、约束完整
- [ ] docstring 完整描述输入/输出（含 schema）
- [ ] 输入校验主要由 Pydantic 处理（避免手写校验）

### 进阶特性（按需）
- [ ] 使用 context injection（日志、进度、elicitation）
- [ ] 合理注册 resources
- [ ] lifespan 管理（需要持久连接时）
- [ ] 使用结构化输出类型（TypedDict/Pydantic）
- [ ] transport 选择合理（stdio / streamable HTTP）

### 代码质量
- [ ] 分页实现正确
- [ ] 对可能很大的列表提供过滤/limit
- [ ] async 函数用 `async def`
- [ ] httpx 使用正确（context manager）
- [ ] 类型标注贯穿全程
- [ ] 常量使用模块级 UPPER_CASE

### 测试
- [ ] server 能正常运行：`python your_server.py --help`
- [ ] import 均可解析
- [ ] 示例 tool 调用符合预期
- [ ] 错误场景能优雅处理

