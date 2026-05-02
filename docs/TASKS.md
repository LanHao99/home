
> 最后更新：2026-05-01

#### **状态标记方法：**

```
## Basic
- [ ] to-do
- [/] incomplete
- [x] done
- [-] canceled
- [>] forwarded
- [<] scheduling

## Extras
- [?] question
- [!] important
- [*] star
- ["] quote
- [l] location
- [b] bookmark
- [i] information
- [S] savings
- [I] idea
- [p] pros
- [c] cons
- [f] fire
- [k] key
- [w] win
- [u] up
- [d] down
- [D] draft pull request
- [P] open pull request
- [M] merged pull request
```
---
##### 预览：
## Basic
- [ ] to-do
- [/] incomplete
- [x] done
- [-] canceled
- [>] forwarded
- [<] scheduling

## Extras
- [?] question
- [!] important
- [*] star
- ["] quote
- [l] location
- [b] bookmark
- [i] information
- [S] savings
- [I] idea
- [p] pros
- [c] cons
- [f] fire
- [k] key
- [w] win
- [u] up
- [d] down
- [D] draft pull request
- [P] open pull request
- [M] merged pull request

重新生成下面各个里程碑列表。
## M0 — 基础玩法

我们这是一个卡牌游戏，这一阶段的主要内容是测试玩法的可行性。

把游戏的主循环做出来，然后看看玩法是否成立。

这一阶段最终目标是生成一个可运行的单人操作双角色的版本。

## M1 — 联机跑通

这一阶段需要通过 godot自带的引擎实现连接功能，

## M2 — 游戏系统

这一阶段需要把卡牌系统做出来，需要有一个 unicard 系统，可以通过表格编辑来实时更改卡牌数值，方便后期调整，然后这一阶段需要调研网上的设计案例，他们是如何实现，比如一个牌可以增强其他牌的对应数值，然后卡牌的数值在更新之后动态显示的效果，这种卡牌游戏常见的数值变化底层是如何设计的？

这些了解之后，按照卡牌游戏的设计原则可以先制作一个草稿版本来测试游戏可玩性：每个卡牌上只打印描述，可以产生效果

然后除了卡牌之外，游戏的主要界面是日程表和家庭+儿童维度。把这些的基本数据结构做出来，让他们之间能实现数据交换。在这一阶段需要构建一个轻量的可拓展的框架


## M3 — 内容填充

这一阶段可以用某种方法进行分发，让玩家免费测试，通过群聊等方法，和我们进行密切交流反馈

先用 AI 制作卡面，后续再进行精细绘制

首先需要将联机方式替换为可以由其他玩家使用的方法

然后需要建立玩家的测试数据收集体系，进行统计分析

这一阶段完成之后，才能投稿比赛，所以 DDL 是 最近一场 game jam 结束的时间。

## M4 — 打磨上线

这阶段需要玩家测试，上线某个平台，让玩家付费游玩测试，

丰富内容，增加游戏模式，制作更低的游戏难度

联系发行商

## 变更日志

| 日期         | 内容                 |
| ---------- | ------------------ |
| 2026-05-01 | 初始创建，规划 M0-M4 所有任务 |
