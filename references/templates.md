# 知识库条目模板

根据访谈结果（Q4 文件类型、Q5 双向链接、Q6 标签、Q14 模板化），从下方选取合适的模板生成到 `templates/` 目录，并在新建条目时套用。所有模板均含可选 `frontmatter`，字段可按领域增删。

> 通用约定：
> - frontmatter 用 `---` 包裹，YAML 格式。
> - `tags` 为横向维度（状态/优先级/主题），与文件夹主分类互补。
> - 双向链接启用时，用 `[[页面名]]` 互链；MOC 中用 `- [[页面名]]` 列表。

---

## 模板 A · 通用笔记（Markdown 文本 / 随手记）

```markdown
---
title: 条目标题
type: note
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [主题, 状态/进行中]
---

# 条目标题

## 摘要
一句话说明本文价值。

## 内容
- 要点 1
- 要点 2

## 关联
- [[相关页面]]

## 来源
- 链接或出处
```

---

## 模板 B · 文档 / 交付物（Office / PDF / 报告）

```markdown
---
title: 文档标题
type: doc
created: YYYY-MM-DD
updated: YYYY-MM-DD
owner: 负责人
status: draft | review | published
tags: [项目, 文档类型]
---

# 文档标题

## 背景与目标
## 适用范围
## 正文
## 结论 / 下一步
## 附录
```

---

## 模板 C · 代码 / 技术片段

```markdown
---
title: 功能/组件名
type: code
created: YYYY-MM-DD
language: 语言
tags: [技术栈, 模块]
---

# 功能/组件名

## 用途
## 代码片段
```语言
// code here
```
## 用法与注意事项
## 相关
- [[依赖页面]]
```

---

## 模板 D · 项目归档

```markdown
---
title: 项目名称
type: project
created: YYYY-MM-DD
updated: YYYY-MM-DD
status: active | archived
tags: [客户/领域, 阶段]
---

# 项目名称

## 目标
## 时间线
## 关键产物
- 链接到 docs/、code/、assets/
## 经验沉淀
## 相关项目
- [[其他项目]]
```

---

## 模板 E · 学习路径 / 检查单（编号命名）

适用 Q9=编号前缀 或 学习类知识库。

```markdown
---
title: L0-1 课程标题
type: course
phase: Phase 0
course_id: L0-1
status: todo | doing | done
tags: [学习路径, 主题]
---

# L0-1 课程标题

> 合法授权声明：本任务仅在获得书面授权范围内执行。

## 目标
## 任务卡
- [ ] 步骤 1
- [ ] 步骤 2
## 笔记
## 参考
```

---

## MOC（内容地图）模板

适用 Q10=自动/部分 生成索引页。

```markdown
# 🗺️ 内容地图 · <分类名>

> 本页由知识库自动维护，列出该分类下所有条目。

## 条目索引
- [[条目1]] — 一句话说明
- [[条目2]] — 一句话说明

## 子分类
- [子分类A](./A/)
```
