# 工作流模式


## 顺序工作流

对于复杂任务，将操作拆分为清晰、按顺序执行的步骤。通常建议在 `SKILL.md` 的较前位置给 Claude 一个整体流程概览：

```markdown
Filling a PDF form involves these steps:

1. Analyze the form (run analyze_form.py)
2. Create field mapping (edit fields.json)
3. Validate mapping (run validate_fields.py)
4. Fill the form (run fill_form.py)
5. Verify output (run verify_output.py)
```

## 条件工作流

对于带分支逻辑的任务，引导 Claude 逐个经过关键决策点：

```markdown
1. Determine the modification type:
   **Creating new content?** → Follow "Creation workflow" below
   **Editing existing content?** → Follow "Editing workflow" below

2. Creation workflow: [steps]
3. Editing workflow: [steps]
```

