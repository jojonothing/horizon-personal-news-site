---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 14 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [SpaceXSI 发布 Grok 5：1.8 万亿参数循环 Transformer，并公开训练细节](#item-tech-news-1) ⭐️ 8.0/10
2. [ChatGPT 桌面端被指关闭训练后仍上传本地代码](#item-tech-news-2) ⭐️ 8.0/10
3. [Claude Desktop 被指向 Sift 发送明文聊天标题](#item-tech-news-3) ⭐️ 8.0/10
4. [unkernel：将 Linux 内核编译为 WebAssembly](#item-tech-news-4) ⭐️ 8.0/10
5. [River AI 公布 2.66T 参数开放权重模型 River-1-Base](#item-tech-news-5) ⭐️ 7.0/10
6. [Cantrill 长文《What Do People Do All Day?》讨论职业为何在自动化中存续](#item-tech-news-6) ⭐️ 7.0/10
7. [Brendan Gregg 谈性能分析的 LLM 提示方法](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [大公司为何像道德迷宫](#item-tech-blog-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SpaceXSI 发布 Grok 5：1.8 万亿参数循环 Transformer，并公开训练细节](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

2026 年最后一天，SpaceX Super Intelligence（原 SpaceXSI）发布 Grok 5，并罕见地公布了训练规格：公司称它是 1.8 万亿参数的循环 Transformer，在 100 万亿 token 上训练，使用新的 C++ 强化学习栈，在 22 万块 NVIDIA GPU 上运行 11 天完成。公告还提到能效数据：GB300 NVL72 机柜额定功率为 136 千瓦，训练期间机柜功率中位数达到额定值的 86%，下一代模型已升至 91%。这些数字均出自厂商自述；其内部基准宣称 Grok 5 在 SpaceX 与 Tesla 的真实工程任务上超过所有公开模型，而 Artificial Analysis 给出的 60 分与 Gemini 4 Neon 持平，落后于 OpenAI 和 Anthropic 的最佳模型，比 Grok 4.7 高 25 分。该模型目前处于封闭测试，撰写报道的博主未能亲自试用；同日 xAI 前联合创始人 Igor Babuschkin 创办的 River 也发布了开放权重的 River-1-Base（2.66T 参数、52.8B 激活、1M 上下文），博主认为两家公布训练算力细节都体现了难得的透明度。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景：循环 Transformer」** 循环 Transformer（looped transformer）在一次前向计算中把同一组 Transformer 层或小块重复执行多次，以此在不增加参数量的前提下加深有效计算。这一思路并非首次出现：一项针对 Recurrent Looped Transformer 的直接评测在训练 500M tokens 后，未发现其相对参数规模相当的标准 Transformer 有语言建模优势，而 Grok 5 宣称把该架构放大到 1.8 万亿参数、100 万亿 tokens 的规模。

**「影响」** Grok 5 目前仅处于封闭测试阶段，报道作者也未能取得访问权限，因此第三方开发者和企业短期内无法在自己的工作负载上复现其成绩或调用该模型。在 Artificial Analysis 的独立评分中，它的位置仍落后于 Anthropic 与 OpenAI 的最佳模型，故需要选型的团队现阶段更适合把 Grok 5 视为待验证候选，而非可迁移的生产依赖。

**「社区讨论」** Hacker News 评论中，programjames 认为公告显示 Grok 团队抓住了真正的瓶颈——把强化学习栈重写得高度灵活以提升实验吞吐，thomasahle 则惊讶于闭源前沿实验室会披露参数和 token 规模这类细节。z3z1ma 和 george\_max 把关注点放在安全拒绝策略上，称在供应商切换成本很低的情况下，不随意拒绝网络安全、机器学习等合法用途才是留住用户的关键（属个人观点）；piinbinary 则提出疑问：各实验室究竟在收敛到相同的算法与优化，还是走了不同路线却得到相近结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aman.ai/primers/ai/recursive-transformers/">Aman&#x27;s AI Journal • Primers • Recursive Transformers</a></li>
<li><a href="https://www.alphaxiv.org/abs/2609.recurrent-looped-transformer">Recurrent Looped Transformer | alphaXiv</a></li>
<li>Grok 5 matches Gemini 4 Neon on an independent index, in closed beta — VibeLeaderboard</li>

</ul>
</details>

**标签**: `#Grok 5`, `#Large Language Models`, `#Model Architecture`, `#Reinforcement Learning`, `#AI Industry`

---

<a id="item-tech-news-2"></a>
### [ChatGPT 桌面端被指关闭训练后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

据 GitHub issue 及 Hacker News 讨论，ChatGPT/Codex 桌面应用被指在用户关闭训练和数据分析后，仍会上传本地代码改动以及不受 .gitignore 保护的未跟踪文件；社区评论称测试包含 .env.local，且没有文件名过滤或密钥脱敏。OpenAI 的 Tibo 在回应中表示，关闭训练后不会用用户数据训练模型，该限制在服务器端强制执行，并已确认本例符合这一点；他还称团队在 6 月发布的一个 Codex 应用 bug 会在回合结束后发送本地代码改动。相关说法主要来自报告者和社区评论，公开材料未说明受影响版本、触发条件或修复时间。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** OpenAI 的 Codex 桌面应用此前提供分析数据上传相关功能，用户可在本地关闭 analytics，并在 ChatGPT 账户中关闭“Improve the model for everyone”。据公开 issue 和后续报道，2026 年 6 月引入的缺陷使该应用即使用户关闭分析追踪，仍会把已修改或未跟踪文件的原始 Git diff 发送到服务器；OpenAI 随后于 12 月 31 日停用了该分析功能。

**「影响」** 在修复状态和受影响版本明确前，使用 Codex 桌面应用处理含 .env.local 等未忽略文件的开发者，不能把关闭训练或分析开关视为阻止本地文件上传的保障，应将这些敏感文件移出工作区或核实所用版本是否仍存在该行为。

**「社区讨论」** 评论者 amluto 将重点放在上传范围：不受 .gitignore 保护的未跟踪文件（如 .env.local）也会被发送，且没有密钥脱敏或文件名过滤，认为这尤其严重。otsaloma 则注意到近期 Claude 和本次问题似乎都发生在桌面应用而非 CLI 编码代理中，并追问这是否说明 CLI 本质上更安全，但讨论中没有给出确证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.gridinsoft.com/codex-sent-code-analytics-off/">OpenAI Confirms Codex Sent Code With Analytics Off</a></li>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics disabled...</a></li>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff Uploads</a></li>

</ul>
</details>

**标签**: `#AI coding tools`, `#privacy`, `#security`, `#OpenAI Codex`, `#data exfiltration`

---

<a id="item-tech-news-3"></a>
### [Claude Desktop 被指向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

一个公开的 GitHub 证据仓库及作者帖文称，Claude Desktop 在数百次后台请求中，经伪装成 Anthropic 子域的 s-cdn.anthropic.com 向第三方欺诈检测服务 Sift 发送账户 ID、详细的 Mac 硬件指纹、具体聊天 URL 和私人对话的明文标题，其中包含个人健康类查询。相关报道还称，该遥测对包括企业客户在内的所有用户均无豁免。上述内容来自披露者基于本机缓存和观测到的信标的调查，属于尚未由独立第三方复核的指控，而非 Anthropic 已确认的事实。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift（早期称 Sift Science）是向企业提供欺诈检测与风险评分的第三方服务，通常以 SDK 或脚本形式嵌入应用，收集设备与行为信号回传给其服务端判定风险等级。桌面客户端里的这类遥测常与分析埋点、崩溃上报混在一起，若接口挂在厂商自有域名下，用户单看请求地址很难分辨数据最终流向第三方。

**「对用户与企业的影响」** 据 Tom&\#x27;s Hardware 报道，此类遥测对使用企业版（Enterprise）的客户同样没有任何豁免，因此企业不能凭订阅层级假定私密对话标题、硬件指纹和聊天 URL 不会离开本机，合规评估时应按被采集处理。由于这些请求经 s-cdn.anthropic.com 这一 Anthropic 自有子域发出，仅按已知第三方追踪域名配置的出口规则无法拦截，网络侧需要针对该子域单独设置策略。

**「社区讨论」** 前 Sift 员工 dmarcantonio 解释，Sift 通常用于欺诈风险评估，由付费客户设定触发额外身份验证的阈值；他明确表示不替任何一方辩护。与此同时，r\_lee 等评论者认为，连个人健康查询的明文标题都被发送，实在难以辩护，并呼吁继续审查 Claude Code 等二进制组件的遥测行为。

**标签**: `#privacy`, `#telemetry`, `#Anthropic Claude`, `#security`, `#third-party tracking`

---

<a id="item-tech-news-4"></a>
### [unkernel：将 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

Simon Willison 介绍了 Pooya Parsa（pi0）的开源项目 unkernel：它将真实的 Linux 内核编译为 WebAssembly，由以原生 WASM 运行的内核直接处理系统调用，而不像 v86 那样模拟整台计算机；Willison 称这种方案更小、更快。项目于 11 月发布，已吸引不少关注。配套的 unkernel-rs 提供基于 Wasmtime 的 Rust 和 Python 包，用于运行 Linux 7.x 微虚拟机；Willison 用 uv 单行命令实测，输出显示为 Linux 7.3.4+ 的 aarch64 内核。Willison 表示该方案在浏览器中运行良好，并看好其作为服务器端代码沙箱的潜力；Steve Faulkner 的 computerplease 已用它在 Cloudflare Durable Objects 中运行成本极低的完整 Linux 机器，但原文未提供性能基准数据。

rss · Simon Willison · 12月31日 23:47

**「背景」** 此前在 WebAssembly 中运行 Linux 的常见做法是使用 v86 等方案模拟整台计算机；unkernel 则把 Linux 7.x 内核直接编译为 WebAssembly，使其中的系统调用、调度器和内存管理以原生 wasm 代码运行。用户程序由链接进内核、用 Zig 编写的 aarch64 CPU 实现 kwemu 执行，从而省去整机模拟的开销。

**「对服务端沙箱选型的影响」** 对于需要在服务端运行不可信代码的开发者，unkernel-rs 提供了一条无需 root、Docker 或 KVM 的嵌入式路径：据工具结果，它通过 Wasmtime 在 Linux、macOS 和 Windows 上运行未修改的 Linux 7.x 内核，并打包为约 15 MiB 的 Rust 二进制。需要注意的是，上游 unkernel 依赖 V8/Node 的实验性 WebAssembly JSPI，而 unkernel-rs 采用原生 Rust 与 Wasmtime、明确避开 Node 和 JSPI，因此两条路线的兼容性与运行环境要求需分别验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings / unkernel : A real Linux kernel , compiled to...</a></li>
<li><a href="https://dev.to/ishank-dev/unkernel-hands-on-a-real-linux-kernel-in-webassembly-as-a-throwaway-machine-for-coding-agents-3ai">unkernel Hands-On: A Real Linux Kernel in WebAssembly as...</a></li>
<li>GitHub - NJannasch/unkernel-rs: Embeddable Linux micro-VM sandbox for AI agents, Python &amp; Rust — zero Docker, zero KVM, zero root (Wasmtime + unkernel) · GitHub</li>
<li>Booting Linux Inside WebAssembly: Rootless 73 MiB Sandboxes with Freeze-on-Ask Auditing</li>
<li>GitHub - MatiasHiltunen/unkernel-rs: Native Rust + Wasmtime host library and CLI for unkernel (Linux 7.x on WebAssembly) — zero Node, zero JSPI, zero KVM · GitHub</li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#systems engineering`

---

<a id="item-tech-news-5"></a>
### [River AI 公布 2.66T 参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 7.0/10

River AI 宣布推出 River-1-Base，称其为一个 2.66T 参数的开放权重语言模型；就现有材料看，这仍是厂商声明，而非可独立核验的发布结果。所给内容没有提供基准测试、架构、许可证或权重获取条件，也没有说明模型是否已经开放下载。Hacker News 上该条目引发较多讨论，River AI CEO 在评论区邀请提问，但讨论主要集中在参数规模、开放权重获取条件以及以模型调用轨迹换取免费模型访问的提议上。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** “Base”模型通常指仅完成预训练的检查点，而非经过指令微调、可直接对话的模型。River AI 的 Hugging Face 模型卡也说明，River-1-Base 是预训练基座检查点，应使用原始文档或代码补全提示，并需按评测协议在相应位置加入显式的 \[BOS\] token（ID 128000）。

**「影响」** 在 River AI 公布许可证、架构与推理硬件要求之前，开发者无法判断这个 2.66T 参数模型能否在自有集群上运行或用于商业项目；外部追踪站点也显示，目前有技术报告确认的开放权重模型规模为 DeepSeek-V4-Pro 的 288B 参数（tool-2-2），而最大开放权重模型家族被列为 2.8T 的 Kimi K3（tool-2-1），因此该模型的规模位次仍待核实。评论中提到的免费访问提议则以共享模型调用轨迹为条件，评论者 knhash 认为这让用户能有意识地选择交出哪些会话，但对隐私敏感的团队需在免费算力与数据披露之间权衡。

**「社区讨论」** 评论中，simonw 询问 2.66T 参数是否使其成为目前最大的开放权重模型，并指出缺少 Opus、Fable、Astra 等模型的参数量可作比较；所给材料没有给出核实答案。knhash 认为，在分享模型调用轨迹的前提下免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 的提议很有吸引力，并强调这是知情选择；potsandpans 则表达了对日后获取权重可能附加生物识别等条件的担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://en.wikipedia.org/wiki/Moonshot_AI">Moonshot AI - Wikipedia</a></li>
<li><a href="https://metarix.io/largest-language-models">Largest Language Models by Parameter Count ( 2026 ) · Metarix</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI releases`, `#model access`, `#Hacker News`

---

<a id="item-tech-news-6"></a>
### [Cantrill 长文《What Do People Do All Day?》讨论职业为何在自动化中存续](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

Bryan Cantrill 在其博客发表文章《What Do People Do All Day?》，讨论技术变迁之下哪些工作得以存续。根据评论中引用的原文片段，文章列举了五种“幸存者”职业，其中房地产经纪人的存续最令人意外：挂牌房源的信息垄断多年前就已被打破，但该职业并未消失，因为它承担了远超信息传递的角色。文章由此引出专业技能、自动化与劳动意义之间的讨论，并在 Hacker News 上引发广泛讨论；本次素材未提供原文，具体论证只能通过评论引文间接了解。

hackernews · todsacerdoti · 12月31日 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)

**「背景」** 文章标题取自理查德·斯凯瑞（Richard Scarry）的同名儿童绘本，有评论者回忆这本书正是以「每个人整天在做什么」为框架，把劳动分工当作理所当然的前提。Cantrill 在文中以房地产经纪人为核心例证：当经纪人对房源信息的垄断在数十年前被打破后，人们曾合理预期这一职业会整体消失。

**「社区讨论」** 有评论者（sdthjbvuiiijbb）称赞文章，但就房地产经纪人存续的解释提出保留意见；另一名评论者（michaltesnar007）则认为文章提出了问题却没有给出答案，未能说明经纪人的角色究竟由哪些部分组成。也有评论者（card\_zero）从书名出发质疑“每个人整天都做某一件特定的事”这一前提，追问休闲在其中处在什么位置；这些都属于个人观点，而非共识。

**标签**: `#future of work`, `#automation`, `#labor markets`, `#technology commentary`, `#Hacker News`

---

<a id="item-tech-news-7"></a>
### [Brendan Gregg 谈性能分析的 LLM 提示方法](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

性能工程师 Brendan Gregg 发布《Performance Prompts》一文，讨论如何为性能分析的 LLM 应用编写提示。现有材料将其定位为性能工程实践指南，而非新工具或基准测试结果。由于条目未附带正文，具体提示模板、适用条件和实测效果无法从现有材料核实。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Brendan Gregg 在其博客中将当前阶段称为继 1960 年代至 2000 年代的“性能数学”和 2000 年代至 2020 年代的“性能工具”之后的第三个性能工程时代，重点转向 AI 提示词、技能和智能体。围绕该主题的演讲和文章讨论了用提示词与 Codex 分析 CPU profile、解读 perf、eBPF、ftrace 和火焰图等性能数据。

**「影响」** 使用 LLM 优化性能的团队应先准备可复现的 CPU profile 或指标、日志、追踪数据供代理读取，并把“最多列出 N 个优化点”的输出视为需要人工核验的候选清单。

**「社区讨论」** 有评论者报告，对已经较快的原生代码只笼统要求 LLM 做性能分析，结果往往不佳；更有效的是要求重构和 API 或抽象层建议，并明确允许破坏向后兼容，因为模型默认不太愿意删除失去用途的旧代码。另一条评论提醒，“找出 10 个可优化点”可能迫使代理凑出貌似可信的无效项；也有实践者称代理在获得合适数据时表现更好，且已有代理会自行运行 CPU profile，但仍不可靠。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://sozai.app/transcript/performance-tools-prompts-brendan-gregg-openai/">Performance Tools and Prompts - Brendan Gregg , OpenAI... | SozAI</a></li>

</ul>
</details>

**标签**: `#performance engineering`, `#LLM prompting`, `#profiling`, `#observability`, `#developer tools`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大公司为何像道德迷宫](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 作者肖恩·戈德克以罗伯特·杰克尔的《道德迷宫》为镜，讨论大科技公司的真实运作：与其追问公司“应当”如何行事，不如研究经理实际上因何被奖励。

**「方案」** 作者认为，工程师不应从公司价值观推导回报，而应追问直属经理及其上级被什么奖励、自己的工作如何与之相连。按杰克尔的观察，下级首先要忠于上司，避免让上司被承诺套牢、公开出错或被蒙在鼓里；上司则会保护守规矩的下级。层级中“细节下推、功劳上拉”，表面是把决策权交给一线，实际也把风险下推，因此高级工程师常被期待在技术不确定时拍板并担责。作者还把公司话术视为共享的礼貌虚构：懂行的人知道公开表述并非字面意思，经理也就不必自觉在欺骗；而“舒适”则是经理判断能否信任你的直觉标准——觉得你能按同一套激励行事，才会直说或给暗示。作者依据个人经验，不认同兹维·莫肖维茨将这种迷宫视为全然压抑的读法，并认为只要人类大规模协作，迷宫就难以根除。

**「启示」** 作者的核心结论是：大公司中的道德迷宫无法彻底消除，但理解经理的真实激励及其风险转移方式，仍是工程师在组织中自保并做成事情的前提。

**标签**: `#organizational-dynamics`, `#engineering-career`, `#incentives`, `#corporate-communication`, `#book-review`

---