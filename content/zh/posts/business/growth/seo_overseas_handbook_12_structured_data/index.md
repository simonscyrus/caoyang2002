+++
title = "结构化数据与富媒体结果：Schema.org、JSON-LD 与 GEO 的关系"
date = 2026-12-24T06:06:00+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["商业", "增长"]
tags = ["SEO", "结构化数据", "Schema", "富媒体"]
series = "SEO 出海手册"
weight = 0

description = "结构化数据是 SEO 的补充而非替代。本文讲清 Schema.org 的生成原则、常见类型与必填字段、JSON-LD 生成命令、富媒体结果资格、与 GEO 的关系及校验清单，帮助页面拿到更丰富的搜索展示。"
summary = "结构化数据是 SEO 的补充而非替代。本文讲清 Schema.org 的生成原则、常见类型与必填字段、JSON-LD 生成命令、富媒体结果资格、与 GEO 的关系及校验清单，帮助页面拿到更丰富的搜索展示。"
keywords = ["结构化数据", "JSON-LD", "Schema", "富媒体结果", "SEO"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

结构化数据能让搜索引擎和 AI 更清楚地理解页面，但它只是补充，不是排名捷径。本文讲解 Schema.org 的生成原则、常见类型与必填字段、JSON-LD 生成命令、富媒体结果资格，以及结构化数据与 GEO 的关系和校验清单。

## 原则

- 只标记页面真实可见的内容；
- 按页面类型选 schema，不堆无关类型；
- JSON-LD 与可见内容一致；
- 不编造评分、评论、价格、库存、作者；
- 用 Rich Results Test / Schema Validator 验证。

## 类型与必填

| 类型 | 必填 | 页面 |
| --- | --- | --- |
| WebSite | name, url | 首页 |
| Organization | name, url | 全站/About |
| Article | headline, url | 博客/教程 |
| FAQPage | mainEntity（≥1 问答） | 有真实 FAQ 的页 |
| HowTo | name, step | 步骤教程 |
| BreadcrumbList | itemListElement | 内页 |
| Product | name | 商品/套餐 |
| SoftwareApplication | name, applicationCategory, operatingSystem | 工具/SaaS |
| LocalBusiness | name, address | 本地门店 |
| ItemList | itemListElement | 榜单/目录 |
| Person | name | 作者页 |
| VideoObject | name, description, thumbnailUrl, uploadDate | 视频页 |

## 生成命令

```bash
seo schema faq --data faq.json --out faq.jsonld
seo schema article --name "How to invoice" --url https://example.com/a --author "Ada" --datePublished 2026-01-01 --html
seo schema localbusiness --data biz.json
```

## 富媒体资格

- FAQ：Google 已减少商业站 FAQ 展示，但仍有助于理解；不要为富媒体编 FAQ；
- HowTo：步骤必须与页面一致；
- Product：价格/库存/评分必须真实；无评价不要写 aggregateRating；
- LocalBusiness：NAP 与 GBP 一致；
- Video：缩略图可访问、时长真实。

## 与 GEO 的关系

AI 搜索主要依赖 SSR 文本 + 结构清晰 + 来源可验证；schema 是补充，不是替代。答案块、定义句、对比表、编号步骤比堆 schema 更有效。

## 校验清单

- [ ] JSON 可解析
- [ ] 必填字段齐全
- [ ] 与可见内容一致
- [ ] 无编造评价/作者/日期
- [ ] Rich Results Test 通过
- [ ] 多语言 `inLanguage` 一致

## 小结

结构化数据的第一原则是“标记真实可见的内容”。只为页面确实包含的信息选择合适类型，不编造评分、评论、价格或作者；发布前用 Rich Results Test 验证 JSON-LD，并与页面可见内容逐项对照。做好内容与 SSR，再让 schema 做锦上添花。

**相关阅读**

- [内容质量门禁：识别 AI 痕迹、建立 E-E-A-T 与 Helpful Content 自检](/post/2026/12/seo_overseas_handbook_11_content_quality_eeat/)
- [多语言 SEO 与本地化实战：URL 结构、hreflang、RTL 与本地关键词](/post/2026/12/seo_overseas_handbook_13_multilingual_localization/)
