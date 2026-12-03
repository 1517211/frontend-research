# 文档体系与维护规范

本仓库沿用 `plan_alpha` 的文档治理体系，核心目标是让人类和 AI 助手都能用最小阅读成本定位真相源。

## 1. 核心原则

- **单一真相源**：每个事实只在一个归属文档中写正文；其他地方只写一句话和相对 Markdown 链接，禁止复制粘贴同一段规则。
- **根目录做索引，正文就近存放**：根目录 `README.md` 只负责概念入口与顶层导航；各模块细节放在所属目录的 `README.md` 或专门文档里（页面行为文档除外，统一放在 `docs/pages/`，避免混入未来的静态资源目录）。
- **改路径必清引用**：移动、重命名或删除任何文档时，在同一变更内更新全仓库所有引用，不留重定向桩文件。
- **按需阅读**：修改代码或文档前先看目录 `README.md` 找到归属文档，再只读相关文档。

## 2. 文档归属表

| 路径 | 归属内容 | 维护时机 |
|---|---|---|
| `AGENTS.md` / `CLAUDE.md` | AI 助手总入口与操作边界（`CLAUDE.md` 只含 `@AGENTS.md`） | 协作规则、分支策略或核心流程变更时 |
| `README.md` | 仓库概念入口、分支约定、顶层目录表、文档总导航 | 新增/调整顶层目录或主入口时 |
| `docs/standards/*.md` | 仓库级开发、Git、文档规范 | 通用工程规则变化时 |
| `docs/research/*.md` | 前端技术调研报告、框架评测、方案对比与结论 | 新增或更新调研专题时（同步登记到 `docs/research/README.md`） |
| `docs/pages/*.md` | 各页面或交互原型的行为约定与状态边界 | 新增或调整页面/原型行为时（同步登记到 `docs/pages/README.md`） |
| `docs/project/TODO.md` | 当前未完成待办、阻塞项、长期技术债与“已评估、决定不做” | 产生、变更或关闭待办时（完成后移入 `history/TODO-archive.md`） |
| `docs/project/CHANGELOG.md` | 近三个月重要新增、变更、修复、安全与移除记录 | 重要改动合并或交付时（超三个月移入 `history/CHANGELOG-archive.md`） |
| `docs/project/specs/*.md` | 功能设计、技术选型与整改方案（日期前缀） | 立项设计、技术选型或重大改造前 |
| `docs/project/reviews/*.md` | 评审、性能评测、问题排查报告（日期前缀） | 完成专项评审、评测或根因排查后 |

## 3. 文档命名与模板

### 3.1 设计与开发方案（`docs/project/specs/`）

文件名格式：`YYYY-MM-DD-<topic>.md`（推荐小写英文短横线，如 `2026-12-03-ui-stack-selection.md`）。开头包含 `日期：` 与 `状态：`：

```markdown
# <方案标题>

日期：YYYY-MM-DD

状态：草案 / 评审中 / 已实现（YYYY-MM-DD） / 已取代（见链接） / 已取消

关联文档：

- [`相关文档`](相对路径)：一句话说明

## 1. 背景与问题
## 2. 目标与非目标（边界）
## 3. 候选方案与权衡
## 4. 选定方案与实施拆解
```

实现、被取代或取消时只更新“状态”一行，正文保留当时的决策上下文。

### 3.2 前端调研报告（`docs/research/`）

文件名格式：`<topic>.md` 或 `YYYY-MM-DD-<topic>.md`，并在 [`docs/research/README.md`](../research/README.md) 登记。推荐结构：

```markdown
# <调研主题>

日期：YYYY-MM-DD

状态：调研中 / 已有结论（YYYY-MM-DD） / 已过时

## 1. 调研背景与评估维度
## 2. 候选对象与测试环境
## 3. 对比结果与实测数据
## 4. 结论与采用建议
## 5. 参考资料与复现入口
```

### 3.3 评审与排查报告（`docs/project/reviews/`）

文件名格式：`YYYY-MM-DD-<topic>.md`，记录评审范围、复现条件、问题分级（P0/P1/P2/P3）与处置结论。

### 3.4 页面与原型行为文档（`docs/pages/`）

文件名格式：`<page-name>.md`，并在 [`docs/pages/README.md`](../pages/README.md) 登记。写清页面定位、核心交互路径、状态/数据边界与异常/空态行为。

## 4. 归档规则

- `TODO.md` 只保留未完成项和“已评估、决定不做”项；完成后在同一提交里移入 [`docs/project/history/TODO-archive.md`](../project/history/TODO-archive.md) 当日分区（新的在上），并在 [`docs/project/CHANGELOG.md`](../project/CHANGELOG.md) 记录重要变化。
- `CHANGELOG.md` 按月倒序分组（`## YYYY-MM`），月内按 `新增 / 变更 / 修复 / 安全 / 移除` 归类，每条一两句话并附归属文档链接；主文件只保留近三个月，更早条目迁入 [`docs/project/history/CHANGELOG-archive.md`](../project/history/CHANGELOG-archive.md)。
