---
name: connect
description: 让 Claude 连接到任意应用。发送邮件、创建工单、发布消息、更新数据库——在 Gmail、Slack、GitHub、Notion 等 1000+ 服务上真正执行动作。
---


# Connect

让 Claude 连接到任何应用。不要只生成“你可以怎么做”的文字——直接去做。

## 何时使用该技能

当你需要 Claude：

- **直接发送那封邮件**，而不是帮你起草
- **直接创建那个 issue**，而不是告诉你如何创建
- **直接把消息发出去**，而不是建议你发
- **直接更新数据库**，而不是解释步骤

## 有什么变化

| 不使用 Connect | 使用 Connect |
|----------------|--------------|
| “这里有一份邮件草稿……” | 直接发送邮件 |
| “你应该创建一个 issue……” | 直接创建 issue |
| “把这段发到 Slack……” | 直接发布到 Slack |
| “把这个加到 Notion……” | 直接写入 Notion |

## 支持的应用

**1000+ 集成**，包括：

- **邮箱：** Gmail、Outlook、SendGrid
- **聊天：** Slack、Discord、Teams、Telegram
- **开发：** GitHub、GitLab、Jira、Linear
- **文档：** Notion、Google Docs、Confluence
- **数据：** Sheets、Airtable、PostgreSQL
- **CRM：** HubSpot、Salesforce、Pipedrive
- **存储：** Drive、Dropbox、S3
- **社交：** Twitter、LinkedIn、Reddit

## 安装与配置

### 1. 获取 API Key

在这里获取免费 key： [platform.composio.dev](https://platform.composio.dev/?utm_source=Github&utm_content=AwesomeSkills)

### 2. 设置环境变量

```bash
export COMPOSIO_API_KEY="your-key"
```

### 3. 安装依赖

```bash
pip install composio          # Python
npm install @composio/core    # TypeScript
```

完成。Claude 现在可以连接到任意应用。

## 示例

### 发送邮件
```
Email sarah@acme.com - Subject: "Shipped!" Body: "v2.0 is live, let me know if issues"
```

### 创建 GitHub Issue
```
Create issue in my-org/repo: "Mobile timeout bug" with label:bug
```

### 发到 Slack
```
Post to #engineering: "Deploy complete - v2.4.0 live"
```

### 串联多个动作
```
Find GitHub issues labeled "bug" from this week, summarize, post to #bugs on Slack
```

## 工作原理

使用 Composio Tool Router：

1. **你提出**要做的事
2. **Tool Router 选择**合适的工具（1000+ 选项）
3. **自动处理** OAuth
4. **执行动作**并返回结果

### 代码示例

```python
from composio import Composio
from claude_agent_sdk.client import ClaudeSDKClient
from claude_agent_sdk.types import ClaudeAgentOptions
import os

composio = Composio(api_key=os.environ["COMPOSIO_API_KEY"])
session = composio.create(user_id="user_123")

options = ClaudeAgentOptions(
    system_prompt="You can take actions in external apps.",
    mcp_servers={
        "composio": {
            "type": "http",
            "url": session.mcp.url,
            "headers": {"x-api-key": os.environ["COMPOSIO_API_KEY"]},
        }
    },
)

async with ClaudeSDKClient(options) as client:
    await client.query("Send Slack message to #general: Hello!")
```

## 认证流程

第一次使用某个应用时：
```
To send emails, I need Gmail access.
Authorize here: https://...
Say "connected" when done.
```

连接会在后续持续生效。

## 框架支持

| 框架 | 安装 |
|-----------|---------|
| Claude Agent SDK | `pip install composio claude-agent-sdk` |
| OpenAI Agents | `pip install composio openai-agents` |
| Vercel AI | `npm install @composio/core @composio/vercel` |
| LangChain | `pip install composio-langchain` |
| 任意 MCP Client | 使用 `session.mcp.url` |

## 排障

- **需要授权** → 点击链接授权，然后回复 “connected”
- **动作执行失败** → 检查目标应用的权限
- **找不到工具** → 描述更具体：用 “Slack #general” 而不是 “send message”

---

<p align="center">
  <b>加入 20,000+ 开发者，一起构建能真正交付的智能体</b>
</p>

<p align="center">
  <a href="https://platform.composio.dev/?utm_source=Github&utm_content=AwesomeSkills">
    <img src="https://img.shields.io/badge/Get_Started_Free-4F46E5?style=for-the-badge" alt="Get Started"/>
  </a>
</p>

