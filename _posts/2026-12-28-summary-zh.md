---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 29 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [OpenAI 称其 AI 已证明 BSD 猜想更强形式](#item-tech-news-1) ⭐️ 9.0/10
2. [JSON Huang：用于在 GPU 上解析 JSON 的算法](#item-tech-news-2) ⭐️ 8.0/10
3. [英伟达 AI 芯片的全球 EUV 产能占比从 2023 年的 1% 跃升至 6% 至 9%](#item-tech-news-3) ⭐️ 8.0/10
4. [SK 海力士提前量产 HBM4E 内存，首发八层 32 GB 版本](#item-tech-news-4) ⭐️ 8.0/10
5. [特朗普拒绝签署但未否决，美国《出口管制现代化法案》将于 1 月 1 日生效](#item-tech-news-5) ⭐️ 8.0/10
6. [Antigravity 开放云端部署功能，支持直接发布应用](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 月工业企业利润增长 14.8%](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 称其 AI 已证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 9.0/10

OpenAI 宣布其内部 AI 模型已证明千禧年大奖难题之一——伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式，相关结果已发布在 GitHub 上。距离其于 12 月 19 日提出该猜想较弱形式的证明仅过去 6 天。该模型在证明过程中提出了两个新数学理论，其中一个理论包含四篇配套长文。这两份证明目前均仍需学术界的独立审查和验证。

telegram · zaihuapd · 12月27日 13:53

**「背景」** 伯奇和斯温纳顿-戴尔猜想（BSD 猜想）是数学界著名的七大千禧年大奖难题之一，长期以来一直吸引着全球数学家进行研究。AI 模型在此类高难度纯数学领域取得突破，此前通常停留在辅助定理证明或处理较小规模的问题阶段。

**「影响」** 伦敦数学教授 Abhishek Saha 指出，该 AI 在证明过程中展现出类似递归自我改进的迹象。如果这些证明经独立同行评审确认无误，将标志着 AI 在高级数学推理和自主理论创新能力上取得重大进展。

**标签**: `#Artificial Intelligence`, `#Mathematics`, `#OpenAI`, `#Research`

---

<a id="item-tech-news-2"></a>
### [JSON Huang：用于在 GPU 上解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

作者介绍了名为 JSON Huang 的 GPU JSON 解析算法及相关开源工具 pleasant。该算法利用并行扫描和状态机处理 JSON 解析，作者正致力于使其在原始吞吐量和能效上超越 simdjson。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 传统 JSON 解析主要由 CPU 上的高性能向量化解析器（如 simdjson）主导，而将该任务迁移到 GPU 则需要解决大规模并行计算和状态机转换等难题。

**「影响」** 对于需要处理大量自由格式 JSON 文档并进行混合负载分析的开发者而言，GPU 解析方案有望配合 io\_uring 或 cuFile 等技术实现数据直接驻留 GPU，从而弥合传统存储与加速计算之间的差距。

**「社区讨论」** 评论者指出，对于小文件而言，GPU 解析的开销可能会抵消其性能优势，实际效果取决于大文件和批量数据的吞吐阈值以及数据传输开销；同时也有讨论将其与现有的 cuJSON 项目进行了对比。

**标签**: `#GPU`, `#Algorithms`, `#JSON`, `#Performance`, `#Open Source`

---

<a id="item-tech-news-3"></a>
### [英伟达 AI 芯片的全球 EUV 产能占比从 2023 年的 1% 跃升至 6% 至 9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 8.0/10

英伟达占全球极紫外光刻（EUV）产能的份额从 2023 年的 1% 大幅增长至 6% 到 9%，凸显出人工智能硬件对先进半导体制造能力的高度依赖。这一显著增长反映了 AI 芯片需求的急剧扩张以及先进制程晶圆厂资源的分配变化。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** 极紫外（EUV）光刻技术是制造最先进半导体芯片（包括高端 GPU 和处理器）不可或缺的关键制造工艺。由于技术门槛极高，目前全球能够提供此类核心光刻设备的厂商极其有限，导致先进制程产能成为半导体供应链中的核心瓶颈。

**「社区讨论」** 评论者指出，全球大比例的 EUV 产能已被用于制造人工智能数据中心专用的高带宽内存（HBM），这可能改变传统初创公司依赖商用硬件创新的模式。同时，也有讨论对全球半导体供应链过度依赖单一荷兰光刻机供应商的脆弱性表示担忧。

**标签**: `#artificial intelligence`, `#hardware`, `#semiconductors`, `#industry trends`

---

<a id="item-tech-news-4"></a>
### [SK 海力士提前量产 HBM4E 内存，首发八层 32 GB 版本](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士于 12 月 27 日宣布完成下一代 AI 专用 DRAM“HBM4E”的开发，并比原计划提前启动量产，首发投产由 8 颗 32 Gb DRAM 裸片垂直堆叠而成的八层 32 GB 版本。该产品采用第六代 10 纳米级工艺 DRAM、12 纳米基底芯片以及 Advanced MR-MUF 封装技术，每引脚速度超过 16 Gbps，能效较上一代 HBM4 提升逾 20%。此前该公司已于 6 月开始向客户交付 12 层 48 GB 版本的样品。

telegram · zaihuapd · 12月27日 06:06

**「背景」** HBM（高带宽内存）是现代高性能人工智能处理器和加速卡中不可或缺的关键组件，通过多层裸片垂直堆叠和先进封装技术实现极高的数据传输速率。

**「影响」** 随着 SK 海力士提前量产 HBM4E 内存，高性能 AI 硬件系统将能够获得更高的能效与数据传输速度，同时也加剧了其与三星电子在高端内存市场的竞争。

**标签**: `#hardware`, `#artificial intelligence`, `#memory`, `#semiconductors`

---

<a id="item-tech-news-5"></a>
### [特朗普拒绝签署但未否决，美国《出口管制现代化法案》将于 1 月 1 日生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

美国总统特朗普宣布拒绝签署《2026 年出口管制现代化法案》，但决定不予否决，该法案将于 2027 年 1 月 1 日自动生效。新法案将此前主要依赖商务部行政规则的对华芯片限制升级为联邦法律，明确禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口，将管制范围从硬件单点限制扩大至远程算力租赁、供应链追踪、设备维护及 AI 模型蒸馏行为，并大幅提高了违规罚款金额和国会监督要求。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 在此之前，美国对华半导体及相关技术的出口管制主要由商务部通过行政规章和临时出口许可进行管理，总统及行政部门在调整具体限制时拥有较大的自由裁量权。

**「影响」** 由于新法案将芯片性能门槛直接写入法律并压缩了行政松绑空间，未来若要调整管制措施必须经过国会修法，企业将面临更严格的许可证逐笔申请、合规追踪及高达 120 万美元或交易金额 4 倍的单次违规民事罚款。

**标签**: `#artificial intelligence`, `#hardware`, `#semiconductors`, `#technology industry`, `#policy`

---

<a id="item-tech-news-6"></a>
### [Antigravity 开放云端部署功能，支持直接发布应用](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 7.0/10

Google DeepMind 宣布 Antigravity 用户现可直接通过远程代理将应用部署至 Google Cloud，无需进行本地云工具配置。符合条件的 Google AI Pro 或 Ultra 个人账号在免绑信用卡的情况下，最多可免费部署 10 个线上应用。当用户在对话中描述应用后，系统会自动配置 Cloud Run、Firestore 及 Google 登录，并生成可分享的 HTTPS 链接。

telegram · zaihuapd · 12月27日 03:00

**「背景」** Antigravity 是 Google 旗下的 AI 辅助开发与部署环境，此前用户在发布应用时通常需要进行繁琐的本地云工具配置。Cloud Run 和 Firestore 是 Google Cloud 提供的无服务器计算与数据库托管服务。

**「影响」** 拥有 Google AI Pro 或 Ultra 个人账号的开发者无需配置本地环境即可快速发布原型应用，并能利用免费额度部署最多 10 个线上 HTTPS 应用。

**标签**: `#cloud computing`, `#ai agents`, `#software deployment`, `#google cloud`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 8.0/10

国家统计局 12 月 27 日公布的数据显示，2026 年前 11 个月中国规模以上工业企业利润同比增长 14.8%，利润总额达 7.45 万亿元人民币，其中电子设备制造商利润同比激增 103.1%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 国家统计局表示，人工智能相关设备的持续需求带动了此次工业利润的增长，其中 11 月当月工业企业利润同比增长 4.9%。

**「影响」** 电子设备制造业利润的大幅翻倍，直接反映出相关科技产业链在人工智能需求驱动下实现了显著的盈利扩张。

**标签**: `#Macroeconomics`, `#Industrial Profits`, `#Electronics`, `#China Economy`

---
{% endraw %}
