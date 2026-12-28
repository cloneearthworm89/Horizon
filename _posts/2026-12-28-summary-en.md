---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

{% raw %}
> From 29 items, 7 important content pieces were selected

---

**Technology News**
1. [OpenAI Reports AI Proof for Stronger Form of BSD Conjecture](#item-tech-news-1) ⭐️ 9.0/10
2. [JSON Huang: A GPU-Based JSON Parsing Algorithm](#item-tech-news-2) ⭐️ 8.0/10
3. [Nvidia's share of global EUV lithography capacity rises to 6–9%](#item-tech-news-3) ⭐️ 8.0/10
4. [SK Hynix Starts Early Mass Production of HBM4E with 8-Layer 32GB Version](#item-tech-news-4) ⭐️ 8.0/10
5. [US Export Control Modernization Act Takes Effect Without Trump's Signature](#item-tech-news-5) ⭐️ 8.0/10
6. [Antigravity Opens Cloud Deployment for All Users](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [China's Industrial Profits Up 14.8% in First 11 Months](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Reports AI Proof for Stronger Form of BSD Conjecture](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 9.0/10

OpenAI reports that its internal AI model has proved a stronger form of the Birch and Swinnerton-Dyer \(BSD\) conjecture, one of the seven Millennium Prize Problems, just six days after proposing a proof for a weaker form. The results and proofs have been published on GitHub. During the process, the model developed two new mathematical theories, including one spanning four accompanying long-form papers, which London mathematics professor Abhishek Saha notes show signs of recursive self-improvement. These claims still require independent review and verification by the mathematical community.

telegram · zaihuapd · Dec 27, 13:53

**「Background」** The Birch and Swinnerton-Dyer conjecture is a prominent unsolved problem in number theory concerning elliptic curves over rational numbers, designated as one of the Clay Mathematics Institute Millennium Prize Problems in 2000. Automated theorem proving and AI systems have increasingly been applied to assist with complex mathematical reasoning and formal verification, though full proofs of major open conjectures remain rare.

**Tags**: `#Artificial Intelligence`, `#Mathematics`, `#OpenAI`, `#Research`

---

<a id="item-tech-news-2"></a>
### [JSON Huang: A GPU-Based JSON Parsing Algorithm](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

Developer matthewmatthew introduced JSON Huang, an open-source algorithm and series exploring JSON parsing on GPUs via the pleasant library repository. The work details the underlying parallel computation techniques, such as prefix sums and state machines, with local optimization efforts aimed at rivaling CPU-based parsers like simdjson in throughput and energy efficiency.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** JSON parsing is traditionally performed on CPUs using vectorized instructions and SIMD techniques, such as those implemented in simdjson. Shifting these parsing workloads to GPUs requires parallelizing structural validation and tokenization tasks that are typically sequential.

**「Impact」** Developers and organizations processing large batches of JSON data or integrating storage layers directly with GPU analytics pipelines may benefit from reduced CPU bottlenecks, provided data transfer overheads do not outweigh raw parsing gains.

**「Community Discussion」** Commenters debated the performance trade-offs of GPU-based JSON parsing compared to CPU solutions and existing projects like cuJSON, noting that overhead costs for small documents might limit practical benefits. Others praised the clear explanations of prefix sums and state machines, while alternative implementations like StringZilla were noted for incorporating multi-vendor GPU backends.

**Tags**: `#GPU`, `#Algorithms`, `#JSON`, `#Performance`, `#Open Source`

---

<a id="item-tech-news-3"></a>
### [Nvidia's share of global EUV lithography capacity rises to 6–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 8.0/10

Nvidia's share of global EUV lithography capacity grew from 1% in 2023 to an estimated 6–9%. This expansion underscores the heavy reliance of modern AI hardware on advanced semiconductor manufacturing capacity.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Background」** Extreme ultraviolet \(EUV\) lithography is a crucial manufacturing technology required to produce the world's most advanced semiconductor chips with sub-7nm feature sizes. Because production equipment is extremely complex and produced by very few suppliers, fab capacity for leading-edge silicon is heavily contested.

**「Community Discussion」** Commenters noted that a significant portion of EUV capacity is tied up in high-bandwidth memory \(HBM\) production rather than logic chips alone. Participants also discussed the vulnerability of relying on a single Dutch supplier for EUV systems and expressed concern that heavy capital requirements could limit hardware access for smaller startups.

**Tags**: `#artificial intelligence`, `#hardware`, `#semiconductors`, `#industry trends`

---

<a id="item-tech-news-4"></a>
### [SK Hynix Starts Early Mass Production of HBM4E with 8-Layer 32GB Version](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK Hynix has announced the early mass production of its HBM4E AI DRAM, starting with an 8-layer 32 GB configuration built from eight vertically stacked 32 Gb DRAM dies. The memory utilizes a sixth-generation 10nm-class DRAM process, a 12nm base die, and Advanced MR-MUF packaging to achieve speeds exceeding 16 Gbps per pin and a greater than 20% improvement in energy efficiency compared to the previous HBM4 generation. This production start follows the company's June sampling of a 12-layer 48 GB version.

telegram · zaihuapd · Dec 27, 06:06

**「Background」** High-bandwidth memory \(HBM\) stacks multiple DRAM dies vertically alongside processor logic to provide high-speed data transfer required for demanding artificial intelligence workloads.

**「Impact」** AI hardware developers and system manufacturers gain access to faster, more energy-efficient memory options to support next-generation high-performance accelerators amidst intense competition in the semiconductor market.

**Tags**: `#hardware`, `#artificial intelligence`, `#memory`, `#semiconductors`

---

<a id="item-tech-news-5"></a>
### [US Export Control Modernization Act Takes Effect Without Trump's Signature](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

President Donald Trump declined to sign the 2026 Export Control Modernization Act, calling it unnecessary and harmful, but he also withheld his veto, allowing the legislation to automatically take effect on January 1, 2027. The new law codifies strict hardware performance thresholds into federal statute, directly blocking the export of top-tier AI chips like Nvidia's Blackwell series to China and stripping the executive branch of unilateral discretion to loosen restrictions. Additionally, the legislation expands restrictions across the entire supply chain by mandating chip tracking mechanisms, licensing requirements for remote cloud computing access, limits on foundry capacity allocation, and restrictions on maintenance services for critical semiconductor equipment from allied nations.

telegram · zaihuapd · Dec 28, 01:01

**「Background」** Prior to this legislation, United States export controls targeting China relied primarily on administrative regulations issued by the Department of Commerce, giving the executive branch significant flexibility to adjust rules, thresholds, and licensing exceptions without congressional approval.

**「Impact」** Semiconductor manufacturers, cloud service providers, and allied equipment makers face stricter compliance burdens, including a quadrupling of maximum civil penalties for export violations to $1.2 million and a mandatory 150-day deadline for allies to align their export control policies with the United States.

**Tags**: `#artificial intelligence`, `#hardware`, `#semiconductors`, `#technology industry`, `#policy`

---

<a id="item-tech-news-6"></a>
### [Antigravity Opens Cloud Deployment for All Users](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 7.0/10

Google DeepMind has opened cloud deployment capabilities to all Antigravity users, allowing them to publish applications directly from remote agents without local tool configuration. When users describe an application in conversation, the system automatically configures Cloud Run, Firestore, and Google Sign-In, generating a shareable HTTPS link. Additionally, qualifying individual Google AI Pro or Ultra accounts can deploy up to 10 online applications for free without linking a credit card.

telegram · zaihuapd · Dec 27, 03:00

**「Background」** Antigravity is an AI-driven development and agentic platform associated with Google DeepMind that assists users in building and managing software projects. Traditionally, publishing cloud-backed software required manual setup of infrastructure components like hosting environments and databases.

**「Impact」** Developers and individual users can prototype and share web applications significantly faster by eliminating manual infrastructure setup and leveraging free deployment tiers.

**Tags**: `#cloud computing`, `#ai agents`, `#software deployment`, `#google cloud`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China's Industrial Profits Up 14.8% in First 11 Months](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 8.0/10

According to the National Bureau of Statistics, China's industrial enterprise profits grew by an actual 14.8% year-on-year in the first 11 months of 2026, reaching an actual total of 7.45 trillion yuan \(about 1.12 trillion US dollars\). The bureau stated that continued demand for artificial intelligence-related equipment drove the growth, which included an actual 103.1% surge in profits for electronic equipment manufacturers.

telegram · zaihuapd · Dec 27, 04:27

**「Background」** Industrial enterprise profits measure the overall financial earnings of large-scale manufacturing and mining businesses after deducting operational costs, serving as a key indicator of industrial sector health.

**「Impact」** Electronic equipment manufacturers and technology suppliers experienced a direct boost in profitability as artificial intelligence-related hardware demand expanded across the industrial sector.

**Tags**: `#Macroeconomics`, `#Industrial Profits`, `#Electronics`, `#China Economy`

---
{% endraw %}
