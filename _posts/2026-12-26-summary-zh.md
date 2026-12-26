---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 30 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [vLLM 发布 v0.36.0 版本，带来全新模型、多硬件优化与量化升级](#item-tech-news-1) ⭐️ 9.0/10
2. [谷歌发现 Debian anacron 软件包藏有 root 权限后门](#item-tech-news-2) ⭐️ 9.0/10
3. [Freenet 1.0 发布：采用 Rust 重写的去中心化网络项目](#item-tech-news-3) ⭐️ 8.0/10
4. [NixOS 论坛讨论笔记本发现的伪装成更新服务的后门事件](#item-tech-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM 发布 v0.36.0 版本，带来全新模型、多硬件优化与量化升级](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 9.0/10

vLLM 发布 v0.36.0 版本，包含来自 427 位贡献者的 1,055 项提交。该版本引入了对 Qwen4 MoE、Amazon-FMR Ergo、Molmo3 等新模型及多模态架构的支持，并针对 NVIDIA（如 Hopper 架构上的 FlashAttention 4 原生 FP8-KV 注意力、GLM-5.3-Flash 解码吞吐量提升）、AMD ROCm（升级 PyTorch 2.14 与 AITER）以及 Intel XPU 实现了硬件加速。此外，新版本还扩展了 NVFP4 KV 缓存优化、Rust 前端 API 功能以及更完善的容器与 Python 轮子包支持。

github · khluu · 12月25日 10:21

**「背景介绍」** vLLM 是一个广泛使用的开源大语言模型及人工智能推理引擎，旨在通过高吞吐量和显存优化技术（如 PagedAttention）提升推理性能。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#software engineering`, `#computer systems`

---

<a id="item-tech-news-2"></a>
### [谷歌发现 Debian anacron 软件包藏有 root 权限后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

谷歌安全团队在审计 Debian 软件包时，发现 anacron 软件包被植入可执行 root 权限代码的后门。该后门影响 2.3-46 至 2.3-53 版本，隐藏在自 2025 年 12 月起的一项错误修复代码中，允许攻击者运行特定的 4 KB 载荷。谷歌团队已在本地验证该后门可用，并于 12 月 23 日向 Debian 进行了通报。

telegram · zaihuapd · 12月25日 04:40

**「背景」** anacron 是类 Unix 系统中用于在系统未持续开机时运行定期任务的工具，通常作为系统服务以高权限运行。软件包在开源发行版中的维护依赖于上游及打包者的持续审计。

**「影响」** 使用受影响版本 Debian anacron 软件包的系统面临高危漏洞风险，攻击者可能借此获得 root 权限。相关用户和管理员应密切关注 Debian 的官方安全更新并及时升级软件包。

**标签**: `#security`, `#debian`, `#linux`, `#vulnerability`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 发布：采用 Rust 重写的去中心化网络项目](https://freenet.org/about/news/freenet-1-0/) ⭐️ 8.0/10

由 Ian Clarke 创建的去中心化网络项目 Freenet 已正式发布 1.0 版本。该版本完成了使用 Rust 语言进行的重大架构重写。Freenet 旨在作为一个去中心化的万维网替代方案运行。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景信息」** Freenet 最初由 Ian Clarke 于 1999 年在爱丁堡大学开发，是一个用于信息存储和检索的去中心化系统。其早期版本采用 Java 编写，原项目于近年更名为 Hyphanet，而名为 Locutus 的后续项目则转而采用了 Freenet 这一名称。

**「社区讨论」** 社区评论指出，虽然该平台采用 WebAssembly 令人瞩目，但有用户反馈其安装和卸载过程较为繁琐且具侵入性，甚至留下了需要手动清理的 root 权限符号链接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51052051">Freenet 1 . 0 | Hacker News</a></li>

</ul>
</details>

**标签**: `#networking`, `#rust`, `#open source`, `#decentralization`

---

<a id="item-tech-news-4"></a>
### [NixOS 论坛讨论笔记本发现的伪装成更新服务的后门事件](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

NixOS 论坛上的一则讨论引起了社区对软件供应链安全和不受信任的安装脚本的关注，用户在一个 NixOS 笔记本电脑上发现了一个伪装成 Nix 更新服务的后门。社区分析表明，该漏洞源于使用未经审查的第三方脚本或软件包，而非 NixOS 系统本身的固有缺陷。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**「背景」** NixOS 是一个基于 Nix 包管理器的 Linux 发行版，主打声明式配置和可重现构建。近年来，通过互联网直接执行未经审查的第三方安装脚本（例如通过 curl 下载并运行）已成为各类操作系统中常见的安全隐患。

**「社区讨论」** 评论者指出，此类事件通常是由通过管道执行远程脚本（如 curl \| sh）的习惯导致的，且该后门使用静态链接的 Go 二进制文件，并不针对 NixOS 特性本身。多位用户强调，这反映了现代软件供应链中普遍存在的安全风险，与具体使用哪款 Linux 发行版关系不大。

**标签**: `#Security`, `#NixOS`, `#Supply Chain`, `#Linux`

---
{% endraw %}
