---
layout: default
title: "Horizon Summary: 2026-12-10 (ZH)"
date: 2026-12-10
lang: zh
---

> 从 18 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [旧版 .NET Framework 曝未授权远程代码执行漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [Cisco Secure Email Gateway 未认证 root RCE 正被利用](#item-tech-news-2) ⭐️ 8.0/10
3. [博客文章主张：新互联网加密标准不应由 NSA 把持](#item-tech-news-3) ⭐️ 7.0/10
4. [Meta 发布 Universal Brain Model 跨设备脑活动编码器](#item-tech-news-4) ⭐️ 7.0/10
5. [Fortinet 确认 FortiManager 认证绕过漏洞已被在野利用（CVSS 9.6）](#item-tech-news-5) ⭐️ 7.0/10
6. [阿莫代伊被指批准用 BT 下载 500 万本 LibGen 图书](#item-tech-news-6) ⭐️ 7.0/10
7. [美国拟议法案：前沿 AI 联邦监管与严格责任](#item-tech-news-7) ⭐️ 7.0/10
8. [Datasette 新插件支持本地 Qwen 离线分析](#item-tech-news-8) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [旧版 .NET Framework 曝未授权远程代码执行漏洞](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce) ⭐️ 8.0/10

据相关页面和社区讨论，旧版 .NET Framework、ASP.NET 与 IIS 部署被曝存在未授权远程代码执行漏洞，攻击者据称无需认证即可触发。讨论称问题出在旧 Framework 的运行时编译管线，.NET Core 及 .NET 5 及更高版本不受影响；但 IIS 默认网站会默认启用 .NET Framework，可能使仅运行 .NET Core 应用的服务器仍然暴露。该页面称截至 12 月 8 日尚无利用，但有评论者称英国 NCSC 当日已知悉在野利用，另有评论者报告仅遭探测，实际利用状态仍不一致。迁移限制集中在仍依赖旧 Framework 的 Razor Pages 和 WCF 等应用。

hackernews · testemailfordg2 · 12月9日 21:03 · [社区讨论](https://news.ycombinator.com/item?id=50828804)

**「背景」** 该漏洞编号为 CVE-2026-142748（CVSS 9.8），是 ASP.NET 在 .NET Framework 上的代码注入缺陷，可让未认证攻击者远程执行代码；微软已在 2026 年 12 月 8 日的安全更新中修复。受影响范围包括 Windows Server 2012 至 2025 上运行 ASP.NET 的 IIS 8.0、8.5 和 10.0 环境。

**「补丁与暴露面排查」** 对仍托管旧版 .NET Framework/ASP.NET 站点的 IIS 运维方来说，这不只是“等补丁”的问题：NCSC 已确认该漏洞正被在野利用，Qualys 给出的处置步骤是打补丁、重启服务并主动排查暴露在公网的 IIS 实例，而 Huntress 统计称披露后 36 小时内已有逾 1400 家组织被攻陷。换句话说，修复窗口极短，任何仍对外开放的 Framework 端点都应被视为已暴露，需要按入侵排查而非单纯升级来处理。

**「社区讨论」** 有评论者报告，其公司因 IIS 默认网站启用 .NET Framework 而遭探测，尽管业务应用均运行在 .NET Core 上；这与其他评论者关于默认配置造成暴露的说法一致。围绕漏洞状态存在分歧：一名 .NET 从业者指出页面称 12 月 8 日前无利用，但英国 NCSC 当天表示知悉在野利用；也有人询问 Razor Pages 如何迁移到新版 .NET，并认为 WCF 是滞留旧框架的常见原因。另有评论者认为，托管 WAF 或托管服务正成为暴露 Web 服务的必要成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://censys.com/advisory/cve-2026-142748/">Dec 8 Advisory: Microsoft ASP.NET on .NET Framework Remote ...</a></li>
<li><a href="https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now">How to fix NemesIIS: patch, restart, hunt | Qualys</a></li>
<li><a href="https://community-cybersec.thalesgroup.com/blogs/sarah-lamont1/2026/12/09/nemesiis-cve-2026-142748-critical-remote-code-execution-vulnerability-in-microsoft-iis-and-asp-net">NemesIIS (CVE-2026-142748): Critical Remote Code Execution ...</a></li>
<li><a href="https://www.ncsc.gov.uk/news/active-exploitation-of-vulnerability-affecting-microsoft-net-framework-aspnet">Active exploitation of vulnerability affecting Microsoft .NET ...</a></li>
<li><a href="https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now">How to fix NemesIIS: patch, restart, hunt | Qualys</a></li>
<li><a href="https://www.theregister.com/security/2026/12/09/critical-microsoft-nemesiis-bug-under-widespread-attack-just-hours-after-disclosure/5315704">Critical Microsoft NemesIIS bug under widespread attack just ...</a></li>

</ul>
</details>

**标签**: `#.NET Framework`, `#ASP.NET`, `#IIS`, `#remote code execution`, `#security vulnerability`

---

<a id="item-tech-news-2"></a>
### [Cisco Secure Email Gateway 未认证 root RCE 正被利用](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW) ⭐️ 8.0/10

Cisco 发布安全公告，披露 Secure Email Gateway 存在未认证的 root 级远程代码执行漏洞，且该漏洞正被活跃利用。这意味着攻击者无需凭据即可尝试在受影响设备上以最高权限执行代码，受影响对象是部署该邮件安全网关的企业。现有材料未列出具体受影响版本、修复版本或临时缓解措施，运行该网关的管理员应直接查阅 Cisco 公告并按指引处置。

hackernews · wondersky · 12月10日 00:10 · [社区讨论](https://news.ycombinator.com/item?id=50831338)

**「背景」** Secure Email Gateway 是 Cisco 面向企业邮件边界的邮件安全网关产品，其漏洞一旦可被远程利用并以 root 权限执行，影响面直接落在对外收发的邮件入口上。评论者 neom 称，这已是 Cisco 邮件产品在不到一年内的第四个 root 级问题，并列出此前的 CVE-2025-20393、CVE-2026-76461 和 CVE-2026-76519；评论者 tmn007 则回忆该产品源自 Ironport，被 Cisco 收购时有上百人参与开发，多年后只剩两三名名义上负责的人员。以上均为社区说法，本次材料未提供可独立核实的来源。

**「影响与处置」** 对于启用了 File Reputation 且对外暴露的 Secure Email Gateway，攻击者无需任何凭据即可取得 root 权限；CVE-2026-76519 的 CVSS 评分为 9.8，已被列入 CISA KEV，且 Cisco 未提供官方 workaround。管理员应优先盘点这类实例并尽快按公告修复，不能把临时缓解当作替代方案；同时应把尚未修复的暴露设备视为可能已失陷，并据此排查。

**「社区讨论」** 评论中，neom 称这是不到一年内 Cisco 邮件产品第四个 root 级问题，并列出 CVE-2025-20393、CVE-2026-76461、CVE-2026-76519 作为此前案例；tmn007 则以 IronPort 被收购前有上百名开发者、收购后仅有两三人负责的经历，暗示维护投入下降。这些说法均为评论者观点，未在公告中得到确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://threatfrontier.com/articles/cisco-secure-email-gateway-cve-2026-76519-exploited-root">Cisco Email Gateway CVE-2026-76519 Root Flaw Exploited</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#cisco`, `#remote-code-execution`, `#enterprise-software`

---

<a id="item-tech-news-3"></a>
### [博客文章主张：新互联网加密标准不应由 NSA 把持](https://soghoian.net/blog/internet-needs-new-locks/) ⭐️ 7.0/10

soghoian.net 上的一篇博客文章主张，互联网新一代加密标准的遴选不应在 NSA 的影响下进行，并呼吁企业越过 NSA 的推荐清单，去选择独立密码学家最信任的方案。文章以 NSA 过去曾破坏某项加密标准为先例展开论证；这一论点在评论中被原文引述。该文属评论与倡议性质，没有附带新的技术结果或独立测量。由于原文正文未能获取，文章具体点名了哪些标准、提出了什么样的替代遴选流程，均无法在此核实。

hackernews · charlieok · 12月9日 18:16 · [社区讨论](https://news.ycombinator.com/item?id=50826306)

**「背景」** 美国国家标准与技术研究院（NIST）已完成首批后量子密码标准的定稿，美国国家安全局（NSA）则在 2026 年 12 月 2 日建议国家安全系统（NSS）的运营方、供应商和厂商立即加快向后量子密码迁移。该文因此讨论的是：在政府推动新一代加密标准落地时，应由谁主导算法选择、如何维持外界对标准的信任。

**「对选型者的影响」** 对正在挑选加密算法的开发团队来说，直接后果是指导出现分歧：评论中有读者指出，其所见的学术界声音倾向于认真对待现有标准化建议（包括 NSA 参与的流程），并质疑文章作者是否具备独立密码学家的资历；另一条思路则主张采用混合方案，例如把后量子签名 ML-DSA 与 secp256k1 组合使用，使单一算法被攻破时不至于全盘失守。后者是评论者的个人建议，既非文章主张，也不是任何标准机构的要求。

**「社区讨论」** dualvariable 认为 DES 的例子说明 NSA 的介入并非全是暗箱破坏：当年 56 位密钥的削减是公开的，而 NSA 给出的 S 盒后来被证明能抵抗差分密码分析；他还推测 NSA 如今更担心自己引入的弱点被中国等对手利用。spindump8930 质疑文章作者算不上独立密码学家，称自己看到的学术意见都主张认真对待相关建议；andix 则提议采用 ML-DSA 与 secp256k1 的混合算法，把比特币市值当作 secp256k1 是否仍安全的“金丝雀”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://www.nsa.gov/Cybersecurity/Post-Quantum-Cryptography-Resource-Hub/Article-Display/Article/4616296/post-quantum-cryptography-a-digital-armor/">Post-Quantum Cryptography: A Digital Armor &gt; National ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#encryption standards`, `#NSA`, `#security policy`, `#open standards`

---

<a id="item-tech-news-4"></a>
### [Meta 发布 Universal Brain Model 跨设备脑活动编码器](https://github.com/facebookresearch/universal-brain) ⭐️ 7.0/10

Meta 发布了 Universal Brain Model，这是一个用 113k 小时数据训练、面向五种脑活动记录设备的统一编码器。现有随附材料只有标题和 GitHub 仓库链接，未见可核验的性能指标或跨设备泛化结果。因此，这目前应被视为一项公开的研究发布，而不是已独立验证的突破。

hackernews · wondersky · 12月10日 02:39 · [社区讨论](https://news.ycombinator.com/item?id=50832741)

**「背景」** 脑活动记录涵盖 EEG、MEG、iEEG、fMRI 和 fNIRS 等不同模态，这些模态在侵入性和时空分辨率上差异很大。Meta 的 Universal Brain Model 页面称，该模型从 526 项研究、超过 35,000 人的 113,000 小时记录中学习；其 GitHub 仓库把模型描述为面向这五种模态的单一基础模型，预训练包括重建被掩蔽的脑信号，以及预测文本、语音、图像和视频等刺激。

**「社区讨论」** 评论中，utopiah 强调这里记录的是“脑活动”而非“思想”，并用 CPU 风扇噪声类比信号与计算的关系；niemandhier 认为从偶极子远场重建神经活动是欠定问题，并称其做过的心脏电活动重建尝试未成功。另有评论者担心消费级硬件能否记录这类信号，以及监管明确前可能出现的滥用。

<details><summary>参考链接</summary>
<ul>
<li>Universal Brain Model | Meta FAIR - atmeta.com</li>
<li>GitHub - facebookresearch/universal-brain: Universal Brain Model: a single foundation model for EEG, MEG, iEEG, fMRI and fNIRS · GitHub</li>

</ul>
</details>

**标签**: `#neurotechnology`, `#brain-computer interfaces`, `#machine learning`, `#foundation models`, `#research release`

---

<a id="item-tech-news-5"></a>
### [Fortinet 确认 FortiManager 认证绕过漏洞已被在野利用（CVSS 9.6）](https://www.fortiguard.com/psirt/FG-IR-26-290) ⭐️ 7.0/10

Fortinet 产品安全事件响应团队（PSIRT）发布公告 FG-IR-26-290，确认 FortiManager 存在一个 CVSS 评分为 9.6 的严重认证绕过漏洞，且该漏洞已被实际利用。公告将及时修补和排查暴露面列为当务之急。所提供材料中没有公告正文，因此受影响版本范围、修复版本号、利用方式与入侵指标均未披露，尚无法判断补丁是否已可用。

hackernews · wondersky · 12月10日 01:10 · [社区讨论](https://news.ycombinator.com/item?id=50831882)

**「背景」** Fortinet 在 2026 年 11 月的一轮更新中修复了八个严重漏洞，其中包含 FortiManager 和 FortiAnalyzer 的预登录代码执行问题，并给出了受影响版本和处置建议（tool-1-1）。该产品线此前还出现过 FortiManager SQL 注入问题，Fortinet 同样发布了按 CVE 划分的版本修复指引（tool-1-2）。

**「受影响用户该做什么」** 对使用 FortiManager 集中管理防火墙的组织来说，最直接的后果是管理接口一旦暴露，攻击者就可能绕过认证进入，并波及受管的 FortiGate 设备；检索到的同类 Fortinet 公告（CVE-2026-70468）称，远程攻击者在特定 CLI 配置且持有有效证书时，可冒充 FortiManager 所管理的任意 FortiGate。因此，除按 Fortinet 公告安装修复版本外，还应将管理接口限制在堡垒机或白名单之后，并排查异常登录与配置下发记录。

**「社区讨论」** 有评论者（dhx）认为 CVSS 9.6 可能高估了实际风险，理由是按通用安全规范，FortiManager 这类系统应通过堡垒主机隔离、仅允许管理员访问相关接口；但他同时指出 FortiAnalyzer 的情况更值得担心，因为规范对这类系统是否属于“特权系统”往往表述含糊。另有数名评论者称 FortiClient 及 Fortinet 的 macOS 应用体验很差，并据此对该公司的其他软件表示不信任；也有人（Hobadee）表示自己部署的 FortiGate 路由器运行正常，正在考虑大规模部署，询问是否应重新评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cysec.am/en/pages/blog/fortinet-fortios-fortimanager-november-2026.html">Fortinet November 2026: critical FortiOS routing flaws and...</a></li>
<li><a href="https://www.secure-iss.com/newsroom/fortinet-authentication-bypass-injection-vulnerabilities">Fortinet Authentication Bypass and Injection... | Secure ISS</a></li>
<li><a href="https://www.thecybersignal.com/fortinet-fortiweb-fortimanager-auth-bypass-2026/">Fortinet Patches FortiWeb, FortiManager Authentication Flaws</a></li>

</ul>
</details>

**标签**: `#Fortinet`, `#FortiManager`, `#authentication bypass`, `#security vulnerability`, `#exploited in the wild`

---

<a id="item-tech-news-6"></a>
### [阿莫代伊被指批准用 BT 下载 500 万本 LibGen 图书](https://twitter.com/i/trending/2130681329087906197) ⭐️ 7.0/10

TorrentFreak 链接的一份诉讼文件被报道称，达里奥·阿莫代伊（Dario Amodei）被指批准通过 BitTorrent 下载约 500 万本 LibGen 图书。该指控涉及 AI 训练数据来源和版权责任，但目前可用的来源只是一个 PDF 链接，具体内容尚未得到独立核实。评论者 jrflo 还指出时间线问题：如果此事发生在他任职 OpenAI 期间，当时 Anthropic 尚未成立，那么标题称他为“Anthropic CEO”并不准确。

hackernews · bigwheels · 12月9日 18:43 · [社区讨论](https://news.ycombinator.com/item?id=50826766)

**「背景」** 这起指控属于音乐出版商与 Anthropic 之间正在进行的版权诉讼；向加州北区联邦地区法院提交的修订诉状称，Amodei 讨论并批准了从 LibGen 种子下载约 500 万本书的行为。诉状按时间线称，相关下载由 Mann 于 2021 年 6 月通过 LibGen 完成。

**「影响」** 对使用大规模图书语料训练模型的机构而言，这一指控把风险焦点从“训练是否属于合理使用”推向“数据如何取得”：在 Bartz v. Anthropic 案中，法院虽在 2025 年 6 月认定用受版权保护图书训练属合理使用，却明确未裁定从 LibGen、PiLiMi 下载和存储图书这一独立步骤是否同样受保护。若相关指控被证实，开发者和机构需要把数据来源、授权和留存记录与训练用途分开审查，而不能仅依赖训练阶段的合理使用抗辩。

**「社区讨论」** 评论者 jrflo 认为应把当事人标为“OpenAI 安全研究员”而非“Anthropic CEO”，因为所指事件发生时 Anthropic 尚未成立。其他评论则从废除版权的立场争论训练数据许可，并追问 500 万本书是否足以训练前沿模型、个人是否应承担 torrenting 责任。

<details><summary>参考链接</summary>
<ul>
<li>Music Publishers File Amended Suit Accusing Anthropic CEO Amodei of Direct LibGen Torrenting - ByteWire News</li>
<li>Anthropic Music Publishers Lawsuit: Amodei Admitted Approving LibGen Torrenting</li>
<li>Music publishers accuse Anthropic&#x27;s CEO of approving torrenting of 5 million books | Global Eye 24</li>
<li><a href="https://www.authorsalliance.org/2025/09/05/bartz-v-anthropic-a-preliminary-look-at-what-libgen-books-may-be-included-in-the-class-action/">Bartz v. Anthropic: A Preliminary Look at What LibGen Books ...</a></li>

</ul>
</details>

**标签**: `#AI training data`, `#copyright law`, `#Anthropic`, `#LibGen`, `#AI industry`

---

<a id="item-tech-news-7"></a>
### [美国拟议法案：前沿 AI 联邦监管与严格责任](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf) ⭐️ 7.0/10

一份拟议中的美国联邦法案计划为前沿 AI 建立联邦监管，目前尚未成为法律。讨论中引用的第 802\(a\)\(2\)条显示，前沿模型开发者须对第三方可合理预见的损害承担严格责任，不论其是否尽到注意义务；诽谤诉讼除外，且若相关行为由用户或对模型进行微调、脚手架封装或其他修改的中间方有意造成，则不适用该责任。法案将“人工智能”定义为为特定目标作出预测、建议或决策并影响现实或虚拟环境的机器系统，评论者认为这一定义范围过宽。

hackernews · freakynit · 12月10日 04:24 · [社区讨论](https://news.ycombinator.com/item?id=50833479)

**「背景」** 这份《SAFE AI Act》文本是两党议员 Sara Jacobs、Celeste Maloy 和 Don Beyer 公布的讨论稿，法案标题写明其目的是为前沿 AI 的开发与部署建立联邦监督。议员新闻稿称，该讨论稿将为规模最大的前沿 AI 公司设定联邦安全标准底线，要求其维护并测试防护措施、发布并遵守安全框架，并接受独立评估；因此这些条款目前属于提案内容，而非已生效的合规义务。

**「影响」** 若按现有文本生效，前沿模型开发者将难以以已尽注意义务为由抗辩，并可能需为第三方可合理预见的损害承担赔偿；这对依赖下游微调和开放权重分发的团队构成直接的责任暴露。

**「社区讨论」** 评论者认为法案对“人工智能”的宽泛定义会把许多传统软件纳入监管，并担心严格责任会抑制美国开放权重模型的发展、反而有利于中国模型实验室。也有评论者质疑，美国法律能否实际阻止中国发布开放权重模型。

<details><summary>参考链接</summary>
<ul>
<li>SAFE AI Act</li>
<li>Reps. Sara Jacobs, Celeste Maloy, Don Beyer Release Discussion Draft Text of Bold, Bipartisan AI Safety Legislation | U.S. Congresswoman Sara Jacobs Of California&#x27;s 51st District</li>
<li>Reps. Sara Jacobs, Celeste Maloy, Don Beyer Release Discussion Draft Text of Bold, Bipartisan AI Safety Legislation | U.S. Representative Don Beyer</li>

</ul>
</details>

**标签**: `#AI regulation`, `#frontier AI`, `#open weights`, `#liability`, `#US policy`

---

<a id="item-tech-news-8"></a>
### [Datasette 新插件支持本地 Qwen 离线分析](https://simonwillison.net/2026/Dec/9/running-local-llms/) ⭐️ 7.0/10

Simon Willison 发布了 Datasette 插件 datasette-llama-server，它通过 llama.cpp 的 llama-server 子进程提供本地模型，并可在 Datasette Agent 中调用。演示使用 Qwen 3.5 4B（2.7 GB）和 Qwen 4 35B-A3B（58.8 GB）探索数据、回答问题，并借助 Datasette Apps 构建自定义仪表板。模型安装完成后，整个流程可完全离线运行；示例命令在 Mac 上通过 uvx 加载 datasette-apps、datasette-llama-server-mac 和 datasette-agent。这是新插件及作者演示，材料未提供独立性能测量或其他平台的安装包信息。

rss · Simon Willison · 12月9日 23:56

**「背景」** Datasette Agent 是 Datasette 中负责把提示发送给模型、再由模型生成 SQL 或调用工具来查询数据的组件，但它本身需要一个可用的模型端点。此前这类端点通常指向远程 API，而 datasette-llama-server 的特点是：它把 llama.cpp 的 llama-server 作为子进程打包进来，在本地启动一个推理服务，再接入 Datasette Agent，因此模型权重下载完成后即可离线使用。

**「影响」** 对希望数据不出本机的用户，这提供了一条无需调用云端 API 的 Datasette 工作流；代价是需先下载模型，示例中的 Qwen 4 35B-A3B 达 58.8 GB。当前展示的命令依赖 macOS 专用包 datasette-llama-server-mac，其他平台支持情况未在材料中说明。

**标签**: `#local LLMs`, `#Datasette`, `#llama.cpp`, `#data analysis`, `#AI tooling`

---