---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 17 条重要资讯。

---

**科技新闻**
1. [Linux 手册页项目因缺乏资金停止维护](#item-tech-news-1) ⭐️ 9.0/10
2. [OpenSSH 10.7 发布，引入后量子密码学准备与大量修复](#item-tech-news-2) ⭐️ 9.0/10
3. [Ansible 官方注册中心 Ansible Galaxy 遭重大安全漏洞入侵](#item-tech-news-3) ⭐️ 9.0/10
4. [SpaceX Starlink 用户终端安全漏洞破解与修复](#item-tech-news-4) ⭐️ 8.0/10
5. [中国首部人工智能法草案提请全国人大常委会初次审议](#item-tech-news-5) ⭐️ 8.0/10
6. [Cacti 存在严重漏洞，特定 Nginx 配置下可免登录创建管理员](#item-tech-news-6) ⭐️ 8.0/10
7. [OpenAI 推出在 iPhone 上直接构建并预览 iOS 应用功能](#item-tech-news-7) ⭐️ 8.0/10
8. [摩尔线程发布夸娥 3.0 十万卡智算集群支持超大规模 AI 训练](#item-tech-news-8) ⭐️ 8.0/10
9. [用户对 Claude 的隐私与政策争议引发转向本地 AI 的讨论](#item-tech-news-9) ⭐️ 7.0/10
10. [检查 Claude Desktop 的隐藏设备检查是否在你的电脑上运行过](#item-tech-news-10) ⭐️ 7.0/10
11. [使用 Three.js 实现的网页端黏土动画创作工具](#item-tech-news-11) ⭐️ 7.0/10
12. [历经 38 年搜寻，莫里斯蠕虫的原始源代码终获恢复](#item-tech-news-12) ⭐️ 7.0/10
13. [宇树开源 Dex5-S 灵巧手转笔和视觉遥操作技能](#item-tech-news-13) ⭐️ 7.0/10

**科技博客**
1. [vime v0.4.0 提升多硬件平台大模型强化学习训练性能与可靠性](#item-tech-blog-1) ⭐️ 9.0/10

**财经新闻**
1. [2026 年全球市场回顾](#item-finance-news-1) ⭐️ 8.0/10
2. [特朗普称美联储为“最危险敌人”并要求降息](#item-finance-news-2) ⭐️ 8.0/10
3. [美国国防部将长鑫存储移出黑名单](#item-finance-news-3) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux 手册页项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 9.0/10

核心的 Linux man-pages（手册页）项目因缺乏资金支持而宣布停止维护。该项目的停摆引发了技术社区对底层文档维护现状以及开源资助机制的广泛讨论。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 是类 Unix 操作系统中不可或缺的官方软件文档形式，为系统调用、库函数和核心工具提供了权威的参考手册。

**「社区讨论」** 社区成员对核心维护者的离去和项目的停止维护感到惋惜，并讨论了技术文档编写在行业中的生存现状。部分评论者指出企业裁员和 AI 对技术写作角色的冲击加剧了这一困境，但也有人认为 AI 生成文档仍需大量人工纠错和引导。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>

</ul>
</details>

**标签**: `#linux`, `#open source`, `#documentation`, `#operating systems`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 发布，引入后量子密码学准备与大量修复](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 已正式发布，在两个半月内提交了超过 2025 年全年的代码变更量，包含大量错误修复和部分具安全影响的修正。该版本标志着项目针对经典密码学的不确定性迈出了应对后量子密码威胁的初期步伐。官方发布说明指出，此次更新包含了前所未有的修复规模。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是 SSH 协议 2.0 的完整实现，广泛用于安全远程登录和文件传输。近期该项目收到了大量安全漏洞报告，其中许多是由人工智能模型发现或在 AI 辅助下产生的。

**「社区讨论」** 社区讨论中，用户对 OpenSSH 终于剥离压缩功能表示欢迎，认为这改善了职责分离并消除了潜在的密码学隐患。同时，也有讨论关注后量子密码学的预览进展以及密钥算法调整带来的相关运维考量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/releasenotes.html">OpenSSH: Release Notes</a></li>

</ul>
</details>

**标签**: `#openssh`, `#security`, `#cryptography`, `#systems`

---

<a id="item-tech-news-3"></a>
### [Ansible 官方注册中心 Ansible Galaxy 遭重大安全漏洞入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 9.0/10

Ansible 的官方注册中心 Ansible Galaxy 遭到了重大安全漏洞入侵，直接影响了软件供应链的安全。攻击发生于 12 月 7 日，任何自该日起直接或通过镜像/缓存下载集合的组织，都需要核实所下载内容的完整性。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 集合（collections）的官方免费社区站点与注册中心。研究人员发现，攻击者利用零日漏洞入侵了 Ansible Galaxy 的生产基础设施，导致社区领导层启动了应急响应程序。

**「影响」** 自 12 月 7 日以来下载过 Ansible 集合的组织面临供应链风险，必须对其系统中的安装版本、来源及完整性进行检查。

**「社区讨论」** 社区讨论指出包管理器存储库目前面临极高的风险，并分享了在 Ansible 论坛上排查系统已安装集合及其来源的方法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>

</ul>
</details>

**标签**: `#security`, `#ansible`, `#supply-chain`, `#infrastructure`

---

<a id="item-tech-news-4"></a>
### [SpaceX Starlink 用户终端安全漏洞破解与修复](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

一项技术演示详细介绍了对 SpaceX Starlink 用户终端硬件及软件的安全漏洞分析与破解过程。研究人员发现漏洞后通知了厂商，SpaceX 在同一天内修复了 TFTP 守护进程等问题，并支付了 10 万美元赏金。随后，该公司邀请研究人员前往 Redmond，通过引入 PAC、MDWE 和 seccomp 等技术进一步加固了整个软件栈。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 卫星互联网用户终端作为高度集成的嵌入式设备，通常包含复杂的网络通信协议栈和固件系统。针对此类硬件的安全审计往往涉及底层固件提取、接口逆向以及对引导和网络服务的漏洞挖掘。

**「影响」** 此次事件促使 SpaceX 迅速完成了终端固件栈的安全加固，显著提升了 Starlink 硬件面对高级安全威胁时的防护能力。

**「社区讨论」** 评论者对 SpaceX 极高的响应速度表示赞赏，指出其在漏洞报告当天即完成修复并迅速推进后续安全加固，这在物联网和路由器厂商中非常罕见。同时，部分讨论也涉及了漏洞披露的选择与地缘政治考量。

**标签**: `#security`, `#hardware`, `#networking`, `#embedded systems`

---

<a id="item-tech-news-5"></a>
### [中国首部人工智能法草案提请全国人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

中国首部《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，涵盖人工智能发展、治理与国际合作，提出建立统筹发展与安全的协调机制、覆盖全生命周期的安全风险防治体系、分级分类治理机制及动态适应的监管体系，并对违反安全义务的行为明确了法律责任。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 随着人工智能技术的快速演进和在各行业的广泛应用，建立涵盖安全风险防治、分类分级监管及合规责任的综合性法律框架，已成为规范和促进该领域健康发展的重要需求。

**「影响」** 相关企业和行业应用开发者需要密切关注草案后续审议进展，并提前评估分级分类治理与全生命周期安全风险防治要求对其合规体系带来的具体影响。

**标签**: `#artificial intelligence`, `#ai governance`, `#regulation`, `#legal compliance`, `#china technology`

---

<a id="item-tech-news-6"></a>
### [Cacti 存在严重漏洞，特定 Nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

网络监控工具 Cacti 被曝出严重漏洞（跟踪编号为 GHSA-qpc4-4j9q-wc9g，暂无 CVE 编号），其 1.2.0 至 1.2.31 版本受到影响。在 Nginx 未先检查文件是否存在即直接将请求交由 PHP-FPM 处理的特定配置下，攻击者无需登录即可创建永久管理员账户。该漏洞评分为 9.8，目前官方尚未发布修复版本，且公开的概念验证代码已被释出。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是一款基于 PHP 开发的开源网络监控和图表绘制工具，通常与 Web 服务器和 PHP-FPM 配合运行。当 Web 服务器未能正确验证脚本文件是否存在便盲目转发请求时，常会导致路径解析或访问控制绕过问题。

**「影响与应对」** 虽然目前尚无确认的实际攻击，但管理员应立即审查系统账户与 SNMP 字符串，并采取限制访问、为 PHP 路由添加文件存在性检查，或者将 PHP-FPM 的 cgi.fix\_pathinfo 设置为 0 来阻止潜在攻击。

**标签**: `#Security`, `#Vulnerability`, `#Cacti`, `#Web Servers`, `#Nginx`

---

<a id="item-tech-news-7"></a>
### [OpenAI 推出在 iPhone 上直接构建并预览 iOS 应用功能](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 8.0/10

OpenAI 宣布用户现在可以通过 Codex Cloud 在 iPhone 上直接构建、预览和迭代 iOS 应用，而无需配置 Xcode。用户只需在设备上描述应用需求，系统即可在对话旁生成实时预览，并通过修改代码文件（如修改 Tricks.swift 并新增按钮）来实现即时功能更新。

telegram · zaihuapd · 12月29日 02:35

**「背景」** 传统 iOS 应用开发通常依赖 macOS 环境下的 Xcode 软件进行编写、编译和本地调试，对硬件和环境配置有一定要求。云端辅助编程与模型交互的演进，使得在移动终端上直接通过自然语言驱动应用生成和预览成为可能。

**「影响」** 这降低了 iOS 应用开发的门槛，使非专业开发者或移动端用户无需复杂的本地开发环境即可随时构建和测试原型应用。

**标签**: `#Artificial Intelligence`, `#iOS Development`, `#Software Engineering`, `#Mobile Apps`, `#OpenAI`

---

<a id="item-tech-news-8"></a>
### [摩尔线程发布夸娥 3.0 十万卡智算集群支持超大规模 AI 训练](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

12 月 29 日，摩尔线程在 MUSA 开发者大会·2026 上正式发布夸娥 3.0 十万卡超级智算集群。官方称该集群支持 10 万亿参数以上 AI 训练，具备 240 EFLOPS 的 AI 算力、25PB 系统内存与 350PB 存储。该系统采用单体液冷超节点设计，官方宣称运行稳定性在 95% 以上，系统功率为 185MW，并同步推出了包含 KUAE Insight 与 SimuMax 在内的 AI 训练套件。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 随着大语言模型和多模态模型参数规模向万亿级别迈进，单卡及中小规模集群在算力、显存与通信带宽上面临巨大瓶颈，构建超大规模智算集群已成为支撑超大模型训练的核心基础设施。

**「影响」** 该十万卡集群的发布为国内超大规模 AI 模型训练提供了新的硬件选项，并对配套的液冷散热与集群稳定性提出了极高的实际部署要求。

**标签**: `#artificial intelligence`, `#hardware`, `#supercomputing`, `#machine learning`, `#data center`

---

<a id="item-tech-news-9"></a>
### [用户对 Claude 的隐私与政策争议引发转向本地 AI 的讨论](https://de-claude.net/) ⭐️ 7.0/10

围绕 Anthropic 公司 Claude 的隐私担忧、安全政策争议及近期事件，社区讨论度显著上升，推动用户和开发者将目光转向本地 AI 替代方案。由于大语言模型缺乏技术护城河且用户转换成本极低，舆论反弹迅速引发了对云端 AI 服务商模式的审视。

hackernews · hdjY28 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093837)

**「背景」** 长期以来，云端大语言模型提供商通常要求用户将输入和提示词发送至云端处理，这在处理敏感数据和专有代码时引发了潜在的数据隐私与泄漏风险。

**「社区讨论」** 社区评论指出，Anthropic 近期的争议事件加剧了用户的不满，并促使开发者寻找类似 Claude Code 但基于本地 AI 运行的替代工具。多位用户强调了云端数据共享的风险，并认为由于切换成本极低，用户可以轻松转向其他方案。

**标签**: `#artificial intelligence`, `#privacy`, `#large language models`, `#open source`, `#software engineering`

---

<a id="item-tech-news-10"></a>
### [检查 Claude Desktop 的隐藏设备检查是否在你的电脑上运行过](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

一个名为 Umber-Finch-check 的开源 GitHub 工具允许用户检查 Anthropic 的 Claude Desktop 应用程序是否在其系统上执行过隐藏的设备检查。此前，该应用包含一个名为 umber-finch.bin 的加密可执行文件检查，在引发用户批评后已被 Anthropic 移除。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** Claude Desktop 曾包含一项隐藏的设备检查功能，该功能通过从 Anthropic 服务器动态获取解密密钥来运行加密的二进制文件，从而对用户计算机进行详细检查。由于该机制未在隐私政策中明确披露且运行方式隐蔽，引发了开发者和用户的广泛关注与批评。

**「影响」** 使用 Claude Desktop 的用户可以下载并运行该开源脚本，以验证其本地系统是否遭受过此类未公开的设备检查。

**「社区讨论」** 评论者对这种未公开的加密代码执行方式表达了隐私和合法性方面的担忧，部分人质疑其与其他常规应用程序的遥测行为有何不同，也有人建议应直接公开具体的文件路径和步骤，以便用户自行审计或让大模型生成对应的检查脚本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML / Umber - Finch - check : Check whether Claude ...</a></li>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes hidden Claude Desktop device check after criticism</a></li>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#privacy`, `#security`, `#software engineering`, `#open source`

---

<a id="item-tech-news-11"></a>
### [使用 Three.js 实现的网页端黏土动画创作工具](https://github.com/fournarin/claymation) ⭐️ 7.0/10

开源项目 Claymation 基于 Three.js 构建，允许用户直接在浏览器中创作和制作黏土动画风格的图形。该工具具备优秀的交互体验，并获得了社区用户的高度评价。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「背景」** Three.js 是一个常用的 JavaScript 3D 库，常用于在网页浏览器中简化 WebGL 的复杂操作并渲染三维图形。

**「影响」** 前端开发者和创意人员可以利用此工具探索网页端的趣味性三维动画渲染，或将其作为互动视觉效果的参考。

**「社区讨论」** 评论者普遍赞赏该项目的趣味性与出色的用户体验，有用户指出其黏土绘制界面的设计令人愉悦，也有技术人员指出了源码中数据格式打包的效率细节。

**标签**: `#Three.js`, `#Computer Graphics`, `#Web Development`, `#Open Source`

---

<a id="item-tech-news-12"></a>
### [历经 38 年搜寻，莫里斯蠕虫的原始源代码终获恢复](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

研究人员在经历长达 38 年的搜寻后，成功恢复并发布了 1988 年历史性恶意软件莫里斯蠕虫（Morris Worm）的原始源代码。此前，研究人员只能依靠带有局限性的反编译代码来理解该蠕虫的行为。现在，完整的原始代码已向公众公开发布，供计算机历史与安全研究使用。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫于 1988 年 11 月 2 日爆发，是历史上最早通过互联网传播的自复制计算机程序之一，主要影响运行 4.2 和 4.3 Berkeley UNIX 代码的 VAX 计算机和 SUN-3 工作站。由于代码中的漏洞，该蠕虫在传播过程中失去了控制，导致大量系统瘫痪。

**「社区讨论」** 评论者分享了指向归档源代码的链接，并讨论了作者在搜寻过程中联系的相关人员。部分读者对文章中未明确说明资料来源的档案保存者提出了疑问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>

</ul>
</details>

**标签**: `#computer history`, `#cybersecurity`, `#software engineering`, `#open source`

---

<a id="item-tech-news-13"></a>
### [宇树开源 Dex5-S 灵巧手转笔和视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

12 月 28 日，宇树在 X 宣布完全开源 Dex5-S 灵巧手的转笔和视觉遥操作技能，代码已托管至 GitHub。其中，视觉遥操作功能通过摄像头捕捉手部骨架实时映射至 22 自由度机器手，设备反馈延迟为 2 至 3 毫秒，并支持校准、暂停、录制和切换摄像头等操作。

telegram · zaihuapd · 12月28日 13:37

**「背景」** Dex5-S 是宇树推出的多自由度灵巧手硬件，此前机器手遥操作通常依赖复杂的传感器或数据手套，视觉遥操作和精细动态操作（如转笔）在算法和低延迟控制上面临较高挑战。

**「影响」** 开发者和研究人员可以直接获取并使用这些开源代码，降低了进行复杂灵巧手控制与低延迟视觉遥操作实验的门槛。

**标签**: `#robotics`, `#open source`, `#hardware`, `#computer vision`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vime v0.4.0 提升多硬件平台大模型强化学习训练性能与可靠性](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 9.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在大语言模型的强化学习（RL）训练中，随着模型规模与推理集群的扩大，传统的同步训练架构和全量权重同步方式往往成为性能瓶颈，难以高效支撑长文本序列与高吞吐的异步分布式任务。

**「方案」** vime v0.4.0 引入了分布式全异步 Rollout、稀疏增量权重同步以及在线投机解码，全面加速 RL 训练循环。通过将请求调度和过滤分散到多个节点，并利用 PipelineRL 在权重同步时暂停解码以保留 KV 缓存，Qwen3.5-35B-A3B 模型的单步 Rollout 时间下降了 15.15%，端到端吞吐量提升了 19.22%。针对权重传输，系统结合 vLLM 的 Weight Transfer 框架并推出稀疏增量更新机制（Sparse NCCL），在 Qwen3-30B-A3B 上将平均更新有效载荷减少了 99.33%，同步时间缩短 60.2%。此外，借助支持在线训练的 DSpark 和 EAGLE3 动态草稿模型，Rollout 速度获得显著提升，同时配合权重检查器（Weight Checker）与轨迹回放（Trace Replay）等工具保障了训练与 Rollout 的一致性。该版本还通过统一的加速器接口实现了对升腾 NPU 和 AMD ROCm 的原生支持。

**「启示」** vime v0.4.0 通过异步解耦、稀疏权重同步与在线投机解码的深度协同，有效消除了大规模 RL 训练中的通信与调度瓶颈，为跨硬件平台的统一强化学习流水线提供了高性能且可靠的工程范本。

**标签**: `#reinforcement-learning`, `#distributed-systems`, `#vllm`, `#model-optimization`, `#speculative-decoding`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年全球市场回顾](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

在人工智能行业波动、地缘政治冲突以及美联储货币政策转向的背景下，2026 年华尔街经历了剧烈动荡的一年。其中，标普 500 指数在 10 月 6 日创下 7818.93 点的历史收盘新高，美联储则在 9 月实施了自 2023 年以来的首次加息。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 2 年初爆发的伊朗战争导致霍尔木兹海峡的航运交通骤降，加剧了全球能源供应紧张并推高了通货膨胀，促使新任主席凯文·沃什领导的美联储重新收紧货币政策。

**标签**: `#Stock Market`, `#Artificial Intelligence`, `#Energy Markets`, `#Federal Reserve`, `#Geopolitics`

---

<a id="item-finance-news-2"></a>
### [特朗普称美联储为“最危险敌人”并要求降息](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

美国总统唐纳德·特朗普将美联储称为美国“最危险的敌人”，并在此前美联储于 2026 年 12 月将基准利率上调至 4%-4.25%后，再次要求降低利率。

rss · CNBC Finance · 12月28日 14:33

**「背景」** 美联储主席凯文·沃什在 2026 年 12 月 9 日的会议上将联邦基金利率（即商业银行间隔夜拆借利率）上调 25 个基点，理由是当时 11 月的通胀率仍维持在 3.7%，高于 2%的目标。

**「影响」** 持续的公开施压加剧了市场对美国货币政策独立性以及未来利率走向的不确定性，可能对金融市场和借贷成本产生影响。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#Economy`

---

<a id="item-finance-news-3"></a>
### [美国国防部将长鑫存储移出黑名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 8.0/10

美国国防部根据联邦法院的判决，决定将长鑫存储（CXMT）从“中国军事企业”名单中移除。

telegram · zaihuapd · 12月29日 01:50

**「背景」** 此前，美国哥伦比亚特区联邦巡回上诉法院于 8 月 18 日在禾赛科技诉国防部一案中作出判决，促使国防部调整了相关政策。

**「影响」** 此举暂时缓解了这家中国半导体企业面临的政策限制，但国防部表示未来仍可能以其他理由将其重新列入名单。

**标签**: `#U.S. Department of Defense`, `#CXMT`, `#Semiconductors`, `#Regulatory Policy`, `#U.S.-China Relations`

---
{% endraw %}
