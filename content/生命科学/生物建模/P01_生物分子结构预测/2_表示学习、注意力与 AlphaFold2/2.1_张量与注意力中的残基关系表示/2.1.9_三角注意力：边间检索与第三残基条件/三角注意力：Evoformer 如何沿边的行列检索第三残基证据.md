# 三角注意力：Evoformer 如何沿边的行列检索第三残基证据

> 视频来源：[《Highly accurate protein structure prediction with AlphaFold — John Jumper et al.》](https://www.youtube.com/watch?v=sEwM7La7IQI)（YouTube · Neural Casts）｜全片约 70 分钟，本文只取 20:49–24:24 的三角注意力段
>
> 导读：这支视频用一整片动画把 AlphaFold2 论文讲了一遍，讲到三角更新时先讲「乘法」，再讲「注意力」。本文只讲后者：注意力作用在残基对表示的**边**上，候选被限制在同一条行或同一条列里，缺失的第三条边以偏置的形式进入打分。三角乘法更新的细节见本系列 2.1.8，MSA 的行列注意力与外积均值见 2.1.6、2.1.7，这里都不重复。

## 本讲要解决的核心问题（SCQA）

**背景**：Evoformer 里有一张残基对表示 $z$，形状是 $N\times N\times c$：每一对有序残基 $(i,j)$ 占一个格子，格子里是一个 $c$ 维向量，记录「残基 $i$ 和残基 $j$ 之间是什么关系」。这张表里的每一格都是网络自己学出来的一个**信念**（belief），不是实测距离。

**冲突**：一堆各自独立的信念不会自动自洽。视频举的例子很直白：一张里程表写着 A 到 B 十公里、B 到 C 十公里、A 到 C 五十公里——这张表描述不出任何真实地图，因为直达不可能比绕路还远。残基对表示里同样可能出现这种自相矛盾的组合，而三维空间里根本摆不出这样的原子位置。

**疑问**：怎么让每一格 $z_{ij}$ 在更新时「看一眼」它参与的那些三角形？具体到注意力这条路：注意力本来是在一串 token 之间做加权平均，现在要让它作用在 $N^2$ 条边上，那**谁给谁打分、在哪个范围里归一化、第三个残基从哪里进来**？

**回答（中心思想）**：三角注意力的做法是**把注意力限制在一条边所在的行或列上**：更新 $z_{ij}$ 时，候选只取与它共享残基 $i$ 的那些边 $z_{ik}$（沿行），或者只取与它共享残基 $j$ 的那些边 $z_{kj}$（沿列）；打分用两条边的表示算一个 score，再把缺失的第三条边 $z_{jk}$（或 $z_{ik}$）读成一个**偏置**加到这个 score 上，最后对候选下标 $k$ 做 softmax 得到权重、对候选特征做加权平均。于是「三个残基一起算」这件事，被写成了「一条边在自己那一行/列里检索旁证，第三个残基负责投票偏向」。

---

## 一、残基对表示缺的不是信息，是自洽

### 1.1 一张只记录两两关系的表

视频在这一段的开头给了一句定调的话：

> 「The pair representation holds a separate belief for every ordered pair of residues.」[【跳转到 20:49】](https://www.youtube.com/watch?v=sEwM7La7IQI&t=1249)

![Evoformer 的每个 block 都在 MSA 表与 pair 表之间来回更新；右侧把 pair 表示画成一张图：残基是节点，残基对是边](assets/三角注意力：Evoformer%20如何沿边的行列检索第三残基证据/01249.webp)

左边是 Evoformer 的骨架：MSA 一行行往下走，每个 block 都把信息压到下面的 pair 表里；右边把同一件事换个画法——**残基是节点，残基对是边**。这个「图」的视角是本节的关键，因为接下来所有的操作都不是在更新节点，而是在更新边。

视频紧接着点出问题所在：

> 「Nothing in a table of pairwise beliefs forces those entries to agree with one another.」[【跳转到 20:59】](https://www.youtube.com/watch?v=sEwM7La7IQI&t=1259)

一张两两关系的表，没有任何内在机制强迫它的各个格子互相吻合。每一格都是独立学出来的，谁也不管谁。

### 1.2 里程表的比喻：直达不能比绕路还远

![一张写着 A 到 B 十公里、B 到 C 十公里、A 到 C 五十公里的里程表，配一张对应的示意图：绕 B 走两段十公里，直达却写了五十公里](assets/三角注意力：Evoformer%20如何沿边的行列检索第三残基证据/01259.webp)

视频用这张里程表说明什么叫「不自洽」：绕 B 走只要二十公里，直达却写了五十公里，这张表描述不出任何真实地图。

把这个比喻搬到残基上，就是三个残基 $i$、$j$、$k$ 组成的三角形：

![三个残基的三角形：$i$ 到 $k$ 是 5 埃，$k$ 到 $j$ 是 6 埃，于是 $i$ 到 $j$ 最多 11 埃；虚线圆画出了这个上界](assets/三角注意力：Evoformer%20如何沿边的行列检索第三残基证据/01269.webp)

> 「For three residues i, j and k, the pair representation might hold that i lies five ångströms from k, and that k lies six ångströms from j. Those two beliefs leave room for at most eleven ångströms between i and j.」[【跳转到 21:09】](https://www.youtube.com/watch?v=sEwM7La7IQI&t=1269)

两条边一旦定了，第三条边就被夹在一个上界里。如果表里 $z_{ij}$ 那一格坚持说「二十埃」，它就和邻居矛盾了——而且不是「不太准」，是**在三维空间里根本摆不出来**：

> 「An entry claiming twenty ångströms for the pair ij would contradict its neighbours, and no arrangement of atoms in space could satisfy all three.」[【跳转到 21:34】](https://www.youtube.com/watch?v=sEwM7La7IQI&t=1294)

写成式子就是三角不等式。记 $d_{ij}$ 为残基 $i$ 与 $j$ 的距离，对**任意**第三个残基 $k$：

$$
d_{ij} \le d_{ik} + d_{kj}
$$

![三角不等式 $d_{ij} \le d_{ik} + d_{kj}$ 只是残基对描述要变成真实三维结构所必须满足的众多约束之一](assets/三角注意力：Evoformer%20如何沿边的行列检索第三残基证据/01294.webp)

### 1.3 不写死规则，只把三条边放进同一次计算

三角不等式只是众多约束中的一条。视频给了一张清单：

![残基对描述要变成单一三维结构必须满足的约束清单：三角不等式、四点界、无空间位阻、手性；视频只高亮了第一条](assets/三角注意力：Evoformer%20如何沿边的行列检索第三残基证据/01319.webp)

清单上有四条——三角不等式、四点界（four-point bounds）、无空间位阻（no steric clashes）、手性（chirality）。视频只把第一条高亮，因为在四条里只有它**只涉及三个点、因而能直接写进 pair 表示的更新**：四点界要四个点，位阻和手性要具体的原子位置，而三角不等式只要三条边。

于是设计上的决定就清楚了：

> 「Checking edge ij means consulting the two other edges of a triangle through some third residue, for every possible third residue. The pair updates are therefore arranged around such triangles. No hard rule is imposed; the triangle updates bring three edges into one computation, so consistency can be learned from data.」[【跳转到 21:59】](https://www.youtube.com/watch?v=sEwM7La7IQI&t=1319)

这句话里有三个要点，值得拆开：

1. **检查边 $ij$ 的方式，是去问它参与的每一个三角形**——枚举所有可能的第三残基 $k$；
2. 所以 pair 表示的更新被组织成「围着三角形做」，而不是围着单个格子做；
3. **没有把不等式当硬规则写进代码**，只是把三条边塞进同一次计算，让网络自己从数据里学出「什么叫自洽」。

第 3 点尤其重要。如果真按硬约束做投影，就得解一个优化问题；而这里只是「三条边一起过一层网络」，一致性是**学出来的**，不是**解出来的**。

![把三条边放进同一次计算的示意：橙色格子是待更新的 $z_{ij}$，浅蓝是同行候选 $z_{ik}$，浅绿是另一条边 $z_{jk}$，箭头表示三者一起参与这次更新](assets/三角注意力：Evoformer%20如何沿边的行列检索第三残基证据/01344.webp)

这张图就是后面所有三角更新的共同骨架：**待更新的格子（橙）、同行/同列的候选（蓝）、补齐三角形的第三条边（绿）**。乘法和注意力两条路线的差别，只在于「橙格怎么从蓝格那里取信息、绿格以什么身份参与」。
---

## 二、两种把三条边放进同一次计算的方式

### 2.1 乘法更新：逐元素相乘的「投票」

视频先用一张幻灯片把两条路线并列摆出来：

![章节标题页：Triangle multiplicative update and triangle self-attention，副标题是 The Evoformer: Reasoning About Pairs](assets/三角注意力：Evoformer%20如何沿边的行列检索第三残基证据/01349.webp)

乘法更新这一支，视频只用两句话概括（细节见 2.1.8）：

> 「The first triangle update revises edge ij by combining, for every third residue k, the two edges ik and jk. The combination is an element-wise product: the two edge vectors are multiplied entry by entry. If edges ik and jk both report that k is close, the product becomes evidence that i and j are close as well.」[【跳转到 22:29】](https://www.youtube.com/watch?v=sEwM7La7IQI&t=1349)

![乘法更新的核心动作：$z_{ik}$ 与 $z_{jk}$ 逐元素相乘（$\odot$），乘积作为「$i$ 和 $j$ 也靠近」的证据送回边 $ij$](assets/三角注意力：Evoformer%20如何沿边的行列检索第三残基证据/01374.webp)

要点是**通道对通道**的相乘：$z_{ik}$ 的第 $t$ 个通道和 $z_{jk}$ 的第 $t$ 个通道相乘。如果这两条边在同一个通道上都在说「$k$ 离我很近」，乘积就在这个通道上变大，于是「$i$ 和 $j$ 也近」这个证据被写进结果。然后：

> 「Each third residue casts one such vote, the votes are summed over k, and a learned function f turns the sum into an update.」[【跳转到 22:54】](https://www.youtube.com/watch?v=sEwM7La7IQI&t=1374)

写成式子：

$$
z_{ij} \leftarrow z_{ij} + f\!\left(\sum_{k} z_{ik} \odot z_{jk}\right)
$$

每个第三残基 $k$ 投一票，票在 $k$ 上求和，再由一个学出来的函数 $f$ 把和变成更新量。注意这里**没有归一化**：投票是直接相加的，谁都可以投，票数多少不改变单票的分量。

### 2.2 注意力：先打分，再归一化，再加权平均

注意力是另一套聚合方式。视频用一张动画把标准注意力拆成三步：

![标准注意力的三步：query 对四个候选各打一个 logit（2.1、0.3、1.2、-0.5），softmax 变成和为 1 的权重（0.60、0.10、0.25、0.05），再按权重把候选特征加权平均](assets/三角注意力：Evoformer%20如何沿边的行列检索第三残基证据/01405.webp)

> 「Attention gives each entry a score, called a logit, for every candidate entry, turns the scores into weights summing to one with a softmax, and averages the candidates' features with those weights.」[【跳转到 23:19】](https://www.youtube.com/watch?v=sEwM7La7IQI&t=1399)

三步是：

1. **打分**：query 与每个候选算一个实数，叫 logit（未归一化的亲和度）。图里是 $2.1,\,0.3,\,1.2,\,-0.5$，可以是负数。
2. **归一化**：对候选下标做 softmax，把分数变成非负、且**和恰好为 1** 的权重。图里是 $0.60,\,0.10,\,0.25,\,0.05$，幻灯片下方专门标了 $\sum_k a_k = 1$。
3. **加权平均**：用这些权重把候选的特征加起来，得到输出。

「和为 1」这一条看着只是细节，其实是注意力与乘法更新最本质的分野：**注意力是在候选之间分配一份固定的预算**，某个候选拿得多，别的候选就必然拿得少；而乘法更新的投票是各自独立的，不抢份额。

### 2.3 乘法更新原本是注意力的「廉价替代品」

这里有个容易被忽略的历史细节，视频专门点了一句：

> 「The multiplicative update was first developed as a more symmetric and cheaper replacement for attention.」[【跳转到 23:19】](https://www.youtube.com/watch?v=sEwM7La7IQI&t=1399)

![同一张注意力示意图，叠上了 Multiplicative update: symmetric · cheaper 的批注](assets/三角注意力：Evoformer%20如何沿边的行列检索第三残基证据/01410.webp)

也就是说，乘法更新不是「比注意力更高级的东西」，它最初是**为了更对称、更省算力而替换掉注意力**的方案。这就解释了为什么 AlphaFold2 里两条路都留着——它们各有各的偏性，不是简单的替代关系（第 4 节会看到消融结果）。

---

## 三、三角注意力：把候选限制在一条边所在的行或列

### 3.1 注意力的作用对象是「边」，不是残基

普通注意力作用在一串 token 上（一句话里的词、一段序列里的残基）。pair 表示不是一串 token，而是一张 $N\times N$ 的表格，每个格子是一条**有向边** $z_{ij}$：从残基 $i$ 指向残基 $j$。

如果直接对全表做注意力，那就是 $N^2$ 个格子互相看，代价是 $N^4$ 量级。视频给出的做法是**轴向限制**：

> 「Axial attention restricts the candidates to a single row or a single column of the array at a time. Along its row, edge ij weighs the edges ik that share residue i.」[【跳转到 23:19】](https://www.youtube.com/watch?v=sEwM7La7IQI&t=1399)

![轴向注意力：待更新的格子 $z_{ij}$（蓝色）位于第 $i$ 行、第 $j$ 列；蓝色箭头表示它只在这一行里检索候选，候选是同一行上的各个 $z_{ik}$](assets/三角注意力：Evoformer%20如何沿边的行列检索第三残基证据/01424.webp)

看这张格子图：纵轴是 $i$，横轴是 $j$ 和 $k$。待更新的格子在第 $i$ 行、第 $j$ 列；它检索的范围只有**这一行**——也就是所有「起点同为 $i$、终点换成别的残基 $k$」的边。这就是视频说的「shares residue $i$」。

这一步把「三条边」凑齐了：待更新的 $z_{ij}$ 是一条，同行的候选 $z_{ik}$ 是第二条，而 $z_{ik}$ 的终点 $k$ 与 $z_{ij}$ 的终点 $j$ 之间还差一条边 $z_{jk}$——那就是第三条。

### 3.2 两个方向：沿行与沿列

轴向注意力一次只做一个方向，所以三角注意力天然有两个版本：

| 方向 | 固定的残基 | 候选边 | 待补的第三条边 |
| --- | --- | --- | --- |
| 沿行 | 起点 $i$ | $z_{ik}$，$k$ 取遍所有残基 | $z_{jk}$ |
| 沿列 | 终点 $j$ | $z_{kj}$，$k$ 取遍所有残基 | $z_{ik}$ |

视频只画了沿行的那一版，但它在同一句话里明确说了候选可以是「a single row **or** a single column」。沿列的那一版就是镜像：固定终点 $j$，在列里检索所有「终点同为 $j$」的边 $z_{kj}$，此时缺失的第三条边变成 $z_{ik}$。

> 术语说明：AlphaFold2 论文的伪代码把这两个方向分别叫 **around the starting node**（固定起点 $i$，沿行）与 **around the ending node**（固定终点 $j$，沿列）。本视频没有用这两个名字，它说的「行」与「列」就是这两件事。记住一句话即可：**starting node 固定的是边的起点，ending node 固定的是边的终点。**

两个方向都要做（这是从「行或列」这句话推出来的，视频没有逐帧演示列版），道理和乘法更新的 outgoing/incoming 一样：一条边 $z_{ij}$ 是有向的，它从两个端点各有一套三角形，只做一个方向会漏掉一半旁证。

### 3.3 第三个残基以「偏置」的身份进入打分

现在到了本节最核心的一步。沿行做注意力时，query 是 $z_{ij}$，候选是 $z_{ik}$，打分本来只需要这两个——但那样第三个残基 $k$ 只是候选的下标，三角形并没有真正闭合。视频的处理是：

> 「The triangle formed by those two edges is completed by a missing edge, jk. Triangle self-attention adds an extra bias, read from that missing edge, to each logit.」[【跳转到 23:44】](https://www.youtube.com/watch?v=sEwM7La7IQI&t=1424)

![三角注意力的完整示意：第 $i$ 行的注意力在候选 $z_{ik}$（蓝）之间分配权重，同时从格子 $(j,k)$ 读出 $b_{jk}$（绿）作为偏置加到对应的 logit 上；右侧是 $a_{ijk} = \mathrm{softmax}_k(\mathrm{score}(z_{ij}, z_{ik}) + b_{jk})$](assets/三角注意力：Evoformer%20如何沿边的行列检索第三残基证据/01445.webp)

这张图把三件事同时画出来了：

- 蓝色箭头在**第 $i$ 行**里来回，说明归一化的范围是这一行的候选；
- 绿色格子在第 $j$ 行、第 $k$ 列，正是缺失边 $z_{jk}$ 的位置；
- 绿色箭头从 $z_{jk}$ 指向候选 $z_{ik}$，表示它被读成一个**偏置**加到这个候选的 logit 上。

写成式子就是幻灯片上的那一行：

$$
a_{ijk} = \operatorname{softmax}_k\!\left(\operatorname{score}(z_{ij},\, z_{ik}) + b_{jk}\right)
$$

其中 $b_{jk}$ 是从缺失边 $z_{jk}$ 读出的偏置（一个学出来的标量/头向量）。视频用一句话复述了这个式子：

> 「Schematically, the weight that edge ij places on edge ik is a softmax over k of a score comparing the two edges, plus the bias from edge jk.」[【跳转到 23:44】](https://www.youtube.com/watch?v=sEwM7La7IQI&t=1424)

拿到权重之后，输出就是候选特征的加权平均（示意写法，$v_{ik}$ 表示从候选边读出的特征）：

$$
z_{ij} \leftarrow \sum_{k} a_{ijk}\, v_{ik}
$$

注意归一化的下标是 $k$——**softmax 在「第三个残基」上做**，而不是在 $i$ 或 $j$ 上做。这一点决定了整个机制的含义：对固定的 $(i,j)$，网络要在「经由哪个第三残基 $k$ 来理解这条边」之间分配一份预算为 1 的注意力。$b_{jk}$ 的作用就是让这个分配不只看 $i$ 这一端，还能被 $j$ 那一端的几何关系推动：如果 $z_{jk}$ 说「$j$ 和 $k$ 很近」，那么「经由 $k$ 理解 $i$–$j$」这件事就更值得关注。

### 3.4 与乘法更新的分工：一个投票，一个分配

把两条路线放在一起，差异就非常清楚了：

| 维度 | 三角乘法更新 | 三角注意力 |
| --- | --- | --- |
| 聚合算子 | 逐元素相乘 $\odot$ 后求和 | score 后 softmax，再加权平均 |
| 是否归一化 | 否，票数直接相加 | 是，$\sum_k a_{ijk} = 1$ |
| 第三残基 $k$ 的角色 | 与 $z_{ik}$ 一起**构成被乘的那一项** | 作为候选下标，同时由缺失边提供**偏置** $b_{jk}$ |
| 候选范围 | 全部第三残基（两个方向各一遍） | 先限制在一行/一列，再在行内/列内取全部 $k$ |
| 视频给的定位 | 更对称、更便宜的注意力替代品 | 标准注意力 + 几何偏置 |

一句话概括：**乘法更新让每个第三残基独立投票，注意力让所有第三残基竞争同一份预算。** 前者对「某一条边特别强」不敏感（它只是众多票里的一票），后者会把预算集中到最强的候选上。

---

## 四、两条路都留着，因为合起来更准

视频用一张柱状图收尾这一段：

![三种配置的准确率对比：只用注意力、只用乘法更新都能得到高准确率结构，两者合起来更高](assets/三角注意力：Evoformer%20如何沿边的行列检索第三残基证据/01459.webp)

> 「Networks built with only the attention, or only the multiplicative update, both produce high-accuracy structures. Combining the two is more accurate. In both mechanisms, each edge is revised by the other two edges of its triangles.」[【跳转到 24:09】](https://www.youtube.com/watch?v=sEwM7La7IQI&t=1449)

三根柱子对应三种配置：只用注意力、只用乘法更新、两者合用。前两根都标着 high accuracy——**说明这两条路线在功能上高度冗余**，随便留一个都能跑出高精度结构；但第三根更高，说明它们的偏性不同，合起来能互补。

最后那句是整段的总结，也是理解这两个模块最省事的记法：**不管走哪条路，每条边都是被「它参与的那些三角形的另外两条边」修正的**。乘法更新是「另外两条边相乘」，三角注意力是「一条边当候选、另一条边当偏置」。同一个几何直觉，两种聚合算子。

## 五、代价：为什么必须做轴向限制

视频没有给复杂度公式，但把它的两句话拼起来，代价是能直接算出来的（下面的量级是本文的推算，不是视频原话）：

- pair 表示有 $N^2$ 条边（$N$ 是残基个数）；
- 轴向注意力把候选限制在「一行或一列」，也就是每条边只有 $N$ 个候选。

于是单方向的代价是：$N^2$ 条边，每条边在 $N$ 个候选上做打分与 softmax，得

$$
O(N^2 \cdot N) = O(N^3)
$$

两个方向各做一遍，仍是 $O(N^3)$（常数翻倍）。反过来，如果**不做**轴向限制、让每条边对全表 $N^2$ 条边做注意力，代价就变成

$$
O(N^2 \cdot N^2) = O(N^4)
$$

这就是「轴向」这两个字的全部意义：它把一次二维的、$N^4$ 的注意力，拆成两次一维的、$N^3$ 的注意力。视频在讲 MSA 的行列注意力时用的是同一招，只是那里拆的是「序列方向」和「残基方向」，这里拆的是「起点方向」和「终点方向」。

代价换来的是表达力的取舍：一条边在一次操作里只能看到同一行（或同一列）的邻居，看不到斜对面的格子。但三角更新会在 48 个 Evoformer block 里反复执行，行一遍、列一遍地交替，间接的路径仍然能被走通。

## 六、这一步在整条流水线里的位置

三角注意力只是 pair 表示更新链条上的一环。视频讲完它之后立刻转向「Pair back to MSA: closing the loop」[【跳转到 24:24】](https://www.youtube.com/watch?v=sEwM7La7IQI&t=1464)：pair 表示里形成的几何图像会反过来影响 MSA 该怎么读——如果 pair 表示认为残基 10 和残基 85 在空间上挨得很近，那么 MSA 的行注意力里，从 10 看向 85 的那一项就能拿到更大的偏置。

所以一个 Evoformer block 里的顺序大致是：

1. MSA 行注意力（带 pair 偏置）→ MSA 列注意力；
2. 外积均值把 MSA 压到 pair 上；
3. pair 表示做三角乘法更新与三角注意力（本节）；
4. 更新后的 pair 表示再作为偏置回到 MSA 的行注意力里。

第 1、2 步见 2.1.6 与 2.1.7，第 3 步的乘法更新见 2.1.8，第 4 步就是视频紧接着讲的那个闭环。

## 小结

- 残基对表示里每一格都是一个独立的信念，**没有任何机制强迫它们互相吻合**；在视频列出的四条约束里，只有三角不等式「只涉及三个点、因而能直接写进 pair 更新」。
- 三角更新的共同骨架是：待更新的边 $ij$、同行的候选边 $ik$、补齐三角形的第三条边 $jk$。**不写硬规则**，只把三条边放进同一次计算，让一致性从数据里学出来。
- 乘法更新用**逐元素相乘 + 对 $k$ 求和**聚合，每个第三残基独立投一票，不做归一化；它最初是作为「更对称、更便宜」的注意力替代品被提出来的。
- 三角注意力用**打分 → softmax → 加权平均**聚合：$a_{ijk} = \operatorname{softmax}_k(\operatorname{score}(z_{ij}, z_{ik}) + b_{jk})$，归一化在第三残基 $k$ 上做，等于在「经由哪个 $k$ 理解这条边」之间分配一份预算为 1 的注意力。
- 候选被**轴向限制**在一行或一列：固定起点 $i$ 沿行（论文叫 around the starting node），固定终点 $j$ 沿列（around the ending node），两个方向都要做。
- 第三个残基在两个机制里的身份不同：乘法更新里它和被乘项一起构成证据，三角注意力里它既是候选下标、又通过缺失边 $b_{jk}$ 提供偏置。
- 消融显示**只用任一种都能出高精度结构**，两者合用更准——它们是互补而非替代关系。
- 轴向限制把一次 $O(N^4)$ 的二维注意力拆成两次 $O(N^3)$ 的一维注意力，这是三角注意力可行的前提。

## 关键术语速查

| 术语 | 一句话解释 |
| --- | --- |
| pair representation（残基对表示） | 形状 $N\times N\times c$ 的表，每格存「残基 $i$ 与残基 $j$ 的关系」的 $c$ 维向量；每格是一条有向边 |
| 三角不等式 | $d_{ij} \le d_{ik} + d_{kj}$，任意第三残基 $k$ 都要满足；三维空间里能摆出来的必要条件 |
| 三角乘法更新 | 对每个 $k$ 把 $z_{ik}$ 与 $z_{jk}$ 逐元素相乘再求和，经函数 $f$ 变成 $z_{ij}$ 的更新量 |
| logit | 注意力里未归一化的打分，可正可负；softmax 之前的那一步 |
| softmax | 把一组 logit 变成非负、和为 1 的权重；三角注意力里在第三残基 $k$ 上做 |
| 轴向注意力（axial attention） | 一次只在一个行或一个列上做注意力，把二维注意力拆成两次一维 |
| starting node | 固定边的**起点** $i$，在第 $i$ 行里检索候选 $z_{ik}$；缺失边是 $z_{jk}$ |
| ending node | 固定边的**终点** $j$，在第 $j$ 列里检索候选 $z_{kj}$；缺失边是 $z_{ik}$ |
| 偏置 $b_{jk}$ | 从缺失边 $z_{jk}$ 读出的额外分数，加到候选 $z_{ik}$ 的 logit 上，让第三个残基参与打分 |
| 消融（ablation） | 去掉或替换某个部件后重训、比较精度，用来判断该部件贡献多少 |
