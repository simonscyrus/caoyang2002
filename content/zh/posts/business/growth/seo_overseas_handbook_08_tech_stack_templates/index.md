+++
title = "AI 建站技术栈与模板选择：用四次对话完成产品开发"
date = 2026-12-24T06:14:00+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["商业", "增长"]
tags = ["SEO", "技术栈", "Starter Kit", "独立开发"]
series = "SEO 出海手册"
weight = 0

description = "海外工具站应该用什么技术栈和 Starter Kit？本文对比默认技术栈与常见模板，讲解用四次 AI 对话完成需求文档、设计、开发和上线的方法，以及在模板选择、依赖和部署上要避免的坑。"
summary = "海外工具站应该用什么技术栈和 Starter Kit？本文对比默认技术栈与常见模板，讲解用四次 AI 对话完成需求文档、设计、开发和上线的方法，以及在模板选择、依赖和部署上要避免的坑。"
keywords = ["技术栈", "Starter Kit", "Next.js", "AI 编程", "建站"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

从零搭建一个海外工具站，技术栈和 Starter Kit 怎么选？本文给出一套默认技术栈，对比免费与付费模板，并介绍用四次 AI 对话完成需求文档、原型、合并与批量修改的开发方法，附上线前要避开的常见坑。

## 默认技术栈

| 层面 | 选择 | 原因 |
| --- | --- | --- |
| 前后端 | Next.js + Tailwind CSS | AI 最熟、模板多、SSR/SSG 友好 |
| 数据库/登录 | Supabase / Neon | 免费额度，登录开箱即用 |
| 部署 | Vercel（或 Cloudflare） | GitHub 导入，分钟级上线 |
| CDN/防护 | Cloudflare | 缓存、防刷、DNS |
| 支付 | Creem / Stripe / PayPal | 按银行卡与公司资质选择 |
| 邮箱 | Zoho Mail | `support@domain.com` |
| 统计 | GA4 + GSC + Clarity | 流量、搜索、录屏 |

## Starter Kit

免费：`shadcn-landing-page` + 主题生成器。
付费：ShipAny / MKSaaS / MakeKit / SupaStarter / Shipfast / SaasyKit（买前搜优惠码）。

不要每次从零写导航、首屏、定价、支付、登录、政策页、邮件、统计。做 2–3 个站后，把这些固化成自己的模板；新需求只改核心功能 + 文案 + Key。

## 四次对话开发法

| 对话 | 目的 | 工具 |
| --- | --- | --- |
| 1 | 生成需求文档（API Key、示例代码、输入/输出、错误） | ChatGPT |
| 2 | 生成 MVP 原型，对比选最好 | v0 / Bolt / Lovable |
| 3 | 合并进模板，统一风格 | Cursor |
| 4 | 批量改文案/SEO/多语言/部署脚本 | Claude Code |

需求文档提示词：

```text
主要能力是【核心功能】。技术栈 Next.js + TypeScript，使用模型【模型名】。
参考文档：【API 文档链接】。
文档必须包含：API KEY 占位、示例代码、示例输入、示例输出、错误处理。
你是世界上最棒的设计师和产品经理，请生成需求文档。
```

## 防坑

- API 文档过时：用 Context7 MCP 或官方最新文档；
- 一次让 AI 改太多：先对齐颗粒度，分步执行；
- 只做 UI：额度、错误、成本、滥用控制一起做；
- 把 secret 传给 Client Component：只有 `NEXT_PUBLIC_*` 能进浏览器；
- 忽略移动端：海外移动流量占一半。

## 模板沉淀清单

- [ ] 导航/页脚/首屏/定价/FAQ 组件
- [ ] 登录/支付/邮件/额度/错误页
- [ ] SEO：metadata、sitemap、robots、canonical、hreflang、JSON-LD
- [ ] 统计事件：访问、使用、成功、注册、付费
- [ ] 政策页模板（Privacy/Terms/Refund）
- [ ] 部署脚本与回滚
- [ ] 安全检查（preflight、密钥白名单）

## 小结

技术栈和模板的目标是压缩重复劳动，把时间留给核心功能与验证。先用成熟模板跑通一个站，再把导航、支付、政策页、SEO、统计和部署固化成自己的模板；每多做一个站，只改核心功能、文案和关键配置。

**相关阅读**

- [独立开发 30 天上线 SOP：从需求验证到第一笔收入的完整闭环](/post/2026/12/seo_overseas_handbook_07_30_day_sop/)
- [海外工具站上线前检查清单：域名、支付接入、安全与 Go/No-Go](/post/2026/12/seo_overseas_handbook_09_launch_checklist_payments/)
