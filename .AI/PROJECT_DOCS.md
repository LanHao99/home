# 项目文档索引

> 本文件供所有 AI 工具和协作者快速定位项目文档。

## Obsidian 文档位置

**主目录：** `E:\AI\AI_obsidian\游戏-Home\`

| 文件 | 路径 | 内容 |
|------|------|------|
| 游戏设计文档 (GDD) | `E:\AI\AI_obsidian\游戏-Home\DESIGN.md` | 游戏概念、玩法、系统设计、场景规划、联机架构、里程碑 |
| 开发任务看板 | `E:\AI\AI_obsidian\游戏-Home\TASKS.md` | M0-M4 全部任务，含状态追踪 |
| 协作规范 | `E:\AI\AI_obsidian\游戏-Home\COLLABORATION.md` | Git 分支策略、Commit 规范、回退方案 |

## workbuddy 工作记忆位置

| 文件 | 路径 | 内容 |
|------|------|------|
| 长期记忆 | `D:\game design\godot\4.6projects\home\.workbuddy\memory\MEMORY.md` | 项目约定、偏好、当前进度 |
| 每日日志 | `D:\game design\godot\4.6projects\home\.workbuddy\memory\YYYY-MM-DD.md` | 按日期记录的工作日志 |

## Godot 项目位置

**项目根目录：** `D:\game design\godot\4.6projects\home\`

---

## 给所有 AI 的协作须知

1. **开工前**：先读 `MEMORY.md` 和最新日志，再读 `TASKS.md` 了解当前进度
2. **操作代码时**：在自己的分支上操作（`ai/xxx` 或 `ai-{工具名}/xxx`），不要直接改 `main` 或 `dev`
3. **完工后**：更新 `TASKS.md` 状态，记录工作日志
4. **回退**：用 `git revert`，不要用 `git reset --hard`
5. **Commit 格式**：`[工具名] 类型: 简短描述`，例如 `[claude] feat: 添加孩子属性系统`
6. 你应当将你的操作记录记入到Obsidian 文档，以便其他 AI 知晓