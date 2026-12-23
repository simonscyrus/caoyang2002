+++
title = "OpenClaw 安装部署与 Telegram 接入：从模型配置到消息渠道完整教程"
date = 2026-12-24T00:40:00+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["技术", "AI 与数据"]
tags = ["OpenClaw", "Telegram", "AI Agent", "教程"]
series = "AI 编程产品出海"
weight = 0

description = "从零部署 OpenClaw：本文先介绍 OpenClaw 是什么、为什么能火，再逐步完成海外与国内模型接入、Tavily 联网搜索配置，以及 Telegram Bot 创建、配对与消息渠道接入，最终让 AI 助手能在 Telegram 里正常对话。"
summary = "从零部署 OpenClaw：本文先介绍 OpenClaw 是什么、为什么能火，再逐步完成海外与国内模型接入、Tavily 联网搜索配置，以及 Telegram Bot 创建、配对与消息渠道接入，最终让 AI 助手能在 Telegram 里正常对话。"
keywords = ["OpenClaw", "Telegram", "AI Agent", "模型配置", "教程"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

OpenClaw 把 AI 从聊天框里解放出来，变成一个能收发 Telegram 消息、调用工具、长期运行的 AI Agent。它可以接上你常用的模型，也可以把搜索、命令行、文件读写这些能力交给它完成。

本文先讲清 OpenClaw 是什么、为什么会火，再以腾讯云轻量应用服务器的 OpenClaw 镜像为例，完成模型接入（海外模型与国内模型两种方式）以及 Telegram 消息渠道配置，让 AI 助手能在 Telegram 里正常对话。

## 第一部分：理论 — OpenClaw 简介

### OpenClaw 是什么？为什么它突然火了？

> OpenClaw 的前身叫 Clawdbot，最初只是一个奥地利工程师给自己做的私人 AI 助手——用 Claude 模型 + Telegram 机器人，跑在自己的服务器上。 目前大厂都下场了，也可以进行云端部署！

![OpenClaw 的前身叫 Clawdbot，最初只](images/openclaw_deployment_telegram_guide-01.webp 'CAPTION="none" STYLE="shadow"')

一周之内，GitHub Stars 突破 100k。Wired、CNET、Forbes、The Verge 纷纷报道。Hacker News 上连续多天霸占榜首。

为什么？

因为 OpenClaw 做对了一件事： 它把 AI 从「对话框」里解放了出来。

之前的 AI 工具，不管多强大，本质上都是一个网页里的输入框。你打字，它回答。它不能主动做事，不能连接你的工具，不能记住你是谁。

OpenClaw 不一样。它是一个完整的 AI Agent 运行平台：

![OpenClaw 不一样。它是一个完整的 AI Ag](images/openclaw_deployment_telegram_guide-02.webp 'CAPTION="none" STYLE="shadow"')

1. 多渠道通信：通过 Telegram、WhatsApp、Discord、短信……你用什么聊天工具，它就在那里

1. 工具调用：能执行命令行、读写文件、上网搜索、操作浏览器、调用 API

1. 技能系统（Skills）：像手机装 App 一样，给助手安装新技能——Gmail 技能、日历技能、SEO 技能……

1. 记忆系统：短期记忆（当天对话）、长期记忆（MEMORY.md）、身份记忆（SOUL.md）

1. 心跳机制：不是你找它，是它定期醒来，检查有没有需要处理的事

1. 完全本地部署：所有数据都在你的机器上，不经过任何第三方

换句话说： OpenClaw 让你可以拥有一个 24 小时在线、懂你、能做事、数据私有的 AI 助手。

这就是为什么它火了。

> 核心洞察

> OpenClaw 的成功不是因为 AI 更「聪明」——它底层用的是 Claude、GPT 这些现有模型。而是因为它给了这些聪明的大脑 一双手 （工具调用）、 一双眼睛 （浏览器/搜索）、和 一颗持续运转的心脏 （心跳机制）。

## 第二部分：动手实践 — OpenClaw 部署及模型通道配置

如果你使用的是腾讯云轻量应用服务器的 OpenClaw 镜像，打开终端后可以看到如下界面：

![承接上文，通过腾讯云一键安装的 OpenClaw 如](images/openclaw_deployment_telegram_guide-03.webp 'CAPTION="none" STYLE="shadow"')

### 模型配置（提供两种方式）

#### 配置国外大模型

> 在某宝或者某鱼找成品号，这里首推 chatGPT，Claude 因为大家所知的原因，后面使用会越来越难。

chatGPT 接入 OpenClaw

打开服务器，进入终端命令行，输入下面的命令，然后回车开启配置

```bash
openclaw onboard
```

![打开服务器，进入终端命令行，输入下面的命令，然后回车](images/openclaw_deployment_telegram_guide-04.webp 'CAPTION="none" STYLE="shadow"')

Tab 键选择 yes，回车继续下一步

![Tab 键选择 yes，回车继续下一步](images/openclaw_deployment_telegram_guide-05.webp 'CAPTION="none" STYLE="shadow"')

默认 QuickStart，回车继续

![默认 QuickStart ，回车继续](images/openclaw_deployment_telegram_guide-06.webp 'CAPTION="none" STYLE="shadow"')

选择第一个 已存在的值，然后继续回车进入下一步

![选择第一个 已存在的值，然后继续回车进入下一步](images/openclaw_deployment_telegram_guide-07.webp 'CAPTION="none" STYLE="shadow"')

选择下面 OpenAI Codex，回车继续进入下一步

![选择下面 OpenAI Codex，回车继续进入下一](images/openclaw_deployment_telegram_guide-08.webp 'CAPTION="none" STYLE="shadow"')

将下面的 OAuth URL 拷贝粘贴到浏览器

![将下面的 OAuth URL 拷贝粘贴到浏览器](images/openclaw_deployment_telegram_guide-09.webp 'CAPTION="none" STYLE="shadow"')

在浏览器上打开并登录

![在浏览器上打开并登录](images/openclaw_deployment_telegram_guide-10.webp 'CAPTION="none" STYLE="shadow"')

登录完后，会弹出 使用 chatGPT 登录 Codex 的提示，点击继续 即可

![登录完后，会弹出 使用 chatGPT 登录 Cod](images/openclaw_deployment_telegram_guide-11.webp 'CAPTION="none" STYLE="shadow"')

授权成功后，可以看到浏览器地址栏上的 URL 进行了跳转，显示 认证成功字样

![授权成功后，可以看到浏览器地址栏上的 URL 进行了](images/openclaw_deployment_telegram_guide-12.webp 'CAPTION="none" STYLE="shadow"')

> ⚠️注意：如果你的浏览器跳转之后没有显示认证成功界面，但是浏览器地址栏里的地址已经变成了 localhost 这样的字样，那你可以把这个地址全都粘贴到 redirect URL 中，如下所示，然后回车即可。

![注意：如果你的浏览器跳转之后没有显示认证成功界面，但](images/openclaw_deployment_telegram_guide-13.webp 'CAPTION="none" STYLE="shadow"')

认证完成会自动跳转到模型选择界面，选择你想要使用的模型即可，我这里就选择 gpt-5.4，选择完模型回车继续下一步

![认证完成会自动跳转到模型选择界面，选择你想要使用的模](images/openclaw_deployment_telegram_guide-14.webp 'CAPTION="none" STYLE="shadow"')

选择 Channel，这里可以先跳过

![选择 Channel，这里可以先跳过](images/openclaw_deployment_telegram_guide-15.webp 'CAPTION="none" STYLE="shadow"')

配置网络搜索，这里使用 Tavily Search （免费并且不需要信用卡）

![配置网络搜索，这里使用 Tavily Search](images/openclaw_deployment_telegram_guide-16.webp 'CAPTION="none" STYLE="shadow"')

打开 tavily 网站， https://www.tavily.com/，点击右上角登录

![打开 tavily 网站， https://www](images/openclaw_deployment_telegram_guide-17.webp 'CAPTION="none" STYLE="shadow"')

使用 Google 账号进行登录

![使用 Google 账号进行登录](images/openclaw_deployment_telegram_guide-18.webp 'CAPTION="none" STYLE="shadow"')

点击 API Keys，点击红色箭头指向的地方，拷贝 API Key

![点击 API Keys，点击红色箭头指向的地方，拷贝](images/openclaw_deployment_telegram_guide-19.webp 'CAPTION="none" STYLE="shadow"')

将刚刚拷贝的 Key，粘贴到 Tavily Search 中即可完成配置。

配置技能，可以选择 NO

![配置技能，可以选择 NO](images/openclaw_deployment_telegram_guide-20.webp 'CAPTION="none" STYLE="shadow"')

开启 Hooks，先跳过

![开启 Hooks，先跳过](images/openclaw_deployment_telegram_guide-21.webp 'CAPTION="none" STYLE="shadow"')

选择重启，大模型就配置好了

![选择重启，大模型就配置好了](images/openclaw_deployment_telegram_guide-22.webp 'CAPTION="none" STYLE="shadow"')

#### 配置国内大模型

打开 https://console.cloud.tencent.com/lighthouse/instance，选择配置 如下所示：

![打开 https://console.cloud.t](images/openclaw_deployment_telegram_guide-23.webp 'CAPTION="none" STYLE="shadow"')

然后再配置模型里，选择国内模型 如下所示，我这里选择了 智普 Coding Plan， 并 glm-5.1 配置模型 API Key

![然后再配置模型里，选择国内模型 如下所示，我这里选择](images/openclaw_deployment_telegram_guide-24.webp 'CAPTION="none" STYLE="shadow"')

### 配置消息渠道（Telegram）

#### 2.1 前置准备工作

OpenClaw 原生支持接入 WhatsApp、Discord、Telegram、Slack 等常用聊天软件，并通过这些软件与 OpenClaw 进行交互。在正式开始为 OpenClaw 配置接入 Telegram 之前，请依次检查如下事项是否准备完成：

- 您已经拥有一个 Telegram 账号。

- 是否已经在轻量应用服务器 Lighthouse 实例（推荐海外地域服务器）中部署了 OpenClaw

#### 2.2 接入 Telegram

#### 2.2.1 在 Telegram 中创建 Bot

登录 Telegram 账号，并搜索 @BotFather，选中后点击该联系人。

![登录 Telegram 账号，并搜索 @BotFat](images/openclaw_deployment_telegram_guide-25.webp 'CAPTION="none" STYLE="shadow"')

在对话框中输入并发送 /newbot

![在对话框中输入并发送 /newbot](images/openclaw_deployment_telegram_guide-26.webp 'CAPTION="none" STYLE="shadow"')

按提示输入 Bot 名称和用户名（注意：用户名必须以“_bot”结尾）

![按提示输入 Bot 名称和用户名 注意：用户名必须以](images/openclaw_deployment_telegram_guide-27.webp 'CAPTION="none" STYLE="shadow"')

输入完成后会收到 Token，请妥善保存好勿对外泄露，后续在 OpenClaw 需要进行配置

#### 2.2.2 OpenClaw 基础配置

此处需要远程登录轻量应用应用服务器并使用命令行进行 OpenClaw 基础配置相关操作。

远程登录服务器

首先，前往轻量云 Lighthouse 控制台 即可查看 OpenClaw 实例，点击页面内的 登录 按钮。

![首先，前往轻量云 Lighthouse 控制台 即可](images/openclaw_deployment_telegram_guide-28.webp 'CAPTION="none" STYLE="shadow"')

点击 登录 后，在腾讯云远程终端（OrcaTerm）的页面内，选择 免密连接，点击 登录 即可。

![点击 登录 后，在腾讯云远程终端 OrcaTerm](images/openclaw_deployment_telegram_guide-29.webp 'CAPTION="none" STYLE="shadow"')

通过远程终端 OrcaTerm 登录服务器成功之后的界面如下所示：

![通过远程终端 OrcaTerm 登录服务器成功之后的](images/openclaw_deployment_telegram_guide-30.webp 'CAPTION="none" STYLE="shadow"')

成功登录服务器后，输入如下命令，回车执行命令。

```bash
openclaw onboard
```

运行 openclaw onboard 命令后，接下来需要通过键盘来完成后续配置动作，可以通过键盘方向键控制选项，回车表示选择并确认。

运行上面的命令后，将会出现一个确认选项：是否知晓风险，选择 Yes。

![运行上面的命令后，将会出现一个确认选项：是否知晓风险](images/openclaw_deployment_telegram_guide-31.webp 'CAPTION="none" STYLE="shadow"')

配置模式选择：快速入门

接下来需要选择 Onboarding 的模式，我们选择 QuickStart。

![接下来需要选择 Onboarding 的模式，我们选](images/openclaw_deployment_telegram_guide-32.webp 'CAPTION="none" STYLE="shadow"')

配置处理方式

接下来需要配置 Config handling，选择 Use existing values。

![接下来需要配置 Config handling ，选](images/openclaw_deployment_telegram_guide-33.webp 'CAPTION="none" STYLE="shadow"')

#### 2.2.3 Channel 配置-接入 Telegram

接下来进入 Select channel 步骤，通过键盘方向键选中 Telegram （Bot API），并且回车确认。

![接下来进入 Select channel 步骤，通过](images/openclaw_deployment_telegram_guide-34.webp 'CAPTION="none" STYLE="shadow"')

输入 Bot token

输入前面步骤“在 Telegram 中创建 Bot”中保存的 Telegram Bot token。

![输入前面步骤“在 Telegram 中创建 Bot”](images/openclaw_deployment_telegram_guide-35.webp 'CAPTION="none" STYLE="shadow"')

在 Telegram 中与 Bot 聊天

在上文中 BotFather 的聊天中，点击图示的位置，打开 Bot 对话框。

![在上文中 BotFather 的聊天中，点击图示的位](images/openclaw_deployment_telegram_guide-36.webp 'CAPTION="none" STYLE="shadow"')

点击 START 按钮。

![点击 START 按钮](images/openclaw_deployment_telegram_guide-37.webp 'CAPTION="none" STYLE="shadow"')

首次对话时，Telegram Bot 会发送一个配对码，需要在服务器中执行下方的命令完成配对。

![首次对话时，Telegram Bot 会发送一个配对](images/openclaw_deployment_telegram_guide-38.webp 'CAPTION="none" STYLE="shadow"')

远程登录腾讯云轻量应用服务器中，输入并执行以下命令。

> 注意：需要将命令中的 `<code>` 替换为您在 Telegram 中收到的 Pairing code，输入时不加 `<>` 符号。

```bash
openclaw pairing approve telegram <code>
```

![注意：需要将命令中的<code 替换为您在 Tele](images/openclaw_deployment_telegram_guide-39.webp 'CAPTION="none" STYLE="shadow"')

命令执行成功后，您可以尝试在 Telegram 中和已经打通 OpenClaw 的机器人 Bot 进行聊天。如果 Telegram bot 能够以 AI 的方式对话，则说明您已经成功完成 OpenClaw 接入 Telegram。

![命令执行成功后，您可以尝试在 Telegram 中和](images/openclaw_deployment_telegram_guide-40.webp 'CAPTION="none" STYLE="shadow"')

跑通单 Agent 后，下一步可以继续搭建多 Agent 团队，或换用 Hermes：

- [OpenClaw 多 Agent 团队配置：用 Telegram 管理多个 AI 员工](/post/2026/12/openclaw_multi_agent_telegram_team/)
- [Hermes 安装部署与 Telegram 接入](/post/2026/12/hermes_installation_telegram_guide/)
- [服务器购买与初始化](/post/2026/12/ai_overseas_server_setup_guide/)

注意：Telegram Bot Token、模型 API Key 都属于敏感凭证，不要提交到公开仓库或发给他人。
