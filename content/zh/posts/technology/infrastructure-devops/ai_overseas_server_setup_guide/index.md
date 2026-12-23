+++
title = "AI 编程出海服务器购买与初始化：腾讯云、Hetzner、SSH 安全加固、防火墙与 VSCode 远程开发"
date = 2026-12-24T00:30:00+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["技术", "基础设施"]
tags = ["服务器", "Hetzner", "腾讯云", "SSH", "VSCode"]
series = "AI 编程产品出海"
weight = 0

description = "AI 编程出海需要一台稳定且安全的服务器。本文对比腾讯云轻量应用服务器与 Hetzner Cloud 的选购要点，手把手完成 SSH 密钥配置、root 登录、SSH 安全加固、防火墙设置和 VSCode Remote SSH 远程开发，并补充 Codex 插件授权。"
summary = "AI 编程出海需要一台稳定且安全的服务器。本文对比腾讯云轻量应用服务器与 Hetzner Cloud 的选购要点，手把手完成 SSH 密钥配置、root 登录、SSH 安全加固、防火墙设置和 VSCode Remote SSH 远程开发，并补充 Codex 插件授权。"
keywords = ["服务器", "Hetzner", "腾讯云", "SSH", "VSCode", "防火墙", "远程开发"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

OpenClaw、Hermes 以及后续的浏览器自动化，都跑在一台远程服务器上。服务器选型、SSH 登录安全和防火墙，是后面所有步骤的地基。

本文对比腾讯云轻量应用服务器与 Hetzner Cloud 两种方案，并从本地生成 SSH 密钥开始，完成密钥绑定、root 登录、SSH 安全加固、防火墙配置和 VSCode Remote SSH 远程开发，最后在远程环境里安装 Codex 插件并完成授权。

## 第一部分：服务器选购指南

> 做 AI 编程出海，服务器两个方向二选一就够了：

- 新手向：腾讯云轻量（¥199/年 2C4G），活动价便宜，中文控制台，出问题有人管

- 出海重度向：Hetzner（€14.49/月 4C8G），欧洲机房，现在注册卡的比较严（需要护照）

### 腾讯云服务器

https://cloud.tencent.com/act/pro/lighthouse-moltbot

推荐买 2 核 4G 的这个👇

![推荐买 2 核 4G 的这个👇](images/ai_overseas_server_setup_guide-01.webp 'CAPTION="none" STYLE="shadow"')

直接购买，镜像选择 OpenClaw 或 Hermes，地域选择硅谷。

> Hermes 经过我们的实测，比 OpenClaw 各方面的表现（工具执行、稳定性、token 消耗等）都好很多， 推荐大家优先选择 Hermes 作为镜像。

![Hermes 经过我们的实测，比 OpenClaw](images/ai_overseas_server_setup_guide-02.webp 'CAPTION="none" STYLE="shadow"')

购买完成后，会直接来到如下界面👇

![购买完成后，会直接来到如下界面👇](images/ai_overseas_server_setup_guide-03.webp 'CAPTION="none" STYLE="shadow"')

### Hetzner 云服务器

注册入口： https://www.hetzner.com/cloud

![注册入口： https://www.hetzner](images/ai_overseas_server_setup_guide-04.webp 'CAPTION="none" STYLE="shadow"')

![注册入口： https://www.hetzner](images/ai_overseas_server_setup_guide-05.webp 'CAPTION="none" STYLE="shadow"')

长久使用，直接选 CPX32， €14.49/月。

> 缺点要说清楚：

- 全英文控制台

- 注册要护照/驾照实名验证，新号可能被风控（解决办法：注册时信息填真实，头 24h 别疯狂创建销毁机器）

- 没有国内镜像加速，拉 docker hub 快但拉 npm 中国镜像慢

流程：

1. 注册账号 → 邮箱验证 → 身份验证（上传证件，一般几小时过）

![注册账号 → 邮箱验证 → 身份验证 上传证件，一般](images/ai_overseas_server_setup_guide-06.webp 'CAPTION="none" STYLE="shadow"')

1. Console → New Project → Add Server

![Console → New Project → Ad](images/ai_overseas_server_setup_guide-07.webp 'CAPTION="none" STYLE="shadow"')

1. Location 选 Nuremberg（德国，离国内 RTT 约 250ms）或 Ashburn（美东，连 OpenAI 最快）

![Location 选 Nuremberg 德国，离国](images/ai_overseas_server_setup_guide-08.webp 'CAPTION="none" STYLE="shadow"')

1. Image 选 Ubuntu 24.04

![Image 选 Ubuntu 24.04](images/ai_overseas_server_setup_guide-09.webp 'CAPTION="none" STYLE="shadow"')

1. Type 选 Regular Performance → CPX32

> 美东目前好像选不了 32 系列，只能选 31，31 是上一代的版本，会比较贵。想选 32 的话可以把地域改为德国。

![美东目前好像选不了 32 系列，只能选 31，31](images/ai_overseas_server_setup_guide-10.webp 'CAPTION="none" STYLE="shadow"')

1. SSH keys 这一步直接贴公钥（下一节讲怎么生成），强烈建议 跳过密码登录

![SSH keys 这一步直接贴公钥 下一节讲怎么生成](images/ai_overseas_server_setup_guide-11.webp 'CAPTION="none" STYLE="shadow"')

1. Firewalls 先不勾，后面单独配

1. Create & Buy Now

![Create & Buy Now](images/ai_overseas_server_setup_guide-12.webp 'CAPTION="none" STYLE="shadow"')

创建完 30 秒内分配公网 IP，直接可以 ssh 上去。

## 第二部分： SSH 密钥与安全登录

> 无论腾讯云还是 Hetzner，都 首选密钥登录、关闭密码登录。最近不少人用密码登录被爆破挖矿，一个月云厂商账单几千块，血泪教训。

### 本地生成 SSH 密钥（一次生成，终身使用）

#### Mac / Linux

打开终端（把 email 改成你自己的）：

```bash
ssh-keygen -t ed25519 -C "your_email@example.com" -f ~/.ssh/openclaw
```

一路回车（passphrase 可留空，也可设密码加强保护）。生成两个文件：

- ~/.ssh/openclaw （私钥，严禁外传）

- ~/.ssh/openclaw.pub （公钥，贴给服务器）

#### Windows

打开 PowerShell（把 email 改成你自己的）：

```bash
ssh-keygen -t ed25519 -C "your_email@example.com" -f $env:USERPROFILE\.ssh\openclaw
```

生成在 C:\Users\你的用户名\.ssh\ 下。

#### 查看公钥内容（等下要贴）：

```bash
cat ~/.ssh/openclaw.pub
# Windows: type %USERPROFILE%\.ssh\openclaw.pub
```

### 绑定密钥到服务器

#### Hetzner（简单，创建时就绑定）

创建服务器时的 SSH keys 框，把 openclaw.pub 内容粘进去，保存。

![创建服务器时的 SSH keys 框，把 openc](images/ai_overseas_server_setup_guide-13.webp 'CAPTION="none" STYLE="shadow"')

一步到位，root 直接登录，没有中间商赚差价。

#### 腾讯云（后绑定，步骤稍多）

轻量云服务器控制台左侧 → 密钥 → 新建密钥：

选择 使用已有公钥，名称用 openclaw，把 openclaw.pub 内容粘进去，保存。

![选择 使用已有公钥 ，名称用 openclaw，把](images/ai_overseas_server_setup_guide-14.webp 'CAPTION="none" STYLE="shadow"')

创建完毕后，直接点击绑定实例：

![创建完毕后，直接点击绑定实例](images/ai_overseas_server_setup_guide-15.webp 'CAPTION="none" STYLE="shadow"')

勾选实例，并同意强制关机，即可绑定实例：

![勾选实例，并同意强制关机，即可绑定实例](images/ai_overseas_server_setup_guide-16.webp 'CAPTION="none" STYLE="shadow"')

现在，回到服务器概要界面，找到绑定密钥，再看就能发现密钥已经绑定了

![现在，回到服务器概要界面，找到绑定密钥，再看就能发现](images/ai_overseas_server_setup_guide-17.webp 'CAPTION="none" STYLE="shadow"')

![现在，回到服务器概要界面，找到绑定密钥，再看就能发现](images/ai_overseas_server_setup_guide-18.webp 'CAPTION="none" STYLE="shadow"')

打开服务器，尝试用密钥登录试试看

![打开服务器，尝试用密钥登录试试看](images/ai_overseas_server_setup_guide-19.webp 'CAPTION="none" STYLE="shadow"')

点击登录，选择密钥登录

![点击登录，选择密钥登录](images/ai_overseas_server_setup_guide-20.webp 'CAPTION="none" STYLE="shadow"')

在弹出的登录页面，连接协议 -> 终端连接（SSH），验证方式 -> 密钥验证；密钥选择刚刚在服务器上下载下来的密钥文件，用户名默认就是 Ubuntu

![在弹出的登录页面，连接协议 - 终端连接 SSH](images/ai_overseas_server_setup_guide-21.webp 'CAPTION="none" STYLE="shadow"')

登录之后，默认登录的用户就是 Ubuntu；如果想实现用密钥直接登录 root，可以按照下面的方式进行操作

在终端执行以下命令，将公钥复制给 root

```bash
sudo cp /home/ubuntu/.ssh/authorized_keys /root/.ssh/authorized_keys
```

![在终端执行以下命令，将公钥复制给 root](images/ai_overseas_server_setup_guide-22.webp 'CAPTION="none" STYLE="shadow"')

修改 SSH 配置允许 root 登录

```bash
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
sudo systemctl restart sshd
```

![修改 SSH 配置允许 root 登录](images/ai_overseas_server_setup_guide-23.webp 'CAPTION="none" STYLE="shadow"')

退出，重新用 root 用户登录试试看

![退出，重新用 root 用户登录试试看](images/ai_overseas_server_setup_guide-24.webp 'CAPTION="none" STYLE="shadow"')

登录用户改为 root

![登录用户改为 root](images/ai_overseas_server_setup_guide-25.webp 'CAPTION="none" STYLE="shadow"')

这样，登录用户就成功切换为 root 了

![这样，登录用户就成功切换为 root 了](images/ai_overseas_server_setup_guide-26.webp 'CAPTION="none" STYLE="shadow"')

#### SSH 安全加固（必做）

登进 root 后，第一件事 关掉密码登录。创建一个 drop-in 配置（不动主配置文件，升级时不会丢）：

```bash
cat > /etc/ssh/sshd_config.d/99-hardening.conf <<'EOF'
PermitRootLogin prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no
ChallengeResponseAuthentication no
MaxAuthTries 3
X11Forwarding no
EOF

systemctl restart ssh
```

![登进 root 后，第一件事 关掉密码登录 。创建一](images/ai_overseas_server_setup_guide-27.webp 'CAPTION="none" STYLE="shadow"')

装个 fail2ban，自动 ban 暴力破解 IP：

```bash
apt update && apt install -y fail2ban
systemctl enable --now fail2ban
```

![装个 fail2ban，自动 ban 暴力破解 IP](images/ai_overseas_server_setup_guide-28.webp 'CAPTION="none" STYLE="shadow"')

---

## 第三部分：防火墙配置

> 一定要记得开防火墙，不然你的机器就相当于是完全暴露在别人面前，毫无安全可言！

### Hetzner Cloud Firewall

Console → Firewalls → Create Firewall:

![Console → Firewalls → Crea](images/ai_overseas_server_setup_guide-29.webp 'CAPTION="none" STYLE="shadow"')

![Console → Firewalls → Crea](images/ai_overseas_server_setup_guide-30.webp 'CAPTION="none" STYLE="shadow"')

入站规则（Inbound）：

| Protocol | Port | Source |
| --- | --- | --- |
| TCP | 22 | 你的家用 IP/32 或 0.0.0.0/0 |
| TCP | 80 | 0.0.0.0/0 |
| TCP | 443 | 0.0.0.0/0 |

出站规则（Outbound）：保持默认全放行。

创建后 Apply to → 选你的服务器。

### 腾讯云

> 腾讯云默认的防火墙是开着的，检查一下防火墙配置界面没问题就行：

![腾讯云默认的防火墙是开着的 ，检查一下防火墙配置界面](images/ai_overseas_server_setup_guide-31.webp 'CAPTION="none" STYLE="shadow"')

---

## 第四部分：VSCode 远程开发配置

> 本地装 VSCode， 直接编辑服务器上的文件，爽感拉满。

### 安装 VSCode 并登录服务器

1、打开 VSCode 官网下载 VSCode： https://code.visualstudio.com/download，根据自己的系统选择合适的版本下载安装

![打开 VSCode 官网下载 VSCode： htt](images/ai_overseas_server_setup_guide-32.webp 'CAPTION="none" STYLE="shadow"')

2、安装完成后，打开 VSCode

![安装完成后，打开 VSCode](images/ai_overseas_server_setup_guide-33.webp 'CAPTION="none" STYLE="shadow"')

3、安装 Remote SSH 扩展，打开右侧 倒数第二个图标，搜索 Remote SSH， 之后点击安装即可 （因为我这里已经安装过了，所以就没有安装的提示了）

![安装 Remote SSH 扩展，打开右侧 倒数第二](images/ai_overseas_server_setup_guide-34.webp 'CAPTION="none" STYLE="shadow"')

安装完成之后，可以选择左侧类似电脑的图标；点击 + 号可以添加新主机

![安装完成之后，可以选择左侧类似电脑的图标；点击 +](images/ai_overseas_server_setup_guide-35.webp 'CAPTION="none" STYLE="shadow"')

点击完之后，在上面输入 ssh root@你的服务器 IP

![点击完之后，在上面输入 ssh root@你的服务器](images/ai_overseas_server_setup_guide-36.webp 'CAPTION="none" STYLE="shadow"')

选择配置文件并打开

![选择配置文件并打开](images/ai_overseas_server_setup_guide-37.webp 'CAPTION="none" STYLE="shadow"')

点击确定后，提示词主机已添加；选择 Open Config 打开配置文件

![点击确定后，提示词主机已添加；选择 Open Con](images/ai_overseas_server_setup_guide-38.webp 'CAPTION="none" STYLE="shadow"')

将下面的信息替换为你自己的信息，然后保存进配置文件中

```text
HostName 你的服务器IP
User root
Port 22
IdentityFile  你的密钥文件具体存放路径  # D:\Downloads\potter.pem （这是我的密钥文件存放的位置）
IdentitiesOnly yes
ServerAliveInterval 60
```

> Windows 的 IdentityFile 路径写 C:\Users\你的用户名\.ssh\openclaw，反斜杠不用转义。

> ServerAliveInterval 60 防止空闲被断开，写代码写一半连接掉线最烦人。

![ServerAliveInterval 60 防止空](images/ai_overseas_server_setup_guide-39.webp 'CAPTION="none" STYLE="shadow"')

再次点开远程浏览器，右侧的电脑图标，就会看到保存的主机已经在列表中了；点击红色箭头，即可连接到服务器

![再次点开远程浏览器，右侧的电脑图标，就会看到保存的主](images/ai_overseas_server_setup_guide-40.webp 'CAPTION="none" STYLE="shadow"')

连接服务器之后，就可以打开服务器上的任意文件和目录了；选择 Open Folde，打开服务器上的目录

![连接服务器之后，就可以打开服务器上的任意文件和目录了](images/ai_overseas_server_setup_guide-41.webp 'CAPTION="none" STYLE="shadow"')

选择 ok， 就可以打开 root 目录了

![选择 ok， 就可以打开 root 目录了](images/ai_overseas_server_setup_guide-42.webp 'CAPTION="none" STYLE="shadow"')

选择信任此目录即可

![选择信任此目录即可](images/ai_overseas_server_setup_guide-43.webp 'CAPTION="none" STYLE="shadow"')

这样，就打开了 root 目录，现在就可以在本地直接操作服务器上的文件了

![这样，就打开了 root 目录，现在就可以在本地直接](images/ai_overseas_server_setup_guide-44.webp 'CAPTION="none" STYLE="shadow"')

### 安装 Codex 并完成授权

1、选择最后一个图标，打开扩展；在搜索框中输入 Codex

![选择最后一个图标，打开扩展；在搜索框中输入 Code](images/ai_overseas_server_setup_guide-45.webp 'CAPTION="none" STYLE="shadow"')

2、搜索框下方第一个就是 Codex，点击蓝色的安装按钮即可；安装之后在右上角会多出一个 Codex 的图标

![搜索框下方第一个就是 Codex，点击蓝色的安装按钮](images/ai_overseas_server_setup_guide-46.webp 'CAPTION="none" STYLE="shadow"')

3、鼠标点击打开即可，就会出现如下的界面

![鼠标点击打开即可，就会出现如下的界面](images/ai_overseas_server_setup_guide-47.webp 'CAPTION="none" STYLE="shadow"')

4、点击红色箭头所指的按钮，开始进行 chatGPT 授权认证；点击之后会在浏览器中自动打开 chatGPT 登录界面，输入用户名与密码进行登录即可

![点击红色箭头所指的按钮，开始进行 chatGPT 授](images/ai_overseas_server_setup_guide-48.webp 'CAPTION="none" STYLE="shadow"')

5、登录成功后，弹出 Codex 的授权页面，直接点击继续即可

![登录成功后，弹出 Codex 的授权页面，直接点击继](images/ai_overseas_server_setup_guide-49.webp 'CAPTION="none" STYLE="shadow"')

6、之后就可以正常使用了，至此，Codex 登录授权就已经完成了。我们可以通过插件面板和它进行对话：

![之后就可以正常使用了，至此，Codex 登录授权就已](images/ai_overseas_server_setup_guide-50.webp 'CAPTION="none" STYLE="shadow"')

服务器就绪后，就可以开始部署 AI Agent 了：

- [OpenClaw 安装部署与 Telegram 接入](/post/2026/12/openclaw_deployment_telegram_guide/)
- [Hermes 安装部署与 Telegram 接入](/post/2026/12/hermes_installation_telegram_guide/)
- [Hermes 浏览器自动化：Tailscale + VNC + Chrome CDP](/post/2026/12/hermes_browser_automation_vnc_cdp/)

安全提醒：SSH 密钥、root 登录、防火墙三件事缺一不可；上线后定期检查服务器登录日志与账单告警。
