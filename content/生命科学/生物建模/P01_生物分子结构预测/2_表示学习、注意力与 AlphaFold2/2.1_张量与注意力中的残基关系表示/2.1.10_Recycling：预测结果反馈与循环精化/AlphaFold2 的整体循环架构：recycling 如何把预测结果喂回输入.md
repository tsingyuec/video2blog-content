# AlphaFold2 的整体循环架构：recycling 如何把预测结果喂回输入

> 视频来源：[《AlphaFold2算法讲解（四）》](https://www.bilibili.com/video/BV1QkvkB4EXK/)（Bilibili · 乔夏想当个科学家）｜时长约 32 分钟
>
> 导读：这是一支两人对谈式的补充材料精读，全程对着 AlphaFold2 补充材料的伪代码一页页念。前几讲（同系列的「一」「二」）已经把 linear、attention、外积均值、三角乘法、三角注意力这些"零件"拆完了，这一讲把它们装回整机：Algorithm 2 的最外层 for 循环就是 recycling，Algorithm 32 是回灌时用的嵌入函数，Algorithm 6 的 48 层与 Algorithm 20 的 8 层是循环体内部的两段残差网络。本文只讲"整体怎么循环"这一层，各模块内部细节留给 2.1.5～2.1.9；结构模块与损失函数另讲，这里只到"single representation 交给结构模块"为止。

## 本讲要解决的核心问题（SCQA）

**背景**：前面几讲已经把 AlphaFold2 的零件拆开看过——MSA 表示与 pair 表示怎么互相读取、外积均值怎么把 MSA 的信息搬到 pair 上、三角乘法与三角注意力怎么用第三个残基修正一条边。每个零件单独看都能看懂。

**冲突**：但零件看懂不等于整机看懂。AlphaFold2 的补充材料里，Algorithm 1 才是"整个 AlphaFold 在干什么"的那一页，而这一页最外层不是某个模块，是一个 **for 循环**：它把 Evoformer 的输出和结构模块的输出又送回自己的输入。如果只盯着模块内部，就永远不知道"预测一次"到底是怎么发生的——为什么会有"跑 4 次"这种说法、每次循环里到底换了什么、循环完了又怎么变成坐标。

**疑问**：这个最外层循环的输入和输出分别是什么？上一轮的预测结果是以什么形式塞回输入的？循环次数是几？循环体内部那 48 层和循环本身是什么关系？

**回答（中心思想）**：AlphaFold2 在推理时是一个**外层循环套内层堆叠**的结构：外层 for 循环跑 $N_{\text{cycle}}$ 次（伪代码里取 4），每次把"上一轮输出的 MSA 表示、pair 表示、以及上一轮预测出的主链坐标"经 `RecyclingEmbedder` 加回本轮输入；内层是 48 个权重互不共享的 Evoformer 块（残差网络），再往后是 8 个权重共享的结构模块块。**外层循环共享同一套权重，因此它不是"复制三份模型"，而是同一个模型拿自己上一次的答案当草稿再改一遍**；内层 48 层则是逐层更新、每层权重都不同。这两件事必须分开看。

---

## 一、把 AlphaFold2 看成一个大 for 循环

### 1.1 最外层的输入和输出是同一批东西

讲者一上来就把视角拉到最高处，先不看模块，先看循环的进出口：

![补充材料 Algorithm 2（AlphaFold Model Inference）：函数签名的参数列表里写着 N_cycle = 4、N_ensemble = 3，下面是 Recycling iterations 的 for 循环](assets/AlphaFold2%20的整体循环架构：recycling%20如何把预测结果喂回输入/00051.webp)

[【跳转到 00:51】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=51)

屏幕上这一页就是整机的总纲。讲者的第一句话是：

> 「它这个大结构的话，我们先看一下，它是一个大的 for 循环，你发现了吗？for 循环里面还有小 for。」[【跳转到 00:06】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=6)

为什么先盯最外层？因为**最外层的输入输出最能说明"这个网络在反复干什么"**：

- 输入：MSA 的那个 representation、pair representation，还有"我们上一次讲的、最后每一个原子的那个坐标"；
- 输出：「你再看这个 for 循环输出的也是这些东西」[【跳转到 00:51】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=51)。

输入和输出是同一批东西，这就意味着它可以自己接自己：

> 「这个 block 的输入输出又变成它的输入……它就是以这种形式的结构。然后这个其实它就是自己在一次一次地去迭代、去优化。」[【跳转到 01:36】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=96)

用一行式子写出来，讲者说的是：假设这一整套东西是函数 $F$，那么

$$
x_4 = F(x_4), \qquad \text{一共执行四次}
$$

这里的写法是讲者口述的直观表达：把"跑一轮"记成 $F$，跑完的输出再喂回去，跑四轮就是 $F$ 套四次。**关键不在这个记号，而在于"输出能当输入用"这件事本身**——这正是循环神经网络（RNN）的定义性特征，讲者也直接点了名：「这是第一个非常重要的点，就是神经网络里面的 architecture，这个叫循环神经网络。」[【跳转到 02:21】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=141)

### 1.2 伪代码把循环次数写死为 4

![补充材料 Algorithm 2 的上半页：第 2 行的 for 循环后面标着 shared weights，第 3～4 行是 ensemble 的累加桶与内层循环](assets/AlphaFold2%20的整体循环架构：recycling%20如何把预测结果喂回输入/00186.webp)

[【跳转到 03:06】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=186)

循环次数在函数签名里就给了。屏幕上 Algorithm 2 的参数列表最后写着 $N_{\text{cycle}} = 4$ 与 $N_{\text{ensemble}} = 3$，第 2 行是遍历 $c \in [1, \dots, N_{\text{cycle}}]$ 的 for 循环，行尾注释是 shared weights。讲者的原话是「它一共执行了四次这个操作，因为它的 N_cycle 等于四」[【跳转到 01:36】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=96)。

这里有两个细节值得单独记住：

1. **`# shared weights` 是注释，不是装饰**。它说明这 4 次循环用的是**同一套参数**，不是 4 个独立的网络。这一点在第二节之后会反复用到。
2. **$N_{\text{ensemble}} = 3$ 是另一个维度的循环**，写在同一个签名里，但它的语义完全不同——它是在每一次 recycling 内部，用不同的 MSA 采样各跑一遍再平均（屏幕第 3～4 行：先写 Average representations in ensemble，再遍历 $n \in [1, \dots, N_{\text{ensemble}}]$，同样标注 shared weights）。这一层与 2.1.9 之后要讲的"多模型采样"是同一类东西，第五节会专门区分。

### 1.3 循环体内部：48 层是残差网络，不是循环

把镜头推进一层，看这个 for 循环的肚子里是什么。讲者的顺序是：先 embedding，再 Evoformer，再结构模块。

![补充材料 Algorithm 2 的中段：第 6 行 RecyclingEmbedder 把上一轮输出注入，第 17 行 EvoformerStack，第 18 行把本轮结果累加进 m̂、ẑ、ŝ](assets/AlphaFold2%20的整体循环架构：recycling%20如何把预测结果喂回输入/00366.webp)

[【跳转到 06:06】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=366)

这张图里能同时看到三件事：第 6 行的 `RecyclingEmbedder`（上一轮输出注入）、第 17 行的 `EvoformerStack`（主干）、第 18 行把本轮的 $\hat{m}_{1i}$、$\hat{z}_{ij}$、$\hat{s}_i$ 累加上本轮算出的 $m_{1i}$、$z_{ij}$、$s_i$（把结果累加进"待平均"的桶里）。

而 Evoformer 自己也是一个 for 循环：

![补充材料 Algorithm 6（Evoformer stack）：N_block = 48，循环体里依次是 MSA stack、Communication、Pair stack，最后第 12 行 s_i = Linear(m_1i) 抽出 single representation](assets/AlphaFold2%20的整体循环架构：recycling%20如何把预测结果喂回输入/00979.webp)

[【跳转到 16:19】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=979)

讲者在这里特意停下来做了一次对比，因为"两个 for 循环"很容易被混为一谈：

> 「它这里面的 architecture 你也要稍微注意一下，它也是一个 for 循环，然后 48 个 block。然后它这个循环的逻辑和刚刚那一个、就是我说它大框架是循环网络嘛，它们的逻辑又不太一样。」[【跳转到 24:34】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1474)

不一样在哪？讲者的解释是：

> 「你看它这个，它加的是上一步的那个结果做了某些运算之后再给它加进来……这种结构叫什么呢？叫残差网络。因为它真正更新的是上一步和下一步之间的那个残差。」[【跳转到 25:19】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1519)

也就是说：

| 层级 | 循环的是什么 | 权重 | 更新的对象 |
| --- | --- | --- | --- |
| 外层 recycling | 整个 embedding + Evoformer + 结构模块 | **共享**一套 | 下一轮的输入（表示与坐标） |
| 内层 Evoformer | 48 个 block | **不共享**，每层一套 | 同一轮内的表示，逐层加残差 |
| 结构模块内部 | 8 个 block | **共享**一套 | 同一轮内的残基位姿，逐块加残差 |

表格第三行在第四节会看到证据。这里先把讲者的结论记住：整个 AlphaFold2 的"大框架是循环神经网络"，而 Evoformer 内部是残差网络——**两个 for 循环长得像，语义完全不同**。

---

## 二、recycling 到底往输入里塞了什么

外层循环要能"自己接自己"，必须有一个把上一轮输出翻译成"本轮输入格式"的部件。这就是 Algorithm 32 的 `RecyclingEmbedder`。

### 2.1 坐标先变成距离，再变成 one-hot，再变成向量

![补充材料 Algorithm 32（Embedding of Evoformer and Structure module outputs for recycling）：d_ij 是 Cβ 原子间距，one_hot 的分箱从 3% Å 到 21% Å，最后 z_ij = d_ij + LayerNorm(z_ij)](assets/AlphaFold2%20的整体循环架构：recycling%20如何把预测结果喂回输入/00231.webp)

[【跳转到 03:51】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=231)

这一页只有五行，但它是整个 recycling 的核心。讲者把它拆成三步讲：

> 「怎么实现的呢？它去算了那个坐标的、根据坐标去算实际的物理的那个距离，然后把那个距离用我们之前讲的那个 one-hot encoder 给它转成零一向量表示的那种形式，再给它转成 linear 做一个嵌入。然后这个东西它最后是放到那个 pair representation 里面的。」[【跳转到 03:51】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=231)

对应到伪代码：

1. **算距离**：$d_{ij} = \lVert \vec{x}_i^{C\beta} - \vec{x}_j^{C\beta} \rVert$，即两个残基的 $C\beta$ 原子之间的距离（甘氨酸没有 $C\beta$，用 $C\alpha$ 代替，屏幕上标注了 `Cα used for glycin`）。
2. **分箱 + one-hot + 线性层**：$\mathbf{d}_{ij} = \mathrm{Linear}(\mathrm{one\_hot}(d_{ij}, \mathbf{v}_{\text{bins}}))$，分箱边界是 $3\%\,\text{Å}, 5\%\,\text{Å}, \dots, 21\%\,\text{Å}$。注意是**百分比**，也就是按"当前预测里这条边有多长"的相对尺度分箱，而不是固定 Å 数。
3. **加回 pair 表示**：$\tilde{z}_{ij} = \mathbf{d}_{ij} + \mathrm{LayerNorm}(z_{ij})$。

为什么坐标不能直接喂回去？因为**坐标是绝对位置，而网络需要的是相对几何**。同一张结构整体平移旋转一下，坐标全变，但距离不变。把坐标折成距离、再折成 one-hot 向量，就得到了一个"只描述几何关系"的量，可以直接加到 pair 表示上——而 pair 表示本来就是"残基 $i$ 和 $j$ 之间是什么关系"的容器。

### 2.2 MSA 表示：只回灌第一行

Algorithm 32 的第 4 行是 $\tilde{m}_{1i} = \mathrm{LayerNorm}(m_{1i})$。注意下标是 $1i$ 而不是 $si$——**只取 MSA 表示的第一行**。

讲者对这个下标的解释很直白：

> 「上一轮输出的那个 $m^s_1$ 这个东西……它相当于就是 $(m, r, c)$ 的 MSA representation，只看第一行的话，相当于就是只看那个 query sequence。因为它第一行是那个 query，后面的都是 reference。所以这个 $m^s_1$ 相当于就是：我们不要从 feature 里面得到的那些 MSA representation 了，我们直接用上一轮得到的 $m^s_1$ 作为我第二轮的 MSA representation。」[【跳转到 04:36】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=276)

这段话里有两层信息：

- **为什么只用第一行**：MSA 表示的第一行对应 query 序列本身，其余行是同源序列。要预测的是 query 的结构，所以回灌 query 那一行就够了；reference 那些行的表示不需要被"上一轮的答案"污染。
- **回灌是"替代"而不是"叠加"**：讲者说得很清楚——第二轮不再用从特征算出来的 MSA 表示，而是直接用上一轮的 $m^s_1$。这一点与 pair 表示不同（pair 是加），值得记下来。

### 2.3 三个表示的回灌方式汇总

把第二节和第一节合起来，一次 recycling 的"注入"动作可以整理成：

| 回灌对象 | 来源 | 处理方式 | 注入方式 |
| --- | --- | --- | --- |
| pair 表示 $z_{ij}$ | 上一轮 Evoformer 输出的 $z_{ij}$ | LayerNorm 后与距离嵌入相加 | **加**到本轮 pair 表示 |
| MSA 表示 $m_{1i}$ | 上一轮 Evoformer 输出的第一行 | LayerNorm | **替代**本轮 MSA 表示的第一行 |
| 主链坐标 $x_i^{C\beta}$ | 上一轮结构模块输出的坐标 | 算距离 → one-hot → Linear | 并入上面的 pair 距离嵌入 |

讲者在总结这一步时用了一句话：「第一步就是找那个原始的嵌入，第二步就是用上一步的那个结果加进来。这个 $z_{ij}$ 就是直接加，它里面相当于上一步的那个 pair representation 和坐标信息都加了进来。」[【跳转到 12:00】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=720)

**这就是 recycling 的全部机制**：没有新模块、没有新参数分支，只是把上一轮的三个输出按各自的格式翻译一遍，加回本轮的输入。讲者在另一处也强调过这一点——补充材料原文写的是 "This is the only mechanism employed for recycling previous predictions, and the rest of the network is identical on all recycling iterations"（屏幕上可见），也就是**除了这个嵌入，每一轮循环里跑的东西完全一样**。---

## 三、循环体里另外两路输入：template 与 extra MSA

recycling 是"把上一轮结果喂回来"，但每一轮循环的输入里还有两路**不随轮次变化**的东西：template 和 extra MSA。它们不是 recycling 的一部分，但都发生在同一个 for 循环体内，讲者按伪代码顺序讲了二十来分钟。这里只保留与"循环结构"相关的部分，模板与 MSA 的内部机制不展开（见 2.1.5～2.1.9）。

### 3.1 template：给 pair 表示补上几何约束

template 这一路的做法是：先用 `TemplatePairStack` 把每条模板的 pair 特征过几层三角注意力（outgoing / incoming 两个方向），再用 `TemplatePointwiseAttention` 把模板信息加到 pair 表示上。讲者对这一步的动机解释得很直接：

> 「他为什么在这里要用这么多 template 的东西呢？因为他需要那个几何约束，相当于给它一个更大的约束……它一开始的这个 $z_{ij}$ 里面没有几何约束，它只有残基本身的信息和它们的相对位置。所以我们需要加那个 template 这一层的几何约束的信息。」[【跳转到 13:30】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=810)

这里有个容易被忽略的细节：`TemplatePointwiseAttention` 不是 self attention。讲者专门停下来对比：

> 「一般的 attention 的话，它们是 self attention……就是 query、key 和 value 都是它自己，自己跟自己更新。但这个地方不是，你看这个地方的 query 是我们输入的这个 pair representation，然后 key 和 value 才是这个 template representation。所以相当于：你想 update 谁，你就把它作为那个 query；你想用谁的东西去更新，你就把它作为那个 key 和 value。」[【跳转到 10:32】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=632)

这句话是整段里最值得抄下来的一句。它给了一个判断注意力"谁更新谁"的通用口诀：**被更新的那个张量当 query，提供信息的那一方当 key/value**。放到 recycling 里也一样——被更新的是本轮的 pair 表示，提供信息的是上一轮的输出。

### 3.2 cluster MSA 与 extra MSA：一次"降维 + 补救"

伪代码第 5 行用的是 cluster 之后的 MSA，第 14～16 行又用了一份 extra MSA。讲者把这两步的关系讲成了一次取舍：

- **为什么要 cluster**：同源序列可能有 10 万条，「以至于我们全部加入的话，这个神经网络是处理不了的，所以它需要先做一个降维」[【跳转到 17:04】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1024)。做法是聚类后每个 cluster 只留一条代表性序列，用它们算 MSA 表示。
![补充材料 Algorithm 18（Extra MSA stack）：N_block = 4，循环体分成 MSA stack、Communication、Pair stack 三段，最后只返回 z_ij](assets/AlphaFold2%20的整体循环架构：recycling%20如何把预测结果喂回输入/00948.webp)

[【跳转到 15:48】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=948)

- **剩下的序列怎么办**：不能浪费，于是拿去做 extra MSA，只用来更新 pair 表示（`ExtraMsaStack` 里没有输出 MSA 表示，只返回 $z_{ij}$）。讲者的说法是「虽然这里面的、和 query 相比它的那个相似性没那么高，但还是有用，它能提供对应位点的那种变异信息」[【跳转到 18:34】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1114)。
- **代价是什么**：`ExtraMsaStack` 里对 query 做了一次平均，讲者对这一点评价很保留：「靠这个 average 确实可以从 10 万变一，但这中间到底损失了多少，我觉得可能就非常多了」[【跳转到 21:34】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1294)。

这段讨论不属于 recycling，但它解释了一件事：**每一轮循环重新跑的，是同一套特征上的同一套计算，只是输入被上一轮的答案改写了**。特征本身（template、cluster MSA、extra MSA）是固定的，所以循环带来的增量信息只能来自"上一轮的预测"。

---

## 四、循环结束后：single representation 与 8 层结构模块

四轮跑完，最后一步是把表示变成坐标。这一步的入口在 Algorithm 6 的最后两行：

![补充材料 Algorithm 6 的末尾：第 12 行 s_i = Linear(m_1i) 从 MSA 表示的第一行投影出 single representation，第 13 行连同 m、z 一起返回](assets/AlphaFold2%20的整体循环架构：recycling%20如何把预测结果喂回输入/01622.webp)

[【跳转到 27:02】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1622)

> 「最后你看它把这个 single representation 提出来了。你还记得这个 $m^s_1$ 吧，它就是那个 MSA representation 的第一行，就是那个 query sequence 的 representation，因为它代表实际序列的那个表示。然后这个 single representation 它会在 structure module 里面作为输入。」[【跳转到 27:02】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1622)

注意这里的对称性：**recycling 回灌 MSA 时只用第一行，抽 single representation 时也只用第一行**。第一行是 query，其余是同源序列；前者是"上一轮的答案"，后者是"进化证据"，两者不能混。

结构模块自己也是一个循环，但它的循环是**权重共享的 8 层**：

![补充材料 Algorithm 20（Structure module）：N_layer = 8，第 5 行 for 循环标注 # shared weights，循环体是 InvariantPointAttention、Transition、BackboneUpdate](assets/AlphaFold2%20的整体循环架构：recycling%20如何把预测结果喂回输入/01650.webp)

[【跳转到 27:30】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1650)

> 「然后你看它这里面的这个大循环，这个大循环的本质也是一个残差神经网络……它这个 n_layer 差不多是多少层来着？八层，也还行，因为刚刚是 48 层，这个是八层。」[【跳转到 27:30】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1650)

讲者顺带问了一个初学者常问的问题：为什么 Evoformer 是 48 层、结构模块只有 8 层？回答是深度与代价的权衡——「神经网络越深，它能做的推理就越深……但是越深的话，它那个计算消耗也越大」，至于过拟合，「所以不是就有那个 dropout 的呀」[【跳转到 28:15】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1695)。

---

## 五、三种"重复"不是一回事

这一节是本文的重点。视频里出现了三种看起来都像"跑很多次"的结构，初学者最容易把它们混成一个东西。

### 5.1 块内更新：48 层，每层权重都不同

![补充材料 Algorithm 6 的签名被讲者圈出：EvoformerStack 的 N_block = 48，循环体里的 MSA stack、Communication、Pair stack 每层各有一套参数](assets/AlphaFold2%20的整体循环架构：recycling%20如何把预测结果喂回输入/01519.webp)

[【跳转到 25:19】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1519)

48 层是**同一个 for 循环里堆 48 个不同的 block**，每层有自己的参数，每层做的是"在上一层结果上加一个残差"。它的作用是**在固定的输入上把表示算得更深**：MSA 行注意力 → 列注意力 → 外积均值 → 三角乘法 → 三角注意力 → transition，一层层往下磨。

### 5.2 循环精化（recycling）：4 次，共享权重，改的是输入

recycling 与 48 层的区别有三条，缺一条就会理解错：

1. **共享权重**：4 次循环用同一套参数，等价于"同一个网络用 4 次"，不是"4 个网络"；
2. **改的是输入**：每次循环开始前，输入被上一轮的输出改写（第二节那套嵌入）；
3. **产出被累加**：Algorithm 2 第 18 行把每一轮算出的 $m_{1i}$、$z_{ij}$、$s_i$ 累加进 $\hat{m}_{1i}$、$\hat{z}_{ij}$、$\hat{s}_i$ 三个桶里，第 20 行再除以 $N_{\text{ensemble}}$ 做平均。

讲者用一句话概括了这三条的效果：「它整体是一个大的 RNN——整个 AlphaFold 的大框架是循环神经网络。」[【跳转到 26:04】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1564)

用初学者能听懂的话说：48 层是"把一道题反复往深里想"，recycling 是"先交一版草稿，再拿草稿当已知条件重做一遍"。

### 5.3 额外生成采样：ensemble 与多模型，产出的是多个结构

第三种"重复"在 Algorithm 2 的签名里：$N_{\text{ensemble}} = 3$。它的位置很关键——它在遍历 $c \in [1, \dots, N_{\text{cycle}}]$ 的外层循环**里面**，第 3～4 行：先把累加桶清零，然后对 $n \in [1, \dots, N_{\text{ensemble}}]$ 各跑一遍，注释写着 `use different MSA samples in each iteration`（每次用不同的 MSA 采样）。

也就是说，**每一轮 recycling 内部都要跑 3 次不同的 MSA 采样，然后把 3 份表示平均掉，才进入 Evoformer**。这与 recycling 的差别在于：

| | recycling | ensemble / 采样 |
| --- | --- | --- |
| 循环变量 | 轮次 $c$ | 采样编号 $n$ |
| 每轮改变什么 | 输入被上一轮预测改写 | 输入的 MSA 采样不同 |
| 结果怎么用 | 累加后平均，作为下一轮输入 | 平均后作为本轮输入 |
| 产出 | **一个**结构（多轮精化） | 多个独立结构（用于排序、挑最好的） |

最后一行是本节最需要记住的区分：**多跑几次 recycling 得到的是同一个结构的更精细版本；多采样几个模型得到的是几个彼此独立的结构**。前者是"把一张草稿改得更好"，后者是"多画几张草稿再挑一张"。补充材料里 $N_{\text{ensemble}}$ 只出现在推理伪代码的输入嵌入阶段，而实际发布的预测结果里那 5 个 `rank_0`～`rank_4` 文件属于后一种——它们是 5 个独立模型各跑一遍的产物，与 recycling 的轮次无关。

---

## 六、怎么自己把这张图画出来

视频最后十分钟，讲者让对谈者现场"凭记忆画架构图"，这段对复习很有用。他给的顺序是：

![讲者在 Algorithm 2 上画的示意图：Embedding → Evoformer → Structure 三个方框，箭头从 Structure 绕回 Embedding](assets/AlphaFold2%20的整体循环架构：recycling%20如何把预测结果喂回输入/01844.webp)

[【跳转到 30:44】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1844)

1. 先画一个 embedding 模块（它内部有两部分：input embedding 和 recycling embedding，「合起来并起来才是它整体的 embedding」）；
2. 再画 Evoformer 模块；
3. 再画 structure 模块——「所以其实它 structure 这个地方它已经在解码了」；
4. 最后画一条从 structure 回到 embedding 的箭头，标上"4 次"。

![同一张图的完整版：三个方框上分别标了 RNN 48、RNN 8，下方标注 4× 的回收箭头，讲者还写了 CNN 表示整体结构](assets/AlphaFold2%20的整体循环架构：recycling%20如何把预测结果喂回输入/01889.webp)

[【跳转到 31:29】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1889)

讲者给这张图的批注是：整体是循环网络，Evoformer 内部 48 层是残差网络，结构模块 8 层也是残差网络。他还留了一个进阶练习：「等你把那些 piece 都品出来之后，你就可以把这个图画得更细一点，因为它是三种 representation，你就把中间这三个 representation 它都是以什么样的模块在走。」[【跳转到 31:29】](https://www.bilibili.com/video/BV1QkvkB4EXK/?t=1889)

---

## 小结

- **AlphaFold2 推理是一个外层 for 循环**：输入是 MSA 表示、pair 表示和主链坐标，输出也是这三样，所以能自己接自己；伪代码里 $N_{\text{cycle}} = 4$，且标注 shared weights。
- **recycling 的全部机制只有一个嵌入函数**（Algorithm 32）：坐标算 $C\beta$ 距离 → 按 3%～21% Å 分箱做 one-hot → Linear → 加到 pair 表示；MSA 表示只取第一行做 LayerNorm 后替代。除此之外每一轮循环跑的东西完全一样。
- **循环体内部有两段完全不同的"重复"**：Evoformer 的 48 层权重不共享、逐层加残差；结构模块的 8 层权重共享、逐块更新位姿。
- **recycling 与采样是两回事**：recycling 用同一套权重把同一份输入改写 4 次，产出 1 个越改越细的结构；$N_{\text{ensemble}}$ 与多模型是独立跑若干次，产出多个彼此独立的结构用于排序。
- **画架构图的最小骨架**：embedding（input + recycling）→ Evoformer（48 层残差）→ structure（8 层共享）→ 箭头回到 embedding，标 4 次。

## 关键术语速查

| 术语 | 一句话解释 |
| --- | --- |
| recycling（循环精化） | 把上一轮输出的表示与坐标经嵌入后加回本轮输入，用同一套权重重复若干轮 |
| $N_{\text{cycle}}$ | 外层 recycling 的轮数，伪代码里取 4 |
| $N_{\text{ensemble}}$ | 每轮内部用不同 MSA 采样各跑一遍再平均的份数，伪代码里取 3 |
| RecyclingEmbedder | Algorithm 32，把坐标折成距离嵌入、把 MSA 第一行做 LayerNorm 的函数 |
| single representation | 从 MSA 表示第一行线性投影出的单序列表示，是结构模块的输入 |
| 残差网络 | 每层只学"在上一步基础上加多少"的网络，Evoformer 的 48 层属于这种 |
| 共享权重 | 多次循环复用同一套参数，recycling 与结构模块的 8 层都属于这种 |
| 块内更新 | 一层 Evoformer block 内部对 MSA 表示与 pair 表示的各步更新，与循环轮次无关 |