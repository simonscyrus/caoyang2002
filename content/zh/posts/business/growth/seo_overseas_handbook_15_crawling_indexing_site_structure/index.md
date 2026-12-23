+++
title = "15. 抓取、索引与站点结构"
date = 2026-12-24T06:00:00+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["商业", "增长"]
tags = ["SEO", "技术 SEO", "抓取索引", "站点结构"]
series = "SEO 出海手册"
weight = 0

description = "内容再好，抓取、索引或站点结构断了也白费。本章系统梳理 robots.txt、sitemap、canonical 与 noindex、状态码、JS 渲染、站点结构与技术审计，帮你排查页面为什么不被搜索引擎收录。"
summary = "内容再好，抓取、索引或站点结构断了也白费。本章系统梳理 robots.txt、sitemap、canonical 与 noindex、状态码、JS 渲染、站点结构与技术审计，帮你排查页面为什么不被搜索引擎收录。"
keywords = ["抓取", "索引", "robots.txt", "sitemap", "canonical", "技术 SEO"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

## 三个层次

```text
可抓取 → 可索引 → 可排名
```

任何一层断了，内容和外链都白费。

## robots.txt

- 不要 `Disallow: /`；
- 不要误屏蔽 CSS/JS/图片；
- 放行 Googlebot/Bingbot；
- 放行 AI 搜索 bot（OAI-SearchBot、PerplexityBot、Claude-SearchBot 等），训练型按策略；
- 声明 sitemap；
- Cloudflare Block AI bots/Bot Fight Mode 可能误封 CCBot 与搜索 bot，部署后用真实 UA 复核。

## sitemap

- 只含 200 可索引页；
- `lastmod` 真实；
- 多语言带 alternates；
- 大站拆分，单文件 <50k URL / <50MB；
- 提交 GSC/Bing；
- 不要把 noindex/404/重定向页放进去。

## canonical 与 noindex

- 每页自指 canonical；
- 参数/筛选/分页指向主列表；
- 草稿/薄页可以 noindex，但不要同时进 sitemap；
- 跨域 canonical 必须是有意合并；
- 政策页建议 index、至少可公开访问。

## 状态码

| 状态 | 用途 |
| --- | --- |
| 200 | 正常 |
| 301/308 | 永久迁移 |
| 302/307 | 临时，不要长期 |
| 404 | 不存在 |
| 410 | 永久删除 |
| 5xx | 服务器错误，优先修 |

避免软 404（不存在页返回 200）、多跳重定向、循环重定向。

## 渲染

- 关键答案、价格、参数、工具说明必须在服务端 HTML 可见；
- 不要只靠客户端 JS/图片/Canvas/JS 滑块/登录后；
- 用 `curl -sL <url>` 或禁用 JS 检查；
- 多语言 `lang/dir` 服务端输出；
- 前端路由要有可抓取的内链与稳定 URL。

## 站点结构

- Hub-spoke：一个主题一个 hub，spoke 互链回 hub；
- 每页 ≥3 个相关内链；重要页 3 次点击内可达；
- 锚文本多样，避免全站同一精确词；
- 定期查孤岛页、点击深度、死链；
- 首页聚焦一个主意图，其他功能用独立内页。

## 技术审计命令

```bash
seo audit https://example.com --out research/audit
seo logs access.log --out research/logs
seo migrate mapping.csv --out research/migrate
```

下一章：性能与 Core Web Vitals。

---

上一篇：[14. 程序化页面与新词](/post/2026/12/seo_overseas_handbook_14_programmatic_pages_new_terms/) ｜ 下一篇：[16. 性能、Core Web Vitals 与移动端](/post/2026/12/seo_overseas_handbook_16_performance_cwv_mobile/)

