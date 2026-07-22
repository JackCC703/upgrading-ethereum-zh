<!--
Source: https://eth2book.info/capella/part2/consensus/casper_ffg/
Upstream commit: e013f03c85a050f4fec6a3fa352672ddbdb197ce
Translation status: draft
-->

### Casper FFG <!-- /part2/consensus/casper_ffg/ -->

<div class="summary">

  - Casper FFG 为 Eth2 共识协议增加了最终确定性。
  - 它作为覆盖层运行在 LMD-GHOST 共识之上，并修改 LMD-GHOST 的分叉选择规则。
  - 在异步网络中，只要发生故障或作恶的验证者少于 $\frac{1}{3}$，Casper FFG 就能提供经典意义上的安全性。
  - 即使超过 $\frac{1}{3}$ 的验证者作恶，罚没机制（slashing）仍能让 Casper FFG 提供可问责安全性（accountable safety），也就是经济最终确定性。

</div>

#### 引言

解释 Casper FFG 基本运行机制 &ndash; 也就是它*如何*工作 &ndash; 的文章已经很多了，但很少有人说明它*为什么*有效。希望读完这一节时，你不仅知道 Casper FFG 怎样运行，也能真正理解它为什么能发挥作用。

Casper FFG 的机制并不十分复杂。不过，阅读后文时请始终记住，它之所以有效，归根结底依靠两个重要思想。第一个是两阶段提交（two-phase commit），也就是确证（justification）和最终确定；第二个是可问责安全性。

两阶段提交为 Casper FFG 提供了经典共识中的安全性。它让我们能够宣布一个区块已经最终确定，并确信任何诚实验证者都不会回退这个区块。不过，这项保证只有在诚实验证者控制超过三分之二质押时才能成立，而我们不能假设这个条件永远都能满足。

在此基础上，Casper FFG 还为超过三分之一验证者不诚实的情况提供了一项额外保证，称为可问责安全性。如果链上出现相互冲突的最终确定结果，至少三分之一的质押以太币会被烧毁。协议通过罚没违反两条 Casper 戒律（Casper commandments）中任何一条的验证者，来执行这项保证。

#### 概览

Casper FFG 可以看作一种元共识协议。它作为覆盖层运行在底层共识协议之上，为底层协议增加最终确定性。回想一下，[最终确定性](/part2/consensus/preliminaries/#finality)指的是：链上有些区块可以保证永远不会被回退，而会永久留在链中。以太坊的权益证明共识以 [LMD-GHOST](/part2/consensus/lmd_ghost/) 作为底层协议，但 LMD-GHOST 本身不提供最终确定性——验证者始终可能转而在一条竞争链上继续构建，而且仅仅这样做并不会受到实质性处罚。Casper FFG 充当一个“最终确定性组件”，为 LMD-GHOST 补上了最终确定性。

Casper FFG 利用了权益证明的一项特点：我们知道协议参与者是谁，也就是管理质押以太币的验证者。因此，我们可以统计投票，判断自己何时已经看到了诚实验证者的多数票。更准确地说，我们统计的是管理多数质押的验证者所投出的票。后文中，每位验证者的投票权重都取决于它管理的质押价值；为了让表达更简洁，我们不会每次都重复说明这一点。

我们运行在互联网这个异步网络上。要在这种环境中同时实现安全性和活性，能够容忍的作恶或故障验证者最多只能达到 $\frac{1}{3}$。这是共识理论中的一个著名结论[^fn-bracha-toueg]，推理过程如下。

  - 假设共有 $n$ 位验证者，其中可能有 $f$ 位发生故障或以某种方式作恶。
  - 为了保持活性，我们必须在只收到 $n - f$ 位验证者的消息后也能作出决定，因为那 $f$ 位故障验证者可能始终拒绝投票。
  - 但网络是异步的，因此那 $f$ 位没有回应的验证者也可能只是消息延迟，并不是真的发生了故障。
  - 所以，在已经收到的 $n - f$ 份回应中，我们仍然必须考虑最多可能有 $f$ 份来自故障或作恶验证者。
  - 为了保证收到 $n - f$ 份回应后，其中诚实验证者始终占简单多数，我们需要满足 $(n - f)/2 > f$，也就是 $n > 3f$。

[^fn-bracha-toueg]: 例如，可以参阅 Bracha 和 Toueg 1985 年的论文[《异步共识与广播协议》](https://dl.acm.org/doi/10.1145/4221.214134)（*Asynchronous Consensus and Broadcast Protocols*）。Pease、Shostak 和 Lamport 更早在 1980 年的论文[《存在故障时达成一致》](https://lamport.azurewebsites.net/pubs/reaching.pdf)（*Reaching Agreement in the Presence of Faults*）中得到了相同的界限，但那项分析针对同步通信，而且系统中的验证者能够伪造消息。我们的环境采用异步通信，消息无法伪造，因此 Bracha 和 Toueg 的分析才与这里直接相关。

总的来说，和所有经典拜占庭容错（BFT）协议一样，当故障或作恶验证者少于验证者集合的三分之一时，Casper FFG 能够提供最终确定性。一旦足够多的诚实验证者宣布某个区块已经最终确定，其他所有诚实验证者都会跟随，这个区块也不会再被回退。不过，正如后文将看到的，与经典 BFT 协议不同，即使超过三分之一的验证者发生故障或作恶，Casper FFG 仍然能够提供经济最终确定性，也就是可问责安全性。

这一节会单独研究 Casper FFG，而不会花太多篇幅讨论它如何与 LMD-GHOST 集成。这与 [Casper FFG 论文](https://arxiv.org/pdf/1710.09437.pdf)的处理方式一致：论文对底层区块链共识机制着墨很少。下一节介绍 [Gasper](/part2/consensus/gasper/) 时，我们再来看二者如何组合。

#### 命名

Casper FFG 这个名字同样由两部分组成，两部分都值得看一看。

##### Casper

名字中的 Casper 似乎来自 Vlad Zamfir。他在《Casper 的历史》第 [5 部分](https://medium.com/@Vlad_Zamfir/the-history-of-casper-chapter-5-8652959cef58)中这样解释：

> 这一章会讲述 Casper 如何诞生：它把 Aviv Zohar 和 Jonatan Sompolinsky 提出的 GHOST 原理应用到了权益证明中。
>
> 我把它称作“友好的幽灵”（the friendly ghost），是因为协议设计了一套激励，保证系统能够抵抗寡头的审查：这些激励会迫使卡特尔善待卡特尔之外的验证者。

他提到的 GHOST，就是[上一节](/part2/consensus/lmd_ghost/#ghost)介绍的那个协议。如果你知道“Casper the Friendly Ghost”是一位从 [20 世纪 40 年代](https://en.wikipedia.org/wiki/Casper_the_Friendly_Ghost)就已出现的卡通角色，这一切就更容易理解了。

Zamfir 的协议最初名为 Casper TFG（The Friendly Ghost），后来改名为 Casper CBC（Correct By Construction）。Vitalik 的 Casper FFG 与 Zamfir 的 Casper TFG/CBC 在同一时期发展 &ndash; 大概正因如此，名字才如此呼应 &ndash; 但两者实际上几乎没有共同之处。事实上，Casper FFG 甚至没有使用 GHOST 协议。[^fn-casper-confusion]

[^fn-casper-confusion]: 这当然很容易让人困惑。不过，在以太坊各种令人困惑的命名中，它还远远排不上第一，所以我们也就习惯了。

##### FFG

FFG 是“Friendly Finality Gadget”的缩写，这也是 [Casper FFG 论文](https://arxiv.org/pdf/1710.09437.pdf)标题中的名称。

这个名字显然是在呼应 Zamfir 的 TFG，同时也说明 Casper FFG 不是一套完全独立、自成一体的区块链协议，而是一个能够为底层共识协议增加最终确定性的“组件”（gadget）。

#### 术语

和往常一样，先弄懂术语，是理解协议如何构造起来的入口。

##### 时段与检查点

为了就最终确定性作出决定，Casper FFG 机制至少需要处理验证者集合中 $\frac{2}{3}$ 验证者的投票。以太坊的验证者集合可能非常庞大，让数十万验证者的投票在同一时刻完成广播、gossip 和处理，并不现实。

解决办法是把投票分散到整个时段中[^fn-epoch-dynasty]。在 Eth2 中，一个时段由 32 个时隙组成，每个时隙持续 12 秒。每个时隙会安排全体验证者中的 $\frac{1}{32}$ 广播投票，因此每位验证者在每个时段恰好被安排投票一次。为了提高效率，我们把每位验证者的 Casper FFG 投票与 LMD-GHOST 投票放在一起发送，不过协议并不非得这样设计。

[^fn-epoch-dynasty]: Casper FFG 论文通常用 “dynasty” 一词来表示时段，只有少数地方例外。二者指的是同一回事。

同一时段中的验证者会在不同时间投票。为了让它们拥有一个共同的投票对象，我们规定它们要为检查点投票，而检查点就是一个时段的第一个时隙。时段 $N$ 的检查点位于编号为 $32N$ 的时隙上——别忘了，时隙和时段都从零开始编号。

<a id="img_consensus_slots_epochs_checkpoints"></a>
<figure class="diagram" style="width: 90%">

![一个时段的示意图：第一个时隙是检查点，每个时隙中都有一个区块。](../images/diagrams/consensus-slots-epochs-checkpoints.svg)

<figcaption>

一个时段分为 32 个时隙，每个时隙通常都包含一个区块。时段的第一个时隙就是它的检查点。时间从左向右推进。

</figcaption>
</figure>

顺便指出，人们常常图省事，说某个“时段达到了最终确定”，但这并不准确。Casper FFG 最终确定的是检查点，也就是各时段的第一个时隙。时段 $N$ 的检查点达到最终确定，意味着直到并包括时隙 $32N$ 在内的所有内容都已经最终确定，其中包括完整的时段 $N-1$ 和时段 $N$ 的第一个时隙。但时段 $N$ 本身还没有完全最终确定——其中仍有 31 个时隙尚未最终确定。

我们暂时假设每个时隙中都有区块。这是因为最初的 Casper FFG 按区块高度、而不是时隙编号来设置检查点。等介绍 [Gasper](/part2/consensus/gasper/) 时，我们会放宽这一假设，把空时隙和空检查点也考虑进来。

在协议内部，一个 [`Checkpoint`](/part3/containers/dependencies/#checkpoint) 对象只包含检查点所在的时段编号，以及该时段第一个时隙中链头区块的哈希树根（`root`）：

```python
class Checkpoint(Container):
    epoch: Epoch
    root: Root
```

##### 确证与最终确定

与经典 BFT 共识协议一样，Casper FFG 通过两轮流程达到最终确定。

第一轮中，我会把自己看到的当前时段检查点——假设是 $X$——广播给网络中的其他参与者，同时接收其他参与者看到的检查点。如果超级多数验证者告诉我，它们也支持 $X$，我就可以*确证*它。确证只是一项属于我本地网络视图的性质：此时，我相信网络中的大多数验证者都认为 $X$ 适合在下一步达到最终确定；但我还不知道网络中的其他验证者是否也得出了同样结论。在存在攻击者的情况下，完全可能有足够多的其他验证者未能对 $X$ 作出决定。我们会在[后文](#conflicting-justification)分析这种情况。

第二轮中，我会广播这样一个事实：我已经听到超级多数验证者支持 $X$，也就是我已经确证了 $X$。与此同时，我还会听取网络中的其他验证者是否也认为超级多数支持 $X$，也就是它们是否也确证了 $X$。如果我得知超级多数验证者和我一样认为 $X$ 已确证，我就会把 $X$ 标记为*已最终确定*。最终确定是一项全局性质：检查点一旦最终确定，我就知道任何诚实验证者都永远不会回退它。即使某位诚实验证者还没有在自己的视图中把它标记为已最终确定，我也知道它至少已经把该检查点标记为已确证，而且任何不会触发罚没的行为都无法推翻这项确证。

总的来说，要让我完全确信整个网络都同意某个区块不会被回退，需要经过以下步骤。[^pbft-prepare-commit]

  1. 第一轮（理想情况下产生确证）：
     1. 我告诉整个网络，自己认为什么是最佳检查点。
     2. 我从网络中得知其他所有验证者认为什么是最佳检查点。
     3. 如果我听到 $\frac{2}{3}$ 的验证者与我意见一致，就确证这个检查点。
  2. 第二轮（理想情况下达到最终确定）：
     1. 我把自己已确证的检查点告诉网络，也就是广播我在第一轮中得到的集体意见。
     2. 我从网络中得知其他所有验证者眼中的集体意见，也就是它们各自已确证的检查点。
     3. 如果我听到 $\frac{2}{3}$ 的验证者与我意见一致，就最终确定这个检查点。

[^pbft-prepare-commit]: 这两轮大致对应[经典 PBFT](https://www.scs.stanford.edu/nyu/03sp/sched/bfs.pdf) 共识中的 `PREPARE` 和 `COMMIT` 阶段。PBFT 的 `PRE-PREPARE` 阶段，则大致对应 Casper FFG 中广播检查点区块的过程。

简而言之，当我确证一个检查点时，我承诺自己永远不会回退它；当我最终确定一个检查点时，我知道所有诚实验证者都已经承诺永远不会回退它。

<a id="img_consensus_two_rounds"></a>
<figure class="diagram" style="width: 95%">

![两轮投票过程的示意图。](../images/diagrams/consensus-two-rounds.svg)

<figcaption>

第一轮中，我广播自己看到的最佳检查点，并听取其他所有参与者看到的最佳检查点。理想情况下，这一轮会产生确证。第二轮中，我广播自己听到的“大家认为的最佳检查点”，再听取其他参与者获得的集体意见。理想情况下，这一轮会达到最终确定。

</figcaption>
</figure>

理想情况下，每轮持续一个时段。因此，确证一个检查点需要一个时段，再用一个时段才能最终确定它。在时段 $N$ 开始时，我们希望已经确证检查点 $N-1$，并最终确定检查点 $N-2$。

换成具体时间，在协议内部最终确定一个检查点需要两个时段，也就是 12.8 分钟。Casper FFG 会让两轮重叠并以流水线方式运行。因此，尽管一个检查点从头到尾需要 12.8 分钟才能最终确定，但流水线启动后，我们每 6.4 分钟、也就是每个时段都能最终确定一个检查点。

需要注意，如果假设不会发生长距离链重组，从协议外部观察时，我们有可能在完整的 12.8 分钟结束前稍早判断某个检查点很可能达到最终确定。具体来说，到第二轮进行至 $\frac{2}{3}$ 时，也就是大约 11 分钟后，就可能已经收集到足够多的投票。不过，协议内部只会在时段结束处理期间计算确证和最终确定。

顺便谈谈这些名称。“finalised”和“justified”并不是经典共识文献中的术语。“finalised”的来历很容易理解，但“justified”就没有那么直观了；坦率地说，这个词用在这里颇为古怪。据我所知，它源自 Vlad Zamfir 的 [Casper TFG](https://github.com/vladzamfir/research/blob/master/papers/CasperTFG/CasperTFG.pdf) 协议。在那项工作中，每条消息都包含一份“justification”，用来支持消息所投出的票。论文中没有使用过“justified”这个词，但我猜我们的用法就是从那里来的。在 Casper FFG 中，我的“确证”就是：我已经看到证据，表明 $\frac{2}{3}$ 的验证者和我支持同一个检查点。

##### 源与目标、链接与冲突

Casper FFG 的一张票分为两部分：*源检查点（source checkpoint）*投票和*目标检查点（target checkpoint）*投票。它们分别位于 attestation [数据](/part3/containers/dependencies/#attestationdata)中的 `source` 和 `target` 字段：

```python
class AttestationData(Container):
    slot: Slot
    index: CommitteeIndex
    # LMD GHOST vote
    beacon_block_root: Root
    # FFG vote
    source: Checkpoint
    target: Checkpoint
```

源投票和目标投票会同时作出，并组成一个*链接（link）* ${s \rightarrow t}$，其中 $s$ 是源检查点，$t$ 是目标检查点。

目标投票的作用，是广播我认为下一个应该被确证的检查点。按照上面的说法，它就是我的第一轮投票。目标投票代表一项不回退该检查点的软性承诺，也就是有条件承诺：只要我听到 $\frac{2}{3}$ 的验证者也承诺支持这个检查点，我就不会回退它。

源投票的作用，是广播我已经看到网络中 $\frac{2}{3}$ 的验证者支持检查点 $s$，而且它是我所知道的最新一个获得这种支持的检查点。按照上面的说法，它就是我的第二轮投票，用来宣布我听到的集体意见。作出这张源投票时，我会把先前不回退该检查点的软性承诺，升级为永远不回退它的硬性承诺，也就是无条件承诺。

<a id="img_consensus_ffg_vote"></a>
<figure class="diagram" style="width: 50%">

![两轮投票如何组合进同一份 attestation 的示意图。](../images/diagrams/consensus-ffg-vote.svg)

<figcaption>

Casper FFG 把源投票和目标投票合并到一条消息中：为链接 ${s \rightarrow t}$ 投票。

</figcaption>
</figure>

诚实验证者的源投票，始终是它在自己的链视图中看到的最高已确证检查点。目标投票则是当前时段中、从源检查点延伸而来的检查点。源检查点和目标检查点不必连续，可以跳过中间的检查点。不过，当信标链平稳运行时，一个时段的目标投票会成为下一个时段的源投票。

<a id="img_consensus_source_target"></a>
<figure class="diagram" style="width: 50%">

![从源检查点指向目标检查点的有效链接。](../images/diagrams/consensus-source-target.svg)

<figcaption>

从已确证检查点指向其后代链上检查点的链接是有效的。图中只画出了检查点，为了清晰起见省略了中间区块。

</figcaption>
</figure>

在有效链接中，源检查点一定是目标检查点的祖先。否则，我的两张票就会自相矛盾：源投票宣布我承诺永远不回退检查点 $s$；如果目标检查点 $t$ 不是 $s$ 的后代，目标投票就相当于要求回退 $s$。不过，发布这样的无效链接并不属于会触发罚没的违规行为。[^fn-conflicting-link-slashable]

[^fn-conflicting-link-slashable]: 在 Casper FFG 的[早期版本](https://medium.com/@VitalikButerin/minimal-slashing-conditions-20f0b500fc6c)中，把相互冲突的检查点链接起来确实会触发罚没。不过，根据 [Casper FFG 论文](https://arxiv.org/pdf/1710.09437.pdf)的脚注 4，我们今天使用的 Casper FFG 设计已经简化了这项规则。

<a id="img_consensus_conflict"></a>
<figure class="diagram" style="width: 50%">

![从源检查点指向冲突目标检查点的无效链接。](../images/diagrams/consensus-conflict.svg)

<figcaption>

从已确证检查点指向一条非其后代链上的检查点，构成无效链接。两个检查点互不为对方的后代，因此称为*相互冲突（conflicting）*。

</figcaption>
</figure>

在 Eth2 的实现中，有效的 Casper FFG 投票还必须满足一些关于时效性的具体条件。由于这些条件不适用于这里讨论的抽象 Casper FFG 协议，我们会留到 [Gasper 一节](/part2/consensus/gasper/)再详细介绍。

计算 Casper FFG 投票权重时，只考虑已经被收入区块的投票。这与 LMD-GHOST 的分叉选择不同：仅仅通过 gossip、信鸽或者其他任何方式收到的 Casper FFG 投票，都不会纳入计算。原因是，我们必须为围绕最终确定性作出的决定保留一份所有人共有的记录，而区块历史正好提供了这份共同记录。因此，前面所说的“我告诉网络”，其实是“我广播一份 attestation，等待区块提议者接收并把它收入区块”的简写；“我从网络中听到”，则是“我处理了区块中包含的 attestation”的简写。

还要再次强调，Casper FFG 投票会按照验证者的[有效余额](/part2/incentives/balances/)加权。有效余额为 24 ETH 的验证者，其一票的权重只有有效余额为 32 ETH 的验证者的 75%。后文经常会出现“全体验证者中三分之二的投票”之类的说法；请把它理解为“管理三分之二质押的验证者所投出的票”。

##### 超级多数链接

如上所述，*链接*是把源检查点和目标检查点连接起来的一对 Casper FFG 投票，写作 ${s \rightarrow t}$。

如果超过 $\frac{2}{3}$ 的验证者——按质押加权——发布了同一个链接 ${s \rightarrow t}$，而且这些投票及时被收入区块，这个链接就称为*超级多数链接（supermajority link）*。

#### Casper FFG 的工作机制

介绍完大部分术语和核心概念后，我们终于可以详细了解 Casper FFG 怎样运行了。整个机制相当直接。

##### 确证

当节点看到一条从已确证检查点 $c_1$ 指向检查点 $c_2$ 的超级多数链接时，就会认为检查点 $c_2$ *已确证*。

<a id="img_consensus_justified"></a>
<figure class="diagram" style="width: 80%">

![超级多数链接如何确证一个检查点。](../images/diagrams/consensus-justified.svg)

<figcaption>

我的节点看到了超级多数链接 ${C_N \rightarrow C_{N+2}}$，因此会把 $C_{N+2}$ 标记为已确证。图中，已确证检查点带有斜线阴影，并标记为“J”。

</figcaption>
</figure>

确证意味着，我已经看到超过 $\frac{2}{3}$ 的验证者作出承诺：只要它们收到至少 $\frac{2}{3}$ 的验证者同样不会回退检查点 $c_2$ 的确认，它们就不会回退 $c_2$。

##### 最终确定

当节点看到一条从已确证检查点 $c_1$ 指向检查点 $c_2$ 的超级多数链接，而且 $c_2$ 是 $c_1$ 的直接子检查点时，就会认为检查点 $c_1$ *已最终确定*。

换句话说，如果一个已确证检查点的直接子检查点也已确证，那么这个父检查点就已最终确定。

<a id="img_consensus_finalised"></a>
<figure class="diagram" style="width: 80%">

![已确证检查点的直接子检查点得到确证后，父检查点达到最终确定。](../images/diagrams/consensus-finalised.svg)

<figcaption>

我的节点看到了超级多数链接 ${C_N \rightarrow C_{N+1}}$，因此会把 $C_{N+1}$ 标记为已确证。由于 $C_{N+1}$ 是检查点树中 $C_N$ 的直接子检查点，我还会把 $C_N$ 标记为已最终确定。图中，已最终确定的检查点带有交叉线阴影，并标记为“F”。

</figcaption>
</figure>

最终确定意味着，我已经看到超过 $\frac{2}{3}$ 的验证者确认：它们也已经看到超过 $\frac{2}{3}$ 的验证者承诺不会回退检查点 $c_1$。此后若要回退 $c_1$，至少 $\frac{1}{3}$ 的验证者必须留下可以证明它们改变立场的证据，并因此受到罚没。

上面这条最终确定规则来自最初的 Casper FFG 论文。实际使用时，我们可以稍微推广这条规则，而不会影响[安全性证明](#proof-of-accountable-safety)。推广后的规则称为 [$k$-最终确定性（$k$-finality）](#k-finality)，后文很快会介绍。

##### Casper 戒律

在 Casper FFG 论文中，每个检查点都有一个明确的高度：如果 $c$ 是检查点，那么 $h(c)$ 就是它的高度。检查点距离创世区块越远，高度就单调增加。

在 Eth2 对 Casper FFG 的实现中，检查点高度就是它所在的时段编号：$h(c) = \texttt{c.epoch}$。请记住，一个检查点同时包含区块哈希和时段编号；只要其中任何一项不同，就是不同的检查点。

Casper FFG 的可问责安全性证明依赖下面两条规则，也就是两条“戒律”：任何违反其中一条的验证者都会受到罚没。

###### 不得双重投票（No double vote）

**戒律 1**：验证者不得发布两张不同的票 ${s_1 \rightarrow t_1}$ 和 ${s_2 \rightarrow t_2}$，使得 $h(t_1) = h(t_2)$。

简单来说，对任何一个目标时段，一位验证者最多只能投一票。

<a id="img_consensus_commandment_1a"></a>
<figure class="diagram" style="width: 60%">

![从不同源检查点向同一个目标检查点投票，违反了不得双重投票规则。](../images/diagrams/consensus-commandment-1a.svg)

<figcaption>

违反不得双重投票规则的一种方式：分别从不同的源检查点投票支持同一个目标检查点，即 ${0 \rightarrow 3}$ 和 ${1 \rightarrow 3}$。

</figcaption>
</figure>

<a id="img_consensus_commandment_1b"></a>
<figure class="diagram" style="width: 60%">

![在不同分支上，为同一高度的目标检查点投票，违反了不得双重投票规则。](../images/diagrams/consensus-commandment-1b.svg)

<figcaption>

违反不得双重投票规则的另一种方式：在同一个时段投票支持不同的目标检查点，即 ${0 \rightarrow 3}$ 和 ${0 \rightarrow 3'}$。

</figcaption>
</figure>

###### 不得环绕投票（No surround vote）

**戒律 2**：验证者不得发布两张不同的票 ${s_1 \rightarrow t_1}$ 和 ${s_2 \rightarrow t_2}$，使得 $h(s_1) < h(s_2) < h(t_2) < h(t_1)$。

也就是说，验证者新投出的链接不能环绕自己之前投过的链接，也不能被之前的链接环绕。

<a id="img_consensus_commandment_2a"></a>
<figure class="diagram" style="width: 60%">

![在同一条分支上违反不得环绕投票规则。](../images/diagrams/consensus-commandment-2a.svg)

<figcaption>

违反不得环绕投票规则的一种方式：链接 ${0 \rightarrow 3}$ 环绕了链接 ${1 \rightarrow 2}$。

</figcaption>
</figure>

<a id="img_consensus_commandment_2b"></a>
<figure class="diagram" style="width: 60%">

![在相互冲突的分支上违反不得环绕投票规则。](../images/diagrams/consensus-commandment-2b.svg)

<figcaption>

违反不得环绕投票规则的另一种方式：链接 ${0 \rightarrow 3}$ 仍然环绕了链接 ${1 \rightarrow 2}$，只不过两个链接位于不同分支上。

</figcaption>
</figure>

第二种情况何时会真正变得重要，可以参考 [Holešky Pectra 事故](https://github.com/ethereum/pm/blob/master/Pectra/holesky-postmortem.md)后的恢复工作。在这次测试网事故中，管理超级多数质押的客户端确证了一个无效区块，也就是图中下方分支上的“Epoch 1”检查点；少数运行正确的客户端则继续沿上方分支前进。为了让出错的客户端回到正确链上，它们不得不作出环绕投票，因而受到了罚没。

##### 罚没

任何违反两条 Casper 戒律之一的验证者都可能受到罚没。这意味着，它的部分或全部质押会被扣除，而且它会被逐出验证者集合。

罚没为不良行为标出了价格，尤其是那些可能导致相互冲突的检查点同时达到最终确定的行为，因此构成了 Casper 可问责安全性保证的基础。罚没也[用于](/part2/consensus/lmd_ghost/#slashing-in-lmd-ghost) LMD-GHOST；[激励层章节](/part2/incentives/slashing/)则会更详细地介绍罚没机制如何运行。

在协议内部，发现违反戒律的行为可能很困难。特别是，检测环绕投票可能需要搜索验证者相当长一段投票历史[^fn-proto-surround-vote]。因此，我们依靠外部罚没检测服务[^fn-slasher-implementations]查找违反罚没条件的行为，再把证据提交给区块提议者。只要服务可靠，整个网络中有一个这样的服务就足够了。实际运行的服务当然不止一个，但完全没有必要让每位节点运营者都运行罚没检测器。

一旦找到验证者违反某条戒律的证据，在链上证明它违反规则就很容易。验证者会为发布的每份 attestation 签名，因此，只要拿到两份互相冲突的 attestation，[验证它们的签名](/part3/transition/block/#attester-slashings)，并证明验证者发布它们时违反了规则，是一件很直接的事。

[^fn-proto-surround-vote]: 关于查找环绕投票会遇到哪些困难，可以参阅 Protolambda 的 [`eth2-surround`](https://github.com/protolambda/eth2-surround) GitHub 仓库。

[^fn-slasher-implementations]: [Lighthouse 团队](https://lighthouse-book.sigmaprime.io/advanced_slasher.html)和 [Prysm 团队](https://prysm.offchainlabs.com/docs/configure-prysm/slasher/)都开发了罚没检测软件。

Casper FFG 论文中描述的协议假设，只要证明验证者违反了罚没条件，“验证者的全部存款都会被没收”。Eth2 实现的是这一机制的[一种变体](/part2/incentives/slashing/#the-correlation-penalty)：验证者被没收的质押比例，会随着一段时间内受罚没的质押总量增加而提高。如果全部质押中的 $\frac{1}{3}$ 在 36 天窗口期内违反罚没条件，那么和经典 Casper FFG 协议一样，这些质押会被全部没收；但如果同一窗口期内几乎没有其他罚没，被没收的质押也会接近于零。这项细节在实践中不会改变 Casper FFG 的保证，至少从信标链的 [Bellatrix 升级](/part4/history/bellatrix/)把 [`PROPORTIONAL_SLASHING_MULTIPLIER`](/part3/config/preset/#proportional_slashing_multiplier) 常量设为最终值之后就是如此。

##### 分叉选择规则

Casper FFG 的分叉选择规则，是对底层共识机制分叉选择规则的一项修改。按照 Casper FFG 论文，底层共识机制必须：

> 跟随包含最高已确证检查点的链。

纯粹的 [LMD-GHOST](/part2/consensus/lmd_ghost/) 协议始终从链的根，也就是创世区块开始搜索链头区块。加入 Casper FFG 的分叉选择规则后，LMD-GHOST 会从自己知道的最高已确证检查点开始搜索链头，并忽略所有不是该检查点后代的候选链头。等介绍 [Gasper](/part2/consensus/gasper/) 时，我们会进一步讨论这一点。

正是对底层共识协议分叉选择规则的这项修改，赋予了链最终确定性。当一个节点在自己的本地视图中确证了某个检查点，它就承诺永远不回退这个检查点。因此，底层链必须始终包含它；所有不包含它的分支都必须被忽略。

需要注意，这条分叉选择规则与 Casper FFG 的[可行活性（plausible liveness）](#plausible-liveness)保证相容。

#### Casper FFG 的保证

Casper FFG 共识协议提供两项保证。它们与经典共识中的安全性和活性相似，但并不完全相同：一项是可问责安全性，另一项是可行活性。

##### 可问责安全性

经典 PBFT 共识只有在作恶或故障验证者少于三分之一时，才能保证安全性。如果作恶验证者超过三分之一，PBFT 就不再作出任何保证。

当攻击者控制的质押少于三分之一时，Casper FFG 提供的安全性保证基本相同：已最终确定的检查点永远不会被回退。除此之外，它还提供一项额外保证：如果相互冲突的检查点真的都达到最终确定，至少代表三分之一质押以太币的验证者会受到罚没。这就是“可问责安全性”。之所以称为“可问责”，是因为我们可以准确识别哪些验证者实施了不良行为，并直接惩罚它们。

这项保证额外提供的安全，并不是共识协议通常意义上的安全性，而是一种明确的密码经济安全：协议用高昂代价强力抑制不良行为。它也经常称为“经济最终确定性”。

###### 可问责安全性证明

Casper FFG 的可问责安全性证明相当直观。下面我会大致按照 Casper FFG 论文中的方式勾勒证明过程，只是把论文使用的抽象“检查点高度”换成时段。

我们要证明：如果违反 [Casper 戒律](#the-casper-commandments)的验证者少于 $\frac{1}{3}$——按质押权重计算——那么两个相互冲突的检查点不可能同时达到最终确定。证明方法是说明：要想最终确定一个与已有结果冲突的检查点，必然需要一条超级多数链接被另一条超级多数链接环绕。这与本段开头的假设矛盾，因为环绕投票违反了[第二条戒律](#no-surround-vote)。

首先需要一个很有用的观察：在上述假设下，从诚实节点的视图来看，任何一个时段最多只能有一个检查点得到确证。这个结论直接来自不得双重投票戒律。

假设有两个相互冲突的已最终确定检查点 $a_m$ 和 $b_n$，分别位于时段 $m$ 和 $n$。二者相互冲突，说明谁也不是对方的后代。根据前面的观察，我们知道 $m \ne n$。不失一般性，令 $m < n$，也就是 $b_n$ 是位置更高的已最终确定检查点。

从根检查点到 $b_n$，必然存在一串首尾相接的已确证检查点，相邻两项之间都有超级多数链接。也就是说，存在一个由 $k$ 条超级多数链接组成的集合 $\{{r \rightarrow b_{i_1}},\allowbreak {b_{i_1} \rightarrow b_{i_2}},\allowbreak {b_{i_2} \rightarrow b_{i_3}},\allowbreak \ldots,\allowbreak {b_{i_{k-1}} \rightarrow b_{i_k}}\}$，其中 $i_k = n$。这个结论来自确证的定义。因此，通往 $b_n$ 的已确证检查点集合为 $\mathcal{B} = \{r, b_{i_1},\allowbreak b_{i_2}, b_{i_3},\allowbreak \ldots,\allowbreak b_{i_{k-1}}, b_{i_k}\}$。可以想象，我们从根开始，沿着一条条超级多数链接向前跳跃，每次落到其中一个检查点上，再跳向下一个。

<a id="img_consensus_justification_chain"></a>
<figure class="diagram" style="width: 85%">

![从根到已最终确定区块，一串已确证检查点由连续的超级多数链接连接起来。](../images/diagrams/consensus-justification-chain.svg)

<figcaption>

对于任何已最终确定检查点，例如 $b_{10}$，都有一条由超级多数链接组成的连续路径从根 $r$ 通向它。图中的链接确证了检查点集合 $\mathcal{B} = \{r, b_1,\allowbreak b_4, b_5,\allowbreak b_9, b_{10}\}$。带阴影的检查点已确证，也可能已经最终确定；带交叉线阴影并标有“F”的检查点已经最终确定。

</figcaption>
</figure>

现在考虑与之冲突的已最终确定检查点 $a_m$。根据最终确定的定义，从 $a_m$ 到下一个时段的 $a_{m+1}$，必然存在一条超级多数链接 ${a_m \rightarrow a_{m+1}}$。显然，$a_m$ 和 $a_{m+1}$ 都不属于集合 $\mathcal{B}$，否则 $a_m$ 就会成为 $b_n$ 的祖先，二者也就不再冲突。集合 $\mathcal{B}$ 中同样不存在检查点 $b_m$ 或 $b_{m+1}$，因为一个时段中最多只能有一个已确证检查点。

根据这些观察，检查点对 $(a_m, a_{m+1})$ 必然落在 $\mathcal{B}$ 的两个相邻元素所在时段之间。把这两个元素记作 $b_{i_{j-1}}$ 和 $b_{i_j}$，就必然存在某个 $j$，使得 $i_{j-1} < m < m+1 < i_j$。

最后可以看到，必然有一条超级多数链接 ${b_{i_{j-1}} \rightarrow b_{i_j}}$ *环绕*超级多数链接 ${a_m \rightarrow a_{m+1}}$。无论把哪一条看作环绕者、哪一条看作被环绕者，这两个链接都不可能同时存在，除非至少 $\frac{1}{3}$ 的验证者违反第二条 Casper 戒律；而我们的假设正是它们没有这样做。

因此，我们通过反证法证明了：只要按权重计算、违反 Casper 戒律的验证者少于 $\frac{1}{3}$，两个相互冲突的检查点就不可能同时达到最终确定。

<a id="img_consensus_conflicting_finalised"></a>
<figure class="diagram" style="width: 85%">

![要最终确定一个相互冲突的检查点，就必然出现环绕投票。](../images/diagrams/consensus-conflicting-finalised.svg)

<figcaption>

假设较早且与另一条链冲突的检查点 $a_6$ 已经最终确定。最终确定意味着，必然存在超级多数链接 ${a_6 \rightarrow a_7}$。在 $b$ 链的一条超级多数链接 &ndash; 本例中是 ${b_5 \rightarrow b_9}$ &ndash; 必然跨越并环绕 ${a_6 \rightarrow a_7}$。

</figcaption>
</figure>

这项证明依赖这样一条最终确定定义：从正在达到最终确定的检查点，必须有一条超级多数链接指向紧接着的下一个时段。事实证明，我们可以稍微放宽这一定义，用 $k$-最终确定性的形式计算最终确定。我们会在[后文](#k-finality)讨论它。

###### 经济最终确定性

上面的可问责安全性证明依赖两个条件：

1. 不存在两条超级多数链接，把同一高度上的不同检查点作为目标；
2. 不存在一条环绕另一条的两条超级多数链接。

这两个条件由两条 [Casper 戒律](#the-casper-commandments)保证。超级多数链接需要获得按质押计算的 $\frac{2}{3}$ 验证者支持。因此，如果两条超级多数链接违反了其中一条规则，至少 $\frac{1}{3}$ 的验证者必然同时为两条链接投了票。也就是说，至少 $\frac{1}{3}$ 的验证者作出了[双重投票](#no-double-vote)或[环绕投票](#no-surround-vote)。

正如[前文所述](#slashing)，任何违反戒律的验证者都可能受到罚没，也就是被扣除部分或全部质押，并被逐出验证者集合。因此，一旦出现相互冲突的最终确定结果，我们可以保证至少 $\frac{1}{3}$ 的质押以太币会被罚没。

罚没用这种方式为攻击链的行为标出了价格，也让成功攻击链需要付出巨大而且可以计算的代价[^fn-current-cost-of-attack]。用 Vitalik 的[话](https://medium.com/@VitalikButerin/minimal-slashing-conditions-20f0b500fc6c)来说：

> 简单来说，如果一个区块已经最终确定，它就是链的一部分；想改变这一点，代价会非常、非常高。

[^fn-current-cost-of-attack]: 截至 2025 年 7 月，信标链上共有 3570 万 ETH 处于质押状态，因此回退最终确定结果会导致至少 1190 万 ETH 被罚没。按照当时的价格计算，这意味着系统为抵抗回退提供了超过 350 亿美元的经济安全保障。

我们把这称为“经济最终确定性”。它不是由软件强制保证的最终确定性，而是由攻击成本强制保证。验证者的质押相当于一笔“良好行为保证金”；一旦能够证明验证者违反了协议规则，这笔保证金就会被没收。每位验证者都拥有独一无二的身份，也就是用来签署全部消息的私钥。因此，我们能够追究具体某一位验证者的责任，并对它实施非常有针对性的处罚。

你也许会问，我们为什么需要经济最终确定性这种概念？毕竟，PBFT 不借助这种机制也能提供最终确定性。协议不能直接拒绝最终确定与已有结果冲突的检查点吗？

区别在于，PBFT 可以采用一项严格的安全假设：作恶验证者少于三分之一。同样，在 Casper FFG 中，控制质押不足三分之一的攻击者无法让相互冲突的检查点都达到最终确定。但是，在无需许可的区块链世界中，我们还必须防范作恶质押超过三分之一的情况。罚没就是这道防线，它提供了经济最终确定性保证：如果超过三分之一的验证者决心作恶，我们无法阻止它们最终确定相互冲突的检查点，却可以让它们为此付出极其高昂的代价。[^fn-economic-finality-pow]

[^fn-economic-finality-pow]: 从概念上说，这与在工作量证明中发起 51% 攻击所需的成本有些相似。但在 PoW 中，成功攻击的实际成本可能为零，因为攻击者会获得全部区块奖励，而且可以用同一套硬件无限次重复攻击。罚没提供的经济最终确定性强得多。用 Vlad Zamfir 的名言来说，受到罚没“就像你参与 51% 攻击之后，自己的 ASIC 矿场被烧成了灰”。

Vitalik 在博客文章[《论结算最终性》](https://blog.ethereum.org/2016/05/09/on-settlement-finality)（*On Settlement Finality*）中这样解释：

> 我们无法保证“X 永远不会被回退”，但*可以*保证一个稍弱的结论：“要么 X 永远不会被回退，要么一大群验证者会自愿毁掉自己价值数百万美元的资本。”

面对控制超过三分之一质押的攻击者和异步网络，验证者只是在协议内部拒绝最终确定冲突检查点，并没有实际意义。能够最终确定冲突检查点的攻击，会把诚实验证者集合分隔开，使一侧看不到另一侧的投票，也不知道另一侧最终确定了什么。面对如此强大的攻击，经济最终确定性是一项强有力的安全保证。如果真的出现相互冲突的最终确定结果，最终的补救办法是人工干预。正如 Vitalik 在同一篇文章中所说，“围绕某项链上资产形成的用户社区完全可以运用常识，自行判断哪条分叉不是攻击，并且真正代表了最初同意并最终确定的那些交易结果”。

##### 可行活性

Casper FFG 本身不提供经典意义上的活性，也就是不负责确保用户交易被收入链上。所有区块生产和链构建工作都由底层共识机制负责；在我们的系统中，底层机制就是 LMD-GHOST。

不过，我们仍希望 Casper FFG 在某种意义上保持活性：只要至少三分之二的验证者诚实，我们就应该始终能够继续确证和最终确定检查点，而且不让任何诚实验证者受到罚没。反过来说，系统绝不能陷入这样一种死锁：除非诚实验证者接受罚没，否则再也无法最终确定新的检查点。这与活性所说的“好事最终会发生”[定义](/part2/consensus/preliminaries/#safety-and-liveness)一致。

用 Vitalik 的[话](https://medium.com/@VitalikButerin/minimal-slashing-conditions-20f0b500fc6c)来说：

> 可行活性的基本含义是，“算法不应该有可能被‘卡住’，从此完全无法最终确定任何东西”。

Casper 论文给出的表述更形式化：

> 只要已经最终确定的链仍有子检查点继续向前延伸，我们就始终可以加入新的超级多数链接，产生新的已最终确定检查点。

证明过程如下。首先，当前必然存在一个最高已确证检查点 $a$。另外，还会存在一个与它同高或更高的检查点 $b$：它是所有曾被验证者投过目标票的检查点中最高的一个，而且不一定是 $a$ 的后代。

在从 $a$ 向下延伸的链上，令 $c$ 为时段 $h(b) + 1$ 中的检查点，也就是紧接在 $b$ 后一个时段的检查点。

所有验证者都可以放心地为链接 ${a \rightarrow c}$ 投票，而不必担心受到罚没。原因有两个：（1）它不可能构成双重投票，因为此前没有任何验证者投过以 $h(c)$ 为目标高度的票；（2）它不可能构成环绕投票，因为诚实验证者此前不可能使用高于 $h(a)$ 的源；它同样不可能被已有投票环绕，因为没有任何已有链接的目标高于 $h(b)$。

<a id="img_consensus_plausible_liveness"></a>
<figure class="diagram" style="width: 65%">

![我们始终可以在最高已确证检查点的后代中找到一个检查点，在不违反戒律的情况下最终确定它。](../images/diagrams/consensus-plausible-liveness.svg)

<figcaption>

为链接 ${a \rightarrow c}$ 投票不会触发罚没，因为：（1）此前没有人以 $c$ 为目标投票，毕竟 $b$ 是目前获得目标投票的最高检查点；（2）它不可能环绕另一条链接，因为不存在比 $a$ 更高、可以被用作源投票的已确证检查点。

</figcaption>
</figure>

因此，我们能够确证检查点 $c$。接下来，所有验证者显然都可以安全地为 ${c \rightarrow d}$ 投票，其中 $d$ 是 $c$ 的直接子检查点。这样一来，我们就能在不违反任何一条戒律的情况下最终确定 $c$。

Casper FFG 的[分叉选择规则](#fork-choice-rule)，正是以这项可行活性要求为基础：底层共识机制必须跟随包含最高已确证检查点的链。只要底层链继续在最高已确证检查点之上构建，根据这项证明，我们就一定能够继续最终确定这条链上的检查点，而且不会有人受到罚没。

#### 练习

我们先稍作停顿。思考 Casper FFG 可能以哪些不同方式运行，是一个既有趣又有用的练习。

例如，下面这张图中的情况是怎样形成的？超级多数链接不断跳过一个检查点，结果出现了一串已确证检查点，却没有任何检查点达到最终确定。

<a id="img_consensus_exercise_0"></a>
<figure class="diagram" style="width: 80%">

![一条由已确证检查点构成的链，其中超级多数链接不断跳过一个检查点。](../images/diagrams/consensus-exercise-0.svg)

<figcaption>

检查点不断得到确证，却始终没有一个达到最终确定。系统怎样才会陷入这种状态？

</figcaption>
</figure>

[答案](#answer-to-the-exercise)就在后文，不过请先花一点时间想想，什么样的情况会产生这种结果。

#### Casper FFG 杂谈

##### 激励

介绍 LMD-GHOST 时，我们看到，准确的链头票如果在下一个时隙被收入区块，验证者就会获得奖励。不过，链头票迟到或投错并不会受到惩罚。

Casper FFG 实现中的奖励和惩罚要复杂一些。协议会用充分的[激励](/part2/incentives/rewards/#introduction)，鼓励验证者及时、准确地投出 Casper FFG 票：一位验证者可能获得的质押奖励中，22% 来自源投票，41% 来自目标投票。此外，源投票或目标投票不准确或迟到时，验证者受到的惩罚与对应奖励数额相同。

要获得任何 Casper FFG 奖励，验证者的源投票首先必须正确，也就是与最终规范链所收敛到的历史一致。如果源投票错误，就会被视为验证者完全没有投票，并因同时错过源投票和目标投票而受到全额惩罚。这样设计的理由是：源投票错误，说明验证者工作在另一条没有成为最终规范链的分支上。它的投票不是在支持共识，而是在与共识竞争。

要获得源投票奖励，源投票不仅必须正确，还必须及时。如果验证者的投票在五个时隙内被收入区块，它就会获得源投票奖励；否则会受到数额相同的惩罚。[带注释的规范](/part2/incentives/rewards/#timeliness)讨论了为什么把时限设为五个时隙。

要获得目标投票奖励，目标投票同样必须正确而且及时。如果验证者的投票在三十二个时隙内被收入区块，它就会获得目标投票奖励；否则会受到数额相同的惩罚。[^fn-deneb-change-to-target-inclusion-time]

[^fn-deneb-change-to-target-inclusion-time]: 这项规则会在 Deneb 升级时[更改](https://github.com/ethereum/consensus-specs/pull/3360)。届时，当前时段或前一个时段的目标投票都有效，不再经过 32 个时隙就过期。

带注释的规范提供了一份[完整矩阵](/part2/incentives/penalties/#penalties-rewards-table)，列出了投票在不同准确度和及时程度下对应的奖励与惩罚。

##### 动态验证者集合

到目前为止，我们一直在静态验证者集合的前提下讨论 Casper FFG，假设没有验证者加入或退出协议。这个假设并不完全现实，因为我们既希望接纳新的质押者，也希望允许现有质押者退出。

Casper FFG 论文讨论了验证者集合随时段变化时，如何维持可问责安全性。论文使用前向验证者集合和后向验证者集合来分析这个问题。Ethereum 2.0 的实现没有采用这套机制，而是通过严格限制验证者激活和退出的速度来绕开它。每个时段允许激活或退出的验证者数量，大约只占完整验证者集合的 0.0015%（参见 [`CHURN_LIMIT_QUOTIENT`](/part3/config/configuration/#validator-cycle)）。

[Gasper 论文](https://arxiv.org/pdf/2003.03052.pdf)第 8.6 节分析了这项简化的影响。我们限制了验证者进入和退出的速度，却没有考虑前向和后向验证者集合，这会略微降低可问责安全性。也就是说，相互冲突的检查点达到最终确定时，受罚没的质押可能略少于三分之一。具体而言，如果两个相互冲突的已最终确定检查点所在时段之间，验证者集合的质押差异为 $\varepsilon$，那么经济最终确定性——也就是至少会受到罚没的质押数量——会从 $\frac{2}{3}$ 变为 $\frac{2}{3} - \varepsilon$。在实践中，验证者集合的变化速度受到了极为严格的限制，因此这点差异可以忽略不计。

##### $k$-最终确定性

最初的 Casper 论文要求，要让一个检查点达到最终确定，必须有一条超级多数链接从这个检查点指向它的直接后代。事实证明，我们可以推广这条规则，而不影响安全性证明的有效性。

安全性证明依赖的关键观察是：$\mathcal{B}$ 中两个相邻成员之间，存在一条超级多数链接，它环绕了使 $a_m$ 达到最终确定的超级多数链接 ${a_m \rightarrow a_{m+1}}$。不过，假设存在超级多数链接 ${a_m \rightarrow a_{m+k}}$，而 $a$ 分支上 $a_m$ 与 $a_{m+k}$ 之间的所有检查点都已确证，那么 $b$ 分支上的环绕链接仍然必然存在。原因是，在这种情况下，$\mathcal{B}$ 不可能包含位于时段 $m$ 到 $m+k$ 之间的成员。

<a id="img_consensus_k_finality_proof"></a>
<figure class="diagram" style="width: 85%">

![一张跨越多个连续已确证检查点的超级多数票，也可以安全地最终确定检查点。](../images/diagrams/consensus-k-finality-proof.svg)

<figcaption>

如果一条超级多数链接只跳过已确证检查点，我们用它最终确定起点检查点时，可问责安全性证明的全部保证仍然成立。图中，$a_5$ 和 $a_6$ 都已确证，因此可以用超级多数链接 ${a_4 \rightarrow a_7}$ 安全地最终确定 $a_4$。

</figcaption>
</figure>

因此，推广后的最终确定规则是：如果存在超级多数链接 ${a_m \rightarrow a_{m+k}}$，而且检查点 $a_{m+1}$、$a_{m+2}$、$\ldots$、$a_{m+k-1}$ 全都已经确证，我们就可以最终确定检查点 $a_m$。

这称为 $k$-最终确定性（$k$-finality），[Gasper 论文](https://arxiv.org/pdf/2003.03052.pdf)第 4.5 节对此进行了讨论。

计算最终确定性时究竟要考虑多少个检查点，也就是 $k$ 应该取多大，取决于我们愿意保留多少记录。Ethereum&nbsp;2.0 信标链采用了 $2$-最终确定性：我们记录连续四个时段的确证状态，并允许处理两个时段内的目标投票；再早的目标投票会被视为无效。

<a id="img_consensus_2_finality"></a>
<figure class="diagram" style="width: 65%">

![2-最终确定性的四种情况。](../images/diagrams/consensus-2-finality.svg)

<figcaption>

2-最终确定性的四种情况。每一种情况下，超级多数链接都会让起点处的检查点，也就是源检查点，达到最终确定，同时让终点处的目标检查点得到确证。情况 2 和情况 4 属于经典的 1-最终确定性。检查点编号标在图的底部。

</figcaption>
</figure>

我们几乎总是只会看到 $1$-最终确定性的情况，尤其是情况 4。只有大量 attestation 延迟，或者参与率非常接近三分之二门槛时，才会出现 $2$-最终确定性的情况。需要注意，这些判定可以连续叠加。例如，规则 2 可能先最终确定 $C_{n-2}$，紧接着规则 4 又立即最终确定 $C_{n-1}$。

具体机制由时段处理过程中的 [`weigh_justification_and_finalization()`](/part3/transition/epoch/#def_weigh_justification_and_finalization) 函数执行。[^fn-danny-k-finality-video]

[^fn-danny-k-finality-video]: Danny Ryan 在 Devcon V 的[这段视频](https://www.youtube.com/watch?v=N5DdClfLQfw&t=601s)中简要讨论了 $k$-最终确定性。

##### 为什么是三分之二？

用于最终确定的 $\frac{2}{3}$ 多数门槛是从哪里来的？答案其实[并不明显](https://ethresear.ch/t/latest-casper-basics-tear-it-apart/151/58?u=benjaminion)，我们原本也可以选择别的数值来定义超级多数链接。把这个门槛记作 $p$：如果验证者集合中有比例为 $p$ 的验证者投票最终确定一个检查点，那么这个检查点就达到最终确定。

我们需要在两个因素之间取得平衡。一方面，比例为 $1-p$ 的作恶或故障验证者能够阻止最终确定，这属于一种活性失效。

另一方面，我们希望最大化最终确定的可问责安全性，也就是要让相互冲突的检查点都达到最终确定，必须有多大比例的质押实施冲突行为（equivocation）。这个比例是 $2p-1$。

在这些约束下，设定 $p = \frac{2}{3}$，能够把协议对活性攻击的容错能力最大化 &ndash; 少于三分之一的验证者无法阻止最终确定 &ndash; 同时把协议对安全性故障的容忍度最大化 &ndash; 如果相互冲突的区块都达到最终确定，至少三分之一的验证者会受到罚没。

<a id="img_consensus_two_thirds"></a>
<figure class="diagram" style="width: 40%">

![活性故障容错与安全性故障容错之间的权衡。](../images/diagrams/consensus-two-thirds.svg)

<figcaption>

能够同时最大化可问责安全性和活性故障容忍度的门槛，是 $p = \frac{2}{3}$。

</figcaption>
</figure>

Vitalik 在文章 [Minimal Slashing Conditions](https://medium.com/@VitalikButerin/minimal-slashing-conditions-20f0b500fc6c#44b0) 的脚注 2 中留下了一些相关说明。

##### 如何避免被罚没

两条 Casper 戒律相当简单，原则上避免罚没也很直接：不要违反规则就好。

验证者遭到罚没，最常见的原因是同一把签名私钥同时运行在不同节点上，而且这一原因远比其他情况常见。只要这些节点看到的网络状态出现任何差异 &ndash; 例如某个节点很晚才看到检查点区块，另一个节点却及时看到了 &ndash; 同一个验证者的不同实例就可能在同一时段签署不同的投票，违反第一条戒律。

避免这种情况最基本的方法，就是不要这样做：任何时候都只在一个地方运行你的密钥。客户端软件通常会提供 [doppelganger detection](https://docs.teku.consensys.net/how-to/enable-doppelganger-detection) 等防御机制，帮助质押者避免无意中同时运行多个实例。Doppelganger detection 会先等待几个时段，再开始签署 attestation；如果等待期间在链上看到另一个实例使用相同密钥留下的签名，它就会拒绝启动。另一种办法，是把投票签名工作交给中心化签名服务。这个服务会保存验证者以往投票的数据库，并拒绝签署任何违反 Casper 戒律的内容。[Web3Signer](https://docs.web3signer.consensys.net/) 就是这类签名服务之一。

在少数情况下，即使只运行一个验证者实例，也可能进入会产生可罚没 attestation 的状态。例如，主机时钟突然向过去跳转。又或者，链发生超过一个时段的长距离回退，导致验证者职责被重新计算：验证者可能发现自己按照旧职责已经在当前时段投过一次票，而新职责又要求它在同一时段稍后再次投票，从而产生可罚没的双重投票。

出于这些原因，所有客户端软件都包含罚没保护机制。不同客户端采用的方案不同，但罚没保护数据拥有一种约定好的通用交换格式 [EIP-3076](https://eips.ethereum.org/EIPS/eip-3076)，必要时可以用它在客户端之间迁移。Teku 采用了一种非常稳健而简约的方法：它为 Teku 节点管理的每位验证者[维护一个文本文件](https://docs.teku.consensys.net/concepts/slashing-protection#validator-slashing-protection-file)，记录该验证者迄今最高的源投票时段和最高的目标投票时段。要签署一份新的 attestation，它的源不能低于文件中保存的源，目标则必须高于文件中保存的目标。这足以保证 Teku 验证者的单个实例不会在同一个目标时段作出双重投票，也不会作出环绕投票。

##### Casper FFG 与 PBFT

正如 Vitalik 所[承认](https://web.archive.org/web/2/https://nitter.it/VitalikButerin/status/1029903234226216960#m)的那样，Casper FFG 的技术根源来自 20 世纪 80 和 90 年代发展起来的经典 BFT（拜占庭容错）共识协议。特别是，它与 1999 年发布的 PBFT（[实用拜占庭容错](https://www.scs.stanford.edu/nyu/03sp/sched/bfs.pdf)）算法有一些相似之处。

不过，Casper FFG 并不等同于 PBFT，二者之间存在一些明显差异。下面不是一项严格比较，只会介绍最主要的几点。

PBFT 和 Casper FFG 都“按轮运行”，而且都包含两阶段提交过程。在 Casper FFG 中，完整一轮持续两个时段，但不同轮次会彼此重叠，也就是以流水线方式运行：一轮中的 `PREPARE` 步骤，也就是确证，会与上一轮中的 `COMMIT` 步骤，也就是最终确定，同时发生。这种重叠让 Casper FFG 只需要一种消息类型，也就是包含源投票和目标投票的 attestation。经典 PBFT 则依靠副本（对应这里的验证者）分别广播 `PREPARE` 和 `COMMIT` 消息，各轮严格按顺序执行。

PBFT 和 Casper FFG 也都以某种方式依赖领导者。Casper FFG 中的领导者，是底层共识机制选出的区块提议者，预期每轮都会更换。PBFT 中的领导者称为主节点（primary），只有其他副本认定它离线或发生故障时才会更换。PBFT 有一整套“视图切换”（view change）机制，用于在必要时换用新的领导者。

重要的是，如果超过三分之一的验证者离线，PBFT 会因为无法执行视图切换而停滞。在这种情况下，区块生产会完全停止；这是 PBFT 及其近亲优先保证安全性、而不是活性的结果。如果超过三分之一的验证者离线，Casper FFG 也会在某种意义上停滞，因为最终确定性无法继续推进。不过，没有什么能阻止底层链继续前进，为整个系统提供活性。这是因为 Casper FFG 只是叠加在底层区块提议机制上的覆盖层。

最后，两者的安全保证也不同。PBFT 的安全性，也就是最终确定性，保证当故障副本少于三分之一时，一轮的输出永远不会改变。当然，和往常一样，这项保证最终仍然服从社会共识。PBFT 是一种许可制协议，属于权威证明类别。如果所有获授权参与者串通起来更新软件，它们可以相当轻松地回退系统状态。

Casper FFG 的安全性还增加了一项密码经济保证：除非烧掉至少三分之一的质押，否则不可能最终确定一个相互冲突的检查点。这与 PBFT 提供的是一种大不相同的保证，却非常适合以太坊权益证明协议无需许可的特性。

##### Casper 戒律是最优的吗？

两条 [Casper 戒律](#the-casper-commandments)是否理想，是一个很值得讨论的问题。例如，[上图](#img_consensus_commandment_2a)所示的第一种环绕投票其实没有危害，却仍会导致验证者受到罚没。Daniel Lubarov 在一篇[帖子](https://ethresear.ch/t/casper-ffg-leniency-tweak/2286?u=benjaminion)中讨论了另一种类似情况，并提议把第二条戒律替换为：“禁止验证者在另一张票的跨度内投出一张*最终确定*票。”我们目前禁止的是所有被另一张票跨越的投票。

沿着相似的思路，Justin Drake 提出了一项[严格而直观的 Casper 罚没条件](https://ethresear.ch/t/a-tight-and-intuitive-casper-slashing-condition/3359?u=benjaminion)，把两条戒律合并成一条：

> 验证者不得投出一张会“跳过”自己某张最终确定票 ${\tilde{s} \rightarrow \tilde{t}}$ 的票 ${s \rightarrow t}$，也就是不得满足 $h(s) \le h(\tilde{s})$ 且 $h(t) \ge h(\tilde{t})$［并且两张目标票相互冲突］。

Jacob Eliosoff 的提议[更进一步](https://ethresear.ch/t/simplifying-casper-votes-to-remove-the-source-param-take-two/6398?u=benjaminion)：彻底移除源投票，并相应重新设计罚没规则。

这些方案值得仔细思考，但在我看来，它们一直没有得到广泛支持，原因很简单：我们现有的方案已经足够好，正所谓“没坏就别修”。人们已经投入大量工作来实现、分析和形式化验证当前版本的 Casper FFG。除非某项改动能够带来巨大的收益——例如单时隙最终确定性——否则现在再修改它，很可能得不偿失。

#### 相互冲突的确证

如果你想检验自己对分布式共识推理的掌握程度 &ndash; 这真的不容易 &ndash; 很值得思考一下，为什么检查点需要“已确证”和“已最终确定”两种状态。为什么我看到一个检查点获得 $\frac{2}{3}$ 的超级多数投票后，不能立刻把它标记为已最终确定？

关键在于，确证是一项本地性质，而最终确定性是一项全局性质。

对我来说，*确证*一个检查点意味着：我已经听到 $\frac{2}{3}$ 的验证者表示它们认为这个检查点不错。但这只是我的本地视图，因为其他验证者可能听到了不同消息——我完全不知道它们是否也听到了同样的内容。尽管如此，作为诚实验证者，我仍然承诺永远不会回退自己在本地视图中确证的任何检查点。

对我来说，*最终确定*一个检查点则意味着：我已经听到 $\frac{2}{3}$ 的验证者表示，它们也听到了 $\frac{2}{3}$ 的验证者认为这个检查点不错。现在，我知道 $\frac{2}{3}$ 的验证者知道另有 $\frac{2}{3}$ 的验证者已经把该检查点标记为已确证，因此也知道全局范围内的超级多数验证者都已经承诺永远不回退它。这个检查点在全局范围内都不会被回退。

这些话确实有些绕脑子。要理解为什么必须完整走完这趟往返确认过程——确认所有人都确认了我所确认的事情——最好的方法，或许是看看省略它会怎样导致失败。[^fn-blue-eyes-puzzle]

[^fn-blue-eyes-puzzle]: 如果你*真的*想检验自己是否理解这种“我确认大家都确认了大家已经确认”的逻辑——它正是共识安全性的核心——我强烈推荐挑战一下[蓝眼睛谜题](https://xkcd.com/blue_eyes.html)。我想是 Joseph Poon 在 2018 年初把它介绍给我的。我苦思了足足几个小时才真正想通，但这番努力很值得。网上能够找到答案，不过我还是强烈建议你先认真挑战一次，再去查解法。

##### 简化模型

来看一种极端情况。系统中只有四位验证者：$A$、$B$、$C$ 和 $D$。它们都很诚实，但网络消息可以无限期延迟。为了便于说明，我们假设每个区块高度都有一个检查点。时段从 $0$ 开始任意编号，但区块 $0$ 并不特指创世区块——它当然可以是，只不过那会让后面的描述稍有不同。

###### 时段 1——初始设置

<a id="img_consensus_conflicting_justification_0"></a>
<figure class="diagram" style="width: 80%">

![时段 1 中，验证者 A 与验证者 B、C、D 拥有共同视图。](../images/diagrams/consensus-conflicting-justification-0.svg)

<figcaption>

在时段 $1$ 中，区块 $1$ 包含足以确证检查点 $0$ 的投票。所有验证者都投票 ${0 \rightarrow 1}$。

</figcaption>
</figure>

请记住，只有被收入区块的 Casper FFG 投票才会影响确证和最终确定。开始时，所有验证者拥有共同视图。它们都看到了区块 $1$，而其中包含足以确证检查点 $0$ 的投票。到目前为止，一切都在按理想流程运行。四位验证者投出了同一张票 $0 \rightarrow 1$：源检查点是它们刚刚确证的 $0$，目标检查点则是当前时段的检查点 $1$。这组超级多数投票*本应*让所有验证者都确证检查点 $1$。

###### 时段 2——不一致的确证

问题从这里开始。时段 $2$ 中，验证者 $A$ 被选为区块提议者，但其他验证者出于某种原因没有看到 $A$ 的区块——它在网络中发生了严重延迟，也许是遭到了拒绝服务攻击。因此，验证者 $B$、$C$ 和 $D$ 看不到区块中确证检查点 $1$ 的超级多数链接，也就不知道还有其他人支持检查点 $1$。此时，验证者之间的视图分裂了：$A$ 已经确证检查点 $1$，并作出了不可撤销的承诺；其他验证者仍然认为检查点 $0$ 是最高已确证检查点。

<a id="img_consensus_conflicting_justification_1"></a>
<figure class="diagram" style="width: 80%">

![时段 2 中，验证者 A 与验证者 B、C、D 的视图出现分歧。A 已确证检查点 1，其他验证者却没有。](../images/diagrams/consensus-conflicting-justification-1.svg)

<figcaption>

在时段 $2$ 中，验证者 $A$ 提出区块 $2$。其中包含全部四张 ${0 \rightarrow 1}$ 投票，但验证者 $B$、$C$ 和 $D$ 始终没有看到这个区块。$A$ 看到了超级多数链接 ${0 \rightarrow 1}$，因此把检查点 $1$ 标记为已确证。$B$、$C$ 和 $D$ 在这个时段中没有看到任何投票，所以它们的最高已确证检查点仍是 $0$。$A$ 投票 ${1 \rightarrow 2}$；$B$、$C$ 和 $D$ 则投票 ${0 \rightarrow X}$，其中 $X$ 是一个空检查点。

</figcaption>
</figure>

问题的根源在于，$A$ 已经看到所有其他验证者达成一致，但其他验证者手中没有这项共识存在的证据。从 $B$、$C$ 和 $D$ 各自的角度看，它们都以为只有自己作出了这项判断。它们眼下只能维持现状，等到下一轮再尝试达成一致。[^fn-less-contrived]

[^fn-less-contrived]: 它们很可能已经通过 gossip 看到了彼此的投票；在一个更真实、每个时段包含多个区块的模型中，它们也很可能把这些票收入之后的区块。但这并不能得到保证，而且在我们这个刻意构造的简化模型中，后续收录是不可能发生的。

虽然这对当前例子并不重要，但值得指出：$A$ 确证检查点 $1$ 时，也会最终确定检查点 $0$。$A$ 知道，检查点 $0$ 在全局范围内永远不会被回退，因为它知道至少 $\frac{2}{3}$ 的验证者认为该检查点已确证——它们把它用作了源投票——所以无论发生其他任何事情，它们都不会回退它。

至于时段 $2$ 中的投票，验证者 $A$ 会投 ${1 \rightarrow 2}$，另外三位验证者则会投 ${0 \rightarrow X}$，其中 $X$ 表示它们看到时段 2 的检查点为空。我们还没有介绍空检查点 &ndash; 会留到 Gasper 再讲 &ndash; 现在只需把对空检查点 $X$ 的投票理解成一项声明：时段 $2$ 中的链头仍然是区块 $1$。

###### 时段 3——相互冲突的确证

现在假设时段 $3$ 的区块由 $B$、$C$、$D$ 中的一位提出。这个区块包含三张 ${0 \rightarrow X}$ 投票，却不能包含 $A$ 的投票，因为这张票使用的源检查点不同。反过来，验证者 $A$ 会认为区块 3 无效，因为其中 attestation 的源不是 $A$ 的最高已确证检查点 $1$。从 $B$、$C$ 和 $D$ 的视图来看，三张票足以形成超级多数，因此它们会确证检查点 $X$。

<a id="img_consensus_conflicting_justification_2"></a>
<figure class="diagram" style="width: 80%">

![时段 3 中，验证者 A 与验证者 B、C、D 的视图进一步分歧。A 已确证检查点 1，其他验证者则确证了时段 2 的空检查点。](../images/diagrams/consensus-conflicting-justification-2.svg)

<figcaption>

在时段 $3$ 中，$B$、$C$、$D$ 中的一位发布区块 $3$。其中包含三张 ${0 \rightarrow X}$ 投票，因此 $B$、$C$ 和 $D$ 看到了确证空检查点 $X$ 的超级多数链接。验证者 $A$ 则认为区块 $3$ 无效。

</figcaption>
</figure>

此时，验证者 $A$ 的处境已经无法挽回。$BCD$ 链永远不会用检查点 $1$ 作为源投票，因此 $A$ 永远不会认为它们的 attestation 或区块有效，反过来也是一样。$A$ 的链只能看到 $\frac{1}{4}$ 的投票权重，无法继续确证检查点。唯一的补救办法，是让托管 $A$ 的节点清空数据库，重新同步到规范链。完成后，验证者 $A$ 就能像往常一样重新加入，而且不会面临违反 Casper 戒律的风险。[^fn-extreme-and-contrived]

[^fn-extreme-and-contrived]: 应当承认，这是一个相当极端、刻意构造的例子。实践中几乎不会发生类似情况。

需要注意，我们还没有回答最初的问题。如果验证者 $A$ 当时没有只把区块 $1$ 标记为已确证，而是立刻标记为已最终确定，会怎样？在这个例子中，结果不会有实质差别。区块 $1$ 最终仍然出现在 $B$、$C$、$D$ 推进的规范链上，所以把它标记为已最终确定并不会出问题。

##### 加入攻击者之后

要看清跳过确证步骤为什么危险，我们需要在模型中加入一些攻击行为。假设 $C$ 和 $D$ 不是诚实验证者。

如果 $B$、$C$ 和 $D$ 都像上面那样诚实行事，它们会在时段 $2$ 为区块 $1$ 后面的空检查点 $X$ 投票，再在时段 $3$ 确证它。这样一来，它们就必须把区块 $1$ 留在自己的规范链中，因为 Casper FFG 的分叉选择规则会阻止它们构建一条与之冲突的分支。

但是，如果 $B$、$C$、$D$ 中的大多数不诚实，它们可以通过不投票，让 $X$ 无法得到确证；到了时段 $3$，它们可以选择从区块 $0$ 开始构建一条新分支，因为它仍是它们的最高已确证检查点。这样做会让区块 $1$ 成为孤块。最关键的是，它们可以在*不违反任何罚没规则*的情况下做到这一点。

<a id="img_consensus_conflicting_justification_3"></a>
<figure class="diagram" style="width: 80%">

![不诚实验证者能够让区块 1 成为孤块。](../images/diagrams/consensus-conflicting-justification-3.svg)

<figcaption>

如果 $B$、$C$、$D$ 中的大多数不诚实，它们可以让检查点 $X$ 无法得到确证，并构建一条使区块 $1$ 成为孤块的分支。

</figcaption>
</figure>

现在终于到了关键。如果验证者 $A$ 当时立刻把区块 $1$ 标记为已最终确定，任何依赖 $A$ 所在节点获取链信息的应用和用户都会遭遇灾难。它们会看到一个“已最终确定”的区块，后来却从未出现在 $B$、$C$ 和 $D$ 维护的规范链上。也就是说，它们看到一个“已最终确定”的区块在没有任何验证者受到罚没的情况下被回退，违反了 Casper FFG 的可问责安全性保证。[^fn-ffg-split-views]

[^fn-ffg-split-views]: 如果我们从一开始就假设 $C$ 和 $D$ 由攻击者控制，而且攻击者能够在一定程度上决定 $A$ 或 $B$ 中的谁能看到它们的区块，那么攻击者很容易分裂 $A$ 和 $B$ 的视图，使二者各自在不同分支上确证一个检查点。我把证明过程留给读者作为练习——流程与上面的例子相似。

上面的讨论围绕攻击行为展开。但实际上，要证明我们的观点，*并不需要*假设任何人不诚实。也许只是网络延迟，导致 $C$ 和 $D$ 在时段 $2$ 投出的票没有被收入链。很明显，过早最终确定检查点所造成的糟糕后果，并不依赖超过三分之一的验证者不诚实。这个结果相当危险。

总而言之，只有通过两阶段提交才能保证安全性。它保证被标记为已最终确定的区块始终会出现在规范链中，除非至少三分之一的验证者受到罚没。

##### 总结与思考

通过这个玩具模型，我们看到，只有使用两阶段提交，才能实现 Casper FFG 的各项保证。看到超级多数链接时，我们不能跳过确证，直接进入最终确定。

即使把信标链简化到如此极端的程度，推理起来仍然相当困难。不过，反复确认、再确认，本来就是分布式系统的特点。如果存在一个可信的中央权威，一切都会容易得多。例如，在一场国家领导人选举中，所有人投出选票，由中央机构统计并公布结果——只需一轮就够了。但如果中央机构最终腐败，后果可能极其严重。两阶段提交，就是我们为了让协议不受腐败控制而付出的代价。

#### Casper FFG 的历史

Ethereum 2.0 权益证明共识协议经历了漫长的发展过程。Vitalik 在一组[推文串](https://web.archive.org/web/20230630135150/https://nitter.it/VitalikButerin/status/1029900695925706753)中作了非常精彩的总结（整理后的版本见[这里](https://hackmd.io/@liangcc/BJZDR1mIX?type=view)），其中还链接了 Vlad Zamfir 的回忆文章。

这段历史最早可以追溯到 2014 年 1 月 Vitalik 发表的文章 [Slasher: A Punitive Proof-of-Stake Algorithm](https://blog.ethereum.org/2014/01/15/slasher-a-punitive-proof-of-stake-algorithm)。尽管 Slasher 算法今天几乎没有任何部分仍在使用，但它引入了一个重要思想：惩罚违反协议规则、行为不当的验证者，从而解决我们在 LMD-GHOST 中[讨论过](/part2/consensus/lmd_ghost/#slashing-in-lmd-ghost)的无利害关系问题。罚没机制又为[经济最终确定性](#economic-finality)的构想铺平了道路。

2015 年，Vitalik 开始研究[下注式共识（consensus by bet）](https://blog.ethereum.org/2015/12/28/understanding-serenity-part-2-casper)，它的一种形式后来出现在 2016 年的 [Ethereum 2.0 Mauve Paper](https://docs.google.com/document/d/1maFT3cpHvwn29gLvtY4WcQiI6kRbN_nbCf3JlgR3m_8/edit#heading=h.v9zt0v8gvrdh) 中。他后来把下注式共识[形容为](https://web.archive.org/web/20230630150818/https://nitter.it/VitalikButerin/status/1029902353703391233#m)“一条漫长、绕远，而且最终毫无成果的岔路”。不过，下注式共识率先提出了一个重要思想：在会产生许多分叉的区块生产机制之上，事后赋予区块最终确定性。这正是 Casper FFG 的核心。

我们今天使用的 Casper FFG 机制，真正开始成形是在 2017 年。当时 Vitalik [重新研究](https://web.archive.org/web/20230630151614/https://nitter.it/VitalikButerin/status/1029903234226216960#m)了经典 PBFT 文献。随后出现的[设计](https://medium.com/@VitalikButerin/minimal-slashing-conditions-20f0b500fc6c)，已经显得相当眼熟，不过当时还没有采用“确证”这套术语，而是继续使用 PBFT 的 `PREPARE` 和 `COMMIT`。这项设计真正新颖的地方，是通过罚没条件实现经济最终确定性。当时共有四项罚没条件，后来[减少](https://web.archive.org/web/20230630153358/https://nitter.it/VitalikButerin/status/1029903583897051136#m)为两项[^fn-four-to-two-casper]，并且只使用[一种消息类型](https://ethresear.ch/t/casper-ffg-with-one-message-type-and-simpler-fork-choice-rule/103?u=benjaminion)。

[^fn-four-to-two-casper]: [Casper FFG 论文](https://arxiv.org/pdf/1710.09437.pdf)的脚注 4 解释了为什么把消息类型从四种减少到两种。

在这一时期，Vitalik 的 Casper FFG 与 Vlad Zamfir 的 Casper CBC 共识协议同步发展。正如 Vitalik 在 2016 年 12 月的一篇[博客文章](https://blog.ethereum.org/2016/12/04/ethereum-research-update)中所说，Casper FFG 的设计目标是“在尽可能少地改动工作量证明的前提下，创建一种具备理想性质的简单权益证明协议”。他把这种一贯务实的做法，与 Zamfir 更加纯粹、希望“从头重建共识”的目标作了对比。令人困惑的是，最终得到的两套 Casper 协议，除了权益证明的一般特征之外几乎没有共同之处。尽管如此，Vitalik 偶尔仍会表示，希望以太坊有朝一日能够[切换](https://www.reddit.com/r/ethereum/comments/ajc9ip/comment/eeudjjw/)到类似 Casper CBC 的方案。

[Casper the Friendly Finality Gadget](https://arxiv.org/abs/1710.09437) 论文的第一版于 2017 年 10 月上传，由 Vitalik 和 Virgil Griffith 共同撰写。除去我们会在[下一节](/part2/consensus/gasper/)介绍的 Gasper 相关修改，它描述的方案基本就是我们今天使用的方案。

正如[前文](/part2/consensus/overview/#history)所说，最初的计划是把 Casper FFG 作为覆盖层应用在以太坊现有的工作量证明协议之上。这项工作一度推进得相当深入，[EIP-1011](https://eips.ethereum.org/EIPS/eip-1011) 测试网甚至在 2017 年 12 月 31 日[正式上线](https://web.archive.org/web/20230630135033/https://nitter.it/karl_dot_tech/status/947503029166546946)。

2018 年，人们放弃了 PoW 覆盖层方案，转而通过新的信标链架构直接迈向完整的权益证明。这套架构运行 Gasper 共识，也就是 LMD-GHOST 加 Casper FFG；它正是我们今天使用的架构。

信标链最初的 Casper FFG 规范维护在 [Ethresear.ch](https://ethresear.ch/t/beacon-chain-casper-mini-spec/2760?u=benjaminion) 上，你可以在那里查看文档的修改历史。它已经包含 $k$-最终确定性、一种略显奇怪的 Casper FFG 分叉选择规则，以及沿用至今的两条 Casper 戒律。不过，信标链现在每个时段包含 32 个时隙，而不是当时的 64 个；动态验证者集合机制也没有实现。

当前的 Casper FFG 规范，是信标链状态转换函数中[时段处理](/part3/transition/epoch/)的一部分。

#### 练习答案

下面是[前面练习](#exercise)的答案。

<details>
<summary>答案</summary>

假设 attestation 始终恰好延迟一个时段，因此在时段 $N$ 投出的票要到时段 $N+1$ 才会得到处理。接下来观察 Casper FFG 算法如何推进。

<a id="img_consensus_answer_0"></a>
<figure class="diagram" style="width: 80%">

![验证者为从检查点 0 指向检查点 1 的超级多数链接投票。](../images/diagrams/consensus-answer-0.svg)

<figcaption>

开始时，检查点&nbsp;0 已确证。在时段&nbsp;1 中，所有验证者照常投票 ${0 \rightarrow 1}$。图中用虚线表示超级多数链接投票，因为这些投票要到下一个时段才能处理。

</figcaption>
</figure>

<a id="img_consensus_answer_1"></a>
<figure class="diagram" style="width: 80%">

![验证者为从检查点 0 指向检查点 2 的超级多数链接投票。](../images/diagrams/consensus-answer-1.svg)

<figcaption>

时段&nbsp;1 结束时，由于投票延迟，我们还没有看到任何票，所以检查点&nbsp;1 仍未确证。在时段&nbsp;2 中，所有验证者都投票 ${0 \rightarrow 2}$。

</figcaption>
</figure>

<a id="img_consensus_answer_2"></a>
<figure class="diagram" style="width: 80%">

![验证者为从检查点 1 指向检查点 3 的超级多数链接投票。](../images/diagrams/consensus-answer-2.svg)

<figcaption>

时段&nbsp;2 结束时，我们终于可以处理时段&nbsp;1 的投票。它们会确证检查点&nbsp;1，同时最终确定检查点 0，不过后者与这个例子无关。我们还没有看到时段&nbsp;2 的投票，因此检查点&nbsp;2 仍未确证。在时段&nbsp;3 中，所有验证者都投票 ${1 \rightarrow 3}$。

</figcaption>
</figure>

<a id="img_consensus_answer_3"></a>
<figure class="diagram" style="width: 80%">

![验证者为从检查点 2 指向检查点 4 的超级多数链接投票。](../images/diagrams/consensus-answer-3.svg)

<figcaption>

由于 attestation 延迟，确证状态始终落后一个时段。在时段&nbsp;4 中，所有验证者都投票 ${2 \rightarrow 4}$。

</figcaption>
</figure>

<a id="img_consensus_answer_4"></a>
<figure class="diagram" style="width: 80%">

![一串已确证区块，其中超级多数链接每次都会跳过一个检查点。](../images/diagrams/consensus-answer-4.svg)

<figcaption>

系统从此永远陷入这种“蛙跳式”循环：投票每次都会跳过一个检查点，因为被跳过检查点的确证总要晚一个时段才发生。

</figcaption>
</figure>

</details>

#### 延伸阅读

最初的 [Casper the Friendly Finality Gadget](https://arxiv.org/pdf/1710.09437.pdf) 论文仍然是最权威的参考资料。尽管 Ethereum&nbsp;2.0 实现中的一些细节与论文不同，基础原理仍然相同。

论文还讨论了如何用“怠惰惩罚（inactivity leak）”从灾难性崩溃中恢复，见第 4.2 节。我已经在[其他地方](/part2/incentives/inactivity/)介绍了 Eth2 如何实现怠惰惩罚。

再次推荐 Vitalik 回顾 Casper 历史的[系列推文](https://web.archive.org/web/20230630135150/https://nitter.it/VitalikButerin/status/1029900695925706753)；另外[这里](https://web.archive.org/web/20180816143143/https://www.trustnodes.com/2018/08/16/vitalik-buterin-tells-story-race-vlad-zamfir-implement-proof-stake-casper)和[这里](https://hackmd.io/@liangcc/BJZDR1mIX?type=view)也保存了整理版本。这些资料为 Casper CBC 和 FFG 共识协议的发展提供了非常精彩的一手背景。

在共识层规范中：

  - 确证和最终确定的计算在时段处理期间完成，入口点是 [`process_justification_and_finalization()`](/part3/transition/epoch/#def_process_justification_and_finalization)，主要工作由 [`weigh_justification_and_finalization()`](/part3/transition/epoch/#def_weigh_justification_and_finalization) 完成，其中也包括对 $k$-最终确定性的处理。
  - 奖励和惩罚由时段处理期间的 [`process_rewards_and_penalties()`](/part3/transition/epoch/#def_process_rewards_and_penalties) 应用，不过它只是简单汇总 [`process_attestation()`](/part3/transition/block/#def_process_attestation) 逐个区块计算出的奖励。
  - 违反 Casper FFG 罚没规则的行为由 [`process_attester_slashing()`](/part3/transition/block/#def_process_attester_slashing) 处理。

我读过的 Casper FFG 介绍中，质量较好的一篇由 [Juin Chiu](https://medium.com/unitychain/intro-to-casper-ffg-9ed944d98b2d)撰写。它尤其清楚地解释了 Casper FFG 与经典 PBFT 的关系。Vitalik 的文章 [Minimal Slashing Conditions](https://medium.com/@VitalikButerin/minimal-slashing-conditions-20f0b500fc6c)同样包含许多深刻见解，尽管其中提出的罚没条件后来证明并没有真正做到最小化。

2018 年的论文 [Verification of Casper in the Coq Proof Assistant](https://core.ac.uk/download/pdf/161954227.pdf) 介绍了对 Casper FFG 保证进行形式化验证的一些工作。它研究的是原始论文中的协议，例如不包含 $k$-最终确定性。这篇论文提供了一些很有用的洞见，尤其能够帮助我们理解可行活性证明背后的各项假设。
