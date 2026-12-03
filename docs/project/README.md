# 项目记录

`docs/project/` 放项目管理记录、设计方案和评审报告。当前规范与调研结论以各归属目录的 README 和正文为准；这里的方案和评审记录反映当时的决策上下文。

## 项目管理

| 文档 | 内容 |
|---|---|
| [`TODO.md`](./TODO.md) | 当前待办、阻塞项、长期技术债与“已评估、决定不做”；已完成项移入归档 |
| [`CHANGELOG.md`](./CHANGELOG.md) | 近三个月的重要新增、变更、修复、安全与移除记录 |
| [`history/TODO-archive.md`](./history/TODO-archive.md) | 已完成的 TODO 与历史任务归档 |
| [`history/CHANGELOG-archive.md`](./history/CHANGELOG-archive.md) | 更早的 CHANGELOG 条目归档 |

## 方案与评审目录

- [`specs/`](./specs/README.md)：功能设计、技术选型与整改方案。文件名以日期开头，例如 `2026-12-03-ui-stack-selection.md`；开头写 `日期：` 和一行 `状态：`，实现、取代或取消时更新这一行，正文保留当时的方案。
- [`reviews/`](./reviews/README.md)：代码评审、性能评测与问题排查报告，文件名以日期开头。
