# 消费方如何引用本包

## 推荐目录布局（本地）

与 `little-gold-teacher` **同级**（例如在 `02-Experiments/` 下）：

```
02-Experiments/
  software-dev-methodology/     ← 本包（可单独 git 推送 GitHub）
  little-gold-teacher/
    gold-teacher/
```

## little-gold-teacher / Gold Teacher

- **相对路径**（从 `gold-teacher/README.md`）：`../../software-dev-methodology/`（先到 `little-gold-teacher` 的父目录 `02-Experiments`）  
- **相对路径**（从 `gold-teacher/docs/` 下某文件）：`../../../software-dev-methodology/`  
- **相对路径**（从 `gold-teacher/docs/standard-software-development/`）：`../../../../software-dev-methodology/`  
- **相对路径**（从 `gold-teacher/docs/standard-software-development/gold-teacher/`）：`../../../../../software-dev-methodology/`  
- 项目内只保留 **落地页**（各阶段链到本仓库文档）与 **DIVERGENCE**（项目与通用框架的差异），不复制 `framework/` 全文。

## project-pilot

- 在 `develop-static/docs/` 使用 **`methodology-package-reference.md`** 指向本包（本地路径 + 可选 GitHub Raw URL）。  
- 是否删除或保留 PP 内同名 `standard-software-development-workflow.md` 由团队决定：保留则作为编辑源并定期同步到本包；删除则仅以本包或 Raw 链接为准。

## 仅使用 GitHub（无本地同级目录）

在任意 Markdown 中写死 Raw 链接，例如：

```markdown
[标准软件开发流程](https://raw.githubusercontent.com/Kaine665/Standard-Software-Develop-Workflow/main/framework/standard-software-development-workflow.md)
```

仓库首页：<https://github.com/Kaine665/Standard-Software-Develop-Workflow>

注意：Raw 为纯文本，无 GitHub 渲染导航；适合「单一真源」引用。

## Git Submodule（可选）

在应用仓库根目录：

```bash
git submodule add https://github.com/Kaine665/Standard-Software-Develop-Workflow.git docs/methodology
```

随后应用内链接改为 `docs/methodology/framework/...`。
