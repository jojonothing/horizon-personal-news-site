---
layout: default
title: "Horizon Summary: 2026-11-30 (ZH)"
date: 2026-11-30
lang: zh
---

> 从 13 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [为什么我无法出售 1 欧元的邮箱](#item-tech-news-1) ⭐️ 7.0/10
2. [ExpressVPN 称近 20 亿凭据存于公开数据库](#item-tech-news-2) ⭐️ 7.0/10
3. [borland-reborn：从二进制重建 Borland DOS 编译器](#item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [为什么我无法出售 1 欧元的邮箱](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) ⭐️ 7.0/10

一篇第一人称文章的核心主张是：在欧盟以 1 欧元出售邮箱服务不可行，因为一旦被认定为“公开可用的电子通信服务提供商”，就会触发电信和网络安全合规义务，令低价、小规模运营难以成立。作者以 NIS2 等规则说明这一负担，但 Hacker News 评论者质疑其法律判断，指出邮箱可能只是博客的附属功能，且“公开可用”的定义并不明确。由于原文正文未提供，文章中具体的合规成本和注册步骤无法独立核验。

hackernews · amaccuish · 11月29日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=50690685)

**「监管背景」** NIS2 是欧盟的网络安全指令，在 NIS1 已覆盖能源、交通、医疗、金融、供水管理及数字基础设施的基础上，将规则扩展至提供公开电子通信服务的供应商等更多主体。相关法律分析指出，若电子邮件服务被归入“公开可用的电子通信服务”，规模较小本身并不自动使其提供商脱离 NIS2 的适用范围。

**「规模门槛带来的合规成本」** 对自建邮件服务的小型运营者来说，最直接的后果是合规义务会随着用户数跨过门槛而陡增：社区讨论指出，在德国用户数达到 1 万时，需按要求部署 SINA Box 以配合合法监控请求，低于该规模也必须按请求人工处理（tool-3-2）。在 ISP 层面，ICS 的合规指南称，合同用户达到 10 万的 IP 接入提供商除邮件监控接口外，还须支持 ETSI-ESB 流程（tool-3-1）。因此这类服务在扩张前，就要把监控接口、法律审查与设备采购成本算进定价，或主动把规模控制在这些门槛以下。

**「社区讨论」** 评论者一方面质疑作者的法律定性，认为邮箱可能只是博客的附属功能，“公开可用电子通信服务”的定义需要律师确认；另一方面，rmoriz 补充称德国 TKÜV 在达到 1 万个账户时要求购置 SINA Box，低于该门槛则需按请求人工配合监控。还有评论者以销售少量电子硬件仍需办理电子废弃物登记为例，认为这类合规负担对小规模经营者不划算。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://digital-strategy.ec.europa.eu/en/policies/nis2-directive">NIS2 Directive: securing network and information systems</a></li>
<li><a href="https://braindetox.kr/en/posts/eu_nis2_small_email_provider.html">NIS2 and Small Email Providers: What Articles 2 and 26 Say</a></li>
<li><a href="https://ic-services.io/de/ressourcen/blog/lawful-interception-ip-access-providers/">Lawful Interception for ISPs: IP Access Provider Guide | ICS</a></li>
<li><a href="https://news.ycombinator.com/item?id=7864479">FYI, in Germany if you provide more than 10000... | Hacker News</a></li>

</ul>
</details>

**标签**: `#EU regulation`, `#email hosting`, `#compliance`, `#indie development`, `#NIS2`

---

<a id="item-tech-news-2"></a>
### [ExpressVPN 称近 20 亿凭据存于公开数据库](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

ExpressVPN 的研究报告称，一个可公开访问的数据库包含近 20 亿条凭据；但现有材料未说明数据来源、暴露时间、涉及的服务，也未说明是否已通知受影响用户。由于来源是厂商研究而非独立技术分析，目前无法确认这是一次新的泄露，还是对既有泄露数据的汇总。社区讨论也集中在这一点，并要求补充可验证信息。

hackernews · basilgohar · 11月29日 17:26 · [社区讨论](https://news.ycombinator.com/item?id=50690043)

**「背景」** 此类事件需要区分“新入侵”与“旧泄露汇编”：前者意味着某个系统刚被攻破，后者则是把历史上多次泄露的账号密码聚合起来，风险主要体现在撞库。ExpressVPN 公布的研究由安全研究员 Jeremiah Fowler 完成，称该数据库无密码保护、无加密并包含约 8,471 个文件夹，但现有信息尚不足以判定它属于哪一种。

**「对复用密码与会话凭据用户的直接影响」** 这批评据的用户若在多个服务间复用同一密码，就可能被用于凭据填充攻击；安全研究者建议据此即更换重要账户的密码，并在 Have I Been Pwned 等平台核查自身记录是否被收录。据工具结果，该库不仅包含登录凭据，还含有来自信息窃取恶意软件的 cookie 和会话令牌，因此仅凭开启双因素认证未必能阻断利用——用户还需主动注销已登录会话，使被盗令牌失效。

**「社区讨论」** 有评论者追问该数据集能否或是否已被 Have I Been Pwned 收录，也有人怀疑它并非新泄露，而是旧泄露的汇总。另有评论者建议用 Syncthing 同步 KeePass 密码库，并贴出相关 Wired 与 UpGuard 报道作参照。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wccftech.com/massive-password-leak-exposes-nearly-2-billion-login-records-including-amazon-google-netflix-and-paypal-credentials-even-2fa-may-not-be-enough/">Massive Password Leak Exposes Nearly 2 Billion Login Records...</a></li>
<li><a href="https://www.howtogeek.com/2-billion-passwords-are-exposed-and-multiple-malware-strains-behind-the-leak/">2 billion passwords are exposed , and multiple malware strains are...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50690043">Nearly 2 B credentials exposed in a publicly accessible database</a></li>
<li><a href="https://fixstandards.com/two-billion-credentials-exposed-infostealer-database/">2 Billion Stolen Logins Left Open Online: What to Do</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data-breach`, `#credentials`, `#privacy`

---

<a id="item-tech-news-3"></a>
### [borland-reborn：从二进制重建 Borland DOS 编译器](https://github.com/abedegno/borland-reborn) ⭐️ 7.0/10

GitHub 上的 abedegno/borland-reborn 项目尝试以 Borland DOS 编译器自身的二进制文件为依据，重建这些编译器。该项目在 Hacker News 上引发讨论，关注点集中在逆向工程和软件保存的价值。现有材料没有说明重建覆盖了哪些编译器版本、完成度如何，也没有说明产物能否直接使用，因此其可用性尚未得到独立验证。

hackernews · frostbyte7 · 11月29日 12:51 · [社区讨论](https://news.ycombinator.com/item?id=50687448)

**「背景」** Turbo Pascal 是 Borland 出品的 Pascal 编译器与集成开发环境，最初由 Anders Hejlsberg 开发，覆盖 CP/M、CP/M-86 和 MS-DOS 平台，并以编译速度极快著称；面向 DOS 的最后一个版本 Turbo Pascal 7.0 于 1992 年发布。这些早期工具链没有公开的带注释源码，社区此前多依靠反汇编（如 Turbo Pascal 3.01A 与 CP/M 版 Turbo Pascal 3）乃至泄露的 TURBO.EXE 来研究其内部实现，而本项目选择从编译器自身的二进制文件出发进行重建。

**「对逆向与反编译工作的实际价值」** 对需要反编译 DOS 时代 Borland 编译器产物的研究者来说，这份重建源码提供了可直接对照的编译前端实现：据项目说明，恢复出的 C 与汇编代码配合原版 Borland 工具链可逐字节重建出原始可执行文件，其中 Borland C++ 2.0 的编译器与预处理器源码是从 1991 年的 MS-DOS 可执行文件中还原的。需要注意的是，逐字节一致的前提是拥有当年那套原始工具链，且这是从二进制反推的重建源码，而非 Borland 官方原始代码，因此其完整度与可维护性仍需自行核验。

**「社区讨论」** 评论者补充了 Turbo Pascal 3.01A（DOS）、Turbo Pascal 3（CP/M Z80）以及 TP6 的 TURBO.EXE 等反汇编资源，并认为这类重建源码有助于反编译由这些编译器生成的二进制文件。另一位评论者则追问其实际用途，认为它相较原始反编译输出的提升有限；这些都属于评论者观点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Turbo_Pascal">Turbo Pascal - Wikipedia</a></li>
<li><a href="https://dosdays.co.uk/topics/Software/borland_turbo_pascal.php">DOS Days - Borland Turbo Pascal</a></li>
<li><a href="https://github.com/abedegno/borland-reborn">GitHub - abedegno / borland - reborn : Borland &#x27;s DOS compilers ...</a></li>
<li><a href="https://www.opennet.ru/opennews/art.shtml?num=66695">Проект borland - reborn воссоздал исходный код компилятора...</a></li>

</ul>
</details>

**标签**: `#reverse engineering`, `#compilers`, `#DOS`, `#retrocomputing`, `#software preservation`

---