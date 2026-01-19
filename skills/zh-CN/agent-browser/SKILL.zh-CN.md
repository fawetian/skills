---
name: agent-browser
description: 用于自动化浏览器交互的技能，适合网页测试、表单填写、截图与数据抓取。当用户需要访问网站、与网页元素交互、填写表单、截屏、测试 Web 应用或从页面提取信息时使用。
---


# 使用 agent-browser 进行浏览器自动化

## 快速开始

```bash
agent-browser open <url>        # 打开页面
agent-browser snapshot -i       # 获取可交互元素（带 ref）
agent-browser click @e1         # 根据 ref 点击元素
agent-browser fill @e2 "text"   # 根据 ref 填写输入框
agent-browser close             # 关闭浏览器
```

## 核心流程

1. 导航：`agent-browser open <url>`
2. 快照：`agent-browser snapshot -i`（返回带 `@e1`、`@e2` 等 ref 的元素）
3. 使用快照中的 ref 与页面交互
4. 在发生导航或 DOM 发生较大变化后重新快照

## 命令

### 导航
```bash
agent-browser open <url>      # 打开 URL
agent-browser back            # 后退
agent-browser forward         # 前进
agent-browser reload          # 刷新
agent-browser close           # 关闭浏览器
```

### 快照（页面分析）
```bash
agent-browser snapshot        # 完整可访问性树
agent-browser snapshot -i     # 仅可交互元素（推荐）
agent-browser snapshot -c     # 紧凑输出
agent-browser snapshot -d 3   # 深度限制为 3
```

### 交互（使用快照里的 @ref）
```bash
agent-browser click @e1           # 点击
agent-browser dblclick @e1        # 双击
agent-browser fill @e2 "text"     # 清空后输入
agent-browser type @e2 "text"     # 不清空直接输入
agent-browser press Enter         # 按键
agent-browser press Control+a     # 组合键
agent-browser hover @e1           # 悬停
agent-browser check @e1           # 勾选复选框
agent-browser uncheck @e1         # 取消勾选复选框
agent-browser select @e1 "value"  # 选择下拉项
agent-browser scroll down 500     # 页面滚动
agent-browser scrollintoview @e1  # 将元素滚动到可视区域
```

### 获取信息
```bash
agent-browser get text @e1        # 获取元素文本
agent-browser get value @e1       # 获取输入值
agent-browser get title           # 获取页面标题
agent-browser get url             # 获取当前 URL
```

### 截图
```bash
agent-browser screenshot          # 输出到 stdout
agent-browser screenshot path.png # 保存到文件
agent-browser screenshot --full   # 全页截图
```

### 等待
```bash
agent-browser wait @e1                     # 等待元素出现
agent-browser wait 2000                    # 等待毫秒数
agent-browser wait --text "Success"        # 等待某段文本出现
agent-browser wait --load networkidle      # 等待网络空闲
```

### 语义定位（ref 的替代方案）
```bash
agent-browser find role button click --name "Submit"
agent-browser find text "Sign In" click
agent-browser find label "Email" fill "user@test.com"
```

## 示例：提交表单

```bash
agent-browser open https://example.com/form
agent-browser snapshot -i
# Output shows: textbox "Email" [ref=e1], textbox "Password" [ref=e2], button "Submit" [ref=e3]

agent-browser fill @e1 "user@example.com"
agent-browser fill @e2 "password123"
agent-browser click @e3
agent-browser wait --load networkidle
agent-browser snapshot -i  # Check result
```

## 示例：使用已保存状态进行鉴权

```bash
# Login once
agent-browser open https://app.example.com/login
agent-browser snapshot -i
agent-browser fill @e1 "username"
agent-browser fill @e2 "password"
agent-browser click @e3
agent-browser wait --url "**/dashboard"
agent-browser state save auth.json

# Later sessions: load saved state
agent-browser state load auth.json
agent-browser open https://app.example.com/dashboard
```

## 会话（并行浏览器）

```bash
agent-browser --session test1 open site-a.com
agent-browser --session test2 open site-b.com
agent-browser session list
```

## JSON 输出（便于解析）

添加 `--json` 以获得机器可读输出：
```bash
agent-browser snapshot -i --json
agent-browser get text @e1 --json
```

## 调试

```bash
agent-browser open example.com --headed  # 显示浏览器窗口
agent-browser console                    # 查看控制台消息
agent-browser errors                     # 查看页面错误
```

