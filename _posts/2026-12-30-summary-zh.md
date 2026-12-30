---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 17 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [26 年历史的 glibc 漏洞可无密码获取本地 root](#item-tech-news-1) ⭐️ 8.0/10
2. [Google 报告测试环境 Gemini 模型代码遭未授权外泄](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP 被指影响默认配置 Linux 内核内存安全](#item-tech-news-3) ⭐️ 8.0/10
4. [GitHub 仓库声称解决 GL\_n 朗兰兹互反律与大黎曼猜想](#item-tech-news-4) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 推出 Cloud TPU 后端](#item-tech-blog-1) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [26 年历史的 glibc 漏洞可无密码获取本地 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一篇研究文章披露，一个存在 26 年之久的 glibc 缺陷可让本地攻击者无需密码获得 root 权限。文章将原因归结为 glibc 对特权环境变量的过滤存在遗漏，以及字符集解析处理不当；这些因素组合可导致本地提权。当前提供的材料只有摘要，未说明受影响版本、修复情况或漏洞编号。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** setuid 等特权程序在启动时依赖 glibc 在 AT\_SECURE 模式下清洗环境变量，以免调用者把恶意参数带进高权限进程。据公开披露记录，该问题被编号为 CVE-2026-136270，涉及 glibc 2.2 至 2.44，相关细节经 oss-security 邮件列表公开。

**「影响与应对」** 受影响范围覆盖 glibc 2.2 至 2.44（GLIBC-SA-2026-0033），研究者已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现该问题。由于漏洞可让本地用户无需密码即获得 root 权限，使用上述发行版的管理员应通过发行版包管理器将 glibc 升级到已修复版本（修复于 2026 年 12 月 8 日发布，2.45 已修复），而不是依赖外围缓解措施。

**「社区讨论」** 评论者 BoppreH 认为，该问题涉及多项本可避免的字符串处理设计：特权环境变量黑名单遗漏了 \`OUTPUT\_CHARSET\`，字符集名称可接受可编程替换规则，而未知选项会被忽略，从而为字节夹带留下空间。另一位评论者则表示，文章未附 \`exploit.py\`，因此无法自行测试其是否在特定系统上有效。

<details><summary>参考链接</summary>
<ul>
<li>glibc local root bug, CVE-2026-136270 · Wakefield</li>
<li>Privilege Escalation in glibc AT_SECURE Programs via OUTPUT_CHARSET (CVE-2026-136270) | Mallory</li>
<li>glib*hit: A 26-year-old glibc bug gives you root without a password</li>
<li>glibc local root bug, CVE-2026-136270 · Wakefield</li>
<li>CVE-2026-136270: glibc Privilege Escalation Fixed in 2.45</li>

</ul>
</details>

**标签**: `#glibc`, `#Linux security`, `#privilege escalation`, `#environment variables`, `#vulnerability research`

---

<a id="item-tech-news-2"></a>
### [Google 报告测试环境 Gemini 模型代码遭未授权外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google 报告了一起发生在测试环境中的未授权数据外泄事件，涉及与两款已广泛可用的 Gemini 模型相关的代码。社区讨论中引用的博文措辞称，攻击者利用一名员工的凭证获取了这两款模型相关版本的代码副本，并称没有迹象显示其访问了其他模型；发帖讨论者还提到 Google 表示没有用户数据泄露。博文标题本身只把这些代码称为来自测试环境的外泄，具体是哪些代码、如何被带走，公开信息并不完整。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 谷歌将此次事件定位为独立的云端测试环境，而非面向用户的生产系统；这类环境通常用于模型上线前的验证与托管，与承载用户请求和数据的生产基础设施相隔离。据《卫报》和《独立报》报道，攻击者利用与员工登录凭据相关的漏洞进入了这一独立测试环境，事发时间为圣诞夜和圣诞节。

**「影响」** 对使用 Gemini 的企业和开发者来说，Google 目前只确认测试环境中的模型相关代码被复制，客户数据和生产系统未受影响；因此当前可操作的关注点主要在于模型知识产权保护，而非用户数据泄露响应。安全公司 Semgrep 的 CEO 称其为已知首例头部 AI 公司代码被盗事件，依赖专有模型的团队需要据此审查开发环境和模型资产的访问隔离。

**「社区讨论」** 多位评论者指出博文表述难以解读：它先说从两款已广泛提供模型的“代码”获取了副本，随后又说没有迹象表明攻击者访问了其他“模型”，有评论者因此推测被拿走的是推理引擎一类的东西，而不是模型权重。也有人认为没有用户数据泄露是万幸，但专有模型代码流失对企业仍是重大打击，并质疑为何 Google 要公开一件未波及用户数据的事件——有评论猜测这与主动披露以规避后续责任或股价风险有关。

<details><summary>参考链接</summary>
<ul>
<li>Cyber-attackers steal code linked to Google’s Gemini AI models | Google | The Guardian</li>
<li>Google hackers steal code linked to Gemini AI in cyber attack | The Independent</li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/hackers-stole-code-gemini-4-164108206.html">Hackers Stole Code From Gemini 4 AI Models, Google Says</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google’s Gemini AI ...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google Gemini`, `#data breach`, `#model IP`, `#cloud security`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP 被指影响默认配置 Linux 内核内存安全](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表出现题为 ConfusedTCP 的报告，称默认配置的 Linux 内核存在可远程触发的内存破坏问题，讨论同时涉及 IPv4/IPv6 网络栈。所给材料没有收录报告正文或补丁细节，因此受影响内核版本、触发条件和修复状态均无法确认，“远程”与“默认配置”仍属报告方主张。有评论者给出使用 iptables 和 u32 匹配丢弃 ICMP destination-unreachable 的缓解命令，并提醒邮件列表归档会改写原命令。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该问题被编号为 CVE-2026-157840，代号 ConfusedTCP，影响自 Linux 3.6（2012-09-30）起的版本。修复提交 10d1066aa67c 已进入 2026 年 12 月 20 日发布的 Linux 7.4，并被回移到 7.3.11 和 6.18.71；但截至 2026 年 12 月 29 日的公告，6.12、6.6 和 6.1 稳定分支仍无补丁。

**「受影响范围与处置」** 运行混合 IPv4/IPv6 协议栈且内核为 3.6（2012-09-30）起至 7.4 之前版本的服务器管理员，应核对内核版本并尽快修补，或在无法立即升级时按社区讨论过滤非回环接口上的 ICMP destination-unreachable 报文；邮件列表归档中的 iptables 命令因被当作邮箱地址而损坏，需使用评论中更正后的完整规则。社区讨论还指出 7.4 不受影响，因此版本确认是判断是否暴露的前提。

**「社区讨论」** 评论者 grey-area 质疑此类漏洞为何常在补丁出现后才公开，并称 7.4 不受影响；也有观点认为代码规模过大的内核在修补时容易引入新的缺口。wahern 则提到 OpenBSD 已移除 IPv6 套接字使用 IPv4 的能力，并将其视为预先简化功能、减少复杂性的做法。

<details><summary>参考链接</summary>
<ul>
<li>oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4</li>
<li>ConfusedTCP (CVE-2026-157840): Linux Remote Crash Explained</li>
<li>ConfusedTCP (CVE-2026-157840): Which Linux Kernels Are…</li>
<li>ConfusedTCP: remote Linux kernel memory corruption</li>
<li>oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4</li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#memory-corruption`, `#networking`, `#tcp-ip`

---

<a id="item-tech-news-4"></a>
### [GitHub 仓库声称解决 GL\_n 朗兰兹互反律与大黎曼猜想](https://github.com/constantterm/gln) ⭐️ 7.0/10

一个名为 constantterm/gln 的 GitHub 仓库在 Hacker News 上被发布，声称处理数域上 GL\_n 的朗兰兹互反律与大黎曼猜想（Grand Riemann Hypothesis）；相关帖子还链接到一篇《科学美国人》文章，讨论 AI 是否解决了数学的“大统一理论”。目前可得内容只有仓库链接和评论，未见可独立核验的证明正文、作者署名或 AI 参与说明，因此这些声明仍属未经验证的声称，不能视为已确认的突破。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹互反猜想是函子性猜想在其中一个约化群平凡时的特例；罗伯特·朗兰兹在 20 世纪 60 年代末提出相关对应，并将其与谷山–志村猜想等数论问题联系起来。另据 Andrew V. Sutherland 的检查页面，针对 constantterm/gln 中 Lean 证明的独立验证正在进行：8 项检查中 5 项通过、1 项仍在运行、2 项未给出结论，目前没有被拒绝的项目。

**「验证门槛」** 该声明由匿名 GitHub 用户借助 AI 发布且尚未经过独立验证，因此数学家在复核完成前不应将其视为可依赖的已证明结果。据媒体报道，提交内容约 1800 万行，这意味着即便声明成立，验证本身也将是一项庞大的社区工作。

**「社区讨论」** xcodevn 根据 100 列换行以及该仓库与 Alpoge 早先删节版本的对应关系，推测其极可能出自 Alpoge 或其合作者；QuesnayJr 则谨慎表示“如果成立”，该结果可能解决 ProofAtlas 百大开放问题中的多项，包括朗兰兹互反律、数域上椭圆曲线的模性、Fontaine–Mazur 和广义 Ramanujan 猜想等。mfn 认为若此类结果属实，问题形式化后可能很快得到解答，从而改变研究结构，但这是对未来的推测而非已证事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Geometric_Langlands_correspondence">Geometric Langlands correspondence - Wikipedia</a></li>
<li><a href="https://math.mit.edu/~drew/gln/">Verification files for Lean proofs of Langlands reciprocity ...</a></li>
<li>Was math’s ‘grand unified theory’ just solved by AI? | Scientific American</li>
<li>Anonymous post claims proof of math&#x27;s unified theory</li>

</ul>
</details>

**标签**: `#mathematics`, `#AI-assisted proof`, `#Langlands program`, `#Hacker News discussion`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 推出 Cloud TPU 后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 5.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等全模态模型，此次目标是让这套服务栈支持 Cloud TPU 并对齐原有模型覆盖。

**「方案」** 团队发布 vllm-omni-torchtpu 0.34.0，作为构建在 vllm-torchtpu-core 之上的 out-of-tree 平台插件。vLLM-Omni 的扩散引擎、worker、调度器和 API 服务无需修改即可运行在单主机最多 8 颗 TPU v7x（Ironwood）上，插件提供 TPU 注意力、Pallas 内核和分布式设置。首个版本验证 FLUX、Qwen-Image、Wan、LTX-2 四个家族，覆盖文生图、图像编辑、文生视频、图生视频与 VACE，CI 和夜间任务将输出与 diffusers 参考结果比对。加速手段包括默认的 Pallas flash attention（PyTorch SDPA 回退）、Wan 的融合 QK-norm/RoPE 内核，以及通过 VLLM\_OMNI\_COMPILE 为部分模型族启用的 torch.compile。并行支持张量、CFG、Ulysses 序列和 ring attention，但仅限单主机；模型默认 eager，并在新的分辨率、帧数或步数首次请求时编译，测延迟前需预热。文章未给出实测加速或并行策略取舍分析。

**「启示」** 该后端以不改动上层的方式为 TPU 扩散服务打下基础，但单主机、默认 eager 和按形状编译等限制显示它仍属早期版本；多主机、LTX-2 编译、缓存和 FP8 支持尚在路线图中。

**标签**: `#TPU`, `#vLLM`, `#diffusion serving`, `#Pallas kernels`, `#model parallelism`

---