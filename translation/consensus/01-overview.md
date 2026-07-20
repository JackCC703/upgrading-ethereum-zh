<!--
Source: https://eth2book.info/capella/part2/consensus/overview/
Upstream commit: e013f03c85a050f4fec6a3fa352672ddbdb197ce
Translation status: draft
-->

### 概览 <!-- /part2/consensus/overview/ -->

<div class="summary">

  - 节点和验证者是共识系统中的参与者。
  - 时隙和时段规定了共识系统中的时间节奏。
  - 区块和 attestation 是共识运转的“硬通货”。
  - 以太坊的共识协议由两个独立的共识协议组合而成。
  - “LMD-GHOST”主要负责提供活性。
  - “Casper FFG”负责提供最终确定性。
  - 两者合在一起，有时称为“Gasper”。

</div>

#### 引言

上一节从宏观角度介绍了区块链共识；这一节会把焦点收窄到以太坊的权益证明共识。我尽量沿着一条主线来讲：给出足够的信息，让大家能够理解整个机制，同时不一头扎进两旁繁密的技术细节中。那些“杂草丛”已经在[带注释的规范](/part3/)和其他章节里得到了充分探索；我也放入了一些链接，方便想离开主线、自己探索的读者继续深入。

首先，我们必须介绍后文会反复使用的一些以太坊专有术语。

##### 节点与验证者

以太坊网络中的主要参与者是_节点（node）_。节点的职责是验证共识，并与其他节点共同构成通信骨干网络。

共识则由_验证者（validator）_形成。不过，这个名字非常不符合实际——很有以太坊的风格——因为验证者其实并不负责“验证”任何东西；真正完成验证工作的是节点。每个验证者最初对应 32 ETH 的质押，并拥有自己的[私钥](/part2/building_blocks/signatures/#key-pairs)，与之对应的公钥就是它在协议中的身份。验证者依附在节点上，一个节点可以不托管任何验证者，也可以托管数百乃至数千个验证者。依附在同一个节点上的验证者并不会彼此独立行动，而是共享同一份对网络状态的看法。[^fn-validators-nodes]

[^fn-validators-nodes]: 讨论以太坊的去中心化程度时，最好始终记住这一点。比如，网络上有 600,000 个活跃验证者，远不等于网络上有 600,000 个彼此独立的参与者。节点数量，以及验证者在不同节点之间的分布情况，才是衡量以太坊去中心化程度时更有用的指标。

权益证明有一个不同于工作量证明的有趣特点：在 PoS 中，我们知道完整的验证者集合。也就是说，在任何时候，我们都有一份预计处于活跃状态的公钥完整列表。知道验证者集合后，我们就能判断参与者的投票何时达到多数，从而实现最终确定性。[^fn-accountable-safety-jargon]

[^fn-accountable-safety-jargon]: 用共识领域的术语来说，我们可以获得“可问责安全性（accountable safety）”。

##### 时隙与时段

以太坊的权益证明共识对时间有着严格的安排。这与工作量证明相比是一个重大变化：工作量证明与时间只有比较松散的关系——PoW 会设法让区块间隔的平均值保持稳定，但也仅此而已。

两个最重要的时间单位是_时隙（slot）_和_时段（epoch）_。一个时隙严格等于 [12 秒](/part3/config/configuration/#seconds_per_slot)；一个时段包含 [32 个时隙](/part3/config/preset/#slots_per_epoch)，也就是 6.4 分钟。无论网络上还发生着什么，时隙和时段都会按固定节奏持续向前推进，从不停歇。

##### 区块与 attestation

每个时隙都会有且只有一个验证者被[选中](/part3/helper/accessors/#get_beacon_proposer_index)，负责提出一个_区块（block）_。区块中[包含](/part3/containers/blocks/#beaconblockbody)对信标状态的更新，其中包括提议者已知的 attestation；此外还有[执行载荷](/part3/containers/execution/#executionpayload)，里面包含以太坊用户的交易。提议者通过 gossip 协议把区块传播给整个网络。

时隙也可能是空的：区块提议者也许离线了，也许提出了无效区块，又或者它提出的区块后来因链重组（reorg）而被移出了链。在一条运行良好的信标链上，这些情况不应该经常发生；不过，即使出现空时隙，协议也应当能够稳健运行。

每个时段中，每位验证者都有且只有一次机会，以 _attestation_ 的形式分享自己对网络状态的看法。一份 attestation [包含](/part3/containers/dependencies/#attestationdata)两类投票：一类投给链的_链头（head）_，供 LMD-GHOST 协议使用；另一类投给_检查点（checkpoint）_，供 Casper FFG 协议使用。attestation 同样会通过 gossip 传播给整个网络。与区块一样，attestation 可能由于各种原因缺失，而协议能在不同程度上容忍这种情况。粗略地说，参与 attestation 的验证者比例越低，共识的质量也会越差。[^fn-attestation-rate]

[^fn-attestation-rate]: [Beaconcha.in](https://beaconcha.in) 网站会按时段显示 attestation 参与率，也称为 Voting Participation。这个指标能够很好地反映网络的健康状况。参与率经常超过 99%；对于一个规模庞大的分布式共识协议来说，这是非常出色的表现。

设置时段，是为了把处理大量 attestation 的工作分散开来。每位验证者发出 attestation 时，实际上是在把自己看到的网络状态告诉其他所有验证者。如果大家同时这样做，就可能产生巨大的网络流量和处理负担。把 attestation 相关工作分散到一个时段的全部 32 个时隙中，可以降低资源占用。每个时隙中，发出 attestation 的各个委员会合计只包含全体验证者的 $\frac{1}{32}$。

协议通过一套针对验证者的奖励和惩罚机制，对区块和 attestation 的产出与准确性提供激励。这里暂时不必展开，因为后面有完整的[独立章节](/part2/incentives/)专门介绍这些内容。

##### 罚没机制（Slashing）

在工作量证明中，产生区块的成本很高。为了确保自己的区块被收入链中，矿工有很强的动力按照协议目标诚实行事。

在权益证明中，创建区块和 attestation 几乎不需要成本[^fn-nothing-at-stake]。因此，我们需要一种办法，防止攻击者利用这一点干扰网络。这正是_罚没机制（slashing）_的作用。如果验证者围绕区块或 attestation 作出冲突行为（equivocation），就会受到[罚没处罚](/part2/incentives/slashing/)：它们会被逐出验证者集合，并损失一部分质押。简单来说，冲突行为就是作出两种互相矛盾的表态。比如，在同一个时隙提出两个不同的区块；又或者，发出两份彼此不一致、任何诚实遵循协议的验证者都不会同时发出的 attestation。

[^fn-nothing-at-stake]: 这有时称为“无利害关系问题（nothing at stake problem）”。

#### 机器里的幽灵

基本术语介绍完之后，我们就可以开始勾勒以太坊真正采用的共识机制了。

以太坊的权益证明共识协议，实际上由两个独立的共识协议组合而成：LMD-GHOST[^fn-lmd-name] 和 Casper FFG[^fn-ffg-name]。为了构成我们为 Eth2 实现的共识协议，这两个机制被“用螺栓拧在了一起”；组合后的协议有时称为“Gasper”，这是一个把两者名称拼在一起的混成词。

[^fn-lmd-name]: “Latest Message Driven, Greedy Heaviest Observed Subtree”。到了专门介绍 [LMD-GHOST 的章节](/part2/consensus/lmd_ghost/#naming)，我会拆开解释这个名字。

[^fn-ffg-name]: “Casper the Friendly Finality Gadget”。同样，等进入专门介绍 [Casper FFG 的章节](/part2/consensus/casper_ffg/#naming)时，我会解释这个略显奇特的名字。

Gasper 把两者组合起来，是为了在活性和安全性方面兼得两者之长。简单来说，LMD-GHOST 提供逐个时隙的活性，让链持续运行；Casper FFG 则提供安全性，防止链发生长距离回退。LMD-GHOST 让我们能够持续产生一个接一个的区块，但它允许分叉，因此在形式化意义上并不安全。Casper FFG 会修改 LMD-GHOST 的分叉选择规则，定期为链“加持”最终确定性。不过，正如[前文所说](/part2/consensus/preliminaries/#ethereum-prioritises-liveness)，以太坊优先保证活性。因此，即使 Casper FFG 在某些情况下无法赋予链最终确定性，链仍会通过 LMD-GHOST 机制继续增长。

这种拼装起来的共识机制并不总是那么漂亮。有时，我们甚至能直接看出它的接缝；两种机制之间的相互作用也带来了一些微妙的问题，后面会[继续讨论](/part2/consensus/issues/)。不过，这很符合以太坊一贯的精神：它是一套切实可用的工程方案，而且在实践中表现不错。

##### 历史

Gasper 的详细历史与它的两个组成部分——LMD-GHOST 和 Casper FFG——各自的发展过程密不可分。后面的对应章节会分别回顾这些历史。不过，我们先在这里指出一点：Casper FFG 从来就没有被设计成一套独立的共识机制。

正如 [Casper FFG 论文](https://arxiv.org/abs/1710.09437)中所说：

> Casper the Friendly Finality Gadget 叠加在一种_提议机制（proposal mechanism）_之上 &ndash; 也就是一种负责提出区块的机制。

也就是说，系统底层已经有一套区块提议机制 &ndash; 这也意味着底层已经存在某种共识机制 &ndash; Casper FFG 再叠加在它之上，提供一种元共识，为区块链赋予最终确定性。

最初的计划，是把 Casper FFG 作为一个权益证明覆盖层，叠加在以太坊的工作量证明共识之上。Casper FFG 会定期为链赋予最终确定性 &ndash; 这是工作量证明链所缺少的性质 &ndash; 比如每 100 个区块进行一次。这原本是让以太坊逐步摆脱工作量证明的第一步。有了最终确定性保证，我们就可以降低工作量证明的区块奖励，进而降低全网总哈希算力，作为未来某个时候用完整权益证明取代挖矿之前的过渡步骤。

到 2017 年底，这套计划已经推进得相当深入。[EIP-1011](https://eips.ethereum.org/EIPS/eip-1011)，也就是 Hybrid Casper FFG，详细描述了其架构；甚至还有一个[测试网](https://hackmd.io/@aTTDQ4GiRVyyce6trnsfpg/Hk6UiFU7z?type=view)，并已于 2017 年 12 月 31 日[上线](https://web.archive.org/web/20230630135033/https://nitter.it/karl_dot_tech/status/947503029166546946)。

不过到了 2018 年初，这套计划被新的方案取代。以太坊虚拟机的带宽有限，限制了 EIP-1011 能够支持的验证者集合规模，进而导致最低质押要求高达 1500&nbsp;ETH；人们认为这并不理想。大约在同一时期，通往一套完整、扩展性高得多的权益证明协议的路径逐渐清晰，于是我们开始设计后来成为 Ethereum&nbsp;2.0 的方案。

由于 Casper FFG 本身具有通用性，它在这次重新设计后保留了下来，并被纳入 Ethereum&nbsp;2.0。只不过，它不再叠加在工作量证明之上，而是叠加在一种名为 LMD-GHOST 的新权益证明协议之上。

##### 最终确定性组件

我们说 Casper FFG 叠加在现有的区块提议机制之上，意思是它会接收一棵已经存在的区块树，再按照特定方式对其进行剪枝。Casper FFG 会让其中一些分支无法再被选择，从而修改底层区块树的分叉选择规则。

考虑下面这棵区块树。产生它的底层共识机制可以是工作量证明，也可以是权益证明中的 LMD-GHOST。

<a id="img_gasper_blocktree"></a>
<figure class="diagram" style="width: 70%">

![一棵包含三个分叉的区块树。](../images/diagrams/gasper-blocktree.svg)

<figcaption>

一棵任意的区块树，其中有三个分叉，也就是三条分支。区块 $I$、$E$ 或 $M$ 中的任何一个，都可能成为链的末端。（区块标签只是为了方便说明，并不代表特定的先后顺序。）

</figcaption>
</figure>

在这种情况下，候选链头区块有三个：$I$、$E$ 和 $M$。按照工作量证明的最长链规则，应该选择哪个链头一目了然：我们必须选择 M，因为它的区块高度最高，或者近似等价地说，它背后完成的工作量最大。换成 LMD-GHOST，仅凭图中的信息还无法选出链头；我们需要看到其他验证者的投票才能作出选择。

问题在于，从区块 $J$ 到 $M$ 的这条链可能来自攻击者。攻击者也许一直在秘密挖掘这条链，后来才在所谓的 51% 攻击中将它公布出来。工作量证明节点别无选择，只能通过链重组把 $M$ 设为链头。这样一来，它们就会采用攻击者的链，并可能因此遭受双花攻击。

Casper FFG 提供的最终确定性可以在这里帮上忙。假设区块 $D$ 被 Casper FFG 标记为已最终确定，这也会自动让区块 $A$、$B$ 和 $C$ 达到最终确定。最终确定会修改底层协议的分叉选择规则，把所有与区块 $D$ 竞争的分支 &ndash; 也就是那些包含非 $D$ 后代区块的分支 &ndash; 排除在外。换一种等价的说法：系统会剪掉这些分支，让已经最终确定的区块之前不再存在任何分叉。

<a id="img_gasper_blocktree_finalised"></a>
<figure class="diagram" style="width: 70%">

![同一棵区块树，其中一条分支上的区块达到最终确定之后的状态。](../images/diagrams/gasper-blocktree_finalised.svg)

<figcaption>

这仍是上面的那棵区块树，但现在区块 $D$ 已经最终确定。Casper FFG 的分叉选择规则要求忽略所有不包含区块 $D$ 的链，因此现在可以毫无歧义地确定，链头区块就是 $E$。

</figcaption>
</figure>

区块 $D$ 达到最终确定后，分叉选择规则必须忽略从区块 $F$ 和 $J$ 开始的分支。这样一来，候选链头区块只剩下 $E$。

从本质上说，Casper FFG 提供的最终确定性能够防止长距离链重组，也就是长距离回退。任何已经最终确定的区块，以及它的祖先区块，都永远不会被回退。不过，在以太坊对 Casper FFG 的实现中，我们必须为“永远”加上一项限定：“除非烧掉全部质押以太币的至少三分之一。”这就是权益证明链提供的经济最终确定性。

#### 结论

请回想一下，[这就是](/part2/consensus/)我们想逐个部分理解的那句话：

> 以太坊的权益证明（PoS）共识协议，是通过在分叉选择规则 LMD-GHOST 之上应用最终确定性组件 Casper FFG 构建而成的。LMD-GHOST 是“贪婪选择观察到的最重子树”（Greedy Heaviest-Observed Sub-Tree，GHOST）规则的一种变体，只考虑每位参与者最近一次投出的票（Latest Message Driven，LMD）。

到目前为止，我们花了一些时间了解共识协议是什么、能做什么，也简单接触了权益证明。我们讨论了最终确定性，还从宏观层面说明了 Casper FFG 如何作为一个“最终确定性组件”，叠加在充当区块提议机制的 LMD-GHOST 之上。

不过，还有许多工作没有完成。接下来的几节会进一步深入介绍 [LMD-GHOST](/part2/consensus/lmd_ghost/)、[Casper FFG](/part2/consensus/casper_ffg/)，以及两者如何组合成 [Gasper](/part2/consensus/gasper/) 协议。

#### 延伸阅读

关于这一切如何逐步组合到一起的历史，Vitalik 曾发布过一组精彩的[推文串](https://web.archive.org/web/20230630135150/https://nitter.it/VitalikButerin/status/1029900695925706753)。整理后的版本可以在[这里](https://web.archive.org/web/20180816143143/https://www.trustnodes.com/2018/08/16/vitalik-buterin-tells-story-race-vlad-zamfir-implement-proof-stake-casper)和[这里](https://hackmd.io/@liangcc/BJZDR1mIX?type=view)找到。他也简单谈到了弱主观性，我们会在[后文](/part2/validator/weak_subjectivity/)处理这个问题。

[权益证明常见问题（Proof of Stake FAQ）](https://web.archive.org/web/20231109183738/https://vitalik.ca/general/2017/12/31/pos_faq.html)依然是一份很好的入门资料，涵盖了后文将要讨论的许多主题。

Joachim Neu 的演讲[《以太坊权益证明共识问题的缘由与解决方式》](https://www.youtube.com/watch?v=2nMS-TK_tMw)（*The Why and How of PoS Ethereum's Consensus Problem*，发表于 ETHconomics，Devconnect 2022）以非常易懂的方式分析了可用性&ndash;最终确定性之间的权衡，以及以太坊如何设法处理这种权衡。等讲到 [Gasper 协议](/part2/consensus/gasper/)时，我们还会再次讨论“嵌套账本（nested ledgers）”这一概念。
