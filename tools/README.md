# 思考工具（模板库）

本目录放**可复用的行业常见工具**：Markdown 模板与清单，用于**约束问题空间、加快想清楚**。  
与 [`../framework/standard-software-development-workflow.md`](../framework/standard-software-development-workflow.md) 中的**阶段 0～4**配合使用。

---

## 和五阶段怎么对应

| 阶段 | 典型工具（本目录） |
|------|-------------------|
| 0 立项与范围 | [Lean Canvas](templates/lean-canvas.md)、[产品简报一页纸](templates/product-brief-one-pager.md)、[PRD 轻量版](templates/prd-lite.md)、MoSCoW（写在 PRD/简报里即可） |
| 1 领域与数据 | 词汇表 / 实体表（可用项目领域文档代填） |
| 2 架构与契约 | [ADR](templates/adr-template.md)、[RFC 轻量](templates/rfc-lite.md)、C4（图在外部工具画） |
| 3 体验与界面 | [用户故事地图提纲](templates/user-story-map-outline.md)、[Job Story 批处理](templates/job-stories-batch.md) |
| 0～3 贯穿 | [机会树](templates/opportunity-solution-tree.md) |
| 4 质量与运维 | [NFR 清单](templates/nfr-checklist.md) |

选用顺序与时间盒：见 [HOW-TO-USE.md](./HOW-TO-USE.md)。

---

## 工具索引（业内常见、可查证来源）

| 工具 | 解决什么问题 | 进一步了解（关键词） |
|------|--------------|----------------------|
| **PRD** | 做什么、不做什么、怎么验收 | 各厂模板不同，核心是问题、范围、成功标准 |
| **产品简报 / Working Backwards** | 用「上线那天怎么说」倒逼范围 | Amazon Working Backwards、PR/FAQ |
| **Lean Canvas** | 商业模式与假设 | Ash Maurya |
| **Job Stories** | 情境 + 动机 + 预期 | Intercom |
| **User Story Mapping** | 旅程 + 版本切片 | Jeff Patton |
| **Opportunity Solution Tree** | 结果 → 机会 → 方案 → 实验 | Teresa Torres |
| **ADR** | 技术取舍记录 | Michael Nygard |
| **RFC** | 工程变更评审 | IETF、各厂 Engineering RFC |
| **C4** | 分层架构图 | Simon Brown |
| **NFR 清单** | 非功能不遗漏 | ISO 质量特性 |

---

## 模板列表

| 文件 | 用途 |
|------|------|
| [templates/prd-lite.md](templates/prd-lite.md) | 轻量 PRD |
| [templates/product-brief-one-pager.md](templates/product-brief-one-pager.md) | 一页简报 |
| [templates/lean-canvas.md](templates/lean-canvas.md) | Lean Canvas |
| [templates/job-stories-batch.md](templates/job-stories-batch.md) | Job Stories |
| [templates/user-story-map-outline.md](templates/user-story-map-outline.md) | 故事地图 |
| [templates/opportunity-solution-tree.md](templates/opportunity-solution-tree.md) | 机会树 |
| [templates/adr-template.md](templates/adr-template.md) | ADR |
| [templates/rfc-lite.md](templates/rfc-lite.md) | RFC 轻量 |
| [templates/nfr-checklist.md](templates/nfr-checklist.md) | NFR 勾选 |
