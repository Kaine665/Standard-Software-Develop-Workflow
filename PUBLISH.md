# 发布到 GitHub

## 1. 在 GitHub 新建空仓库

远程仓库：**[Kaine665/Standard-Software-Develop-Workflow](https://github.com/Kaine665/Standard-Software-Develop-Workflow)**。新建空库时不要勾选自动添加 README（若本地已有完整目录）。

## 2. 本地首次推送

在本目录（`software-dev-methodology/`）执行：

```bash
git init
git add .
git commit -m "docs: initial methodology package (5 phases + tools)"
git branch -M main
git remote add origin https://github.com/Kaine665/Standard-Software-Develop-Workflow.git
git push -u origin main
```

## 3. 更新消费方链接

- 修改本包 [`README.md`](./README.md) 顶部的占位 URL。  
- 在 `little-gold-teacher`、`project-pilot` 的引用文档中，把「本地相对路径」旁补上一行 **GitHub / Raw** 链接（可选）。

## 4. 版本标签（可选）

```bash
git tag -a v0.1.0 -m "first public methodology package"
git push origin v0.1.0
```

消费方文档可引用固定 tag 的 Raw URL，减少 `main` 漂移。
