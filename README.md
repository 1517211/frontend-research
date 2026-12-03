# 前端调研（frontend-research）

独立的前端技术调研与原型实验仓库（技术栈待定）。仓库参考 `plan_alpha` 的文档组织方式，采用“根目录做概念入口与目录索引，详细正文放在归属目录附近”的轻量结构，随时准备进入开发。

## 分支与开发约定

- 本地环境基线：Windows PowerShell + Node.js `24.14.0`（见 `.nvmrc`）。
- `main`：稳定基线分支，本机配置 `.git/hooks/post-commit` 在 `main` 提交后自动推送到 `origin/main`。
- `dev`：日常开发与调研默认分支，提交仅留在本地，完成后合并回 `main` 并手动执行 `git push origin main`。
- 本仓库不设本地门禁脚本、CI 门禁与单元测试验证，以轻量化调研与原型实测为主。

## 顶层目录

| 路径 | 角色 |
|---|---|
| `docs/standards/` | 开发、Git 协作与文档体系规范 |
| `docs/research/` | 前端技术调研报告、框架/方案对比与实验结论 |
| `docs/pages/` | 页面与交互原型的行为约定（与未来静态资源目录分离） |
| `docs/project/` | 待办、更新日志、设计方案（`specs/`）、评审报告（`reviews/`）与历史归档 |

> 随着调研推进与技术栈确定，可在根目录按需新增 `prototypes/`、`frontend/`、`src/` 等代码目录，并在同一变更中更新本表与归属 `README.md`。

## 文档导航

AI 协作与总规范：

- AI 助手统一指令入口：[`AGENTS.md`](./AGENTS.md)（`CLAUDE.md` 直接引用它）
- 工程规范总览：[`docs/standards/README.md`](./docs/standards/README.md)
- 开发与代码规范（含公开仓库安全红线）：[`docs/standards/development.md`](./docs/standards/development.md)
- Git 分支、提交与钩子规范：[`docs/standards/git-workflow.md`](./docs/standards/git-workflow.md)
- 文档体系与模板规范：[`docs/standards/documentation.md`](./docs/standards/documentation.md)

调研与页面：

- 前端调研专题清单：[`docs/research/README.md`](./docs/research/README.md)
- 页面与原型行为清单：[`docs/pages/README.md`](./docs/pages/README.md)

项目管理：

- 项目记录索引（待办、日志、方案、评审、归档）：[`docs/project/README.md`](./docs/project/README.md)
- 当前待办与技术债：[`docs/project/TODO.md`](./docs/project/TODO.md)
- 更新日志：[`docs/project/CHANGELOG.md`](./docs/project/CHANGELOG.md)

## 维护原则

- 本仓库为 **GitHub 公开仓库**：严禁提交密钥、`.env.local`、本地数据库、本机绝对路径或未脱敏私有数据。
- 同一事实只在一个归属文档中写正文，根目录只做概念入口与索引；移动或删除文档时同步更新全部引用，不留跳转桩。
- 完整协作与收尾规则以 [`AGENTS.md`](./AGENTS.md) 为准。
