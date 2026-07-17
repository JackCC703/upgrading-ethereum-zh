# 术语表

本文件用于统一 Consensus 章节中的技术术语。它是翻译开始前的初始约定，仍可通过 Issue 或 Pull Request 讨论调整。

## 使用规则

- 首次出现的重要概念写作“中文（English）”。
- 算法名、协议名和缩写通常保留英文。
- 规范中的类型、字段、函数和常量不翻译，并使用反引号标记。
- 标记为“待确认”的条目在定稿前优先保留英文，避免过早形成不一致译法。

## 已采用术语

| English | 中文 | 说明 |
| --- | --- | --- |
| Beacon Chain | 信标链 | 专有名称 |
| consensus | 共识 |  |
| consensus layer | 共识层 | 缩写为 CL 时保留 CL |
| validator | 验证者 |  |
| slot | 时隙 |  |
| epoch | 时段 | 首次出现保留 `epoch` |
| checkpoint | 检查点 |  |
| fork choice | 分叉选择 | 指 fork-choice rule 时译为“分叉选择规则” |
| finality | 最终确定性 | 根据语境可写作“达到最终确定” |
| finalized | 已最终确定 | 修饰 checkpoint 或 block |
| liveness | 活性 | 分布式系统性质 |
| safety | 安全性 | 分布式系统性质，不译为“安全防护” |
| proof of stake | 权益证明 | 首次出现可标注 PoS |
| supermajority | 超级多数 | 通常指至少三分之二权重 |
| LMD-GHOST | LMD-GHOST | 不翻译算法名 |
| Casper FFG | Casper FFG | 不翻译协议名 |
| Gasper | Gasper | 不翻译协议名 |
| weak subjectivity | 弱主观性 |  |

## 待确认术语

以下条目需要结合具体段落和中文社区惯例确认：

| English | 候选写法 | 需要确认的问题 |
| --- | --- | --- |
| attestation | 证明 / 见证消息 | 是否统一译名，还是保留 `attestation` |
| attester | 证明者 / 见证者 | 需与 `attestation` 保持一致 |
| justify / justified | 确证 / 已确证 | 需避免与普通“证明”混淆 |
| justification | 确证 | 需结合 Casper FFG 语境审阅 |
| slashing | 罚没 | 区分机制、事件与处罚结果 |
| equivocation | 冲突投票 / 重复签名 | 根据具体攻击或投票语境选择 |
| proposer boost | 提议者增强 / proposer boost | 是否保留机制英文名 |
| reorganisation / reorg | 链重组 | 简写 `reorg` 首次出现时保留 |

## 术语变更原则

修改已采用术语时，请说明：

1. 变更涉及的具体语境；
2. 以太坊规范或中文社区中的使用证据；
3. 是否需要同步修改已有译文。
