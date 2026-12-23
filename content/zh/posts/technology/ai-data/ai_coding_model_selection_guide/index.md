+++
title = "AI 编程出海模型选型：Claude、GPT、Gemini 与国产 Kimi、GLM 订阅和接入指南"
date = 2026-12-24T00:20:00+08:00
draft = false
author = "simons"
type = "article"

categories = ["技术", "AI 与数据"]
tags = ["AI 模型", "Claude", "ChatGPT", "Kimi", "GLM"]
series = "AI 编程产品出海"
weight = 0

description = "面对 Claude、GPT、Gemini 与国产 Kimi、GLM，该如何为 AI 编程和 OpenClaw / Hermes 日常调用选模型？本文对比编码与聊天场景的推荐组合，整理各家的订阅价格、API 获取渠道、实测优缺点与选型速查表。"
summary = "面对 Claude、GPT、Gemini 与国产 Kimi、GLM，该如何为 AI 编程和 OpenClaw / Hermes 日常调用选模型？本文对比编码与聊天场景的推荐组合，整理各家的订阅价格、API 获取渠道、实测优缺点与选型速查表。"
keywords = ["AI 模型", "模型选型", "Claude", "ChatGPT", "Gemini", "Kimi", "GLM", "OpenClaw"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

AI 编程产品出海，选什么模型直接决定了写代码的效率，也决定了 OpenClaw / Hermes 这类 Agent 的调用成本与稳定性。海外模型能力更强但门槛高，国产模型便宜、接入顺畅，适合自己的组合才是最好的组合。

本文按「编码」和「聊天（OpenClaw / Hermes 接入）」两个场景给出选型建议，再整理 Claude、GPT、Gemini、Kimi、GLM 的订阅价格、API 获取渠道和实测优缺点。模型迭代很快，文中的价格和结论基于当前阶段的实测体验，仅供参考。

> 综合性价比与可用性，当前阶段我们的建议是： 有条件的同学优先 GPT + 国产模型组合 ——GPT 负责编码主力（Codex），国产模型负责日常对话与 Agent 调用（OpenClaw / Hermes）； 预算有限的同学，直接买一个国产模型先把流程跑通，等熟悉后再考虑其他。

## 海外模型：Claude、GPT、Gemini 怎么选

### 编码与聊天，分开选

海外主流模型只推荐三家： Claude、GPT、Gemini。其余模型（Grok、Mistral、Llama 等）要么能力掉队、要么生态封闭、要么中文场景水土不服，不在推荐范围内。

三家模型在 编码 和 聊天 两个维度上表现差异明显，选型思路分开看。

#### 编码场景

> 结论：Claude Opus 4.6 + Claude Code，或 GPT-5.4 + Codex，二选一。

| 模型 | 推荐指数 | 配套工具 |
| --- | --- | --- |
| Claude Opus 4.6 | ⭐⭐⭐⭐⭐ | Claude Code |
| GPT-5.4 | ⭐⭐⭐⭐⭐ | Codex |
| Gemini 2.5 Pro | ⭐⭐ | —— |

> 注意事项：

- 近期 Claude 降智比较严重 （上下文压缩激进、工具调用偶发偷懒），如果体感明显下滑，建议临时切到 GPT-5.4 + Codex 过渡。

- Gemini 的优势在 图像、视频、长文档 等多模态任务，写代码建议绕开。

- 两家自家 CLI（Claude Code / Codex）对自家模型的工具编排做过深度调优， 跨家搭配效果会打折，非必要不混搭。

#### 聊天场景（通过 OpenClaw / Hermes 接入）

> 结论：当前不推荐接入海外模型，建议走国产模型。

三家海外模型在第三方接入上各有硬伤：

| 模型 | 接入方式 |
| --- | --- |
| Claude | ❌ 订阅已封闭 |
| Gemini | ⚠️ 仅 API |
| GPT | ✅ 订阅可接入 |

> 我们实测下来： 即便是唯一能走订阅的 GPT，接入 OpenClaw / Hermes 后体感明显劣势——指令遵循松散、输出冗长、工具调用积极性低。 反而是国产模型（Kimi、GLM 等）体感更顺手，响应简洁、skill 执行到位，且订阅或 API 成本都更可控。

#### 选型速查

- 写代码 → Claude Opus 4.6（Claude Code）或 GPT-5.4（Codex）

- 多模态（图 / 视频 / 文档） → Gemini

- OpenClaw / Hermes 日常对话 → 国产模型，海外模型暂缓

### 订阅与 API 获取渠道

> 三家模型的获取方式不同，学员按需选择。原生账号一般比较困难，对环境要求很高，建议可以去海鲜市场看看成品账号。

#### Claude

官网：<https://claude.ai/>

![Claude( https://claude.ai/](images/ai_coding_model_selection_guide-01.webp 'CAPTION="none" STYLE="shadow"')

| 方式 | 价格 | 适用场景 |
| --- | --- | --- |
| Claude Free | $0 | 试用、轻量对话 |
| Claude Pro | $20 / 月（年付 $17） | 日常对话、轻度 Claude Code |
| Claude Max 5x | $100 / 月 | 中度 Claude Code 使用 |
| Claude Max 20x | $200 / 月 | 重度 Claude Code、优先访问新模型 |
| Anthropic API | Opus 4.6： $5 / $25（输入 / 输出，每 M token） / Sonnet 4.6： $3 / $15 | 接入应用 |

> 要点：

- Claude 账号风控要求最高，需要海外手机号+海外信用卡+纯净住宅 IP+指纹浏览器组合，才有一定概率能申请上。（最新还需要护照+人脸自拍，更加困难了）

- Claude 封禁策略比较严格，Max 账号很容易触发风控， 建议可以先买个 Pro 的成品号试试。

#### GPT（OpenAI）

官网：<https://chatgpt.com/>

![GPT( OpenAI) ( https://cha](images/ai_coding_model_selection_guide-02.webp 'CAPTION="none" STYLE="shadow"')

| 方式 | 价格 | 适用场景 |
| --- | --- | --- |
| ChatGPT Free | $0 | 试用 |
| ChatGPT Go | $8 / 月 | 入门、轻度对话 |
| ChatGPT Plus | $20 / 月 | 日常对话、轻度编码、Codex 入门 |
| ChatGPT Pro（中档） | $100 / 月 | Codex 中度使用 |
| ChatGPT Pro（高档） | $200 / 月 | GPT-5.4 Pro、双倍上下文、Codex 全天候 |
| ChatGPT Business | $25 / 用户 / 月（年付） | 团队协作 |
| OpenAI API | 按 token 计费 | 接入应用 / 第三方框架 |

> 要点：

- Codex 绑定 Plus / Pro 订阅， 学员入门走 $20 Plus，重度编码上 $100 中档已经够用，不必直接冲 $200。

- Plus 档现已包含 GPT-5.4、Deep Research（10 次/月）、Sora、Codex、Agent Mode，性价比明显提升。

- API 国内可通过 Azure OpenAI、OpenRouter 稳定获取，避免原生 key 被封。

#### Gemini（Google）

官网：<https://gemini.google.com/>

![Gemini( Google) ( https://](images/ai_coding_model_selection_guide-03.webp 'CAPTION="none" STYLE="shadow"')

| 方式 | 价格 | 适用场景 |
| --- | --- | --- |
| Google AI Free | $0 | Gemini 2.5 Flash + 100 AI credits / 月 |
| Google AI Plus | $7.99 / 月 | 入门、日常多模态 |
| Google AI Pro | $19.99 / 月 | Gemini 3 Pro、Deep Research、2TB 存储、Workspace 集成 |
| Google AI Ultra | $249.99 / 月（首 3 月 $124.99） | Veo 3 视频生成、最高额度 |
| Google AI Studio | 免费额度 | 测试、轻量 API 调用 |
| Vertex AI / Gemini API | 按 token 计费 | 接入应用 |

> 要点：

- 可以考虑去海鲜市场买一个 Pro 的成品号，一年的，很便宜。

- 想玩 Veo 3 视频生成 才考虑 Ultra，前 3 月折扣价相当于 $125 / 月，体验完可降级。

- Vertex AI 需 GCP 账号，绑卡门槛高

---

## 国产模型：Kimi 与 GLM 怎么选

> 国产模型，经过我们的实测，按照我们出海质量要求，只推荐 Kimi 与 GLM 模型，不推荐 minimax。

> 两大推荐： Kimi K2.6（月之暗面） 和 GLM-5.1（智谱）。

### Kimi K2.6-code-preview（月之暗面）

官网：<https://www.kimi.com/code>

> 一句话：目前国产编程模型里最强的，思考和执行都是国产天花板。

- 底座： MoE 架构，1T 参数、激活 32B

- 定位： Claude Opus 4.6 国产对标，Agent / 工具调用稳

- 订阅： Kimi Code（专为编程场景设计，不限 RPM）

#### 价格

![价格](images/ai_coding_model_selection_guide-04.webp 'CAPTION="none" STYLE="shadow"')

| 档位 | 月付 | 年付 |
| --- | --- | --- |
| Andante | ¥39 / 月 | ¥468 / 年 |
| Moderato | ¥79 / 月 | ¥948 / 年 |
| Allegretto | ¥199 / 月 | —— |
| Allegro | ¥699 / 月 | —— |
| API 按量 | 见官网 | —— |

> 注意：额度按周刷新，不是按月。 重度 Agent 开发者一定要算清账——¥199 买的是每周的窗口期。

> 我的实测：23 个 Agent 高强度跑 1 天做站流水线，周额度消耗约 24%。

#### 注册购买流程

1. 注册账号：访问 kimi.com → 右上角"登录" → 手机号一键注册（国内手机号 OK）

![注册账号 ：访问 kimi.com → 右上角"登录](images/ai_coding_model_selection_guide-05.webp 'CAPTION="none" STYLE="shadow"')

2. 进入订阅页：左侧边栏"Kimi +" → "Kimi Code" → 选择 Allegretto 档

3. 支付：微信 / 支付宝 / Apple Pay 均可，首月新用户有优惠

![支付 ：微信 / 支付宝 / Apple Pay 均](images/ai_coding_model_selection_guide-06.webp 'CAPTION="none" STYLE="shadow"')

4. 获取 API Key：

- 访问 https://www.kimi.com/code/console → 用同一账号登录

![访问 https://www.kimi.com/co](images/ai_coding_model_selection_guide-07.webp 'CAPTION="none" STYLE="shadow"')

- "新建 API Key" → 复制保存（只显示一次）

![新建 API Key" → 复制保存 只显示一次](images/ai_coding_model_selection_guide-08.webp 'CAPTION="none" STYLE="shadow"')

5. 验证订阅生效：

https://www.kimi.com/code/console 控制台，看到"Allegretto 会员，K2.6-code-preview 旗舰模型"即可

![https://www.kimi.com/code/](images/ai_coding_model_selection_guide-09.webp 'CAPTION="none" STYLE="shadow"')

#### 优缺点一览

| ✅ 优点（实测） | ❌ 痛点（实测） |
| --- | --- |
| 不限流 — 订阅 API 无 RPM 限制，多 Agent 并发核心保障 | 推理慢 — MoE 调度开销大，首 token 延迟比 GLM 多一个量级 |
| 稳定 — 一整天 26 个 session 零崩溃、零工具调用失败 | 额度较少 — 重度 Agent 开发要算账，不是买断 |
| 规划感强 — 写 PRD 主动列竞品 / 用户故事 / 优先级 | Agent 多步任务每步多等 5-10 秒，长链路体感拉长 |
| 错误自愈 — 发现跑偏能主动回滚重来 | K2.6-code-preview 仍是 preview，推理优化待完善 |
| 国产编程 SOTA，接近 Claude Opus 4.6 水平 | — |

### GLM-5.1（智谱 Coding Plan）

官网：<https://bigmodel.cn/>

> 一句话：执行力比 GPT 强、少废话、中文好、调试能力在线，性价比之王。

- 底座： 稠密模型，对齐 Claude Opus 4.6，长任务可跑 8 小时

- 兼容： Claude Code / Cline / Cursor / Roo Code / Kilo Code / Hermes

- 速度： 比 Kimi K2.6 快一个量级

#### 价格

![价格](images/ai_coding_model_selection_guide-10.webp 'CAPTION="none" STYLE="shadow"')

| 档位 | 月付 | 每 5 小时额度 |
| --- | --- | --- |
| GLM Lite | ¥49 / 月 | ~80 prompts |
| GLM Pro | ¥149 / 月 | ～400 prompts（周 ～2,000） |
| GLM Max | ¥469 / 月 | ～1,600 prompts（周 ～8,000） |
| API 按量 | ¥5 / M tokens | —— |

> 优惠： 连续包季 9 折； 新用户首次季付 5 折。

#### 注册购买流程

1. 注册账号：访问 bigmodel.cn → 右上角"登录 / 注册" → 手机号注册

![注册账号 ：访问 bigmodel.cn → 右上角](images/ai_coding_model_selection_guide-11.webp 'CAPTION="none" STYLE="shadow"')

2. 实名认证（可选）：个人中心 → 实名认证（身份证，API 调用必需）

![实名认证 可选 ：个人中心 → 实名认证 身份证，A](images/ai_coding_model_selection_guide-12.webp 'CAPTION="none" STYLE="shadow"')

3. 购买 Coding Plan：

- 访问 bigmodel.cn/glm-coding，选档位（建议买 GLM Pro 档位）

![访问 bigmodel.cn/glm-coding](images/ai_coding_model_selection_guide-13.webp 'CAPTION="none" STYLE="shadow"')

- 微信 / 支付宝支付

![微信 / 支付宝支付](images/ai_coding_model_selection_guide-14.webp 'CAPTION="none" STYLE="shadow"')

4. 获取 API Key：

- 控制台 → "API Keys" → "添加新的 API Key" → 复制保存（格式形如 xxxxxx.xxxxxx）

![控制台 → "API Keys" → "添加新的 A](images/ai_coding_model_selection_guide-15.webp 'CAPTION="none" STYLE="shadow"')

5. 验证订阅生效：控制台 → "Coding Plan 用量"看到当前档位即可

![验证订阅生效 ：控制台 → "Coding Plan](images/ai_coding_model_selection_guide-16.webp 'CAPTION="none" STYLE="shadow"')

#### 优缺点一览

| ✅ 优点（实测） | ❌ 痛点（实测） |
| --- | --- |
| 执行力强 — 直接干，不铺垫"好的我来分析一下" | 并发 rate limit 是硬伤 — 3-4 个 Agent 同时跑触发 429 |
| 调试能力在线 — 自己翻源码、查环境变量排坑 | 单 Agent / 串行完全 OK，多 Agent 高并发需要 fallback |
| 中文好 — 中英混杂配置 / 路径意图理解准 | 纯文本模型 ，视觉得另外配视觉模型 |
| 上下文压缩恢复快 — 压缩后不失忆 | — |
| 推理速度快 — 比 Kimi K2.6 快一个量级 | — |

### 两家对比 & 选型速查

> 我个人会选 K2.6，因为 GLM 在多 Agent 限频问题比较严重，大家按照自己的场景自行选择就好。

| 维度 | Kimi K2.6 | GLM-5.1 |
| --- | --- | --- |
| 能力天花板 | 更高（国产 SOTA） | 接近 Opus 4.6 |
| 推理速度 | 慢 | 快 |
| 并发限制 | 无 | 有（429 频发） |
| 入门价 | ¥199 / 月 | ¥149 / 月 |
| 额度消耗 | 消耗快 | 消耗适中 |
| 适合场景 | 质量优先、Agent 并发 | 性价比、单 Agent / 串行 |

模型选好之后，下一步就是准备服务器并把模型接进 OpenClaw / Hermes。推荐继续阅读：

- [AI 编程产品出海：账号注册及养号指南](/post/2026/12/ai_overseas_account_setup_guide/)
- [服务器购买与初始化](/post/2026/12/ai_overseas_server_setup_guide/)
- [OpenClaw 安装部署与 Telegram 接入](/post/2026/12/openclaw_deployment_telegram_guide/)
- [Hermes 安装部署与 Telegram 接入](/post/2026/12/hermes_installation_telegram_guide/)
