<!--
Source: https://eth2book.info/capella/part2/consensus/lmd_ghost/
Upstream commit: e013f03c85a050f4fec6a3fa352672ddbdb197ce
Translation status: draft
-->

### LMD-GHOST <!-- /part2/consensus/lmd_ghost/ -->

<div class="summary">

  - LMD-GHOST 是节点用来确定最佳链的分叉选择规则。
  - 它根据所有活跃验证者的投票，为不同分支分配权重。
  - LMD-GHOST 本身不提供最终确定性，但支持一套确认规则。
  - 罚没机制（slashing）用于解决“无利害关系问题”（nothing at stake problem）。

</div>

#### 引言

这一节会单独介绍 LMD-GHOST，完全忽略叠加在它之上的 Casper FFG 最终确定性机制[^fn-casper-and-gasper-next]。LMD-GHOST 本身就是一套共识机制的核心 &ndash; 它与中本聪共识中的最重链规则一样，都是分叉选择规则 &ndash; 也有自己的一系列性质和取舍。

[^fn-casper-and-gasper-next]: 下一节会介绍 [Casper FFG](/part2/consensus/casper_ffg/)，再下一节则会介绍两者如何组合成 [Gasper](/part2/consensus/gasper/)。

目前，我们只考虑“它如何正常工作”，也就是一切顺利时的流程。至于“它可能怎样出问题”，会留到后面的[问题与修复](/part2/consensus/issues/)一节再看。

#### 命名

LMD-GHOST 这个名字由两个缩写组成，分别是“Latest Message Driven”和“Greedy Heaviest-Observed Sub-Tree”。我们先拆解 GHOST，再解释 LMD。

##### GHOST

GHOST 协议来自 Sompolinsky 和 Zohar 在 2013 年发表的一篇[论文](https://eprint.iacr.org/2013/881)，研究的是如何安全地提高比特币的交易吞吐量。在互联网这种延迟无法控制的网络中，增大区块，或者缩短区块之间的时间间隔，都会让链更容易产生分叉。分叉越多，链重组就越多，而链重组会损害交易安全。研究表明，如果用 GHOST 取代比特币的最长链分叉选择规则，系统面对网络延迟时会更加稳定，从而能够更频繁地产生区块。

GHOST 是“Greedy Heaviest-Observed Sub-Tree”的缩写，这个名字描述了算法的工作方式。我们会在[下文](#finding-the-head-block)详细展开。简单来说，GHOST 的分叉选择不是跟随最重的链，而是跟随最重的子树。它认为，对一个区块投票，不只是支持这个区块，也是在隐含地支持它的每一个祖先区块。因此，整棵子树都拥有相应的权重。

比特币从未采用 GHOST；而且，尽管那篇论文声称以太坊采用过它，以太坊在工作量证明时期其实也没有这样做。以太坊[最初](https://ethereum.org/en/whitepaper/#modified-ghost-implementation)确实计划使用 GHOST，旧工作量证明机制中的“叔块”奖励也与它有关。

##### LMD

以太坊权益证明所使用的 GHOST 协议经过了扩展，能够处理 attestation。在工作量证明中，投票者就是区块提议者：它们把自己的区块构建在某个分支之上，也就相当于为这个分支投票。在我们的权益证明协议中，所有验证者都是投票者。每位验证者平均每 6.4 分钟发布一次 attestation，为自己看到的网络状态投票。因此，在 PoS 中，我们能够获得多得多的信息，了解各参与者眼中的网络是什么样子。

这就是“消息驱动”（message driven）的含义，也是 LMD 中 MD 的来源。推动分叉选择的，不再是提议者添加的区块，而是所有验证者发布的消息，也就是 attestation 和投票。

“L”代表“latest”，也就是“最新”。LMD-GHOST 只考虑每位验证者的_最新_消息，也就是我们从这位验证者那里收到的最近一份 attestation。它之前发出的所有消息都会被丢弃；最新一票则会保留下来，并且无限期地拥有权重。

顺便一提，消息驱动的 GHOST 还有其他版本。Vitalik [最初更青睐](https://web.archive.org/web/20230630135311/https://nitter.it/VitalikButerin/status/1029906757512966144#m) IMD-GHOST，即“Immediate Message Driven”GHOST。据我所能判断[^fn-imd-tricky]，这种方案会无限期保留所有 attestation，分叉选择则依据在相应时刻处于最新状态的 attestation 作出决定。此外还有 [FMD-GHOST](https://ethresear.ch/t/saving-strategy-and-fmd-ghost/6226?u=benjaminion)，即“Fresh Message Driven”GHOST，它只考虑当前时段和前一个时段的 attestation；以及 [RLMD-GHOST](https://ethresear.ch/t/a-simple-single-slot-finality-protocol/14920?u=benjaminion)，即“Recent Latest Message Driven”GHOST，它只在一段可通过参数设置的时段数量内，记住验证者最近的 attestation。

[^fn-imd-tricky]: 我一直没有找到对 IMD-GHOST 清楚易懂的解释。回看[最初那份迷你规范](https://ethresear.ch/t/beacon-chain-casper-mini-spec/2760?u=benjaminion)的修改历史，可以找到一些信息，但仍然很难理解当时真正发生了什么。它最初称为[“递归接近确证”（recursive proximity to justification）](https://web.archive.org/web/2/https://nitter.it/VitalikButerin/status/1029906887376961536#m)，因为它与 Casper FFG 紧密绑定，而 LMD-GHOST 并非如此。

#### 工作原理

归根结底，LMD-GHOST 是一条[分叉选择规则](/part2/consensus/preliminaries/#fork-choice-rules)。给定一棵区块树和一组投票，LMD-GHOST 会告诉我，应该把哪个区块视为最佳链头。由这个链头一路回溯到创世区块，我便得到了一条线性的历史。这个决定来自我在本地看到的链，也就是我的节点已经收到的区块和 attestation。请记住，这里没有任何“上帝视角”；我只能根据自己看到的情况作出判断，而其他节点看到的情况很可能与我不同。基本思路是：诚实验证者会在自己看到的最佳链头上构建区块，也会按照自己看到的最佳链头区块进行投票。

一条好的分叉选择规则应该具备下面这些性质。[^fn-good-fork-choice-rule]

[^fn-good-fork-choice-rule]: 这些性质改编自 Vitalik 很早以前的一篇文章：[《PoS 分叉选择规则应满足的条件》](https://ethresear.ch/t/pos-fork-choice-rule-desiderata/2636?u=benjaminion)。最终确定性那一点，我暂时留到后面再谈。据我所知，针对 LMD-GHOST 是否满足这些性质，并没有太多形式化分析；事实上，我们对 LMD-GHOST 的实现，在某些方面的[表现可能并不理想](https://arxiv.org/pdf/2302.11326.pdf)。不过，在了解这个机制如何工作时，记住这些目标仍然很有帮助。

  - 诚实多数推动进展：如果超过 50% 的节点都按照分叉选择规则构建区块，链就能持续增长，而且较早的区块被回退的可能性会随时间呈指数下降。
  - 稳定性：当前的分叉选择结果，能够很好地预测未来的分叉选择结果。
  - 抗操纵性：即使攻击者暂时控制了某一小部分参与者中的超级多数，它能成功回退区块的可能性仍然很低。

这些性质彼此关联。其中，稳定性对区块提议者尤其重要。当我提出一个区块时，我希望尽可能确定，这个区块会永远留在链上；换句话说，它不会因为链重组而被移出。寻找链头区块，就是要找到这样一个区块：当我在它上面构建新区块后，其他节点最有可能也会把我的新区块视为链头。

接下来，我们把 LMD-GHOST 的工作原理分成两部分。先看 LMD，也就是最新消息；再看 GHOST，也就是如何找到链头。

##### 最新消息

这里所说的“消息”，就是 attestation 中包含的链头区块投票。

###### LMD-GHOST 中的投票

在 attestation 的[数据](/part3/containers/dependencies/#attestationdata)中，链头投票位于 `beacon_block_root` 字段：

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

每位诚实验证者在每个时段恰好发出一次 attestation，其中包含一张票，投给它在发出 attestation 的那一刻认为最合适的链头区块。在每个时段内，验证者集合会被分散安排，因此每个时隙只有 $1/32$ 的验证者发出 attestation。（这个结构中的 `index` 字段，与发出 attestation 的验证者在每个时隙出于运行需要、被进一步划分到最多 64 个[委员会](/part2/building_blocks/committees/)有关。不过，这与 LMD-GHOST 的运行机制无关，因此这里忽略。）

节点既会通过 attestation gossip 直接收到 attestation，也会从区块中间接收到它们。原则上，节点还可以通过其他方式收到 attestation &ndash; 如果我愿意，甚至可以在键盘上手动输入一份 &ndash; 但在实践中，投票只会通过 attestation gossip 和区块传播。

###### 保存最新消息

无论通过什么方式收到一份 attestation，节点都会调用分叉选择的 [`on_attestation()`](/part3/forkchoice/phase0/#on_attestation) 处理函数。在继续处理之前，`on_attestation()` 会先对 attestation 执行一些基本的[有效性检查](/part3/forkchoice/phase0/#validate_on_attestation)：

  - 它是不是太旧了？
    - 它必须来自当前时段或前一个时段。参见 [attestation 的考虑延迟](/part2/consensus/issues/#attestation-consideration-delay)。
  - 它是不是太新了？
    - 它最晚只能来自前一个时隙。参见 [attestation 的时效性](/part2/consensus/issues/#attestation-recency)。
  - 我们是否知道它投票支持的区块，也就是 `beacon_block_root`？
    - 我们必须已经收到这个区块。如果还没有，可能会尝试从其他对等节点获取。
  - 它的签名是否正确？
    - 验证者会为 attestation 签名，也要对自己签署的内容负责。
  - 这份 attestation 是否属于可罚没行为？
    - 我们必须忽略与其他 attestation 相冲突的 attestation。参见 [attestation 冲突行为](/part2/consensus/issues/#attestation-equivocation)。

通过这些检查以及其他一些检查之后，节点会考虑是否把这份 attestation 加入自己的 `Store`。`Store` 是节点保存链状态相关信息的地方，也就是节点眼中的世界。这一步由 [`update_latest_messages()`](/part3/forkchoice/phase0/#update_latest_messages) 完成。如果 `Store` 里还没有这位验证者的链头区块投票，就保存这一票；如果已经有了，那么只有当这张新票的时间更晚时，才用它替换原来的投票。

随着时间推移，节点的 `Store` 会逐渐积累起一份列表，为它听说过的每位验证者保留一张最新的票。

需要注意，一张票只有在产生它的同一时段或下一个时段被节点获知，才能加入 `Store`。但是，它一旦进入 `Store`，就会无限期保留，并持续影响分叉选择，直到被更新的投票替换。这是 LMD-GHOST 与 [Goldfish 协议](https://arxiv.org/pdf/2209.03255.pdf)或 [RLMD-GHOST](https://arxiv.org/pdf/2302.11326.pdf)之间的一个关键区别。

##### 找到链头区块

从本质上说，LMD-GHOST 分叉选择规则就是一个函数：$\text{GetHead}(\text{Store}) \rightarrow \text{HeadBlock}$。前面已经看到，节点的 `Store` 代表它眼中的世界，其中包含它收到的、可能影响分叉选择的所有相关信息。对于这里讨论的纯 LMD-GHOST 算法，[`Store`](/part3/forkchoice/phase0/#store) 中与我们有关的部分如下：

  - 区块树，也就是一份区块列表。区块之间通过父区块链接，在逻辑上连接成一棵树。
  - 验证者的最新消息，也就是投票列表。
  - 验证者的[有效余额](/part2/incentives/balances/)；这些余额根据某个状态计算，并为算法提供权重。

GHOST 算法的目标，是从给定的区块树中选出一个叶子区块。所谓叶子，就是没有任何后代的区块。这个叶子区块将成为我们选中的链头。

我们假设，区块树中的所有区块都来自同一个根区块。在纯 GHOST 算法中，这个根就是创世区块：按照定义，所有区块都必须是创世区块的后代。而在完整的以太坊共识实现中，这个根区块会是最近一个已确证检查点对应的区块。就目前而言，我们只需要知道：GHOST 算法从一个给定区块开始，并忽略所有不是它后代的区块。

###### 计算权重

第一步，是计算树中每个分支的“权重”。从某种意义上说，分支的权重就是它的得分。

一张票的权重，等于投出这一票的验证者的[有效余额](/part2/incentives/balances/)。通常是有效余额上限 32 ETH，但也可能更少。别忘了，这里的一张票指的是我们掌握的、这位验证者的最新消息。

一个分支的权重，等于直接投给其根区块的票的权重，再加上这个区块所有子分支的权重。把子分支的权重计算在内，是因为我们认为，投票支持某个区块，也是在支持它的每一个祖先区块。如果一个分支只有一个叶子区块，它的权重就只是直接投给这个区块的票的权重。

<a id="img_annotated_forkchoice_get_weight_0"></a>
<figure class="diagram" style="width: 90%">

![一棵区块树，其中标出了每个区块的分支权重和投票权重。](../images/diagrams/annotated-forkchoice-get-weight-0.svg)

<figcaption>

$B_N$ 是最近一次把链头票投给区块 $N$ 的验证者的有效余额之和；$W_N$ 是以区块 $N$ 为根的分支的权重。

</figcaption>
</figure>

分支权重 $W_x$ 与区块投票权重 $B_x$ 之间，存在下面这些显而易见的关系：

  - 如果一个分支只包含叶子区块 $L$，那么 $W_L = B_L$。
  - 一个分支的权重，等于直接投给根区块的票的权重，再加上它下方所有分支的权重之和。因此，在图中，$W_1 = B_1 + W_2 + W_3$。
  - 一个分支的权重，等于构成这个分支的整棵子树中，投给所有区块的票的权重之和。

由于投票的权重始终为正，任何区块的权重都不会大于根区块。根区块的权重，等于区块树中投给所有区块的票的权重之和。每位验证者至多只有一条最新消息 &ndash; 也就是一张票 &ndash; 因此，这个权重的上限，就是所有活跃验证者的有效余额总和。[^fn-ignoring-proposer-boost]

[^fn-ignoring-proposer-boost]: 这里忽略了 proposer boost（提议者增强机制），我们会在[后文](/part2/consensus/issues/#proposer-boost)处理它。

###### 找到链头

得到每个分支或子树的权重后，算法会递归向下执行。给定一个区块，我们先选择从它向下延伸的最重分支，再对这个分支的根区块重复同样的过程。如果一个区块只有一个子区块，选择自然一目了然，不需要比较。如果两个或更多分支权重相同，算法就采用一个任意的平局处理规则：选择以哈希值最大的子区块为根的那个分支。最终，我们会走到一个没有子区块的区块。它是叶子区块，也是算法的输出。

现在拆开 GHOST 这个名字，就能看出算法的特点：它是贪婪的（Greedy），不会继续向更深处查看，而是立刻选择当前观察到的最重（Heaviest-Observed）分支；它处理的是子树（Sub-Trees），因为一个分支的权重，等于对应子树中所有区块所获投票的权重之和。

下面来看一个简单例子。在图中，我区分了两种权重：（1）投给某个具体区块的票的权重，也就是标在各区块旁边的数字；（2）分支的权重，也就是我标在区块与其父区块之间连线上的数字。

首先，根据 `Store` 里的最新消息，计算区块树中每个区块获得的投票权重。

<a id="img_annotated_forkchoice_lmd_ghost_0"></a>
<figure class="diagram" style="width: 85%">

![一棵区块树，其中标出了每个区块获得的投票权重。](../images/diagrams/annotated-forkchoice-lmd-ghost-0.svg)

<figcaption>

`get_head()` 从区块树的根区块 $A$ 开始。图中的数字表示每个区块获得的投票权重。

</figcaption>
</figure>

接着，根据每个区块的投票权重，计算每个分支或子树的权重。

<a id="img_annotated_forkchoice_lmd_ghost_1"></a>
<figure class="diagram" style="width: 85%">

![一棵区块树，其中标出了每个区块的投票权重，以及每个分支或子树的权重。](../images/diagrams/annotated-forkchoice-lmd-ghost-1.svg)

<figcaption>

对一个区块调用 `get_weight()` 函数，会返回这个区块及其所有后代构成的整棵子树的总权重。图中，这些权重标在子区块与父区块之间的连线上。

</figcaption>
</figure>

第三步，沿着各棵子树的根区块递归向下，每次都选择权重最大的分支或子树。最终，我们会到达一个叶子区块，它就是选中的链头。

<a id="img_annotated_forkchoice_lmd_ghost_2"></a>
<figure class="diagram" style="width: 85%">

![一棵区块树，其中标出了 GHOST 规则选中的分支。](../images/diagrams/annotated-forkchoice-lmd-ghost-2.svg)

<figcaption>

在区块 $A$ 处，分支 $C$ 更重；到达 $C$ 后，分支 $E$ 更重。区块 $E$ 是叶子区块，因此 GHOST 会选择它作为链头。我们的区块链是 $[A \leftarrow C \leftarrow E]$。如果使用“最长链”规则，选中的会是区块 $G$，尽管验证者中只有少数支持这个分支。

</figcaption>
</figure>

假设以 $B$ 和 $C$ 为根的两棵子树权重相同，我们就比较区块 $B$ 和 $C$ 的哈希值，选择数值较大的一个。这只是一种完全任意的平局处理机制。

###### 规范实现

规范中实现上述全部逻辑的是 [`get_head()`](/part3/forkchoice/phase0/#get_head)。它从根开始沿区块树逐层前进，在每个分叉处选择最重的分支。计算子树权重的代码则位于 [`get_weight()`](/part3/forkchoice/phase0/#get_weight)。

如果查看 [`get_weight()`](/part3/forkchoice/phase0/#get_weight)，你会发现它比这里介绍的内容更复杂，原因是其中还有一种名为 proposer boost 的机制。我们会在[问题与修复](/part2/consensus/issues/)一节详细讨论 proposer boost。

#### 直观理解

了解 GHOST 协议如何工作之后，我们也许更容易直观地理解，为什么它比最长链规则更合适。出现分叉，往往说明区块在网络中的传播时间，已经和区块产生间隔（也就是时隙）处在同一个数量级，甚至更长。简单来说，不是所有验证者都能及时看到全部区块，再为它们发出 attestation 或在它们之上构建新区块。[^fn-toward-12s]

[^fn-toward-12s]: Vitalik 的文章[《迈向 12 秒的区块时间》](https://blog.ethereum.org/2014/07/11/toward-a-12-second-block-time)对工作量证明语境中的这个问题作了精彩分析。不过，其中大部分内容并不能直接套用到我们的 PoS 实现上；仍然适用的一点是，GHOST 能帮助我们理解一个充满分叉的网络。

在这种情况下，我们希望尽可能利用所有可用信息。如果验证者分别投票支持同一个父区块的两个不同子区块，这些票应该共同表明：尽管验证者对具体选择哪个子区块意见不一，但它们都支持父区块所在的分支。GHOST 的实现方式很简单：投给子区块的一票，会同时增加它所有祖先区块的权重。因此，需要作出选择时，我们会偏向得到验证者总体支持最多的分支。[上图](#img_annotated_forkchoice_lmd_ghost_2)就展示了这一点：尽管直接投给区块 $B$ 的票比直接投给区块 $C$ 的更多，但总体上有更多验证者把最新一票投给了分支 $C$，因此分支 $C$ 会胜过分支 $B$。

最长链规则会丢掉这些信息，甚至可能让一个只有少数验证者参与构建的分支胜出。

#### 确认规则

在工作量证明中，能够作为分叉选择输入的数据只来自区块生产，而一个区块只能反映某位矿工发布它时所看到的网络状态。

以太坊的权益证明协议则拥有多得多的信息。除了区块提议者看到的情况，每隔 12 秒，我们还会收到来自验证者集合中 $\frac{1}{32}$ 验证者的链头区块投票。

原则上，这些额外信息应该能让我们很快就高度确定：一个区块会继续留在规范链上，还是有被回退的危险。工作量证明链通常会根据区块获得的确认次数作出经验判断，也就是说，一个区块后面构建的区块越多，人们就认为它被回退的概率会呈指数下降。一般来说确实如此，但在高延迟环境中，这套判断可能严重失效，例如攻击者正在秘密构建一条更长的链。

权益证明给出的最终答案是最终确定性，我们会在下一节介绍。LMD-GHOST 本身并不提供最终确定性。不过，我们仍然可以问：有没有一种类似工作量证明确认规则的经验判断可供使用？事实证明，[确实有](https://ethresear.ch/t/confirmation-rule-for-ethereum-pos/15454?u=benjaminion)。而且，它比 PoW 的确认规则更进一步：它不是给出一个概率，而是直接对区块是否安全给出“是”或“否”的结论。

Aditya Asgaonkar 在一篇[博客文章](https://web.archive.org/web/20240422100537/https://www.adiasg.me/confirmation-rule-for-ethereum/)及其[配套论文](https://arxiv.org/abs/2405.00549)中描述了确认规则的细节。大体思路是：对区块 $b$ 计算两个值 $q$ 和 $q_\text{min}$。当 $q > q_\text{min}$，_并且_网络仍接近同步时，就可以确认这个区块是“安全的”。我们能够完全确信它不会被链重组移出。

$q^n_b$ 的定义是：在时隙 $n$，以区块 $b$ 为根的子树权重，除以从 $b$ 产生以来投出的所有票的总权重。简单来说，如果区块 $b$ 被提出后的几个时隙里，有 80% 的验证者投票支持 $b$ 或 $b$ 的某个后代，那么 $q^n_b$ 就是 $0.8$。

$q_\text{min}$ 的定义是 $\frac{1}{2} + \beta$，其中 $\beta$ 是我们认为由攻击者控制的质押比例。这个比例究竟是多少并不确定，但我们假设它小于三分之一；否则，我们就有大麻烦了。

现在，如果对于区块 $b$ 及其所有尚未最终确定的祖先 $b'$，都有 $q^n_{b'} > q_\text{min}$，那么区块 $b$ 就被认为已经确认，也就是“安全的”。

背后的思路是：一旦通往区块 $b$ 的分支积累了可用投票权重的简单多数，所有诚实验证者就会继续为这个分支投票，因此它能无限期保持多数。有一种情况会让这个判断失效：不诚实验证者把票转投到另一个分支，让那个分支反过来取得多数。正因如此，我们要在基本的多数安全参数 $\frac{1}{2}$ 上加上比例 $\beta$。这样，即使所有不诚实验证者都更换分支，我们的分支仍能保持多数。另一种失效情况是，网络开始出现延迟或分区，也就是失去同步，导致一些诚实验证者无法看到其他诚实验证者的投票。因此，这条规则依赖网络保持足够同步。

这个思路看起来非常直观，但它与 Casper FFG 的集成还会带来一些重要而微妙的复杂问题，并使确认规则发生变化。因此，真正需要使用这条规则的人应该查阅[完整论文](https://arxiv.org/abs/2405.00549)。此外，[proposer boost](/part2/consensus/issues/#proposer-boost)会让恶意区块提议者更容易通过链重组移除某个区块，所以确认规则也需要把它计算在内。

下表总结了区块的确认规则与最终确定性之间的区别。

| &nbsp;   | 确认      | 最终确定性 |
| ----     | --------          | -------- |
| 时间 | 理想情况下为一个时隙；更一般地说，不到一分钟。 | 至少两个时段，即 13 分钟。 |
| 假设 | 网络在达到最终确定之前始终保持同步。 | 不需要网络同步假设。 |
| 失效条件 | 如果网络没有保持同步，已经确认的区块仍可能被链重组移出。 | 如果超过 $\frac{1}{3}$ 的验证者实施可罚没行为，一个与之冲突的区块也可能达到最终确定。 |

在我写作本书时，客户端软件还没有实现这套确认规则；以后应该会通过[安全区块（safe block）](/part3/safe-block/)规范提供它。

#### LMD-GHOST 中的激励

加密经济系统保护自身安全的一种方式，是奖励良好行为，惩罚不良行为。在我们对 LMD-GHOST 的实现中，区块提议者和 attester（attestation 发出者）会以不同方式获得奖励，前提是它们准确找到了链头。

区块提议者为什么应该在最佳链头上构建，原因很清楚。如果它没有这样做，自己的区块就很可能无法进入最终的规范链 &ndash; 而是成为孤块 &ndash; 这样一来，提议者将得不到任何区块奖励。这是一种隐式激励，而不是协议直接发放或扣除的显式激励。工作量证明中的矿工也面临类似情况。

相比之下，验证者会因为准确投票而直接获得奖励。当验证者准确投出链头票，并且它的 attestation 在紧接着的下一个时隙被收入区块时，就会获得[一笔微奖励](/part2/incentives/rewards/#introduction)。一位表现完美的验证者，大约会有 22% 的协议奖励来自准确的链头投票。反过来，提议者也有动力把这类 attestation 收入区块，因为每成功收入一份，它都能获得相应比例的微奖励。

如果一张票与最终形成的规范链一致，它就是准确的。假设验证者投票支持前一个时隙的某个区块，而规范链在这个时隙确实包含同一个区块，它就能获得奖励。又或者，验证者投票支持更早时隙的某个区块，表示中间出现了空时隙；只要规范链从那个区块到当前时隙之间同样跳过了这些时隙，它也能获得奖励。

如果验证者投出的链头票不准确，或者这张链头票没有在一个时隙内被收入链上，它也不会受到惩罚。信标链承受压力、区块迟到或缺失时，正确判断链头并不容易，而这往往不是验证者自身的过错。因此，人们认为在这种情况下惩罚验证者并不公平。[^fn-head-block-penalty]

[^fn-head-block-penalty]: 最初的 Phase 0 规范[确实会惩罚](https://benjaminion.xyz/eth2-annotated-spec/phase0/beacon-chain/#components-of-attestation-deltas)没有投中链头的情况。这项惩罚在 [Altair 升级](/part4/history/altair/)改革奖励核算方式时被移除了。

#### LMD-GHOST 中的罚没机制

权益证明设计的一项重大突破，是采用罚没机制来绕开[“无利害关系问题”](https://ethereum.stackexchange.com/questions/2402/what-exactly-is-the-nothing-at-stake-problem)。这个问题的本质在于：在权益证明中，验证者发布多条互相矛盾的消息、作出冲突行为（equivocation），几乎不需要付出成本。

解决办法相当优雅：检测验证者何时作出了冲突行为，然后惩罚它。这种处罚称为[“罚没”（slashing）](/part2/incentives/slashing/)，包括扣除验证者的一部分质押，并把它逐出协议。验证者会为消息进行数字签名，因此，只要找到两条互相矛盾、且带有签名的消息，就能得到它行为不当的确凿证据，从而有把握地实施罚没。

“Slashing”这个名字来自 Vitalik 在 2014 年初提出的 [Slasher](https://blog.ethereum.org/2014/01/15/slasher-a-punitive-proof-of-stake-algorithm) 算法。那是一个非常早期的方案，目标是解决无利害关系问题。我们目前的设计与 Slasher 已经不太相像，但还是继承了一些东西，尤其是这个名字。

##### 提议者罚没

轮到某位验证者在特定时隙产生区块时，它应该运行[分叉选择规则](/part2/consensus/preliminaries/#fork-choice-rules)，决定把自己的区块构建在哪个现有区块之上。它的目标，是根据手中的证据，找出最有可能最终成为规范链的分叉。也就是说，这个分叉最终会成为所有正常运行的验证者共同收敛到的选择。

<a id="img_consensus_nas_0"></a>
<figure class="diagram" style="width: 70%">

![一棵出现分叉的区块树，提议者需要选择在哪个候选链头上构建区块。](../images/diagrams/consensus-nas-0.svg)

<figcaption>

区块提议者需要选择把新区块构建在哪个区块之上。最佳策略，是按照分叉选择规则的判断，选择最不可能被链重组移出的区块。

</figcaption>
</figure>

可是，为什么非得作出选择呢？在权益证明中 &ndash; 与工作量证明不同 &ndash; 验证者产生区块几乎不需要成本。因此，一个看似不错的策略是同时提出多个区块，在每个可能的链头上各构建一个。这样一来，我的区块中至少有一个肯定能进入最终的规范链。

<a id="img_consensus_nas_1"></a>
<figure class="diagram" style="width: 70%">

![一棵出现分叉的区块树，提议者在两个候选链头上都构建了区块。](../images/diagrams/consensus-nas-1.svg)

<figcaption>

如果没有惩罚，懒惰或不诚实的提议者可能会选择同时延长分叉的两侧。

</figcaption>
</figure>

我们不希望看到这种情况，因为它会延长分叉存在的时间，让网络无法收敛到一条线性历史。链的用户可能判断不出哪一个分叉才是正确的，因此容易遭受双花攻击，而这正是我们想要避免的事情。

这就是前面所说的[无利害关系问题](https://ethereum.stackexchange.com/questions/2402/what-exactly-is-the-nothing-at-stake-problem)。解决办法，是检测这两个互相矛盾的区块，并罚没提出它们的验证者。

协议本身不会直接检测提议者的冲突行为，而是依靠第三方构造一份冲突行为证明，也就是一个 [`ProposerSlashing`](/part3/containers/operations/#proposerslashing) 对象。这份证明只包含两个签过名的信标区块头，但已经足以证明提议者在同一个时隙为两个区块签了名。后续的区块提议者会把这份证明收入区块，并因此获得丰厚奖励；协议则会罚没违规验证者的余额，并把它逐出活跃验证者集合。

##### attestation 发出者的罚没

同样，轮到验证者发布 attestation 时，它应该运行自己的分叉选择规则，为它认为最合适的链头区块投票。这里的问题是，攻击者可以发出多份互相矛盾的 attestation，制造或延长分叉，让网络无法收敛到一条链。即使一位大体诚实的验证者，面对一个刚好卡在时间边界上的迟到区块，也可能忍不住发出两份 attestation：一份投票支持这个区块，另一份投票认定这是一个空时隙。如果这种行为不会受到处罚，它就能借此两头下注，降低投错方向、拿不到奖励的风险。

解决办法仍然一样：检测并惩罚互相矛盾的 attestation。也就是说，同一位验证者在同一个时隙为不同链头区块发出的 attestation。

#### 历史

以太坊的 LMD-GHOST 分叉选择，源自 Vlad Zamfir 对 Casper CBC 协议的研究。这个协议当时称为 Casper TFG，不要把它与完全不同的 Casper FFG 混淆[^fn-naming-in-ethereum]。Casper TFG 在 2015 年[首次公布](https://blog.ethereum.org/2015/08/01/introducing-casper-friendly-ghost)。Zamfir 后来在 2017 年的论文 [《Casper the Friendly Ghost》](https://raw.githubusercontent.com/vladzamfir/research/master/papers/CasperTFG/CasperTFG.pdf)中，描述了如何把 Sompolinsky 和 Zohar 的 [GHOST](https://eprint.iacr.org/2013/881) 协议与一种“最新消息”结构组合起来。

[^fn-naming-in-ethereum]: 欢迎体验在以太坊里给事物命名的乐趣。

到 2018 年 8 月，Vitalik [仍然更青睐](https://web.archive.org/web/20230630135358/https://nitter.it/VitalikButerin/status/1029906887376961536#m)一种名为 [IMD-GHOST](https://ethresear.ch/t/immediate-message-driven-ghost-as-ffg-fork-choice-rule/2561?u=benjaminion) 的分叉选择规则。它之前称为“递归接近确证”（Recursive Proximity to Justification），比我们今天所用的纯 LMD-GHOST 更关注最终确定和确证。随着 [Eth2 共识迷你规范](https://ethresear.ch/t/beacon-chain-casper-mini-spec/2760?u=benjaminion)不断演变，IMD-GHOST 在 2018 年 11 月被改成了 LMD-GHOST[^fn-see-the-changes]，原因是人们担心 IMD-GHOST 的[稳定性属性](https://ethresear.ch/t/beacon-chain-casper-mini-spec/2760/17?u=benjaminion)。

[^fn-see-the-changes]: 点击[迷你规范](https://ethresear.ch/t/beacon-chain-casper-mini-spec/2760?u=benjaminion)标题附近的铅笔图标，可以查看它的修改历史。

2018 年 11 月那份[迷你规范](https://ethresear.ch/t/beacon-chain-casper-mini-spec/2760?u=benjaminion)对 LMD-GHOST 的描述，基本就是我们今天仍在使用的方案。

#### 延伸阅读

请记住，这一节只介绍了纯粹形式的 LMD-GHOST。在以太坊完整的共识协议中，LMD-GHOST 与 Casper FFG 集成后会有所改变，我们会在 [Gasper](/part2/consensus/gasper/)一节看到这一点。[proposer boost](/part2/consensus/issues/#proposer-boost)也会对它进行修改，后文同样会介绍。

共识规范仓库中的[分叉选择](https://github.com/ethereum/consensus-specs/blob/v1.3.0/specs/phase0/fork-choice.md)文档包含相关规范。我的带注释规范在下面几个位置介绍了它们：

  - [`get_head()`](/part3/forkchoice/phase0/#get_head) 是分叉选择的入口点，用来获得对当前最佳链头区块的判断。
  - [`get_weight()`](/part3/forkchoice/phase0/#get_weight) 实现了 LMD-GHOST 算法。
  - [`on_attestation()`](/part3/forkchoice/phase0/#on_attestation) 处理函数负责让分叉选择获知 LMD-GHOST 投票。
    - 这些投票的验证工作主要由 [`validate_on_attestation()`](/part3/forkchoice/phase0/#validate_on_attestation) 完成。
    - [`update_latest_messages()`](/part3/forkchoice/phase0/#update_latest_messages) 负责维护最新消息的记录。

Vitalik 的[带注释分叉选择](https://github.com/ethereum/annotated-spec/blob/master/phase0/fork-choice.md)，其引言部分是一篇非常出色的概览，尽管规范本身的一些细节现在已经过时。Vitalik 的 [CBC Casper 教程](https://web.archive.org/web/20231102070341/https://vitalik.ca/general/2018/12/05/cbc_casper.html)中介绍 LMD-GHOST 的部分，也解释得很好。后面关于 Casper CBC 最终确定性的内容可以忽略——那与我们无关。

关于以太坊当前实现的 LMD-GHOST 存在哪些弱点，[RLMD-GHOST](https://arxiv.org/pdf/2302.11326.pdf)论文作了一些回顾。例如，LMD-GHOST 无法在参与情况动态变化时保证安全 &ndash; 也就是大量验证者离线时 &ndash; 此外还存在其他问题。后面我们会讨论其中[一些问题](/part2/consensus/issues/)，但如果你想提前了解，这篇论文的引言很值得一读。
