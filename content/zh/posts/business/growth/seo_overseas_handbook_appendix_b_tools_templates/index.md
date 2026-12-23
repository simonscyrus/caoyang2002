+++
title = "SEO 出海工具、模板与命令速查手册"
date = 2026-12-24T05:24:00+08:00
draft = false
author = "simons"
type = "reference"

categories = ["商业", "增长"]
tags = ["SEO", "工具", "模板", "出海"]
series = "SEO 出海手册"
weight = 0

description = "SEO 出海常用工具、模板与命令速查：汇总常用 CLI 命令、研究模板文件、关键词与竞争数据源、成本参考，以及需求文档、内容简报和 GSC 复盘三套可直接复制的提示词模板。"
summary = "SEO 出海常用工具、模板与命令速查：汇总常用 CLI 命令、研究模板文件、关键词与竞争数据源、成本参考，以及需求文档、内容简报和 GSC 复盘三套可直接复制的提示词模板。"
keywords = ["SEO 工具", "模板", "CLI", "提示词", "数据源"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

这是一份 SEO 出海常用工具、模板与命令速查：包含 `seo` CLI 命令、研究模板文件、关键词与竞争数据源、常见成本参考，以及需求文档、内容简报和 GSC 复盘三套可直接复制的提示词模板。

## B1. CLI 命令

| 命令 | 作用 |
| --- | --- |
| `seo analyze <csv>` | 关键词清洗、聚类、页面规划 |
| `seo prompt --from <dir>` | 输出需求分析提示词 |
| `seo scaffold <dir>` | 生成静态站骨架 |
| `seo build <dir>` | 重建 HTML/sitemap/robots |
| `seo check [dir] --deploy` | 提交/部署前自检 |
| `seo deploy [dir] --dry-run` | 部署到 Cloudflare |
| `seo verify <url>` | 上线后冒烟测试 |
| `seo audit <url>` | 技术/页面/内容/GEO/内链审计 |
| `seo adsense <url>` | AdSense 可投放审计 |
| `seo gsc <dir/file>` | GSC 数据：机会/掉量/冲突/品牌 |
| `seo validate` | KGR/ROI/回本/决策 |
| `seo brief "<主词>"` | 内容简报 + 竞品结构 |
| `seo schema <type>` | 生成/校验 JSON-LD |
| `seo psi <url>` | CWV/Lighthouse |
| `seo logs <file>` | 日志/爬虫/404 |
| `seo migrate <csv>` | 迁移 301 检查 |
| `seo report <dir>` | 合并 audit+gsc 出报告 |
| `seo route "<问题>"` | 选择最短工作流 |
| `seo sources [--stage]` | 数据源目录 |

## B2. 模板文件

| 文件 | 用途 |
| --- | --- |
| `research/keywords.csv` | 原始关键词（工具/地区/日期） |
| `research/analysis/pages.md` | 页面清单 |
| `research/audit/AUDIT.md` | 站点审计 |
| `research/adsense/ADSENSE.md` | AdSense 检查 |
| `research/gsc/GSC.md` | GSC 分析 |
| `research/briefs/BRIEF-*.md` | 内容简报 |
| `research/portfolio.csv` | 多站组合 |
| `docs/RESEARCH.md` | 需求验证 |
| `docs/SEO-PLAN.md` | 关键词→URL/内链 |
| `docs/COMPETITOR-ANALYSIS.md` | 功能矩阵/差异化 |
| `docs/AUDIT.md` | 修复顺序 |
| `docs/GSC-PLAYBOOK.md` | 机会/掉量/冲突处理 |
| `docs/YMYL.md` | 合规/参数/审校 |
| `docs/I18N.md` | 多语言/审校 |

## B3. 数据源

- 关键词：Ahrefs、Semrush、Google Trends、Keywords Everywhere、AITDK、Similarweb、爱站/站长之家；
- 竞争：Ahrefs、Semrush、Similarweb、Wappalyzer；
- 域名：RDAP、NameBeta、Cloudflare Registrar、Porkbun；
- 收录：GSC、Bing Webmaster、IndexNow；
- 分析：GA4、Clarity、Cloudflare Analytics、PostHog；
- 支付：Stripe、Creem、PayPal；
- 部署：Vercel、Cloudflare Workers/Pages；
- 邮件：Zoho Mail；
- 性能：PageSpeed Insights、Lighthouse、GTmetrix。

## B4. 成本参考（会变，以结账页为准）

| 项目 | 量级 |
| --- | --- |
| 域名 | $8–15/年（看后缀/续费） |
| 托管 | Vercel/Cloudflare 免费额度起 |
| 数据库/登录 | Supabase/Neon 免费额度起 |
| 邮箱 | Zoho 免费版/低价 |
| AI API | 按量，先设预算 |
| 外链/投放 | 可控，先小额测试 |
| 工具订阅 | Semrush/Ahrefs 按需 |

## B5. 提示词模板

**需求文档**

```text
主要能力是【核心功能】。技术栈 Next.js + TypeScript，使用模型【模型名】。
参考文档：【API 文档链接】。
文档必须包含：API KEY 占位、示例代码、示例输入、示例输出、错误处理。
你是世界上最棒的设计师和产品经理，请生成需求文档。
```

**内容简报**

```text
你是 SEO 内容策略师。主词【X】，目标用户【Y】，页面类型【tool/comparison/guide】。
请输出：搜索意图、H2 结构、每节要点、必备数据/示例、FAQ、内链、CTA、质量门禁。
不要编造数字；缺失写“未知”。
```

**GSC 复盘**

```text
以下是 GSC 导出（日期/地区/语言）。请拆分品牌/非品牌，找机会词、掉量页、
关键词冲突、新增词；每个结论给证据（点击/展现/CTR/排名）与下一步动作。
不要编造数据。
```

## 小结

工具和模板的意义是减少重复劳动、统一交付质量，而不是替代判断。先用最少的工具跑通一次流程，再把有效的模板沉淀到自己的项目目录；成本数字与工具价格会变化，使用前以官网结账页为准；所有提示词输出都要用真实数据和人工审核验证。

**相关阅读**

- [海外工具站上线与发布检查清单：从需求验证到安全审计](/post/2026/12/seo_overseas_handbook_appendix_a_checklist/)
- [SEO 与 GEO 术语表：关键词、技术、外链与变现名词速查](/post/2026/12/seo_overseas_handbook_appendix_c_glossary/)
