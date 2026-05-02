# 项目文档索引

> 本文件供所有 AI 工具和协作者快速定位项目文档。
> 最后更新：2026-05-02

## 文档位置变更说明

> 2026-05-02：文档已从 `E:\AI\AI_obsidian\游戏-Home\` 迁移至 Godot 项目 `docs/` 目录。
> Obsidian 侧通过 Junction Point（`E:\AI\AI_obsidian\游戏-Home\`）指回 `docs/`，两边都能访问同一份文件。

---

## 项目文档位置（当前）

**主目录：** `D:\game design\godot\4.6projects\home\docs\`

| 文件 | 路径 | 内容 |
|------|------|------|
| 游戏设计文档 (GDD) | `D:\game design\godot\4.6projects\home\docs\DESIGN.md` | 游戏概念、玩法、系统设计、场景规划、联机架构、里程碑 |
| 开发任务看板 | `D:\game design\godot\4.6projects\home\docs\TASKS.md` | M0-M4 全部任务，含状态追踪 |
| 协作规范 | `D:\game design\godot\4.6projects\home\docs\COLLABORATION.md` | Git 分支策略、Commit 规范、回退方案 |

**Obsidian 访问路径（Junction Point）：**
`E:\AI\AI_obsidian\游戏-Home\` → 指向 `D:\game design\godot\4.6projects\home\docs\`

---

## AI 工作记忆位置

| 文件 | 路径 | 内容 |
|------|------|------|
| 长期记忆 | `D:\game design\godot\4.6projects\home\.workbuddy\memory\MEMORY.md` | 项目约定、偏好、当前进度 |
| 每日日志 | `D:\game design\godot\4.6projects\home\.workbuddy\memory\YYYY-MM-DD.md` | 按日期记录的工作日志 |

---

## Godot 项目位置

**项目根目录：** `D:\game design\godot\4.6projects\home\`

---

## 给所有 AI 的协作须知

1. **开工前**：先读 `MEMORY.md` 和最新日志，再读 `docs/TASKS.md` 了解当前进度
2. **操作代码时**：在自己的分支上操作（`ai/xxx` 或 `ai-{工具名}/xxx`），不要直接改 `main` 或 `dev`
3. **完工后**：更新 `docs/TASKS.md` 状态，记录工作日志
4. **回退**：用 `git revert`，不要用 `git reset --hard`
5. **Commit 格式**：`[工具名] 类型: 简短描述`，例如 `[claude] feat: 添加孩子属性系统`
6. **文档更新**：项目文档在 `docs/` 目录，修改后 Obsidian 侧会自动同步（通过 Junction Point）
