+++
title = "附录 D：来源、方法与限制"
date = 2026-12-24T05:20:00+08:00
draft = false
author = "simons"
type = "reference"

categories = ["商业", "增长"]
tags = ["SEO", "方法论", "出海", "来源说明"]
series = "SEO 出海手册"
weight = 0

description = "《SEO 出海手册》的方法与数据来源说明：交代文本语料、PDF、图片 OCR、视频转写等来源与处理管线，数字口径与版权原则，以及本书方法的适用范围和局限，帮助读者正确理解案例数据。"
summary = "《SEO 出海手册》的方法与数据来源说明：交代文本语料、PDF、图片 OCR、视频转写等来源与处理管线，数字口径与版权原则，以及本书方法的适用范围和局限，帮助读者正确理解案例数据。"
keywords = ["SEO 手册", "数据来源", "方法论", "版权", "限制"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

## 来源

- 哥飞 2023–2026 公众号文章、知识库 `SOP主线`、`MOC`、概念卡片、操作指南、月度汇编；
- 2026 年 7–10 月产品/渠道/支付/案例复盘；
- 2026 年 5 月社群安全与 SEO 讨论（密钥泄露、Nginx、支付停服、首页聚焦、页面质量门禁）；
- 53 个 SEO/GEO Skill 的方法框架；
- 对真实站点（如 `inklettering.com`）的审计、内容简报、AdSense 检查；
- 本书配套 skill 的参考文件与 CLI。

## 文本语料

- 已解压全部压缩包：md5 去重后 25 个唯一归档，约 12GB；
- 已索引文本文档：4284 篇（Markdown/HTML/TXT/CSV/JSON/OCR/聊天/转写），约 5278 万字符；
- 已提取 PDF：327 个唯一 PDF（约 88 万字符；120 个扫描件/截图 PDF 无文本层）；
- 图片/扫描页 OCR：2383 个文档，约 114 万字符（2231 张文章图 + 152 个扫描 PDF 页）；
- 图片：去重后约 1.5 万张（含头像/聊天图）；重点文章图已 OCR；
- 视频：去重后 136 个，约 32GB、约 77 小时；已用 ffmpeg + whisper.cpp 转写，进度见附录 F；
- 聊天/社群归档：已解压，HTML/文本进入语料；分页 HTML 已用无头浏览器渲染，9 个归档成功提取（单档最多约 119 页/67 万字符）；部分页面因框架分离/超时未能逐页渲染。仅用于统计与提炼，不把原文复制进书；

## 管线

```text
tools/extract_archives.py   # 解压 + md5 去重
tools/extract_pdf_text.py   # PDF 文本 + 扫描件标记
tools/index_corpus.py       # Markdown/HTML/TXT → 去重语料
tools/build_ocr_list.py     # 选重点图片
tools/ocr_images.swift      # macOS Vision OCR
tools/inventory_media.py    # 图片/视频统计
tools/analyze_corpus.py     # 术语/高频问句
tools/build-book.mjs        # 生成 books/SEO-出海手册/dist
.githooks/pre-commit        # 提交前重建书
```

## 来源与版权

- 原文、案例与社群内容版权归原作者/原平台；本书是方法整理与实践笔记，不替代原文，也不大量复制原文。
- 引用案例时保留“原文口径/日期”的提示；需要细节请回到原文与知识库。
- 书中的模板、清单与代码示例可按 MIT 使用；第三方工具/平台内容遵循其许可。
- 不把他人的付费内容、聊天记录原文或个人信息二次分发。

## 数字口径

- 收入/流量/付费率来自原文发布时点，可能含估算；
- 不同文章口径可能不同，不取平均；
- 案例数字只用于理解结构，不是承诺；
- 工具价格、平台规则、算法权重会变，以官方当期为准。

## 方法

1. 按内容哈希去重归档；
2. 文本索引：HTML 去标签、PDF 提取文本、按内容哈希去重；
3. 以知识库 MOC/SOP 为骨架，月度汇编与原文为证据；
4. 将可执行步骤固化为 skill 参考与 CLI；
5. 用真实站点跑审计/AdSense/简报，记录限制。

## 限制

- 未对 3 万张图片逐张 OCR；未对 300+ 视频逐条转写；
- 聊天归档只作线索，未逐句验证；
- 部分 PDF 是网页截图，无文本层；
- 没有真实 GSC/关键词工具数据时，不做具体词决策；
- 本书不构成法律、税务、投资或收入承诺。

## 如何更新

1. 新增一期内容，先读 MOC/SOP 变化与月度汇编；
2. 只有新方法/新数字/新案例才进书；
3. 案例标注日期/口径；平台规则标注来源；
4. 同步更新 skill 参考、CLI、测试；
5. 运行 `node tools/build-book.mjs` 或提交时由 git hook 重建。

---

上一篇：[附录 C：术语表](/post/2026/12/seo_overseas_handbook_appendix_c_glossary/) ｜ 下一篇：[附录 E：社群高频问答](/post/2026/12/seo_overseas_handbook_appendix_e_community_faq/)

