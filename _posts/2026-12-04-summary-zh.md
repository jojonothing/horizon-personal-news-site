---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 22 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [Qwen4-35B-A3B 开放权重发布，社区测本地推理](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare 计划 2027 年实现全面后量子化](#item-tech-news-2) ⭐️ 8.0/10
3. [Chrome 计划 2027 年停止信任 P-256 CA 密钥](#item-tech-news-3) ⭐️ 8.0/10
4. [开放权重模型落后闭源多少](#item-tech-news-4) ⭐️ 8.0/10
5. [Noema 谈生成式 AI 的“智力债务”](#item-tech-news-5) ⭐️ 7.0/10
6. [Tailscale v1.106 加入抗量子密钥交换](#item-tech-news-6) ⭐️ 7.0/10
7. [单张 RTX 4090 运行未修改的 748B DeepSeek-v4.1-Flash](#item-tech-news-7) ⭐️ 7.0/10
8. [Prelude 9B 以 Apache 2.0 开放完整训练栈](#item-tech-news-8) ⭐️ 7.0/10
9. [MiniMax-M4 开放权重多模态 MoE 模型](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [vLLM 首日支持 Qwen4-35B-A3B 的推理优化](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI 数学并非依赖暴力穷举](#item-tech-blog-2) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Qwen4-35B-A3B 开放权重发布，社区测本地推理](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen 在 Hugging Face 上线开放权重模型 Qwen4-35B-A3B。第三方评测页面 Artificial Analysis 已收录该模型，社区评论引用其 AA Intelligence Index v5.0.2 得分为 25；同一指数下，评论中列出的 Mistral Large 4 为 26、Qwen3.8-Flash-Next 为 28。Unsloth 已提供 Qwen4-35B-A3B-GGUF 量化权重及量化分析图表，方便本地部署。早期用户自测称，在 RTX-6000 MaxQ 96GB 上以 NVFP4+DFlash2 运行可达 438 t/s（4 lanes、1M 上下文），但这属于个人测试而非统一基准。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「背景：Qwen 的 MoE 命名与开放权重」** Qwen4-35B-A3B 沿用 Qwen 开放权重模型的命名方式，后缀「A3B」指向混合专家（MoE）架构：模型总参数量明显大于单次推理实际激活的约 3B 参数，这也是评论区讨论 96GB 显存显卡、NVFP4/FP8 量化格式与每秒 token 数的前提。QwenCloud 文档将该模型描述为 Qwen4 系列的开源多模态模型，具备 100 万 token 上下文窗口。需要注意的是，检索到的第三方页面在参数量上并不一致（分别提及 35B 与 57B），此处以条目名称与官方模型页所写的 35B 为准。

**「对本地部署的影响」** 对希望本地运行的用户，Unsloth 的 GGUF 量化权重降低了进入门槛，但量化版本选择仍需在速度、显存和精度之间权衡；有评论称 NVFP4 的精度损失在测量误差内，这仍是用户自测而非统一结论。复杂指令遵循方面，有用户认为它明显弱于 Qwen3.8-Flash-Next，选型时应先用实际任务验证。

**「社区讨论」** 评论区对本地能力评价积极：有人称在图像转 HTML 测试中对这款本地模型的表现印象深刻；但另一人认为其复杂任务的提示遵循仍远不如 Qwen3.8-Flash-Next，编码表现则尚可。基准讨论把它放在 Mistral Large 4 和 Qwen3.8-Flash-Next 之后，显示其定位更偏可本地部署，而非追平顶级模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aireleasetracker.com/model/qwen/qwen4-35b-a3b">Qwen4-35B-A3B — Benchmarks, Specs &amp; Release Date</a></li>
<li><a href="https://docs.qwencloud.com/models/qwen4-35b-a3b">qwen4-35b-a3b - QwenCloud</a></li>

</ul>
</details>

**标签**: `#Qwen`, `#open-weight models`, `#LLM benchmarks`, `#local inference`, `#Mixture-of-Experts`

---

<a id="item-tech-news-2"></a>
### [Cloudflare 计划 2027 年实现全面后量子化](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布计划在 2027 年实现全面后量子（post-quantum）迁移，面向依赖其互联网基础设施与 TLS/PKI 服务的用户。该消息是一项路线图承诺，而非已完成的部署；现有材料未说明将采用哪些后量子算法、覆盖哪些具体产品，或客户需要采取什么兼容性措施。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** Cloudflare 表示，它已用近十年推动行业采用后量子密码学，原定目标是到 2029 年实现全面后量子化；如今以 AI 加速研究带来的紧迫性为由，把时间表提前到 2027 年。

**「影响」** Cloudflare 计划在 2027 年让全部产品和内部基础设施实现后量子化，并要求关键供应商采用后量子密码学来保护其数据。这意味着相关供应商必须把后量子兼容能力纳入交付，否则难以满足 Cloudflare 的要求；使用 Cloudflare 的站点也需要按其迁移路径检查自有组件的兼容性。

**「社区讨论」** 评论者一方面引用 Cloudflare CEO 的说法称，使用 RSA 或椭圆曲线密码学的系统都应视为受影响；另一方面也有人提醒，后量子算法并非针对 AI 密码分析设计，并提到 Anthropic 曾发现部分后量子方案弱于预期。另有评论强调，不使用 Cloudflare 的网站运营者不能因此自满，应自行推进迁移并兼顾去中心化与安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#TLS/PKI`, `#quantum computing`

---

<a id="item-tech-news-3"></a>
### [Chrome 计划 2027 年停止信任 P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google 在 Chrome 安全博客中概述了维持 HTTPS 连接安全的做法；评论区引用的原文称，Chrome 计划自 2027 年 3 月 15 日起停止信任使用 ECDSA P-256（secp256r1）的 CA 密钥。这是一项已宣布的信任策略变更，而非已经生效的能力；仍依赖此类 CA 密钥的站点和客户端需要在那之前迁移证书链。文章还把这一调整与后量子密码迁移放在同一安全议题下讨论。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「背景」** 浏览器厂商各自运行根证书计划，维护内置信任库并规定 CA 可用的签名算法，因此“停止信任某类 CA 密钥”直接决定哪些站点证书还能通过验证，仍在使用 ECDSA P-256 的 CA 需要在 2027 年 3 月 15 日前完成迁移。在密钥交换一侧，TLS 1.3 的混合后量子方案已经标准化：RFC 10024 将 X25519MLKEM768 列为唯一“Recommended Y”的组合，也是浏览器与 CDN 已默认协商的选项；而 NSA CNSA 2.0 所要求的 ML-KEM-1024 强度对应的 SecP384r1MLKEM1024 只被列为“Recommended N”，反映 IETF 对其尚未形成普遍共识。

**「影响」** 仍使用 P-256 CA 密钥的站点运营者需要在截止日期前更换证书链；评论者特别指出，IoT、工业设备和车载系统往往难以像浏览器那样快速更新根证书，兼容性风险更集中在这类设备上。

**「社区讨论」** 评论者追问，为何浏览器似乎都在转向 X25519MLKEM768 混合方案，而不是 NSA 推荐的 P-384 与 MLKEM-1024 组合；也有人把 P-256 停用与“P-256 已被攻破”的未经证实说法联系起来。另有评论提醒，浏览器更新根证书相对容易，但 IoT、工业设备和车载系统的升级更困难。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://postquantum.com/security-pqc/rfc-10024-hybrid-mlkem-tls/">RFC 10024: Hybrid ML - KEM TLS 1.3 Standard Finalized</a></li>
<li><a href="https://h2security.io/post-quantum.html">ML - KEM - 1024 Post-Quantum TLS, NIST Level 5 | H2 Security</a></li>

</ul>
</details>

**标签**: `#HTTPS`, `#Chrome`, `#PKI`, `#post-quantum cryptography`, `#web security`

---

<a id="item-tech-news-4"></a>
### [开放权重模型落后闭源多少](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

一篇分析文章比较了开放权重语言模型与闭源模型之间的性能差距，并引发社区讨论基准测试成绩能否代表实际能力；提供的材料没有包含文章正文，也没有给出具体模型、版本、分数或评测方法，因此无法核实差距的具体数值。该文属于对现有评测结果的解读，而非新模型发布或能力变更。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 开源权重模型与闭源前沿模型之间的差距，通常用“落后多少个月或多少天”来量化。Raschka 的这篇文章统计了 2024 至 2026 年间开源权重模型追平此前前沿模型分数的用时，并以“天数”为单位呈现这一差距。这类比较以基准测试分数为主要依据，而基准分数能否代表实际任务表现，正是讨论中最受质疑的一点。

**「影响」** 对开发者和技术选型团队而言，这意味着不能只依据“开放权重与闭源”的基准差距做采购或迁移决策；在评测条件、具体分数和任务适配性未公开时，应自行验证目标工作负载上的准确率、延迟和部署成本。

**「社区讨论」** 评论区的核心分歧在于基准分数是否有用：有人认为模型“竞赛”偏离实际任务，较旧模型在合适防护下已足够；也有人认为基准容易被针对性优化，不能代表真实能力。另有评论者根据图表估算开放模型落后约 6–7 个月，并有人称通过 DeepSeek Flash 1017 的缓存命中把成本降到每美元 1 亿 token，这些均为个人说法而非文章结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#LLM benchmarks`, `#open source AI`, `#model evaluation`, `#AI research`

---

<a id="item-tech-news-5"></a>
### [Noema 谈生成式 AI 的“智力债务”](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

Noema 刊文讨论生成式 AI 依赖可能积累“智力债务”：把编码等执行工作交给模型，不等于把技术判断和系统理解也外包出去。文章在 Hacker News 引发讨论，焦点包括认知卸载、AI 生成代码的审查，以及团队是否还能维护这些代码。有评论者以拒绝首个 AI 生成 PR 为例，要求作者能概括并维护代码；也有人报告代理工具在 CI/CD 和监控调试上的效率收益。

hackernews · theanonymousone · 12月4日 07:24 · [社区讨论](https://news.ycombinator.com/item?id=50757517)

**「背景」** “智力债务”的讨论有更早的实证背景：2025 年 6 月，MIT Media Lab 的 Nataliya Kosmyna 团队发布预印本《Your Brain on ChatGPT》，记录了 54 名参与者（多为学生）在使用 AI 助手完成写作任务时的脑活动，并讨论认知债务的累积。该研究把“将思考过程外包给 AI 的代价”作为可观察的问题提出；当前 Noema 文章则把这一概念延伸到生成式 AI 时代的智力债务。

**「影响」** 对使用 AI 辅助编码的团队，评论中的审查标准指向一个具体动作：合并前要求作者解释 AI 生成代码的意图、边界和维护方式；否则代码即便能运行，团队也可能失去排障和演进能力。

**「社区讨论」** 评论者大体区分“委托编码”与“委托判断”：Overdrivr 认为可以外包实现但不能外包技术决策，pif 则以拒绝无法解释和维护的 AI PR 说明审查标准。也有人（kaon\_2）报告相反体验，称代理工具在 CI/CD、监控调试上带来效率提升，并调侃是否进入“技术红利”时代。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI | NOEMA - noemamag.com</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#software engineering`, `#intellectual debt`, `#cognitive offloading`, `#AI-assisted coding`

---

<a id="item-tech-news-6"></a>
### [Tailscale v1.106 加入抗量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 为其基于 WireGuard 的网状 VPN 加入抗量子密钥交换，目标是缓解“先窃取、后解密”（harvest-now-decrypt-later，HNDL）攻击。该改动提供的是抗量子的临时密钥交换，并不覆盖 WireGuard 的 Noise 握手所提供的全部安全属性；评论者指出，这种交换理论上仍可能遭受中间人攻击，但中间人攻击不在 HNDL 威胁范围内。对于通过 Tailscale 隧道传输、但两端应用或基础设施尚未支持抗量子算法的场景，这可在隧道内提供一层针对 HNDL 的缓解。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** “先录后解”（harvest-now-decrypt-later）攻击指攻击者现在录制加密流量，寄望未来量子计算机能将其解密；传统 WireGuard 的 Noise 握手依赖经典 X25519 密钥交换，因此这类流量面临该风险。Tailscale v1.106 在与标准 WireGuard 操作并行的握手中加入临时 ML-KEM-768 密钥协商，形成混合密钥交换；但设备与协调服务器之间的控制平面仍使用经典 X25519，Tailscale 表示正在为该连接添加后量子密钥交换。

**「影响」** 依赖 Tailscale 跨不可信网络保护长期敏感数据的组织，可将 v1.106 的抗量子密钥交换视为隧道内的缓解措施，同时继续对隧道外传输和静态数据单独加密；它不提供 WireGuard Noise 全部属性的抗量子保证，也不能替代端到端或应用层加密。

**「社区讨论」** tptacek 指出，这项改动带来的是抗量子的临时密钥交换，并不等同于 WireGuard Noise 握手全部安全属性的抗量子化，且中间人攻击不在 HNDL 威胁模型内。gz5 补充说，即使用 Tailscale 隧道封装尚未支持 PQC 的应用和基础设施，也能在隧道内获得针对 HNDL 的实际缓解，但隧道外和数据静态存储仍需单独保护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post-quantum cryptography · Tailscale Docs</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#VPN`, `#key exchange`

---

<a id="item-tech-news-7"></a>
### [单张 RTX 4090 运行未修改的 748B DeepSeek-v4.1-Flash](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

一项受关注的演示展示了如何在单张 RTX 4090 上运行未修改的 748B 参数 DeepSeek-v4.1-Flash；其做法依靠大容量系统内存进行卸载，而不是把模型放进显存。评论指出，这套配置需要约 500GB 内存，并估算相关内存成本约 2 万美元，因此“单卡”并不等于部署门槛低，也不等于普通用户能复现。现有信息没有给出独立测得的吞吐数据，实际性能仍取决于内存带宽、卸载实现和推理引擎。

hackernews · bobbitybobob · 12月3日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50751970)

**「技术背景」** 此次演示的对象是 748B 参数的 DeepSeek-V4.1-Flash，其完整权重远超单张 24 GB RTX 4090 的显存容量，因此需要把大部分权重放在系统内存。文章所述配置使用一张 RTX 4090 和单路 AMD EPYC 9534，所以能否运行主要取决于主机内存容量以及向 GPU 供数的效率。

**「影响」** 希望本地部署的团队在复现前，应按数百 GB 内存而非单张 GPU 来规划容量；否则更现实的路径可能是 NVMe 卸载或多卡量化。有评论者把“在 128GB 内存下保持接近完整模型的质量”视为下一个真正有实际意义的目标。

**「社区讨论」** 评论主要争论这种演示的实用价值：有人认为，把内存卸载扩展到 500GB 更像是炫技，更希望看到对 NVMe 卸载的认真优化；也有人分享说，在配备 512GB DDR4 内存、两张 3090 和两张 4090 的机器上运行量化版本，仅达到约 40 tok/s 的解码速度，并表示想测试该推理引擎。另有评论者认为，只有在 128GB 内存下仍能保持接近完整模型的质量，才算真正有意义的突破。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>

</ul>
</details>

**标签**: `#LLM inference`, `#memory offloading`, `#RTX 4090`, `#DeepSeek`, `#model serving`

---

<a id="item-tech-news-8"></a>
### [Prelude 9B 以 Apache 2.0 开放完整训练栈](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B 已以 Apache 2.0 许可证发布，这是一个参数规模为 9B 的欧洲开放大模型，发布材料包括基础模型、退火前后及中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志和评测结果。指令微调版本仍在准备中，因此当前可直接获得的是基础模型及完整训练材料。社区评论提到 32B 模型已在计划中，并可通过公开页面跟踪其训练进度。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 此前把 Prelude 定位为仍在训练的 9B 多语言稠密实验模型，并通过公开中间检查点来提供训练透明度；据其社交账号介绍，该模型当时尚未完成冷却，验证覆盖 36 种语言。此次发布则把开放范围扩大到基础模型、退火前后与中间检查点、训练数据和配置、代码、W&amp;B 日志及评测结果，并以 Apache 2.0 授权开放。

**「实际影响」** 对希望复现或审计训练过程的研究团队而言，训练数据、代码、配置和日志同时开放，意味着可以检查训练轨迹，并在此基础上继续预训练或微调。需要聊天式指令模型的使用者则要等待 instruct 版本，或自行完成指令微调。

**「社区讨论」** Hacker News 评论普遍肯定其“真正开源”的完整度。armcat 特别指出训练与数据准备代码及训练过程可公开观察；smayokart 则认为这类项目的实际影响往往有限，并质疑其是否主要为获取欧洲资金。TobiasJacob 则表示，欧洲追赶的信号可能比眼前结果更重要，并希望随后出现视觉模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/prelude">Prelude 9 B | OpenEuroLLM</a></li>
<li><a href="https://nitter.gq/OpenEuroLLM">OpenEuroLLM (@ OpenEuroLLM ) | teapawt</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#European AI`, `#training transparency`, `#Apache 2.0`, `#reproducibility`

---

<a id="item-tech-news-9"></a>
### [MiniMax-M4 开放权重多模态 MoE 模型](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax 推出了开放权重的 MiniMax-M4，并将其定位为原生多模态的混合专家（MoE）模型；目前尚无独立评测验证其能力或服务数据。社区评论引用的官方博客称，M4 可部署在华为 950DT 和 T-Head 的 Zhenwu M890 SuperNode 等国产芯片上；在 100 TPS 输出速度下，华为 950DT 上的吞吐量达到 NVIDIA GB300 上 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为 13%。这些对比数字来自厂商博客，尚待第三方复现；有评论者还提醒，MiniMax 前代模型可能过度拟合基准，实际表现需谨慎看待。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** 混合专家（MoE）模型在推理时每个 token 只经过部分专家：MiniMax-M4 总参数为 2.74 万亿，但每 token 仅激活约 660 亿参数，因此实际算力开销远小于同等规模的稠密模型，服务成本更多取决于显存容量与带宽。自回归解码阶段尤其受内存带宽约束，而华为升腾 950DT 的 HBM 带宽约 4 TB/s，约为 GB200 8 TB/s 的一半，这也是“用更少算力跑出更高吞吐”一类对比需要交代具体条件的原因。MiniMax-M4 同时是原生多模态模型，具备 100 万 token 的上下文窗口。

**「影响」** 对考虑采用国产芯片承载推理的团队，M4 的开放权重使自行部署和基准复现成为可能，但官方吞吐对比不能替代自有负载测试；选型时应先验证目标硬件上的实际吞吐和任务质量。

**「社区讨论」** 评论区一方面对华为芯片上的成本效率表示惊讶，认为这可能印证 NVIDIA 的竞争担忧；另一方面，一位用户称 M2、M3 曾明显过拟合基准，在真实编码任务中不如 Kimi K2.7/K3，提醒对 M4 的评测保持谨慎。另有用户报告通过 OpenRouter 测试不同推理档位，并指出未指定档位时会默认使用 Max。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://wccftech.com/deepseek-speeds-up-huaweis-ascend-950dt-by-2-75x-to-6800-tokens-sec-while-generating-40-of-nvidia-blackwells-hourly-revenue-with-only-17-of-its-flops/">DeepSeek Speeds Up Huawei Ascend 950 DT By 2.75x, Making It...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#mixture-of-experts`, `#multimodal AI`, `#Huawei chips`, `#model serving`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 首日支持 Qwen4-35B-A3B 的推理优化](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4-35B-A3B 是 Qwen4 系列首个开源模型：多模态 MoE，总参数 35B、激活 3B，原生 100 万 token 上下文，vLLM 在 Blackwell、Hopper、AMD MI350X/MI355X 与平头哥镇武 PPU 上首日支持。作者要解决两个难点：如何让单卡装下 1M 上下文，以及 3B 激活参数下被放大的每步固定开销。

**「方案」** 显存方面，40 层由 30 个 Gated DeltaNet 层（只保留固定大小状态）和 10 个 Qwen 稀疏注意力（QSA）层交替组成，只有 QSA 层需要 KV cache，且采用模型训练时就适配的 NVFP4（比 BF16 小 3.6 倍），因此 1M 上下文只需 8 GiB；若 40 层全用 BF16 全注意力则要 80 GiB。20B 参数的 N-gram 表改放在锁页主机内存，每个 token 只读取少量行，并在前一层计算时通过旁路流预取，使模型与完整上下文能放进一张 GPU。针对小模型开销，作者做了几处改动：第 2、3 个 MTP 草稿步的索引元数据改为在 GPU 上原地更新，两步因而合并为一次 CUDA graph 重放；采样核把每个 token 的词表切分到多个程序，让 top-k/top-p 掩码保持精确的同时用满 B300 的 148 个 SM；并用 PDL 让门控残差链与 DeltaNet 链上的依赖 kernel 提前加载权重并相互重叠。单张 B300、FP8 权重下，单请求达 514 tokens/s、P50 TPOT 1.91 ms、TTFT 46 ms，4 并发时每请求 336 tokens/s。RL 方面，开启 VLLM\_BATCH\_INVARIANT=1 后，10 步 DAPO 训练中 rollout 与 Megatron-LM 的 logprob 位级不一致为 0/682,536（关闭时为 97.8% 的 token 分歧），且在保留 NVFP4 KV、FP8 indexer、MTP-3、前缀缓存与 CUDA graph 的情况下达到标准 rollout 吞吐的 92.7%（单 GB200 为 6,322 tokens/s）。

**「启示」** 作者的结论是：激活参数降到 3B 时，瓶颈从矩阵计算转向 CPU 调度、kernel 启动与采样，而这些工程优化与批量不变的精确 kernel 一起，让位级一致的 RL 训练以约 7%–20% 的吞吐代价成为可默认开启的选项。

**标签**: `#vLLM`, `#Qwen4`, `#MoE inference`, `#NVFP4 KV cache`, `#batch-invariant RL`

---

<a id="item-tech-blog-2"></a>
### [AI 数学并非依赖暴力穷举](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月4日 00:00

**「背景」** 有一种常见看法认为，AI 的数学“创造力”靠暴力穷举——生成数百万个候选证明，再用 Lean 等非 AI 验证器筛选；作者反对这种解释，认为近期头条成果并非来自大规模证明搜索。

**「方案」** 他承认多数过程在实验室内部完成、公开证据有限且多为实验室说法与轶事，但现有材料更支持“模型先用自然语言像人一样发现证明，之后才用 Lean 形式化验证”。例如，OpenAI 八月成果是先找到证明并协助写成手稿，之后才形式化；十月则称 ETH 反例于 10 月 16 日在自然语言中发现、17 日形式化，局部平滑猜想也在隔日形式化。Kevin Buzzard 还转述，OpenAI 五月的 Unit Distance 反例并未用 Lean 形式化，形式化由另一组一周后完成；其同事 Akhil Mathew 用 Sol 得到反例后，才用 Fable 生成 Lean 形式化。Anthropic 的黎曼假设下界工作据称先非正式完成、再由 Claude 写成人类语言后形式化，公开子代理记录没有 Lean 代码却充满自然语言推理。作者也提到 AlphaProof 的形式化搜索和 Aristotle 的混合路径，但它们并非主流；他还指出 LLM 似乎尚未提出全新数学思想，只是组合已有思想，因此即便可称“暴力”，也不是能解释掉创造性的那种暴力。至于人们为何偏爱暴力穷举解释，他认为这有助于维持“AI 不可能有创造性洞见”的既有信念。

**「启示」** 作者的结论是，头条 AI 数学成果来自类人的自然语言证明发现，Lean 主要是事后验证，而非发现工具。把这类能力归因于暴力搜索会误导人们对 AI 推理的理解，尽管现有证据仍多为间接的实验室说法与轶事。

**标签**: `#AI mathematics`, `#Lean formalization`, `#LLM reasoning`, `#proof verification`, `#brute-force search`

---