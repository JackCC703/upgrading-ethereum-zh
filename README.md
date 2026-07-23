# Upgrading Ethereum 中文翻译

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Translation status](https://img.shields.io/badge/status-consensus_draft_available-brightgreen.svg)](#项目状态)

这是 Ben Edgington（[@benjaminion](https://github.com/benjaminion)）所著
[*Upgrading Ethereum*](https://eth2book.info/latest/) 的非官方中文翻译项目。

项目目前从 **Part 2: Technical Overview** 中的 **Consensus** 章节开始翻译，目标是在忠实保留原文技术含义的前提下，帮助中文读者理解以太坊权益证明共识、LMD-GHOST、Casper FFG 与 Gasper 的设计。

> [!IMPORTANT]
> 原作者已提醒：书中相当一部分内容基于较早的协议版本。Consensus 章节仍基本准确，适合作为共识机制设计的入门材料，但本译文不能替代最新的以太坊规范。涉及当前协议行为时，请以 [`ethereum/consensus-specs`](https://github.com/ethereum/consensus-specs) 为准。

## 阅读译文

当前已发布 Consensus 前四个小节的中文初稿：

- [在线阅读 PDF](upgrading-ethereum-consensus-zh.pdf)（42 页）
- [直接下载 PDF](https://raw.githubusercontent.com/JackCC703/upgrading-ethereum-zh/main/upgrading-ethereum-consensus-zh.pdf)
- [按小节阅读 Markdown 译文](translation/consensus/)

> [!NOTE]
> 这是阶段性成果，只包含 Preliminaries、Overview、LMD-GHOST 和 Casper FFG，并非整本书或完整 Consensus 章节的中文翻译。当前译文状态为初稿，欢迎提出技术与语言方面的改进建议。

## 项目状态

Consensus 前四个小节已完成中文初稿，并已制作原书风格的 PDF。Gasper、Issues and Fixes 与 Weak Subjectivity 尚未开始。

第一阶段只包含 Consensus 章节：

| 小节 | 状态 | 译文 |
| --- | --- | --- |
| Preliminaries / 预备知识 | 中文初稿完成 | [阅读](translation/consensus/00-preliminaries.md) |
| Overview / 概览 | 中文初稿完成 | [阅读](translation/consensus/01-overview.md) |
| LMD-GHOST | 中文初稿完成 | [阅读](translation/consensus/02-lmd-ghost.md) |
| Casper FFG | 中文初稿完成 | [阅读](translation/consensus/03-casper-ffg.md) |
| Gasper | 未开始 | - |
| Issues and Fixes | 未开始 | - |
| Weak Subjectivity | 未开始 | - |

## 原作、版本与授权

- 原作：[*Upgrading Ethereum*](https://eth2book.info/latest/)
- 原作者：Ben Edgington（[@benjaminion](https://github.com/benjaminion)）
- 原仓库：[`benjaminion/upgrading-ethereum-book`](https://github.com/benjaminion/upgrading-ethereum-book)
- 翻译授权说明：[Issue #46](https://github.com/benjaminion/upgrading-ethereum-book/issues/46)
- 当前翻译基线：`capella` 分支，commit [`e013f03`](https://github.com/benjaminion/upgrading-ethereum-book/commit/e013f03c85a050f4fec6a3fa352672ddbdb197ce)
- 原书版本说明：Capella 版，主要对应 `consensus-specs` `v1.3.0`

本项目是对原作的中文翻译与改编，不是原作者或以太坊基金会发布的官方中文版本。译文会明确标注翻译和必要的译者注，不会暗示原作者为译文背书。

## 翻译原则

1. **忠实优先**：不为了语言流畅而改变技术含义、论证关系或作者观点。
2. **术语一致**：统一使用 [`GLOSSARY.md`](GLOSSARY.md) 中的术语；未确定的术语保留英文并标记讨论。
3. **区分原文与更新**：协议已经变化时，不静默改写原文，而是保留原意并用明确的“译者注”说明。
4. **保留可追溯性**：每个译文文件记录对应的英文小节、来源链接和基线 commit。
5. **面向技术读者**：算法名、规范类型、函数名和代码标识符原则上保留英文原文。

详细约定见 [`docs/TRANSLATION_GUIDE.md`](docs/TRANSLATION_GUIDE.md)。

## 仓库结构

```text
.
├── README.md                   # 项目介绍和翻译进度
├── GLOSSARY.md                 # 中英文术语表
├── CONTRIBUTING.md             # 参与和审阅方式
├── LICENSE                     # CC BY-SA 4.0 完整许可证
├── upgrading-ethereum-consensus-zh.pdf
│                               # Consensus 前四节中文初稿 PDF
├── docs/
│   ├── TRANSLATION_GUIDE.md    # 翻译与格式规范
│   └── UPSTREAM.md             # 原文版本和同步记录
└── translation/
    ├── README.md               # 译文目录与进度
    └── consensus/              # Consensus 分节中文译文
```

本地英文源码副本只用于逐段核对，不属于中文仓库的发布内容。

## 参与方式

参与翻译或审阅前请先阅读 [`CONTRIBUTING.md`](CONTRIBUTING.md) 和 [`GLOSSARY.md`](GLOSSARY.md)。当前优先审阅已完成的四个小节，包括技术准确性、术语一致性和中文表达；后续正文将按章节顺序继续推进。

## 许可证

原作与本中文翻译均采用 [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/)（CC BY-SA 4.0）许可证。

转载或改编本译文时，请保留原作者与译者署名、原作链接、许可证链接，注明所做修改，并以相同许可证发布衍生内容。完整条款见 [`LICENSE`](LICENSE)。
