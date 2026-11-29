# Piggybacking：让 prefill 块搭 decode 的权重便车，把 N 次 attention 压成 2 次

> 视频来源：[LLM Optimization Lecture 5: Continuous Batching and Piggyback Decoding](https://www.youtube.com/watch?v=tnGCPQwd7_Q)（YouTube · Faradawn Yang）｜时长约 26 分 05 秒
> 简要导读：一支白板推导式的课程录像，用「4 个请求拼成一个 batch」这一个例子，把 selective batching 为什么还不够、2023 年的 piggyback decoding（又称 decode-maximal batching）又补上了哪一步，一步步画出来。本文只取它的**后一半**（约 13:16 之后）：混合批次到底怎么拼、为什么能拼、为什么叫「搭车」。静态批处理与连续批处理的演进（视频前 13 分钟）属于 3.1.x 的内容，本文只用一句话带过；分块预填充的机制见 3.2.2，每步预算怎么分见 3.2.3 的第二篇《混合 step 的 token 预算》。
> 字幕为 YouTube 自动生成，术语已订正：`preview` → prefill、`freewride` → free-ride、`violin function` → varlen function、`Orca` 的拼写统一。

## 本讲要解决的核心问题（SCQA）

**背景**：连续批处理（continuous batching）把「按请求调度」换成了「按迭代调度」——每跑完一步就重新决定这个 batch 里有谁，谁答完了就出队，谁在等就补位。到这一步，GPU 的座位不再空着。

**冲突**：座位不空了，但**同一批里的活不一样**。有的请求在 decode（只喂 1 个 token），有的请求在 prefill（一次要喂几百上千个 token）。这两种活能不能拼成一个 batch 一起算？直觉上可以，实践上一拼就错：一个 batch 的元素必须是同一个形状 $[L, H]$，而 prefill 的 $L$ 是块长、decode 的 $L$ 是 1。

**疑问**：既然形状对不上，那混合批次是怎么做成的？做成之后，收益到底来自哪里——是 attention 变快了，还是别的什么东西被省掉了？

**回答（中心思想）**：**混合批次的收益主要不在 attention，而在于让 prefill 块搭上 decode 那趟「已经付过钱」的权重搬运。** 具体做法分两步：先把所有请求的 token 拉平拼成一条 $[N, H]$ 做 Linear（这一步与请求身份无关），再让 attention 按 `cu_seqlens` 分段各算各的；而 2023 年的 piggyback decoding 又往前推了一步——**把几十上百条 decode 请求合并成一次 varlen attention**，于是「1 个 prefill + 100 个 decode」的混合批只需要 2 次 attention 调用，而不是 101 次。剩下的收益来自物理层面：decode 这一步本来就要把全部权重从 HBM 读进片上，既然要读，多塞几个 prefill token 进去几乎不额外增加搬运成本——**用 decode 的带宽空转去补贴 prefill 的算力需求**。

---

## 一、先看清「拼不起来」到底卡在哪：卡形状，不卡语义

### 1.1 一个 batch 的元素必须是同一个 $[L, H]$

视频先把一个 batch 的形状讲死（[【跳转到 10:46】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=646)）：一个 token 是一个长度为 $H$（hidden size）的向量，一个请求是 $L$（序列长度）个这样的向量。要凑成一个 batch，**批里每个元素的 $L$ 和 $H$ 都必须一样**。这才是「拼不起来」的真正原因——不是语义上不该拼，而是张量形状对不上。

![要拼成一个 batch，所有元素必须是同一个 L×H 形状；长度 2 和 3 的两个请求无法共存](assets/Piggybacking：让%20prefill%20块搭%20decode%20的权重便车，把%20N%20次%20attention%20压成%202%20次/00671.webp)

于是三种情况全部出局（[【跳转到 11:36】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=696)）：

| 想拼的组合 | 为什么不行 |
| --- | --- |
| prefill + decode | prefill 的 $L$ 是块长（如 4），decode 的 $L$ 是 1 |
| prefill + prefill | 两条 prompt 长度不同，$L$ 不同 |
| decode + decode | 输入都是 1 个 token，$L$ 都是 1，但 **KV cache 长度不同** |

第三种最容易被忽略，也最值得说清楚（[【跳转到 12:26】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=746)）：两条 decode 请求的输入确实都只有 1 个 token，可它们要读的 KV cache 长度不一样——第一条已经算了 4 个 token，$K$ 的长度是 4；第二条才到第 2 个 token，$K$ 的长度是 2。**输入形状一样，被拼进来的历史不一样**，所以这两个矩阵仍然不能直接摞在一起。

![decode 之间也拼不起来：输入都是 1 个 token，但 KV cache 长度不同；强行拼只能把 L 填充到最大值](assets/Piggybacking：让%20prefill%20块搭%20decode%20的权重便车，把%20N%20次%20attention%20压成%202%20次/00746.webp)

图里右侧那个「bad」的例子就是硬拼的代价：把 $L$ 统一填充到 4，短的那条请求有 2 个位置是纯填充，算了再扔掉。

> **补充**：如果只有「$L$ 不同」这一条，理论上可以用 padding 到 $\max L$ 解决——代价是填充位置的计算被白白浪费，且浪费比例随长度方差放大。这是 3.1.3 讲过的两条合并路线之一（升维填充 vs 拉平拼接），本文只走第二条。

### 1.2 能拼的唯一条件：算子相同 + 输入形状相同

视频把结论收成两条（[【跳转到 13:16】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=796)）：**① 操作相同**（要么都是 prefill，要么都是 decode）；**② 输入形状相同**（$X$、$K$、$V$ 的 token 数都一致）。

问题在于，真实流量里几乎找不到满足这两条的请求。视频的说法很直白：请求长度各不相同，有的在 decode、有的在 prefill，「看起来在现实里根本凑不出一个 batch」（[【跳转到 14:13】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=853)）。

---

## 二、Orca 的第一步：Linear 拼起来，Attention 拆开

### 2.1 关键观察：QKV 投影对「你属于谁」完全无感

Orca 提出的第二个方案叫 **selective batching**——视频特意提醒「别被名字吓到，它其实就是把一个 batch 里的不同请求拆到不同的 attention 里去」（[【跳转到 14:18】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=858)）。

拆的依据是 Transformer 的分工：

- **QKV 投影**是 $X \cdot W_Q$、$X \cdot W_K$、$X \cdot W_V$，是逐 token 独立的线性运算，**不需要知道这个 token 属于哪个请求**；
- **attention** 要做跨 token 的点积，必须知道边界。

所以线性部分可以按「拉平拼接（flatten / concatenate）」处理，attention 部分必须切回去。

### 2.2 一个具体的混合批：4 个请求 → 7 个 token → 4 次 attention

视频给的例子（[【跳转到 14:43】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=883)）是这样一个 batch：

| 请求 | 阶段 | 本次输入的 token 数 |
| --- | --- | --- |
| $x_1$ | decode | 1 |
| $x_2$ | decode | 1 |
| $x_3$ | prefill | 2 |
| $x_4$ | prefill | 3 |

四个请求的 token 数加起来是 $1+1+2+3=7$。于是整个 batch 被拉平成一条 $[7, H]$ 的张量，一次性送进 $W_Q, W_K, W_V$——**这就是「7 个 token 的批」**（[【跳转到 16:30】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=990)）。

![Orca 的 selective batching：QKV Linear 吃下拼好的 7×H 张量，attention 处再按请求拆成 4 支，最后 Merge 回 7×H](assets/Piggybacking：让%20prefill%20块搭%20decode%20的权重便车，把%20N%20次%20attention%20压成%202%20次/00858.webp)

过了 QKV 之后，按请求切回去做 4 次 attention（[【跳转到 17:20】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=1040)）：

- `Attn x3`：输入 $[2, 3H]$，输出 $[2, H]$（prefill 的 2 个 token，注意力矩阵是 $2\times2$）
- `Attn x4`：输入 $[3, 3H]$，输出 $[3, H]$
- `Attn x1`：输入 $[1, 3H]$，输出 $[1, H]$（decode，注意力矩阵退化成一行）
- `Attn x2`：输入 $[1, 3H]$，输出 $[1, H]$

四路结果 Merge 回 $[7, H]$，再走 Attn Out Linear。**没有跨请求的注意力泄漏**，正确性没问题。

### 2.3 代价浮出水面：attention 调用次数 = 请求数

问题就出在这里。视频把账算得很清楚（[【跳转到 18:10】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=1090)）：prefill 有 4 个 token 就形成 $4\times4$ 的注意力矩阵，decode 只有 1 个 token 就形成一行——**每个请求都得单独发起一次 attention**。

![每个请求各走一次自己的 attention：prefill 是 4×4 的矩阵，decode 退化成一行](assets/Piggybacking：让%20prefill%20块搭%20decode%20的权重便车，把%20N%20次%20attention%20压成%202%20次/01103.webp)

「以前我们只算一次 attention，现在要算四次，这很贵」（[【跳转到 19:02】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=1142)）。**在一次迭代里，attention 的调用次数等于批里的请求数**——批越大，切换越多，kernel 启动开销和小矩阵的低效越明显。这就是 piggybacking 要解决的那半个问题。

---

## 三、Piggybacking：把 decode 也拼成一次 attention

### 3.1 2023 年的那一步：decode 之间其实「没那么不同」

视频提到，2023 年有一篇把这种做法命名为 **piggyback decoding**（也叫 **decode-maximal batching**）的工作（[【跳转到 19:07】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=1147)）。它的出发点是一句反直觉的判断：

> prefill 和 decode 确实不同，但**不同得没那么厉害**。

既然 decode 之间的差别只是「KV 长度不同」，而 KV 长度不同恰恰是 varlen attention 天生就能处理的事，那就没有理由为每条 decode 单独发一次 kernel。

于是混合批的构成变成了这样（[【跳转到 19:32】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=1172)）：

$$
\text{一个 step 的输入} = \underbrace{c \text{ 个 prefill token}}_{\text{某条请求的一个 chunk}} + \underbrace{D \text{ 个 decode token}}_{\text{每条正在生成的请求各 1 个}}
$$

视频给的典型比例是「**一个 prefill 配 10 到 100 个 decode**」。按 Orca 的拆法，这就是 $1+100=101$ 次 attention；按 piggybacking 的合并法，**只要 2 次**：一次给那个 prefill chunk，一次给全部 decode。

![2023 年的 decode-maximal batching：把多条 decode 合成一次 varlen attention，seq_lens 为 4 和 2，对应 cu_seqlens 0、4、6](assets/Piggybacking：让%20prefill%20块搭%20decode%20的权重便车，把%20N%20次%20attention%20压成%202%20次/01172.webp)

### 3.2 拼成一条之后，形状长什么样

把上面的构成写成张量：

- 整个 step 的输入是一条 $[(c + D), H]$ 的张量——**prefill 的 $c$ 个 token 和 $D$ 条 decode 的 $1$ 个 token 首尾相接**；
- 走完 QKV 投影，得到 $[(c+D), 3H]$ 的 QKV；
- attention 处只切两刀：前 $c$ 行归 prefill，后 $D$ 行归 decode 组。

![一个 step 的批构成：上面一条长的是 prefill chunk，下面一列小方块是各条 decode 的单个 token](assets/Piggybacking：让%20prefill%20块搭%20decode%20的权重便车，把%20N%20次%20attention%20压成%202%20次/01247.webp)

decode 那一组的各条请求 KV 长度不同，靠 `cu_seqlens`（cumulative sequence lengths）告诉 kernel 每段的起止位置。视频的例子是 $\text{seq\_lens} = [4,\, 2]$、$\text{cu\_seqlens} = [0,\, 4,\, 6]$——索引 $0\sim4$ 是第一条，$4\sim6$ 是第二条（[【跳转到 20:47】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=1247)）。把 `cu_seqlens` 传给 `flash_attn_varlen_func`，kernel 就会在一次调用里把不同长度的 Q/K 各算各的。

> **补充**：`cu_seqlens` 的排布方式、以及「为什么是偏移+长度而不是 padding 到 max_len」，3.1.3 已经讲透，本文不重复。这里只需要记住一点：**它让「批」从一个矩形变成一个可以装下不等长序列的容器**——正是这一点让 decode 能合并，也让 prefill chunk 能塞进同一个 step。

### 3.3 收益的第一层：attention 调用次数从 $O(N)$ 降到 $O(1)$

把两代方案并排：

| 方案 | Linear（QKV 等） | Attention 调用次数 | 跨请求隔离 |
| --- | --- | --- | --- |
| 不混合（纯 prefill 批 / 纯 decode 批） | 每类各一次 | 每类各 1 次，但两类要分两个 step | 天然隔离 |
| Orca selective batching | 合并一次 | $N$（= 批内请求数） | 靠切分 |
| Piggybacking | 合并一次 | 2（1 个 prefill + 1 组 decode） | 靠 `cu_seqlens` |

这一层收益是**实现层面**的：kernel 启动次数、小矩阵的低效、以及 decode 那 100 次一行矩阵乘法的调度开销，全被压掉了。

但视频紧接着说，这还不是最重要的收益。真正让混合批次成为「面试题」的，是第二层。

---

## 四、为什么叫「搭车」：decode 那趟车本来就要开

### 4.1 decode 是 memory-bound，时间花在搬权重上

视频在这里点出了本节的核心（[【跳转到 22:07】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=1327)）：

- **prefill 是 compute-bound**：输入长度可能是 1024，是一个很长的矩阵乘一个很大的矩阵，算力是瓶颈；
- **decode 是 memory-bound**：输入长度是 1，就是「一个向量乘一个矩阵」，计算量极小。

decode 的时间几乎全花在**把权重 $W_Q, W_K, W_V$ 从全局显存（HBM）搬到片上（on-chip）**上（[【跳转到 22:32】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=1352)）。权重矩阵很大，而计算量很小，于是「搬运」在时间占比上被放大成了主要成本。

![decode 的大部分时间花在把 WQ/WK/WV 从 HBM 搬到片上；prefill 是 compute-bound，decode 是 memory-bound](assets/Piggybacking：让%20prefill%20块搭%20decode%20的权重便车，把%20N%20次%20attention%20压成%202%20次/01327.webp)

### 4.2 合起来算：权重只搬一次，算力被填满

那如果 prefill 和 decode 在同一个 step 里呢？视频的答案只有一句话，但这句话就是「搭车」的定义（[【跳转到 23:22】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=1402)）：

> prefill 本来就要加载模型权重，**decode 的 token 可以直接「搭便车」（free-ride）用这些权重，不必再加载一遍**。

把这一步的账拆开看：

| 资源 | 纯 decode 的 step | 纯 prefill 的 step | 混合 step |
| --- | --- | --- | --- |
| 权重搬运量 | 全部权重（$W_Q, W_K, W_V, \dots$） | 全部权重 | **全部权重（不变）** |
| 计算量 | 极小（$D$ 个向量） | 大（$c$ 个 token 的矩阵乘） | $c + D$ 个 token 的量 |
| 瓶颈 | 带宽 | 算力 | 取决于 $c$ 与 $D$ 的比例 |

关键在于第一行**没有变**：权重搬运量由模型大小决定，与批里塞了多少 token 无关。而第二行增加的那部分计算，恰好落在纯 decode 时**空转着的算力**上。

![搭车的物理含义：decode 的时间用在搬权重，prefill 的时间用在算；合成一个 step 后权重只搬一次，算力被填满](assets/Piggybacking：让%20prefill%20块搭%20decode%20的权重便车，把%20N%20次%20attention%20压成%202%20次/01377.webp)

用算术强度的语言说一遍（**补充**，非讲者原话）：一个 step 的算术强度约为

$$
\text{AI} = \frac{2 \cdot (c + D) \cdot P}{\text{权重字节数} + \text{KV 字节数}}
$$

其中 $P$ 是参数量。纯 decode 时 $c=0$、$D$ 只有几十，分子很小，$\text{AI}$ 远低于 GPU 的拐点（约「每读 1 字节能做的运算数」），所以受带宽限制；把 $c$ 加到几百上千，分子按比例变大，$\text{AI}$ 抬起来，**同样的权重搬运被摊到更多运算上**。这就是「用 decode 的带宽空转去补贴 prefill 的算力需求」的量化版本。

### 4.3 收益的第二层：decode 的吞吐被拉起来

视频把收益说得很直接（[【跳转到 23:47】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=1427)）：decode 通常是延迟敏感、吞吐很低的阶段，「但现在吞吐变得非常高」。原因就是上面那张表——单位时间搬一次权重，却服务了更多的 token。

![Orca 与基线的延迟-吞吐曲线：同一延迟水平下吞吐高出一个量级](assets/Piggybacking：让%20prefill%20块搭%20decode%20的权重便车，把%20N%20次%20attention%20压成%202%20次/01443.webp)

视频给出的落地数字是：GPT-3 175B（16 张 GPU）上，同样的目标延迟与吞吐下，托管 400 个实例的年成本从 **1.906 亿美元降到 570 万美元**（[【跳转到 24:28】](https://www.youtube.com/watch?v=tnGCPQwd7_Q&t=1468)）。视频把这份节省归给两件事的叠加：迭代级调度带来的**早返回**（early return，答完就走），以及混合批带来的 **decode 吞吐提升**。

> **注意**：这张图与这组成本数字是 Orca 论文在它自己的基线上测的，其中混合批的贡献与早返回的贡献没有拆开。把它当成「piggybacking 单独带来 30 倍」会读错。

---

## 五、搭车不是免费的：三个必须承认的边界

### 5.1 上限：塞多了就从 memory-bound 翻到 compute-bound

4.2 那张表最后一行是关键。混合 step 的瓶颈取决于 $c$ 与 $D$ 的比例：$c$ 小的时候，权重搬运仍然主导，多塞的 prefill token 几乎「顺路」；$c$ 一旦大到让计算量超过搬运量，这一步的瓶颈就翻成算力，**step 时长由 prefill 决定**，正在 decode 的所有请求的 ITL 被一起拉长。

所以 piggybacking 必须给 prefill 部分设**每步上限**。这个上限在实现里就是 chunk 大小——**chunk 大小 = 每个 step 允许 piggyback 的 prefill token 上限**。这是本节与分块预填充的唯一接口，具体怎么定、怎么避免 tile quantization，见 3.2.2；预算怎么在 decode 与 prefill 之间分，见本小节第二篇。

### 5.2 代价：attention 仍然要切两刀

Piggybacking 把 $N$ 次压到 2 次，但压不到 1 次。prefill chunk 的注意力矩阵是 $c \times c$（严格说是 $c \times (c + \text{已有 KV})$），decode 组是 $D \times$ 各自长度，两者的形状语义完全不同，**没有一种 kernel 能把它们当成同一个问题**。所以「2 次」是这类方案的下界，不是中间态。

### 5.3 前提：调度器必须知道每条请求还剩多少 prefill

要把 $c$ 定成「刚好填满这一步余量」的值，调度器必须精确掌握每条请求的**已计算 token 数**与**总 token 数**——两者的差就是剩余 prefill 量。这个账本一旦不准（比如投机采样、前缀缓存命中改变了实际要算的量），$c$ 就会算错：算小了浪费预算，算大了撑爆 step 时长。

---

## 小结

- 混合批次拼不起来的根本原因是**形状**：一个 batch 的元素必须是同一个 $[L, H]$，而 prefill 的 $L$ 是块长、decode 的 $L$ 是 1，decode 之间还各有不同的 KV 长度。
- **Orca 的 selective batching** 把问题拆成两半：Linear（QKV 投影）对 token 归属无感，可以拉平拼成一条 $[N, H]$；attention 需要边界，必须按请求切回去。代价是**每个请求一次 attention**。
- **Piggybacking（decode-maximal batching，2023）** 补上的是后半：decode 之间只是 KV 长度不同，而 varlen attention（`cu_seqlens` + `flash_attn_varlen_func`）天生能处理不等长，于是「1 个 prefill + 10~100 个 decode」只需要 **2 次 attention**，而不是 101 次。
- 一个 step 的输入是 $[(c+D), H]$：$c$ 个 prefill chunk token 与 $D$ 条 decode 各 1 个 token 首尾相接。
- **「搭车」的物理含义**：decode 这一步本来就要把全部权重从 HBM 读进片上，权重搬运量不随批内 token 数变化；多塞的 prefill token 只增加计算量，而这部分算力在纯 decode 时是空转的。**用 decode 的带宽空转补贴 prefill 的算力需求。**
- 收益有两层：attention 调用次数从 $O(N)$ 降到 2；decode 的吞吐被拉高一个量级（Orca 报告同一延迟下吞吐大幅提升，400 个 GPT-3 175B 实例年成本从 1.906 亿美元降到 570 万美元）。
- 边界也很清楚：$c$ 太大会把 step 从 memory-bound 翻到 compute-bound，所以必须给 prefill 设每步上限（= chunk 大小）；attention 仍要切两刀；调度器必须精确知道每条请求剩余的 prefill 量。

## 关键术语速查

| 术语 | 一句话解释 |
| --- | --- |
| 混合批次（hybrid / mixed batching） | 一个 step 里同时包含 prefill 的 token 和 decode 的 token |
| Piggybacking（搭车） | 让 prefill 块搭 decode 那趟「已经付过权重搬运费」的车，共享一次权重读取 |
| decode-maximal batching | 2023 年那篇工作的另一个名字，强调「把 decode 尽量合并」 |
| Selective batching | Orca 的方案：Linear 合并、Attention 按请求拆开 |
| `cu_seqlens` | 累积序列长度，告诉 varlen attention kernel 每段序列的起止下标 |
| `flash_attn_varlen_func` | 支持不等长 Q/K 的 attention kernel，一次调用算完整组序列 |
| compute-bound | 算力是瓶颈，prefill 属于这一类 |
| memory-bound | 带宽是瓶颈，decode 属于这一类 |
| 算术强度（arithmetic intensity） | 每搬运 1 字节能完成多少次浮点运算，决定 kernel 落在哪一侧 |
| free-ride | decode token 直接复用 prefill 已经载入片上的权重，不再单独搬运 |