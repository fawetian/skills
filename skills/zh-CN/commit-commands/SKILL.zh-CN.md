---
name: commit-commands
description: 使用简单命令简化提交、推送与创建 PR 的 git 工作流。
source: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/commit-commands
---

# Commit Commands

当用户希望自动化提交流程时使用该技能。它提供三个命令：

- `/commit`：创建单次提交
- `/commit-push-pr`：提交、推送并创建 PR
- `/clean_gone`：删除本地标记为 gone 的分支（包含 worktree）

## /commit

### 上下文

- 当前 git 状态：`git status`
- 当前 git diff（包含已暂存与未暂存变更）：`git diff HEAD`
- 当前分支：`git branch --show-current`
- 最近提交：`git log --oneline -10`

### 任务

根据以上变更创建一个单次 git 提交。完成暂存并创建一次提交，使用一条提交信息。不要使用任何其他工具或做任何额外操作。除了这些工具调用之外，不要发送其他文本或消息。

## /commit-push-pr

### 上下文

- 当前 git 状态：`git status`
- 当前 git diff（包含已暂存与未暂存变更）：`git diff HEAD`
- 当前分支：`git branch --show-current`

### 任务

根据以上变更：

1. 如果当前在 main 分支，创建一个新分支
2. 创建一条合适的提交信息并完成单次提交
3. 将分支推送到 origin
4. 使用 `gh pr create` 创建 PR
5. 你必须在一条消息中完成以上所有步骤。不要使用任何其他工具或做任何额外操作。除了这些工具调用之外，不要发送其他文本或消息。

## /clean_gone

### 任务

执行以下 bash 命令，清理远端已删除的本地陈旧分支。

1. 列出分支，找出带有 [gone] 状态的分支：

   ```bash
   git branch -v
   ```

   注意：带有 `+` 前缀的分支表示关联了 worktree，删除前必须先移除其 worktree。

2. 找出需要移除的 worktree：

   ```bash
   git worktree list
   ```

3. 移除 worktree 并删除 [gone] 分支（同时处理普通分支与 worktree 分支）：

   ```bash
   # Process all [gone] branches, removing '+' prefix if present
   git branch -v | grep '\\[gone\\]' | sed 's/^[+* ]//' | awk '{print $1}' | while read branch; do
     echo "Processing branch: $branch"
     # Find and remove worktree if it exists
     worktree=$(git worktree list | grep "\\[$branch\\]" | awk '{print $1}')
     if [ ! -z "$worktree" ] && [ "$worktree" != "$(git rev-parse --show-toplevel)" ]; then
       echo "  Removing worktree: $worktree"
       git worktree remove --force "$worktree"
     fi
     # Delete the branch
     echo "  Deleting branch: $branch"
     git branch -D "$branch"
   done
   ```

### 预期行为

执行完成后：

- 你会看到所有本地分支及其状态列表。
- 找到并移除与 [gone] 分支关联的 worktree。
- 删除所有标记为 [gone] 的分支。
- 汇报被移除的 worktree 和分支。

如果没有 [gone] 分支，说明无需清理。
