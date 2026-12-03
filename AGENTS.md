# Frontend Research Agent Instructions

本文件是仓库内所有 AI 助手（Antigravity、Codex、Claude Code 等）的统一操作入口。`CLAUDE.md` 仅引用本文件，规范正文只在这里和各归属文档维护。

## Scope and source of truth

- 本仓库为独立的公开前端调研与原型开发仓库（GitHub：`1517211/frontend-research`，**Public**），技术栈目前待定。
- 正式确定或引入前端框架、构建工具、样式体系或目录布局前，先在 `docs/project/specs/` 落一份方案文档明确选型、边界与目标，并在落地时同步更新 `README.md` 与相关归属文档。
- 按任务相关性应用规则：低风险的错别字修正或单文档微调不需要通读整个仓库。
- 未来同时存在前端、原型或辅助脚本/后端时，保持职责边界清晰：前端只负责 UI、交互与客户端状态，业务逻辑、数据持久化或代理脚本独立分层。

## Read the minimum useful context

- 改动前先读取决定目标行为的归属文档与源码；使用根目录 [`README.md`](./README.md) 和各子目录 `README.md` 做导航索引，不要盲目全仓通读。
- 涉及工程规范、代码质量与公开仓库安全红线，读 [`docs/standards/development.md`](./docs/standards/development.md)。
- 涉及 Git 分支、提交信息、worktree 与推送钩子，读 [`docs/standards/git-workflow.md`](./docs/standards/git-workflow.md)。
- 涉及文档归属、命名模板与归档规则，读 [`docs/standards/documentation.md`](./docs/standards/documentation.md)。
- 涉及调研主题结论或选型对照，读 [`docs/research/README.md`](./docs/research/README.md) 及对应调研报告。
- 涉及页面或交互原型行为，读 [`docs/pages/README.md`](./docs/pages/README.md) 及对应 `docs/pages/<page>.md`；页面行为文档放在 `docs/pages/`，不放进未来静态托管的页面目录。
- 涉及项目优先级、阻塞项或决策历史，读 [`docs/project/TODO.md`](./docs/project/TODO.md)；仅在追溯历史决策时才读 `docs/project/history/`。

## Implementation and safety boundaries

- 严守任务范围与既有行为。**本仓库为公开仓库**：严禁提交密钥、Token、Cookie、本机绝对路径、私有环境配置、未脱敏的业务/个人数据或本地数据库；本地私有配置一律放在未跟踪的 `.env.local`。
- **禁止引入本地门禁、CI 门禁与单元测试验证**（用户明确决定）：不要为本仓库新增 `check:*` 门禁脚本、自动化文档/代码检查脚本、GitHub Actions 门禁或单元测试套件；验证以直接运行原型、浏览器实看和人工核对为主。
- 涉及外部写操作（创建/删除远程仓库、强制推送、外部发布、修改凭据或不可逆删除）前必须先经用户明确确认。
- 引入外部依赖前评估必要性，避免为简单调研或单页原型引入过重依赖栈。

## Git, branches and worktrees

- `main` 为稳定基线分支。本机安装未跟踪的 `.git/hooks/post-commit`：**仅在 `main` 分支提交时自动执行 `git push origin main`**；在 `dev` 或其他分支提交不会自动推送。
- 日常开发与调研实验默认在 `dev` 分支或按主题切出的分支（`research/<topic>`、`feat/<topic>`、`fix/<topic>`）进行；完成后合并回 `main`。
- `git merge` 不会触发 `post-commit` 钩子，将 `dev` 或主题分支合并回 `main` 后需显式执行 `git push origin main`。
- 清理分支或 worktree 前，先确认工作区干净且提交已合入目标分支；不要使用强制删除或 `git branch -D` 丢弃未合并工作。
- 不暂存、不提交与当前任务无关的既有变更；若工作区存在无关脏文件，在最终汇报中如实说明。
- 完整分支、提交与合并规则见 [`docs/standards/git-workflow.md`](./docs/standards/git-workflow.md)。

## Documentation and finalization

- 只要改动影响目录职责、工程规范、技术栈、环境变量、调研结论或页面行为，在同一变更中同步更新对应归属文档。
- 每个事实只在一个归属文档里写正文，其他地方只写一句话和相对链接；根目录文档只做入口与索引。
- 移动、重命名或删除文档时，在同一次改动中更新全部引用，不留跳转桩文档。
- 仅在 [`docs/project/TODO.md`](./docs/project/TODO.md) 记录与任务相关的未完成待办与技术债；重要新增、变更、修复与移除写入 [`docs/project/CHANGELOG.md`](./docs/project/CHANGELOG.md)。
- 新设计、选型与开发方案放 `docs/project/specs/`（`YYYY-MM-DD-<topic>.md`，开头带 `日期：` 与 `状态：`）；评审与问题排查报告放 `docs/project/reviews/`（`YYYY-MM-DD-<topic>.md`）；前端专题调研报告放 `docs/research/` 并在 `docs/research/README.md` 登记。
- 最终汇报保持简洁，如实披露未决问题或脏工作区。

## Tooling

- 本地开发基线：Windows PowerShell + Node.js `24.14.0`（与 `.nvmrc` 一致）。
- 不要专门检查或汇报 CRLF/LF 行尾差异；Git 通过 `core.autocrlf` 与 `core.safecrlf=false` 自动规范化提交行尾（但写入 `.git/hooks/*` 等 shell 钩子脚本时必须显式使用 LF）。
