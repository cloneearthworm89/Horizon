---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

{% raw %}
> From 35 items, 11 important content pieces were selected

---

**Technology News**
1. [NIST and US Agencies Set Aggressive Post-Quantum Cryptography Transition Deadlines](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird Web Browser Releases Windows Alpha Version](#item-tech-news-2) ⭐️ 8.0/10
3. [China Announces First Mandatory National Standard for L2 Driver Assistance](#item-tech-news-3) ⭐️ 8.0/10
4. [An Intuitive and Visual Guide Explaining How Large Language Models Work](#item-tech-news-4) ⭐️ 7.0/10
5. [Fingerprinting Terminal Emulators Using Crafty Escape Sequences](#item-tech-news-5) ⭐️ 7.0/10
6. [ByteDance Plans Seedance 3.0 Release Around 2027 Spring Festival](#item-tech-news-6) ⭐️ 7.0/10
7. [Qwen Releases Qwen-Image-3.5 Image Generation and Editing Model](#item-tech-news-7) ⭐️ 7.0/10
8. [RTX 40-Series GPU Core Unlocking Tool Released](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [Fed Officials Signal More Rate Hikes Ahead](#item-finance-news-1) ⭐️ 9.0/10
2. [China Issues Ten Rules Regulating Food Delivery Subsidies](#item-finance-news-2) ⭐️ 8.0/10
3. [Taobao Flash Sale and Meituan Fined for Business Violations](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NIST and US Agencies Set Aggressive Post-Quantum Cryptography Transition Deadlines](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

Five US government agencies issued a joint statement urging an accelerated migration to post-quantum cryptography, accompanied by updated guidance from the National Institute of Standards and Technology \(NIST\). Elliptic curve algorithms smaller than 384 bits are now deprecated and will be disallowed after December 31, 2027. Additionally, algorithms such as RSA and elliptic curve cryptography using P-384 or larger curves are scheduled for deprecation after the end of 2028 and planned prohibition after the end of 2032.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Background」** Organizations and governments are preparing for the eventual arrival of cryptographically relevant quantum computers capable of breaking widely used legacy public-key encryption algorithms. NIST has been standardizing post-quantum cryptographic algorithms to replace vulnerable asymmetric schemes like RSA and traditional elliptic curve cryptography.

**「Impact」** Software developers and security professionals must audit their systems and begin planning transitions away from smaller elliptic curves and legacy algorithms well ahead of the 2027 and 2028 deadlines.

**「Community Discussion」** Commenters debated whether the accelerated timelines represent a realistic schedule or an overly aggressive mandate, with some questioning the feasibility of updating core infrastructure rapidly while others noted the specificity of the newly targeted algorithm classes.

**Tags**: `#cryptography`, `#security`, `#post-quantum`, `#nist`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [Ladybird Web Browser Releases Windows Alpha Version](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

The independent Ladybird web browser project has released a Windows alpha version, expanding its platform support beyond macOS and Linux. Built from scratch without using Chromium or Gecko, the browser provides a completely independent rendering engine. Initial testing indicates that the application consumes approximately 112MB of RAM on startup and scales up during heavy media playback.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird originated as an experimental HTML viewer within the SerenityOS project before spinning off into a standalone, cross-platform web browser engine. Most modern mainstream browsers rely on either Google's Blink, Apple's WebKit, or Mozilla's Gecko engines.

**「Impact」** Windows developers and users can now test and run the independent browser engine natively, providing an alternative ecosystem free from major commercial tracking and search monetization deals.

**「Community Discussion」** Commenters praised the project's independence and privacy stance, noting that it made no immediate outbound network requests upon launch. Users also discussed initial memory usage metrics and the ability to run extensions such as uBlock Origin.

**Tags**: `#browsers`, `#software engineering`, `#open source`, `#windows`, `#web engines`

---

<a id="item-tech-news-3"></a>
### [China Announces First Mandatory National Standard for L2 Driver Assistance](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 8.0/10

China's State Administration for Market Regulation announced the release of the first mandatory national standard for L2 driver assistance systems, GB 47955-2026, set to take effect on January 1, 2027. The standard classifies these systems into three types: basic single-lane, basic multi-lane, and navigation driving assistance. It establishes strict requirements for driver state detection, human-computer interaction, and data recording, while incorporating typical domestic road testing scenarios such as construction zone recognition and roundabout navigation.

telegram · zaihuapd · Dec 30, 13:38

**「Background」** Previously, L2 driver assistance features in China developed rapidly under a patchwork of industry guidelines and manufacturer-specific definitions, lacking a unified mandatory safety standard to legally demarcate responsibility boundaries between drivers and automated systems. Regulators introduced this standard to address safety concerns and standardize testing protocols across the rapidly growing intelligent connected vehicle market.

**「Impact」** Automakers manufacturing or selling L2 systems in China must ensure their software, hardware, human-machine interfaces, and data logging capabilities comply with GB 47955-2026 prior to the January 1, 2027 implementation deadline.

**Tags**: `#autonomous driving`, `#regulation`, `#artificial intelligence`, `#automotive systems`, `#machine learning`

---

<a id="item-tech-news-4"></a>
### [An Intuitive and Visual Guide Explaining How Large Language Models Work](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

Jonathan Huang published an educational, visually driven guide explaining the inner workings of Large Language Models. The guide illustrates sequential processes within LLMs, though commenters noted it omits deep technical explanations of how models are trained and how gradients are computed.

hackernews · jonathanhuang · Dec 30, 16:38 · [Discussion](https://news.ycombinator.com/item?id=51120884)

**「Background」** Explaining the internal mechanics of transformer-based language models to non-specialists has been the subject of several popular text and visual guides, such as Stephen Wolfram's 2023 essay on ChatGPT.

**「Community Discussion」** Hacker News readers praised the guide's visual presentation quality, comparing it favorably to traditional textbooks. However, some commenters pointed out that omitting gradient computation and training mechanics leaves a gap in explaining why LLMs are structured the way they are.

**Tags**: `#artificial intelligence`, `#machine learning`, `#large language models`, `#educational`

---

<a id="item-tech-news-5"></a>
### [Fingerprinting Terminal Emulators Using Crafty Escape Sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A technical conference talk explores how terminal emulators can be fingerprinted and leak information when subjected to kilobytes of carefully crafted escape sequences. The presentation covers techniques for identifying software characteristics through these terminal responses.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** Terminal emulators traditionally process ANSI escape sequences to handle text formatting, cursor positioning, and window queries. Differences in how individual terminal implementations respond to or time these sequences can reveal underlying software and configuration details.

**「Community Discussion」** Commenters noted that terminal identification can also rely on Unicode width measurements or Cursor Position Report response latencies. While some practitioners discussed practical use cases for knowing user fonts, others criticized automated heuristics as potential privacy concerns.

**Tags**: `#terminal-emulators`, `#security`, `#fingerprinting`, `#developer-tools`

---

<a id="item-tech-news-6"></a>
### [ByteDance Plans Seedance 3.0 Release Around 2027 Spring Festival](https://mp.weixin.qq.com/s/RUAZOS9RDUhlirSf-TL_8w) ⭐️ 7.0/10

ByteDance plans to release its Seedance 3.0 video generation model around the 2027 Spring Festival, featuring a larger parameter scale and enhanced agent capabilities. The new model was initially designed to combine generation and editing, allowing users to generate videos using short instructions and modify them progressively through dialogue. While reports indicated that Seedance's annualized recurring revenue approached $4.5 billion in the second half of the year before pulling back due to production reductions by domestic comic-drama companies, a Volcano Engine representative stated that the revenue data is inaccurate.

telegram · zaihuapd · Dec 30, 09:39

**「Background」** Seedance is a video generation model developed by ByteDance, with overseas markets accounting for over half of its revenue.

**「Impact」** Users and developers relying on Seedance can expect expanded conversational editing features and stronger agent capabilities once version 3.0 launches around the 2027 Spring Festival.

**Tags**: `#artificial intelligence`, `#video generation`, `#ByteDance`, `#machine learning`, `#industry news`

---

<a id="item-tech-news-7"></a>
### [Qwen Releases Qwen-Image-3.5 Image Generation and Editing Model](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

On December 30, Qwen released the Qwen-Image-3.5 model, introducing capabilities for text-to-image generation, image-to-image processing, and multi-round editing. According to official claims, the model maintains pixel-level consistency across more than 100 editing rounds, accepts up to 10 reference images, provides native RGBA transparent output, and supports text rendering in dozens of languages. Pricing is set at $0.008 per input image for both 1K and 2K resolutions, with output pricing at $0.012 per 1K image and $0.024 per 2K image.

telegram · zaihuapd · Dec 30, 09:56

**「Background」** AI image generation models have increasingly expanded beyond simple text-to-image synthesis into multi-round editing and precise reference image handling, aiming to maintain visual consistency over iterative user modifications.

**「Impact」** Developers and creators can now utilize Qwen-Image-3.5 for complex, multi-step image editing workflows and transparent asset creation, with tiered pricing based on resolution and input-output operations.

**Tags**: `#artificial intelligence`, `#machine learning`, `#image generation`, `#computer vision`, `#open source`

---

<a id="item-tech-news-8"></a>
### [RTX 40-Series GPU Core Unlocking Tool Released](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

An open-source GitHub tool named nv-uefi-unlocker successfully unlocks soft-disabled compute cores on RTX 40-series graphics cards without physical hardware modifications or VBIOS flashing. Community tests show the tool increases core counts by 20% on the RTX 4050 mobile variant—bringing it to 3,072 cores and yielding a 13% benchmark gain—while also enabling unlocks on RTX 4080 and RTX 4090 cards. The modification works during the UEFI phase by altering temporary registers and reverts to factory settings upon power loss, though it requires disabling secure boot and cannot bypass physical fuses or alter VRAM specifications.

telegram · zaihuapd · Dec 31, 00:00

**「Background」** GPU manufacturers often segment product lineups by using the same physical silicon die for multiple product tiers, disabling a subset of compute units via software or hardware fuses to create lower-cost variants. Hardware enthusiasts have historically attempted "core unlocking" exploits to reactivate these disabled units and reclaim performance.

**「Impact」** Users who apply the nv-uefi-unlocker tool must disable secure boot on their systems, which lowers overall platform security in exchange for potential GPU performance gains.

**Tags**: `#hardware`, `#gpu`, `#open source`, `#computer systems`, `#nvidia`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed Officials Signal More Rate Hikes Ahead](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Federal Reserve meeting minutes show officials expect further interest rate hikes due to persistent inflation, with some open to aggressive half-percentage-point moves. Officials recently raised the key overnight borrowing rate to a range of 4% to 4.25%.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** The Federal Open Market Committee sets monetary policy to manage inflation and economic growth, having raised its collective estimate of the neutral interest rate—the rate that neither restricts nor boosts growth—to 3.4%.

**「Impact」** Investors and financial markets face ongoing volatility as traders price in additional interest rate hikes and anticipate slower economic growth through 2027.

**Tags**: `#Federal Reserve`, `#Interest Rates`, `#Inflation`, `#Monetary Policy`

---

<a id="item-finance-news-2"></a>
### [China Issues Ten Rules Regulating Food Delivery Subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China's State Administration for Market Regulation published ten new rules on December 30, 2026, prohibiting food delivery platforms from forcing merchants and couriers to bear subsidy costs or using long-term, large-scale subsidies to restrict competition.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The market regulator stated that previous platform practices involving aggressive subsidies and price competition had harmed the interests of merchants, delivery workers, and consumers while fueling irrational market behavior.

**Tags**: `#regulatory policy`, `#food delivery`, `#market regulation`, `#antitrust`

---

<a id="item-finance-news-3"></a>
### [Taobao Flash Sale and Meituan Fined for Business Violations](https://www.jfdaily.com/sgh/detail?id=4121688) ⭐️ 7.0/10

Local market regulators fined Taobao Flash Sale and Meituan 2 million RMB each for unauthorized merchant management and forced participation in group-buying features.

telegram · zaihuapd · Dec 30, 09:01

**「Background」** Regulators penalized Taobao for taking over core merchant operating rights without agreement, and Meituan for ignoring complaints about merchants being forced into discount programs.

**Tags**: `#Regulation`, `#E-commerce`, `#Meituan`, `#Taobao`, `#Antitrust`

---
{% endraw %}
