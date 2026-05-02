# Hastur 连接器使用笔记

> 记录 Hastur Operation Plugin 的启动经验与操作方法，供后续开发参考。
> 插件路径：`D:\game design\godot\plugins\hastur-operation-plugin-main`

---

## 一、插件简介

Hastur Operation Plugin 是一个 Godot 编辑器插件 + 中继服务器，让 AI Coding Agent 能通过 HTTP API 远程执行 GDScript 代码，从而操控 Godot 编辑器。

**典型使用场景：** opencode / Claude 等 AI 助手，通过 API 自动操作 Godot 编辑器（创建节点、修改场景、执行脚本等）。

---

## 二、架构概览

```
Coding Agent ──HTTP──▶ Broker Server (Node.js)
                            │
                        TCP │
                            ▼
                   Godot 编辑器 (Hastur 插件)
```

| 组件 | 说明 |
|------|------|
| **Broker Server** | Node.js 中继服务器，提供 HTTP API，通过 TCP 转发给 Godot |
| **Hastur 插件** | 运行在 Godot 编辑器内的插件，接收 TCP 指令并执行 GDScript |
| **Coding Agent** | 调用 HTTP API 的 AI 助手（如 opencode、Claude） |

---

## 三、启动 Broker Server（踩坑记录）

### ✅ 正确步骤

```bash
# 1. 进入 broker-server 目录
cd "D:\game design\godot\plugins\hastur-operation-plugin-main\broker-server"

# 2. 安装依赖（首次或 node_modules 不完整时必须）
npm install

# 3. 启动服务（dev 模式，带默认 token）
npm run dev
```

启动成功输出：
```
> hastur-broker-server@0.1.0 dev
> tsx src/index.ts --auth-token 995e7c...

TCP server listening on localhost:5301
HTTP server listening on localhost:5302
```

### ⚠️ 踩过的坑

| 问题 | 原因 | 解决方法 |
|------|------|----------|
| `tsx 不是内部或外部命令` | Windows 下 npm scripts 找不到 tsx | 先执行 `npm install` 补全依赖 |
| `node_modules` 存在但 tsx 不在 `.bin/` 里 | 依赖安装不完整 | 删除 `node_modules` 重新 `npm install` |
| 后台启动后无法检测状态 | `&` 后台模式输出不可见 | 先用前台模式确认启动成功，再用 health 接口验证 |

### 🔑 默认 Auth Token

`npm run dev` 使用的默认 token（在 `package.json` 的 `dev` 脚本里写死了）：
```
995e7c3f6fabc40a1bcd8a6f94dcad0106959c26c5827d2d3b261e1969109bd7
```

也可自定义：
```bash
npx tsx src/index.ts --http-port 8080 --tcp-port 8081 --auth-token your-secret-token
```

---

## 四、Godot 插件安装与连接

### 安装步骤

1. 将 `addons/hasturoperationgd/` 文件夹**拷贝**到 Godot 项目的 `addons/` 目录下
2. 在 Godot 编辑器中打开项目 → **项目 → 项目设置 → 插件**
3. 找到 **Hastur Operation GD** 并启用

### 连接配置

插件启动后会自动连接 Broker Server（默认地址 `localhost:5301`）。

可在 **项目设置 → Hastur Operation GD** 中修改连接参数：
- TCP 服务器地址
- TCP 端口（默认 5301）
- 编辑器实例名称（用于 API 中识别）

### 连接状态确认

- 连接成功：Godot 编辑器 Dock 面板显示 **绿色状态**
- 连接失败：检查 Broker Server 是否正在运行

---

## 五、API 使用方法

### 接口总览

| 接口 | 方法 | 认证 | 说明 |
|------|------|------|------|
| `/api/health` | GET | 无需 | 健康检查 |
| `/api/executors` | GET | 需要 | 列出已连接的 Godot 实例 |
| `/api/execute` | POST | 需要 | 执行 GDScript 代码 |

> 默认 Base URL：`http://localhost:5302`

---

### 1. 健康检查（无需 token）

```bash
curl http://localhost:5302/api/health
```

响应示例：
```json
{
  "success": true,
  "data": {
    "status": "ok",
    "tcp_port": 5301,
    "http_port": 5302,
    "executors_connected": 1
  }
}
```

---

### 2. 查看已连接的 Godot 实例

```bash
curl -H "Authorization: Bearer 995e7c3f6fabc40a1bcd8a6f94dcad0106959c26c5827d2d3b261e1969109bd7" ^
http://localhost:5302/api/executors
```

---

### 3. 执行 GDScript 代码

```bash
curl -X POST ^
  -H "Authorization: Bearer 995e7c3f6fabc40a1bcd8a6f94dcad0106959c26c5827d2d3b261e1969109bd7" ^
  -H "Content-Type: application/json" ^
  -d "{\"code\": \"print('hello from Hastur!')\", \"project_name\": \"home\"}" ^
  http://localhost:5302/api/execute
```

#### 请求体字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `code` | string | **必填**，要执行的 GDScript 代码 |
| `executor_id` | string | 精确匹配执行器 ID（三选一） |
| `project_name` | string | 按项目名模糊匹配（三选一） |
| `project_path` | string | 按项目路径模糊匹配（三选一） |

> 三个定位字段任选其一即可，用于指定目标编辑器。

#### 响应示例

```json
{
  "success": true,
  "data": {
    "request_id": "uuid",
    "compile_success": true,
    "compile_error": "",
    "run_success": true,
    "run_error": "",
    "outputs": [["key", "value"]]
  }
}
```

---

## 六、GDScript 执行模式

### 代码片段模式（默认）

当代码中**不含 `extends`** 时，自动包装为 `@tool extends RefCounted` 类，并注入 `executeContext` 变量：

```gdscript
# 无需写 extends，直接写逻辑
var tree = Engine.get_main_loop() as SceneTree
var scene = tree.edited_scene_root
executeContext.output("scene_name", scene.name)
executeContext.output("child_count", str(scene.get_child_count()))
```

### 完整类模式

当代码中**包含 `extends`** 时，需自行定义 `func execute(executeContext):`：

```gdscript
extends Node

func execute(executeContext):
    var root = get_tree().root
    executeContext.output("viewport_size", str(root.get_visible_rect().size))
```

---

## 七、快速参考

```bash
# 启动 Broker Server
cd "D:\game design\godot\plugins\hastur-operation-plugin-main\broker-server"
npm install   # 首次或依赖不完整时
npm run dev   # 启动（前台，可观察日志）

# 健康检查
curl http://localhost:5302/api/health

# Token（默认）
# 995e7c3f6fabc40a1bcd8a6f94dcad0106959c26c5827d2d3b261e1969109bd7

# 插件安装：拷贝 addons/hasturoperationgd/ → 项目 addons/ → 启用插件
```

---

## 八、安全提醒

- ⚠️ **切勿将 Broker Server 暴露至公网**，默认绑定 `localhost` 保持不变
- ⚠️ **妥善保管 Auth Token**，它等同于密码
- ⚠️ 插件会在编辑器中执行**任意代码**，确保 Coding Agent 来源可信

---

*最后更新：2026-05-01*
*插件版本：0.1.0，Godot 4.6+ 测试通过*
