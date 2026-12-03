# Git 分支、提交与钩子规范

本仓库参考 `plan_alpha` 的 Git 纪律，并结合当前公开仓库的调研开发场景采用 `main + dev` 双主干配合短期主题分支模式。

## 1. 分支模型

| 分支 | 定位 | 推送策略 |
|---|---|---|
| `main` | 稳定基线分支，只接受已确认可公开的变更 | 本机配置 `.git/hooks/post-commit`，提交后自动 `git push origin main` |
| `dev` | 日常开发与调研集成分支（默认工作分支） | 提交仅保留在本地，不自动推送；需要同步远程时手动 `git push -u origin dev` |
| `research/<topic>` | 单项前端调研或对比实验分支（可选，适合并行探索） | 本地按需推送；完成后合入 `dev` 或 `main` |
| `feat/<topic>` / `fix/<topic>` / `docs/<topic>` | 独立功能、缺陷修复或较大文档重构分支（可选） | 本地按需推送；完成后合入 `dev` 或 `main` |

## 2. 日常工作流

### 在 `dev` 上开发与调研

```powershell
# 确认当前在 dev 分支且工作区干净
git status -sb

# 提交变更（不会触发自动 push）
git add <files>
git commit -m "feat(research): add virtual scroll demo"
```

### 将已完成的工作合并回 `main` 并发布

```powershell
# 1. 切回 main 并合并 dev
git checkout main
git merge dev

# 2. 重要：git merge 不会触发 post-commit 钩子，必须显式推送
git push origin main

# 3. 切回 dev 继续后续工作
git checkout dev
```

### 并行开发与 Worktree

- 需要同时推进互不干扰的两项实验时，使用 `git worktree add` 隔离工作目录。
- 清理 worktree 或删除分支前，必须先确认：
  1. 目标 worktree 工作区干净、无未提交改动；
  2. 分支上的有效提交已合入 `main` 或 `dev`。
- 禁止用强制清理或 `git branch -D` 静默丢弃未合并提交（除非用户明确要求放弃该实验分支）。

## 3. 提交信息规范

沿用 Conventional Commits 风格，格式为 `<type>(<scope>): <summary>`：

| Type | 用途 |
|---|---|
| `feat` | 新增原型、功能或调研主题 |
| `fix` | 修复代码或配置缺陷 |
| `docs` | 仅文档、规范、调研记录、TODO/CHANGELOG 更新 |
| `refactor` | 不改变外部行为的结构重构 |
| `chore` | 工程配置、依赖或目录维护 |
| `perf` | 性能优化与基准改进 |

要求：

- 每次提交聚焦一个清晰目标，不把无关的脏文件一起暂存提交。
- 不要在共享或已推送分支上使用 `--force` 改写历史。

## 4. `post-commit` 钩子说明

- 钩子文件位于未跟踪的 `.git/hooks/post-commit`（LF 行尾），内容与 `plan_alpha` 一致：
  - 当前 `HEAD` 为 `main` 时，提交成功后自动执行 `git push origin main`；推送失败时保留本地提交并输出错误提示。
  - 当前 `HEAD` 不是 `main`（例如 `dev`、`feat/*`、`research/*`）或处于 detached HEAD 时，静默退出 `0`，不推送。
- 若使用 `git worktree`，默认复用主仓库的 `.git/hooks`；无需在 worktree 重复安装。
- 若在新机器克隆本仓库并希望启用自动推送，将下方脚本写入 `.git/hooks/post-commit`（注意保持 LF 行尾）：

```bash
#!/usr/bin/env bash
set -euo pipefail

branch_name="$(git symbolic-ref --quiet --short HEAD 2>/dev/null || true)"
if [[ "$branch_name" != "main" ]]; then
  exit 0
fi

if ! git push origin main; then
  echo "post-commit: automatic push to origin/main failed; the local commit was kept." >&2
  exit 1
fi
```

## 5. 公开仓库提交前自查

推送到 `origin`（Public）前人工确认：

- [ ] `git status` 与 `git diff --cached` 中不包含密钥、`.env`、个人路径、未脱敏数据或临时调试产物。
- [ ] 相关归属文档、`TODO.md`、`CHANGELOG.md` 已同步更新。
