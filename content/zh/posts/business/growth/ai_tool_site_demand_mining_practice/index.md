+++
title = "AI 工具站需求挖掘（实操篇）：OpenClaw 自动化 Skill、TrendsBar 新词与老词挖掘"
date = 2026-12-24T01:40:00+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["商业", "增长"]
tags = ["SEO", "关键词研究", "TrendsBar", "OpenClaw", "Ahrefs"]
series = "AI 编程产品出海"
weight = 0

description = "需求挖掘实操篇：先用 OpenClaw 的 keyword-research-agent Skill 一键完成找词与需求验证，再手把手教你安装 TrendsBar、用 Google Trends 扩词，并从工具导航站与 AI 辅助发现老词，最后用 Ahrefs 判断关键词难度。"
summary = "需求挖掘实操篇：先用 OpenClaw 的 keyword-research-agent Skill 一键完成找词与需求验证，再手把手教你安装 TrendsBar、用 Google Trends 扩词，并从工具导航站与 AI 辅助发现老词，最后用 Ahrefs 判断关键词难度。"
keywords = ["SEO", "关键词研究", "需求挖掘", "TrendsBar", "Ahrefs", "OpenClaw"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

上一篇理论篇讲清了找词与需求判断标准，这一篇进入实操：先用 OpenClaw 的 `keyword-research-agent` Skill 一键完成扩词、过滤与需求验证；再手把手演示 TrendsBar 新词挖掘、工具导航站找老词、AI 辅助扩词，以及用 Ahrefs 查询关键词难度。

这套流程既可以在装上 Skill 后一句话跑完，也可以只靠浏览器和 AI 对话窗口手动完成。建议先读完理论篇，再来照着操作。

## OpenClaw 自动化：装箱即用的关键词研究 Skill

### 这个 Skill 做什么

> keyword-research-agent Skill 是 AI 工具站关键词挖掘流程的自动化封装，可以一条命令跑完完整的找词流程；所有重计算（扩词、AI 过滤、趋势对比、SERP 竞争分析、机会分级）都在 `discoverkeywords.co` 服务端完成，本地只负责提交任务、轮询状态、拿回结果。

整体架构：

```text
Skill (gk_api.py) → discoverkeywords.co API
                  ↓
  服务端处理（DataForSEO + LLM + SERP + Trends）
                  ↓
    返回机会关键词（new / old_hot / stable_old）
```

一次调用自动完成的事：

- 种子词扩词（DataForSEO + Google Trends Rising）

- AI 过滤掉信息型/垃圾词，保留工具型需求

- 对每个候选词做 Trends 曲线基准对比（默认对比 gpts）

- SERP 竞争分析 + 意图识别

- 把结果按"值得继续 / 可观察 / 不值得做"三段分级

### 环境准备

#### 前置条件

1. OpenClaw 已安装（版本 >= 2026.4.x）

1. 有一个 workspace

1. 系统工具： python3、 whois、 curl 可用

#### 检查安装

```bash
openclaw --version
ls ~/.openclaw/workspace-*/
```

#### 申请 discoverkeywords.co API Key

- 注册： https://www.discoverkeywords.co

- 进入 Dashboard → Settings → API Keys 生成

### 安装 Skill

keyword-research-agent.zip

将 Skill 文件放到你的 workspace 的 skills/ 目录下：

```text
~/.openclaw/workspace-你的workspace/
└── skills/
    └── keyword-research-agent/
        ├── SKILL.md          # 主指令（触发条件 + 流程 + 决策边界）
        ├── references/
        │   └── workflow.md   # 详细流程文档（API用法、响应结构、决策标准）
        └── scripts/
            ├── gk_api.py     # 核心：调用 discoverkeywords.co API（扩词+对比+报告）
            └── domain_age.py # 域名年龄查询（WHOIS + web archive）
```

### 触发方式

在 OpenClaw 对话中，用以下任一方式触发：

```text
帮我用 keyword-research-agent 跑一下这批词根
```

```text
找词
```

```text
需求挖掘
```

```text
帮我验证一下 xxx 这个关键词值不值得做
```

### 实际输出结果

![实际输出结果](images/ai_tool_site_demand_mining_practice-01.webp 'CAPTION="none" STYLE="shadow"')

---

## 手动实操：一步步挖掘需求

> 没有自动化工具也能跑完全流程。你只需要：浏览器 + AI 对话窗口 + 关键词工具。

---

### 新词挖掘

#### 安装 Chrome 插件 TrendsBar

1、打开 TrendsBar 官网 https://trendsbar.net/zh，选择自己的浏览器然后点击按钮

![打开 TrendsBar 官网 https://tr](images/ai_tool_site_demand_mining_practice-02.webp 'CAPTION="none" STYLE="shadow"')

2、点击安装到 Chrome 按钮，会自动跳转到 Chrome Google 商店，然后选择右上角的 添加到 Chrome 即可 （因为我这里已经安装过了，所以显示的是从 Chrome 移除）

![点击安装到 Chrome 按钮，会自动跳转到 Chr](images/ai_tool_site_demand_mining_practice-03.webp 'CAPTION="none" STYLE="shadow"')

3、安装完毕，浏览器上就会多出这么 T 字形的图标，找到扩展程序选择将其固定到浏览器显示栏即可

#### 填充词根，开始找词

1、词根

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

2、拷贝上述词根，打开刚刚安装 TrendsBar，点击编辑按钮，将拷贝的词根全都粘贴进去，点击保存即可。

![拷贝上述词根，打开刚刚安装 TrendsBar，点击](images/ai_tool_site_demand_mining_practice-04.webp 'CAPTION="none" STYLE="shadow"')

3、点击上方的打开 5 个链接，就会直接打开 5 个 Google Trends 页面；一下就扩展了 5 个词根，找到谷歌的相关查询词，下面的曲线是 5 个词根各自的趋势曲线图。

![点击上方的打开 5 个链接，就会直接打开 5 个 G](images/ai_tool_site_demand_mining_practice-05.webp 'CAPTION="none" STYLE="shadow"')

4、下面按地区对比分析，展示的是上面的这些词根在不同国家地区的查询分布

![下面按地区对比分析，展示的是上面的这些词根在不同国家](images/ai_tool_site_demand_mining_practice-06.webp 'CAPTION="none" STYLE="shadow"')

5、词根扩词（以 action 为例进行讲解），点击复制按钮将当前选中的查询词拷贝到粘贴板；选择对比会额外打开一个 Google 趋势页面，其中使用两个词来和当前的词进行基准对比，分别是 Happy Birthday Image 和 GPTS 这两个词；点击分析则会在右侧打开插件词义分析页面，可以看到这个词目前在 Google SERP 页的一个呈现情况

![词根扩词 以 action 为例进行讲解 ，点击复制](images/ai_tool_site_demand_mining_practice-07.webp 'CAPTION="none" STYLE="shadow"')

6、点击分析，可以看到首页第一屏就呈现了 Google 的 AI Overview，如果感觉这样看不方便的话，也可以点击右侧的跳转按钮，直接打开一个全新的 Google SERP 页

![点击分析，可以看到首页第一屏就呈现了 Google](images/ai_tool_site_demand_mining_practice-08.webp 'CAPTION="none" STYLE="shadow"')

7、点开一看这是一个与电影相关的查询词，不是我们要做的，而且这种类型也不好做；所以继续看下一个；我们要做的是 AI 类的工具需求词以及最近新上的一些游戏，可以做做游戏工具或者游戏类的资讯站等

![点开一看这是一个与电影相关的查询词，不是我们要做的](images/ai_tool_site_demand_mining_practice-09.webp 'CAPTION="none" STYLE="shadow"')

8、就像上面这样依次去看每一个词，判断这个词是不是可做的；一旦确定是我们要做的需求词，就可以打开 Google Trends 页面，与 GPTS 进行对比，看看最近的曲线走势怎样 （这里以 hotel transylvania live action 为例进行对比）

可以看到下方这个图，蓝色曲线是我们的词，红色曲线是 gpts；从一周前开始这个词开始有起势，慢慢超过 GPTS，流量一度飙升了好几倍；但最后流量已经回落，证明趋势已经下降了，趋势正在下降，已经降至 GPTS 以下，我们就不做了。

![可以看到下方这个图，蓝色曲线是我们的词，红色曲线是](images/ai_tool_site_demand_mining_practice-10.webp 'CAPTION="none" STYLE="shadow"')

9、当找到一个确定的词并且经过上面的对比后，我们就需要开始深挖需求了，借助网络、社媒或者一些 AI 工具（如 Google Gemini、chatGPT、Claude 或者 Grok 这些工具的深度搜索功能）去深度挖一下，这个需求的源头是哪里，用户搜索这个词背后的真实需求是什么

```text
请帮我在以下社区搜索 "hotel transylvania live action" 相关的用户讨论：

1. Reddit：用户在讨论什么？推荐什么工具？有什么不满？
2. Product Hunt：有没有类似产品上线？评价如何？
3. GitHub：有没有相关开源项目？star 数多少？

请告诉我：
1. 这个需求是否有社区复现（多个渠道都在讨论）？
2. 用户的核心痛点是什么？
3. 现有工具的主要不足是什么？
4. 这是一个信息需求还是工具需求？
```

10、搜索行为验证，经过上面拿到了部分数据，可以继续用下面的提示词让 AI 辅助验证

```text
我在做新词发现，以下是我收集到的信号：

关键词：[你的关键词]
- 社媒信号：Reddit [X] 个相关帖 / GitHub [X] 个 repo / PH [有/无] 类似产品
- Google Autocomplete：[有/无] 补全建议
- Google Trends Rising：[有/无] 出现
- DataForSEO volume：[数字 或 0 或 无数据]

请帮我判断：
1. 这个方向的搜索行为是否正在形成？
2. 目前处于什么阶段？（讨论期 / 搜索形成期 / 已起量）
3. 建议现在做还是继续观察？
4. 如果做，应该抢什么位置？
```

11、SERP 实测 + 意图确认，可以继续让 AI 帮你进行意图确认

```text
我在 Google 搜索了 "[你的关键词]"（这是一个新兴方向），前 10 名结果如下：

1. [域名] - [标题]
2. ...
...
10. ...

请帮我判断：
1. 前 10 名里有没有专门做这个方向的工具站？
2. 结果是否杂乱（博客、论坛、不相关内容混在一起）？
3. 这个 SERP 是否处于"窗口期"（还没有人专门做）？
4. 搜索意图是什么？（用户在找工具 / 在学知识 / 在找品牌）
5. 如果我现在做一个专门的工具站，有多大概率排进前 5？
```

#### 新词实例

> 我通过上面的方式找到了一个最近的游戏新词 pokemon champions，我们就以这个新词来进行分析整个挖掘过程

我在找词的过程中刚好看到了 口袋妖怪冠军 这个词，觉得有点陌生，于是就点开了分析按钮进行查看

![我在找词的过程中刚好看到了 口袋妖怪冠军 这个词，觉](images/ai_tool_site_demand_mining_practice-11.webp 'CAPTION="none" STYLE="shadow"')

在浏览器的右侧打开了 TrendsBar 插件的词义分析页面，发现这是一个游戏

![在浏览器的右侧打开了 TrendsBar 插件的词义](images/ai_tool_site_demand_mining_practice-12.webp 'CAPTION="none" STYLE="shadow"')

点击右上角的跳转按钮，打开了 Googl SERP 页，进一步进行查看；发现这是一个刚发布不久的新游戏（发布日期：2026.04.08）

![点击右上角的跳转按钮，打开了 Googl SERP](images/ai_tool_site_demand_mining_practice-13.webp 'CAPTION="none" STYLE="shadow"')

鼠标进一步往下滑，可以看到很多平台的视频以及网页的动态都是最近一周才更新的，说明这个可能有机会。

![鼠标进一步往下滑，可以看到很多平台的视频以及网页的动](images/ai_tool_site_demand_mining_practice-14.webp 'CAPTION="none" STYLE="shadow"')

![鼠标进一步往下滑，可以看到很多平台的视频以及网页的动](images/ai_tool_site_demand_mining_practice-15.webp 'CAPTION="none" STYLE="shadow"')

经过上面的查询后，我们可以去看看域名是否已经被人抢注了，如果已经有人开始抢注，说明这个需求竞争很激烈，不过你也可以做；打开域名查询网址 https://namebeta.com/zh

![经过上面的查询后，我们可以去看看域名是否已经被人抢注](images/ai_tool_site_demand_mining_practice-16.webp 'CAPTION="none" STYLE="shadow"')

在域名搜索下方的输入框中，输入我们的关键词 pokemon champions，就可以看见域名被注册的情况；后面标注 可用的都是尚未被注册的域名，显示灰色的域名都是已经被人注册的。

![在域名搜索下方的输入框中，输入我们的关键词 poke](images/ai_tool_site_demand_mining_practice-17.webp 'CAPTION="none" STYLE="shadow"')

随意点开一个已经被注册的域名，就可以看到域名的过期时间，根据这个域名时间大致就可以反推出域名的注册时间；鼠标放在一年后过期这个标签上，就可以看到域名的过期时间；可以看见域名的过期时间是 2027 年 4 月 10 号，一般大家注册域名都是先注册一年，根据这个时间可以算出域名也就是前几天刚注册不久

![随意点开一个已经被注册的域名，就可以看到域名的过期时](images/ai_tool_site_demand_mining_practice-18.webp 'CAPTION="none" STYLE="shadow"')

如果不确定上方的反推是否正确，也可以使用 Whois 来查询这个域名的详细信息；打开 https://who.is/，在下方的输入框中输入我们选中的域名

![如果不确定上方的反推是否正确，也可以使用 Whois](images/ai_tool_site_demand_mining_practice-19.webp 'CAPTION="none" STYLE="shadow"')

点击 Search 就可以看见域名详细的信息，可以看到下方域名的注册时间确实是 2026/4/10

![点击 Search 就可以看见域名详细的信息，可以看](images/ai_tool_site_demand_mining_practice-20.webp 'CAPTION="none" STYLE="shadow"')

查到这里，我们也可以直接点击这个网址 https://pokemonchampions.online/ 进去看看，看看他是怎么做的，可以看到他做的是这个游戏的简单资讯站。

![查到这里，我们也可以直接点击这个网址 https:/](images/ai_tool_site_demand_mining_practice-21.webp 'CAPTION="none" STYLE="shadow"')

也可以看看当前这个词，谷歌趋势是什么样的；点击分析旁边的对比按钮，进入谷歌趋势看看这个词的趋势曲线图；通过下面的趋势图可以看到最近这一周的趋势基本都是上涨，黄色曲线是我们选中词的走向，它的趋势一直都是高于 happy birthday image 和 GPTs 这两个基准词的，说明流量还是挺高的

![也可以看看当前这个词，谷歌趋势是什么样的；点击分析旁](images/ai_tool_site_demand_mining_practice-22.webp 'CAPTION="none" STYLE="shadow"')

经过上面的一番分析，因此这个词目前是值得做的，因为已经有人在做了，而且近期的流量也不低；但像这种游戏词，一般的盈利方式就是流量大了之后，接谷歌广告，赚广告费。

> 经过上面这些步骤，这个新词是否值得做基本就已经判断的差不多了；接下来，就是下面的做站篇，看看域名是否还有，如果是新词的话，域名一定要快，站也需要尽快上线，这样才有机会排到 Google SERP 首页。

### 老词挖掘

老词流程解决的问题： 成熟赛道里还有没有切口？竞品到底强不强？

#### 从工具导航站发现方向

> 老词流程不从词根开始，而是从 已有的工具/产品 出发，反过来找关键词机会。

#### 去哪里找

| 导航站/来源 | 用法 |
| --- | --- |
| Product Hunt | 搜 AI 类产品，按 upvote 排序 |
| There's An AI For That | 按品类浏览 |
| Futurepedia | AI 工具目录 |
| AI 工具排行榜 | 如 toolify.ai |
| 竞品的 Similar Sites | Similarweb 底部 |

#### 怎么从工具站发现关键词

1. 在导航站里找到一个感兴趣的品类（以 toolify 工具导航站为例），进入 toolify 主页，选择导航栏 Ranking -> TOP AI by Revenve， 找到最赚钱的 AI 工具排行榜

![在导航站里找到一个感兴趣的品类 以 toolify](images/ai_tool_site_demand_mining_practice-23.webp 'CAPTION="none" STYLE="shadow"')

1. 看下面的排行榜，能看出来都是目前最赚钱的一些 AI 公司以及他们的产品

![看下面的排行榜，能看出来都是目前最赚钱的一些 AI](images/ai_tool_site_demand_mining_practice-24.webp 'CAPTION="none" STYLE="shadow"')

1. 我们以这款在线视频编辑器为例来讲解一下，可以看到月访问量 1150W；这么大的流量，光广告费每个月也不少赚

![我们以这款在线视频编辑器为例来讲解一下，可以看到月访](images/ai_tool_site_demand_mining_practice-25.webp 'CAPTION="none" STYLE="shadow"')

1. 点击 Open site，打开这个网站；可以借助 AITDK 这款 SEO 浏览器插件来简单分析一下这个网站的基本流量情况；打开 AITDK 扩展安装界面 https://aitdk.com/extension，点击安装即可；安装完之后就会在浏览器插件栏中展示，使用的时候先打开要分析的网站，之后点击插件即可。

![点击 Open site，打开这个网站；可以借助 A](images/ai_tool_site_demand_mining_practice-26.webp 'CAPTION="none" STYLE="shadow"')

1. 使用 AITDK 插件分析 veed.io 的网站流量；看下面的信息依次是月度访问量 1176W，页面跳出率 35.47%，用户访问平均浏览页面数 7.40，用户访问停留时长 4 分 2 秒，全球网站流量排名 3000 名左右，本国以及核心市场排名在 1000 名左右，最后一行分别是域名创建、到期时间以及域名年龄。

看下面的曲线图，能明显看到今年 1 月份的平均访问量在 1330W 左右，2 月份 1150W 左右，3 月份 1180W 左右， 流 量基本稳定，没有特别的大起大落。

![看下面的曲线图，能明显看到今年 1 月份的平均访问量](images/ai_tool_site_demand_mining_practice-27.webp 'CAPTION="none" STYLE="shadow"')

1. 下面继续分析，分别是流量来源、关键词以及访问地区排名

流量来源：55%来自于搜索引擎，网站的 SEO 做的不错，这都是免费的自然流量；通过浏览器输入网址直接访问占比为 40%，说明这个品牌深入人心，用户粘性高；通过外链只占 3.6%；社媒就更少了，只有 0.4%；付费流量 0.3%；邮件营销，0.02%，几乎可以忽略不计。

关键词：这就是用户通过 Google 输入的搜索词，之后进入到网站；Traffic 是网站通过这个搜索词获得流量，Volumen 是这个词在搜索引擎的月均搜索量级，CPC 是网站广告主愿意为这个词投放的费用，每点击一次广告主需要付给广告平台的费用。

访问地区排名依次是印度、美国、巴西、菲律宾、俄罗斯。

![访问地区排名依次是印度、美国、巴西、菲律宾、俄罗斯](images/ai_tool_site_demand_mining_practice-28.webp 'CAPTION="none" STYLE="shadow"')

1. 经过上面的分析，我们可以简单计算一下这个网站纯靠广告收入，每月大概可以赚多少；广告付费是按照 RPM 千次展示来计算，低质量流量（印度多）：$3～$5，正常欧美混合：$6～$10，高质量美国流量：$12～$20；按照保守的方式进行计算，以 RPM 为$5 为例：

> 计算公式：收入 = 访问量 * RPM / 1000

> 117600000 * 5 / 1000 = $58,800/月

1. 经过上面的分析和计算，我们可以发现这个词的流量基本已经都被这个词吃的差不多了，我们现在入场基本上也做不过了，做了这么久已经形成了一定的竞争壁垒；但是 ai video generator 这个或许还有机会

1. 还可以通过 ahrefs 的关键词工具，判断这个词的关键词难度以及需要的反链数量，打开 https://ahrefs.com/keyword-difficulty，在下面的输入框中输入选好的关键词，这里我们以 ai video generator 为例来进行演示。

![还可以通过 ahrefs 的关键词工具，判断这个词的](images/ai_tool_site_demand_mining_practice-29.webp 'CAPTION="none" STYLE="shadow"')

1. 分析关键词难度，这里显示关键词分数是 78，属于超高难度的，需要 310 的外链才有可能排到 Google SERP 的前 10 页，还有下面 SERP overview 显示的都是大站，经过上面的简单分析能得出这个词十分不好做，建议大家放弃，另寻它词。

![分析关键词难度，这里显示关键词分数是 78，属于超高](images/ai_tool_site_demand_mining_practice-30.webp 'CAPTION="none" STYLE="shadow"')

#### 用 AI 辅助发现

提示词：

```text
我想做 AI 工具站，请帮我从以下方向发现可能的关键词机会：

方向：[比如 AI image tools / AI audio tools / AI design tools]

请告诉我：
1. 这个方向目前有哪些知名的 AI 工具？
2. 这些工具通常排名在哪些关键词上？
3. 有没有哪些子方向竞品较少但用户需求明确？
4. 你建议我重点关注哪些长尾词？
```

实操跑完，你会得到一批候选关键词和初步判断。下一步建议用 Similarweb 和 Semrush 拆解竞品，确认竞争格局后再决定是否入场：

- [需求挖掘理论篇](/post/2026/12/ai_tool_site_demand_mining_theory/)
- [需求挖掘竞品篇：Similarweb 流量拆解与 Semrush SEO 分析](/post/2026/12/ai_tool_site_competitor_research_similarweb_semrush/)
- [OpenClaw 安装部署与 Telegram 接入](/post/2026/12/openclaw_deployment_telegram_guide/)
