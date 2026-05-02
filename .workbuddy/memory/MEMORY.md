# 项目长期记忆

> 项目：Home — 双人联机养成游戏
> 最后更新：2026-05-01

## 项目基本信息

- **项目路径**：`D:\game design\godot\4.6projects\home\`
- **引擎**：Godot 4.6，GDScript，2D，Forward Plus + D3D12
- **物理引擎**：Jolt Physics
- **联机方案**：局域网 ENet（Godot High-Level Multiplayer）
- **平台**：PC
- **Godot 本地文档**：`D:\game design\godot\godot笔记\godot-docs\`
  - 遇到 Godot 问题优先查本地文档，再查官方在线文档

## 游戏核心概念

两名玩家扮演父母，协作抚养孩子成长。孩子有五维属性（健康、情绪、智力、社交、创造力），经历婴儿→青年五个成长阶段。有父母分歧决策机制。

## 文档位置

- **设计文档 GDD**：`E:\AI\AI_obsidian\游戏-Home\DESIGN.md`
- **任务看板**：`E:\AI\AI_obsidian\游戏-Home\TASKS.md`
- **协作规范**：`E:\AI\AI_obsidian\游戏-Home\COLLABORATION.md`
- **工作记忆**：`D:\game design\godot\4.6projects\home\.workbuddy\memory\`

## 偏好与约定

- 脚本语言：GDScript（不用 C#，虽然项目有 dotnet 配置）
- git commit 格式：`[库库] 类型: 描述`
- 分支策略：`main` → `dev` → 功能/修复/ai 分支
- 永远用 `git revert`，不用 `git reset --hard`
- 修改文件前先列计划，等澜浩确认

## 当前进度

- **阶段**：规划讨论中，尚未开始编码
- **当前里程碑**：M0（基础框架）待启动
- **git 状态**：仓库存在但无 commit，待初始化
