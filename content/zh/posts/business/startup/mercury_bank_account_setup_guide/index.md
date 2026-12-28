+++
title = "人在国内，1 天拿下美国银行企业账户：Mercury 水星银行完整实操教程"
date = 2026-12-28T09:02:00+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["商业", "创业"]
tags = ["出海", "Mercury", "美国银行", "银行开户", "EIN"]
series = "AI 编程产品出海"
weight = 0

description = "美国公司和 EIN 搞定后，下一步就是开美国银行账户。本文记录人在国内用 Mercury 水星银行全程线上开户的完整流程，包括 EIN 传真确认、资料填写、手机端身份验证、补充材料、Wise 入金激活以及 Routing number 和 Account number 的查看，照着做即可。"
summary = "美国公司和 EIN 搞定后，下一步就是开美国银行账户。本文记录人在国内用 Mercury 水星银行全程线上开户的完整流程，包括 EIN 传真确认、资料填写、手机端身份验证、补充材料、Wise 入金激活以及 Routing number 和 Account number 的查看，照着做即可。"
keywords = ["出海", "Mercury", "水星银行", "美国银行", "企业账户", "EIN", "Wise"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

美国公司和EIN搞定之后，下一步就是开美国银行账户。有了银行账户，Stripe收的钱才能提出来，整个资金链路才算通了。

不知道怎么注册美国公司、申请EIN的，可以看我上一篇文章。[花了151美元，我把美国公司注册下来了｜从0到1完整实操教程](/post/2026/12/us_company_registration_guide/)

水星银行对人在国内、公司刚注册的小团队很友好，全程线上操作，不用飞美国，有EIN就能申请。我花了10分钟填资料，等了一天就审核通过了，这篇把完整流程记录下来，照着做就行。

本期教程我也录制了详细的视频教程，可以跟随着视频教程一起操作

## 开始之前

### 需要准备什么

- 已注册成功的美国公司文件和 EIN 确认函（IRS 传真到 Fax.Plus 的 PDF 即可）
- 本人护照原件（拍照需实体证件，不能用截图）
- 中国手机号、常用邮箱和公司业务描述
- 公司注册地址与真实的中国居住/办公地址
- 过去 90 天内的地址证明（驾照、水电费账单或银行账单）和主要资金账户对账单 PDF
- 可用于首笔入金的渠道，如 Wise、ACH 或电汇
- 能正常联网并进行手机扫码、自拍视频验证的设备

### 有哪些风险

- 申请表里的公司名称、地址、EIN 和个人信息必须真实一致；地址或自拍位置与登记信息不符会被要求补充解释。
- 建议申请时关闭 VPN/代理，避免 IP 定位与登记地址不符，增加额外审核。
- 公司注册地址和日常办公地址不要使用虚拟地址或注册代理地址，否则可能影响开户。
- IRS 传真确认函不是正式 CP575，但 Mercury 开户通常可用；正式 CP575 会寄到注册地址，需注意查收。
- 开户后需先入金激活，Wise 汇款会产生手续费和到账等待时间。
- 美国公司账户涉及后续报税和合规维护，开之前想清楚业务是否需要。

### 建议操作顺序

1. 确认 EIN 已到手，保存 IRS 传真 PDF。
2. 准备护照、地址证明、银行对账单等材料。
3. 在 Mercury 官网填写公司、EIN、个人与地址信息。
4. 手机扫码完成护照和自拍身份验证。
5. 回到电脑端上传 EIN 文件，填写预期活动和补充问题。
6. 如被要求补充材料或视频验证，按邮件或页面提示提交。
7. 审核通过后用 Wise 等方式入金激活账户。
8. 记录 Routing number 和 Account number，供后续绑定 Stripe 使用。

---

## 01 先确认 EIN 到手了

开水星银行之前得先有EIN。EIN是通过传真从IRS申请的，申请下来后IRS会把确认函传真回你的Fax.Plus账号。我是8月12号提交的申请，8月28号收到的传真，速度比预想的快。

首先你会收到 Fax.Plus 发来的邮件通知，说收到了一份新传真，发件人显示匿名，3 页。

![首先你会收到 Fax.Plus 发来的邮件通知，说收到了一份新传真，发件人显示匿名，3 页。](images/mercury_bank_account_setup_guide-01.webp 'CAPTION="none" STYLE="shadow"')

登录 Fax.Plus 网站，在收件箱里就能看到这份匿名发件人的传真，日期显示 Friday - 12:02，3 页。

![登录 Fax.Plus 网站，在收件箱里就能看到这份匿名发件人的传真，日期显示 Friday - 12:02，3 页。](images/mercury_bank_account_setup_guide-02.webp 'CAPTION="none" STYLE="shadow"')

点进去看，就是 IRS 发来的 EIN 确认传真。上面有你的 EIN 号码、公司名称、分配日期。注意这封传真里说，这不是正式的 EIN 验证文件，正式的 CP575 通知会在 10 个工作日内寄到你的注册地址。

但开水星银行用这封传真就够了，直接把它保存成 PDF 备用。

![但开水星银行用这封传真就够了，直接把它保存成 PDF 备用。](images/mercury_bank_account_setup_guide-03.webp 'CAPTION="none" STYLE="shadow"')

## 02 注册水星银行账户

EIN 确认好了，接下来就可以去水星银行官网注册账户了。

打开 Mercury 官网，右上角有个"Open account"按钮，点击它开始注册。

![打开 Mercury 官网，右上角有个"Open account"按钮，点击它开始注册。](images/mercury_bank_account_setup_guide-04.webp 'CAPTION="none" STYLE="shadow"')

第一步是 Get started 页面，填写你的 First name（名）和 Last name（姓），然后点击"Start Application"按钮。

![第一步是 Get started 页面，填写你的 First name（名）和 Last name（姓），然后点击"…](images/mercury_bank_account_setup_guide-05.webp 'CAPTION="none" STYLE="shadow"')

接下来创建你的登录账户，填写邮箱和密码，账户类型选 Business（商业账户），然后点 Next。

![接下来创建你的登录账户，填写邮箱和密码，账户类型选 Business（商业账户），然后点 Next。](images/mercury_bank_account_setup_guide-06.webp 'CAPTION="none" STYLE="shadow"')

然后填写公司名称。

![然后填写公司名称。](images/mercury_bank_account_setup_guide-07.webp 'CAPTION="none" STYLE="shadow"')

接下来设置一个 Mercury callsign，这个会用于你的账单转发邮箱、推荐链接等，不会出现在对账单上。

![接下来设置一个 Mercury callsign，这个会用于你的账单转发邮箱、推荐链接等，不会出现在对账单上。](images/mercury_bank_account_setup_guide-08.webp 'CAPTION="none" STYLE="shadow"')

然后是行业筛查，问你的公司是否属于以下情况：SEC 注册、上市公司、赌博、受控物质、枪支、政府组织等。我们这种普通的软件公司都不属于，直接拉到最下面点"None of the above 以上都不是"。

![然后是行业筛查，问你的公司是否属于以下情况：SEC 注册、上市公司、赌博、受控物质、枪支、政府组织等。我们这种普通的…](images/mercury_bank_account_setup_guide-09.webp 'CAPTION="none" STYLE="shadow"')

接下来填写公司的详细信息。法定商业名称填你的公司全称，注册国选 United States，电话号码填你的中国手机号（国家代码选 +86），公司官网有就填，没有可以留空。

重点是 Employer Identification Number (EIN) 这一栏，把你从 IRS 传真里拿到的 EIN 号码填进去。

下面的公司详情部分，行业选 Software，公司类型选 Limited Liability Company，公司描述简单写一下你的业务是做什么的。我写的是开发软件、SaaS 和 AI 工具、网站和数字产品，收入来自订阅、数字产品销售、内容服务和咨询费。

![下面的公司详情部分，行业选 Software，公司类型选 Limited Liability Company，公司描…](images/mercury_bank_account_setup_guide-10.webp 'CAPTION="none" STYLE="shadow"')

然后是公司地址。上面一部分是公司注册地址，填你公司注册地址。

下面一部分是你日常工作的地址，填你在中国的实际居住地址。可以是你的住宅、办公室或联合办公空间，同样不能用虚拟地址或注册代理地址。

![下面一部分是你日常工作的地址，填你在中国的实际居住地址。可以是你的住宅、办公室或联合办公空间，同样不能用虚拟地址或注…](images/mercury_bank_account_setup_guide-11.webp 'CAPTION="none" STYLE="shadow"')

接下来是所有者信息。因为我是单人 LLC，所以我自己就是唯一的所有者。填写法定姓名，角色选 Founder，持股比例填 100%。

下面 Final terms 部分，选择谁对公司财务有主要控制权，选你自己。然后勾选确认你提供的信息准确无误。

![下面 Final terms 部分，选择谁对公司财务有主要控制权，选你自己。然后勾选确认你提供的信息准确无误。](images/mercury_bank_account_setup_guide-12.webp 'CAPTION="none" STYLE="shadow"')

然后是所有者的详细信息。公民身份选 Non-Resident（非居民），填写你的中国手机号、生日。

居住地址部分，可以勾选"Residential address is the same as company physical address"，这样就不用重复填了。

填完之后，点击"Verify Identity"按钮开始身份验证。

![填完之后，点击"Verify Identity"按钮开始身份验证。](images/mercury_bank_account_setup_guide-13.webp 'CAPTION="none" STYLE="shadow"')

这时候会弹出一个二维码，需要用手机扫码，跳转到手机上完成身份验证。也可以输入手机号，通过短信获取链接。

![这时候会弹出一个二维码，需要用手机扫码，跳转到手机上完成身份验证。也可以输入手机号，通过短信获取链接。](images/mercury_bank_account_setup_guide-14.webp 'CAPTION="none" STYLE="shadow"')

## 03 手机端身份验证

用手机扫码后进入验证页面，点"Start Verification"开始。

![用手机扫码后进入验证页面，点"Start Verification"开始。](images/mercury_bank_account_setup_guide-15.webp 'CAPTION="none" STYLE="shadow"')

然后点"Consent"同意条款。

![然后点"Consent"同意条款。](images/mercury_bank_account_setup_guide-16.webp 'CAPTION="none" STYLE="shadow"')

接下来选证件类型，国内直接选"Passport"护照，注意必须拍实体证件，不能用截图。

![接下来选证件类型，国内直接选"Passport"护照，注意必须拍实体证件，不能用截图。](images/mercury_bank_account_setup_guide-17.webp 'CAPTION="none" STYLE="shadow"')

然后拍护照信息页，拍好确认清晰、没有反光模糊后点"Submit"提交。

![然后拍护照信息页，拍好确认清晰、没有反光模糊后点"Submit"提交。](images/mercury_bank_account_setup_guide-18.webp 'CAPTION="none" STYLE="shadow"')

护照提交后拍自拍，确认脸在画面里清晰可见后点"Submit"提交。

![护照提交后拍自拍，确认脸在画面里清晰可见后点"Submit"提交。](images/mercury_bank_account_setup_guide-19.webp 'CAPTION="none" STYLE="shadow"')

验证通过后显示"Verification Complete"，回到电脑端继续申请。

![验证通过后显示"Verification Complete"，回到电脑端继续申请。](images/mercury_bank_account_setup_guide-20.webp 'CAPTION="none" STYLE="shadow"')

## 04 回到电脑端继续申请

手机端验证完成后，回到电脑端的 Mercury 页面，刷新一下，就能看到身份验证已经成功了，显示"Your ID was successfully verified"。

下面还有一个 Professional social media presence 的选填项，可以填你的领英、推特等专业社交账号链接，帮助验证你和你的公司。没有的话可以不填，直接点"Save"保存。

![下面还有一个 Professional social media presence 的选填项，可以填你的领英、推特等…](images/mercury_bank_account_setup_guide-21.webp 'CAPTION="none" STYLE="shadow"')

接下来是公司文件页面。成立文件 Mercury 会自动核实，不用你管。

EIN 文件需要你自己上传，要求能清楚显示你的 EIN 号码。支持的格式包括 CP 575 表格、147c 信件、IRS 盖章退回的 SS-4、或者 IRS 网站上显示 EIN 的截图。

我直接上传了之前从 Fax.Plus 收到的 IRS 传真 PDF，系统自动识别通过，显示"Your document has all the information we need"。然后点 Next 继续。

![我直接上传了之前从 Fax.Plus 收到的 IRS 传真 PDF，系统自动识别通过，显示"Your documen…](images/mercury_bank_account_setup_guide-22.webp 'CAPTION="none" STYLE="shadow"')

然后是预期活动页面，需要填写一些你打算怎么使用这个账户的信息，都是估算就行，不用太精确。

第一笔存款来自哪里，我选的 Self（自己的钱）。账户用途可以多选，我选了运营支出、支付供应商、接收收入、信用卡、电汇、货币兑换这些。预期月账户余额选 \$0-10K。运营国家选 China。

需要美国银行账户的美国业务活动，我选了客户、报税、技术服务供应商这些。下面 Payments 部分，每月预计收发金额选 \$0-10K，资金往来国家选 China 和 United States。填完点 Next。

![需要美国银行账户的美国业务活动，我选了客户、报税、技术服务供应商这些。下面 Payments 部分，每月预计收发金额…](images/mercury_bank_account_setup_guide-23.webp 'CAPTION="none" STYLE="shadow"')

接下来是所有权详情页面，确认所有者信息。我这里状态显示已完成，角色选创始人，持股比例填 100%。

下面最终条款部分，选择谁对公司有主要控制权，选你自己。然后勾选确认信息准确无误，点"Save Ownership Details"保存。

![下面最终条款部分，选择谁对公司有主要控制权，选你自己。然后勾选确认信息准确无误，点"Save Ownership D…](images/mercury_bank_account_setup_guide-24.webp 'CAPTION="none" STYLE="shadow"')

然后是后续问题页面，需要补充一些材料和信息。

首先是验证你的实际地址，需要上传政府签发的身份证件（比如驾照）或者过去 90 天内的银行账单/水电费账单，上面要清楚显示你的名字和地址。我上传了一份国内的居民用户缴费单 PDF。

然后是首笔存款来源证明，需要上传你主要资金账户过去 90 天内的银行对账单。我上传了一份国内银行的月度对账单 PDF。

下面是组织活动相关的问题：你的客户类型，我选了 Businesses (B2B) 和 Individuals (B2C) 都有。客户所在的前三大行业，我选了 Technology、Marketing、Software。销售方式选直接销售。销售渠道选了社交媒体、自己的网站和其他。

最后 Additional questions 部分，问你是否会用 Mercury 账户做一些特殊的事情，我选了 None of the above。填完之后点"Review Your Application"审核你的申请。

![最后 Additional questions 部分，问你是否会用 Mercury 账户做一些特殊的事情，我选了 N…](images/mercury_bank_account_setup_guide-25.webp 'CAPTION="none" STYLE="shadow"')

接下来是审核信息页面，把你之前填的所有信息汇总展示，包括公司信息、公司地址、个人信息、公司文件、预期活动、后续问题等，让你最后确认一遍。

拉到最下面是法律条款，说明银行服务由合作银行提供，你的初始账户会通过 Column N.A. 设立，FDIC 保险。下面有几个协议链接：商业存款账户和储蓄账户协议、商业借记卡协议、自动转账计划协议。

勾选"I have read and accepted the above agreements"，然后点"Submit Application"提交申请。

![勾选"I have read and accepted the above agreements"，然后点"Subm…](images/mercury_bank_account_setup_guide-26.webp 'CAPTION="none" STYLE="shadow"')

提交之后，会显示"You're nearly there"，说正在审核你的申请。右边的时间线显示：Apply（已收到，8月31日）→ Request for info（需要补充信息，点击提交）→ In review（审核中，大约1天）→ Account ready（账户就绪）。

我提交之后，系统要求我再补充一些额外信息，点"Submit additional info"按钮继续提交就行。

![我提交之后，系统要求我再补充一些额外信息，点"Submit additional info"按钮继续提交就行。](images/mercury_bank_account_setup_guide-27.webp 'CAPTION="none" STYLE="shadow"')

点"Submit additional info"进去，需要补充三个信息：一是把公司实际地址补完整，门牌号、街道、单元号、城市、省、邮编都要填全；二是解释一下自拍位置和登记地址不符的原因，说明你现在在哪、什么时候回去。这个位置不符大概率是开了魔法导致的，建议大家申请水星银行的时候就别开魔法，省得后面还要额外解释；三是说一下网站的进度，什么时候能上线。填完点提交。

![点"Submit additional info"进去，需要补充三个信息：一是把公司实际地址补完整，门牌号、街道、单…](images/mercury_bank_account_setup_guide-28.webp 'CAPTION="none" STYLE="shadow"')

提交完文字信息后，还要再做一次身份验证。这次是Persona的自拍视频验证，录一段头左右转动的视频就行。电脑上不方便拍的话，可以点"在另一台设备上继续"，用手机扫码完成。验证通过后显示完成，这一步就搞定了。

![提交完文字信息后，还要再做一次身份验证。这次是Persona的自拍视频验证，录一段头左右转动的视频就行。电脑上不方便…](images/mercury_bank_account_setup_guide-29.webp 'CAPTION="none" STYLE="shadow"')

提交之后等一天左右，审核通过后会收到 Mercury 发来的开户成功邮件，显示"your new Mercury account has been approved"，这时候你的美国银行公户就正式办下来了。

![提交之后等一天左右，审核通过后会收到 Mercury 发来的开户成功邮件，显示"your new Mercury a…](images/mercury_bank_account_setup_guide-30.webp 'CAPTION="none" STYLE="shadow"')

## 05 给水星银行入金激活

水星银行刚开通的时候，账户里是没有钱的，需要先入金才能激活完整功能。打开水星银行后台，会提示你选择入金方式。

![水星银行刚开通的时候，账户里是没有钱的，需要先入金才能激活完整功能。打开水星银行后台，会提示你选择入金方式。](images/mercury_bank_account_setup_guide-31.webp 'CAPTION="none" STYLE="shadow"')

入金方式有好几种，ACH转账、电汇、发送发票等。我选的是用Wise汇款。

关于Wise的注册教程，我也写了文字版教程。如果有需要的话，可以看一下我的这篇文章。同样，也是可以用海外主体公司来去注册Wise的企业账户。[我用 1 张护照，在家开通了能收 20 种货币的海外企业银行账户｜Wise企业账户最新保姆级注册教程](/post/2026/12/wise_business_account_setup_guide/)

打开Wise主页，点击汇款按钮。Wise是一个跨境汇款工具，手续费低，到账快。

![打开Wise主页，点击汇款按钮。Wise是一个跨境汇款工具，手续费低，到账快。](images/mercury_bank_account_setup_guide-32.webp 'CAPTION="none" STYLE="shadow"')

选择汇款目的地，选美国。

![选择汇款目的地，选美国。](images/mercury_bank_account_setup_guide-33.webp 'CAPTION="none" STYLE="shadow"')

填写汇款金额，我转了13英镑，大概16美元，够激活账户就行。Wise会显示汇率和手续费，确认没问题后点击添加收款人。

![填写汇款金额，我转了13英镑，大概16美元，够激活账户就行。Wise会显示汇率和手续费，确认没问题后点击添加收款人。](images/mercury_bank_account_setup_guide-34.webp 'CAPTION="none" STYLE="shadow"')

添加收款人，选择银行信息，手动输入水星银行的账户详情。

![添加收款人，选择银行信息，手动输入水星银行的账户详情。](images/mercury_bank_account_setup_guide-35.webp 'CAPTION="none" STYLE="shadow"')

收款人类型选企业或慈善机构，因为水星银行账户是公司账户，不是个人账户。

![收款人类型选企业或慈善机构，因为水星银行账户是公司账户，不是个人账户。](images/mercury_bank_account_setup_guide-36.webp 'CAPTION="none" STYLE="shadow"')

输入水星银行的账户详细信息。企业/组织名称填公司全称Kointe LLC，银行名称会自动识别为COLUMN NA MERCURY，这是水星银行的合作银行。汇款路径代码填水星银行的路由号，账号填你的水星银行账号，账户类型选支票。注意不要勾选"仅以电汇方式发送"，勾了会产生额外的电汇费用。

![输入水星银行的账户详细信息。企业/组织名称填公司全称Kointe LLC，银行名称会自动识别为COLUMN NA M…](images/mercury_bank_account_setup_guide-37.webp 'CAPTION="none" STYLE="shadow"')

确认汇款信息，收款人收到16.43美元，汇往Column Na Mercury尾号1723的账户。确认无误后点击立即汇款。

![确认汇款信息，收款人收到16.43美元，汇往Column Na Mercury尾号1723的账户。确认无误后点击立即…](images/mercury_bank_account_setup_guide-38.webp 'CAPTION="none" STYLE="shadow"')

输入密码批准这笔汇款，这是Wise的例行安全验证。

![输入密码批准这笔汇款，这是Wise的例行安全验证。](images/mercury_bank_account_setup_guide-39.webp 'CAPTION="none" STYLE="shadow"')

然后Wise会向你的手机App发送通知，点击通知批准汇款。

![然后Wise会向你的手机App发送通知，点击通知批准汇款。](images/mercury_bank_account_setup_guide-40.webp 'CAPTION="none" STYLE="shadow"')

手机端会显示要批准此次汇款吗，汇出16.19美元给Kointe LLC，点击批准。

![手机端会显示要批准此次汇款吗，汇出16.19美元给Kointe LLC，点击批准。](images/mercury_bank_account_setup_guide-41.webp 'CAPTION="none" STYLE="shadow"')

批准后，资金开始处理，预计几个工作日内到账。Wise会在资金到账后通知你。

![批准后，资金开始处理，预计几个工作日内到账。Wise会在资金到账后通知你。](images/mercury_bank_account_setup_guide-42.webp 'CAPTION="none" STYLE="shadow"')

资金到账后，打开水星银行后台，Checking账户里就有16.43美元了，账户正式激活。

![资金到账后，打开水星银行后台，Checking账户里就有16.43美元了，账户正式激活。](images/mercury_bank_account_setup_guide-43.webp 'CAPTION="none" STYLE="shadow"')

点击进入Checking账户详情，右上角可以看到Routing number路由号和Account number账号，这两个信息后面连接Stripe的时候要用到。

![点击进入Checking账户详情，右上角可以看到Routing number路由号和Account number账号…](images/mercury_bank_account_setup_guide-44.webp 'CAPTION="none" STYLE="shadow"')

## 最后说两句

有了水星银行，就相当于有了美国公司的银行公户，跟国内公司开基本户是一个道理。接下来就可以用这个公户去注册 Stripe、开通其他金融服务，日常的资金进出和管理都走这个账户。

不过还是要提醒一句，美国公司后期报税比较麻烦，开之前一定要想清楚自己的业务到底需不需要，别盲目跟风。

## 相关阅读

- [美国公司注册与 EIN 申请](/post/2026/12/us_company_registration_guide/)
- [Wise 企业账户注册](/post/2026/12/wise_business_account_setup_guide/)
- [iFAST 英国银行开户](/post/2026/12/ifast_uk_bank_account_setup_guide/)
- [Stripe 开通与收款](/post/2026/12/stripe_us_account_setup_guide/)
- [万里汇海外地址证明](/post/2026/12/worldfirst_address_proof_guide/)
- [AI 出海账号注册与养号指南](/post/2026/12/ai_overseas_account_setup_guide/)
