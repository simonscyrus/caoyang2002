+++
title = "花了 151 美元，我把美国公司注册下来了：从 0 到 1 完整实操教程"
date = 2026-12-28T09:00:00+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["商业", "创业"]
tags = ["出海", "美国公司", "怀俄明州", "LLC", "EIN"]
series = "AI 编程产品出海"
weight = 0

description = "对比美国、香港和英国公司后，作者选择用 Northwest Registered Agent 注册怀俄明州 LLC。本文完整记录从注册账户、购买注册代理服务、补差价提交申请，到获得公司文件和通过传真向 IRS 免费申请 EIN 的全过程，总成本约 151 美元。"
summary = "对比美国、香港和英国公司后，作者选择用 Northwest Registered Agent 注册怀俄明州 LLC。本文完整记录从注册账户、购买注册代理服务、补差价提交申请，到获得公司文件和通过传真向 IRS 免费申请 EIN 的全过程，总成本约 151 美元。"
keywords = ["出海", "美国公司", "怀俄明州", "LLC", "EIN", "Northwest Registered Agent", "SS-4"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

现在AI普及之后，很多人都想做独立开发、想出海做业务。但折腾下来发现，没有个海外主体真的寸步难行——收款收不了，开户开不了，连有些平台都不让你进。我对比了香港、英国、美国好几个地方，最后选了美国。

选美国主要是因为有了公司和EIN就能开Stripe、开美国银行账户，支付链路就通了。另外怀俄明州确实香，LLC成员信息不公开，也没有州所得税，每年养着成本不高。

不过美国公司有个麻烦事，后期报税比较复杂，联邦税加州税，一般得找专业会计师处理。所以开海外公司之前，自己先调研清楚，别脑子一热就注册了。

我整理了几个常见海外主体的对比，放下面了。

| 对比维度 | 美国公司（怀俄明州LLC） | 香港公司 | 英国公司 |
| --- | --- | --- | --- |
| 注册成本 | 约100-300美元 | 约3000-6000港元 | 约50英镑起 |
| 年度维护费 | 约150-250美元/年 | 约4000-5000港元/年 | 约100英镑/年 |
| 税务情况 | 联邦税+州税，LLC穿透征税；怀俄明无州所得税 | 利得税8.25%-16.5%，属地征税 | 企业所得税19%-25% |
| 报税复杂度 | 高，需专业会计师 | 中，需做账审计 | 中，需年报+税务申报 |
| 银行开户 | 可远程线上开户（Mercury等） | 通常需赴港面签 | 可通过Wise等远程开户 |
| Stripe支持 | 支持最好，直接开通 | 支持，但需香港银行账户 | 支持 |
| 隐私保护 | 怀俄明州成员信息不公开 | 股东董事信息公开 | 信息公开 |
| 适合人群 | 独立开发者、跨境电商、不想跑线下 | 亚洲业务、需要香港银行 | 欧洲业务、预算极低 |

我当时选美国公司，还有个很现实的原因：注册香港公司之后，要专门跑一趟香港办银行卡，才能注册Stripe收款。而美国公司可以直接在线上开立美国银行账户（比如Mercury），我是懒得跑了，就选了美国。

我用的是Northwest Registered Agent这个平台，注册的怀俄明州LLC，前后花了151美元。具体怎么操作的，我一步步写下来了。

本期教程我还同步录制了一些视频内容，可以参考视频内容一起来操作。

## 开始之前

### 需要准备什么

- 一张可支付美元的信用卡或借记卡（注册代理服务约 125 美元，公司注册套餐补差价后合计约 142 美元）
- 常用邮箱、手机号和本人姓名拼音
- 真实的中国居住地址、联系电话（用于 SS-4 表格和后续银行开户）
- 可用的在线传真服务（如 Fax.Plus，约 8.99 美元/月）及可接收传真的账号
- 2–3 个英文公司备选名称、行业与业务描述
- 对后续年度维护费、报税义务和实际业务需求的基本判断

### 有哪些风险

- 美国公司不是注册完就结束，每年有注册代理费、州政府费用和报税成本；没有真实业务不建议注册。
- Northwest 的注册代理服务和公司注册服务分开收费，只买 125 美元代理服务不会自动向州政府提交注册，需要按客服指引补 17 美元差价。
- EIN 可在 IRS 官网免费申请，不要误开付费代办；中国人没有 SSN，通常只能通过传真或邮寄申请，等待时间不确定。
- 公司名称可能重名，注册前需查重；注册地址、居住地址和个人信息要真实一致，后续开户和平台审核都会核对。
- 非美国居民的美国税务合规较复杂，涉及联邦税和州税，业务量起来后建议找专业会计师。

### 建议操作顺序

1. 先比较美国、香港、英国等主体，确认业务确实需要美国公司。
2. 注册 Northwest 账户，购买注册代理服务；如果确定要注册公司，直接选择包含一年代理服务的公司注册套餐更省事。
3. 补差价并填写公司管理信息，提交公司注册申请。
4. 等州政府审批通过，下载 Formation Document、Operating Agreement 等公司文件。
5. 下载并填写 SS-4 表格，通过 Fax.Plus 传真给 IRS 申请 EIN。
6. 收到 EIN 确认传真后，再依次开 Mercury、Wise、Stripe 等账户。

---

## 01 注册一个Northwest账户

先打开Northwest Registered Agent的官网，点击页面右上角的Login按钮。

![先打开Northwest Registered Agent的官网，点击页面右上角的Login按钮。](images/us_company_registration_guide-01.webp 'CAPTION="none" STYLE="shadow"')

进去之后是登录页面，拉到最下面点击Create an account。

![进去之后是登录页面，拉到最下面点击Create an account。](images/us_company_registration_guide-02.webp 'CAPTION="none" STYLE="shadow"')

填写姓名、邮箱、密码。密码要求8位以上，大小写字母、数字、特殊字符都要有。填完勾选人机验证，点击Create Account。

![填写姓名、邮箱、密码。密码要求8位以上，大小写字母、数字、特殊字符都要有。填完勾选人机验证，点击Create Acc…](images/us_company_registration_guide-03.webp 'CAPTION="none" STYLE="shadow"')

注册完自动登录，进到账户仪表盘。

## 02 把你的公司添加到账户里

登录之后，顶部导航栏有个Services，鼠标放上去会弹出下拉菜单，点击Business分类下面的Registered Agent。

![登录之后，顶部导航栏有个Services，鼠标放上去会弹出下拉菜单，点击Business分类下面的Registere…](images/us_company_registration_guide-04.webp 'CAPTION="none" STYLE="shadow"')

进到Registered Agent Services页面，点击右上角蓝色的Get a Registered Agent按钮。

![进到Registered Agent Services页面，点击右上角蓝色的Get a Registered Age…](images/us_company_registration_guide-05.webp 'CAPTION="none" STYLE="shadow"')

接下来会进入一个向导流程，一步步问你公司的基本信息。

第一步默认选的是Start a new business，不用改，直接点击Continue。

![第一步默认选的是Start a new business，不用改，直接点击Continue。](images/us_company_registration_guide-06.webp 'CAPTION="none" STYLE="shadow"')

第二步选择公司注册州，我选的是Wyoming（怀俄明州），选好点击Continue。

![第二步选择公司注册州，我选的是Wyoming（怀俄明州），选好点击Continue。](images/us_company_registration_guide-07.webp 'CAPTION="none" STYLE="shadow"')

第三步选择公司类型，选LLC就行，结构简单成本低，选好点击Continue。

![第三步选择公司类型，选LLC就行，结构简单成本低，选好点击Continue。](images/us_company_registration_guide-08.webp 'CAPTION="none" STYLE="shadow"')

第四步给公司起名字，左边填公司名，右边选后缀，默认是LLC。注意公司名不能和已有的公司重名，不过后面系统会自动查，填好点击Continue。

![第四步给公司起名字，左边填公司名，右边选后缀，默认是LLC。注意公司名不能和已有的公司重名，不过后面系统会自动查，填…](images/us_company_registration_guide-09.webp 'CAPTION="none" STYLE="shadow"')

第五步确认信息，看看公司名、州、实体类型对不对，没问题就点击Add to Account。

![第五步确认信息，看看公司名、州、实体类型对不对，没问题就点击Add to Account。](images/us_company_registration_guide-10.webp 'CAPTION="none" STYLE="shadow"')

然后页面会提示你公司已经添加到账户了，点击Continue继续。

![然后页面会提示你公司已经添加到账户了，点击Continue继续。](images/us_company_registration_guide-11.webp 'CAPTION="none" STYLE="shadow"')

## 03 购买注册代理服务（125美元/年）

添加完公司之后，会进到Hire Us页面，这里列了一堆服务。找到Registered Agent Services（注册代理服务），管辖州选择Wyoming，价格是125美元一年，点击Add to Cart加入购物车。

![添加完公司之后，会进到Hire Us页面，这里列了一堆服务。找到Registered Agent Services（…](images/us_company_registration_guide-12.webp 'CAPTION="none" STYLE="shadow"')

如果一开始就确定要注册美国公司，也可以直接购买 Northwest 的公司注册套餐：39 美元 Business Formation（企业成立）+ 103 美元怀俄明州政府费用，免费包含一年注册代理服务，总计 142 美元，比先单独买 125 美元代理再补 17 美元差价更省事。结账页的 Renewal Service 是年度续订报告服务（100 美元 + 州政府费用），可按需开启或关闭。

![Northwest 公司注册套餐结账页：39 美元企业成立 + 103 美元怀俄明州政府费用，含一年注册代理服务，总计 142 美元](images/us_company_registration_guide-44.webp 'CAPTION="none" STYLE="shadow"')

接下来会看到一些推荐服务，比如EIN（税号）申请、邮件扫描服务、39美元公司注册等。如果只是先买注册代理服务，这里先别急着加，直接点击Checkout去结账；EIN后面可以自己免费申请，不用花这200美元。

![接下来会看到一些推荐服务，比如EIN（税号）申请、邮件扫描服务、39美元公司注册等。这里先别急着加，直接点击Chec…](images/us_company_registration_guide-13.webp 'CAPTION="none" STYLE="shadow"')

结账页面第一步是添加付款方式，点击Add Payment Method。

![结账页面第一步是添加付款方式，点击Add Payment Method。](images/us_company_registration_guide-14.webp 'CAPTION="none" STYLE="shadow"')

然后选择Credit/Debit Cards（信用卡/借记卡），点击+ Add card添加卡片。

![然后选择Credit/Debit Cards（信用卡/借记卡），点击+ Add card添加卡片。](images/us_company_registration_guide-15.webp 'CAPTION="none" STYLE="shadow"')

填写信用卡信息：持卡人姓名、卡号、有效期、CVC，还有账单地址。账单地址填你自己的地址就行。填完勾选同意条款，点击Add Payment Method。

![填写信用卡信息：持卡人姓名、卡号、有效期、CVC，还有账单地址。账单地址填你自己的地址就行。填完勾选同意条款，点击A…](images/us_company_registration_guide-16.webp 'CAPTION="none" STYLE="shadow"')

卡片添加成功后，回到结账页面。这时候Place Order按钮就亮了，可以输入优惠码（有的话），然后点击Place Order下单。

![卡片添加成功后，回到结账页面。这时候Place Order按钮就亮了，可以输入优惠码（有的话），然后点击Place…](images/us_company_registration_guide-17.webp 'CAPTION="none" STYLE="shadow"')

下单之后会弹出一个核实账户联系信息的窗口，填写你的姓名、电话、邮箱、地址、城市、州、邮编、国家。国家选China。填完点击Save保存。

![下单之后会弹出一个核实账户联系信息的窗口，填写你的姓名、电话、邮箱、地址、城市、州、邮编、国家。国家选China。填…](images/us_company_registration_guide-18.webp 'CAPTION="none" STYLE="shadow"')

然后就到了订单成功页面，显示Thank you for your order。这里能看到你的注册代理服务详情，包括公司名、注册代理名称（Northwest Registered Agent Service Inc）、地址、管辖州（Wyoming）、服务起止日期。点击Go to My Account回到账户。

![然后就到了订单成功页面，显示Thank you for your order。这里能看到你的注册代理服务详情，包括公…](images/us_company_registration_guide-19.webp 'CAPTION="none" STYLE="shadow"')

到这里，注册代理服务就买好了。接下来还要填公司管理信息。

## 04 填写公司管理信息

回到账户，右上角有个Set Up Free Services按钮，点击可以设置免费服务：美国电话号码、域名、企业邮箱、网站托管、品牌保护，都是买注册代理服务送的。

![回到账户，右上角有个Set Up Free Services按钮，点击可以设置免费服务：美国电话号码、域名、企业邮箱…](images/us_company_registration_guide-20.webp 'CAPTION="none" STYLE="shadow"')

![回到账户，右上角有个Set Up Free Services按钮，点击可以设置免费服务：美国电话号码、域名、企业邮箱…（21）](images/us_company_registration_guide-21.webp 'CAPTION="none" STYLE="shadow"')

设置完免费服务之后，回到账户首页，Action Items下面会有一个Registered Agent Service的待办事项，点击View进去填信息。

![设置完免费服务之后，回到账户首页，Action Items下面会有一个Registered Agent Servic…](images/us_company_registration_guide-22.webp 'CAPTION="none" STYLE="shadow"')

Management Type选Member Managed，公司所有者自己管理，一般都选这个。

然后填Communications Contact，填你的姓名、邮箱、电话、地址。

![然后填Communications Contact，填你的姓名、邮箱、电话、地址。](images/us_company_registration_guide-23.webp 'CAPTION="none" STYLE="shadow"')

接下来添加Member，点击Add Member，填写你的姓名、地址、城市、州/省、邮编、国家（选China），填完点击Add Member。

![接下来添加Member，点击Add Member，填写你的姓名、地址、城市、州/省、邮编、国家（选China），填完…](images/us_company_registration_guide-24.webp 'CAPTION="none" STYLE="shadow"')

都填完之后点击Submit提交。回到公司详情页，Action Items会显示You're All Caught Up，说明这一步搞定了。

![都填完之后点击Submit提交。回到公司详情页，Action Items会显示You're All Caught U…](images/us_company_registration_guide-25.webp 'CAPTION="none" STYLE="shadow"')

你还可以在业务详情里看到公司的基本信息，公司类型是Wyoming LLC，管理类型是Member Managed。

![你还可以在业务详情里看到公司的基本信息，公司类型是Wyoming LLC，管理类型是Member Managed。](images/us_company_registration_guide-26.webp 'CAPTION="none" STYLE="shadow"')

到这里，注册代理服务的信息就填完了。接下来填个人信息的时候遇到了个问题，也正是这个问题让我发现还得补差价。

## 05 发邮件咨询邮编问题，结果发现还得补差价

填到个人信息的时候遇到个问题：Northwest的系统邮编输入框只能填5位数，但中国的邮编是6位数，怎么填都不对。我就给客服发了封邮件问怎么处理。

客服回复说邮编的问题好解决，他们可以帮我手动改。但紧接着说了一个我没料到的事：我目前只买了注册代理服务，还没有提交公司注册申请。如果需要他们代办公司注册，得额外付费。

他们有个公司注册套餐，包含一年的注册代理服务，总价142美元。我已经付了125美元的注册代理费，可以抵扣，只需要补17美元差价。

![他们有个公司注册套餐，包含一年的注册代理服务，总价142美元。我已经付了125美元的注册代理费，可以抵扣，只需要补1…](images/us_company_registration_guide-27.webp 'CAPTION="none" STYLE="shadow"')

然后客服告诉我去账户的发票页面支付剩下的17美元，支付完之后还需要填写一份归档表格。

![然后客服告诉我去账户的发票页面支付剩下的17美元，支付完之后还需要填写一份归档表格。](images/us_company_registration_guide-28.webp 'CAPTION="none" STYLE="shadow"')

这里提醒一下，Northwest的注册代理服务和公司注册服务是分开收费的。前者只是给你一个美国地址收信件，后者才是真正向州政府提交注册申请。一开始直接买公司注册套餐最省事，142美元包含一年注册代理服务。

## 06 提交公司注册申请

补完17美元差价之后，回到账户首页，Action Items下面会出现一个新的待办事项：Complete Your Order，状态标着Critical（紧急）。点击Complete Order按钮进去。

![补完17美元差价之后，回到账户首页，Action Items下面会出现一个新的待办事项：Complete Your…](images/us_company_registration_guide-29.webp 'CAPTION="none" STYLE="shadow"')

![补完17美元差价之后，回到账户首页，Action Items下面会出现一个新的待办事项：Complete Your…（30）](images/us_company_registration_guide-30.webp 'CAPTION="none" STYLE="shadow"')

注册申请分三步：Business Details、People & Roles、Review & Submit。

### 第一步：Business Details

公司名称系统会自动查，显示绿色available就没问题。Industry选你实际做的行业，我选的Information。

File EIN Paperwork For Me这个开关千万别开！EIN可以自己去IRS官网免费申请，不用花这50或200美元。后面我会写怎么自己申请。

Principal Address有三个选项，我选的第一个Registered Agent Address，免费，用Northwest的地址保护隐私。另外两个是虚拟商务地址（每月20美元起）和自己填地址，有需要可以选。

![Principal Address有三个选项，我选的第一个Registered Agent Address，免费，用…](images/us_company_registration_guide-31.webp 'CAPTION="none" STYLE="shadow"')

![Principal Address有三个选项，我选的第一个Registered Agent Address，免费，用…（32）](images/us_company_registration_guide-32.webp 'CAPTION="none" STYLE="shadow"')

填完点击Continue。

### 第二步：People & Roles

这一步信息之前填过会自动带出来，检查没问题点击Continue就行。

### 第三步：Review & Submit

最后一步审核所有信息，没问题就选择处理速度。标准处理免费，加急150美元，我选的标准处理。然后点击Submit Your Order提交。

![最后一步审核所有信息，没问题就选择处理速度。标准处理免费，加急150美元，我选的标准处理。然后点击Submit Yo…](images/us_company_registration_guide-33.webp 'CAPTION="none" STYLE="shadow"')

提交之后会看到Order Received页面，显示你的公司即将正式成立。Northwest会准备好文件，提交给怀俄明州政府，州政府审核通过后会发邮件通知你。

![提交之后会看到Order Received页面，显示你的公司即将正式成立。Northwest会准备好文件，提交给怀俄…](images/us_company_registration_guide-34.webp 'CAPTION="none" STYLE="shadow"')

到这里，整个注册流程就走完了。接下来就是等州政府审批，一般需要几天到一两周不等。审批通过后，你就正式拥有一家美国公司了。

## 07 公司注册成功了，长这样

提交之后等了两天，8月8日公司就正式注册成功了，比预计的8月19日早了11天。回到账户的Filing Orders页面，能看到订单状态已经变成了Completed（已完成），实际完成日期是8月8日。

![提交之后等了两天，8月8日公司就正式注册成功了，比预计的8月19日早了11天。回到账户的Filing Orders页…](images/us_company_registration_guide-35.webp 'CAPTION="none" STYLE="shadow"')

点击进去看订单详情，状态显示注册完成。时间线很清楚：8月6日下单 → 8月7日处理中 → 8月8日提交给州政府 → 8月8日注册完成。整个过程从下单到完成只用了3天，比我预想的快很多。

![点击进去看订单详情，状态显示注册完成。时间线很清楚：8月6日下单 → 8月7日处理中 → 8月8日提交给州政府 →…](images/us_company_registration_guide-36.webp 'CAPTION="none" STYLE="shadow"')

注册成功之后，Northwest会给你生成3份公司文件：Initial Resolution（初步决议）、Operating Agreement（运营协议）、Formation Document（成立文件），都可以在账户的Documents页面下载。这些文件后面开银行账户、申请EIN、注册Stripe的时候都会用到，记得保存好。

![注册成功之后，Northwest会给你生成3份公司文件：Initial Resolution（初步决议）、Opera…](images/us_company_registration_guide-37.webp 'CAPTION="none" STYLE="shadow"')

到这里，你的美国公司就正式成立了。接下来是申请EIN、开银行账户、注册Stripe。EIN的申请步骤我整理在下面。

## 08 申请EIN（联邦税号）

EIN就是美国联邦税号，相当于公司的身份证号。有了EIN才能开美国银行账户、才能注册Stripe收款、才能报税。这个是免费申请的，不需要找代理花钱。

不过有个坑得提前说一下，中国人没有美国SSN（社会安全号），所以不能在IRS官网在线申请EIN，只能通过传真或者邮寄的方式申请。我选的是传真，比邮寄快很多。

第一步，到IRS官网下载SS-4表格。搜索Form SS-4 IRS就能找到，或者直接去irs.gov/FormSS4。在页面上找到Form SS-4的PDF下载链接，点进去就是表格。

![第一步，到IRS官网下载SS-4表格。搜索Form SS-4 IRS就能找到，或者直接去irs.gov/FormSS…](images/us_company_registration_guide-38.webp 'CAPTION="none" STYLE="shadow"')

点击进去就是SS-4表格的PDF预览，右上角可以下载。

![点击进去就是SS-4表格的PDF预览，右上角可以下载。](images/us_company_registration_guide-39.webp 'CAPTION="none" STYLE="shadow"')

第二步，填写SS-4表格。我把每一行怎么填的都标注出来了，不确定的地方是问的GPT，放下面给大家参考。

![第二步，填写SS-4表格。我把每一行怎么填的都标注出来了，不确定的地方是问的GPT，放下面给大家参考。](images/us_company_registration_guide-40.webp 'CAPTION="none" STYLE="shadow"')

第1行：填公司的法定名称，就是你注册时用的公司名。

第2行：品牌名称（trade name），如果和公司名一样就空着。

第3行：执行人、管理人等信息，空着就行。

第4a/4b行：邮寄地址，填代理公司提供的邮寄地址。

第5a/5b行：公司的实际经营地址，填你自己的真实地址（中国地址）。

第6行：公司主要业务所在的国家和州，填你自己的真实地址。

第7a行：责任人姓名，填你自己的姓名（拼音）。

第7b行：SSN/ITIN/EIN，外国人没有SSN，填Foreign就行。

第8a行：是不是有限责任公司LLC，选Yes。

第8b行：LLC成员数量，填1（如果你是唯一成员）。

第8c行：LLC是不是在美国成立的，选Yes。

第9a行：公司实体类型，选Other (specify)，然后在旁边注明是single-member LLC（我是问的GPT）。

第9b行：如果是公司，填注册州；LLC的话空着。

第10行：申请原因，选Other (specify)，然后写Started new business之类的（我是问的GPT）。

第11行：公司成立日期，填你注册成功的日期。

第12行：会计年度结束月份，填12月（日历年）。

第13行：未来12个月预计最高员工数，不准备在美国雇人就填0。

第14行：如果预计工资税负债不超过1000美元，可以勾选按年报税。我没勾，大家根据自己情况来。

第15行：第一次发工资的日期，不雇人就空着。

第16行：公司主要经营活动，选Other (specify)，然后具体写你做什么（我是让GPT帮我写的）。

第17行：公司主要业务的具体描述，也是让GPT帮我写的。

第18行：之前有没有申请过EIN，选No。

Third Party Designee部分：全部空着，不要填。

最后签名：电子签名，签你本人的名字和职务（比如Member），填日期。

申请人电话：填你的电话号码。

申请人传真：填你的传真号码（如果有的话，没有可以空着）。

第三步，通过传真把填好的表格发给IRS。我用的是Fax.Plus这个在线传真服务，官网是https://app.fax.plus/。IRS的传真号码是+1 304 707 9471。

![第三步，通过传真把填好的表格发给IRS。我用的是Fax.Plus这个在线传真服务，官网是https://app.fa…](images/us_company_registration_guide-41.webp 'CAPTION="none" STYLE="shadow"')

打开Fax.Plus之后，点击顶部的Send Fax，然后在收件人那里填写IRS的传真号码，上传填好的SS-4表格PDF，点击Send就行。发完之后会弹出Fax submission started的提示，每页传输大约需要1分钟。

![打开Fax.Plus之后，点击顶部的Send Fax，然后在收件人那里填写IRS的传真号码，上传填好的SS-4表格P…](images/us_company_registration_guide-42.webp 'CAPTION="none" STYLE="shadow"')

![打开Fax.Plus之后，点击顶部的Send Fax，然后在收件人那里填写IRS的传真号码，上传填好的SS-4表格P…（43）](images/us_company_registration_guide-43.webp 'CAPTION="none" STYLE="shadow"')

Fax.Plus按月包月，一个月8.99美金，这个费用也算到总成本里。不建议找Fiverr上的找印度三哥代办，不专业容易办砸，自己填个表发个传真的事，放心。

## 最后说几句

第一，不要为了开美国公司而开美国公司，得有具体的实际业务需求。如果只是觉得酷或者以后可能用得上，别折腾，每年维护费、报税费都是实打实的支出。

第二，税务问题比你想象的复杂，只要有资金进账就面临联邦税、州税各种问题，非美国人报税规则还不一样，搞不好就是罚款。

第三，想清楚你的业务和客户属性再动手。客户是美国人吗？需要Stripe收款吗？需要美国银行账户吗？这些问题的答案决定了你到底需不需要美国公司。

## 相关阅读

- [Mercury 水星银行开户](/post/2026/12/mercury_bank_account_setup_guide/)
- [Wise 企业账户注册](/post/2026/12/wise_business_account_setup_guide/)
- [iFAST 英国银行开户](/post/2026/12/ifast_uk_bank_account_setup_guide/)
- [Stripe 开通与收款](/post/2026/12/stripe_us_account_setup_guide/)
- [万里汇海外地址证明](/post/2026/12/worldfirst_address_proof_guide/)
- [AI 出海账号注册与养号指南](/post/2026/12/ai_overseas_account_setup_guide/)
