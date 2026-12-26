---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

{% raw %}
> From 30 items, 4 important content pieces were selected

---

**Technology News**
1. [vLLM v0.36.0 Released with New Model Architectures, Multimodal Additions, and Hardware Optimizations](#item-tech-news-1) ⭐️ 9.0/10
2. [Google Discovers Root-Level Backdoor in Debian's Anacron Package](#item-tech-news-2) ⭐️ 9.0/10
3. [Freenet 1.0 Released as a Rust Rewrite](#item-tech-news-3) ⭐️ 8.0/10
4. [NixOS Forum Discussion Highlights Risks of Untrusted Installation Scripts](#item-tech-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 Released with New Model Architectures, Multimodal Additions, and Hardware Optimizations](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 9.0/10

vLLM v0.36.0 introduces extensive updates featuring 1,055 commits from 427 contributors, adding support for new model architectures and multimodal capabilities like Qwen4 MoE, Amazon-FMR Ergo, and Molmo3. The release brings advanced KV cache quantizations including native FP8-KV attention via FlashAttention 4 on Hopper SM90, NVFP4 KV cache support, and major performance optimizations across NVIDIA, AMD ROCm, and Intel XPU hardware platforms. Additionally, the update expands the Rust frontend with Anthropic API support, adds new packaging options such as cp311-abi3 wheel tagging, and delivers specialized hardware-accelerated decode optimizations.

github · khluu · Dec 25, 10:21

**「Background」** vLLM is an open-source high-throughput, memory-efficient inference and serving engine for large language models that relies on PagedAttention to manage KV cache memory. Major releases regularly expand hardware acceleration backends, low-precision quantization formats, and support for emerging state-of-the-art transformer and mixture-of-experts architectures.

**Tags**: `#artificial intelligence`, `#machine learning`, `#open source`, `#software engineering`, `#computer systems`

---

<a id="item-tech-news-2"></a>
### [Google Discovers Root-Level Backdoor in Debian's Anacron Package](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

Google's security team discovered a root-level backdoor hidden inside a bug fix within Debian's anacron package, affecting versions 2.3-46 through 2.3-53. The backdoor, present since December 2025, allows attackers to execute a specific 4 KB payload with root privileges, though the exact payload content remains unknown and is suspected to load further code. Google locally verified the vulnerability and reported it to Debian on December 23.

telegram · zaihuapd · Dec 25, 04:40

**「Background」** Anacron is a standard utility used on Unix-like operating systems to execute commands periodically, typically used on systems that do not run 24 hours a day to handle routine maintenance tasks usually managed by cron.

**「Impact」** Administrators running affected Debian versions of anacron face a severe remote or local privilege escalation risk because the compromised package can execute arbitrary code with root permissions.

**Tags**: `#security`, `#debian`, `#linux`, `#vulnerability`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 Released as a Rust Rewrite](https://freenet.org/about/news/freenet-1-0/) ⭐️ 8.0/10

Freenet 1.0 has been released as a decentralized replacement for the World Wide Web, developed as a Rust rewrite by original creator Ian Clarke.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Background」** The original Freenet system was initially developed by Ian Clarke in 1999 as a decentralized information storage and retrieval platform designed to offer anonymous publishing and retrieval.

**「Installation and Process Management Complications」** Users evaluating the new software have reported invasive behavior during removal, noting that background services continued running after uninstallation attempts and left behind root-owned symbolic links that required manual cleanup.

**「Community Discussion」** Commenters noted that the modern Freenet succeeds earlier Java-based implementations and the Locutus project, while expressing mixed views on its anonymity guarantees, WebAssembly ABI design, and current local service management friction.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51052051">Freenet 1 . 0 | Hacker News</a></li>

</ul>
</details>

**Tags**: `#networking`, `#rust`, `#open source`, `#decentralization`

---

<a id="item-tech-news-4"></a>
### [NixOS Forum Discussion Highlights Risks of Untrusted Installation Scripts](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

A discussion on the NixOS forums regarding a discovered backdoor disguised as a Nix update service prompted community concern over software supply chain security. Commenters pointed out that the incident appears to stem from running untrusted installation scripts rather than a vulnerability in NixOS itself.

hackernews · aendruk · Dec 25, 14:59 · [Discussion](https://news.ycombinator.com/item?id=51050196)

**「Background」** NixOS is a Linux distribution built around the Nix package manager, which uses declarative configurations and a purely functional package management approach to ensure reproducible builds and system states.

**「Community Discussion」** Commenters debated whether the compromise highlights broader supply chain risks, with several noting that executing unverified scripts from the internet poses a danger to any Linux distribution, regardless of its specific package management design.

**Tags**: `#Security`, `#NixOS`, `#Supply Chain`, `#Linux`

---
{% endraw %}
