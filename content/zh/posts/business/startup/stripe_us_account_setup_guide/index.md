+++
title = "AI 出海创业必备：手把手教你开通 Stripe，绑定美国银行账户打通全球收款"
date = 2026-12-28T09:08:00+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["商业", "创业"]
tags = ["出海", "Stripe", "收款", "美国银行", "Codex"]
series = "AI 编程产品出海"
weight = 0

description = "美国公司、EIN 和水星银行就绪后，最后一环是 Stripe 收款。本文完整讲解注册 Stripe、用 Codex 通过 MCP 接入、激活真实账户、完成身份验证，以及绑定水星银行账户并用微额存款验证的每一步操作。"
summary = "美国公司、EIN 和水星银行就绪后，最后一环是 Stripe 收款。本文完整讲解注册 Stripe、用 Codex 通过 MCP 接入、激活真实账户、完成身份验证，以及绑定水星银行账户并用微额存款验证的每一步操作。"
keywords = ["出海", "Stripe", "Codex", "MCP", "美国银行", "Mercury", "收款"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

上一篇讲了怎么注册美国公司、申请EIN、开水星银行账户。

[花了151美元，我把美国公司注册下来了｜从0到1完整实操教程](/post/2026/12/us_company_registration_guide/)

[人在国内，1天拿下美国银行企业账户！Mercury水星银行完整实操教程！](/post/2026/12/mercury_bank_account_setup_guide/)

基础设施搭好了，但还差最后一环——收款。做外国人生意，Stripe是最主流的支付通道，到账后直接提现到美国银行账户。

这篇把从注册Stripe、用AI工具接入、激活账户、连接银行的完整流程讲清楚。

---

## 开始之前

### 需要准备什么

- 已注册的美国公司文件、EIN 和公司注册地址
- Mercury 水星银行 Checking 账户的 Routing number 与 Account number
- 本人护照、公司网站或落地页、清晰的业务描述
- 公司公开名称、客服电话和客服地址
- 手机（用于护照和自拍验证）
- Google Authenticator 等两步验证工具
- 可选：Codex、Claude、Cursor 等支持 MCP 的 AI 编程工具

### 有哪些风险

- Stripe 风控严格，个人身份、公司信息、EIN、业务描述和网站内容必须真实一致，不要造假。
- 未完成身份验证前，Stripe 可能暂停收款和提现功能。
- 绑定银行账户需要通过微额存款验证，通常需要等待一段时间，金额和到账时间以实际为准。
- 使用 MCP 接入时，初期建议只授予读取权限，需要写操作时再升级权限。
- Managed Payments 等附加服务会额外收取手续费，业务量小可先不开通。
- 美国公司每年需要报税，Stripe 收款后要保留交易和税务记录。

### 建议操作顺序

1. 确认美国公司、EIN 和 Mercury 银行账户已就绪，记录 Routing/Account number。
2. 注册 Stripe，填写企业名称、所在地、业务描述和产品类型。
3. 选择设置方式；想用 AI 编程工具接入的，可复制提示词用 Codex 配置 MCP。
4. 激活真实账户，填写 EIN、商家信息、个人资料和客服信息。
5. 开启两步验证，提交审核并完成手机端护照+自拍验证。
6. 在 Stripe 后台添加 Mercury 银行账户，发起微额存款。
7. 收到两笔微额存款后回填金额，完成银行账户验证。
8. 验证通过后设置收款方式，再接入自己的网站或产品。

---

## 01 注册Stripe账户

打开Stripe官网，首页右上角有个"立即开始"按钮，点击它进入注册页面。也可以用Google账号直接注册，省得再记一套密码。

![打开Stripe官网，首页右上角有个"立即开始"按钮，点击它进入注册页面。也可以用Google账号直接注册，省得再记…](images/stripe_us_account_setup_guide-01.webp 'CAPTION="none" STYLE="shadow"')

注册表单很简单，填写邮箱、全名，国家/地区选美国。这里的全名后面会作为账户代表的名字，要和护照上的拼音一致。

![注册表单很简单，填写邮箱、全名，国家/地区选美国。这里的全名后面会作为账户代表的名字，要和护照上的拼音一致。](images/stripe_us_account_setup_guide-02.webp 'CAPTION="none" STYLE="shadow"')

注册成功后进入欢迎页面，填写企业名称，就是你注册的美国公司名字，比如你的公司全称。企业所在地选美国。

![注册成功后进入欢迎页面，填写企业名称，就是你注册的美国公司名字，比如你的公司全称。企业所在地选美国。](images/stripe_us_account_setup_guide-03.webp 'CAPTION="none" STYLE="shadow"')

接下来描述你的业务。填写公司网站，如果还没有网站可以先写个简单的落地页。业务描述写清楚你是做什么的，比如卖软件、做SaaS、卖数字商品等。

![接下来描述你的业务。填写公司网站，如果还没有网站可以先写个简单的落地页。业务描述写清楚你是做什么的，比如卖软件、做S…](images/stripe_us_account_setup_guide-04.webp 'CAPTION="none" STYLE="shadow"')

选择你需要的功能。一般独立开发者选"在线收款"和"创建订阅"就够了，其他功能后面需要再开。

![选择你需要的功能。一般独立开发者选"在线收款"和"创建订阅"就够了，其他功能后面需要再开。](images/stripe_us_account_setup_guide-05.webp 'CAPTION="none" STYLE="shadow"')

选择你销售什么。做软件、SaaS、数字内容的选"数字商品"。如果是卖实物商品就选对应的类别。

![选择你销售什么。做软件、SaaS、数字内容的选"数字商品"。如果是卖实物商品就选对应的类别。](images/stripe_us_account_setup_guide-06.webp 'CAPTION="none" STYLE="shadow"')

税务管理这一步，Stripe会问你要不要用Managed Payments。这个功能是Stripe帮你处理全球税务，每笔交易额外收3.5%的手续费。刚开始业务量小的时候可以先不开，后面需要再加上。

![税务管理这一步，Stripe会问你要不要用Managed Payments。这个功能是Stripe帮你处理全球税务…](images/stripe_us_account_setup_guide-07.webp 'CAPTION="none" STYLE="shadow"')

再确认一下你需要的功能，在线收款、简化全球销售这些默认勾选的就够用了。

![再确认一下你需要的功能，在线收款、简化全球销售这些默认勾选的就够用了。](images/stripe_us_account_setup_guide-08.webp 'CAPTION="none" STYLE="shadow"')

接下来是关键一步——选择设置Stripe的方式。Stripe提供了AI工具集成选项，可以用Claude、Cursor、Codex这些AI编程工具来帮你写接入代码。我选的是用AI工具开始设置，后面会详细讲怎么操作。

![接下来是关键一步——选择设置Stripe的方式。Stripe提供了AI工具集成选项，可以用Claude、Cursor…](images/stripe_us_account_setup_guide-09.webp 'CAPTION="none" STYLE="shadow"')

最后一步，Stripe会给你一段提示词，让你复制到AI编程工具里运行。同时会显示沙盒环境的API密钥，用来测试用。先把这段提示词复制下来，下一章讲怎么用Codex接入。

![最后一步，Stripe会给你一段提示词，让你复制到AI编程工具里运行。同时会显示沙盒环境的API密钥，用来测试用。先…](images/stripe_us_account_setup_guide-10.webp 'CAPTION="none" STYLE="shadow"')

---

## 02 用Codex AI工具接入Stripe

打开Codex，把上一步复制的Stripe提示词粘贴进去运行。Codex会自动分析需求，然后帮你安装Stripe插件、连接MCP服务器。

![打开Codex，把上一步复制的Stripe提示词粘贴进去运行。Codex会自动分析需求，然后帮你安装Stripe插件…](images/stripe_us_account_setup_guide-11.webp 'CAPTION="none" STYLE="shadow"')

Codex会提示你安装Stripe官方插件，并且连接mcp.stripe.com这个MCP服务器。点击确认安装，这一步是让AI能直接调用Stripe的API。

![Codex会提示你安装Stripe官方插件，并且连接mcp.stripe.com这个MCP服务器。点击确认安装，这一…](images/stripe_us_account_setup_guide-12.webp 'CAPTION="none" STYLE="shadow"')

安装完成后，Codex会请求访问你的Stripe账户。这是OAuth授权流程，会跳转到Stripe的授权页面。

![安装完成后，Codex会请求访问你的Stripe账户。这是OAuth授权流程，会跳转到Stripe的授权页面。](images/stripe_us_account_setup_guide-13.webp 'CAPTION="none" STYLE="shadow"')

选择环境，这里选真实账户，就是你刚才注册的公司。然后勾选启用MCP，这样AI工具就能通过MCP协议操作Stripe了。

![选择环境，这里选真实账户，就是你刚才注册的公司。然后勾选启用MCP，这样AI工具就能通过MCP协议操作Stripe了。](images/stripe_us_account_setup_guide-14.webp 'CAPTION="none" STYLE="shadow"')

设置权限，刚开始只给读取权限就够了，后面需要写操作的时候再升级。

![设置权限，刚开始只给读取权限就够了，后面需要写操作的时候再升级。](images/stripe_us_account_setup_guide-15.webp 'CAPTION="none" STYLE="shadow"')

审核并授权，确认一下账户名称和权限范围，没问题就点击授权按钮。

![审核并授权，确认一下账户名称和权限范围，没问题就点击授权按钮。](images/stripe_us_account_setup_guide-16.webp 'CAPTION="none" STYLE="shadow"')

授权成功后，直接点击继续，就进入了激活真实账户的流程。

---

## 03 激活Stripe真实账户

第一步是选择商家类型和商家结构。业务所在地选美国，商家类型选Registered business，商家结构选Single-member LLC，选好后点击继续。

![第一步是选择商家类型和商家结构。业务所在地选美国，商家类型选Registered business，商家结构选Sin…](images/stripe_us_account_setup_guide-17.webp 'CAPTION="none" STYLE="shadow"')

接下来输入税务详情，填写你的EIN雇主识别号，就是上一篇文章里申请下来的那个税号。法定商家名称填你的公司全称，要和注册证书上的名字完全一致。

![接下来输入税务详情，填写你的EIN雇主识别号，就是上一篇文章里申请下来的那个税号。法定商家名称填你的公司全称，要和注…](images/stripe_us_account_setup_guide-18.webp 'CAPTION="none" STYLE="shadow"')

然后填写商家信息，公开商家名称填公司名，商家地址填美国公司的注册地址，公司网站填你的业务网站。

![然后填写商家信息，公开商家名称填公司名，商家地址填美国公司的注册地址，公司网站填你的业务网站。](images/stripe_us_account_setup_guide-19.webp 'CAPTION="none" STYLE="shadow"')

验证个人详情，这一步是验证账户代表的身份。法定名称填护照上的拼音全名，然后依次填写邮箱、出生日期、家庭住址、电话号码和护照号码，都如实填就行。

![验证个人详情，这一步是验证账户代表的身份。法定名称填护照上的拼音全名，然后依次填写邮箱、出生日期、家庭住址、电话号码…](images/stripe_us_account_setup_guide-20.webp 'CAPTION="none" STYLE="shadow"')

选择产品服务类别，根据你实际做的业务选，下面的描述框里再详细写一下业务模式。

![选择产品服务类别，根据你实际做的业务选，下面的描述框里再详细写一下业务模式。](images/stripe_us_account_setup_guide-21.webp 'CAPTION="none" STYLE="shadow"')

添加客户支持详情，商家名称填公司名，客户支持电话填手机号，客服地址填美国公司地址。

![添加客户支持详情，商家名称填公司名，客户支持电话填手机号，客服地址填美国公司地址。](images/stripe_us_account_setup_guide-22.webp 'CAPTION="none" STYLE="shadow"')

添加对账单描述符，这个会显示在客户的信用卡账单上。默认是公司名，可以再设置一个简短描述符，2到10个字符。

![添加对账单描述符，这个会显示在客户的信用卡账单上。默认是公司名，可以再设置一个简短描述符，2到10个字符。](images/stripe_us_account_setup_guide-23.webp 'CAPTION="none" STYLE="shadow"')

保障账户安全，Stripe要求开启两步验证，推荐用验证器应用比如Google Authenticator。

![保障账户安全，Stripe要求开启两步验证，推荐用验证器应用比如Google Authenticator。](images/stripe_us_account_setup_guide-24.webp 'CAPTION="none" STYLE="shadow"')

保护企业免受欺诈，选择Radar防护级别，刚开始用Standard就够了。

![保护企业免受欺诈，选择Radar防护级别，刚开始用Standard就够了。](images/stripe_us_account_setup_guide-25.webp 'CAPTION="none" STYLE="shadow"')

审核并提交，这一步会把前面填的所有信息汇总展示，仔细核对一遍，没问题就点击同意并提交。

![审核并提交，这一步会把前面填的所有信息汇总展示，仔细核对一遍，没问题就点击同意并提交。](images/stripe_us_account_setup_guide-26.webp 'CAPTION="none" STYLE="shadow"')

提交成功后，创建你的Stripe档案。显示名称填公司名，档案用户名自定义一个。

![提交成功后，创建你的Stripe档案。显示名称填公司名，档案用户名自定义一个。](images/stripe_us_account_setup_guide-27.webp 'CAPTION="none" STYLE="shadow"')

创建完档案后，Stripe会显示设置指南，告诉你接下来还要做什么。

![创建完档案后，Stripe会显示设置指南，告诉你接下来还要做什么。](images/stripe_us_account_setup_guide-28.webp 'CAPTION="none" STYLE="shadow"')

设置付款方式，选择你打算怎么接受付款。做网站的选预置结账表单Checkout，最简单省事。

![设置付款方式，选择你打算怎么接受付款。做网站的选预置结账表单Checkout，最简单省事。](images/stripe_us_account_setup_guide-29.webp 'CAPTION="none" STYLE="shadow"')

---

## 04 Stripe身份验证

提交完所有信息后，Stripe账户状态会显示需要提供身份证明文件，支付和提现功能会被暂停，必须完成身份验证才能恢复。

![提交完所有信息后，Stripe账户状态会显示需要提供身份证明文件，支付和提现功能会被暂停，必须完成身份验证才能恢复。](images/stripe_us_account_setup_guide-30.webp 'CAPTION="none" STYLE="shadow"')

在管理者和所有者这一栏，账户代表的状态显示未完成，点击编辑按钮开始验证。

![在管理者和所有者这一栏，账户代表的状态显示未完成，点击编辑按钮开始验证。](images/stripe_us_account_setup_guide-31.webp 'CAPTION="none" STYLE="shadow"')

进入身份验证页面，点击开始验证按钮。这一步需要用手机操作，因为要拍护照和自拍。

![进入身份验证页面，点击开始验证按钮。这一步需要用手机操作，因为要拍护照和自拍。](images/stripe_us_account_setup_guide-32.webp 'CAPTION="none" STYLE="shadow"')

页面会显示一个二维码，用手机扫码，跳转到手机端的验证页面。

![页面会显示一个二维码，用手机扫码，跳转到手机端的验证页面。](images/stripe_us_account_setup_guide-33.webp 'CAPTION="none" STYLE="shadow"')

手机端按照提示操作，先拍护照照片，再拍自拍照，系统会自动比对人脸和护照照片。拍完后回到电脑端，审核并确认所有信息，点击确认提交。

![手机端按照提示操作，先拍护照照片，再拍自拍照，系统会自动比对人脸和护照照片。拍完后回到电脑端，审核并确认所有信息，点…](images/stripe_us_account_setup_guide-34.webp 'CAPTION="none" STYLE="shadow"')

提交后，账户状态变为已激活，审核中。Stripe会在24小时内审核完成，复杂情况可能需要2到3个工作日。

![提交后，账户状态变为已激活，审核中。Stripe会在24小时内审核完成，复杂情况可能需要2到3个工作日。](images/stripe_us_account_setup_guide-35.webp 'CAPTION="none" STYLE="shadow"')

---

## 05 Stripe连接水星银行

身份验证通过后，Stripe会发邮件通知你需要提供一个外部账户，也就是绑定你的美国银行账户。

![身份验证通过后，Stripe会发邮件通知你需要提供一个外部账户，也就是绑定你的美国银行账户。](images/stripe_us_account_setup_guide-36.webp 'CAPTION="none" STYLE="shadow"')

回到Stripe后台，账户状态里会显示需要提供一个外部账户，状态是逾期。点击这个任务开始添加银行账户。

![回到Stripe后台，账户状态里会显示需要提供一个外部账户，状态是逾期。点击这个任务开始添加银行账户。](images/stripe_us_account_setup_guide-37.webp 'CAPTION="none" STYLE="shadow"')

进入提供外部账户页面，点击开始按钮。

![进入提供外部账户页面，点击开始按钮。](images/stripe_us_account_setup_guide-38.webp 'CAPTION="none" STYLE="shadow"')

在已关联账户和提现页面，点击添加一个银行账户。

![在已关联账户和提现页面，点击添加一个银行账户。](images/stripe_us_account_setup_guide-39.webp 'CAPTION="none" STYLE="shadow"')

填写之前，先打开水星银行的后台，在Add funds页面找到你的Checking账户的Routing number和Account number，复制下来。

![填写之前，先打开水星银行的后台，在Add funds页面找到你的Checking账户的Routing number和…](images/stripe_us_account_setup_guide-40.webp 'CAPTION="none" STYLE="shadow"')

弹出添加银行账户的窗口，账户持有人填你的公司全称，路径号码填水星银行的路由号，账号填水星银行账号再确认一遍。Stripe要求必须是支票账户，水星银行的Checking就是支票账户，没问题。

![弹出添加银行账户的窗口，账户持有人填你的公司全称，路径号码填水星银行的路由号，账号填水星银行账号再确认一遍。Stri…](images/stripe_us_account_setup_guide-41.webp 'CAPTION="none" STYLE="shadow"')

添加成功后，银行账户会显示在列表里，银行名称是COLUMN NA MERCURY。点击验证按钮，开始验证银行账户。

![添加成功后，银行账户会显示在列表里，银行名称是COLUMN NA MERCURY。点击验证按钮，开始验证银行账户。](images/stripe_us_account_setup_guide-42.webp 'CAPTION="none" STYLE="shadow"')

Stripe会通过微额存款的方式验证，也就是往你的银行账户里存两笔很小的金额，一般是几分钱，然后让你输入这两笔金额来确认账户是你的。点击继续发送微额存款。

![Stripe会通过微额存款的方式验证，也就是往你的银行账户里存两笔很小的金额，一般是几分钱，然后让你输入这两笔金额来…](images/stripe_us_account_setup_guide-43.webp 'CAPTION="none" STYLE="shadow"')

不到一天，水星银行就陆续收到了Stripe打来的两笔小额存款，分别是0.11美元和0.25美元，水星银行会发邮件通知。

![不到一天，水星银行就陆续收到了Stripe打来的两笔小额存款，分别是0.11美元和0.25美元，水星银行会发邮件通知。](images/stripe_us_account_setup_guide-44.webp 'CAPTION="none" STYLE="shadow"')

![不到一天，水星银行就陆续收到了Stripe打来的两笔小额存款，分别是0.11美元和0.25美元，水星银行会发邮件通知。（45）](images/stripe_us_account_setup_guide-45.webp 'CAPTION="none" STYLE="shadow"')

两笔都到账后，Stripe也会发来邮件，通知你可以去验证银行账户了。

![两笔都到账后，Stripe也会发来邮件，通知你可以去验证银行账户了。](images/stripe_us_account_setup_guide-46.webp 'CAPTION="none" STYLE="shadow"')

回到Stripe后台，在银行账户页面点击"验证"按钮。

![回到Stripe后台，在银行账户页面点击"验证"按钮。](images/stripe_us_account_setup_guide-47.webp 'CAPTION="none" STYLE="shadow"')

然后输入收到的两笔金额，分别是0.25美元和0.11美元，点击验证。

![然后输入收到的两笔金额，分别是0.25美元和0.11美元，点击验证。](images/stripe_us_account_setup_guide-48.webp 'CAPTION="none" STYLE="shadow"')

验证成功，银行账户就绑定好了。

![验证成功，银行账户就绑定好了。](images/stripe_us_account_setup_guide-49.webp 'CAPTION="none" STYLE="shadow"')

提交后，Stripe说要3到5个工作日把两笔微额存款打到你的水星银行账户，实际不到一天就到账了。

验证成功后，打开Stripe管理后台，点击交易就可以开始设置收款了。

![验证成功后，打开Stripe管理后台，点击交易就可以开始设置收款了。](images/stripe_us_account_setup_guide-50.webp 'CAPTION="none" STYLE="shadow"')

到这一步，整个海外收款链路就通了。接下来可以把Stripe接入到自己的AI网站上，我用的是Codex等AI工具直接接入的，具体接入步骤大家直接用AI工具或AI智能体去接就行。

---

到这里，美国公司+EIN+水星银行+Stripe的整个海外收款链路就打通了，收到的钱自动提现到水星银行。Stripe审核比较严格，个人信息、公司信息、业务描述都要如实填写，不要造假。最后提醒一句，美国公司每年都要报税，业务量大了最好找个美国会计师，开之前想清楚你的业务到底需不需要。

## 相关阅读

- [美国公司注册与 EIN 申请](/post/2026/12/us_company_registration_guide/)
- [Mercury 水星银行开户](/post/2026/12/mercury_bank_account_setup_guide/)
- [Wise 企业账户注册](/post/2026/12/wise_business_account_setup_guide/)
- [iFAST 英国银行开户](/post/2026/12/ifast_uk_bank_account_setup_guide/)
- [万里汇海外地址证明](/post/2026/12/worldfirst_address_proof_guide/)
- [AI 出海账号注册与养号指南](/post/2026/12/ai_overseas_account_setup_guide/)
