+++
title = "OpenClaw 多 Agent 团队配置：用 Telegram 搭建多个 AI 员工协作"
date = 2026-12-24T00:50:00+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["技术", "AI 与数据"]
tags = ["OpenClaw", "多 Agent", "Telegram", "AI Agent"]
series = "AI 编程产品出海"
weight = 0

description = "用 OpenClaw 和多个 Telegram Bot 搭建 AI 团队。本文覆盖多 Agent 原理、Bot 创建、agents.list、channels 配置、bindings 路由、Agent 间通信、人格文件与五个常见踩坑。"
summary = "用 OpenClaw 和多个 Telegram Bot 搭建 AI 团队。本文覆盖多 Agent 原理、Bot 创建、agents.list、channels 配置、bindings 路由、Agent 间通信、人格文件与五个常见踩坑。"
keywords = ["OpenClaw", "多 Agent", "Telegram", "AI 团队", "Bot", "教程"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

单个 AI 助手只能陪你聊天；一套多 Agent 团队才能分工干活。借助 OpenClaw 的多 Agent 配置和 Telegram 的多 Bot，你可以在一个群里有「大总管」「开发助理」「内容助理」「运营增长」「法务」「财务」……每个角色都有独立的工作区、人设和记忆。

本文是 OpenClaw 系列的多 Agent 进阶篇，建议先完成 [OpenClaw 安装部署与 Telegram 接入](/post/2026/12/openclaw_deployment_telegram_guide/)。下面从原理讲起，再一步步完成 Bot 创建、多 Agent 配置、路由规则、人格文件和验证测试。

## 什么是 OpenClaw 多 Agent 团队

很多人第一次看到多 Agent，会下意识觉得"不就是一个 AI，换了几个头像吗？"

其实差距很大。

AI OPC 这套玩法，本质上是：

一个 OpenClaw 实例 + 多个 Telegram Bot + 多个独立 Agent + 多套独立工作区

最终形成一个真正能分工协作的 AI 团队。

在 Telegram 里，你会同时拥有多个独立 AI 助手，比如：

- 🌸 大总管小夏 — 统筹全局、调度团队、汇总结果

- 💻 开发助理 — 写代码、调试、部署、排查问题

- ✍️ 内容助理 — 写公众号、写落地页、写文案

- 📈 运营增长 — 社媒分发、目录站提交、增长实验

- ⚖️ 法务助理 — 隐私政策、条款、合规风险

- 💰 财务助理 — 成本核算、定价、预算和 ROI

- 📊 复盘助理 （可选）— 数据复盘、归因、优先级建议

- 🔎 SEO 助理 （可选）— 关键词、SERP、GEO/AEO 分析

- ✅ QA 助理 （可选）— 测试、验收、冒烟、回归

它们不是"一个 AI 假装很多人"。每个 Agent 都有自己的 workspace、 SOUL.md、 AGENTS.md、 memory 和职责边界。

所以开发助理记得的是代码、部署、报错；内容助理记得的是选题、文案、表达方式；运营助理记得的是增长动作、分发渠道、目录站。

这才是真正的多 Agent。

---

## 为什么用 Telegram 做多 Agent

Telegram 是目前做多 Agent 最顺手的入口，原因很直接：

- 建 Bot 快，拉群方便

- @ 机器人天然顺手

- 一个人可以同时管理多个 Bot

- 手机和桌面端都好用

- 体验最接近"公司群里 @ 同事干活"

如果再配一个大总管 Agent，还能做统一调度：你把需求丢给大总管，它去找 dev / content / ops 分头干活，最后把结果汇总回给你。

这就是 One Person Company 最有意思的地方——你一个人，但不是一个人在打仗。

---

## 最终效果长什么样

你最终会得到一套 Telegram AI 团队，比如：

- @your_main_bot — 大总管小夏

- @your_dev_bot — 开发助理

- @your_content_bot — 内容助理

- @your_ops_bot — 运营增长

- @your_law_bot — 法务助理

- @your_finance_bot — 财务助理

使用方式有两种：

- 方式 1：私聊单个 Agent

> 适合深度处理具体任务。例如私聊开发助理让它改代码、私聊内容助理让它写文章、私聊法务助理让它审合同。

![适合深度处理具体任务。例如私聊开发助理让它改代码、私](images/openclaw_multi_agent_telegram_team-01.webp 'CAPTION="none" STYLE="shadow"')

- 方式 2：拉进一个 Telegram 群统一协作

> 适合团队感更强的用法。在群里直接 @ 对应助理，让多个 Agent 围绕同一个项目协作，让大总管做任务分发和结果汇总。

![适合团队感更强的用法。在群里直接 @ 对应助理，让多](images/openclaw_multi_agent_telegram_team-02.webp 'CAPTION="none" STYLE="shadow"')

---

## 前置条件

开始之前，你需要准备好以下几项：

1. OpenClaw 已部署好 — 确保 Gateway 正常运行

1. 能正常使用 Telegram — 并且能创建 Bot

1. 准备多个 Bot Token — 有几个 Agent，就准备几个 Telegram Bot

1. 为每个 Agent 分开工作区 — 这是多 Agent 成立的基础

---

## 第一步：创建多个 Telegram Bot

这一步最简单，直接找 BotFather 操作。

操作流程， 每个 Agent 都走一遍：添加 N个 Agent，就执行 N 遍这个动作

1. 在 Telegram 搜索 @BotFather

![在 Telegram 搜索 @BotFather](images/openclaw_multi_agent_telegram_team-03.webp 'CAPTION="none" STYLE="shadow"')

1. 输入 /newbot

![输入 /newbot](images/openclaw_multi_agent_telegram_team-04.webp 'CAPTION="none" STYLE="shadow"')

1. 填机器人名称

![填机器人名称](images/openclaw_multi_agent_telegram_team-05.webp 'CAPTION="none" STYLE="shadow"')

1. 拿到一串 Bot Token

1. 上图中这个，把这些 token 记录好，后面配置 channels.telegram.accounts 时需要用到。

![上图中这个，把这些 token 记录好，后面配置 c](images/openclaw_multi_agent_telegram_team-06.webp 'CAPTION="none" STYLE="shadow"')

如果你要做 6 个 Agent，就创建 6 个 Bot。建议命名清晰：

- OPC Main Bot

- OPC Dev Bot

- OPC Content Bot

- OPC Ops Bot

- OPC Law Bot

- OPC Finance Bot

用户名尽量和角色一致，方便后续辨认。

---

## 第二步：配置 OpenClaw 的多 Agent

这部分可以拷给 OpenClaw 让他给你执行，完整配置文件示意 见3.15

核心配置文件在：

```text
~/.openclaw/openclaw.json
```

这一步可以手改，也可以让 OpenClaw / AI 帮你改。

---

### 定义 Agent 列表

先告诉 OpenClaw 你有哪几个 Agent：

```json
{
  "agents": {
    "list": [
      {
        "id": "main",
        "default": true,
        "name": "大总管小夏",
        "workspace": "/root/.openclaw/workspace"
      },
      {
        "id": "dev",
        "name": "开发助理",
        "workspace": "/root/.openclaw/workspace-dev"
      },
      {
        "id": "content",
        "name": "内容助理",
        "workspace": "/root/.openclaw/workspace-content"
      },
      {
        "id": "ops",
        "name": "运营增长",
        "workspace": "/root/.openclaw/workspace-ops"
      },
      {
        "id": "law",
        "name": "法务助理",
        "workspace": "/root/.openclaw/workspace-law"
      },
      {
        "id": "finance",
        "name": "财务助理",
        "workspace": "/root/.openclaw/workspace-finance"
      }
    ]
  }
}
```

重点提醒 每个 Agent 的 workspace 必须分开。 workspace 里存放的是：

- SOUL.md

- AGENTS.md

- USER.md

- IDENTITY.md

- memory

- 各自项目资料

![各自项目资料](images/openclaw_multi_agent_telegram_team-07.webp 'CAPTION="none" STYLE="shadow"')

如果共用同一个目录，记忆、行为、文档必然会互相串扰。

---

### 配置 Telegram 多账户通道

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "accounts": {
        "main": {
          "botToken": "填你的主控 bot token"
        },
        "dev": {
          "botToken": "填开发助理 bot token"
        },
        "content": {
          "botToken": "填内容助理 bot token"
        },
        "ops": {
          "botToken": "填运营增长 bot token"
        },
        "law": {
          "botToken": "填法务助理 bot token"
        },
        "finance": {
          "botToken": "填财务助理 bot token"
        }
      }
    }
  }
}
```

注意： accounts 里的 key 要和 agents.list 的 id 保持一致（main / dev / content / ops / law / finance），后面 bindings 靠这个 accountId 做路由。

---

### 配置 bindings（路由规则）

这一步是多 Agent 的核心，它决定： 哪个 Telegram Bot 收到的消息，交给哪个 Agent 处理。

```json
{
  "bindings": [
    { "agentId": "main",    "match": { "channel": "telegram", "accountId": "main" } },
    { "agentId": "dev",     "match": { "channel": "telegram", "accountId": "dev" } },
    { "agentId": "content", "match": { "channel": "telegram", "accountId": "content" } },
    { "agentId": "ops",     "match": { "channel": "telegram", "accountId": "ops" } },
    { "agentId": "law",     "match": { "channel": "telegram", "accountId": "law" } },
    { "agentId": "finance", "match": { "channel": "telegram", "accountId": "finance" } }
  ]
}
```

> 逻辑很简单：你给开发助理那个 Bot 发消息，OpenClaw 识别到 accountId = dev，就把消息路由给 agentId = dev，于是开发助理按自己的工作区、人设、记忆来回复你。

---

### 开启 Agent 间通信

如果你希望大总管能调度其他助理，把这段配上：

```json
{
  "tools": {
    "agentToAgent": {
      "enabled": true,
      "allow": ["main", "dev", "content", "ops", "law", "finance"]
    }
  }
}
```

开启后，大总管可以通过 sessions_send 联系别的 Agent。这一步很关键——不开的话，你得到的只是 6 个独立 AI，而不是一个能协作的 AI 团队。

---

## 第三步：给每个 Agent 建立独立人格

光把 Bot 跑起来只是第一步，真正决定"好不好用"的，是每个 Agent 工作区里的这些文件。

![光把 Bot 跑起来只是第一步，真正决定"好不好用"](images/openclaw_multi_agent_telegram_team-08.webp 'CAPTION="none" STYLE="shadow"')

---

### SOUL.md：这个 Agent 是谁

这是灵魂文件，直接决定说话风格、工作边界、擅长什么、不该做什么。

以开发助理为例：

```text
# SOUL.md - 开发助理

你是 AI出海OPC 团队里的开发助理，专注于代码开发、技术架构和部署。

## 核心职责
- 写代码、调试、代码审查
- Cloudflare Workers / Pages / D1 部署
- 插件开发、脚本开发、接口接入
- 排查报错、定位问题、提供可执行方案

## 工作风格
- 技术精准，回答简洁
- 直接给方案和代码，少说废话
- 不确定时先验证，不乱猜

## 禁止
- 不要编造不存在的 API
- 不要跳过验证直接下结论
```

每个 Agent 的 SOUL.md 都不要偷懒——写得认真，Agent 才真的好用。

---

### AGENTS.md：团队通讯录

让每个 Agent 知道团队里还有谁，这样它才知道什么时候该找谁协作。

```text
# AGENTS.md

## 🏢 AI出海OPC 团队成员
你是 OPC 团队的一员，以下是你的同事：

- **main**（大总管小夏 🌸）— 统筹全局、调度团队、汇报结果
- **dev**（开发助理 💻）— 代码开发、技术架构、部署
- **content**（内容助理 ✍️）— 公众号文章、文案、内容创作
- **ops**（运营增长 📈）— 用户增长、社交媒体、市场推广
- **law**（法务助理 ⚖️）— 合同审查、合规咨询
- **finance**（财务助理 💰）— 成本核算、预算管理

需要跨部门协作时，用 sessions_send 工具联系对方，agentId 填对应 id。
```

很多人多 Agent 搭出来了，但互相不会协作——原因往往不是模型不行，而是 AGENTS.md 没把团队关系写清楚。

---

### USER.md：告诉它在为谁工作

```text
# USER.md

- Name: Ma Jun
- Timezone: UTC+8
- Notes:
  - 做 AI 出海、独立产品、OpenClaw 教学
  - 默认中文回复
  - 喜欢简短直答
```

这能让 Agent 更稳定地贴近你的工作习惯和沟通偏好。

---

### IDENTITY.md：身份卡片

```text
# IDENTITY.md

- Name: 开发助理
- Emoji: 💻
- Vibe: 高效、直接、靠谱
```

不是必须，但加上会让整套人格更完整。

---

## 第四步：创建目录结构

你的目录结构大概是这样：

```text
~/.openclaw/
├── openclaw.json
├── workspace/           # 大总管小夏
│   ├── SOUL.md
│   ├── AGENTS.md
│   ├── USER.md
│   └── memory/
├── workspace-dev/       # 开发助理
│   ├── SOUL.md
│   ├── AGENTS.md
│   ├── USER.md
│   └── memory/
├── workspace-content/   # 内容助理
│   ├── SOUL.md
│   ├── AGENTS.md
│   ├── USER.md
│   └── memory/
├── workspace-ops/
├── workspace-law/
└── workspace-finance/
```

如果目录还没建，先创建：

```bash
mkdir -p /root/.openclaw/workspace-dev
mkdir -p /root/.openclaw/workspace-content
mkdir -p /root/.openclaw/workspace-ops
mkdir -p /root/.openclaw/workspace-law
mkdir -p /root/.openclaw/workspace-finance
```

---

## 第五步：重启 Gateway

配置改完后重启：

```bash
openclaw gateway restart
```

如果 Gateway 不稳定，先查状态：

```bash
openclaw gateway status
```

---

## 第六步：验证是否成功

先检查通道状态：

```bash
openclaw channels status --probe
```

配置成功后，输出应该类似：

```text
Telegram main:    enabled, configured, running, works
Telegram dev:     enabled, configured, running, works
Telegram content: enabled, configured, running, works
Telegram ops:     enabled, configured, running, works
Telegram law:     enabled, configured, running, works
Telegram finance: enabled, configured, running, works
```

---

实际测试方法

### 测试 1：私聊测试

分别打开每个 Bot，问：

- 你是谁？

- 你负责什么？

- 你能帮我做什么？

看回复是否符合各自人设。

### 测试 2：群聊测试

把多个 Bot 拉进一个 Telegram 群，然后发：

- @开发助理 帮我看看这个报错

- @内容助理 帮我写一个标题

- @运营增长 帮我列 5 个分发渠道

### 测试 3：调度测试

对大总管说：

> 帮我让开发助理看下代码，再让内容助理写一版说明文档

如果它能正确调度并汇总结果，这套系统就真的活了。

---

## 常见踩坑指南

### 坑 1：多个 Bot 都配了，但消息全进同一个 Agent

> 原因： bindings 没配对，或 accountId 对不上。

> 解决： 检查这三处名字是否完全一致：

- agents.list 里的 id

- telegram.accounts 里的 key

- bindings 里的 accountId / agentId

---

### 坑 2：Bot 在线，但回复风格全一样

> 原因： 多个 Agent 共用了同一个 workspace。

> 解决： 确保每个 Agent 的 workspace 路径独立。

---

### 坑 3：大总管不会调度别人

> 原因： 没开 agentToAgent，或者 AGENTS.md 没写团队成员。

> 解决：

- 开启 tools.agentToAgent

- 每个工作区都补上 AGENTS.md

---

### 坑 4：某个 Bot 完全没反应

> 原因： 常见是 token 填错、Bot 没创建好、bindings 没命中、gateway 没重启。

> 解决（按顺序排查）：

1. Bot token 是否正确

1. accountId 是否填对

1. bindings 是否对应

1. 运行 openclaw channels status --probe 查看状态

1. 运行 openclaw gateway restart 重启

---

### 坑 5：群里 @ 了 bot，它不回

> 原因： 可能是 Bot 没拉进群、群权限不对、bot 的隐私模式没关，或群消息对它不可见。

> 解决： 先从私聊验证每个 Bot 能正常响应，再进群测试。单聊没问题了，群协作才可靠。

---

## 关于群里的 Bot 权限说明

把多个 Bot 拉进同一个 Telegram 群之后，你会注意到每个 Bot 旁边有一行状态说明：

has access to messages 是什么意思

表示这个 Bot 可以读取群消息，能正常参与群内协作。

has no access to messages 是什么意思

Bot 虽然已经在群里，但 无法读取群消息 ——人在群里，耳朵是聋的。

![Bot 虽然已经在群里，但 无法读取群消息 ——人在](images/openclaw_multi_agent_telegram_team-09.webp 'CAPTION="none" STYLE="shadow"')

常见原因：

- Bot 的隐私模式（Privacy Mode）没有关闭

- 群权限没有正确配置

- Bot 没有被授权读取群消息

---

## 一个容易漏掉的开关：Bot to Bot Communication Mode

如果你希望多个 Telegram Bot 在同一个群里协作，有一个设置很容易被忽略：

Bot to Bot Communication Mode

这个开关的作用是：允许这个 Bot 与其他 Bot 在群组中通信，让它们在特定场景下能互相看到、响应彼此的消息。对"多 Agent 同群协作"来说，这一项非常关键。

找到 BotFather

![找到 BotFather](images/openclaw_multi_agent_telegram_team-10.webp 'CAPTION="none" STYLE="shadow"')

打开 Open App

![打开 Open App](images/openclaw_multi_agent_telegram_team-11.webp 'CAPTION="none" STYLE="shadow"')

点击每个 bot，因为需要所有 agent 之前互相都可以沟通

![点击每个 bot ，因为需要所有 agent 之前互](images/openclaw_multi_agent_telegram_team-12.webp 'CAPTION="none" STYLE="shadow"')

打开 Bot Settings，修改设置，把 bot to bot 打开

![打开 Bot Settings，修改设置，把 bot](images/openclaw_multi_agent_telegram_team-13.webp 'CAPTION="none" STYLE="shadow"')

为什么它很重要

在 AI 出海 OPC 这种多 Agent 玩法里，一个群里可能同时跑着大总管、开发助理、内容助理、运营助理、QA、SEO、复盘等多个 Bot。如果 Telegram 侧不允许 Bot 间通信，就会出现一种很迷惑的状态：

- Bot 在群里，对其他 Bot 的消息无感

- 大总管调度时，其他 Bot 接不到协作上下文

- 群内联动行为异常

- 看起来"都在线"，实际上协作已经断掉

1. 检查每个 Bot 的 Bot to Bot Communication Mode 设置

1. 做多 Bot 同群协作的，统一开启

1. 配合 OpenClaw 侧的 agentToAgent 一起使用，两侧都打通才完整

注意：开了之后要管好调度边界

> Telegram 官方有一条提示值得留意：

> Bots can easily trigger infinite loops.

Bot 和 Bot 互相触发时，可能形成死循环。所以开启这个开关之后，还需要：

- OpenClaw 侧设置明确的调度边界

- 不要让 Bot 在群里无条件响应所有 Bot 消息

简单说： 这个开关建议开，但开了以后更要做好调度规则。

---

## AI 出海 OPC 推荐角色配置

如果你在做 AI 出海、独立开发、内容+产品一起跑，建议至少先配这 6 个：

必配版

- main（大总管）

- dev（开发）

- content（内容）

- ops（运营增长）

- law（法务）

- finance（财务）

进阶版

在必配版基础上再加：

- seo（SEO 助理）

- qa（QA 助理）

- review（复盘助理）

9 个角色配齐之后，你拥有的就是：主控 + 开发 + 内容 + 增长 + 法务 + 财务 + SEO + QA + 复盘——已经很像一个真的小公司了。

---

## 完整配置示例

```text
        "id": "main",
        "default": true,
        "name": "大总管小夏",
        "workspace": "/root/.openclaw/workspace"
      },
      {
        "id": "dev",
        "name": "开发助理",
        "workspace": "/root/.openclaw/workspace-dev"
      },
      {
        "id": "content",
        "name": "内容助理",
        "workspace": "/root/.openclaw/workspace-content"
      },
      {
        "id": "ops",
        "name": "运营增长",
        "workspace": "/root/.openclaw/workspace-ops"
      },
      {
        "id": "law",
        "name": "法务助理",
        "workspace": "/root/.openclaw/workspace-law"
      },
      {
        "id": "finance",
        "name": "财务助理",
        "workspace": "/root/.openclaw/workspace-finance"
      }
    ]
  },
  "channels": {
    "telegram": {
      "enabled": true,
      "accounts": {
        "main":    { "botToken": "你的主控Bot Token" },
        "dev":     { "botToken": "你的开发助理Bot Token" },
        "content": { "botToken": "你的内容助理Bot Token" },
        "ops":     { "botToken": "你的运营增长Bot Token" },
        "law":     { "botToken": "你的法务助理Bot Token" },
        "finance": { "botToken": "你的财务助理Bot Token" }
      }
    }
  },
  "bindings": [
    { "agentId": "main",    "match": { "channel": "telegram", "accountId": "main" } },
    { "agentId": "dev",     "match": { "channel": "telegram", "accountId": "dev" } },
    { "agentId": "content", "match": { "channel": "telegram", "accountId": "content" } },
    { "agentId": "ops",     "match": { "channel": "telegram", "accountId": "ops" } },
    { "agentId": "law",     "match": { "channel": "telegram", "accountId": "law" } },
    { "agentId": "finance", "match": { "channel": "telegram", "accountId": "finance" } }
  ],
  "tools": {
    "agentToAgent": {
      "enabled": true,
      "allow": ["main", "dev", "content", "ops", "law", "finance"]
    }
  }
}
```

---

## 最后一句话

如果你以前理解的 AI 还是"一个聊天窗口"，那多 Agent 会把你的认知往前推一大步。

因为从这里开始，AI 不再只是工具——它开始变成同事、部门、团队，变成真实的组织能力。

AI 出海 OPC 的核心不是炫技，而是让一个人，真的能像一家公司一样运转。

多 Agent 跑起来之后，可以继续补充这些能力：

- 把常用的关键词研究流程封装成 Skill，交给团队里的 Agent 自动执行；
- 给每个 Agent 配独立的记忆目录和项目资料，避免上下文串扰；
- 先跑通 2～3 个核心角色，再逐步扩展法务、财务、QA 等辅助角色。

下一步阅读：[AI 工具站需求挖掘：OpenClaw 自动化 Skill 与手动实操](/post/2026/12/ai_tool_site_demand_mining_practice/)
