+++
title = "Hermes 浏览器自动化：Tailscale + VNC + Chrome CDP 远程操控服务器浏览器"
date = 2026-12-24T01:20:00+08:00
draft = false
author = "simons"
type = "tutorial"

categories = ["技术", "工具"]
tags = ["Hermes", "浏览器自动化", "Chrome", "Tailscale", "VNC"]
series = "AI 编程产品出海"
weight = 0

description = "如何让 Hermes（龙虾）真正操控一台浏览器？本文用 Tailscale + TigerVNC + fluxbox + Chrome CDP 在服务器上搭建带图形界面的浏览器环境，并完成客户端连接、远程操控、安全加固、常见故障排查与一键健康检查。"
summary = "如何让 Hermes（龙虾）真正操控一台浏览器？本文用 Tailscale + TigerVNC + fluxbox + Chrome CDP 在服务器上搭建带图形界面的浏览器环境，并完成客户端连接、远程操控、安全加固、常见故障排查与一键健康检查。"
keywords = ["Hermes", "浏览器自动化", "Chrome", "CDP", "Tailscale", "VNC", "教程"]
cover = ""
image = ""
images = []

toc = true
comments = true
showShare = true
codeRunners = false

aliases = []
+++

这里的「龙虾」指 Hermes Agent。要让它真正操控一台浏览器——打开带图形界面的 Chrome、自动登录 X / 公众号 / 小红书——需要一套组合：Tailscale 负责组网，TigerVNC 提供远程桌面，fluxbox 当轻量窗口管理器，Chrome 的 CDP 调试端口则让 Agent 能接管浏览器。

本文手把手完成服务器端和客户端的全部配置，再演示如何让龙虾操作 Chrome，并整理 7 个常见故障场景、一键健康检查和日常排错命令。

## 写在前面：到底谁在操作浏览器？

很多同学第一次看到"让 AI 操控浏览器"会懵：龙虾不是跑在服务器上吗？它怎么还能"看网页"？

一句话原理：

> 服务器上装一个真正的 Chrome，龙虾通过 Chrome DevTools Protocol（CDP）远程操控它；你通过 VNC 远程桌面看它在干什么。

四个角色：

| 角色 | 在哪 |
| --- | --- |
| Chrome（有头/有图形界面） | 服务器 |
| 龙虾 / Hermes Agent | 服务器 |
| TigerVNC Server | 服务器 |
| TigerVNC Viewer | 你电脑 |
| Tailscale | 两端都装 |

> 为什么不是无头（headless）Chrome？因为你要扫码登录 Twitter、过 Cloudflare 验证码、授权微信公众号——这些场景都得有一个"活人能上手"的画面。有头 + VNC 才能做到"平时 AI 跑、关键时刻你手动救一下"。

## 第一部分：架构与安全模型

![架构与安全模型示意图](images/hermes_browser_automation_vnc_cdp-01.webp 'CAPTION="none" STYLE="shadow"')

为什么必须走 Tailscale？

> 一句话：为了安全。

- VNC 的 VncAuth 密码只有 8 字节有效长度，公网直接开 5901 等于裸奔。

- Tailscale 给每台机器分配一个 100.x.x.x 的 WireGuard 地址，公网扫不到、黑客摸不着。

- 同一张 Tailscale 网里的机器之间点对点加密直连，不走第三方服务器。

## 第二部分：服务器端配置（让龙虾帮你做）

### Step 1. 装 Tailscale 并上线

跟龙虾说：

```text
帮我在服务器上装 Tailscale 并加入我的网络，完成后告诉我这台机器的 Tailscale IP。
```

![跟龙虾说](images/hermes_browser_automation_vnc_cdp-02.webp 'CAPTION="none" STYLE="shadow"')

点击登录链接，登录 tailscale：

龙虾会执行（背后指令）：

```bash
# Tailscale 官方一键安装脚本（2026 年仍是首推）
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
# 会输出一条 https://login.tailscale.com/a/xxxxxx 链接
# 你在自己电脑上打开那条链接授权即可
tailscale ip -4           # 拿到 100.x.x.x
```

验证点： tailscale status 应该能看到你自己电脑的节点名出现在列表里。

![验证点 ： tailscale status 应该能](images/hermes_browser_automation_vnc_cdp-03.webp 'CAPTION="none" STYLE="shadow"')

### Step 2. 装桌面 + VNC + Chrome

跟龙虾说：

```text
帮我装 TigerVNC Server + fluxbox 轻量窗口管理器 + Google Chrome
```

![跟龙虾说](images/hermes_browser_automation_vnc_cdp-04.webp 'CAPTION="none" STYLE="shadow"')

龙虾会执行：

```bash
# TigerVNC Server（noble 仓库是 1.13.1，够用）+ fluxbox + 中文字体
sudo apt update
sudo apt install -y tigervnc-standalone-server tigervnc-common \
                    fluxbox xterm dbus-x11 \
                    fonts-noto-cjk fonts-noto-color-emoji

# Google Chrome 官方源
wget -qO- https://dl.google.com/linux/linux_signing_key.pub \
  | sudo gpg --dearmor -o /usr/share/keyrings/google-chrome.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/google-chrome.gpg] \
  http://dl.google.com/linux/chrome/deb/ stable main" \
  | sudo tee /etc/apt/sources.list.d/google-chrome.list
sudo apt update
sudo apt install -y google-chrome-stable
```

### Step 3. 设 VNC 密码 + 基础配置

先在服务器上设置 vnc 密码：

```bash
# 1) 设置 VNC 密码（交互式，输入两遍）
vncpasswd
# 询问 read-only 密码时选 n
```

![先在服务器上设置 vnc 密码](images/hermes_browser_automation_vnc_cdp-05.webp 'CAPTION="none" STYLE="shadow"')

再把以下命令发送给龙虾：

```bash
# 2) 把 root 登记为 :1 号显示的用户
sudo tee /etc/tigervnc/vncserver.users >/dev/null <<'EOF'
:1=root
EOF

# 3) VNC server 默认参数
mkdir -p ~/.vnc
cat > ~/.vnc/config <<'EOF'
session=fluxbox
geometry=1920x1080
depth=24
localhost=no
alwaysshared
EOF
```

![再把以下命令发送给龙虾](images/hermes_browser_automation_vnc_cdp-06.webp 'CAPTION="none" STYLE="shadow"')

> 💡 localhost =no 不是"暴露公网"的意思：后面 Step 6 会用 ufw 把 5901 限定在 tailscale0 接口，只有 Tailscale 网里能访问。

### Step 4. 写 xstartup（开机自动启 Chrome + CDP）

Chrome 必须带 --remote-debugging-port=9222 启动，龙虾才能用 CDP 操控它。

把这个发给龙虾：

```bash
cat > ~/.vnc/xstartup <<'EOF'
#!/bin/bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
export XDG_SESSION_TYPE=x11

# 启 Chrome，开 CDP 端口 9222 给龙虾
/opt/google/chrome/chrome \
  --no-sandbox \
  --disable-gpu \
  --disable-software-rasterizer \
  --start-maximized \
  --no-first-run \
  --no-default-browser-check \
  --disable-sync \
  --disable-translate \
  --disable-default-apps \
  --user-data-dir=/root/.chrome-debug \
  --remote-debugging-port=9222 \
  --remote-allow-origins=* \
  >/root/.vnc/chrome.log 2>&1 &

# 启窗口管理器（前台进程，不能放后台，否则会话会退出）
exec fluxbox
EOF
chmod +x ~/.vnc/xstartup
```

![把这个发给龙虾](images/hermes_browser_automation_vnc_cdp-07.webp 'CAPTION="none" STYLE="shadow"')

参数用途：

| 参数 | 作用 |
| --- | --- |
| --remote-debugging-port=9222 | 开 CDP 端口，龙虾就是靠这个控制 Chrome |
| --remote-allow-origins=* | Chrome 111+ 必须显式允许跨 origin CDP， 2026 年仍然必需 ，否则 MCP/自动化会连不上 |
| --user-data-dir=/root/.chrome-debug | Chrome 136+ 硬性要求 （见下方大坑警告），同时 profile 持久化让 cookie/扩展留住 |
| --no-sandbox | 以 root 跑必须加（否则 Chrome 直接罢工） |

> ⚠️ Chrome 136+ 大坑

> 自 Chrome 136 起，Google 出于安全考虑 禁止在默认用户数据目录上启用 CDP ——如果你不显式传 --user-data-dir=/非默认路径/， --remote-debugging-port 会 被静默忽略，Chrome 照样启，但 curl localhost:9222 返回空。

> 解决：xstartup 里永远带 --user-data-dir=/root/.chrome-debug （或任何非默认路径）。

> 来源： Changes to remote debugging switches to improve security · Chrome for Developers

### Step 5. 启动并设开机自启

把这个发给龙虾：

```bash
sudo systemctl enable --now tigervncserver@:1.service
sudo systemctl status tigervncserver@:1.service --no-pager | head -15
```

![把这个发给龙虾](images/hermes_browser_automation_vnc_cdp-08.webp 'CAPTION="none" STYLE="shadow"')

验证服务器端环境 （在服务器上执行）：

```bash
# VNC 应该监听 5901
ss -tlnp | grep 5901

# Chrome 的 CDP 应该监听 9222
curl -s http://localhost:9222/json/version | head -20
# 应该返回一坨 JSON，里面有 "Browser": "Chrome/xxx"
```

![验证服务器端环境 在服务器上执行](images/hermes_browser_automation_vnc_cdp-09.webp 'CAPTION="none" STYLE="shadow"')

![操作界面截图](images/hermes_browser_automation_vnc_cdp-10.webp 'CAPTION="none" STYLE="shadow"')

两个都 OK，服务器端就齐活了。

### Step 6（重要 · 安全加固）：把 VNC 端口只对 Tailscale 开放

默认 localhost=no 会让 5901 对所有网卡监听，从公网 IP 也能扫到。用 ufw 把它 只留给 tailscale0 接口：

把以下命令发给龙虾：

```bash
sudo ufw allow in on tailscale0 to any port 5901 proto tcp
sudo ufw deny 5901/tcp       # 其他所有网卡一律拒绝
sudo ufw default deny incoming
sudo ufw --force enable
sudo ufw status verbose | grep 5901
```

![把以下命令发给龙虾](images/hermes_browser_automation_vnc_cdp-11.webp 'CAPTION="none" STYLE="shadow"')

---

## 第三部分：客户端配置（你的电脑）

### 装 Tailscale

| 系统 | 安装方式 |
| --- | --- |
| macOS | App Store 搜 "Tailscale" |
| Windows | <https://tailscale.com/download/windows> |
| Linux | curl -fsSL https://tailscale.com/install.sh \| sh && sudo tailscale up |

登录的账号要和 服务器上那一台用的是同一个，不然两台机器不在一张网里。

验证：在自己电脑上跑 tailscale status，能看到服务器的 100.x.x.x。

![验证 ：在自己电脑上跑 tailscale stat](images/hermes_browser_automation_vnc_cdp-12.webp 'CAPTION="none" STYLE="shadow"')

### 装 TigerVNC Viewer

| 系统 | 安装方式 |
| --- | --- |
| Windows | 打开 <https://sourceforge.net/projects/tigervnc/files/stable/1.16.2/> 下 vncviewer64-1.16.2.exe ，绿色版双击就能跑 |
| macOS | brew install --cask tigervnc-viewer ，或系统自带 访达 → 前往 → 连接服务器 → vnc://100.x.x.x:5901 |
| Linux | sudo apt install tigervnc-viewer |

![装 TigerVNC Viewer](images/hermes_browser_automation_vnc_cdp-13.webp 'CAPTION="none" STYLE="shadow"')

### 连接

打开 TigerVNC Viewer，VNC server 填龙虾给你的 Tailscale IP：

```text
100.x.x.x:5901
```

![打开 TigerVNC Viewer，VNC ser](images/hermes_browser_automation_vnc_cdp-14.webp 'CAPTION="none" STYLE="shadow"')

弹密码框输你 vncpasswd 设的密码。

> 看到 "This connection is not secure" 提示可以忽略——Tailscale 已经端到端 WireGuard 加密了，VNC 自己的 TLS 不用开。

连上后你应该看到一个桌面 + 一个已经打开的 Chrome 窗口。

![连上后你应该看到一个桌面 + 一个已经打开的 Chr](images/hermes_browser_automation_vnc_cdp-15.webp 'CAPTION="none" STYLE="shadow"')

---

## 第四部分：让龙虾操控这个 Chrome

现在服务器上有一个"有头、可视化、可远程观看"的 Chrome，CDP 在 9222 端口等人来连。告诉龙虾：

```text
帮我通过 CDP 连上 localhost:9222 的 Chrome，打开 https://x.com/home，然后点开发推按钮。
```

龙虾内部会调用它的 browser 工具集（Hermes v0.9+ 内置 Browser Automation）

走 --browser-url=http://localhost:9222 或直接用 chrome-devtools-mcp 接管 Chrome。

这时候打开 VNC Viewer，就能看见鼠标自己在动、页面自己在跳——那就是龙虾在操作。

---

## 第五部分：常见场景与排错

### 场景 1：需要手动登录的网站（X / 公众号 / 小红书）

1. 龙虾试着导航，遇到登录墙

1. 龙虾告诉你："请扫码登录，完成后回复我继续"

1. 你打开 VNC Viewer → 手机扫码 → 登录成功

1. 关掉 VNC Viewer（Chrome 继续留着 session）

1. 回复龙虾"登录好了"，它继续往下干

> 关键点：因为 --user-data-dir=/root/.chrome-debug 是持久化的，登录一次，之后重启 Chrome / 重启服务器都还在。

### 场景 2： curl localhost:9222 返回空 / 拒绝连接

99% 的原因是 Chrome 136+ 的 user-data-dir 新规。

```bash
# 1) 确认 Chrome 进程带了 --remote-debugging-port 和 --user-data-dir
ps -ef | grep chrome | grep -E "debugging|user-data"
# 如果只看到 debugging 没看到 user-data-dir ⇒ 改 xstartup

# 2) 看 Chrome 启动日志
tail -50 /root/.vnc/chrome.log

# 3) 修正后重启 VNC 会话
sudo systemctl restart tigervncserver@:1.service
```

### 场景 3：VNC 连上但黑屏

~/.vnc/xstartup 最后一行不是 exec fluxbox，VNC 以为会话结束就退了。

```bash
cat ~/.vnc/xstartup | tail -3   # 最后必须是 exec fluxbox 或类似前台进程
chmod +x ~/.vnc/xstartup
sudo systemctl restart tigervncserver@:1.service
```

### 场景 4：Chrome 启不起来 / Singleton Lock

主机 rename、profile 崩溃、上次非正常退出都会留下 lock 文件：

```bash
ls /root/.chrome-debug/Singleton*
rm -f /root/.chrome-debug/Singleton{Lock,Cookie,Socket}
sudo systemctl restart tigervncserver@:1.service
```

### 场景 5：从外网用 Tailscale IP 连不上

- 两端 Tailscale 都 up 了吗？ tailscale status

- 服务器 ufw 规则有没有放行 tailscale0？ sudo ufw status verbose

- 是同一个 Tailscale 账号登录吗？（不同账号会分到不同 tailnet）

### 场景 6：Chrome 报 "Running as root without --no-sandbox"

xstartup 里必须带 --no-sandbox，见 Step 4。

### 场景 7：fluxbox 桌面没有 Chrome 图标

fluxbox 是极简窗口管理器没有桌面图标概念，右键桌面能出菜单。加启动项：

```bash
mkdir -p ~/.fluxbox
cat > ~/.fluxbox/menu <<'EOF'
[begin] (Hermes Desktop)
  [exec] (Chrome) {google-chrome --no-sandbox --user-data-dir=/root/.chrome-debug --remote-debugging-port=9222 --remote-allow-origins=*}
  [exec] (Terminal) {xterm}
  [exit] (Exit)
[end]
EOF
```

重连 VNC，右键桌面就有 Chrome 菜单。

---

## 第六部分：一键健康检查

复制给龙虾让它跑一遍，全部 ✅ 说明环境 OK：

```bash
echo "=== 1) Tailscale 状态 ==="
tailscale ip -4 || echo "❌ Tailscale 没装"

echo "=== 2) VNC 监听 ==="
ss -tlnp | grep 5901 || echo "❌ VNC 没起"

echo "=== 3) Chrome CDP ==="
curl -s http://localhost:9222/json/version | grep -q "Chrome" \
  && echo "✅ CDP OK" || echo "❌ Chrome CDP 没起（先查 user-data-dir）"

echo "=== 4) Chrome 136+ user-data-dir 检查 ==="
ps -ef | grep chrome | grep -v grep | grep -q "user-data-dir" \
  && echo "✅ 带了 user-data-dir" || echo "❌ Chrome 没带 user-data-dir，CDP 会静默失败"

echo "=== 5) 防火墙只对 Tailscale 开 5901 ==="
sudo ufw status | grep "5901"

echo "=== 6) xstartup 可执行 ==="
test -x ~/.vnc/xstartup && echo "✅ OK" || echo "❌ xstartup 无执行权限"
```

![复制给龙虾让它跑一遍，全部 ✅ 说明环境 OK](images/hermes_browser_automation_vnc_cdp-16.webp 'CAPTION="none" STYLE="shadow"')

浏览器环境搭好后，建议把 VNC 端口只对 Tailscale 开放，并定期执行文末的一键健康检查。浏览器自动化能力再强，也只应在你自己拥有或获得授权的账号上使用。

延伸阅读：

- [Hermes 安装部署与 Telegram 接入](/post/2026/12/hermes_installation_telegram_guide/)
- [Hermes 多 Agent 实战](/post/2026/12/hermes_multi_agent_bot_group/)
- [服务器购买与初始化](/post/2026/12/ai_overseas_server_setup_guide/)
