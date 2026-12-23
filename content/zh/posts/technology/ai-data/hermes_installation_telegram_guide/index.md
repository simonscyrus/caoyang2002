+++
title = "Hermes 安装部署与 Telegram 接入：从环境自检到 Gateway 启动"
date = 2026-12-24T01:00:00+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["技术", "AI 与数据"]
tags = ["Hermes", "Telegram", "AI Agent", "教程"]
series = "AI 编程产品出海"
weight = 0

description = "Hermes Agent 安装与 Telegram 接入完整教程：介绍 Hermes 的定位与 OpenClaw 对比，完成一键安装、hermes doctor 环境自检、模型配置、BotFather 建 Bot、Privacy Mode、Gateway 启动及 Home Channel 设置。"
summary = "Hermes Agent 安装与 Telegram 接入完整教程：介绍 Hermes 的定位与 OpenClaw 对比，完成一键安装、hermes doctor 环境自检、模型配置、BotFather 建 Bot、Privacy Mode、Gateway 启动及 Home Channel 设置。"
keywords = ["Hermes", "Telegram", "OpenClaw", "AI Agent", "Gateway", "教程"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

Hermes Agent 是 Nous Research 开源的 AI 个人代理，可以理解为在 OpenClaw 经验基础上重写的下一代 Agent：自带学习闭环、跨会话持久记忆、模型无关，并且用原生 Profiles 让多 Agent 部署更简单。

本文从安装、环境自检、模型配置到 Telegram 单 Agent 接入，把 Hermes 的基础流程一次跑通。如果你之前用过 OpenClaw，也可以直接用 `hermes claw migrate` 迁移旧配置。

## 第一部分：Hermes 是什么，为什么选它

### 一句话定位

> Hermes Agent 是 Nous Research 开源的"会自我进化"的 AI 个人代理

> ( MIT License, github.com/NousResearch/hermes-agent ) .

![MIT License, github.com/No](images/hermes_installation_telegram_guide-01.webp 'CAPTION="none" STYLE="shadow"')

官方说法是 "the only agent with a built-in learning loop" :

- 从使用过程中 自动沉淀 skill （把解过的问题写成可复用文档）

- 跨会话持久记忆 （Honcho / Mem0 等后端可插拔）

- 模型无关 （OpenRouter / Anthropic / OpenAI / DeepSeek / Kimi / GLM / Minimax 等 20+ 提供商，一个命令切换）

- 入口无关：CLI / Telegram / Discord / Slack / WhatsApp / Signal / 邮件，一个 gateway 进程全接上

> 文档： https://hermes-agent.nousresearch.com/docs/

### 为什么选 Hermes ？

> Hermes 是 Nous Research 基于 OpenClaw 经验重写的下一代 agent（官方甚至内置一条 hermes claw migrate 命令帮你迁移）。

> 主观体感很明确： 主动性更强、稳定性更好、多 agent 更简单。

#### OpenClaw vs Hermes 速览

| 维度 | OpenClaw | Hermes Agent |
| --- | --- | --- |
| 架构定位 | Gateway 为中心，一台机一个 gateway | Agent 为中心，profile 隔离，一台机多实例 |
| Skill 体系 | ClawHub 几千个社区 skill（数量王） | agent 自己把解题思路写成 skill 文档 ，用一次改进一次 |
| 记忆 | 扁平文件（SOUL.md / MEMORY.md） | 分层：短期上下文 + 技能记忆 + 用户画像（Honcho） |
| 多 agent | 单 gateway | 原生 Profiles ，token-lock 防撞，一条命令起多实例 |
| MCP | 无 | hermes mcp serve ，直接把会话暴露给 Claude Desktop / Cursor / VSCode |
| 迁移 | — | hermes claw migrate 一键导入旧 SOUL/记忆/skill/API key |
| 社区体量 | GitHub 345k+ star，品牌认知度高 | GitHub ～22k star，生态小但代码更精 |

#### 用户层面能感知到的三个变化

1. 更"主动"： OpenClaw 的 skill 要你写死，Hermes 跑完一个复杂任务会 自动把解题思路归档成一个新 skill，下次遇到同类问题直接调。用一周明显能感觉到它"越用越顺手"。（工具调用透明化+体感更主动）

1. 更"稳"： OpenClaw 要你自己写 systemd 重启脚本兜底，Hermes 基本不怎么挂。

1. 更"简单"： Profiles 在同一台机器起 N 个完全隔离的 agent（各有自己的 config / 记忆 / skills / gateway 服务），token-lock 确保不会两个 profile 抢同一个 bot。

#### 如果你之前跑过 OpenClaw

一条命令平迁：

```bash
hermes claw migrate --dry-run     # 先预览，看迁什么
hermes claw migrate               # 确认后执行
```

![一条命令平迁](images/hermes_installation_telegram_guide-02.webp 'CAPTION="none" STYLE="shadow"')

> 会把 ~/.openclaw/ 下的 SOUL.md / MEMORY.md / USER.md / skills / 模型配置 / Telegram & OpenRouter & Anthropic 等 API key 全部迁到 ~/.hermes/，冲突默认 skip。旧的 OpenClaw 目录不动，想回退随时回得去。

---

## 第二部分：服务器接入（安装 Hermes）

### 一行命令装完

支持 Linux / macOS / WSL2（Windows 原生不支持，必须 WSL2）。

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

安装器会自动搞定：Python 虚拟环境、Node.js、ripgrep、ffmpeg、仓库克隆、全局 hermes 命令。

![安装器会自动搞定：Python 虚拟环境、Node](images/hermes_installation_telegram_guide-03.webp 'CAPTION="none" STYLE="shadow"')

装完重新加载 shell：

```bash
source ~/.bashrc     # zsh 用户改成 source ~/.zshrc
hermes --version     # 看到版本号就算成功
```

![装完重新加载 shell](images/hermes_installation_telegram_guide-04.webp 'CAPTION="none" STYLE="shadow"')

> 装到一半断网 / 失败，直接重跑同一行命令即可。脚本幂等。

### 先跑一遍 doctor 看环境

```bash
hermes doctor
```

![先跑一遍 doctor 看环境](images/hermes_installation_telegram_guide-05.webp 'CAPTION="none" STYLE="shadow"')

> 这一步把 Python、Node、ffmpeg、磁盘、网络都自检一遍。报 ✅ 就继续，报 ❌ 按提示修。

> hermes doctor --fix 可以让它自动修复

### 目录结构先心里有数

```text
~/.hermes/
├── hermes-agent/              # 源码（更新用，一般不手动动）
├── bin/                       # 可执行文件
├── .env                       # 全局 secrets（API key / bot token）
│
│  # ⭐ 下面这一组是「主 agent」自己的身家——就放在根目录，不占 profile 名额
├── config.yaml                # 主 agent 的配置（模型/网关/工具）
├── SOUL.md                    # 主 agent 的人设
├── memories/                  # 主 agent 长期记忆
├── skills/                    # 主 agent 自动沉淀的技能
├── sessions/                  # 主 agent 会话记录
├── state.db                   # 主 agent 状态（SQLite + FTS5 全文检索）
├── channel_directory.json     # 主 agent 认识的 Telegram 群/DM
│
└── profiles/                  # ⭐ 「额外 agent」一个一个往这里放
    ├── mobi/                  # 子 agent：墨笔
    │   ├── config.yaml        # — 结构和根目录对称，完全隔离
    │   ├── SOUL.md
    │   ├── memories/
    │   ├── skills/
    │   ├── sessions/
    │   ├── state.db
    │   └── channel_directory.json
    └── motan/                 # 子 agent：墨探
        └── ...（同上）
```

> 记住两条口诀：

- 根目录 = 主 agent，装完就有， hermes 直接进，不走 profile。

- `profiles/<name>/` = 每个额外 agent 一套完整独立的身家 （config / 记忆 / skill / 会话 / gateway 互不干扰）。

---

## 第三部分：模型配置

### 交互式选模型（推荐）

```bash
hermes model
```

![交互式选模型（推荐）](images/hermes_installation_telegram_guide-06.webp 'CAPTION="none" STYLE="shadow"')

会弹菜单，挨个选：

1. Provider : OpenRouter、Anthropic、OpenAI、DeepSeek、Kimi( Moonshot)、GLM( z.ai)、Minimax、Qwen( DashScope)、XAI( Grok)、HuggingFace、Nous Portal...

1. Model：比如 anthropic/claude-sonnet-4.5、 openai/gpt-5、 deepseek/deepseek-v3.2 等

1. API key：粘贴，写入 ~/.hermes/.env

> 领航计划，推荐大家可以选择 K2.6 作为主力模型。

### 手动写配置（需要固定模型时）

```yaml
# 主 agent 改这个：~/.hermes/config.yaml
# 子 agent 改这个：~/.hermes/profiles/<name>/config.yaml
model:
  default: kimi-for-coding
  provider: kimi-coding
  base_url: https://api.kimi.com/coding/v1
```

```text
# ~/.hermes/.env
KIMI_API_KEY=sk-kimi-xxxxxxxxxxxxxxxx
```

### 验证能通

```bash
hermes
```

进 TUI 后随便问一句，能回就是通了。 /model 还能在对话里随时切。

![进 TUI 后随便问一句，能回就是通了。 /mode](images/hermes_installation_telegram_guide-07.webp 'CAPTION="none" STYLE="shadow"')

> 看见 401 Unauthorized：key 错了或 base_url 错了。

> 看见 model not found：名字拼错，回 hermes model 重选。

---

## 第四部分：Telegram 接入（单 Agent）

### 去 BotFather 开一个 bot

Telegram 搜 @BotFather：

![Telegram 搜 @BotFather](images/hermes_installation_telegram_guide-08.webp 'CAPTION="none" STYLE="shadow"')

1. /newbot

1. 起显示名，比如 小墨 Xiaomo

1. 起 username，必须以 bot 结尾，比如 mj_xiaomo_bot

1. BotFather 回你一串 token，格式 123456789:ABCdefGHIjklMNOpqrSTUvwxYZ， 立刻保存，别贴群里

![BotFather 回你一串 token ，格式 1](images/hermes_installation_telegram_guide-09.webp 'CAPTION="none" STYLE="shadow"')

### 关掉 Privacy Mode（群聊必做）

Telegram 的 bot 默认开 Privacy Mode，在群里 只能看到 /命令 和 @自己的消息。多 agent 协作场景必须关掉。

BotFather → /mybots → 选你的 bot → Bot Settings → Group Privacy → Turn off。

![BotFather → /mybots → 选你的](images/hermes_installation_telegram_guide-10.webp 'CAPTION="none" STYLE="shadow"')

> ⚠️ 关掉之后必须把 bot 从群里踢出去再重新拉回来，否则设置不生效。Telegram 缓存这个状态只在 bot 加群那一刻读。

> 替代方案：把 bot 设为群管理员，admin 自动无视 Privacy Mode。

![替代方案：把 bot 设为群管理员，admin 自动](images/hermes_installation_telegram_guide-11.webp 'CAPTION="none" STYLE="shadow"')

### 拿到自己的 Telegram User ID

给 @userinfobot 发一条消息，它会回一个数字，比如 xxxxx，这就是你的 user ID。

这个 ID 决定了谁能指挥这个 agent。

### 配 gateway

交互式（推荐）：

```bash
hermes gateway setup
```

![交互式 推荐](images/hermes_installation_telegram_guide-12.webp 'CAPTION="none" STYLE="shadow"')

选 Telegram → 粘 bot token → 填 allowed user IDs（你的 user ID，多人逗号分隔）→ 完事。

或手动写 ~/.hermes/.env：

```text
TELEGRAM_BOT_TOKEN=123456789:xxxxxx
TELEGRAM_ALLOWED_USERS=xxxxxx
```

### 启动 gateway

装成后台服务 （长期跑）：

```bash
hermes gateway install      # Linux=systemd user service，macOS=launchd
hermes gateway start
hermes gateway status
```

然后去你的 Telegram，聊一句：

![然后去你的 Telegram，聊一句](images/hermes_installation_telegram_guide-13.webp 'CAPTION="none" STYLE="shadow"')

看日志的方法：

```bash
journalctl --user -u hermes-gateway -f       # Linux
tail -f ~/.hermes/logs/gateway.log           # macOS
```

### 设一个 Home Channel（定时任务收件箱）

在你想接收 cron（定时任务） 结果的私聊或群里发：

```text
/sethome
```

![在你想接收 cron 定时任务 结果的私聊或群里发](images/hermes_installation_telegram_guide-14.webp 'CAPTION="none" STYLE="shadow"')

之后 cron 输出、日报、系统告警都会丢到这里。

单 Agent 跑通后，如果想继续搭建多 Agent 团队，可以继续阅读：

- [Hermes 多 Agent 实战：Profile、Bot-to-Bot 群聊与排错清单](/post/2026/12/hermes_multi_agent_bot_group/)
- [Hermes 浏览器自动化：Tailscale + VNC + Chrome CDP](/post/2026/12/hermes_browser_automation_vnc_cdp/)
- [模型选型与订阅指南](/post/2026/12/ai_coding_model_selection_guide/)
