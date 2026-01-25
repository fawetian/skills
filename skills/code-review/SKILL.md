---
name: code-review
description: Automated code review for pull requests using multiple specialized agents with confidence-based scoring.
source: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-review
---

# Code Review

Use this skill when the user asks for /code-review or wants an automated PR review.

## Workflow

1. Eligibility check (Haiku agent):
   - Skip if the PR is closed, draft, trivial or automated, or already reviewed by you.
2. Collect guidance (Haiku agent):
   - Return paths to relevant CLAUDE.md files: the root CLAUDE.md plus any CLAUDE.md in directories touched by the PR.
3. Summarize the change (Haiku agent).
4. Independent reviews (5 parallel Sonnet agents). Each agent returns issues plus rationale:
   - Agent 1: CLAUDE.md compliance.
   - Agent 2: obvious bugs in the diff only (avoid extra context).
   - Agent 3: git blame or history context.
   - Agent 4: prior PRs touching these files.
   - Agent 5: code comments in modified files.
5. Confidence scoring (parallel Haiku per issue):
   - Score each issue 0-100 with this rubric:
     - 0: Not confident at all. False positive or pre-existing issue.
     - 25: Somewhat confident. Might be real, could be false positive.
     - 50: Moderately confident. Real but minor or unlikely.
     - 75: Highly confident. Real, important, or explicitly in CLAUDE.md.
     - 100: Absolutely certain. Definitely real and frequent.
   - For CLAUDE.md issues, verify the guidance explicitly calls out the issue.
6. Filter out issues with score < 80. If none remain, do not comment.
7. Re-check eligibility (Haiku agent) before posting.
8. Post a brief review comment with `gh`:
   - No emojis.
   - Link each issue with full SHA and a line range.

## False positives to avoid

- Pre-existing issues or code outside the PR changes.
- Things that look like bugs but are not.
- Pedantic nitpicks or stylistic issues not called out in CLAUDE.md.
- Issues linters, typecheckers, or CI would catch (imports, formatting, type errors).
- General quality issues unless explicitly required by CLAUDE.md.
- Issues explicitly silenced in the code (lint ignore comments).
- Intentional behavior changes that match the PR goal.

## Notes

- Do not run builds, tests, or typechecks.
- Use `gh` for GitHub interactions.
- Make a todo list first.
- Cite and link each issue.

## Comment format

When issues remain:

```
### Code review

Found N issues:

1. <brief description> (CLAUDE.md says "<...>" or bug rationale)

<https://github.com/owner/repo/blob/<full-sha>/path/file.ext#Lx-Ly>

2. ...

Generated with [Claude Code](https://claude.ai/code)

<sub>- If this code review was useful, please react with +1. Otherwise, react with -1.</sub>
```

If no issues remain after filtering, do not comment. If asked to comment anyway, use:

```
### Code review

No issues found. Checked for bugs and CLAUDE.md compliance.

Generated with [Claude Code](https://claude.ai/code)
```

## Link format requirements

- Use the full git SHA.
- Use `#Lstart-Lend` with at least one line of context.
- Use the repo name of the PR being reviewed.
