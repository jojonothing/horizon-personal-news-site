---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 18 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [iOS 相机权限绕过 CVE-2026-86990 已修复](#item-tech-news-1) ⭐️ 8.0/10
2. [加拿大 C-22 法案通过，Windscribe 宣布退出](#item-tech-news-2) ⭐️ 7.0/10
3. [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1 实时语音模型](#item-tech-news-3) ⭐️ 7.0/10
4. [Redis 确认 26 个客户数据库备份遭窃](#item-tech-news-4) ⭐️ 7.0/10
5. [fast.ai 文章：AI 凸显问题发现缺口](#item-tech-news-5) ⭐️ 7.0/10
6. [谷歌推出网络安全模型 Gemini Titanium](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [iOS 相机权限绕过 CVE-2026-86990 已修复](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

一篇安全披露文章报告，在 iOS 上，用户点按“不允许”拒绝相机权限后，应用仍能访问相机，这构成 CVE-2026-86990。Apple 已针对 iOS、iPadOS、macOS 和 visionOS 发布修复；评论者援引文章称，修复于 2026 年 10 月 26 日随 iOS/iPadOS 27.2、26.7.2 和 18.7.11，macOS 27.2 和 26.7.2，以及 visionOS 27.2 提供。现有材料未说明漏洞触发条件、受影响的具体旧版本或利用所需前提。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「背景」** 根据检索到的文章摘要，Apple 于 2026 年 10 月 26 日修复 CVE-2026-86990，并将其归入 CoreMedia 类别；摘要中的影响描述为“A malicious app may be able to access the …”。研究者 ordinal0 随后于 12 月 15 日公开发布了该漏洞的技术细节。

**「实际影响与修复要求」** 在未修复的系统版本上，用户即使点击“不允许”，恶意应用仍可访问相机，因此防护完全取决于系统版本：需升级至 iOS/iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2 或 visionOS 27.2。漏洞库将 Apple 的公告概括为“恶意应用可在未获用户许可的情况下访问相机”，CVSS 评分为 5.1（中等），且目前没有来源列出公开利用代码，EPSS 估算未来 30 天被利用概率约 0.21%，因此风险主要体现在权限弹窗不可信而非已被广泛利用。

**「社区讨论」** 一位自称曾在 Apple FaceTime 团队工作的评论者称，绿色相机指示点由使用相机的应用侧控制，拥有相应权限的进程可能访问相机而不受该指示点约束；另一名评论者则对相机指示灯并非硬件驱动、并称只有 iPhone 18 和 Duo 强制该指示表示惊讶。还有用户报告在拒绝权限后应用仍被广告拉起，以及未获定位权限的应用似乎知道所在地，但这些只是个人观察，未证明与本次 CVE 有关。

<details><summary>参考链接</summary>
<ul>
<li>CVE-2026-86990: A Camera Permission Bypass on iOS · DBG.RE</li>
<li>Researcher details iOS camera bypass (CVE-2026-86990) that streamed video after &#x27;Don&#x27;t Allow&#x27; | MLQ.ai</li>
<li><a href="https://valtersit.com/cve/CVE-2026-86990">CVE - 2026 - 86990 | Apple | Valters IT Hub</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-86990">CVE - 2026 - 86990 - vulnerability database | Vulners.com</a></li>
<li><a href="https://everycve.com/CVE-2026-86990">CVE - 2026 - 86990 : An access issue was addressed with improved...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#camera permission bypass`, `#CVE-2026-86990`, `#permission model`, `#Apple`

---

<a id="item-tech-news-2"></a>
### [加拿大 C-22 法案通过，Windscribe 宣布退出](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

据 Hacker News 帖子，加拿大议会已通过 Bill C-22；加拿大公民自由协会（CCLA）称，该法允许政府在无司法授权的情况下秘密命令任何数字服务在其产品中嵌入监控工具，并可要求其追踪用户位置、联系人及应用使用情况，保存相关数据最长六个月。帖子还称，各反对党均投票反对该法案。加拿大 VPN 服务商 Windscribe 表示不会遵守该法，并宣布撤出加拿大。上述对法案义务的描述来自 CCLA 和帖子转述，而非独立技术验证。

hackernews · slopinthebag · 12月16日 23:44

**「背景」** 该法案的正式简称是《Lawful Access Act, 2026》，在众议院和参议院审议后，于 2026 年 12 月 16 日获得御准，成为《2026 年加拿大法规》第 34 章。加拿大政府同日发布公告，确认公共安全部长与司法部长共同标志着 Bill C-22 的御准。

**「对加拿大数字服务商的影响」** 加拿大境内的 VPN 和数字服务商面临“遵守秘密强制访问义务”或“迁出法律注册地”的二选一：Windscribe 已宣布拒绝遵守并撤出加拿大，而在加拿大注册的公司无法只靠更换服务器解决问题，必须迁移其法律注册地。依赖这些服务的用户和企业需要评估服务中断、管辖变更以及数据被强制访问的风险，尤其是一些 VPN 厂商已明确表示不会为配合该法案而破坏其无日志政策。

**「社区讨论」** Windscribe 的 Yegor 在评论中称，C-22 于今年 3 月提交，随后在众议院和参议院推进时媒体与公众几乎未予关注，直到为时已晚，并呼吁公众及早关注立法动向。另有评论者将强制访问机制视为攻击面，提到 Salt Typhoon 曾利用 CALEA 监听系统，并预计法案最严厉部分会面临《权利与自由宪章》第 8 条挑战。

<details><summary>参考链接</summary>
<ul>
<li>C-22 (45-1) - LEGISinfo - Parliament of Canada</li>
<li>Lawful access legislation to keep Canadians safe receives Royal Assent - Canada.ca</li>
<li><a href="https://hypersinc.com/article/canadas-tech-exodus-vpn-giants-join-signal-in-threatening-to-leave-1779447689375">Canada &#x27;s Tech Exodus: VPN Giants Join Signal in... — HyperSinc</a></li>
<li><a href="https://www.techradar.com/vpn/vpn-privacy-security/there-is-no-universe-in-which-proton-vpn-compromises-its-no-logs-policy-proton-joins-the-backlash-against-canadas-surveillance-bill">&#x27;There is no universe in which Proton VPN compromises... | TechRadar</a></li>

</ul>
</details>

**标签**: `#privacy`, `#surveillance`, `#technology policy`, `#cybersecurity`, `#VPN industry`

---

<a id="item-tech-news-3"></a>
### [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1 实时语音模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 宣布推出 Gemini Live 1 和 Gemini Live Duplex 1 两款实时语音模型。按公告，gemini-live-1 用于升级 Google AI Studio 和 Gemini API 中的生产语音代理；gemini-live-duplex-1 则通过 WebRTC 和 WebSocket 接入 Live Interactions API，支持异步工具调用、Google Search grounding，并可在 AI Studio 中共享屏幕获取实时反馈。现有材料没有提供独立基准测试，AI Studio 提供试用入口供开发者评估。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「背景」** Google 将 Gemini Live 1 描述为面向规模与成本效率的实时语音与交互式音频模型，强调对话智能与视觉 grounding（基于视觉信息进行理解和定位）。其不同于 Duplex 1 的关键点在于，Google 将 Gemini Live Duplex 1 定位为首个可同时看、听、说的全双工模型，可实时聆听、插话并回应用户展示的内容。

**「影响」** 对语音代理开发者而言，两套模型的接入路径不同：gemini-live-1 面向 Gemini API，gemini-live-duplex-1 面向 Live Interactions API 的 WebRTC/WebSocket，选型时需同时检查工具调用、搜索 grounding 和屏幕共享等能力。社区试用已暴露音频与转写不同步、扬声器回声等潜在问题，上线前应在目标音频链路中实测延迟和回声表现。

**「社区讨论」** 有开发者报告，在 AI Studio 试用 gemini-live-duplex-1 几分钟后，音频开始落后于屏幕上的文字转写，并怀疑这是界面问题；另一名用户用外放扬声器和麦克风测试 gemini-live-1 时，模型与自己的声音循环对话，虽识别出问题却无法隔离自身人声，也有用户简短试用后认为表现不错。上述均为个人试用反馈，尚未形成一致结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-1/">Gemini Live 1 - Model Card — Google DeepMind</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#voice-ai`, `#realtime-api`, `#Google AI Studio`, `#model release`

---

<a id="item-tech-news-4"></a>
### [Redis 确认 26 个客户数据库备份遭窃](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 已确认一起安全事件：26 个客户数据库的备份被取走，总量为 8.4 MB。现有信息未说明入侵途径、受影响客户身份或数据恢复情况等细节。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「事件背景」** 据 The Hacker News 报道，Redis 开发系统遭入侵后，攻击者还劫持了两名 Redis 工程师的 GitHub 账号；Redis 随后在 12 月 16 日的声明中确认了客户备份受到影响。

**「影响与应对」** 对备份被取走的 26 家客户而言，泄露对象是数据库备份而非单次查询结果，因此需要把备份中含有的数据按可能已外泄来评估后续通知与凭证轮换。其他使用托管 Redis 的团队则应复核自身访问令牌的权限范围——评论中提到的风险正是凭证能够下载远超实际需要的数据量。现有披露未说明这些备份是否加密，数据实际暴露程度仍不明确。

**「社区讨论」** 有评论者认为，这一数据规模提示访问令牌除了读写权限和有效期外，还可按预期读取的数据量设限，避免为获取少量数据而下载全部历史，但也承认实现会更复杂。另有评论者称赞此次披露的清晰度与透明度，并有人对 MB 单位表示疑惑或建议自行托管 Redis。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>

</ul>
</details>

**标签**: `#Redis`, `#security incident`, `#data breach`, `#access control`, `#database security`

---

<a id="item-tech-news-5"></a>
### [fast.ai 文章：AI 凸显问题发现缺口](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

fast.ai 的一篇观点文章提出，AI 在求解约束清晰的问题上表现突出，这促使有效问题解决的研究与实践把更多注意转向识别和界定“正确的问题”。文章面向研究者和工程教育者，讨论这种人机协作方式变化带来的挑战，强调不能只关注给出答案。需要说明的是，该文是论证性分析而非技术突破，所给材料也未包含全文。

hackernews · eigenBasis · 12月16日 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**「背景」** 这篇 fast.ai 文章是作者根据其在 NeurIPS 2026 教育专场（Education Track）的主题演讲整理的两部分系列文章的第一篇，第二篇将讨论人类幸福感问题；系列文章援引生物学、艺术和工业设计领域数十年的问题解决研究，认为这些研究强调在动手求解前投入大量时间探索、重新定义问题。文中引用的经典实验也体现了这一点：学生在 1 小时内从 27 件物品中挑选、摆弄并画草图时，约一半人很快选定排列就开始作画，另一半人则长时间反复更换物品与布局，甚至花掉近 50 分钟。

**「影响」** 对工程教育与使用 AI 的团队而言，一个具体后果是不能把“找出正确问题”外包给模型；所给评论认为，当前模型在无人指导时仍需人类提供方向，因此课程与工作流应为界定问题、验证假设和反复重构预留时间。

**「社区讨论」** 评论区的主要分歧在于文章标题与论点是否一致：有评论者认为标题把结论说反了，文章实际是在指出当前 AI 的构建与使用方式忽视了问题发现研究，而不是 AI 证伪了这些研究。另有评论者分享经验称，当前模型仍需要人类提供方向，但若人愿意投入工作，AI 可借助背景知识帮助验证假设，成为问题发现的协作者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving</a></li>

</ul>
</details>

**标签**: `#AI`, `#problem solving`, `#human-AI collaboration`, `#engineering education`, `#Hacker News discussion`

---

<a id="item-tech-news-6"></a>
### [谷歌推出网络安全模型 Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

谷歌宣布推出名为 Gemini Titanium 的网络安全方向 Gemini 模型。现有材料未提供其具体技术规格、基准测试结果、访问条件或上线时间，因此只能确认这是面向安全场景的发布公告，尚无法判断其实际可用范围。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**「背景」** 谷歌将 Gemini Titanium 定位为面向漏洞发现、补丁编写和红队测试的前沿网络安全模型。据 CNBC 报道，谷歌 DeepMind 高管表示该模型不会全面开放，而是仅向通过审核的安全研究人员和机构提供受限访问，这也是多方讨论受限访问机制这一范围广泛的背景。

**「受限开放带来的实际影响」** 由于 Gemini Titanium 采用受限访问模式，需要通过申请和审查才能使用，中小团队与独立安全研究者短期内难以把它纳入日常的安全审计或事件响应流程，仍须依赖通用模型或现有工具。评论者还担心，如果 Google 的使用条款区分渗透测试和逆向工程，防御方批量分析恶意脚本和可执行文件的能力就会受限；现有材料没有说明具体条款，这一影响仍待确认。

**「社区讨论」** 有评论者质疑将逆向工程视为比渗透测试更危险，认为快速分析恶意脚本和可执行文件对防御者很重要，并怀疑宣传措辞可能造成误解。另有评论者担忧这类模型普遍采用申请与审查机制，可能只面向大型机构，令小型团队和普通开发者难以使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model</a></li>
<li><a href="https://wccftech.com/google-unveils-gemini-titanium-its-most-powerful-cybersecurity-ai-yet-beating-claude-mythos-and-gpt-astra-in-key-security-benchmarks/">Google Unveils Gemini Titanium, Its Most Powerful Cybersecurity AI ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model</a></li>

</ul>
</details>

**标签**: `#Google Gemini`, `#AI cybersecurity`, `#model access policy`, `#security research`

---