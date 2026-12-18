# RouterOS + FreeBSD 全透明代理方案

> 基于 **RouterOS + FreeBSD + Xray-core + tun2socks** 的家庭网络透明代理方案，支持 **IPv4 / IPv6 原生双栈**，客户端零配置，不使用 FakeIP。

**作者：fu1323**

---
## 分流域名列表(rsc脚本) 持续维护中(参考了社区公开gfw屏蔽列表并完善)
已完整支持:
google全家桶 github openai claude Meta全家桶(threads fb ig等)
      X(推，grok) 维基百科 Tiktok(针对美区) reddit discord twitch
      Pinterest Quora telegram(需用静态ip进行分流)
-邮箱服务
GMX protonmail naver aol yahoo 等等
-网盘服务
mega.nz  terabox pikpak dropbox 等等
-主流媒体
彭博社 路透社 法新社 cna voa bbc 和台湾媒体 电视台 等等
-(针对外服游戏平台欠缺优化，因本人不玩游戏 欢迎补充)
## ✨ 特点

- ✅ 内网设备零配置
- ✅ IPv4 / IPv6 原生支持
- ✅ RouterOS DNS 分流
- ✅ FreeBSD 独立代理节点
- ✅ Xray-core + tun2socks
- ✅ Reality / VLESS 等协议
- ✅ 不使用 FakeIP
- ✅ 路由与代理解耦
- ✅ 支持虚拟化部署（ESXi、Proxmox、Hyper-V 等）

---
# 拓补图

![拓扑图](https://github.com/fu1323/ikuaiSoftroutergfw/blob/main/拓补图.png?raw=true)

---

# 网络拓扑

```text
                 Internet
                     │
                WAN1（公网）
                     │
              ┌────────────┐
              │ RouterOS   │
              │            │
LAN──────────▶│            │
              │            │
              └─────┬──────┘
                    │WAN2
                    │
          ┌─────────────────┐
          │    FreeBSD       │
          │                  │
          │ xray-core        │
          │ tun2socks        │
          │ PF + FIB         │
          └────────┬─────────┘
                   │
              返回 RouterOS LAN
```

RouterOS 负责：

- PPPoE
- DHCP
- DNS
- 域名分流
- 策略路由

FreeBSD 负责：

- Xray-core
- tun2socks
- FIB
- PF 防火墙
- 数据封装与解封装

两者职责分离，互不影响。

---

# 工作原理

客户端访问 Google 为例：

```
终端
↓

RouterOS

↓

DNS 查询

↓

命中代理域名

↓

Address List

↓

Mangle 打 Routing Mark

↓

WAN2

↓

FreeBSD

↓

tun2socks

↓

Xray-core

↓

VPS

↓

Internet
```

整个过程中：

- RouterOS 不负责代理
- FreeBSD 不负责 DNS
- 各司其职

---
# 补充一下底层原理
```
Google TCP4️⃣

↓

Xray Server

↓

VLESS 3️⃣

↓

Xray Client

↓

SOCKS2️⃣(CONNECT Google的真实ip:443)

↓

tun2socks

↓

重新生成

↓

TCP1️⃣

↓

客户端
```
可见 其实一共有四个独立的tcp连接，所以客户端认为自己在和google握手，其实这个tcp连接在tun2socks就已经终止了(tun2socks内部自己维护了独立于操作系统的tcp状态机)
 这也是路径不对称  ,连接跟踪 都不会乱套的根本原因 
(这也是代理工具去Xray sniff根据sni探测分流的原理，因为客户端tcp实际终止在xray，xray自然就可以先让客户端tcp握手完成，回个syn+ack之后根据tls握手的sni来决定是否代理，一旦需要，服务端和google建立的tcp连接是全新独立的一个
也因此，sniff功能并不强制要求fakeip，fakeip只是方便 简化配置的手段之一)

# 部署环境

推荐部署：

```
ESXi

├── RouterOS VM
└── FreeBSD VM
```

二者通过虚拟交换机连接即可。

当然也可以：

- RouterOS 物理机
- FreeBSD 物理机

原理一致。

---

# RouterOS 配置

## 1. 基础网络

正常配置：

- PPPoE 拨号
- LAN
- DHCP
- NAT

**注意：**

只有 WAN1 做 ipv4 Masquerade。

WAN2 不做 NAT，仅作为透明转发出口。
注意: wan2请在防火墙raw表关闭连接跟踪，否则由于ros看不到回程的非对称，防火墙会出现一堆无效连接
---

## 2. DNS

开启 RouterOS DNS Server。

DHCP 下发：

```
DNS = RouterOS
```

这是整个方案最核心的一步。

所有终端 DNS 必须交给 RouterOS。

---

## 3. Static DNS

对于需要代理的域名：

```
Type：FWD
```

转发：

```
1.1.1.1
```

同时：

加入自定义 Address List。

建议：

仅维护一级域名，并勾选：

```
Match Subdomain
```

目前约两千多个域名即可覆盖绝大部分访问需求。(不定期维护中)

域名列表就是整个方案的核心。

---

## 4. Mangle

IPv4

```
Address List
↓

Routing Mark
```

IPv6

同样配置。

---

## 5. Route

建立新的 Routing Table：

IPv4：

```
Routing Mark

↓

Next Hop

↓

WAN2
```

IPv6 同理。

---

## 6. 静态路由

需要保证：

```
1.1.1.1

↓

WAN2
```

否则 DNS Forward 将无法工作。

另外：

RouterOS 自己的上游 DNS 不建议与 FWD 使用同一个服务器。

否则：

所有 DNS 查询都会走代理。

---

# FreeBSD 配置

建议两块网卡：

```
NIC1

↓

连接 RouterOS WAN2

NIC2

↓

连接 RouterOS LAN
```

其中：

LAN 网卡作为默认路由。

---

## 安装

需要：

- xray-core
- tun2socks

---

## 网络

tun 接口与 WAN2：

均建议配置：

- IPv4
- IPv6

静态地址。

---

## FIB

开启多个 FIB。

例如：

```
fib1
```

默认路由：

```
fib1

↓

tun0
```

---

## PF

PF 负责：

来自 WAN2 的流量：

```
↓

setfib 1

↓

进入 tun
```

随后：

tun2socks

↓

Xray

↓

VPS

完成封装。

---

# IPv6 配置

本方案支持 IPv6 原生代理。

## 光猫

推荐：

关闭 RA

开启 DHCPv6。

这样 RouterOS 可以直接获取公网前缀。

---

## Prefix

配置：

```
Pool

Prefix Length = 64
```

随后：

Address

使用 Pool。

开启：

RA。

---

## MTU

这是 IPv6 最容易踩坑的地方。

由于：

tun2socks

本质上：

```
IP

↓

TCP / UDP

↓

SOCKS
```

不会转发 ICMP Packet Too Big。

因此：

PMTU 无法正常工作。

最终表现：

- 微信转圈
- 抖音转圈
- 部分网站打不开

---

## 推荐解决方案

两种方式：

### 方法一

降低 IPv6 MTU。

例如：

```
1420
```

根据实际链路调整。

---

### 方法二（推荐）

RouterOS：

Firewall

↓

Mangle

↓

TCP SYN

↓

Change MSS

限制 MSS。

这样可以彻底避免 PMTU 黑洞。

---

# TikTok 无法加载

TikTok 超时机制较激进。

跨洋访问：

DNS 查询往返时间可能达到：

700ms 左右。

如果不使用 FakeIP：

容易因为 DNS 超时导致：

无法加载。

解决方案：

- 开启 RouterOS DNS Cache
- 开启 Address List Cache

即可恢复正常。

---

# 数据流向

## 去程

```
客户端

↓

RouterOS

↓

命中代理

↓

WAN2

↓

FreeBSD

↓

tun2socks

↓

Xray

↓

VPS

↓

Internet
```

---

## 回程

```
Internet

↓

VPS

↓

WAN1

↓

RouterOS

↓

FreeBSD

↓

解封装

↓

客户端
```

注意：

这是**非对称路由**。

客户端抓包时：

去程和回程：

MAC 地址不同属于正常现象。

因为：

客户端与 FreeBSD LAN 处于同一广播域。

回程不会再次经过 RouterOS 转发。

---

# 为什么不用 FakeIP？

本方案完全不使用 FakeIP。

优点：

- 终端获得真实 IP
- 排查网络问题简单
- DNS 行为更符合真实网络
- IPv6 支持更自然

缺点：

- 不支持 DoH 分流
- 必须使用 UDP 53
- Telegram 等 IP 直连软件需要额外配置静态路由
- 需要维护域名列表

---

# 为什么选择 RouterOS + FreeBSD？

传统透明代理：

```
OpenWrt

↓

路由

↓

代理

↓

DNS
```

全部集中在一个系统。

本方案：

RouterOS：

- 路由
- DHCP
- DNS
- 策略路由

FreeBSD：

- Xray
- tun2socks
- PF
- FIB

系统职责分离。

优点：

- 更稳定
- 更容易维护
- 更容易排查故障
- 升级互不影响

---

# 优缺点

## 优点

- 客户端零配置
- IPv4 / IPv6 原生支持
- RouterOS 性能优秀
- FreeBSD 稳定
- 不依赖 FakeIP
- 网络结构清晰
- 完全透明

## 缺点

- 需要维护域名列表
- 不支持 DoH 分流
- Telegram 等 IP 直连软件需额外处理
- 首次部署配置较复杂

---

# 测试
- 域名清单添加了test-ipv6.com,配置成功之后内网设备用浏览器打开test-ipv6.com

观察到返回的ipv6 ipv4地址均为vps的，非本机地址，即配置成功

---
此方案要求vps需要具备ipv6访问能力，若服务端只有ipv4，可用tunnelbroke配置6in4（免费）来实现

提示: tunnelbroke注册比较麻烦，常用邮箱会被拒绝，推荐自己域名邮箱（嫌麻烦就注册域名之后托管给腾讯企业邮）

# License

MIT License  <br>
  
(p.s. 关于那个非对称的路径，并非设计之处本意，是去掉初版使用的nat66之后
由于直连路由优先级最高而自然形成的，经过判断没有副作用，故留了下来，顺便将ipv4
改成统一，若有复杂需求，比如涉及防火墙 连接跟踪，无法接受路径不对称，可用pf防火墙reply-to规则掰成对称)
  <br>
关于FWD的1.1.1.1: 是指cloudflare的dns，可以改成8.8.8.8 9.9.9.9，不能用国内的，因为要回避dns污染，
如果修改FWD的地址，必须在路由表指定这个dns的ip 走代理，指向wan2，用代理进行dns查询名单里面的域名，
此时内网默认dns(/ip/dns)里面的dns，不要使用和FWD的同一个，否则内网所有dns查询，包括不在名单的国内域名查询，都会经过代理
造成不必要的dns延迟大
<br>
内网所有设备dns，dhcp分配的  都要指向routeros,必要时候可以用防火墙重定向udp 53到Routeros的53，一定不能让dns绕过Routeros，否则分流会失效!!!!!!
<br>

欢迎交流与改进。  <br>
  
方案原创，底层部分，配置文件和部分深入分析有chatgpt功劳  
感谢Chatgpt帮忙整理Readme.md



# 补充 ：遇到的一个奇怪的环路 分析 解决。感谢Google Antigravity
## RouterOS 7 IPv6 透明代理 + NAT66 + PCC 多线：raw 表与路由环路技术复盘

- 基准配置文件：（RouterOS 7.25.3）
- 参考拓扑图：

---

## 一、实际环境与拓扑对照（以 `.rsc` 为准）

现实部署与原始拓扑图的核心差异在于：**内网未采用公网 `2408::/64` 穿透，而是使用 ULA 内网地址 + 出口 NAT66 + 三线 PCC 负载均衡**。

### 1. 接口与地址映射

| 接口名称 | 备注 (Comment) | 所属 Interface List | IPv4 地址 | IPv6 地址 | 对端设备 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ether1` | wan2 | `wans` | DHCP / 动态 | RA / 动态 | 光猫 / 上联 |
| `ether2` | wan3 | `wans` | DHCP / 动态 | RA / 动态 | 光猫 / 上联 |
| `ether5` | wan1 | `wans` | DHCP Client | RA / 动态 | 光猫 / 上联 |
| `ether3` | bsd | 无 | `172.21.20.2/29` | `fd00:7878::2` | FreeBSD `wan2` (`fd00:7878::1`) |
| `ether4` | lan | `lans` | `192.168.9.1/24` | `fd91:2778:2778:2778::1` | 二层交换机（终端 + FreeBSD `lan`） |

- **FreeBSD LAN 口固定 EUI-64 IPv6**：`fd91:2778:2778:2778:be24:11ff:fe30:3694/128`（对应 MAC `BC:24:11:30:36:94`）。
- **NAT66**：`/ipv6 firewall nat` 开启 `action=masquerade chain=srcnat out-interface-list=wans`。

### 2. 代理流量非对称路径（三角路由）

```mermaid
flowchart LR
    Client["内网终端 (fd91:2778::xxx)"] -->|"1. 去程明文 (proxy-ips)"| ROS_E4["ROS ether4 (lan)"]
    ROS_E4 -->|"2. raw notrack + mangle rtab-1"| ROS_E3["ROS ether3 (bsd)"]
    ROS_E3 -->|"3. 转发给透明代理"| BSD_W2["FreeBSD wan2 (fd00:7878::1)"]
    BSD_W2 -->|"4. fib1 -> tun0 -> xray 封装"| BSD_LAN["FreeBSD lan (be24:11ff:fe30:3694)"]
    BSD_LAN -->|"5. 外层加密包 (目的=VPS)"| ROS_E4
    ROS_E4 -->|"6. mangle L5059 (towan1) + NAT66"| ROS_WAN["ROS wans (ether1/2/5)"]
    ROS_WAN -->|"7. 回程加密包 -> un-NAT66"| ROS_E4
    ROS_E4 -->|"8. 送回 FreeBSD lan"| BSD_LAN
    BSD_LAN -->|"9. 解封装后二层直返 (不经 ROS)"| Client
```

**结构要点**：
1. 终端到 FreeBSD 这一段（步骤 1 -> 3）**只有去程经过 ROS**，回程由 FreeBSD `lan` 口在同一二层广播域直接返还给终端（步骤 9），因此这段去程必须关闭连接跟踪（`notrack`）。
2. FreeBSD 到美国 VPS 的外层隧道流量（步骤 5 -> 8）经过 `wans` 出口做了 **NAT66 (`masquerade`)**，必须完整保留连接跟踪（Conntrack），否则回程无法执行 un-masquerade 还原内网源地址。

---

## 二、核心复盘：为什么 `raw` 表不能只写匹配 `out-interface=ether3`？

### 1. RouterOS 数据包流时序限制（机制层）

在 RouterOS v7（Linux Netfilter `ip6table_raw`）中，`raw` 表**只有 `prerouting` 和 `output` 两条链**（不存在 `forward` 和 `postrouting`）。

```mermaid
flowchart LR
    In["网卡收包 (in-interface 已知)"] --> Raw["raw prerouting (决定是否 notrack)"]
    Raw --> CT["Conntrack 连接跟踪"]
    CT --> Mangle["mangle prerouting (打 routing-mark=rtab-1)"]
    Mangle --> DstNAT["nat dstnat"]
    DstNAT --> Route["路由判决 (此时才确定 out-interface=ether3)"]
    Route --> Fwd["filter forward"]
    Fwd --> Post["mangle postrouting -> srcnat"]
```

- **在 `raw prerouting` 中**：数据包尚未进行路由判决，内核根本不知道 `out-interface` 是谁，CLI/Winbox 直接禁止匹配 `out-interface=ether3`。
- **在 `raw output` 中**：虽然可以写 `out-interface=ether3`，但 `output` 链只处理**路由器本机产生**的流量，内网终端经过 `ether4 -> ether3` 的转发流量（`forward`）完全不经过 `output` 链。

### 2. 改写 `raw` 规则引发连锁故障与环路的三种路径

#### 情况 A：改为 `chain=output out-interface=ether3`（相当于转发流量恢复 Conntrack）
1. 终端从 `ether4` 进入的 `proxy-ips` 流量不再被 `notrack`，进入 Conntrack 后状态变为 `connection-state=new`。
2. 在 `mangle prerouting` 中：
   - L5064（`dst-address-list=proxy-ips`）先打上 `routing-mark=rtab-1`（默认 `passthrough=yes`，继续往下走）。
   - L5072-L5083 的 PCC 规则匹配 `connection-state=new` 且 `in-interface=ether4`，打上 `connection-mark=wan1/2/3`。
   - L5084-L5089 匹配 `connection-mark=wan1/2/3`，**直接将 `routing-mark` 从 `rtab-1` 覆盖为 `towan1/2/3`**。
3. 结果：代理流量全被 PCC 抢走并走 `wans` 直连漏出；即便关闭 PCC 让其走 `ether3`，也会因回程不经 ROS 导致 Conntrack 长期残留单向半开状态，引发重传或 ICMPv6 关联异常。

#### 情况 B：`raw prerouting` 去掉 `dst-address-list=proxy-ips`（全量 `ether4` 入站 `notrack`）
1. FreeBSD 的 `lan` 口流量同样从 `in-interface=ether4` 进入 ROS，会被无差别 `notrack`。
2. `notrack` 会直接跳过 `nat` 表与 Conntrack：
   - **NAT66（L5107 `masquerade`）直接失效**，内网 ULA 地址直接裸奔出去或无法还原回包；
   - **PCC（L5072-L5089）直接失效**，而 `main` 路由表中并没有 `::/0` 默认路由（默认路由只存在于 `towan1/2/3` 和 `rtab-1`），普通直连流量全部断网。

#### 情况 C：未锁定 `in-interface=ether4` 导致的发夹环路（`ROS <-> FreeBSD` 踢皮球）
目前配置中，真正决定把包踢向 `ether3` 的开关是 `mangle` 的 L5064：
```routeros
add action=mark-routing chain=prerouting dst-address-list=proxy-ips new-routing-mark=rtab-1 protocol=!icmpv6
```
该规则**缺失 `in-interface=ether4` 和 `passthrough=no`**，会引出两条发夹环路路径：

```mermaid
flowchart TD
    subgraph Loop1["环路路径 1: ether3 单口发夹反射"]
        E3_In["包从 ether3 进来 (目的在 proxy-ips)"] --> M5064_1["mangle L5064 未限制 in-interface"]
        M5064_1 -->|"打标 rtab-1"| R1["查 rtab-1 -> 网关 fd00:7878::1%ether3"]
        R1 -->|"原路踢回 ether3"| E3_Out["发回 FreeBSD wan2"]
        E3_Out --> E3_In
    end

    subgraph Loop2["环路路径 2: FreeBSD 源地址变化回流"]
        BSD_Tmp["FreeBSD 用非固定源地址发往 proxy-ips"] --> E4_In["进 ROS ether4"]
        E4_In -->|"躲过 L5059 固定 /128"| M5064_2["命中 mangle L5064 -> 打标 rtab-1"]
        M5064_2 -->|"从 ether3 送回 FreeBSD"| BSD_W["FreeBSD wan2 -> fib1 -> tun0 -> lan"]
        BSD_W --> BSD_Tmp
    end
```

---

## 三、原写法 `dst-address-list=proxy-ips` + `in-interface=ether4` 为何能同时防环路与防抢路由？

| 条件要素 | 作用机制 | 解决的问题 |
| :--- | :--- | :--- |
| **`raw`: `action=notrack`** | 跳过 Conntrack，使包状态标记为 `connection-state=untracked` | **躲过 PCC**：L5072-L5083 仅匹配 `connection-state=new`，`untracked` 状态无法命中，从而保住 `rtab-1` 不被 `towan1/2/3` 覆盖 |
| **`in-interface=ether4`** | 仅匹配从内网口进入的包 | **切断单口发夹环路**：从 `ether3` 或 `wans` 进来的包绝不会再被踢向 `ether3` |
| **`dst-address-list=proxy-ips`** | 仅匹配明文代理目标列表 | **保住 NAT66 与直连**：终端直连包和 FreeBSD 封装后（目的=美国 VPS）的外层加密包不会误入 `notrack` 与 `rtab-1` |
| **`mangle L5059`: `src-address=...be24:11ff:fe30:3694/128` + `passthrough=no`** | 拦截 FreeBSD `lan` 出口包并强制走 `towan1` 后终止匹配 | **双层保险**：即使 FreeBSD `lan` 发出的包目标地址偶发命中 `proxy-ips`，也在进入 L5064 前提前切走 |

---

## 四、附带排查出的隐蔽问题：Telegram IPv6 静态路由被 PCC 抢走

### 原因分析
在 配置 中，5 条 Telegram IPv6 网段（`/32` 与 `/48`）全部配置在 `routing-table=main` 中。但由于它们**不在 `proxy-ips` 列表里**：
1. 从 `ether4` 进来后没有被 `raw` `notrack`，状态是 `new`；
2. 命中 L5072-L5089 的 PCC 规则，被打上 `routing-mark=towan1/2/3`；
3. **最长前缀匹配（LPM）仅在同一路由表内部有效，跨表不生效**。带了 `towan1/2/3` 标记后，RouterOS 只查询对应表内的 `::/0` 默认路由并直接命中返回，**完全不会去查询 `main` 表里的 `/48` 明细路由**，导致 Telegram IPv6 流量实际全部从 `wans` 漏出。

*(IPv4 的 Telegram 静态路由因为没有配置 IPv4 PCC，包不带 `routing-mark` 依然查 `main` 表，所以 IPv4 侧正常生效；但仍建议把 IPv4 那 14 个 TG 网段同步加入 IPv4 `proxy-ips` 以消除单向 Conntrack 残留。)*

[环路问题.md](https://github.com/user-attachments/files/36532840/default.md)
---

## 五、最终加固配置脚本（可直接下发执行）

### 1. RouterOS 修正命令

```routeros
# 1. 将 Telegram 5 个 IPv6 网段作为静态永久条目加入 proxy-ips（与 DNS 动态 8h 条目共存不冲突）
/ipv6 firewall address-list
add address=2a0a:f280::/32 list=proxy-ips comment="tg-static"
add address=2001:67c:4e8::/48 list=proxy-ips comment="tg-static"
add address=2001:b28:f23f::/48 list=proxy-ips comment="tg-static"
add address=2001:b28:f23d::/48 list=proxy-ips comment="tg-static"
add address=2001:b28:f23c::/48 list=proxy-ips comment="tg-static"

# 2. raw 表补充排除 FreeBSD LAN 固定源地址，确保任何情况下都不关闭 FreeBSD 外层隧道的连接跟踪
/ipv6 firewall raw
set [find chain=prerouting dst-address-list=proxy-ips in-interface=ether4] \
    src-address=!fd91:2778:2778:2778:be24:11ff:fe30:3694/128

# 3. mangle 表补齐 L5064 的入接口隔离与 passthrough=no，彻底封死发夹环路与 PCC 覆盖
/ipv6 firewall mangle
set [find dst-address-list=proxy-ips new-routing-mark=rtab-1] \
    in-interface=ether4 passthrough=no

# 4. （可选同步）将 IPv4 Telegram 14 个网段静态加入 IPv4 proxy-ips，统一关闭非对称去程的连接跟踪
/ip firewall address-list
add address=91.108.4.0/22 list=proxy-ips comment="tg-static"
add address=91.108.8.0/22 list=proxy-ips comment="tg-static"
add address=91.108.12.0/22 list=proxy-ips comment="tg-static"
add address=91.108.16.0/22 list=proxy-ips comment="tg-static"
add address=91.108.56.0/22 list=proxy-ips comment="tg-static"
add address=149.154.164.0/22 list=proxy-ips comment="tg-static"
add address=149.154.160.0/22 list=proxy-ips comment="tg-static"
add address=149.154.168.0/22 list=proxy-ips comment="tg-static"
add address=149.154.172.0/22 list=proxy-ips comment="tg-static"
add address=95.161.64.0/20 list=proxy-ips comment="tg-static"
add address=91.108.58.0/23 list=proxy-ips comment="tg-static"
add address=91.105.192.0/23 list=proxy-ips comment="tg-static"
add address=91.108.20.0/22 list=proxy-ips comment="tg-static"
add address=185.76.151.0/24 list=proxy-ips comment="tg-static"
```

### 2. FreeBSD 侧联动检查
确保 FreeBSD LAN 口关闭 IPv6 隐私临时地址（防止源地址漂移绕过 ROS `mangle L5059` 的 `/128` 匹配）：
```sh
# 查看当前状态（应为 0）
sysctl net.inet6.ip6.use_tempaddr

# 永久关闭（写入 /etc/sysctl.conf）
sysrc -f /etc/sysctl.conf net.inet6.ip6.use_tempaddr=0
sysctl net.inet6.ip6.use_tempaddr=0
```

---

## 六、生效验证命令

1. **确认 Telegram IPv6 不再被 PCC 建立连接跟踪与打标**（结果应为空，表示已全部 `notrack`）：
   ```routeros
   /ipv6/firewall/connection/print where dst-address~"2a0a:f280|2001:67c:4e8|2001:b28:f23"
   ```
2. **确认 `ether3` 接口正常流出代理流量且无反向异常回弹**：
   ```routeros
   /tool/sniffer/quick interface=ether3 ipv6-address=2001:67c:4e8::/48
   ```
3. **检查 `raw` 与 `mangle rtab-1` 计数器同步递增**：
   ```routeros
   /ipv6/firewall/raw/print stats
   /ipv6/firewall/mangle/print stats
   ```


最后补充一下 下半部分提到的pcc和nat66背景，图中画的是理想环境，在家里 自己控制了光猫，实际部分 是在校园网 有portal认证 发现ipv6部分没有认证，认证服务只控制了ipv4，从而歪脑筋 利用虚拟化环境 网口可以零成本多拨 而引入了pcc分流 叠加带宽 又由于校园网 路由器自己无法控制，学校本身没打算让你接二级路由器 所以没给dhcpv6下发前缀，只通过路由通告下发 /64前缀  而routeros截至目前 缺乏前缀动态代理的功能，就是不借助外部 不支持内网设备拿那个公网地址 ros通过路由通告获取前缀并代替内网客户端回复邻居通告 所以引入了nat66，ros开ra接受 并向下nat，的非理想条件   理想网络条件下 推荐让ros通过dhcpv6自己获取 控制前缀

telegram静态ip那个脚本  推荐直接在防火墙直接手动加到代理的地址列表  不要像配置文件做静态路由


FreeBSD 发出的包还能命中proxy-ips 只有一种情况 就是比如系统更新，他本身就是以终端设备的角色发出来的 到路由器之后 又被从另一个口踢给他 因为要代理 这是正常的 转一圈 但绝对不能 也是最容易出现问题的地方就是这里 环路 bsd ros互相踢