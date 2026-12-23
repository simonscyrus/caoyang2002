+++
title = "Hermes 多 Agent 实战：Profile 隔离、Bot-to-Bot 群聊与排错清单"
date = 2026-12-24T01:10:00+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["技术", "AI 与数据"]
tags = ["Hermes", "多 Agent", "Telegram", "Bot"]
series = "AI 编程产品出海"
weight = 0

description = "Hermes 多 Agent 实战指南：先理解 profile 隔离模型，再为每个 Agent 配置独立 Bot，开启 Telegram Bot-to-Bot 通信、建团队群、配置 require_mention 触发规则，并附冒烟测试与高频排错 checklist。"
summary = "Hermes 多 Agent 实战指南：先理解 profile 隔离模型，再为每个 Agent 配置独立 Bot，开启 Telegram Bot-to-Bot 通信、建团队群、配置 require_mention 触发规则，并附冒烟测试与高频排错 checklist。"
keywords = ["Hermes", "多 Agent", "Telegram", "Profile", "Bot-to-Bot", "排错"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

单 Agent 跑通之后，下一步是用 Hermes 原生 Profiles 搭建多 Agent 团队。Hermes 的模型很朴素：一个 profile 就是一个独立 Agent，每个 Agent 对应一个自己的 Telegram Bot，各自拥有独立的配置、记忆、Skills 和 Gateway 服务。

本文覆盖 profile 创建与管理、每个 Agent 配一个 Bot、开启 Telegram Bot-to-Bot 协议、建团队群与设置管理员、`require_mention` 群聊触发规则、冒烟测试和调试 checklist。建议先完成 [Hermes 安装部署与 Telegram 接入](/post/2026/12/hermes_installation_telegram_guide/)。

## 多 Agent 的核心概念：profile

> Hermes 的多 agent 模型非常朴素——引用 官方 profiles 文档 原话：

> " The default profile is simply ~/.hermes itself. No migration needed — existing installs work identically. "

翻译过来就两条：

- 根目录 ~/.hermes/ = 默认 profile = 主 agent。装完就是它，不占 profile 名额， hermes 直接进。

- 额外 agent 各占一个 profile，放在 `~/.hermes/profiles/<name>/`。

> 一个 profile 一个 agent，一个 agent 一个 bot。

### 创建 profile

```bash
hermes profile create mobi                           # 空白起手，按向导配
hermes profile create mobi --clone                   # 克隆默认 profile 的 config.yaml（只拷配置）
hermes profile create mobi --clone-all               # 克隆默认 profile 的所有内容（config + 记忆 + skill）
hermes profile create mobi --clone --clone-from coder  # 从指定 profile 克隆，而不是默认
```

> 日常最常用是 --clone：模型 / provider / 默认 env 一套带走，人设和记忆留空，让每个子 agent 自己长出性格。

### 管理命令全家桶

```bash
hermes profile list                      # 列所有 profile + 状态
hermes profile show mobi                 # 单个详情（gateway 状态、路径、大小）
hermes profile rename mobi mobi-writer   # 改名
hermes profile export mobi               # 打包成 mobi.tar.gz（搬家/备份）
hermes profile import mobi.tar.gz        # 从 tarball 还原
hermes profile delete mobi               # 删除（需再输一次名字确认，或加 --yes）
hermes profile use mobi                  # ⭐ 设粘性默认：此后光秃秃的 `hermes` 自动走 mobi
```

> 每个 profile 的物理位置 `~/.hermes/profiles/<name>/` 有完整一套：config.yaml / SOUL.md / memories / skills / sessions / state.db / cron / channel_directory.json，互不干扰。

## 每个 Agent 配一个 bot

不要让多个 agent 共用一个 bot，Telegram 本身就不支持。

一个 agent 对应一个 BotFather 创建的 bot：

| agent | bot username（举例） |
| --- | --- |
| 主 agent（小墨） | @mj_xiaomo_bot |
| profile: mobi | @mj_mobi_bot |
| profile: motan | @mj_motan_bot |

主 agent（根目录）用不带 -p 的命令：

```bash
hermes gateway setup             # 填小墨的 bot token
hermes gateway install
hermes gateway start
```

每个子 profile 加 `-p <name>` 分别跑一遍：

```bash
hermes -p mobi gateway setup
hermes -p mobi gateway install
hermes -p mobi gateway start

hermes -p motan gateway setup
hermes -p motan gateway install
hermes -p motan gateway start
# ...
```

![每个子 profile 加 -p <name 分别跑](images/hermes_multi_agent_bot_group-01.webp 'CAPTION="none" STYLE="shadow"')

> 装完 `hermes gateway status`（主）和 `hermes -p <name> gateway status`（子）能看到一排 service 在跑。

## 打开 Telegram bot-to-bot 协议

在 botFather 内输入：

```text
/setbot2bot
```

选择对应的 bot，enable 就可以了：

![选择对应的 bot，enable 就可以了](images/hermes_multi_agent_bot_group-02.webp 'CAPTION="none" STYLE="shadow"')

## 建一个"团队群"把 bot 都拉进去

Telegram 新建群，把上面几个 bot 全拉进来， 全部设群管理员。你自己也在群里。

![Telegram 新建群，把上面几个 bot 全拉进](images/hermes_multi_agent_bot_group-03.webp 'CAPTION="none" STYLE="shadow"')

> 踩过的坑：先拉 bot 进群、后设管理员——Telegram 会认为 bot 是"普通成员"进来的，事件流订阅状态不会补齐。正确顺序：BotFather 改完两个开关 → 拉 bot 进群 → 立刻设管理员 → 给最小必要权限（能读消息、能发消息即可，不用给删消息/封人这种）。

## 群聊触发规则： require_mention

> 官方文档： telegram.md · Group Chat Usage。

> 本节对应"让 bot 在群里不乱插嘴，被点名时才响应"的标准配置。

每个 agent 的 config.yaml：

> 主 agent 在 ~/.hermes/config.yaml

> 子 agent 在 `~/.hermes/profiles/<name>/config.yaml`

加一段：

```yaml
telegram:
  require_mention: true
```

打开后，gateway 在群里只接受以下四类消息，其余全部忽略（bot 不说话）：

1. 斜杠命令 （/help、 /new 等）

1. 回复 bot 自己的消息 （reply）

1. @botusername mention

1. 匹配 telegram.mention_patterns 里配置的 regex 唤醒词

> 不设 require_mention 的话，bot 在群里看到什么都会答

> 多 agent 共处一群时会 互相抢话、循环回复，不推荐。

### 可选增强

唤醒词——输中文名也能叫它：

```yaml
telegram:
  require_mention: true
  mention_patterns:
    - "^\\s*alice\\b"     # 开头说 "alice ..." 就能触发，不用打 @
    - "^\\s*艾丽丝"
```

正则不区分大小写，Python 语法；文本和媒体 caption 都会匹配。

## 验证多 Agent 能在群里互通

到这一步该跑一个最小验证了。

两个 agent 能互相听到、能相互 @。

下面用 @alice_bot 和 @bob_bot 指代你创建的两个 bot，换成你自己的 username 即可。

### 冒烟测试

私聊给你的主 Agent：

```text
请在群里 @bob_bot 说一句"你好"，让我看看你们能不能互相听到。
```

预期流程：

- Alice 的 gateway 被 @ 触发，LLM 读到这条消息

- Alice 照做，发一条带 @bob_bot 的消息

- Bob 的 gateway 因为群里出现 @bob_bot 被触发（前提是 BotFather 两个开关都对了 + Bob 是群管理员），LLM 读到 Alice 转发的内容

- Bob 回一条消息

三方都讲完话，多 agent 骨架就真的通了。

> 如果 Bob 没动静——不是 Alice 的问题，是 Bob 的开关、管理员权限、或 gateway 启动时机出了问题，可以按这个方向排查。

### 协作方式是"开放的"，由你决定

Hermes 本身不规定 agent 之间该说什么、不该说什么——群聊里怎么协作 完全由你定。常见的几种玩法：

- 对等协作：agent 平级，谁看到 @ 谁接，互相 @ 派活或 reply 追问。简单，适合 2–3 个 agent 的小团队。

- 中心调度（host/coordinator）：一个 agent 做 host，其他 agent 只接 host 的任务、完成后 @ host 回传。host 负责拆分、分配、汇总。适合多 agent、多步骤的流水线。

- 话题隔离：用 Telegram Forum 话题 + telegram.group_topics 配置（见 官方 Group Forum Topic Skill Binding），让每个话题里只有相关 agent 说话。适合并行多项目。

![话题隔离 ：用 Telegram Forum 话题](images/hermes_multi_agent_bot_group-04.webp 'CAPTION="none" STYLE="shadow"')

### 建议性约定（不强制，你觉得有用就抄）

多个 agent 协同做一件事时群聊很容易乱，下面几条是实践下来比较稳的约定：

- 状态标签前缀 让消息一眼能扫，比如约定 [ACK] 收到 / [DONE] 完成 / [BLOCKED] 卡住。别发"收到""好的"这类无效消息。

- 派活一次只 @ 一个 agent，避免两个 agent 同时抢活。

- 完成消息里说明交付物在哪 （文件路径、URL 或输出摘要），别只说"搞完了"。

- 卡住就明说原因，不要把任务踢来踢去。

- 想把 agent 养成这套习惯，不是靠代码强制，而是 写进每个 profile 的 SOUL.md （人设）——告诉它"你在群里应该怎么表现"，LLM 自己会照做。

## 调试 checklist

Bot 没反应？按顺序查：

```bash
# 主 agent
hermes gateway status
journalctl --user -u hermes-gateway -n 100

# 子 agent
hermes -p <profile> gateway status
journalctl --user -u `hermes-gateway@<profile>` -n 100
```

常见坑（按实战出现频率排序）：

- bot 能收人类的消息，收不到别的 bot 发的 → BotFather 里 Bot-to-Bot Communication Mode 没开。核对 → 踢出群重加 → 再设管理员，三步缺一不生效。

- 私聊好用，拉进群就不响应 → 9 成是 Privacy Mode 还是 on 状态，或者改完开关没"踢出群再重加"让 Telegram 刷新缓存。

- 群里 @ 了对方没反应（gateway 活着、权限也对） → 常见根因： gateway 启动时间晚于那条 mention 发送时间，更新已过期。排查： journalctl --user -u `hermes-gateway@<profile>` --since '30 min ago' | grep -i "gateway running" 对比消息时间。修复： 直接重发 mention 即可，不用改权限、不用重启。

- Forum（话题）群里 bot 只是 member，mention 被静默丢弃 → is_forum=true 的超级群必须把 bot 提到 administrator，仅 member 收不到话题里的 @。普通群没这个问题。

- agent 已读不回（日志里能看到 response ready 但没 Sending response） → Telegram 触发 flood control 把发送线程 deadlock 了。重启对应 gateway 立刻恢复： `hermes -p <profile> gateway restart`。

- 409 Conflict → 另一个实例在抢同一 bot token（两个 profile 共用，或旧进程没退）。 hermes profile list 和 ps aux 查进程；必要时 BotFather /revoke 重置 token。

- bot 一条消息发完后长时间沉默 → 可能是 require_mention=true 生效后没 @ 到它。用官方 @bot_username （不是 display name、不是 bot 在群里的昵称）才触发。

- 一个 profile 启动另一个挂了 → 两 profile 共用了 bot token。Telegram 只允许一个 long-polling 连接，必须 一 profile 一 bot。

- hermes gateway status 显示运行但 bot 没反应 → 看日志 journalctl --user -u `hermes-gateway@<profile>` -n 200，常见是 TELEGRAM_BOT_TOKEN 被放错了 profile 的 .env、或者 token 被 BotFather revoke 过没更新。

完整 Troubleshooting 表见 官方 Telegram 文档的 Troubleshooting 一节。

多 Agent 协作没有唯一标准，先跑通最小闭环，再根据团队习惯迭代 `SOUL.md` 与协作约定。遇到问题可以先查日志，再对照文末的调试清单逐项排查。

需要让 Agent 直接操作浏览器时，继续阅读：[Hermes 浏览器自动化](/post/2026/12/hermes_browser_automation_vnc_cdp/)。
