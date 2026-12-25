---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 29 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [上游 anacron 软件被曝自 2025 年 12 月起包含后门](#item-tech-news-1) ⭐️ 9.0/10
2. [英伟达宣布转型为前沿人工智能模型公司并调整硬件交付模式](#item-tech-news-2) ⭐️ 8.0/10
3. [Fireworks AI 评测：DeepSeek V4.1 Flash 编程得分比肩 GPT-6.3 Astra 且成本更低](#item-tech-news-3) ⭐️ 8.0/10

**财经新闻**
1. [追觅搁置首次公开募股并大幅裁员](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 软件被曝自 2025 年 12 月起包含后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

安全研究员披露，上游 anacron 软件包自 2025 年 12 月起被植入后门，具体影响 2.3-46 至 2.3-53 版本。该漏洞已波及 Ubuntu 26.10、每日构建版以及 Kali Linux 等发行版。Debian 稳定版由于使用的是较旧版本而未受影响。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** Anacron 是一种类 cron 的任务调度程序，主要用于未保持 24 小时开机的计算机系统，能够自动执行错过的定时任务。

**「影响」** 使用受影响版本发行版的桌面和笔记本电脑用户面临供应链安全风险。由于该后门需要配合 /tmp 目录下的本地写入权限才能触发，建议管理员立即检查系统内 anacron 软件包的版本及相关异常行为。

**「社区讨论」** 社区成员指出，Ubuntu 26.10 桌面版及 Kali Linux 默认安装了受影响的软件包，而 Debian 稳定版因版本较旧幸免于难。评论者对这样一款老牌且稳定的软件包为何能合并如此大规模且无实际价值的改动表示担忧，并分享了用于排查后门残留文件的具体的 grep 命令。

**标签**: `#security`, `#supply-chain`, `#linux`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [英伟达宣布转型为前沿人工智能模型公司并调整硬件交付模式](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

英伟达首席执行官黄仁勋宣布，公司战略将转向成为前沿人工智能模型公司，并改变其硬件销售模式。根据相关报道与评论，面对市场监管及客户自研芯片的趋势，英伟达计划对部分终端场景采用按需租赁和全供应链技术保留的策略，不再直接出售所有最新芯片。这一战略调整标志着该硬件巨头将直接涉足前沿 AI 模型领域并向服务化转型。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景介绍」** 在此次战略调整前，英伟达已通过 DGX Cloud 等基础设施参与构建行业内的前沿基础模型，并逐步收紧对部分区域云服务商的直接 GPU 硬件销售，转而提供集成计算机系统与云服务。这类业务演进反映出其正加速构建大规模的长期云与订阅服务体系。

**「影响与考量」** 此举意味着英伟达将从单纯的硬件供应商转变为其现有大模型客户（如 OpenAI 和 Anthropic）的直接竞争对手，同时也面临顶级 AI 研发人才争夺以及改变商业模式带来的全新风险。

**「社区讨论」**  Hacker News 评论者指出，黄仁勋利用市场对芯片追踪与合规监管的需求，顺势将硬件销售推进到订阅制和服务化模式。部分用户担忧此举会让英伟达与自身客户形成直接竞争，并对其能否成功招募到足够顶尖的 AI 模型训练人才表示观望。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/article/nvidia-ceo-jensen-huang-were-going-to-build-one-of-the-largest-recurring-revenue-businesses-in-the-world-175234871.html?fr=sycsrp_catchall">Nvidia CEO Jensen Huang: &#x27;We&#x27;re going to build one of the ...</a></li>
<li><a href="https://www.techradar.com/pro/nvidia-will-halt-gpu-sales-to-some-regional-cloud-providers-as-jensen-huang-says-chipmaker-will-instead-provide-integrated-computer-systems">Nvidia will halt GPU sales to some &#x27;regional cloud providers ...</a></li>
<li><a href="https://www.datacenterfrontier.com/machine-learning/news/55364406/jensen-huang-maps-the-ai-factory-era-at-nvidia-gtc-2026">Jensen Huang Maps the AI Factory Era at NVIDIA GTC 2026</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#hardware`, `#industry news`, `#machine learning`, `#nvidia`

---

<a id="item-tech-news-3"></a>
### [Fireworks AI 评测：DeepSeek V4.1 Flash 编程得分比肩 GPT-6.3 Astra 且成本更低](https://fireworks.ai/blog/open-models-are-rapidly-changing-the-economics-of-building-ai-agents) ⭐️ 8.0/10

Fireworks AI 于 12 月 23 日发布评测显示，DeepSeek V4.1 Flash 在 DeepSWE 编程基准上取得 80% 的得分，与 GPT-6.3 Astra 的 77.8% 处于同一水平。在单次尝试成本上，DeepSeek V4.1 Flash 约为 0.16 美元，仅为 GPT-6.3 Astra（6.98 美元）的 1/44 左右。不过，稳定性依然是短板，若仅统计每次尝试均成功解出的任务，Astra 表现更优，且上述成本计算仅包含推理费用、不含人工审核。

telegram · zaihuapd · 12月24日 03:00

**「背景介绍」** DeepSWE 是用于评估大语言模型在软件工程和编程任务中表现的基准测试。随着开源和闭源模型不断迭代，评测重点正从单纯的能力上限逐步延伸至推理成本与执行稳定性等经济指标。

**「影响与建议」** 该评测表明高性价比的开源模型在特定高阶编程任务上具备挑战顶尖商业模型的潜力，开发者和企业在构建 AI 编程智能体时，可考虑在成本敏感的场景中引入这类高性价比方案，但需注意其稳定性差异。

**标签**: `#artificial intelligence`, `#machine learning`, `#benchmarks`, `#cost optimization`, `#large language models`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [追觅搁置首次公开募股并大幅裁员](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 8.0/10

据路透社报道，随着地方政府资金收紧，智能硬件企业追觅已搁置原定于 2027 年赴港上市的计划，员工人数在四个月内减少约 1 万人至 1.3 万人，并转而依赖京东进行纾困。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 追觅此前的高速扩张高度依赖地方国资背景的基金支持，累计获得数十亿元承诺出资并投资了大量初创企业，但在今年 6 月政府资金审批收紧后其资金链受到严重冲击。

**「影响」** 这一变故迫使追觅陆续关停了卫星、造车与航空等多个烧钱的扩张业务，对其所在的科技初创企业和地方政府投资生态产生了直接影响。

**标签**: `#Dreame`, `#Venture Capital`, `#IPO`, `#Corporate Restructuring`, `#China Economy`

---
{% endraw %}
