# AGENTS.md

## 工作流

本仓库不走 arc 流程。

- 禁止运行 `arc worktree`、`arc diff`、`arc finish`、`arc land`。
- 提交信息不带 `Differential Revision` 等 arc trailer。
- 直接在 `main` 修改、提交，并 `git push origin main`。

远端仅 GitHub `origin`（`git@github.com:pop-template-designer/resources.git`），不推送 team5。
