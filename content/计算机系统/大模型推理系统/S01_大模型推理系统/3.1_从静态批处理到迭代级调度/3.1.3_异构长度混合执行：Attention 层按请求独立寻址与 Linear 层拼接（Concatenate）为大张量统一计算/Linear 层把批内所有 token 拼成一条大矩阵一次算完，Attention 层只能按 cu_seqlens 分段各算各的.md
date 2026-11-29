# Linear 层把批内所有 token 拼成一条大矩阵一次算完，Attention 层只能按 cu_seqlens 分段各算各的

> 视频来源：[Continuous Batching如何实现高并发推理](https://www.bilibili.com/video/BV1Nqp46GETj/)（Bilibili · 张司机在路上）｜时长约 10 分钟
> 简要导读：这是本系列里少见的一支「只讲张量形状怎么变」的视频——它把一次混着 Prefill 和 Decode 的批，从输入矩阵一路推到输出投影，中间每一步的形状都画在画面上，最后还给了伪代码。本文按它的顺序走；凡是它没讲、由我按它给的例子补算或补背景的地方，都标了「补充」。静态批的空泡率量化见 3.1.1，迭代级调度的动机与队列状态更新见 3.1.2，本文只引用不重复。

## 本讲要解决的核心问题（SCQA）

**背景**：decode 阶段每写一个 token 都要把整个模型权重从显存搬一遍，所以推理引擎要把多个请求拼成一批一起过网络，让一次搬运服务尽可能多的请求（这条推导在 1.2.2 与 2.3.1 里已经做完）。

**冲突**：迭代级调度让每个 step 的批成员都在变，于是一批里会同时躺着「刚进来、要一口气读 4 个 token 的 Prefill 请求」和「已经跑了几十步、这一步只吐 1 个 token 的 Decode 请求」。可 GPU 上的矩阵乘（GEMM）要的是一块规整的矩形。这批请求的长度是 4、1、1，凑不出矩形。静态批的老办法是 padding 到一样长——那是拿算力换形状，填出来的空白行也要过一遍全部权重。

**疑问**：有没有一种排布，既不填充、又能让 GEMM 一次算完，还能保证每个请求只看得到自己的历史？

**回答（中心思想）**：有，而且只需要两句话。**除 Attention 以外的所有算子——LayerNorm、QKV 投影、FFN、输出投影——都是逐 token 独立的，所以可以把批内所有 token 首尾相接成一个「总 token 数 × hidden」的大矩阵，一次 GEMM 算完再按请求切回去；只有 Attention 需要 token 之间互相看，所以必须按请求边界分段，靠一张 `cu_seqlens` 边界表让每个请求只在自己的那一段 KV 里做点积。** 这条「Linear 拼接 + Attention 分段」的组合，就是 continuous batching 能从论文走进推理引擎的实现前提。

---

## 一、冲突的由来：一个 step 的批，形状是散的

### 1.1 连续批处理把「批」从一个矩形变成一串长度

视频先花两分钟复述了前情：朴素批处理把同时收到的 A、B、C 三个请求都按最长那条 padding 成等长张量，送进 Transformer，然后整批同进同出，要等最长的那条跑完才释放。

![朴素批处理：三个长度不同的请求，整批同进同出，先结束的位置空耗算力](assets/Linear%20层把批内所有%20token%20拼成一条大矩阵一次算完，Attention%20层只能按%20cu_seqlens%20分段各算各的/00079.webp)

[【跳转到 01:19】](https://www.bilibili.com/video/BV1Nqp46GETj/?t=79)

这一段的结论在 3.1.1 里已经量化过，这里只需要记住一件事：**它是「同一批请求既是同时开始、也是同时结束」**，所以批的形状在整个生命周期里是固定的矩形。

连续批处理把这个前提拆了。请求 A 一旦输出 EOS 就立刻离场，新来的 D 直接补进它的位置：

![请求 A 输出 EOS 后立刻换上请求 D：D 的 Prefill 和 B、C 的 Decode 出现在同一轮前向里](assets/Linear%20层把批内所有%20token%20拼成一条大矩阵一次算完，Attention%20层只能按%20cu_seqlens%20分段各算各的/00134.webp)

[【跳转到 02:14】](https://www.bilibili.com/video/BV1Nqp46GETj/?t=134)

注意画面上这一轮送进 Transformer 的东西：**四个 D 的 token（Prefill），加上一个 B 的 token，加上一个 C 的 token（Decode）**。批里第一次同时出现了「要读一整段提示词的请求」和「只要算一个 token 的请求」。视频把问题摆得很直白：

> 一个 batch 里会出现既有 Prefill 又有 Decode 的请求，那么这个 Transformer 要怎么处理呢？

### 1.2 两条合并路线：升维填充，或者拉平拼接

假设 embedding 维度是 $d$。请求 D 的 Prefill 输入是 $[4, d]$，请求 B、C 各是 $[1, d]$。要把它们合并成一个张量，视频给了两条路。

**方案一：升维 + 填充。** 把每个输入从二维升到三维，$[4, d] \to [1, 4, d]$；为了让三个张量能堆在一起，两个 $[1, d]$ 只能补空白补成 $[1, 4, d]$，于是合并结果是 $[3, 4, d]$。

**方案二：不升维，直接首尾相连。** 把三块按顺序拼起来，拉平成 $[6, d]$。

![两条合并路线：升维填充得到 3×4×d，首尾相连得到 6×d](assets/Linear%20层把批内所有%20token%20拼成一条大矩阵一次算完，Attention%20层只能按%20cu_seqlens%20分段各算各的/00224.webp)

[【跳转到 03:44】](https://www.bilibili.com/video/BV1Nqp46GETj/?t=224)

视频对方案一的判词很重：**「如果一个 batch 里有一个提示词很长的请求进来，那么所有其他的 Decode 请求都需要填充到和它一样长才能处理，这无疑是巨大的计算浪费，所以这个填充的方法是不可取的。」**

按它这个例子算一下（**补充**，数字来自画面）：方案一有 $3 \times 4 = 12$ 行，方案二只有 $4 + 1 + 1 = 6$ 行，**一半的行是 padding**。真实服务里差距更夸张：一个 4096 token 的长 Prefill 配 31 个 Decode 请求，拉平是 $4096 + 31 = 4127$ 行，填充是 $32 \times 4096 = 131072$ 行，后者是前者的 31.8 倍。填充行不是「不算」，它们照样要过每一层的每一个权重矩阵。

但方案二也不是免费的。视频紧接着说：**「虽然这样没有任何填充的数据了，但也会在后续的计算中带来新的问题需要解决。」** 这个「新问题」就是本文的主线。

---

## 二、Linear 层可以拼接：逐 token 独立的算子对「你属于谁」完全无感

### 2.1 先把 Decoder 拆成算子清单

要判断哪些算子能拼接，得先知道一层 Decoder 里到底有哪些算子。视频把 Decoder 的方块图展开成了逐算子的链：

![Decoder 展开成逐算子：LayerNorm、QKV Linear、Attention、Attn Out Linear、FFN 的 Linear 与激活](assets/Linear%20层把批内所有%20token%20拼成一条大矩阵一次算完，Attention%20层只能按%20cu_seqlens%20分段各算各的/00259.webp)

[【跳转到 04:19】](https://www.bilibili.com/video/BV1Nqp46GETj/?t=259)

清单是：LayerNorm → QKV Linear → Attention → Attn Out Linear → 残差相加 → LayerNorm → FFN 的 Linear（升维）→ 激活 → Linear（降维）→ 残差相加。视频对 FFN 的概括是「做一次线性变换先升维，再经过一个激活函数，再线性变换降维回去」。

### 2.2 「逐 token 独立」到底是什么意思

视频在这里给出了全文最关键的一句判断：

> 除开 Attention 的所有计算，它们的运算都是 token 和 token 之间独立的，每个 token 各算各的。这些计算都是把每一行的向量变换成结果里的另一个向量，和上下的其他 token 的向量没有任何关系。

![LayerNorm、QKV Linear、FFN 都是「每个 token 各算各的」，整个拼接的输入可以整体一次算完](assets/Linear%20层把批内所有%20token%20拼成一条大矩阵一次算完，Attention%20层只能按%20cu_seqlens%20分段各算各的/00298.webp)

[【跳转到 04:58】](https://www.bilibili.com/video/BV1Nqp46GETj/?t=298)

把它写成公式就更清楚了。一个线性层对第 $i$ 行做的事是

$$
\mathbf{y}_i = W \mathbf{x}_i + \mathbf{b}
$$

右边只有 $\mathbf{x}_i$，没有 $\mathbf{x}_{i-1}$ 也没有 $\mathbf{x}_{i+1}$。所以把 $n$ 行摞成一个矩阵 $X \in \mathbb{R}^{n \times d}$，一次算完

$$
Y = XW^{\top} + \mathbf{b}
$$

得到的结果，和逐行算 $n$ 次再摞起来，数学上完全等价。LayerNorm 也一样（它在每一行内部求均值方差），逐元素激活（ReLU / SiLU）更是一样。

这就是视频说的「这个性质对于拼接起来的输入是非常棒的，因为它完全不关心每一个 token 到底属于哪个请求，反正每个 token 都是一样的变换」。

### 2.3 拼接省下的不只是显存，是整块 GEMM 的行数

这里值得把收益说透（**补充**，属于对视频结论的展开）：GPU 上的 GEMM 吞吐随矩阵的行数增长而上升，直到把 SM 喂满。把 $6$ 行拼成一个 $[6, d]$ 一次算，比发三次 $[4, d]$、$[1, d]$、$[1, d]$ 要快得多——不是因为总计算量少了，而是因为**大的 kernel 更容易把 GPU 填满，且只需要发射一次**。反过来，如果走方案一的填充，$[3, 4, d]$ 里那 6 行空白既要参与计算，还让有效行只占一半。

所以「拼接」在这里是双重收益：**省掉 padding 的无效计算，同时把碎块合成大块**。

---

## 三、Attention 层不能拼接：跨请求的点积必须被禁止

### 3.1 拼接之后直接做 attention，会算出「跨请求的注意力」

视频把 Attention 单独拎出来对照：

> Attention 的本质是每个 token 的 Q 向量要和别的 K 向量互相做点积。

![Attention 与其它算子相反：每个 token 的 Q 要和别的 K 做点积，跨请求的那条线「不允许」](assets/Linear%20层把批内所有%20token%20拼成一条大矩阵一次算完，Attention%20层只能按%20cu_seqlens%20分段各算各的/00334.webp)

[【跳转到 05:34】](https://www.bilibili.com/video/BV1Nqp46GETj/?t=334)

一旦拉平成 $[6, d]$，第 0 行是 D 的第一个 token，第 5 行是 C 的 token。如果直接做一个 $6 \times 6$ 的注意力，D 的 token 就会去和 B、C 的 token 做点积——视频的原话是「从 D 请求里的 token 去访问 B 和 C 请求的 token 肯定是不对的」。

原因不只是「算错了」，还涉及两件更硬的事（**补充**）：

- **语义隔离**：不同用户、不同会话的内容绝不能互相看见，这是正确性问题，不是性能问题。
- **因果掩码失效**：原本的下三角掩码是按「一条序列」设计的，拼接后它会把 B 的 token 掩成「在 D 之后」，位置关系整个错乱。

视频的总结是全文的第二个关键判断：**「Transformer 里所有的算子对于合并输入都是无感的，只有 Attention 运算不能直接套用，需要分清楚合并的输入里哪些 token 属于哪些请求才能正确计算。」**

### 3.2 Ragged Batching：一张块对角的分数矩阵

视频给这套做法起了名字：**Ragged Batching（不规则批处理）**。

![Ragged Batching 的注意力分数矩阵：Query 是 6 行新 token，Key 是各请求的 KV Cache 历史加新 token，块对角](assets/Linear%20层把批内所有%20token%20拼成一条大矩阵一次算完，Attention%20层只能按%20cu_seqlens%20分段各算各的/00460.webp)

[【跳转到 07:40】](https://www.bilibili.com/video/BV1Nqp46GETj/?t=460)

画面里那张分数矩阵值得逐块读：

| 请求 | 这一步的 Q | 参与点积的 K/V | 分数矩阵形状 |
| --- | --- | --- | --- |
| D（Prefill） | 4 个新 token | 自己这 4 个 token，缓存原本为空 | $4 \times 4$ 下三角 |
| B（Decode） | 1 个新 token | 缓存里 4 个历史 + 1 个新 token | $1 \times 5$ |
| C（Decode） | 1 个新 token | 缓存里 2 个历史 + 1 个新 token | $1 \times 3$ |

三个块沿对角线排开，其余位置全是 0。视频特意说明：**「当两个 token 不属于同一个请求时，它的注意力分数就是 0，所以我们看到大部分的分数都是 0，实际上我们并不会真正去计算它们。」** 画面上那些空格只是为了让人看清哪些值是真正要算的。

### 3.3 Q 和 K 的长度不必相同

从这张图能读出一个反直觉的结论，视频把它单独打在字幕条上：**「Query 是本轮新 token 拼起来的，Key 是 KV Cache 里的历史加上新 token，所以 Q 和 K 的长度根本不必相同。」**

这句话解释了为什么 Decode 请求的分数矩阵是 $1 \times 5$ 而不是 $5 \times 5$：**这一次前向只需要为「新进来的那 1 个 token」算输出**，历史上那 4 个 token 的输出早就算完、存在 KV Cache 里了，它们只需要以 K、V 的身份被读出来参与点积。

所以「拼接」在 Attention 这里变成了**两段长度不同的拼接**：Q 侧拼的是本轮所有请求的新 token（共 6 行），K/V 侧拼的是各请求「历史 + 新」的全长（4、5、3）。两边行数天然不等，靠边界表对齐。

---

## 四、一个 step 的完整执行流程

### 4.1 七步，和每一步的形状

视频左边那张数据流图把整个算子串了起来：

![Ragged Batching 的数据流：QKV 线性变换 → 写入 KV Cache → Ragged Attention kernel → 拼回输出 → 输出投影](assets/Linear%20层把批内所有%20token%20拼成一条大矩阵一次算完，Attention%20层只能按%20cu_seqlens%20分段各算各的/00490.webp)

[【跳转到 08:10】](https://www.bilibili.com/video/BV1Nqp46GETj/?t=490)

按视频的叙述顺序，一个 step 走完这七步（形状用它的例子：3 个请求，token 数 4、1、1，hidden 维 $d$）：

| 步骤 | 做什么 | 张量形状 |
| --- | --- | --- |
| ① 收集 | 把本 step 所有请求的 token 首尾相接 | `input_ids` 长度 6 的扁平数组 |
| ② 拼成扁平序列 | 查 embedding 表 | $[6, d]$ |
| ③ 一次 Linear 大 GEMM | QKV 投影 | $[6, 3d]$，或拆成三个 $[6, d]$ |
| ④ 按请求边界切分并写缓存 | 各请求把自己的新 K/V 追加进 KV Cache | D：$0+4$；B：$4+1$；C：$2+1$ |
| ⑤ 逐请求做 attention | 各自读自己的 KV，独立算 | $[4,4]$、$[1,5]$、$[1,3]$ |
| ⑥ 拼回扁平序列 | 三块输出按原顺序摞起来 | $[6, d]$ |
| ⑦ 输出投影 + 采样 | Attn Out Linear，再取每个请求最后一行出 logits | $[6, d] \to [3, \text{vocab}]$ |

注意第 ③ 步和第 ⑦ 步：**它们各是一次覆盖全部 6 行的大 GEMM**，中间夹着第 ⑤ 步那三次互不相干的小 attention。这正是「Linear 拼接 + Attention 分段」在时间轴上的样子——大算子和小算子交替出现。

### 4.2 关键数据结构：`cu_seqlens`

视频在伪代码里点出了那个特殊数组：

> 这里有一个特殊的数组叫做 `cu_seqlens`，它是一张边界表，记录每个请求在这条合并的输入里从第几行开始、到第几行结束。比如说我们这里有三个请求，每个请求的 token 数分别是 4、1、1，那么对应的 `cu_seqlens` 就是 `[0, 4, 5, 6]`。

![伪代码：cu_seqlens 为 0、4、5、6，每个请求用 lo、hi 两个下标切出自己的 Query 与 K/V](assets/Linear%20层把批内所有%20token%20拼成一条大矩阵一次算完，Attention%20层只能按%20cu_seqlens%20分段各算各的/00515.webp)

[【跳转到 08:35】](https://www.bilibili.com/video/BV1Nqp46GETj/?t=515)

`cu_seqlens` 是 cumulative sequence lengths 的缩写，长度是「请求数 + 1」，第 $i$ 个请求占据区间 $[\text{cu\_seqlens}[i], \text{cu\_seqlens}[i+1])$。它同时编码了两件事：**每段有多长**（相邻两项相减）和**每段从哪开始**（前缀和本身就是偏移）。

**补充**：同一条信息在真实引擎里通常拆成两个数组存——`seq_start_loc`（每个请求的起始偏移，就是把 `cu_seqlens` 去掉最后一项）和 `seq_lens`（每个请求的长度）。拆开的好处是 attention kernel 里可以直接拿到 `seq_lens` 去做并行度划分，不必每次做减法；而 `cu_seqlens` 这种「多一项」的形式则是 FlashAttention varlen 接口的约定。两者是同一张表的不同切法。

有了这张表，伪代码里每个请求的边界就是两行：

```python
for i, request in enumerate(batch):
    lo, hi = cu_seqlens[i], cu_seqlens[i + 1]
    kv_cache[request].append(K[lo:hi], V[lo:hi])
```

### 4.3 为什么是「偏移 + 长度」而不是「padding 到 max_len」

这两种表示法的差别，恰好就是本文开头的两条合并路线。用「偏移 + 长度」：

- **显存**：KV Cache 只按真实 token 数分配。填充法则要给每个请求都留出 `max_len` 份，长度分布一偏斜就爆。
- **算力**：GEMM 的行数等于真实 token 总数 $6$，而不是 $3 \times 4 = 12$。
- **正确性**：边界表是显式给出的，attention 不可能越界看到别的请求；填充法则要靠 mask 去「假装」那些位置不存在，一旦 mask 写错就是串话。

视频没有展开这三点，但它那句「填充的方法是不可取的」已经给出了结论。

### 4.4 伪代码逐行

视频把完整伪代码打在画面上，逐行读下来是：

```python
def ragged_batching(packed_input, cu_seqlens, batch, kv_cache):
    # 每个请求 token 数 = [4, 1, 1]
    # -> cu_seqlens = [0, 4, 5, 6]

    Q, K, V = qkv_linear(packed_input)          # 一次大 GEMM，覆盖全部 6 行

    for i, request in enumerate(batch):          # 写缓存，按请求切
        lo, hi = cu_seqlens[i], cu_seqlens[i + 1]
        kv_cache[request].append(K[lo:hi], V[lo:hi])

    O = empty_like(Q)
    for i, request in enumerate(batch):          # 逐请求算 attention
        lo, hi = cu_seqlens[i], cu_seqlens[i + 1]
        q = Q[lo:hi]                             # 只切自己的那几行
        state = init_online_softmax()
        for k, v in kv_cache[request].blocks():   # 一块一块读自己的 KV
            scores = q @ k.T
            state = online_softmax_update(state, scores, v)
        O[lo:hi] = finalize(state)

    return out_linear(O)                         # 又一次大 GEMM
```

三个细节值得停一下：

**第一，`qkv_linear` 在循环外面。** 一次调用算完全部 6 行，这是「Linear 拼接」的落地点。

**第二，内层还有一个 `blocks()` 循环。** 视频说：「缓存是按照物理页分页存的，所以这里是一块一块读进来的。每读到一块，我们就让这几行的 Query 和这一块的 K 做一次点积，得到注意力分数，然后用这个分数去加权这一块的 Value，把结果累加进一个状态里面。」累加靠的是 online softmax（在线 softmax），视频明确把推导甩给了它讲 FlashAttention 的那一期。

**第三，`O[lo:hi] = finalize(state)` 把结果写回扁平数组的同一段位置。** 所以第 ⑥ 步「拼回扁平序列」在实现上根本不需要额外动作——输出数组从一开始就是按扁平布局分配的。

---

## 五、代价与限制

视频没有系统讲代价，但它的画面和最后一句抱怨已经暴露了大部分。以下四条**标「补充」的是按它的实现推出的后果**，不是讲者原话。

**① kernel 必须支持变长（varlen）接口。** 上面那个 `for` 循环只是教学写法。真实实现里逐请求发 kernel 会把 GPU 发射开销打爆，所以 attention 必须做成一个能接受 `cu_seqlens` 的**单个** kernel，内部自己按边界分段。这就是 FlashAttention 的 varlen 接口、以及后来各种 `flash_attn_varlen_func` 存在的原因。**不是所有算子都有这种接口**——一旦某个算子只有固定形状版本，整条链路就得为它退回到填充。

**② 请求多、每请求 token 少时，小 kernel 变多。** 一个 step 里 128 个 Decode 请求，每个只贡献 1 个 token，attention 就变成 128 段长度为 1 的计算。段与段之间不能合并（合并就是串话），于是并行度只能来自「段数 × 头数」，而每段的实际工作量极小，算力利用率被拉低。这是 continuous batching 在大并发下反而效率下滑的直接原因之一。

**③ 拼接与切分本身要搬运。** 把各请求的 token 拷进一个扁平数组、把新 K/V 追加进各自的缓存、再把输出切回去，都是真实的显存读写。视频在结尾就抱怨过这一点：「实际上这个地方有着非常多的临时开销，因此也需要一步一步地把它去优化掉。」（这句出现在同作者的 Attention 实现那期，但说的是同一类开销。）

**④ attention 分段后并行度下降。** 填充法里所有请求共享一个 $[\text{batch}, \text{seq}, \text{seq}]$ 的大矩阵，GPU 一次能铺满；分段法里每段独立，段太短就吃不满 SM。所以「省掉 padding 的无效计算」和「损失一点并行度」是一对需要权衡的量，不是单向的胜利。

---

## 六、这套机制在推理引擎里的位置

### 6.1 它是 continuous batching 成立的前提

迭代级调度决定「这一步谁进来」（3.1.2），但调度器只能给出一个名单。名单要变成 GPU 上的一次前向，必须有人回答「长度不一怎么办」。本文这套「Linear 拼接 + Attention 按 `cu_seqlens` 分段」就是那个答案。**没有它，迭代级调度每步都会撞上形状不规整的墙，continuous batching 就只能停在论文里。**

### 6.2 PagedAttention 换掉的是「KV 怎么存」，不是「KV 怎么寻址」

视频里那句「缓存是按照物理页分页存的，所以这里是一块一块读进来的」只点到为止。这里也只点到：PagedAttention 改的是 KV Cache 的**存储布局**——从「每个请求一段连续显存」换成「按固定大小的块散落存放、用块表寻址」。而本文讲的**寻址逻辑**（哪个请求、从第几个 token 开始、一共多长）在它之上原封不动。换句话说，`cu_seqlens` 回答「这个请求的 token 在哪几行」，块表回答「这几行的 KV 存在哪些物理块里」，两层正交。块表、物理块池与分配算法是第 4 章的内容。

### 6.3 chunked prefill 把长 Prefill 也切成段塞进同一流程

本文的流程里，一个请求在一个 step 里要么贡献 4 个 token（Prefill），要么贡献 1 个（Decode）。chunked prefill 只是把这个「贡献几个」的取值域扩大到任意正整数：一个 4096 token 的 Prefill 可以拆成 8 个 512 token 的段，分 8 个 step 走完，每个 step 里它就是一个「贡献 512 个 token 的请求」。**流程一行都不用改**，因为 `cu_seqlens` 本来就不假设每段长度相等。具体机制与 token gap 模型见 3.2.2。

---

## 小结

- 迭代级调度让每个 step 的批成员都在变，批里同时混着长度各异的 Decode 请求和 Prefill 请求，而 GEMM 要规整矩形。
- 合并这些请求有两条路：升维填充到等长（$[3,4,d]$，一半是空白），或者首尾相连拉平（$[6,d]$，零填充）。视频明确否掉了前者。
- 拉平之所以可行，是因为 **Decoder 里除 Attention 外的所有算子都是逐 token 独立的**：$\mathbf{y}_i = W\mathbf{x}_i + \mathbf{b}$ 只依赖第 $i$ 行，所以整个拼接输入可以一次大 GEMM 算完。
- **Attention 是唯一的例外**：它要求 token 之间互相做点积，拼接后直接算会让 D 的 token 看到 B、C 的 token，既语义越界又让因果掩码错乱。
- 解法叫 Ragged Batching：分数矩阵变成块对角，三个请求分别是 $4\times4$、$1\times5$、$1\times3$，块外全是 0 且根本不计算。
- 边界信息存在 `cu_seqlens` 里（本例为 `[0,4,5,6]`），第 $i$ 个请求占 $[\text{cu\_seqlens}[i], \text{cu\_seqlens}[i+1])$。真实引擎常拆成 `seq_start_loc` + `seq_lens` 两个数组。
- Q 和 K 的长度天然不等：Q 只有本轮新 token，K 是「缓存历史 + 新 token」。Decode 请求的分数矩阵因此是 $1 \times N$ 而不是 $N \times N$。
- 代价有四条：kernel 必须支持 varlen 接口、小段多时并行度下降、拼接切分有搬运开销、分段后 GPU 不易吃满。
- 这套机制是 continuous batching 的实现前提；PagedAttention 换的是 KV 的存储布局，chunked prefill 换的是「每段多长」，两者都不改本文的寻址逻辑。

## 关键术语速查

| 术语 | 一句话解释 |
| --- | --- |
| batching（批处理） | 把多个请求同时送进模型一起跑，让一次权重搬运服务更多请求 |
| Continuous Batching（连续批处理） | 每个 step 结束就重选批成员，请求完成即离场、等待者立即补位 |
| padding（填充） | 把不等长的输入补空白凑成等长矩形；形状规整了，但空白行照样参与计算 |
| 逐 token 独立算子 | 输出第 $i$ 行只依赖输入第 $i$ 行的算子，如 LayerNorm、QKV 投影、FFN |
| GEMM | GPU 上的通用矩阵乘，行数越多越容易把 SM 喂满 |
| Ragged Batching（不规则批处理） | 把不等长序列拉平成一条，用边界表在 attention 里分段计算的做法 |
| `cu_seqlens` | 累积序列长度边界表，长度是「请求数 + 1」，第 $i$ 段为左闭右开区间 |
| `seq_start_loc` / `seq_lens` | 同一条边界信息的另一种拆法：每个请求的起始偏移与长度 |
| Ragged Attention Kernel | 接受 `cu_seqlens`、内部按请求分段做 attention 的单个 kernel |
| online softmax（在线 softmax） | 分块累加时动态修正归一化因子的技巧，让 attention 能一块块读 KV |
| KV Cache | 缓存历史 token 的 K、V，使 Decode 每步只需算新 token |
| PagedAttention | 把 KV Cache 按固定大小分块存放、用块表寻址的存储方案 |
| chunked prefill | 把长 Prefill 切成多段、分多个 step 走完 |