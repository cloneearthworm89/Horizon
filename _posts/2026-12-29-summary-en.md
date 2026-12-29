---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

{% raw %}
> From 35 items, 17 important content pieces were selected

---

**Technology News**
1. [Linux man-pages project halts maintenance due to funding shortfall](#item-tech-news-1) ⭐️ 9.0/10
2. [OpenSSH 10.7 Released with Post-Quantum Prep and Key Changes](#item-tech-news-2) ⭐️ 9.0/10
3. [Ansible Galaxy Registry Suffers Security Breach](#item-tech-news-3) ⭐️ 9.0/10
4. [Hacking the SpaceX Starlink User Terminal](#item-tech-news-4) ⭐️ 8.0/10
5. [China Submits First Draft Artificial Intelligence Law for NPC Review](#item-tech-news-5) ⭐️ 8.0/10
6. [Critical Cacti Vulnerability Allows Unauthenticated Admin Creation on Specific Nginx Setups](#item-tech-news-6) ⭐️ 8.0/10
7. [OpenAI Enables Direct iOS App Building and Previewing on iPhone](#item-tech-news-7) ⭐️ 8.0/10
8. [Moore Threads Announces Kuafu 3.0 100,000-Card Supercomputing Cluster](#item-tech-news-8) ⭐️ 8.0/10
9. [Community Backlash Against Claude Prompts Shift Toward Local AI](#item-tech-news-9) ⭐️ 7.0/10
10. [Open source utility checks for hidden Claude Desktop device checks](#item-tech-news-10) ⭐️ 7.0/10
11. [Claymation with Three.js](#item-tech-news-11) ⭐️ 7.0/10
12. [Researchers Recover the Original Source Code of the 1988 Morris Worm](#item-tech-news-12) ⭐️ 7.0/10
13. [Unitree Open-Sources Dex5-S Dexterous Hand Pen-Spinning and Teleoperation Skills](#item-tech-news-13) ⭐️ 7.0/10

**Technology Blog**
1. [vime v0.4.0: High-Performance, Reliable RL Training](#item-tech-blog-1) ⭐️ 9.0/10

**Financial News**
1. [A Look Back at Markets in 2026](#item-finance-news-1) ⭐️ 8.0/10
2. [Trump Labels Federal Reserve U.S. Enemy Amid Demands for Lower Rates](#item-finance-news-2) ⭐️ 8.0/10
3. [US Pentagon Removes CXMT from Military List](#item-finance-news-3) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Linux man-pages project halts maintenance due to funding shortfall](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 9.0/10

The critical Linux man-pages project has stopped maintenance due to a lack of funding. This halts ongoing updates and curation for the core documentation used across Unix-like operating systems.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** Manual pages, or man pages, serve as the standard form of software documentation built into Unix and Unix-like operating systems. The Linux man-pages project provides essential reference documentation for system calls, library functions, and kernel interfaces.

**「Community Discussion」** Commenters expressed deep concern over the cessation of maintenance, noting the irreplaceable value of expert human technical writing compared to automated alternatives. Some participants debated whether generative AI tools could adequately backfill documentation gaps, while others cautioned that LLM outputs often require extensive human oversight and lack proper audience orientation.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>

</ul>
</details>

**Tags**: `#linux`, `#open source`, `#documentation`, `#operating systems`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 Released with Post-Quantum Prep and Key Changes](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 has been released, featuring an unprecedented volume of bug fixes—with more changes committed in its 2.5-month development cycle than in all of 2025—and the project's initial steps toward post-quantum cryptography. The release notes attribute the massive influx of bug reports partly to findings generated or assisted by AI models. Additionally, the update shifts default newly generated key types and introduces composite post-quantum signature support.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH is a widely used, open-source implementation of the SSH protocol suite providing secure encrypted communications over insecure networks. As quantum computing threats advance, classical algorithms like Finite Field and Elliptic Curve cryptography face growing uncertainty, prompting foundational software projects to begin integrating post-quantum protections.

**「Impact」** Administrators and developers upgrading to OpenSSH 10.7 must review key generation defaults and prepare for cryptographic shifts toward post-quantum algorithms across their environments.

**「Community Discussion」** Commenters expressed enthusiasm for moving away from compression at this protocol layer to improve security and separation of concerns. Others discussed the practical operational concerns of adopting post-quantum cryptography and whether minimal, modern-only forks of OpenSSH exist for smaller infrastructure stacks.

**Tags**: `#openssh`, `#security`, `#cryptography`, `#systems`

---

<a id="item-tech-news-3"></a>
### [Ansible Galaxy Registry Suffers Security Breach](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 9.0/10

Ansible Galaxy, the official registry for Ansible collections, suffered a major security breach that compromised its production infrastructure. Organizations that downloaded collections since the attack began on December 7 must verify the integrity of their installed packages. The incident poses severe software supply chain risks for users of the automation platform.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy serves as the central community hub and repository for sharing Ansible roles and automation collections. Security researchers discovered that attackers exploited a zero-day vulnerability to breach the registry's infrastructure, prompting an active incident response investigation by community leadership.

**「Impact」** Administrators and developers who pulled collections directly from Ansible Galaxy or via local mirrors and caches since December 7 should audit their systems to verify installation dates, versions, and package sources against tampering.

**「Community Discussion」** Commenters noted that centralized package manager repositories represent high-value targets for modern supply chain attacks. Others discussed how to audit locally installed collections and roles to identify potentially compromised assets.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>

</ul>
</details>

**Tags**: `#security`, `#ansible`, `#supply-chain`, `#infrastructure`

---

<a id="item-tech-news-4"></a>
### [Hacking the SpaceX Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

A technical presentation details a security analysis and hacking technique targeting the SpaceX Starlink user terminal. According to community reports, SpaceX patched the vulnerable TFTP daemon on the same calendar day, awarded a $100,000 bug bounty, and brought the researchers to Redmond to harden the software stack using PAC, MDWE, and seccomp.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** SpaceX's Starlink user terminals are complex consumer-grade satellite dishes containing specialized embedded hardware and software that manage network communication with low-Earth orbit satellites.

**「Impact」** Users and operators benefit from significantly improved terminal security and a hardened stack resulting from the rapid vendor patch and subsequent mitigations.

**「Community Discussion」** Commenters highlighted SpaceX's unusually swift remediation speed, contrasting it with typical IoT and router vendors that take months to respond. Some participants also debated the ethics and geopolitical implications of disclosing such vulnerabilities directly to the vendor rather than to active military users.

**Tags**: `#security`, `#hardware`, `#networking`, `#embedded systems`

---

<a id="item-tech-news-5"></a>
### [China Submits First Draft Artificial Intelligence Law for NPC Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China's first draft Artificial Intelligence Law has been submitted to the 26th Session of the Standing Committee of the 14th National People's Congress for initial review. The 81-article draft spans six chapters, establishing regulations on AI development, risk governance, international cooperation, and a classification-based governance framework with dynamic regulatory oversight. It also outlines legal liabilities for entities failing to fulfill safety obligations or causing severe risks.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** As generative and commercial AI technologies advanced rapidly, regulatory bodies worldwide began moving from general guidelines toward binding legislative frameworks to govern data safety, algorithmic security, and industry compliance.

**「Impact」** Organizations developing and deploying AI systems in China will need to audit their compliance structures against the newly introduced classification-based safety and risk prevention requirements once the law is finalized.

**Tags**: `#artificial intelligence`, `#ai governance`, `#regulation`, `#legal compliance`, `#china technology`

---

<a id="item-tech-news-6"></a>
### [Critical Cacti Vulnerability Allows Unauthenticated Admin Creation on Specific Nginx Setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

A critical vulnerability affecting Cacti versions 1.2.0 through 1.2.31 allows unauthenticated attackers to create permanent administrator accounts. The flaw occurs under specific Nginx and PHP-FPM configurations where Nginx forwards requests without first verifying if the target file exists. Tracked under GHSA-qpc4-4j9q-wc9g with a 9.8 severity rating, the issue has public proof-of-concept exploits available and currently lacks an official patch.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is a widely used open-source network monitoring and graph plotting tool built on PHP. Misconfigurations in web servers like Nginx regarding how they route path info to PHP-FPM can sometimes expose internal scripts to unauthorized direct execution.

**「Impact」** Administrators running vulnerable Cacti instances with affected Nginx configurations are at immediate risk of full system compromise via unauthorized administrative access. Operators should restrict network access, set cgi.fix\_pathinfo=0, add explicit file existence checks for PHP routing blocks, and audit existing user accounts.

**Tags**: `#Security`, `#Vulnerability`, `#Cacti`, `#Web Servers`, `#Nginx`

---

<a id="item-tech-news-7"></a>
### [OpenAI Enables Direct iOS App Building and Previewing on iPhone](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 8.0/10

OpenAI announced that users can now build, preview, and iterate on iOS applications directly on an iPhone using Codex Cloud without configuring Xcode. Users can describe the desired app on desktop or mobile to view real-time previews alongside the chat interface and make iterative adjustments.

telegram · zaihuapd · Dec 29, 02:35

**「Background」** Traditionally, developing and previewing iOS applications has required a macOS environment running Apple's Xcode integrated development environment, along with manual configuration for testing on physical devices.

**「Impact」** This capability lowers the barrier to entry for mobile software creation by eliminating local Xcode setup requirements and enabling conversational app modifications directly from a mobile device.

**Tags**: `#Artificial Intelligence`, `#iOS Development`, `#Software Engineering`, `#Mobile Apps`, `#OpenAI`

---

<a id="item-tech-news-8"></a>
### [Moore Threads Announces Kuafu 3.0 100,000-Card Supercomputing Cluster](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

On December 29, 2026, Moore Threads announced the Kuafu 3.0 supercomputing cluster featuring 100,000 cards at the MUSA Developer Conference. The company claims the system delivers 240 EFLOPS of AI computing power, supports training for models exceeding 10 trillion parameters, and features 25PB of system memory and 350PB of storage. The cluster utilizes a liquid-cooled super node design with a reported system power consumption of 185MW and an operational stability exceeding 95%, alongside newly released training toolkits including KUAE Insight and SimuMax.

telegram · zaihuapd · Dec 29, 04:22

**「Background」** Large-scale AI training clusters require advanced interconnects, memory scaling, and cooling infrastructures to coordinate tens of thousands of specialized accelerators efficiently. Moore Threads develops GPUs and software infrastructure based on its proprietary MUSA architecture.

**「Impact」** Developers and organizations targeting massive foundation models gain a domestic cluster option capable of handling over 10 trillion parameters, though real-world deployment scale and stability remain dependent on hardware availability and software ecosystem maturity.

**Tags**: `#artificial intelligence`, `#hardware`, `#supercomputing`, `#machine learning`, `#data center`

---

<a id="item-tech-news-9"></a>
### [Community Backlash Against Claude Prompts Shift Toward Local AI](https://de-claude.net/) ⭐️ 7.0/10

A high-engagement community discussion highlights growing user dissatisfaction, privacy worries, and controversy surrounding Anthropic's Claude. Commenters cite security concerns and policy issues, driving increased developer interest in local AI alternatives and agent-agnostic tools.

hackernews · hdjY28 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093837)

**「Background」** Cloud-based large language models typically require users to transmit prompts and proprietary data to remote servers, raising ongoing privacy and intellectual property concerns for sensitive workflows.

**「Community Discussion」** Commenters expressed frustration over recent controversies and data privacy risks associated with cloud AI providers, with some sharing alternatives such as local desktop tools and open-source artifact layers. Participants argued that low switching costs make it easy for users to abandon platforms when trust is broken.

**Tags**: `#artificial intelligence`, `#privacy`, `#large language models`, `#open source`, `#software engineering`

---

<a id="item-tech-news-10"></a>
### [Open source utility checks for hidden Claude Desktop device checks](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

A newly released GitHub utility tool allows users to verify whether a hidden device check named umber-finch executed by the Claude Desktop application has run on their system. The underlying check utilized an encrypted file whose decryption key was dynamically fetched from Anthropic's server, preventing users from inspecting the inner program directly from the app. Following public criticism, Anthropic disabled and subsequently removed the hidden check from Claude Desktop.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**「Background」** Claude Desktop is a companion application provided by Anthropic that allows users to interact with Claude. Recent user investigations and subsequent reports revealed that the application contained an unannounced diagnostic mechanism capable of examining user systems in detail.

**「Community Discussion」** Commenters debated the privacy implications of the hidden check, with some arguing it violated user trust and privacy policies, while others questioned how it fundamentally differed from standard application telemetry. Several users also criticized the necessity of running unverified downloaded scripts for auditing purposes.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML / Umber - Finch - check : Check whether Claude ...</a></li>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes hidden Claude Desktop device check after criticism</a></li>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#privacy`, `#security`, `#software engineering`, `#open source`

---

<a id="item-tech-news-11"></a>
### [Claymation with Three.js](https://github.com/fournarin/claymation) ⭐️ 7.0/10

An open-source project named Claymation brings claymation-style graphics and animation to web browsers using Three.js. The tool offers a browser-based interface designed for creating stop-motion aesthetics programmatically or interactively.

hackernews · \_doctor\_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**「Background」** Three.js is a widely used JavaScript library that simplifies the creation of 3D computer graphics in web browsers using WebGL and other modern web APIs.

**「Community Discussion」** Commenters praised the project's delightful user interface, noting that it successfully engages children and inspires hands-on creativity with physical clay. Technical feedback also pointed out minor implementation details in the codebase's coordinate packing.

**Tags**: `#Three.js`, `#Computer Graphics`, `#Web Development`, `#Open Source`

---

<a id="item-tech-news-12"></a>
### [Researchers Recover the Original Source Code of the 1988 Morris Worm](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

Researchers have recovered and publicly released the original source code of the historic 1988 Morris Worm after a 38-year search, moving beyond previous reliance on decompiled code. The discovery provides an authentic archival artifact of the foundational malware for computer history and security research.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** Authored by Robert T. Morris and released on November 2, 1988, the Morris worm was one of the first self-replicating computer programs distributed across the internet, affecting VAX computers and SUN-3 workstations running 4.2 and 4.3 Berkeley UNIX code. For decades, researchers wanting to analyze its precise implementation had to rely on decompiled versions or partial historical reports rather than the pristine author-written source code.

**「Community Discussion」** Commenters shared the archive link containing the newly released source code and discussed the detective work behind tracking down the files from individuals involved in the 1988 analysis. Some readers questioned whether the author reached out to Robert Morris directly or attempted Freedom of Information Act requests with government agencies during the search.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm &#x27;s original source code , after 38...</a></li>

</ul>
</details>

**Tags**: `#computer history`, `#cybersecurity`, `#software engineering`, `#open source`

---

<a id="item-tech-news-13"></a>
### [Unitree Open-Sources Dex5-S Dexterous Hand Pen-Spinning and Teleoperation Skills](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

On December 28, Unitree announced the full open-sourcing of pen-spinning and visual teleoperation skills for its Dex5-S dexterous hand, with code hosted in two separate GitHub repositories. The visual teleoperation setup uses a camera to capture hand skeletons and maps them in real time to the 22-DOF robotic hand with a reported feedback latency of 2 to 3 milliseconds, alongside support for calibration, pausing, recording, and camera switching.

telegram · zaihuapd · Dec 28, 13:37

**「Background」** Dexterous robotic hands often require complex teleoperation and control interfaces to achieve high-precision manipulation tasks like pen-spinning, which demand low latency and fine-grained joint coordination.

**「Impact」** Researchers and developers working with the Dex5-S hardware can now utilize these open-source implementations to deploy low-latency, camera-based hand tracking and manipulation skills directly in their own systems.

**Tags**: `#robotics`, `#open source`, `#hardware`, `#computer vision`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vime v0.4.0: High-Performance, Reliable RL Training](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 9.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Scaling reinforcement learning for large language models introduces severe bottlenecks in distributed weight synchronization, rollout generation throughput, and train-rollout consistency. Existing pipelines often stall when synchronizing full model checkpoints or fail to maintain efficiency as policies rapidly evolve.

**「Solution」** vime v0.4.0 addresses these bottlenecks through distributed fully asynchronous rollouts that schedule requests in parallel across Ray nodes while preserving KV cache states during weight updates via vLLM's PipelineRL. To mitigate massive data transfer overheads during policy updates, the author notes that sparse delta weight synchronization transmits only modified values and their indices, reducing average payloads by 99.33% and dropping synchronization time significantly on Qwen3-30B-A3B. Furthermore, the release introduces online training support for DSpark and EAGLE3 draft models to maintain high acceptance rates as the policy changes, alongside diagnostic tools like Weight Checker and Trace Replay to detect and isolate train-rollout divergences across NVIDIA CUDA, Ascend NPU, and AMD ROCm platforms.

**「Takeaway」** By decoupling update coordination from tensor transport and enabling disaggregated sparse synchronization, vime v0.4.0 demonstrates that distributed RL training can achieve substantially higher throughput and reliability across heterogeneous hardware platforms.

**Tags**: `#reinforcement-learning`, `#distributed-systems`, `#vllm`, `#model-optimization`, `#speculative-decoding`

---

## Financial News

<a id="item-finance-news-1"></a>
### [A Look Back at Markets in 2026](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

Financial markets in 2026 navigated severe artificial intelligence sector volatility, a major oil supply disruption from the Iran war, and a shift in monetary policy by the Federal Reserve.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The turbulent year followed a period of surging technology valuations and changing economic conditions, leading the Federal Reserve to raise interest rates in September for the first time since 2023 to combat persistent inflation.

**「Impact」** Energy consumers faced higher fuel costs while investors contended with sharp pullbacks in major technology stocks and cryptocurrencies.

**Tags**: `#Stock Market`, `#Artificial Intelligence`, `#Energy Markets`, `#Federal Reserve`, `#Geopolitics`

---

<a id="item-finance-news-2"></a>
### [Trump Labels Federal Reserve U.S. Enemy Amid Demands for Lower Rates](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

U.S. President Donald Trump labeled the Federal Reserve the country's most dangerous enemy while renewing demands for lower interest rates following the central bank's rate hike to a range of 4% to 4.25% in December 2026.

rss · CNBC Finance · Dec 28, 14:33

**「Background」** The central bank raised its benchmark interest rate by 25 basis points \(a quarter of a percentage point\) in December 2026 to address inflation that stood at 3.7% in November, which remains above the Fed's 2% target.

**「Impact」** Persistent public friction between the executive branch and the central bank introduces uncertainty for investors regarding the future independence of U.S. monetary policy.

**Tags**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#Economy`

---

<a id="item-finance-news-3"></a>
### [US Pentagon Removes CXMT from Military List](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 8.0/10

The U.S. Department of Defense removed memory chipmaker ChangXin Memory Technologies \(CXMT\) from its "Chinese military company" list in compliance with a federal court ruling, according to a notice scheduled for publication on December 29.

telegram · zaihuapd · Dec 29, 01:50

**「Background」** The Pentagon stated that the delisting follows an August 18 ruling by the U.S. Court of Appeals for the District of Columbia Circuit in a lawsuit involving Hesai Technology, though the Defense Department noted it could still re-add the company under other legal grounds in the future.

**「Impact」** The regulatory shift eases trade and operational restrictions for the major Chinese semiconductor firm by removing a designation that previously warned American investors and businesses away from dealing with it.

**Tags**: `#U.S. Department of Defense`, `#CXMT`, `#Semiconductors`, `#Regulatory Policy`, `#U.S.-China Relations`

---
{% endraw %}
