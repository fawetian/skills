---
name: commit-commands
description: Streamline your git workflow with simple commands for committing, pushing, and creating pull requests.
source: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/commit-commands
---

# Commit Commands

Use this skill when the user asks for commit workflow automation. It provides three commands:

- `/commit`: create a single commit
- `/commit-push-pr`: commit, push, and open a PR
- `/clean_gone`: remove local branches marked as gone, including worktrees

## /commit

### Context

- Current git status: `git status`
- Current git diff (staged and unstaged changes): `git diff HEAD`
- Current branch: `git branch --show-current`
- Recent commits: `git log --oneline -10`

### Task

Based on the above changes, create a single git commit. Stage and create the commit using a single message. Do not use any other tools or do anything else. Do not send any other text or messages besides these tool calls.

## /commit-push-pr

### Context

- Current git status: `git status`
- Current git diff (staged and unstaged changes): `git diff HEAD`
- Current branch: `git branch --show-current`

### Task

Based on the above changes:

1. Create a new branch if on main
2. Create a single commit with an appropriate message
3. Push the branch to origin
4. Create a pull request using `gh pr create`
5. You MUST do all of the above in a single message. Do not use any other tools or do anything else. Do not send any other text or messages besides these tool calls.

## /clean_gone

### Task

Execute the following bash commands to clean up stale local branches that have been deleted from the remote repository.

1. List branches to identify any with [gone] status:

   ```bash
   git branch -v
   ```

   Note: Branches with a `+` prefix have associated worktrees and must have their worktrees removed before deletion.

2. Identify worktrees that need to be removed for [gone] branches:

   ```bash
   git worktree list
   ```

3. Remove worktrees and delete [gone] branches (handles both regular and worktree branches):

   ```bash
   # Process all [gone] branches, removing '+' prefix if present
   git branch -v | grep '\[gone\]' | sed 's/^[+* ]//' | awk '{print $1}' | while read branch; do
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

### Expected behavior

After executing these commands:

- You see a list of all local branches with their status.
- You identify and remove any worktrees associated with [gone] branches.
- You delete all branches marked as [gone].
- You report which worktrees and branches were removed.

If no branches are marked as [gone], report that no cleanup was needed.
