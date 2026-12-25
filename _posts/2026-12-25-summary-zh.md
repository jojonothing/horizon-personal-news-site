---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 11 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [上游 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本](#item-tech-news-1) ⭐️ 8.0/10
2. [0 点击 iOS AirDrop 利用链：TLS 缺陷叠加 PDF 漏洞](#item-tech-news-2) ⭐️ 7.0/10
3. [荷兰法院据报叫停 Meta 智能眼镜销售](#item-tech-news-3) ⭐️ 7.0/10
4. [Arm Hackintosh 实现 AMD RDNA3 Metal 驱动](#item-tech-news-4) ⭐️ 7.0/10
5. [黄仁勋称英伟达将做前沿 AI 模型公司](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

据 oss-security 邮件列表披露，上游 anacron 被发现植入后门，影响范围据报为 2.3-46 至 2.3-53 版本。评论区依据软件包索引指出，Debian 稳定版不受影响，因为 trixie 仍停留在 2.3-43，风险集中在 Debian testing/sid；Ubuntu 26.10 与 Kali Linux 则已发布受影响版本，Ubuntu 26.10 桌面版和 27.04 每日构建还默认安装了 anacron。后门要从 /tmp 读取载荷文件，攻击者至少需要具备写入文件的能力，因此危害表现为本地权限提升，并未表现为远程触发。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是 cron 的一个变体，专门为不常开机的桌面和笔记本系统补做错过的定时任务，因此在不少桌面发行版的默认任务包中被引入。据 oss-security 的披露，这个后门是在审计 Debian 软件包时被发现的，影响上游 2.3-46 至 2.3-53，可让攻击者以 root 身份执行一个大小 4KB、匹配特定 sha256 哈希的载荷。

**「受影响发行版用户的处置」** 运行受影响版本的 Debian testing/sid、Ubuntu 26.10 与 Kali 用户应尽快升级：据外部报道，Debian 于 12 月 24 日以非维护者上传方式把 anacron 2.3-53.1 送入 unstable，通过回滚“add support for checking scripts”补丁移除后门，但 testing、Kali 和 Ubuntu 26.10 当时尚未同步该修复。Debian 12、Debian 13 和 Ubuntu 26.04 因自带版本低于 2.3-46 而不受影响；由于 Ubuntu 26.10 桌面版默认安装 anacron，这些用户也需要核对实际版本而非仅凭发行版名称判断。

**「社区讨论」** 有评论者质疑，对一个老旧稳定的软件包做出的大幅改动为何能通过合并审核，怀疑审核只是走过场；也有人追问，在费尽力气进行社会工程并植入后门的情况下，为何只做本地权限提升。一位评论者的测试报告称，anacron 会在载荷文件上添加邮件头，使文件涨到约 4300 字节，所以按 4096 字节在 /tmp 搜索查不到已经运行过的后门；该评论者建议改为用 grep 匹配特定的 Message-ID 字符串（/tmp/anacron-\*），前提是该文件未被删除。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://berryheberg.com/blog/anacron-backdoor-debian-ubuntu-26-10">Anacron: a backdoor hidden in Debian for a year, Ubuntu 26.10 ...</a></li>
<li><a href="https://hol.org/blog/debian-anacron-backdoor">Debian anacron backdoor in 2.3-46 to 2.3-53 runs payloads as root</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#backdoors`, `#anacron`, `#Linux packaging`, `#vulnerability disclosure`

---

<a id="item-tech-news-2"></a>
### [0 点击 iOS AirDrop 利用链：TLS 缺陷叠加 PDF 漏洞](https://calif.io/research/airdrop) ⭐️ 7.0/10

一篇安全研究详细介绍了针对 iOS AirDrop 的完整零点击利用链：该利用链由一个 TLS 相关漏洞和 PDF 渲染漏洞组合而成，用户无需交互即可被触发。现有来源只提供研究摘要与社区评论，未说明受影响版本、修复状态或是否已向 Apple 报告，因此相关技术细节仍属于研究者单方面的说法。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** 该利用链的关键前置是 CVE-2026-114015：据搜索摘要，这是 Apple 的 libboringssl 中 TLS 证书解析环节的缺陷。现有报道称，研究者用一张损坏的证书和一条真实的校验记录把它接入 AirDrop，组成包含五个环节的 0-click 攻击链。

**「对高风险用户的影响」** 据 2026 年 11 月的报道，研究人员演示的这条链可在开启 Lockdown Mode 的 iPhone 上通过 AirDrop 投递恶意 PDF 触发越狱，且越狱状态在升级到 iOS 27.2 后仍能保留。对记者、活动人士等高风险管理用户而言，这意味着不能把 Lockdown Mode 当作阻断此类投递的充分防线：即便系统改为要求用户确认，伪造的发件身份仍可能让文件看起来来自可信设备。

**「社区讨论」** 有评论者质疑 iOS 的 PDF 查看器为何频繁出现此类问题，并追问为何未将其放入沙箱；也有人认为这类 PDF 漏洞不只影响 iOS，但 AirDrop 漏洞与 PDF 漏洞结合后危险性尤其高。另有评论者称，其读到的研究提到仍有三项关键 iOS 漏洞（包括一个沙箱逃逸），该评论者据此追问这些漏洞是否也已向 Apple 披露；同一评论还引用研究称，Lockdown Mode 会要求用户先确认文件而不再自动接收，但伪造身份仍然有效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.startuphub.ai/ai-news/artificial-intelligence/2026/calif-builds-a-0-click-airdrop-chain-on-ios-27-3">Calif builds a 0-click AirDrop chain on iOS 27.3 - startuphub.ai</a></li>
<li><a href="https://daily.dev/posts/a-full-0-click-airdrop-chain-from-a-tls-bug-cwbvfauar">A full 0-click AirDrop chain from a TLS bug - daily.dev</a></li>
<li><a href="https://www.gadgetreview.com/apples-lockdown-mode-was-supposed-to-protect-iphones-hackers-found-a-way-around-it">Apple&#x27;s Lockdown Mode Was Supposed to Protect iPhones ...</a></li>
<li><a href="https://cybernews.com/tech/apple-lockdown-mode-iphone-jailbreak/">iPhone Lockdown Mode scrutinized after jailbreak video ...</a></li>
<li><a href="https://dev.to/saeediphone/security-research-lockdown-mode-bypass-and-persistence-on-ios-27-2jb2">Security Research: Lockdown Mode Bypass and Persistence on ...</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#AirDrop`, `#exploit-chain`, `#TLS`

---

<a id="item-tech-news-3"></a>
### [荷兰法院据报叫停 Meta 智能眼镜销售](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

据报，荷兰一家法院已下令 Meta 停止在荷兰销售其智能眼镜，理由涉及旁观者隐私。社区评论引述的法院论述称，当部分人日常佩戴 Meta 眼镜时，其他人必须判断面前的“普通眼镜”是否其实是 Meta 眼镜，并查看是否能辨认出 LED 指示灯，以确认自己是否正被拍摄。现有材料未说明该禁令的具体范围、持续时间、是否可上诉或如何执行。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** Meta 的智能眼镜内置摄像头且外观接近普通眼镜，旁观者难以判断自己是否正在被拍摄，这构成此类可穿戴设备的核心隐私争议。据 Al Jazeera、《卫报》和 CNBC 报道，荷兰法院于 2026 年 12 月 24 日据此裁定 Meta 立即停止在荷兰销售该产品，称其使用可能造成“大规模和结构性”的隐私侵害。

**「影响」** 对荷兰用户和 Meta 而言，阿姆斯特丹地区法院的裁决不仅要求停止销售 Ray-Ban Meta 和 Oakley Meta 智能眼镜，还禁止 Meta 处理荷兰居民的录像用于训练 AI 模型，直接限制了相关数据的用途。Meta 回应称其眼镜内置的隐私保护“远超任何智能手机”并符合包括 GDPR 在内的法规，表明该禁令在执行和合规认定上仍面临争议。

**「社区讨论」** 评论者就公共场所拍摄是否早已常见展开争论：有人以手机口袋拍摄和商铺监控为例，质疑为何单独针对 Meta 眼镜；也有人指出，荷兰刑法对隐蔽拍摄陌生人和录制音频已有规定，相关行为可能构成犯罪，并有法院案例涉及将摄像头对准公共空间。另有评论提到，诉讼对象还包括眼镜品牌 Luxottica，而 Ray-Ban 的品牌效应可能助推这款设备的普及。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses ... | Al Jazeera</a></li>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over... | The Guardian</a></li>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy ...</a></li>
<li><a href="https://www.bbc.com/news/articles/cqdrrd642v36o">Sale of Meta smart glasses banned in Netherlands</a></li>

</ul>
</details>

**标签**: `#smart glasses`, `#privacy regulation`, `#Meta`, `#wearable computing`, `#Netherlands`

---

<a id="item-tech-news-4"></a>
### [Arm Hackintosh 实现 AMD RDNA3 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling 演示了一台 Arm 架构的 Hackintosh，并借助定制 Metal 驱动让 AMD RDNA3 GPU 运行。现有材料将其呈现为技术演示，而非已确认可直接使用的通用驱动或正式产品。材料未给出性能、支持的显卡型号范围、macOS 版本或发布计划。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Hackintosh 指在非 Apple 硬件上安装并运行 macOS，过去主要围绕 Intel 平台展开。Apple 转向自研 Arm 芯片并逐步终止对 Intel Mac 的支持后，社区一度认为这类项目将难以为继；此次演示则是在 System76 Thelio Astra 这类 Arm 工作站上原生启动 macOS 27，并依靠自定义 Metal 驱动为 AMD RDNA3 显卡提供图形加速。

**「验证难点」** 由于 Metal 并未向 GPU 驱动作者提供完整规范，此类定制驱动的正确性验证会更依赖外部一致性测试；评论者 steelbrain 已建议用其 metal2vulkan 测试套件测试该驱动。

**「社区观点」** orthogonal\_cube 表示，自己原以为转向自研 Arm 芯片并放弃 Intel 支持会终结 Hackintosh，如今看到仍有延续方式，但维持这种方案可能比过去更昂贵。georgeburdell 则认为 Apple 硬件最佳、操作系统才是短板，这与 Hackintosh 的取向相反。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.iclarified.com/104748/macos-27-shown-running-natively-on-a-128-core-arm-workstation-video">macOS 27 Shown Running Natively on a 128-Core ARM Workstation ...</a></li>
<li><a href="https://x.com/aBrightFuture69/status/2136152963240407198">The Future Is Bright on X: &quot;The Arm Hackintosh is real: macOS ...</a></li>

</ul>
</details>

**标签**: `#hackintosh`, `#arm`, `#metal-driver`, `#amd-rdna3`, `#gpu-drivers`

---

<a id="item-tech-news-5"></a>
### [黄仁勋称英伟达将做前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

据 Vectorwire 报道，英伟达 CEO 黄仁勋表示公司现在将把自己定位为前沿 AI 模型公司，并提到对部分芯片“与其出售不如出租”，以及在供应链中保留技术所有权。该报道未提供原始公告、模型名称、发布时间或技术细节，因此这一战略的覆盖范围、是否已经启动，以及如何与现有 GPU 业务并行仍不明确。对英伟达的芯片客户和模型开发商而言，这一表态意味着硬件供应商可能进入模型层竞争。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** 这一表态出自黄仁勋 12 月 22 日与投资人 Gavin Baker 的 No Priors 播客访谈；据 Winzheng 报道，这是他 11 月 23 日经董事会重新任命后首次正式接受媒体采访。另一篇报道补充称，黄仁勋同时提到英伟达计划构建强大的开放模型，并让合作伙伴针对特定任务训练模型。

**「影响」** 对使用英伟达 GPU 的模型公司而言，关键变化是供应商可能同时成为模型层竞争者；若该定位落实，客户在选择训练与推理硬件时会更重视供应中立性，并可能加速自研芯片或多元化采购。当前报道没有说明英伟达是否会调整对客户的销售或授权政策。

**「社区讨论」** 有评论者把黄仁勋关于保留芯片所有权和“出租”芯片的说法解读为转向硬件即服务或订阅模式；也有人认为英伟达与 OpenAI、Anthropic 等客户竞争存在风险，并以 3dfx 被英伟达收购为例。另有评论指出，机器人场景需要工厂本地的推理硬件来满足延迟、安全和断网连续性需求，而训练前沿模型所需的人才及其理念取向才是英伟达面临的最大障碍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.sulat.com/2026/12/24/nvidia-frontier-models/">Jensen Huang: Nvidia will be a frontier AI model company</a></li>
<li><a href="https://www.winzheng.com/en/article/nvidia-frontier-ai-model-company-huang-reinstatement-chip-re">Jensen Huang&#x27;s First Public Remarks Since Reinstatement ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI business strategy`, `#frontier AI models`, `#hardware-as-a-service`, `#AI competition`

---