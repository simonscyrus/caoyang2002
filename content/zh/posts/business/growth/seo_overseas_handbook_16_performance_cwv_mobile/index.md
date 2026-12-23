+++
title = "16. 性能、Core Web Vitals 与移动端"
date = 2026-12-24T05:58:00+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["商业", "增长"]
tags = ["SEO", "Core Web Vitals", "性能优化", "移动端"]
series = "SEO 出海手册"
weight = 0

description = "体验指标直接影响排名与转化。本章给出 LCP、CLS、INP 的目标值与优化方法，讲解移动端适配、PageSpeed Insights 与 CrUX 的测量口径，并给出从高收益到低成本的性能优化顺序。"
summary = "体验指标直接影响排名与转化。本章给出 LCP、CLS、INP 的目标值与优化方法，讲解移动端适配、PageSpeed Insights 与 CrUX 的测量口径，并给出从高收益到低成本的性能优化顺序。"
keywords = ["Core Web Vitals", "LCP", "CLS", "INP", "性能优化", "PSI"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

## 目标

| 指标 | 目标 | 说明 |
| --- | --- | --- |
| LCP | <2.5s | 最大内容绘制 |
| INP | <200ms | 交互到下次绘制 |
| CLS | <0.1 | 累积布局偏移 |
| 首屏 JS | <200KB gzip | 预算 |
| 单图 | <200KB | 优先 AVIF/WebP |

## LCP

- 首屏大图/字体预加载；
- 图片压缩、CDN、正确尺寸；
- 静态生成/ISR，减少服务端等待；
- 不要在首屏塞大视频/大图标库。

## CLS

- 图片/广告位声明宽高；
- 字体 `font-display: swap`，减少布局跳动；
- 不要动态注入内容到首屏上方；
- 用 CSS `contain`/固定尺寸。

## INP

- 拆分长任务；
- 第三方脚本 defer/延后；
- 工具逻辑按需加载；
- 不在首屏跑大计算。

## 移动端

- 首屏可见价值 + 主 CTA；
- 表单标签常显、按钮可点；
- 不做横向滚动；
- 弹窗/Cookie 墙不挡内容；
- 用真实设备测试。

## 测量

```bash
seo psi https://example.com --out research/psi
seo psi --file lighthouse.json --out research/psi
```

匿名 PSI 可能被限流，可设 `PSI_API_KEY`。Lighthouse 是实验室数据，真实用户以 CrUX/GSC 为准。

## 优化顺序

1. 先修 LCP（首屏资源）；
2. 再修 CLS（尺寸/字体）；
3. 再修 INP（JS/长任务）；
4. 每次只改一类，重跑对比；
5. 不为分数牺牲内容与转化。

下一章：GSC 诊断与页面质量门禁。

---

上一篇：[15. 抓取、索引与站点结构](/post/2026/12/seo_overseas_handbook_15_crawling_indexing_site_structure/) ｜ 下一篇：[17. GSC 三级诊断与页面质量门禁](/post/2026/12/seo_overseas_handbook_17_gsc_diagnostics_quality_gate/)

