---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 12 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [OpenAI math 仓库发布 abc 猜想预印本](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek AP 驱动曝 WPA2/WPA3 认证绕过与 SAE 密钥恢复漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [GPU 图像比对发现阿尔茨海默病论文中的重复图像](#item-tech-news-3) ⭐️ 7.0/10
4. [Home Assistant 发布 2026.12.2 关键安全更新](#item-tech-news-4) ⭐️ 7.0/10

**科技博客**
1. [软件缺陷是社会建构的](#item-tech-blog-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI math 仓库发布 abc 猜想预印本](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

条目指向 OpenAI math 仓库中一篇标注日期为 2026 年 12 月 11 日的 abc 猜想预印本，但所给材料没有论文正文或仓库文件内容，无法确认证明是否完整或经过验证。评论者引用仓库文件称，该批次还包含扩展黎曼猜想（ERH）的 Lean 证明，并称完整 Lean 证明约 10 万行（abc 约 2.7 万行、Transcendence 约 7 万行，均不含 mathlib）；这些规模和证明表述目前只是评论者转述，未在材料中独立核实。对关心数论或形式化验证的读者，这篇预印本的关键在于能否公开复现其论证与 Lean 构建，而不是社区标题本身。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中一个长期未解决的命题：对任意 ε&gt;0，互素的正整数 a+b=c 都满足 c &lt; K·rad\(abc\)^\(1+ε\)，其中 rad\(abc\) 是 a、b、c 所有不同素因子的乘积，K 只依赖于 ε。这篇论文是 OpenAI 于 12 月 12 日在 openai/math 仓库集中发布的 12 篇数学预印本之一，同批文稿还声称处理 Schanuel 猜想和扩展黎曼猜想等问题。

**「影响」** 若这些 Lean 文件可按仓库说明构建，数论研究者和形式化验证开发者就能直接检查公理依赖、编译结果与证明缺口；在完成这种检查前，把预印本中的 abc 或扩展黎曼猜想结论当作已确立定理引用会有风险。

**「社区讨论」** 评论中最实质的争议是 Levent Alpöge 先预告结果却未发布：有评论者质问为何迟迟不公开，并认为这种预告会让竞争团队加速抢先发布。另有评论者引用仓库说明称，Alpöge 已在 12 月 7 日宣布与同事用 Claude 在若干问题上取得结果，讨论因此转向两批工作的独立性与优先权。

<details><summary>参考链接</summary>
<ul>
<li>OpenAI Posts 12 Preprints Claiming abc, Schanuel, Riemann Proofs | AI Weekly</li>

</ul>
</details>

**标签**: `#abc-conjecture`, `#lean`, `#formal-verification`, `#ai-for-mathematics`, `#openai`

---

<a id="item-tech-news-2"></a>
### [MediaTek AP 驱动曝 WPA2/WPA3 认证绕过与 SAE 密钥恢复漏洞](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

oss-security 邮件列表披露 MediaTek Wi-Fi AP 驱动存在一组安全缺陷，可造成 WPA2/WPA3 认证绕过、SAE 密钥恢复以及预认证拒绝服务。问题指向使用 MediaTek 芯片的接入点和路由器；评论者还提到同类 Broadcom 家庭路由 Wi-Fi 协议栈漏洞，以及 MediaTek 在消费级 AP 中的广泛使用。就现有材料看，受影响芯片或固件版本、实际利用范围和修复状态均未核实，披露中另附有作者更详细的技术分析。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** WPA3 的 SAE 握手依赖接入点生成的随机数与掩码，使攻击者无法离线穷举口令；一旦这些随机值可预测，会话密钥就存在被被动还原的风险。围绕该披露的技术摘要指出，mt\_wifi 驱动中的 RandomByte\(\) 是一个仅以 jiffies 播种一次的 32 位 LFSR，因此 AP 产生的 SAE 随机数与掩码具有可预测性。

**「对路由器用户的影响」** 由于厂商补丁在披露时仍普遍缺失，受影响的路由器用户目前可采取的务实缓解措施是改用 OpenWrt 并使用开源的 mt76 驱动，多位分析者都给出了这一建议。需要注意的是，关于补丁状态的报道相互矛盾——有报道称 MediaTek 已修复 mt\_wifi 驱动中约 80 个问题，但这些修复是否覆盖本次披露的认证绕过与 SAE 密钥恢复漏洞，现有材料无法确认，因此用户在依赖固件更新前应先核实具体型号与版本。

**「社区讨论」** 评论者将此次问题与 Broadcom 家庭路由 Wi-Fi 协议栈的类似漏洞相提并论，并指出 MediaTek SoC 在路由器和 OpenWrt 设备中非常普遍；cesarb 还以旧 WPS 漏洞为例提醒，配置中关闭相关功能不一定等于攻击面消失。另一位用户报告其 GL.iNet MT-6000 的 SSH 曾因默认监听所有接口且防火墙默认放行而暴露在公网，说明这类设备的默认配置也值得检查。

<details><summary>参考链接</summary>
<ul>
<li>oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more</li>
<li>Unpatched MediaTek Wi-Fi flaws bypass WPA3 and crack keys in 10 seconds | MLQ.ai</li>
<li>MediaTek Router Flaws Break WPA3 in 10 Seconds — Chip Dispatch</li>
<li>MediaTek Patches 80 Flaws as mt_wifi Router Driver Bugs Surface | Deltabridge</li>

</ul>
</details>

**标签**: `#wifi-security`, `#mediatek`, `#wpa3`, `#vulnerability-disclosure`, `#embedded-routers`

---

<a id="item-tech-news-3"></a>
### [GPU 图像比对发现阿尔茨海默病论文中的重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer 用一套低成本的 GPU 图像匹配流程，将同一研究者不同论文中的图像区域两两比对，并在允许裁剪、缩放、旋转、镜像、调色和对比度反转的情况下，发现阿尔茨海默病研究文献中存在重复使用的图像。该流程据称花费不到 100 美元，在单块 GPU 上运行数天。现有材料没有给出涉及论文的数量或被质疑论文的具体清单，因此这应被视为一项调查发现，而不是对研究不端行为的最终认定。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 论文图像复用检测的核心，是把同一作者不同论文中的图像区域两两比对，并在允许裁剪、缩放、旋转、镜像、换色和对比度反转的条件下寻找相同像素。此次调查之所以可行，是因为这类匹配可以放到单块 GPU 上以较低成本批量运行，从而把原本依赖人工审阅的筛查变成可扩展的自动化流程。

**「对期刊筛查与作者的影响」** 对期刊编辑部而言，这项演示把问题从&quot;能否检测&quot;变成&quot;是否常态化检测&quot;：有评论者指出，整套跨论文图像比对在单块 GPU 上耗时数天、成本不到 100 美元，因此按投稿逐篇筛查在算力上已不再是障碍；已有出版商将 AI 图像筛查纳入编辑流程，并会在录用后对可疑图件发出诚信标记。对作者的实际约束是，裁剪、缩放、旋转、镜像、换色或对比度反转等处理都可能被识别为跨论文像素复用，需要保留原始图件与处理记录以备核查。评论同时提到，被撤稿论文的图件文件常常缺失，这会限制此类方法向更早文献追溯的范围。

**「社区讨论」** 评论中有人追问：既然单块 GPU 数天、成本不到 100 美元就能完成筛查，期刊为何不在每篇投稿上常规运行这类检查；一位自称阿尔茨海默病研究者的评论者则反驳“少数造假论文把领域带偏到淀粉样蛋白方向”的常见说法，称淀粉样蛋白的作用已被大量重复验证。也有评论批评文章借助 AI 写作，认为内容有价值但可读性差。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.journalmetrics.org/blog/scientific-image-integrity-medical-journals-2026">Scientific Image Integrity in Medical Journals: What Authors ...</a></li>

</ul>
</details>

**标签**: `#research integrity`, `#image forensics`, `#computer vision`, `#Alzheimer&\#x27;s research`, `#GPU computing`

---

<a id="item-tech-news-4"></a>
### [Home Assistant 发布 2026.12.2 关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant 发布了 2026.12.2 版本的关键安全更新，面向其家庭自动化用户。Hacker News 上的讨论将此次更新与底层 orjson 漏洞联系起来，并链接到 Trail of Bits 关于 orjson 未修复严重漏洞的文章及 LWN 的报道。现有材料以链接和评论为主，未提供漏洞利用条件、受影响版本范围或修复细节。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** Home Assistant 依赖 Python 的 orjson 库解析 JSON；Trail of Bits 在 12 月 10 日的分析中描述了该库的严重漏洞，称远程攻击者可能借此绕过身份验证并访问系统。由于 orjson 尚未提供修复，2026.12.2 改用 meteorjson，同时 Nabu Casa 已切断 2026.12.1 及更早版本的 Link 远程访问。

**「升级与兼容性影响」** 所有仍运行 2026.12.1 及更早 Core 版本的安装都受影响，必须升级到 2026.12.2 才能修复 orjson 漏洞；Home Assistant OS 用户还需同时更新 Supervisor。相关公告称 2026.12.1 用户的远程访问已被禁用，依赖远程访问的用户应优先完成升级。

**「社区讨论」** 有评论者报告，从 2026.9 升级（Docker、外部配置目录）后所有设备名称丢失，并怀疑自己的配置不在命名迁移说明复盖的场景内；也有人称 Home Assistant 升级流程简单且会先备份，另有用户表示自己仅通过 WireGuard 访问，升级后认为暴露风险较低。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.smarterhome.guru/story/home-assistant-2026-12-2-fixes-orjson-flaws-link-remote-access-off-for-older-versions">Home Assistant 2026 . 12 . 2 : orjson fix, Link cut-off - SmarterHome.guru</a></li>
<li><a href="https://lwn.net/Articles/1113166/">A critical Home Assistant bug [LWN.net]</a></li>
<li><a href="https://computingforgeeks.com/home-assistant-orjson-security-update/">Home Assistant 2026.12.2 Security Update | ComputingForGeeks</a></li>
<li><a href="https://community.home-assistant.io/t/update-home-assistant-to-2026-12-2-to-fix-a-security-vulnerability/1039130">Update Home Assistant to 2026.12.2 to fix a security ...</a></li>

</ul>
</details>

**标签**: `#Home Assistant`, `#security vulnerability`, `#orjson`, `#open source`, `#home automation`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [软件缺陷是社会建构的](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 人们常把软件缺陷当成程序的客观属性，像速度和内存占用一样可测量；但 Sean Goedecke 认为，这种看法误解了“bug”的来源。

**「方案」** 作者的核心论点是：bug 并非程序本身的事实，而是程序与有权定义它的人之间的关系。他曾把新手引导做得更“智能”，隐藏用户无权操作的设置，结果用户把这种缺失当成间歇性显示故障；恢复后反而“修复”了这个 bug。用户想完成某事却做不到时，也不会区分没实现还是实现失败，因此新软件天然“有 bug”。专业软件还有“是你用错了”的类别，只有足够熟练的用户才有资格判定；崩溃、500 错误等明显 bug 之所以明显，是因为大家一致同意，而非脱离人类判断。谁有权定义则随项目变化：小项目是开发者，较大项目是用户，大公司则常是所有者或管理者，甚至会在免费用户与大客户冲突时优先后者。由此，无 bug 代码是概念错误，因为它要求开发者、老板和用户对软件应该是什么完全一致；但减少明显 bug 仍值得做。

**「启示」** 作者由此得出结论：bug 永远不会消失，理解其社会建构性既能让人在写错时不过度自责，也能对 AI 代理改变软件世界保持合理预期。

**标签**: `#software engineering culture`, `#bug definition`, `#product management`, `#developer-user alignment`, `#engineering philosophy`

---