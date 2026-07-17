# 上游版本记录

## 当前翻译基线

| 项目 | 值 |
| --- | --- |
| 原仓库 | [`benjaminion/upgrading-ethereum-book`](https://github.com/benjaminion/upgrading-ethereum-book) |
| 分支 | `capella` |
| Commit | [`e013f03c85a050f4fec6a3fa352672ddbdb197ce`](https://github.com/benjaminion/upgrading-ethereum-book/commit/e013f03c85a050f4fec6a3fa352672ddbdb197ce) |
| Commit 日期 | 2026-01-13 |
| 原书协议基线 | `ethereum/consensus-specs` `v1.3.0` |
| 首期翻译范围 | Part 2 → Consensus |
| 记录日期 | 2026-07-17 |

Consensus 原文入口：<https://eth2book.info/capella/part2/consensus/>

## 为什么锁定版本

原书按以太坊升级版本维护，作者也明确提醒部分内容会过时。如果在翻译期间不断跟随上游变化，译文将失去可复现的参照。因此第一阶段锁定上述 commit，所有译文都能追溯到同一份英文原文。

协议的新变化通过“译者注”补充，并附当前一手来源；它们不会静默替换作者在 Capella 版本中的原始叙述。

## 上游同步策略

1. 完成一个小节的初译与审阅后，再检查该小节是否有上游变化。
2. 记录上游差异，并判断它属于勘误、补充说明还是协议版本变化。
3. 若需要采用新的原文 commit，在本文件追加一条记录，不覆盖旧记录。
4. 已发布译文继续保留其原始基线信息。

## 本地参考副本

工作目录中可以保留英文源码的独立 checkout，用于逐段比较和查看图片、脚注及链接。该目录必须被中文仓库忽略，不能把上游完整源码误提交为本项目内容。

建议为英文 checkout 保留两个 remote：

- `origin`：译者自己的 fork；
- `upstream`：`https://github.com/benjaminion/upgrading-ethereum-book.git`。
