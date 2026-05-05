# 项目长期记忆

> 项目：Home — 双人联机养成游戏
> 最后更新：2026-05-02

## 项目基本信息

- **项目路径**：`D:\game design\godot\4.6projects\home\`
- **引擎**：Godot 4.6，GDScript，2D，Forward Plus + D3D12
- **物理引擎**：Jolt Physics
- **联机方案**：局域网 ENet（Godot High-Level Multiplayer）
- **平台**：PC
- **Godot 本地文档**：`D:\game design\godot\godot笔记\godot-docs\`
  - 遇到 Godot 问题优先查本地文档，再查官方在线文档

## 游戏核心概念

- **类型**：双人联机卡牌养成 + 欢乐肉鸽
- **时间结构**：3阶段 × 4月 × 3周 = **36回合**（目标60-90分钟/局）
- **回合机制**：职业牌抽3张 + 孩子牌抽2张 → 拖放到日程表 → 双人确认 → 结算
- **月末奖励**：三选一卡牌
- **卡牌流派**：消耗/虚无/战吼/亡语/Combo（逐步解锁）
- **成长阶段**：幼儿期 → 少年期 → 青年期
- **提前毕业**：属性达标后可选择跳过进入下一阶段
- **属性平衡**：阶段结算时属性清零 → 转化为卡牌/伙伴奖励

## 孩子五维属性

- ❤️ 健康：喂食、运动、就医
- 😰 压力：工作/娱乐比例，过高导致卡牌失效
- 🧠 智力：教育、阅读，决定评级通过率
- 👥 社交：外出、互动，吸引伙伴
- ✨ 创造力：玩耍、艺术，提高稀有卡概率

## 美术风格

- Low Poly + 手绘贴图
- 动森风 + 劣质游戏喜感
- 参考：《朋友收集》

## 当前进度

- **阶段**：M0 基础框架待启动
- **里程碑**：M0→M4 已规划
- **git 状态**：已初始化，有2次commit
- **文档**：DESIGN.md、TASKS.md、COLLABORATION.md 已重写，新增白板图

## 文档位置

- **设计文档 GDD**：`D:\game design\godot\4.6projects\home\docs\DESIGN.md`
- **任务看板**：`D:\game design\godot\4.6projects\home\docs\TASKS.md`
- **协作规范**：`D:\game design\godot\4.6projects\home\docs\COLLABORATION.md`
- **Obsidian 访问**：`E:\AI\AI_obsidian\游戏-Home\`（Junction Point → docs/）
- **工作记忆**：`D:\game design\godot\4.6projects\home\.workbuddy\memory\`

## 偏好与约定

- 脚本语言：GDScript（不用 C#，虽然项目有 dotnet 配置）
- git commit 格式：`[库库] 类型: 描述`
- 分支策略：`main` → `dev` → 功能/修复/ai 分支
- 永远用 `git revert`，不用 `git reset --hard`
- 修改文件前先列计划，等澜浩确认

## 当前进度

- **阶段**：M0 基础框架待启动
- **里程碑**：M0→M4 已规划
- **git 状态**：已初始化，有2次commit
- **文档**：DESIGN.md、TASKS.md、COLLABORATION.md 已重写，新增白板图

---

# 通用工作区规范（跨项目复用）

> 本章节记录可在任意工作区复用的工作方法，非 Home 项目专属。

## Obsidian 文档同步方案（方案二）

### 适用场景
将 Godot/游戏项目的文档目录同步到 Obsidian 库，实现：
- 项目文档纳入 Git 版本控制（放在项目 `docs/` 目录下）
- 同时可通过 Obsidian 侧直接阅读和编辑
- 两边操作同一份文件，无需额外同步机制

### 核心原理
使用 Windows **Junction Point（连接点）** 作为"透明别名"：
- 不是复制，不是同步，就是同一个文件夹的两个路径入口
- 一份文件，两个入口，同步问题不存在

### 标准步骤

1. **在项目根目录创建 `docs/` 目录**
   ```powershell
   New-Item -ItemType Directory -Path "项目根目录\docs" -Force
   ```

2. **在 Obsidian 库根目录创建 Junction Point**
   ```powershell
   # 命名规范：中文项目名 或 项目英文名（与 Obsidian Vault 约定一致）
   New-Item -ItemType Junction -Path "E:\AI\AI_obsidian\项目名" -Target "项目根目录\docs" -Force
   ```
   - **不需要管理员权限**（这是 Junction 相比 Symbolic Link 的优势）
   - 注意 Junction 路径和 Target 路径的顺序

3. **验证连接**
   ```powershell
   # 查看是否为 Junction
   Get-Item "E:\AI\AI_obsidian\项目名" | Select-Object LinkType, Target
   # 应该显示 LinkType = Junction，Target = 项目根目录\docs
   ```

4. **推荐安装 Link Shell Extension**
   - 地址：https://schinagl.priv.at/nt/hardlinkshellextension/linkshellextension.html
   - 安装后在 Junction Point 上显示🔗图标，避免与普通文件夹混淆

### 注意事项
- Obsidian 可能自动将英文文件名改为中文（如 `DESIGN.md` → `游戏设计文档 (GDD).md`）
  - 移动文件时使用实际文件名，或移动后统一重命名
- 如果删除了 `docs/` 源文件夹，Obsidian 侧也会失效（同一个嘛）
- Git 管理的是 `docs/` 目录，commit 时两个入口看到的变更一致
