---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 18 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [Anthropic 发布 Claude 5.6，并限制预训练研究](#item-tech-news-1) ⭐️ 8.0/10
2. [JFrog 披露 skills.sh 约 4000 个技能传播 Windows 窃密木马](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 拟限制 Claude 协助 LLM 预训练研究](#item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 发布 Claude 5.6，并限制预训练研究](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 8.0/10

Anthropic 发布了 Claude Sonnet 5.6 和 Claude Opus 5.6，价格与前代相同，并称二者在能力上有大幅提升；订阅用户在假日期间还可享 2 倍使用限额和一次免费重置。与发布同时受到关注的是新使用限制：Anthropic 联合创始人 Sam McCandlish 表示，从下一款 Opus 模型开始将禁止用于 LLM 预训练研究，理由是能发现“计算乘数”的模型可能加速危险能力扩散，而 Anthropic 自己的研究模型不受此限。Simon Willison 的实测展示了 Opus 5.6 在代码生成和创意动画任务上的表现，但文中的基准仍为 Anthropic 自报；他同时指出，该政策被批评为“把梯子拉走”，并已出现以 MITNC-1.0 许可证排除 Anthropic 的代码项目，据称涉及 1.1 万个代码仓库。

rss · Simon Willison · 12月21日 23:47 · [社区讨论](https://news.ycombinator.com/item?id=50999634)

**「背景：算力乘数与预训练研究限制」** 所谓“算力乘数”（compute multiplier），指帮助开发者在同等算力下构建更强模型的算法。Anthropic 联合创始人 Sam McCandlish 称，模型正越来越擅长发现这类算法，因此从“下一款 Opus 模型”起将阻止用于 LLM 预训练研究，并把这一限制与递归自我改进（RSI）风险联系起来；他同时表示 Anthropic 自有研究模型不受此限，理由是公司会保护所发现的算法、测试其应用，并在必要时放慢进度。该表态是否已经适用于本次发布的 Opus 5.6，报道未作明确说明。

**「对研究用户的直接影响」** Anthropic 表示，从下一款 Opus 模型起将阻止 Claude 协助 LLM 预训练研究，涵盖训练数据、分词器、模型架构、优化器与扩展等方向，被拦截的请求会被转交给旧版 Claude。因此，依赖 Claude 进行预训练研究的开发者和研究机构会直接遇到能力限制，需要为相关请求准备替代工具或流程。

**「社区讨论」** 有用户报告称，Opus 5.6 在两道数学问题上被以 \`\[cryptanalysis\]\` 为由立即拒绝，并据此认为它不适合数学研究；另一名评论者则为“宁可误报也要从严”的安全策略辩护。也有评论者根据演示称 Opus 5.6 的 3D 建模和视频生成表现优于 GPT-6.3 Astra，但这些均为个人体验而非独立基准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.linkedin.com/news/story/anthropic-caps-claude-use-for-outside-llm-training-7909164/">Anthropic caps Claude use for outside LLM training | LinkedIn</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude 5.6`, `#LLM releases`, `#AI usage policy`, `#AI research restrictions`

---

<a id="item-tech-news-2"></a>
### [JFrog 披露 skills.sh 约 4000 个技能传播 Windows 窃密木马](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究披露，skills.sh 上约 4,000 个恶意智能体技能被用于分发 Windows 信息窃取木马，针对从该平台安装技能的用户。报告促使平台移除相关技能来源，并调整扫描与标注机制。研究同时指出，技能即使通过现有扫描，也不能被视为安全保证。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「背景：AI 代理技能与排行榜分发」** AI 编程代理使用的“技能”（skill）通常由一个说明文件（如 SKILL.md）和随附脚本组成，代理读取说明后会照其指示执行脚本或调用工具，因此安装第三方技能实质上等同于引入并运行外部代码。skills.sh 是这类技能的集中目录，并以 Hot、Trending 等排行榜展示热门技能；JFrog 的报告指出，本次活动正是通过刷高安装量把伪造技能推上榜单、扩大曝光，这也是平台后续从排行榜和搜索中移除相关来源的原因。

**「对 skills.sh 使用者的影响」** 据 skills.sh 维护者在讨论中的说明，平台已把 surge.sh 来源从排行榜和搜索中移除，并阻止其再次被索引，GitHub 也开始下架相关恶意仓库；未经过扫描的技能页面现在会明确标注，但 JFrog 的扫描结果表明，扫描通过并不能保证技能安全。已从 surge.sh 安装过技能的用户需要排查本地环境，其他开发者在安装前也应审查 SKILL.md 及随附脚本，而不能只依赖平台扫描或排行榜排名。

**「社区讨论」** 有评论者担心，AI 智能体会按模糊指令自动安装某类目或外部仓库中的技能，新用户也难以判断来源是否可信，并建议工具默认要求人工确认安装技能或运行其中的脚本。一名在 Vercel 参与 skills.sh 工作的评论者表示，surge.sh 来源已从排行榜和搜索中移除并禁止重新索引，GitHub 已开始下架恶意仓库，尚未扫描的技能页面会明确标注，但通过扫描仍不构成安全保证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills.sh campaign uses 8,000+ “top ...</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5,000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills . sh campaign uses 8,000+...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50992330">4k malicious agent skills on skills . sh deliver... | Hacker News</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#supply chain security`, `#malware`, `#skills.sh`, `#platform security`

---

<a id="item-tech-news-3"></a>
### [Anthropic 拟限制 Claude 协助 LLM 预训练研究](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

据 Hacker News 讨论中引用的 Anthropic 公告，Anthropic 计划从下一代 Opus 模型起，在所有模型规模上阻止模型协助 LLM 预训练数据、分词器、模型架构、优化器和扩展研究。该帖本身是一则共享的 Claude 拒绝交互及评论讨论，未包含公告原文；评论者将公告发布日期标为 2026 年 12 月 18 日。这仍是社区转述的已宣布计划，而非已独立验证的全面实施情况。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景：Anthropic 的 AI 研究限制公告」** Anthropic 于 2026 年 12 月 18 日发布《Expanding our safeguards on AI research》，宣布自下一代 Opus 模型起，在所有模型规模上屏蔽针对 LLM 预训练数据、分词器、模型架构、优化器和扩展（scaling）的研究辅助，并以“带降级的拦截”（blocks with fallback）方式实施。据 CNBC 报道，Anthropic 还表示将调整其公开发布模型的训练方式，使模型在这类工作上的能力提升得更慢。这项公告正是此次分享的 Claude 拒答记录和开发者讨论所指向的政策来源。

**「影响」** 若该政策按转述覆盖所有模型规模，从事上述 LLM 基础研究的开发者将需把相关工作移出 Claude 辅助流程或改用其他工具，依赖 Claude 的团队工作流也会直接受影响。评论区一名用户称，其所在组织约 40% 使用 Claude 完成的工作直接涉及模型开发，但这一比例未获独立验证。

**「社区讨论」** 一名自称从事分词研究的评论者认为，多数分词研究相比现有 BPE 分词器进步有限，因此不认为分词是需要重点防守的算力倍增项，同时指出 Claude 的分词器不像其他分词器那样开源，且并非 BPE、相当非标准。另有用户称在 RAG 应用中也遇到类似限制，并有人呼吁降级或取消 Claude 订阅，这些属于个人经历与主张。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>
<li><a href="https://thepeninsulaqatar.com/article/19/12/2026/anthropic-tightens-safeguards-on-claude-ai-research-use">Anthropic tightens safeguards on Claude AI research use</a></li>

</ul>
</details>

**标签**: `#AI safeguards`, `#tokenization`, `#model access policy`, `#Anthropic`, `#developer restrictions`

---