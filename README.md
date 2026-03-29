# 标准软件开发方法论包（五阶段 + 思考工具）

**与具体应用仓库分离**：只包含「阶段 0～4 流程正文」与「行业常见思考模板」。  
任意产品 / 实验项目通过 ** submodule / 子树 / 本地同级目录 / GitHub 链接** 引用即可。

---

## 在线引用（GitHub）

| 用途 | URL |
|------|-----|
| 仓库首页 | [https://github.com/Kaine665/Standard-Software-Develop-Workflow](https://github.com/Kaine665/Standard-Software-Develop-Workflow) |
| 流程正文（Raw，适合脚本或单链） | [standard-software-development-workflow.md（raw）](https://raw.githubusercontent.com/Kaine665/Standard-Software-Develop-Workflow/main/framework/standard-software-development-workflow.md) |
| 工具索引 | [tools/README.md](https://github.com/Kaine665/Standard-Software-Develop-Workflow/blob/main/tools/README.md) |

克隆：`git clone https://github.com/Kaine665/Standard-Software-Develop-Workflow.git`  
首次推送说明见 **[PUBLISH.md](./PUBLISH.md)**。

---

## 目录结构

| 路径 | 内容 |
|------|------|
| [`framework/standard-software-development-workflow.md`](./framework/standard-software-development-workflow.md) | **五阶段**检查清单与产出物（正文） |
| [`tools/`](./tools/) | PRD / 机会树 / ADR / RFC / NFR 等 **Markdown 模板** + 选用说明 |
| [`SYNC.md`](./SYNC.md) | 与 ProjectPilot 源文件的同步关系、最近一次对齐的提交 |
| [`CONSUMERS.md`](./CONSUMERS.md) | 消费方（如 `little-gold-teacher`、`project-pilot`）如何引用 |

---

## 五阶段速览

| 阶段 | 名称 |
|------|------|
| 0 | 立项与范围 |
| 1 | 领域与数据 |
| 2 | 架构与契约 |
| 3 | 体验与界面 |
| 4 | 质量、发布与运维 |

完整任务与产出物列表见 **`framework/`** 下文件。

---

## 工具与阶段的对应

见 [`tools/README.md`](./tools/README.md) 中的对照表；选用顺序见 [`tools/HOW-TO-USE.md`](./tools/HOW-TO-USE.md)。

---

## 许可

文档以 **CC BY 4.0** 或你方仓库统一许可为准；若从 ProjectPilot 同步正文，请保留 `SYNC.md` 中的来源说明。
