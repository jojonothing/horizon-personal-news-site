---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 14 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [Asahi Linux 7.4 进展报告详解 Apple Silicon 逆向工程](#item-tech-news-1) ⭐️ 8.0/10
2. [dav1d 1.6.0“Concorde”发布，优化多线程解码唤醒](#item-tech-news-2) ⭐️ 7.0/10
3. [pleasant 公布 GPU JSON 解析算法，基准尚未公布](#item-tech-news-3) ⭐️ 7.0/10
4. [英伟达 AI 芯片占全球 EUV 产能升至 6%–9%](#item-tech-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 进展报告详解 Apple Silicon 逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 项目发布了 7.4 进展报告，介绍其围绕 Apple Silicon 持续进行的逆向工程和硬件支持工作；这是一份项目进展说明，而非新版本发布公告。报告内容涉及触控板与 Taptic Engine 的行为分析，以及音频采样率相关问题的处理，面向在 Apple Silicon 设备上运行 Linux 的开发者和用户。所给材料未包含报告正文，因此具体新增支持项、限制条件和可用性尚不能确认。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 项目会按内核版本发布进度报告，说明已上游化到主线内核的代码及下游支持进展。此前的 7.3 报告宣布 M3 Apple Silicon 机型进入正式支持（GA），并提交了首批 M4、M5 设备树；7.4 报告是这些工作后续进展的最新一期。

**「影响与兼容性」** 对打算在 Apple Silicon Mac 上安装或升级 Asahi Linux 的用户来说，硬件支持仍按机型和功能逐项推进：项目文档的 M4 系列（含 A18 Pro、M4、M4 Pro、M4 Max）功能支持表把若干条目列为“TBA”，说明 7.4 并未覆盖全部特性。评论区中也有 M1 Pro 用户表示，因 Touch ID 仍未支持而选择暂缓安装，因此动手前应先核对自己机型的支持表，而不是假定该版本已覆盖所需硬件。

**「社区讨论」** 多位评论者赞赏报告的技术深度，有人称其对 Apple 触控板和 Taptic Engine 波前干涉原理的拆解超出此前所见，也有人特别提到音频采样率部分所需的逆向工程知识。另有用户表示自己在 M1 Pro 上运行 NixOS 时更偏好 Asahi Linux，有人因 Touch ID 尚未支持而暂缓安装，还有人询问其他“在 ARM Mac 上运行 Linux”项目的现状，并质疑 Asahi 对较新硬件的支持与许可安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nextvector.rhasan.online/article/asahi-linux-7-3-progress-report-m3-general-availability-avd-macaudio">Asahi Linux Ships Linux 7 .3 Progress Report Promoting M3 Apple ...</a></li>
<li><a href="https://asahilinux.org/docs/platform/feature-support/m4/">M4 Series Feature Support (incl. A18 Pro) - Asahi Linux Documentation</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux`, `#Reverse Engineering`, `#Hardware Support`

---

<a id="item-tech-news-2"></a>
### [dav1d 1.6.0“Concorde”发布，优化多线程解码唤醒](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

开源 AV1 解码器 dav1d 发布 1.6.0 版（代号 Concorde），面向使用 dav1d 的多线程 AV1 解码场景，重点之一是线程调度改进。社区讨论中引述的说法称，在 1.5.5 中，线程领取任务后会唤醒另一个线程，而被唤醒线程经常获取锁检查队列，发现无任务后重新休眠。1.6.0 针对这类无效唤醒做了优化，讨论者将其与 PostgreSQL 19 之前 LISTEN/NOTIFY 的类似优化相类比。当前材料未包含发布说明正文，具体改动细节来自讨论中的引述。

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**「背景」** dav1d 是 VideoLAN 社区维护的 AV1 解码器，主打小巧、快速、可移植且注重正确性，1.6.0 是其“Concorde”系列的首个版本。上一版 1.5.5 已以汇编优化为主；据 Hacker News 上的讨论，1.6.0 的线程调度器重写在 1080p、64 线程条件下带来约 40% 的提升，社区评论则指出 1.5.5 中线程每次领取任务都会唤醒另一个线程，后者常因队列为空而重新休眠，造成大量空唤醒。

**「社区讨论」** 评论者 JoelJacobson 指出，这种线程反复被唤醒却无事可做的开销与 PostgreSQL 19 之前的 LISTEN/NOTIFY 问题同类，并将其视为 dav1d 此次优化的背景参照。另有评论者询问解码速度是否接近理论上限、是否计划支持 AV2，并希望更多流媒体平台采用 AV1、代码更多转向汇编实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jbkempf.com/blog/2026/dav1d-1.6.0/">dav 1 d 1 . 6 . 0 Concorde | Jean-Baptiste Kempf</a></li>
<li><a href="https://news.ycombinator.com/item?id=51071146">Dav 1 d 1 . 6 . 0 Concorde | Hacker News</a></li>

</ul>
</details>

**标签**: `#AV1`, `#dav1d`, `#video decoding`, `#multithreading`, `#open source`

---

<a id="item-tech-news-3"></a>
### [pleasant 公布 GPU JSON 解析算法，基准尚未公布](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

作者发布了一篇讲解 GPU 上 JSON 解析算法的技术文章，并指向其实现 \`pleasant\`。作者在讨论中表示，正于本地优化该解析器，希望在原始吞吐量和能效上超过 \`simdjson\`，并用 \`graph.profile\(\)\` 指导优化，但截至讨论时尚未提供与 \`simdjson\` 的对比基准。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「先前的 GPU JSON 解析工作」** 在 GPU 上解析 JSON 已有先例：2025 年发表于 ASPLOS 的 cuJSON 提出一种面向 GPU 的高并行 JSON 解析器，其评估称性能超过 simdjson、Pison 等高度优化的 CPU 解析器以及此前的 GPU 解析方案，代码已在 GitHub 公开。当前文章介绍的是另一套 GPU 解析算法及其实现。

**「影响」** 在包含主机—设备数据传输和不同文档规模的基准公布前，工程团队无法判断 GPU JSON 解析是否优于现有 CPU 方案。评估时应按实际批处理规模测量，并把传输开销计入，尤其要确认小文档是否被固定开销拖累。

**「社区讨论」** 有评论者询问这是否重复了已在 ASPLOS 发表论文的 cuJSON，也有评论者认为小文档不太可能从 GPU 获益，更值得观察大文件或批处理的门槛，并表示只有把结果留在 GPU 上才有意义。另一位评论者提到，StringZilla v6 候选版本已具备 NVIDIA、AMD 和 Apple GPU 后端，同时称赞文章对并行前缀和与状态机的讲解。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - AutomataLab/cuJSON: cuJSON: A Highly Parallel JSON Parser for GPUs · GitHub</li>
<li>cuJSON: A Highly Parallel JSON Parser for GPUs | Proceedings of the 31st ACM International Conference on Architectural Support for Programming Languages and Operating Systems, Volume 1</li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#Rust`, `#performance engineering`

---

<a id="item-tech-news-4"></a>
### [英伟达 AI 芯片占全球 EUV 产能升至 6%–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

据 Epoch AI 的一项数据洞察，英伟达 AI 芯片目前占用全球极紫外（EUV）光刻产能的 6%–9%，高于 2023 年的 1%。该数据将 AI 硬件需求与先进芯片制造产能直接联系起来，但现有材料未说明其统计口径、产能换算方式或时间范围。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外）光刻是制造先进制程逻辑芯片与高带宽内存（HBM）的关键工序；有评论指出，EUV 设备目前只能由一家荷兰厂商供应，产能由此成为先进算力供应链的硬约束。Epoch AI 以全球 EUV 产能为分母估算英伟达 AI 芯片的占用比例，正是为了衡量这类芯片对稀缺先进制程资源的拉动。

**「影响」** 对依赖先进制程的芯片设计公司和代工厂而言，EUV 产能已成为共享瓶颈：Epoch AI 估计 Nvidia AI 芯片已占用全球 EUV 产能的 6–9%，而 7nm 以下 AI 加速器（包括 Blackwell）都要使用 EUV，且 ASML 是唯一供应商、单台设备成本超过 3 亿美元并需多年交付。若 Nvidia 的份额继续上升，其他客户可用的先进制程窗口将被进一步压缩，扩产也只能等待新增 EUV 设备投产。

**「社区讨论」** 在 Hacker News 讨论中，有评论者将 EUV 产能集中于一家荷兰公司视为供应链脆弱点，并有人称约一半 EUV 产能用于 AI 数据中心所需的 HBM、从而加剧硬件获取的不对称；也有评论者追问其余产能的具体用途。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://workai.tv/2026/10/ai-infrastructure/not-nvidia-not-tsmc-this-equipment-maker-is-the-real-bottleneck-in-ai-chip-production/">Not Nvidia . Not TSMC. This Equipment Maker Is the Real Bottleneck ...</a></li>
<li><a href="https://news.crashbytes.com/analysis/meta-google-tpu-asml-euv-ai-chip-supply-chain-2026">Meta&#x27;s Multibillion-Dollar Google TPU Deal, ASML &#x27;s EUV Breakthrough...</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#AI hardware`, `#EUV lithography`, `#Nvidia`, `#supply chain`

---