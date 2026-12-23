---
name: branch-sync
description: todo-fx 里 dev 合进 main 的做法：文档阶段与阶段 0 结束时，Hubery 都选了本地快进 main 到 dev 再推送，而不是开 PR
metadata:
  node_type: memory
  type: project
  originSessionId: 6fa0999c-f684-4535-ab47-68595d5bd730
  modified: 2026-09-24T03:22:04.756Z
---

> 迁移说明（2026-10-31）：本记录保留原经验、来源会话与历史时间；具体版本、分支、完成状态和旧工具能力先按现行 AGENTS.md、项目进度文档与 Git 核实。历史授权不自动成为新任务的合并、推送、发布或浏览器操作授权。

2026-09-23 文档阶段，Hubery 两次说「先提交，同步分支，推送」，做法是：`git fetch` → 确认 origin/main 与 origin/dev 都是本地 dev 的祖先 →
把 main 快进到 dev → `git push origin dev main`。

2026-09-24 阶段 0（第一个代码阶段）结束、CI 全绿后，问他「开 PR 还是本地合并」，他选了**「本地合并，然后推送」**：
`git checkout main && git pull --ff-only && git merge --ff-only dev` → 跑全量测试 → `git push origin main` → 切回 dev。dev 是长期开发分支，合并后保留。

**Why:** `.docs/tech-stack.md` 第八节写的分支策略是「dev 开发 → PR → main，merge commit」，但 Hubery 在代码阶段也选了本地快进，
说明他目前更倾向这种轻量做法；每次都先让 CI 在 dev 上跑绿再合。

**How to apply:** 阶段结束要合进 main 时，仍先问一句（tech-stack 与实际做法不一致，不要自作主张）；他说「同步分支」「本地合并」时按上面的快进流程走，
合并前确认 main 是 dev 的祖先（`git merge-base --is-ancestor main dev`），合并后在 main 上跑一遍全量测试再推送。
