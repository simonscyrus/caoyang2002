+++
title = "AI 工具站需求挖掘（理论篇）：新词、老词判断标准与找词方法论"
date = 2026-12-24T01:30:00+08:00
draft = false
author = "simons"
type = "article"

categories = ["商业", "增长"]
tags = ["SEO", "关键词研究", "需求挖掘", "出海"]
series = "AI 编程产品出海"
weight = 0

description = "做 AI 工具站，第一步是找到值得做的需求。本文系统讲解新词挖掘与老词挖掘两条路径：从词根准备、Google Autocomplete、Trends Benchmark、SERP 与社媒交叉验证，到 5 问判断链、分级标准与踩坑清单。"
summary = "做 AI 工具站，第一步是找到值得做的需求。本文系统讲解新词挖掘与老词挖掘两条路径：从词根准备、Google Autocomplete、Trends Benchmark、SERP 与社媒交叉验证，到 5 问判断链、分级标准与踩坑清单。"
keywords = ["SEO", "关键词研究", "需求挖掘", "AI 工具站", "Google Trends"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

想做一个 AI 工具站、内容站或小游戏站，最难的不是写页面，而是判断：做什么方向、有没有人搜、竞争强不强、新站能不能切进去。这些问题最终都指向同一件事——找到真实需求，并判断自己能不能切进去。

本文是「AI 编程产品出海 · 需求挖掘手册」的理论篇，系统讲解 AI 工具站的赚钱模式、搜索意图、术语体系，以及新词挖掘与老词挖掘两条路径、判断标准、分级方式和踩坑清单。读完你就能独立完成一次从零到结论的方向筛选。

> 适用对象：想做一个工具站/内容站但不知道"做什么方向"的人，无论是 AI 工具站、小游戏站、游戏工具站还是资讯站，不管你是完全没接触过 SEO，还是有经验但缺少系统化的选词方法。

> 读完你能做到：从零完成一次完整的方向筛选，判断一个方向值不值得做、竞争打不打得过、能不能赚到钱（付费或广告），最终交付 一份"值得做 / 可观察 / 不值得做"的三段式结论表。

---

## 从零发现一个值得做的方向

### 开篇：AI 工具站是什么 + 怎么赚钱 + 找词在找什么

#### 先看一个具体的 AI 工具站长啥样

打开浏览器访问 https://tattoo.ai/ai-create 页面上一个文本框，你输入 "a wolf howling at the moon， black and white， tribal style"，点生成按钮，几秒后它给你返回几张纹身风格的图片。不用安装，做完就走。

![打开浏览器访问 https://tattoo.ai/](images/ai_tool_site_demand_mining_theory-01.webp 'CAPTION="none" STYLE="shadow"')

> 这就是一个典型的 AI 工具站，全网现在有成千上万个这种站：

- remove.bg / removal.ai 一键抠图

- claid.ai 商品图批量美化

- headshotphoto.io / headshotmaster.io AI 证件照

- ...

每个站都只做一件事，解决一类用户的一个具体需求。 做 AI 工具站 = 选一个具体需求 + 做一个只解决这件事的页面 + 用 SEO 让有这个需求的人搜到你。

#### AI 工具站怎么赚钱

模式 1 · Freemium（免费 + 付费）

免费用户可以做基础功能（比如每天 3 张），想要更多次数、更高清、批量处理就要升级到 Pro。

例子：Tattoogen 免费能生成几张，Pro $9.9/月解锁无限生成。

![例子：Tattoogen 免费能生成几张，Pro $](images/ai_tool_site_demand_mining_theory-02.webp 'CAPTION="none" STYLE="shadow"')

模式 2 · 订阅制

直接月付/年付，不做免费版，或者免费版非常鸡肋。

例子： headshotphoto.io $34 获取 40 张不同的头像照。

![例子： headshotphoto.io $34 获](images/ai_tool_site_demand_mining_theory-03.webp 'CAPTION="none" STYLE="shadow"')

模式 3 · 广告变现（AdSense 模式）

工具完全免费，页面挂 Google 广告。流量够大就能靠广告赚钱。

这条路最适合"用户付费意愿低但流量容易跑起来"的品类，免费涂色图、小游戏、免费头像生成、免费壁纸下载等等。

#### "找词"到底是在找什么

做 AI 工具站会遇到四个问题：

- 做什么方向？

- 有人搜吗？

- 竞争强不强？

- 新站能不能打进去？

这四个问题本质上只有一个： 这个方向背后，有没有真实需求、我能不能切进去。

所以"找词"不是在找一个字符串，而是在 挖需求。

真实需求藏在两个地方，这就是本章你要学的两条路径：

| 路径 | 它在找什么 |
| --- | --- |
| 路径一 · 新词挖掘 | 还没起量、正在形成的需求 |
| 路径二 · 老词挖掘 | 已经起量、但还有切口的需求 |

> 一句话核心：不是先问"这个词大不大"，而是先问"这个方向有没有真实需求、我能不能切进去"。

#### 必要的术语科普

第一次接触 SEO 找词？先过一遍这些术语，后面全部会用到：

| 术语 | 什么意思 |
| --- | --- |
| SERP | Search Engine Results Page |
| Volume | 月搜索量 |
| KD / Difficulty | 关键词难度 |
| CPC | Cost Per Click |
| niche_friendly | 对小站友好（利基市场） |
| 词根 | Seed word / Root |
| 长尾词 | Long-tail keyword |
| 窗口期 | Window period |

#### 搜索意图

> 同一个 Google 搜索框，不同的人搜不同的词，动机完全不一样。这些不同的动机叫 搜索意图 （Search Intent）。

> 为什么意图决定一切？因为 意图决定了搜这个词的人到底想要什么、你做什么页面能接住他、能不能赚到他的钱。意图没对上，再好的 SEO 也白搭，你做了一个工具页，用户搜进来却是想看教程，看两秒就走，连广告都来不及展示。

四种搜索意图

| 意图 | 用户想做什么 | 典型词 |
| --- | --- | --- |
| Informational 信息型 | 学一个知识点 | what is ai、how does stable diffusion work |
| Navigational 导航型 | 直接去某个特定品牌 | chatgpt login、midjourney pricing |
| Commercial 商业调查型 | 比较几个方案后再决定 | best ai tattoo generator、xxx vs yyy |
| Transactional 交易型 | 现在就要用 | ai tattoo generator free、remove background online |

![四种搜索意图](images/ai_tool_site_demand_mining_theory-04.webp 'CAPTION="none" STYLE="shadow"')

#### 怎么判断词的意图

> 三个方法交叉看：

1. 看词本身：含 free / online / tool / generator / maker / remover 多半是 Transactional；含 how to / what is / why / tutorial 多半是 Informational

1. 看 SERP 页面类型：前 10 名都是工具页 = Transactional；都是博客 / 教程 = Informational

1. 看 Semrush Intent 标签：Keyword Overview 里直接标注 I / N / C / T

> 做 AI 工具站， 主做 Transactional，可以做 Commercial（评测页引流），其他两种（Informational / Navigational）直接排除。

#### 两条路径：新词 vs 老词

> 你已经知道只做 Transactional 词了。但同样是 Transactional 词，有的刚冒出来还没起量（新词），有的已经是成熟赛道（老词）， 挖法和判断完全不同，所以分两条路走。

两条路径对比

| 维度 | 新词挖掘 | 老词挖掘 |
| --- | --- | --- |
| 在抓什么 | "风刚起来"的需求 | "这块肉还能不能吃到" |
| 数据状态 | 搜索量往往 0 或很小，KD / CPC 没参考价值 | volume / KD / CPC 都成熟可查 |
| 核心工具 | 词根组合 + Google Autocomplete + Google Trends + 社媒 | AI 工具导航站排行榜 + Similarweb + Semrush |
| 判断靠什么 | 信号密度 （多渠道反复出现、用户表达收敛） | 数据 + SERP （量级、难度、竞品格局） |
| 优点 | 竞争还没成型、进场早 | 数据清楚、商业信号明确 |
| 风险 | 噪音多，可能只是社区讨论热点不是真需求 | 容易被大站锁死，切口难找 |
| 适合抓的产物 | 新品类命名、新工作流表达、新痛点描述 | 稳定搜索词、已有转化路径的需求词 |

![两条路径对比](images/ai_tool_site_demand_mining_theory-05.webp 'CAPTION="none" STYLE="shadow"')

> 重要提醒：两条路径 不要混在一起跑。否则一定会出现用老词标准要求新词（"volume 这么低不做"）或者用新词感觉判断老词（"我觉得会火就做"）这类错误。

### 需求挖掘：新词与老词两条路径

#### 新词挖掘

> 新词挖掘的核心是： 通过词根扩展和 Google Trends 发现候选方向，再通过 SERP 和社媒交叉确认背后的真实需求。

![新词挖掘的核心是： 通过词根扩展和 Google T](images/ai_tool_site_demand_mining_theory-06.webp 'CAPTION="none" STYLE="shadow"')

#### 第一步 · 准备词根

词根是所有扩词的"基础零件"。AI 工具站的词根分两类，组合起来就是候选方向：

- 工具型词根 （动作）：generator / remover / editor / converter / detector / enhancer / summarizer / translator / maker / cleaner ...

- 媒介型词根 （对象）：photo / image / video / text / audio / pdf / voice / face / background / logo / icon ...

- 任意组合：photo × enhancer → ai photo enhancer，video × generator → ai video generator，background × remover → ai background remover

一轮准备 20～50 个词根、组合出 50～200 个种子词就够用。不用追求全，后面的扩词和趋势判断会帮你自动筛掉大部分。

127 个完整词根

```text
action,advisor,agent,ai,analyzer
anime,answer,art,assistant,audio
avatar,best,builder,calculator,cartoon
cataloger,character,chart,chat,cheat
checker,clue,code,coloring page,comparator
compiler,composer,connector,constructor,convert
converter,crawler,creator,dashboard,designer
detector,diagram,directory,downloader,editor
emoji,enhancer,evaluator,example,explorer
extractor,face,faq,figure,filter
finder,font,format,generator,graph
guide,helper,hint,how to,humanizer
icon,ideas,illustration,image,interior design
interpreter,layout,list,logo,maker
manager,meme,model,modifier,monitor
music,navigator,notifier,online,optimizer
paraphraser,pattern,photo,picture,planner
portal,portrait,processor,product photo,receiver
recommend,recorder,resources,responder,restorer
review,sample,scheduler,scraper,sender
simulator,solver,song,sound,speech
starter,studio,style,summarizer,summary
syncer,tattoo,template,tester,text
tool,top,tracker,transcriber,translator
uploader,upscaler,verifier,video,viewer
voice,writer
```

#### 第二步 · 扩词：把种子词变成一片候选词

> 一个种子词扩出来能变成几十甚至上百个相关词，这些才是后面要判断的对象。

方式 A · Google Autocomplete（免费，最直接）

在 Google 搜索框输入种子词， 不要按回车，看下拉框里弹出的建议词。这些都是 真实用户已经在搜的词，可信度最高。

下面以 ai video generator 为例来进行演示：

![下面以 ai video generator 为例来](images/ai_tool_site_demand_mining_theory-07.webp 'CAPTION="none" STYLE="shadow"')

小技巧：前面加 a / b / c ... z、或加介词 for / with / from / without，可以拉出更多下拉建议。

> 新术语：Autocomplete = Google 搜索框的自动补全，它会根据真实用户搜索频率弹出建议词。

方式 B · Google Trends Rising Queries（免费，发现正在涨的词）

去 Google 趋势 输入种子词 → 下拉到 "Related queries" 一栏 → 切到 "Rising"，这一栏列的是近期搜索增长最快的相关词，是新词挖掘的金矿。

下面以 ai image edit 为例来进行演示，打开 https://trends.google.com/trends/，在输入框中输入 ai image edit，然后回车，就可以看到下面的图示。

![下面以 ai image edit 为例来进行演示](images/ai_tool_site_demand_mining_theory-08.webp 'CAPTION="none" STYLE="shadow"')

![下面以 ai image edit 为例来进行演示](images/ai_tool_site_demand_mining_theory-09.webp 'CAPTION="none" STYLE="shadow"')

> 新术语：Rising = Google Trends 里被标记为"搜索量上升最快"的词。

方式 C · AI 辅助扩词

把种子词喂给 ChatGPT / Claude，让它从"应用场景、用户人群、使用动作、输入输出类型"四个角度各扩 15 个长尾词。

这里以 ChatGPT 为例给大家进行演示

提示词：

```text
请帮我把ai image edit这个词，从应用场景、用户人群、使用动作、输入输出类型四个角度各扩 15 个长尾词
```

![提示词](images/ai_tool_site_demand_mining_theory-10.webp 'CAPTION="none" STYLE="shadow"')

> 提醒：AI 扩出来的词不一定真实存在，会有幻觉。AI 扩词必须和 Autocomplete / Trends 交叉，AI 扩出的词只有在 Autocomplete 或 Rising 里能看到相关迹象才算数。单纯靠 AI 扩词会扩出一堆没人搜的幻觉词。

经过这一步，你手上应该有一份几十到一百多的候选词列表。

#### 第三步 · Google Trends + Benchmark：看趋势

到这一步你会发现候选词很多，看起来都像机会； 但绝大多数其实是噪音。最快的淘汰方法是 Benchmark 基准对比。

做法：打开 Google Trends，把你的候选词和一个"已知爆发过的参照词"（比如 gpts、 notion ai、 sora） 放在同一张图里对比，看你的候选词曲线是在上升，还是下降。

![做法 ：打开 Google Trends，把你的候选](images/ai_tool_site_demand_mining_theory-11.webp 'CAPTION="none" STYLE="shadow"')

![做法 ：打开 Google Trends，把你的候选](images/ai_tool_site_demand_mining_theory-12.webp 'CAPTION="none" STYLE="shadow"')

| 你看到的 | 怎么判断 |
| --- | --- |
| 曲线开始有明显斜率，达到基准词的 10%～30% | ✅ 起势，值得继续 |
| 曲线有小波动但整体平直 | ⚠️ 弱起势，留观察 |
| 完全贴地，看不出斜率 | ❌ 淘汰 |

> 提醒 · 为什么先做 Benchmark：后面的步骤（SERP 实测、社媒扫描）都要花时间。如果一个方向连最基本的 Trends 起势都没有，继续下去就是浪费。先花 2 分钟对比基准词，把没苗头的方向砍掉。

#### 第四步 · SERP + 社媒交叉确认：找到搜索意图背后的真实需求

> 起势只是表象，这一步要确认的是： 这个词背后，用户真正想解决什么问题。两个动作， 先 SERP 后社媒，两边相互印证。

#### 先看 Google SERP（判断意图 + 窗口期）

![先看 Google SERP（判断意图 + 窗口期）](images/ai_tool_site_demand_mining_theory-13.webp 'CAPTION="none" STYLE="shadow"')

打开 无痕浏览器 （避免个性化结果干扰），把地区设到美国（或你的目标市场），搜这个候选词。前 10 名的结果你要回答三个问题：

问题 1 · 这些结果是什么类型？ 专门工具站 / 大站博客 / 教程 / 新闻 / 社媒链接？

- 工具站多 → 用户是在"找工具用"（Transactional）✅

- 博客教程多 → 用户是在"学东西"（Informational）❌ 不适合做工具站

问题 2 · 前 10 名里有没有 3+ 个专门做这件事的工具站？

- 有 → 窗口期已经关了，这个词已经进入老词阶段，要走老词路径去找切口

- 没有，前 10 名杂乱什么类型都混着 → 这就是窗口期。你做一个专门站就可能排进去

问题 3 · 搜索结果顶部有没有 AI Overview？

![问题 3 · 搜索结果顶部有没有 AI Overvi](images/ai_tool_site_demand_mining_theory-14.webp 'CAPTION="none" STYLE="shadow"')

- 没有 → ✅ 安全

- 有但只是列了几个推荐工具 → ✅ 影响小（好消息：Transactional 意图下大多是这种情况，因为 AI 摘要代替不了工具本身）

- 有完整的教程 / 答案 → ⚠️ 要谨慎，可能部分用户看完就走

> 新术语：AI Overview = Google 搜索结果顶部用 AI 直接生成的摘要块，有时会截流你的点击。

#### 再看社媒（判断需求真实性 + 用户表达收敛度）

Google 数据只能告诉你"有人搜"，但 为什么搜、搜了想干什么，要去社媒看。四个渠道：

| 渠道 | 看什么 |
| --- | --- |
| Reddit | 搜种子词和候选词，看相关 subreddit 有没有人问"有没有工具能做 XX"、"我是这样解决的" |
| Hacker News | 搜同一批词，看有没有技术讨论、有没有 Show HN 的开源项目 |
| GitHub | 有没有相关的开源项目、Star 数在涨，开源项目往往是需求起来的最早信号 |
| Product Hunt | 有没有已经上线的小工具、用户评价、月活状态 |

看完这一圈，你要能回答两个问题：

问题 1 · 这个需求在几个独立社区被独立提起？

- 一个帖子不算信号

- 跨社区复现（至少 2 个独立渠道） 才算真信号

问题 2 · 用户描述这个需求时用的词统一吗？

- 用户全在用同一个表达（比如都在说 ai tattoo generator）→ 表达收敛，搜索量会集中起来，好机会 ✅

- 用户各说各话（ai ink designer / tattoo drawer ai / neural tattoo maker）→ 表达未收敛，搜索量分散，还需要观察 ⚠️

> 提醒：社区热 ≠ 搜索热：HN 一个讨论帖 200 评论很热闹，但如果 Google Autocomplete 什么都没补全，说明讨论还没转化成搜索行为。只有 Autocomplete 开始出现相关补全、Google Trends Rising 开始出现这个词，才说明搜索行为正在形成。

#### 第五步 · 新词分级

把前四步的结果放一起，新词就能分出三档：

| 分级 | 满足条件 |
| --- | --- |
| ✅ 值得抢位 | Benchmark 有明显起势 + 至少 2 个独立社区复现 + Autocomplete 已出现相关补全 + 用户表达收敛 + SERP 杂乱（窗口期） |
| ⚠️ 值得观察 | Benchmark 弱起势 + 只有 1～2 个社区讨论 + Autocomplete 还没补全但 Trends Rising 已经出现 |
| ❌ 暂不行动 | Benchmark 无起势，或只有单一渠道讨论，或用户表达完全分散，或 SERP 已经被专门站占位 |

> 关键认知：新词不靠 volume 做判断。很多后来做成大站的方向，早期 volume 都是 0 或几十。新词靠的是信号密度，多个渠道同时在说同一个需求、且搜索行为正在形成，就是窗口期。volume 后面会跟上来。

#### 老词挖掘

第一件事 · 判断标准和新词完全不同

新词看信号，老词看数据 + SERP。别把新词那套"信号密度"的思维套到老词上，否则会把成熟赛道当成蓝海，或者把早就红海的方向硬说成"社区在讨论就是机会"。

第二件事 · 结构形态也和新词不同

新词是固定的五步流程， 老词没有固定流程， 它更像一门经验活，只有几种反复组合使用的姿势和工具。这一节会先教 三种方式 （怎么挖）、再教 三个入口 （从哪起手），最后给 5 问判断链 （怎么判断可做不可做）。

#### 老词挖掘的三种姿势

无论从哪个入口进，老词挖掘本质上就是这三种方式的反复组合：

![无论从哪个入口进，老词挖掘本质上就是这三种方式的反复](images/ai_tool_site_demand_mining_theory-15.webp 'CAPTION="none" STYLE="shadow"')

| 方式 | 做什么 |
| --- | --- |
| 词找词 | 拿一个已知词，在 Semrush / Similarweb 里扩出 相关词、长尾词、问题词 |
| 站找站 | 拿一个竞品站，找它的 相似站 / 竞争站 ，再去拆这些站的所有词 |
| 词找站 | 拿一个词，看它的 SERP 前 10 名 / 排名站列表 ，发现是哪些站在靠这个词吃流量 → 再去拆这些站 |

> 提醒：老词挖掘没有固定方法，是经验活。上面三种姿势是骨架，具体怎么用、在哪个节点切换，要靠你自己慢慢积累手感。网上有新方法也可以吸收进来，比如从 Google Ads 关键词规划师反查、从 YouTube Autocomplete 反查、从 Amazon 搜索框反查，本质上都是"换一个数据源继续做词找词或词找站"。

#### 老词挖掘的三个入口

#### 入口一 · AI 工具导航站排行榜（最适合小白的起手方式）

AI 工具导航站会把所有 AI 工具按流量、增速、新上线等维度排名，相当于给你一份"正在赚钱的工具清单"。

> 常用导航站：

- Toolify.ai （ranking 页，按月访问量或增速排序）

- Theresanaiforthat （TAAFT） （按分类和热度）

- FutureTools.io

- AIToolsDirectory

![AIToolsDirectory](images/ai_tool_site_demand_mining_theory-16.webp 'CAPTION="none" STYLE="shadow"')

具体做法：

1. 打开导航站的 ranking 页

1. 按"月访问量"或"近期增速"排序

1. 从前 100 里挑出你感兴趣、或者看起来不复杂的工具

1. 点进去看这个工具在解决什么问题、对应什么关键词

1. 把这些词和这些站带回"词找词 + 站找站"的循环，继续拆

> 提醒：导航站的价值不在于告诉你"做这个"，而在于告诉你"现在哪些方向已经跑通了"。跑通的方向再用"词找词 + 站找站"去找切口，直接照抄排行榜第一名通常是死路，那个位置已经被占了。

#### 入口二 · Similarweb（反查流量结构）

> Similarweb 是什么：免费就能查任意网站的月访问量、流量来源、地理分布、相似站。

![Similarweb 是什么 ：免费就能查任意网站的](images/ai_tool_site_demand_mining_theory-17.webp 'CAPTION="none" STYLE="shadow"')

怎么用做老词挖掘：

1. 拿一个从导航站或别人推荐里看到的竞品站（比如 tattoogen.ai）

1. 在 Similarweb 搜这个域名

1. 看四个关键指标：

- 月访问量：< 10K 是小站，10K～100K 是中型，> 100K 是大站

- 流量来源： Search 占比 > 50% 说明这个站主要靠 SEO 吃饭 = 关键词打法走得通

- Top Keywords：它排进来的主要词是什么， 这些词就是你要拆的老词

- Similar Sites：它的相似站有哪些， 这些站就是你要继续拆的下一批站

1. 这一步同时触发了"词找词"（拿 Top Keywords 继续扩）和"站找站"（拿 Similar Sites 继续拆）

#### 入口三 · Semrush（反查词和排名）

> Semrush 是什么：SEO 行业最主流的关键词和竞品分析工具，可以查任何词的 volume / KD / CPC，也可以查任何站的关键词排名。

![Semrush 是什么 ：SEO 行业最主流的关键词](images/ai_tool_site_demand_mining_theory-18.webp 'CAPTION="none" STYLE="shadow"')

做老词挖掘最常用的四个功能：

1. Keyword Overview：输一个词，看 volume / KD / CPC / intent / SERP → 单词验证

1. Keyword Magic Tool：输一个种子词，扩出几百上千个相关词 → "词找词"的主力

1. Organic Research：输一个竞品站，看它排进 Google 前 100 的所有词 → "站找站 + 词找词"合体

1. Keyword Gap：把你的候选站和 2～3 个竞品站放一起，找出"竞品有排名、你没有"的词 → 最有效的切口发现方式

> 提醒：Similarweb 侧重"流量结构"，Semrush 侧重"关键词和排名"，两个工具互补。单一来源的数据不可靠，同一个词在两个工具里 volume 相差 5 倍很常见，要交叉验证。

#### 判断一个老词是否可做：5 问判断链

扩出来的老词往往有几百上千个，你不可能每个都做。这一步用 5 问判断链 把一个候选老词过一遍：

![扩出来的老词往往有几百上千个，你不可能每个都做。这一](images/ai_tool_site_demand_mining_theory-19.webp 'CAPTION="none" STYLE="shadow"')

Q1 · 有人搜吗？( volume)

| volume | 判断 |
| --- | --- |
| > 1000 / 月 | ✅ 量级够，继续 |
| 500 ~ 1000 | ⚠️ 偏小，要看同主题长尾能不能凑出一个词群 |
| < 500 | ❌ 单词偏小 |
| 0 | ❌ 别进 SERP，别浪费时间 |

> 提醒：volume = 0 的词不要跑 SERP。真实踩过的坑：手动拼了 ai old photo restorer 直接跑 SERP，看起来很松就判断"可做"，结果 volume = 0 根本没人搜。SERP 松是因为 Google 不把这个搜索当回事，不是因为这是蓝海。

Q2 · 打得动吗？（KD + SERP 竞品格局 + 域名年龄）

KD 只是参考， 真正要看的是 SERP 前 10 的构成：

- 前 10 名里大站（Wikipedia、YouTube、Reddit、大媒体）占了几个？占得越多越难

- 前 10 名里有多少个是 和你体量差不多的 niche 工具站？这个数字越大，说明 SERP "对小站友好"

- niche_friendly ≥ 5 （前 10 里有 5 个以上 niche 小站）大概率能打

再补一个动作 · 查域名年龄：

SERP 里看起来"小"的 niche 竞品，可能已经做了 6 年。 每个 niche 竞品都要查 WHOIS 域名注册时间 （可以用 whois.com 或 Chrome 插件 Wappalyzer）。

> 新术语：WHOIS = 一个公开查询工具，能查到任何域名的注册时间、注册地等信息。

| 域名年龄 | 判断 |
| --- | --- |
| < 2 年 | ✅ 真新站，你有机会 |
| 2 ～ 5 年 | ⚠️ 不算新了，要看它的流量增长曲线 |
| > 5 年 | ❌ 老江湖，品牌 / 外链积累都在，正面打不动 |

> 提醒：KD 低不等于能打。KD 是基于外链估算的，它不知道前 10 名有几个大站在占位、也不知道哪个看起来小的站其实已经做了 6 年。必须用眼睛看 SERP + 查域名年龄。

Q3 · 能赚钱吗？（CPC + 变现模式）

CPC 是最直接的商业信号：

| CPC | 商业价值 |
| --- | --- |
| > $3 | ✅✅ 高商业价值，用户付费意愿强 |
| $1 ~ $3 | ✅ 中等商业价值 |
| $0.5 ~ $1 | ⚠️ 偏低，可能要靠广告流量 |
| < $0.5 | ⚠️ 低，但别直接排除 |

重要认知 · CPC 低 ≠ 不能赚钱。

如果 CPC < $0.5 但词的量级足够大、KD 低、SERP 松 → 纯靠广告依然能赚钱，不要直接排除。典型适用场景：免费涂色图、小游戏、免费头像生成、免费壁纸下载。

> 再花 2 分钟看竞品怎么赚钱 打开对方网站，看有没有 Pricing 页、Pro 按钮、订阅套餐，或者页面挂了 AdSense。能看到清晰变现模式的赛道，说明商业路径已经跑通，你做进去也有钱可赚。

Q4 · SERP 给不给小站机会？

一半在 Q2 里已经看过（niche_friendly + 大站占比），还要再补两件事：

- SERP 顶部有没有 AI Overview？摘要完整度怎么样？完整摘要会截你的点击，酌情降权

- SERP 结果数量是否正常？如果搜出来只有 3 条结果，说明 Google 都不知道这词是干什么的，不要做

Q5 · 趋势还在吗？（volume × Google Trends 交叉）

去 Google Trends 查同一个词，看过去 12 个月的曲线，和 volume 交叉判断：

| volume × Trends | 判断 |
| --- | --- |
| volume 涨 + Trends 涨 | ✅ 赛道真的在涨 |
| volume 涨 + Trends 降 | ⚠️ 警惕 ：可能只是 AI 大盘涨带起来的水涨船高，赛道相对热度其实在下降 |
| volume 平 + Trends 平 | ✅ 稳定存量需求 |
| volume 降 + Trends 降 | ❌ 衰退期，别进 |

> 提醒：单看 volume 不够。volume 的绝对值可能是整个 AI 市场涨起来带的，相对兴趣（Google Trends）反而在掉，这种方向看起来"在涨"，进去之后半年就凉。

#### 老词分级

把 5 问的结果绑在一起看

| 分级 | 对应 |
| --- | --- |
| ✅ 值得继续 | 5 问同时满足 ：volume > 1000 + niche_friendly ≥ 5 且域名年轻 + CPC 有商业信号 + SERP 给小站机会 + Trends 不降 |
| ⚠️ 可观察 | 3 ～ 4 问满足 ：某一两问偏弱（比如 volume 够但 KD 偏高，或 Trends 方向不清） |
| ❌ 不值得做 | 满足 < 3 问 ：volume 太低 / SERP 被大站锁死 / Trends 持续下降 |

### 踩坑清单（读完全章再回头看一遍）

> 下面这些坑都是真实项目里犯过的错误。 建议你至少跑一遍两条路径之后再回来看这份清单， 第一次看没什么感觉很正常，等你踩过一次再回来，会恍然大悟。

每条前面标了适用路径：🆕 新词 / 📊 老词 / 🔁 通用。

| 坑 | 为什么会犯 |
| --- | --- |
| 🆕 新词 volume = 0 就放弃 | 用老词的 volume 标准套新词 |
| 📊 用自己造的词跑 SERP | 造出来的词根本没人搜，SERP 看起来松是假象 |
| 📊 没查域名年龄就下结论 | 看起来小的竞品，可能已经做了 6 年 |
| 🆕 Rising 词全是信息需求 | Trends Rising 不区分意图 |
| 🆕 把社区讨论当真实需求 | 社区热 ≠ 搜索热 |
| 📊 volume 涨就判断赛道爆发 | 可能只是 AI 大盘涨带起来 |
| 📊 只看 niche_friendly 就说"可做" | SERP 松但竞品可能有深厚积累 |
| 🔁 新词老词同一套标准筛选 | 用错判断标准两边都判断错 |
| 📊 看 CPC 低就放弃 | 忘了 AdSense 流量变现路径 |
| 🆕 单一渠道信号当结论 | 一个 HN 帖子不算信号 |

读到这里，你对"从零发现一个值得做的方向"应该已经有了完整的路线图。下一部分开始，我们会用 OpenClaw Skill 把上面这套流程 一句话跑完；再下一部分，手把手教你不借助 Skill 的情况下怎么纯手动跑一遍。

理论讲完，接下来进入实操：

- [需求挖掘实操篇：OpenClaw 自动化 Skill、TrendsBar 新词与老词挖掘](/post/2026/12/ai_tool_site_demand_mining_practice/)
- [需求挖掘竞品篇：Similarweb 流量拆解与 Semrush SEO 分析](/post/2026/12/ai_tool_site_competitor_research_similarweb_semrush/)
- [OpenClaw 安装部署与 Telegram 接入](/post/2026/12/openclaw_deployment_telegram_guide/)
