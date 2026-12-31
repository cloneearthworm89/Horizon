---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [美国五机构呼吁加速后量子密码迁移，NIST 设定具体禁用期限](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 浏览器现已推出 Windows 阿尔法版本](#item-tech-news-2) ⭐️ 8.0/10
3. [中国发布汽车 L2 辅助驾驶首个强制性国标，2027 年起实施](#item-tech-news-3) ⭐️ 8.0/10
4. [大语言模型工作原理的直观可视化指南](#item-tech-news-4) ⭐️ 7.0/10
5. [终端用户指纹识别技术探讨与社区讨论](#item-tech-news-5) ⭐️ 7.0/10
6. [字节跳动计划于春节前后推出 Seedance 3.0](#item-tech-news-6) ⭐️ 7.0/10
7. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-7) ⭐️ 7.0/10
8. [RTX 40 系显卡迎来免费开核工具 nv-uefi-unlocker](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要显示未来或将进一步加息](#item-finance-news-1) ⭐️ 9.0/10
2. [市场监管总局发布外卖补贴十条新规](#item-finance-news-2) ⭐️ 8.0/10
3. [淘宝闪购与美团因业务违规各被罚款 200 万元](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [美国五机构呼吁加速后量子密码迁移，NIST 设定具体禁用期限](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

美国五家政府机构于 12 月 30 日发布联合声明，敦促加速向后量子密码过渡。美国国家标准与技术研究院（NIST）同日更新指南，宣布小于 384 位的椭圆曲线算法现已弃用，并将于 2027 年 12 月 31 日后正式禁用。此外，指南指出 RSA 等算法将在 2028 年底后弃用，并计划在 2032 年底后全面禁用。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** 随着量子计算潜在威胁的临近，全球密码学界和标准机构正在推动从传统公钥密码体制向能够抵御量子计算机攻击的后量子密码学迁移。

**「影响」** 使用传统加密算法（如小于 384 位的椭圆曲线、DSA 及旧版 Diffie-Hellman 组）的组织和软件开发者必须加快迁移至更强大的曲线或后量子密码标准，以在 NIST 设定的截止日期前满足合规和安全要求。

**「社区讨论」** 评论者对新指南的紧迫性看法不一；有人认为 2028 至 2032 年的时间跨度在快速发展的技术时代显得过长，而另一些人则指出此次更新提供了比以往更具体的算法分类和淘汰时间表。

**标签**: `#cryptography`, `#security`, `#post-quantum`, `#nist`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [Ladybird 浏览器现已推出 Windows 阿尔法版本](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

独立网页浏览器引擎 Ladybird 推出了 Windows 阿尔法版本，将其平台支持范围扩展至 macOS 和 Linux 之外。该浏览器采用完全从头构建的独立非 Chromium/非 Gecko 引擎，不包含默认搜索交易或加密货币代币等变现方式。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 最初作为 SerenityOS 操作系统的配套浏览器开发，随后发展为一个独立的跨平台网页浏览器项目，旨在打破少数主流引擎对网页标准的主导地位。

**「影响」** Windows 用户的可用性使该独立引擎能够接触到更广泛的测试受众，并收集更多跨平台的性能反馈。

**「社区讨论」** 评论者对该项目的独立性与内存回收表现表示赞赏，实测显示其在运行重负载网站后内存能迅速下降；不过也有用户指出，它在处理高强度 Canvas 绘图或 WebAssembly 音频时，性能仍落后于 Chrome。

**标签**: `#browsers`, `#software engineering`, `#open source`, `#windows`, `#web engines`

---

<a id="item-tech-news-3"></a>
### [中国发布汽车 L2 辅助驾驶首个强制性国标，2027 年起实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 8.0/10

市场监管总局于 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）强制性国家标准将于 2027 年 1 月 1 日起正式实施。这是我国 L2 级组合驾驶辅助系统的首个强制性国标，明确将系统按功能划分为基础单车道、基础多车道、领航驾驶辅助三类。标准同时对驾驶员状态检测、人机交互及数据记录提出了严格要求，并把施工区域识别与响应、环岛通行等国内典型道路场景纳入试验考核。

telegram · zaihuapd · 12月30日 13:38

**「背景」** 此前国内汽车 L2 级辅助驾驶系统主要依据推荐性标准或行业规范发展，缺乏统一且具有法律约束力的强制性安全底线。随着智能网联汽车市场的快速普及，规范产品功能分类、厘清人机责任边界及统一测试场景的需求日益迫切。

**「影响」** 汽车制造商必须在 2027 年 1 月 1 日前对相关 L2 级组合驾驶辅助系统进行重新评估与技术升级，以满足新的分类标准、人机交互规范及严苛的典型道路试验要求。

**标签**: `#autonomous driving`, `#regulation`, `#artificial intelligence`, `#automotive systems`, `#machine learning`

---

<a id="item-tech-news-4"></a>
### [大语言模型工作原理的直观可视化指南](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

《How LLMs work, an intuitive and visual guide》是一篇通过直观图解解释大语言模型内部工作机制的教育向指南。文章发布于 2026 年 12 月 30 日，因其出色的视觉呈现质量而受到 Hacker News 读者的关注。不过，社区评论指出该指南缺乏关于梯度计算和模型训练等深层技术细节的讨论。

hackernews · jonathanhuang · 12月30日 16:38 · [社区讨论](https://news.ycombinator.com/item?id=51120884)

**「背景」** 在解释生成式 AI 机制时，如何向普通读者清晰传达嵌入空间、注意力机制和多层神经网络等抽象概念一直是一个教育难点。此前，Stephen Wolfram 等人曾撰写长文，通过直观视角解释 ChatGPT 的运作逻辑，为公众理解大语言模型奠定了基础。

**「社区讨论」** Hacker News 读者普遍赞赏该指南的精美排版和易读性，但部分评论者指出它仅描述了模型的表面流程，未说明权重参数是如何通过梯度下降等机制学习得到的。此外，读者还探讨了推理模型中思维链标记的作用，并建议未来可增加关于工具调用和推理过程的延伸内容。

**标签**: `#artificial intelligence`, `#machine learning`, `#large language models`, `#educational`

---

<a id="item-tech-news-5"></a>
### [终端用户指纹识别技术探讨与社区讨论](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

近期的一场技术会议演讲及相关社区讨论探讨了如何通过精心构造的控制转义序列来对终端模拟器进行指纹识别。讨论内容涉及利用特定的 Unicode 宽度测量、光标位置报告（CPR）的自动响应延迟以及客户端信息泄露演示来识别终端软件。评论者指出自动检测存在隐私隐患，并分享了基于 9term 和 Acme 等工具的替代方案。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器通常通过转义序列（Escape Sequences）与宿主机进行交互，以控制文本样式、颜色及光标位置等。这些交互机制在设计之初主要为了功能兼容，但也可能被用来推断客户端环境的特定实现细节。

**「社区讨论」** 社区成员认为通过响应延迟和宽度测量识别终端切实可行，但也有人指出依赖启发式自动检测可能侵犯隐私，更好的方式是让用户自行确认。另有开发者指出，了解终端字体等信息对 ASCII 艺术编辑器的精确渲染具有实际帮助。

**标签**: `#terminal-emulators`, `#security`, `#fingerprinting`, `#developer-tools`

---

<a id="item-tech-news-6"></a>
### [字节跳动计划于春节前后推出 Seedance 3.0](https://mp.weixin.qq.com/s/RUAZOS9RDUhlirSf-TL_8w) ⭐️ 7.0/10

字节跳动计划在 2027 年春节前后推出视频生成模型 Seedance 3.0，该模型将拥有更大的参数规模并强化 Agent 功能。新版本最初计划实现生成与编辑合一，支持用户通过简短指令生成视频并通过对话进行逐处修改。该产品的年化经常性收入在下半年曾接近 45 亿美元后出现回落，其中海外收入占比已过半，火山引擎相关负责人则称该收入数据不实。

telegram · zaihuapd · 12月30日 09:39

**「背景」** Seedance 是字节跳动推出的视频生成模型产品，其市场表现受到国内漫剧公司减产趋势以及海外拓展等多重因素影响。

**标签**: `#artificial intelligence`, `#video generation`, `#ByteDance`, `#machine learning`, `#industry news`

---

<a id="item-tech-news-7"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

12 月 30 日，Qwen 发布了 Qwen-Image-3.5 图像生成与编辑模型，支持文生图、图生图以及多轮编辑。据官方介绍，该模型在经过 100 轮以上编辑时仍能保持像素级一致性，最多可参考 10 张图片，并支持原生输出 RGBA 透明图像及数十种语言渲染。定价方面，输入价格为每张 0.008 美元（1K 和 2K 同价），1K 输出每张 0.012 美元，2K 输出每张 0.024 美元。

telegram · zaihuapd · 12月30日 09:56

**「背景」** Qwen 是阿里巴巴推出的开源大模型系列，此前已在文本和多模态领域发布过多个版本的模型。随着图像生成和编辑需求的复杂化，多轮迭代编辑与透明通道输出逐渐成为衡量视觉模型能力的重要指标。

**「影响」** 开发者和设计人员可以利用 Qwen-Image-3.5 的多图参考和原生 RGBA 输出能力，在复杂的多轮图像编辑与透明图层处理工作流中降低成本并提升一致性。

**标签**: `#artificial intelligence`, `#machine learning`, `#image generation`, `#computer vision`, `#open source`

---

<a id="item-tech-news-8"></a>
### [RTX 40 系显卡迎来免费开核工具 nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 开源工具 nv-uefi-unlocker 成功实现对多款 RTX 40 系移动版及桌面版显卡的软屏蔽核心解锁。社区实测表明，该工具可在 UEFI 阶段通过修改临时寄存器唤醒被锁计算单元，使 RTX 4050 移动版核心数增加 20% 达到 3072 个、跑分提升 13%，同时 RTX 4080 与 RTX 4090 的核心规格也能得到相应提升。该操作无需硬件改卡或刷写 VBIOS，断电后即可恢复原厂状态，但无法绕过物理熔断且显存规格保持不变。

telegram · zaihuapd · 12月31日 00:00

**「背景」** 显卡厂商通常会通过激光切割或软件锁定的方式，将同一块 GPU 核心上部分存在瑕疵或出于产品定位需要而限制的计算单元屏蔽，以区分不同的型号档次。历史上“开核”多依赖于刷写特定型号的 VBIOS 或进行硬件电路改造，往往伴随较高的损坏风险。

**「影响」** 硬件爱好者和追求性价比的用户无需进行物理改造即可免费提升部分 RTX 40 系显卡的理论性能。不过，使用该工具需要调整主板的安全启动设置，且存在因非官方修改带来的稳定性和兼容性风险，仅建议硬核玩家尝试。

**标签**: `#hardware`, `#gpu`, `#open source`, `#computer systems`, `#nvidia`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要显示未来或将进一步加息](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

根据美联储公布的 12 月 8 日至 9 日会议纪要，官员们预计需要进一步提高联邦基金利率，部分官员甚至认为必要时应采取超过常规 0.25 个百分点的更大加息幅度。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 在本次会议上，联邦公开市场委员会（FOMC）一致投票决定将基准隔夜借贷利率上调至 4%-4.25%的目标区间，以应对持续高于美联储 2%目标的通货膨胀。

**「影响」** 利率预期升温导致金融市场出现波动，股票价格表现分化，同时美国国债收益率也在持续震荡。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Inflation`, `#Monetary Policy`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖补贴十条新规](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

中国国家市场监督管理总局于 12 月 30 日发布《外卖平台补贴行为规范十条》，明确禁止外卖平台强制或变相强制商家和骑手承担补贴成本。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 此前市场上的外卖平台通过“拼补贴、拼价格、控流量”等方式进行非理性竞争，损害了经营者、骑手和消费者的合法权益。

**「影响」** 新规将减轻外卖商家和骑手的财务负担，并规范平台经济的竞争秩序。

**标签**: `#regulatory policy`, `#food delivery`, `#market regulation`, `#antitrust`

---

<a id="item-finance-news-3"></a>
### [淘宝闪购与美团因业务违规各被罚款 200 万元](https://www.jfdaily.com/sgh/detail?id=4121688) ⭐️ 7.0/10

近日，淘宝闪购与美团因在“爆品团”和“拼好饭”业务中存在违规行为，分别被上海市市场监督管理局和北京市市场监督管理局各处以 200 万元人民币的罚款。

telegram · zaihuapd · 12月30日 09:01

**「背景」** 两家公司被罚的原因包括未经商户协商或授权，擅自获取商品管理等核心经营权限，以及未对商家被强制参与促销活动的投诉进行核查处置。

**「影响」** 相关电商平台和商户面临更严格的合规要求，平台需规范对商户经营权限的管理并妥善处理商家投诉。

**标签**: `#Regulation`, `#E-commerce`, `#Meituan`, `#Taobao`, `#Antitrust`

---
{% endraw %}
