# 三种调度策略的取舍：prefill 优先与 decode 优先在同一条时间线上的分野

> 视频来源：[OSDI '24 — Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve](https://www.youtube.com/watch?v=S8rq3pYboZY)（YouTube · USENIX ATC/OSDI 会议报告，Georgia Tech 与 MSR India 合作）｜时长约 15 分 36 秒
> 简要导读：这是一支**论文会议报告**，讲者用一条时间线把「prefill 先排还是 decode 先排」这件事拆成了三种排法，并给出每一步的延迟数字。本文只取它的**调度策略层**：三种排法各自的时间线、量化代价、以及为什么 prefill 优先会把正在 decode 的请求打成锯齿。分块预填充（chunked prefill）的机制细节见本系列 3.2.2，混合批的具体实现见 3.2.3，PD 分离见第 10 章。TTFT / TPOT / ITL 的度量口径见 2.1.1、2.1.2，本文只引用结论不重复推导。

## 本讲要解决的核心问题（SCQA）

**背景**：过去两年，LLM 服务的吞吐边界被推高了 20 到 30 倍。主要的功臣是**批处理**：把多个用户的请求拼成一个 batch，一次权重读取服务整批请求。decode 阶段的吞吐随 batch size 近似线性增长，这是所有推理引擎提升吞吐的根本驱动力。

**冲突**：吞吐上去了，延迟却塌了。讲者现场演示了一个 vLLM 服务（Llama-3 70B，H100 DGX）：没有背景负载时，让模型生成一段 C 代码，输出非常流畅；一旦在后台加上生产级别的请求流量，同一段生成就出现了**大量停顿（stall）**——输出卡住、红字计数不断跳出、总耗时远高于空载时。讲者的原话是：**每当出现一次 stall，用户就不知道请求是完成了还是挂了**，这不是生产系统该有的样子。

**疑问**：既然批处理本身是吞吐的来源，为什么一加负载就卡？卡顿到底发生在哪一步？有几种排法可以选，每种排法各自把哪一项指标顶到天花板、把哪一项踩到地板？

**回答（中心思想）**：**卡顿不是硬件问题，是调度器在每一个迭代步里「先算谁」的决策问题**。当 decode 已经有一批请求在跑、又有新请求带着长 prompt 进来时，调度器只有三种基本排法：prefill 优先（vLLM 的做法）、decode 优先（FasterTransformer 的做法）、混合批（Orca 的做法）。这三种排法构成一个**残酷的延迟-吞吐三角**——谁也无法同时拿到高吞吐和低 decode 延迟。真正的出路不是在这三者里挑一个，而是**改掉「prefill 必须整块跑完」这个前提**（即 3.2.2 的分块预填充）。

![三种排法在延迟-吞吐平面上的位置：FasterTransformer 在左下（低延迟低吞吐），Orca 在中间，vLLM 在右上（高吞吐高 decode 延迟）](assets/三种调度策略的取舍/00428.webp)

---

## 一、时间线上只有两种尺寸的工作，它们的「一步」根本不是同一个量级

### 1.1 prefill 是一次前向跑完整段 prompt，decode 是一次前向只吐一个 token

讲者从最基础的推理流程讲起（[【跳转到 03:31】](https://www.youtube.com/watch?v=S8rq3pYboZY&t=211)）：用户发来一句「is tomato a fruit」，所有这些 prompt token 被**拼在一起、一次前向传播**穿过模型，这一步叫 **prefill**。之后每生成一个 token 都要单独走一次前向，一个接一个，这一步叫 **decode**。

两者的计算特征完全相反：

- **prefill** 因为把成百上千个 token 捆在一起算，并行度极高，**GPU 利用率高**；
- **decode** 因为必须顺序处理，每次只算一个 token，**GPU 利用率天然很低**。

于是就有了那个自然的问题：decode 阶段这么浪费，怎么提高吞吐？答案是**批处理**——把多个不同用户的请求捆进同一个 batch（[【跳转到 04:21】](https://www.youtube.com/watch?v=S8rq3pYboZY&t=261)）。

### 1.2 批处理把 decode 的吞吐拉成线性，却把「这一步多久」变成了全批共享的量

讲者用两个请求 A、B 演示：t=0 时 A、B 同时进入系统，先把两者的 prefill 都算完（$A_p$、$B_p$），然后开始**批量的 decode**（$A_d, B_d$）。把两个请求捆在一起，decode 阶段的吞吐就翻了一倍；实际上 **decode 的效率随 batch size 近似线性增长**，这是推理系统提升吞吐的关键驱动力。

![批处理的时间线：先分别做 A、B 的 prefill，再把两者的 decode 合并成一步](assets/三种调度策略的取舍/00311.webp)

这里埋下了后面所有问题的种子。**批处理的代价是：这一步的时间由批里最慢的那件事决定，而这一步做完之前，批里所有请求都拿不到下一个 token。** 换句话说，batch 是一个「时间上的共同体」——省下来的权重读取成本，是用「大家共担这一步的时长」换来的。

---

## 二、prefill 优先：把新请求插到队首，用老请求的 ITL 付账

### 2.1 冲突的现场：A、B 正在 decode，C、D 带着长 prompt 进来了

讲者把矛盾画成一条时间线（[【跳转到 05:11】](https://www.youtube.com/watch?v=S8rq3pYboZY&t=311)）：此刻 A、B 的 decode 正在跑（$A_d, B_d$），新的请求 C、D 进入系统。

**这是一个真正的两难**：继续算 A、B 的 decode，还是先给 C、D 做 prefill？两条路都通，但通向完全不同的指标。

![冲突现场：A、B 正在 decode，C、D 带着新 prompt 到达，调度器必须在这一步做出选择](assets/三种调度策略的取舍/00336.webp)

### 2.2 vLLM 选的是「先做 C、D 的 prefill」：A、B 的 decode 立刻停摆

第一种排法（[【跳转到 06:01】](https://www.youtube.com/watch?v=S8rq3pYboZY&t=361)）：**先调度新请求的 prefill**。时间线上，$C_p$ 和 $D_p$ 这两块浅蓝色的大方块被插到最前面，A、B 的 decode 在整段时间里**一格都没往前走**；等 C、D 的 prefill 都做完了，才轮到 $A_d, B_d, C_d, D_d$ 四个请求一起批量 decode。

好处很直接：**四个请求一起 decode，系统吞吐显著提高**。这就是 **prefill 优先（prefill prioritizing）**，讲者点名说 **vLLM 采用的就是这种调度**。

代价同样直接：**A 和 B 的 decode 出现了 stall**。图上用一条大括号把 $C_p$、$D_p$ 两段括起来，标注「Decodes for requests A, B stalled」。

![prefill 优先的时间线：C、D 的 prefill 整块插到最前面，A、B 的 decode 在这两段里完全停摆](assets/三种调度策略的取舍/00361.webp)

### 2.3 量化：那一步的 ITL 会变成平时的几十倍

把这件事换算成一个具体数字。设纯 decode 的一步耗时 $T_{\text{decode}} = 10\ \text{ms}$，而一条 8k token 的 prompt 的 prefill 需要 $T_{\text{prefill}} = 300\ \text{ms}$。当这条 prefill 被塞进某一步时，那一步的时长变成：

$$
T_{\text{step}} = T_{\text{decode}} + T_{\text{prefill}} = 10 + 300 = 310\ \text{ms}
$$

对正在 decode 的请求而言，它们的**相邻 token 间隔（ITL）**在这一步就是 310 ms，是平时的 $310 / 10 = 31$ 倍。这不是理论推演——讲者给出了同量级的实测：

在 Mistral 7B / A100 上，把一次**完整的 prefill** 加进 decode batch，batch time 相对纯 decode 的倍数分别是（[【跳转到 07:41】](https://www.youtube.com/watch?v=S8rq3pYboZY&t=461)）：

| batch size | 纯 decode | decode + 完整 prefill | 倍数 |
| --- | --- | --- | --- |
| 1 | 约 8 ms | 约 160 ms | 20.3x |
| 32 | 约 55 ms | 约 430 ms | 7.8x |
| 64 | 约 80 ms | 约 410 ms | 5.1x |

![Mistral 7B / A100 上的实测：加一次完整 prefill 后 batch time 放大 20.3 倍（batch 1）、7.8 倍（batch 32）、5.1 倍（batch 64）](assets/三种调度策略的取舍/00480.webp)

注意这张图里有个容易被忽略的规律：**batch size 越大，倍数越小，但绝对增量几乎不变**。因为纯 decode 那根柱子本身随 batch 变大而变高（摊薄了固定开销），而 prefill 那部分开销是**加在固定成本上的**。所以「把 batch 开大」只能稀释倍率，稀释不掉那几十到几百毫秒的绝对尖峰。

### 2.4 抖动的两个放大机制

**放大机制一：批内所有请求一起受害，不只是新来的那一个。** 上图的 $A_d, B_d$ 是「被冻住」的，而 C、D 反而是受益者（它们拿到了自己想要的 prefill）。也就是说，**prefill 优先把成本从新请求转移给了存量请求**。存量请求的用户看到的是：本来一字一字稳定流出的输出，突然卡住几百毫秒，然后再继续。讲者特别强调这种体验最坏的地方——**用户无法判断是卡了还是结束了**。

**放大机制二：锯齿的周期取决于到达率。** 每一次「长 prompt 到达」都会在 ITL 序列上打出一个尖峰。到达率越高，尖峰越密：

- 低负载时，尖峰之间有大段平段，P99 只被少数几个请求踩中；
- 高负载时，尖峰连成一片，P99 直接等于尖峰高度——而尖峰高度由**最长的那条 prompt** 决定。

所以同一个服务，压测（均匀、稀疏的流量）和线上（突发、密集的流量）会给出完全不同的 P99。

**为什么「平均 TPOT 看起来还好」？** 因为尖峰被大量平段平均掉了。按 2.1.2 的结论，TPOT 是「总输出 token 数 / 总 decode 时间」这类**比值型**指标，几段 310 ms 的尖峰插进几百段 10 ms 的平段里，均值只被抬高几个百分点；但 P99 会**精确地落在那几个尖峰上**。均值对尾部是稀释，分位数对尾部是放大——这就是为什么看均值永远发现不了这个问题。

---

## 三、decode 优先：ITL 平了，TTFT 和吞吐一起塌了

第二种排法（[【跳转到 06:26】](https://www.youtube.com/watch?v=S8rq3pYboZY&t=386)）：**先把存量请求的 decode 做完，等系统进入空闲状态，再调度新请求的 prefill**。这就是 **decode 优先（decode prioritizing）**，讲者点名 **FasterTransformer** 这类较老的系统用的是这种策略。

时间线上看得很清楚：$A_d, B_d$ 一路 decode 下去，A 先生成完退出（图上标「A exits」），batch 缩成 $B_d$ 单独跑；B 也生成完退出（「B exits」），系统空了，这时候 $C_p$ 才开始。

![decode 优先的时间线：A、B 各自 decode 到退出，C 的 prefill 只能等系统空闲；代价是 batch size 掉到 1，吞吐极差](assets/三种调度策略的取舍/00386.webp)

这个排法的账要这么算：

- **ITL 完美**：A、B 的 decode 一步都没被打断，token 间隔是一条平线。这是 decode 优先唯一的、但也是真实的优点。
- **吞吐崩了**：图上直接标注「Low batch size, poor throughput」。A 退出后只剩 B 一个请求在 decode，batch size = 1，GPU 上大量算力空转；等 B 也退出，系统彻底空闲，**这期间到达的 C、D 全都只能排队**。
- **TTFT 爆炸**：C 的 prefill 什么时候开始？答案是「等 A 和 B 全部生成完」。如果 A 要生成 2000 个 token、B 要生成 500 个，C 就要等最慢的那一个。**C 的 TTFT 不再由 C 的 prompt 长度决定，而由别人的生成长度决定。**
- **饿死风险**：如果流量持续不断，系统可能永远进不了「空闲状态」，waiting 队列里的请求就永远等不到 prefill——这是 decode 优先在真实负载下的致命缺陷。

讲者用一句话总结了这个反差：FasterTransformer 有**低延迟**，但吞吐也**非常低**。

---

## 四、混合批：把两件事塞进同一个 micro-batch，但这一步的时长由 prefill 决定

### 4.1 Orca 的想法：既然要读一遍权重，不如把 prefill 和 decode 一起算

第三种排法（[【跳转到 07:16】](https://www.youtube.com/watch?v=S8rq3pYboZY&t=436)）是**混合批（mixed batching）**，最早出现在 Orca 这个系统里。它的想法很自然：既然 prefill 和 decode 都要把模型权重从显存搬到计算单元，那**把两者的计算融合（fuse）成一步**，不就既做了 prefill、又没浪费 decode 的那次权重读取吗？

时间线上，这一步被画成 $C_p + A_d, B_d$ 合成的一块——比纯 decode 的 $A_d, B_d$ 块长得多，但比「先整块做 $C_p$、再整块做 $A_d, B_d$」短。

![三种排法的对照：prefill 优先（上）、混合批（中，把 C 的 prefill 与 A、B 的 decode 融合成一步）、decode 优先（下）](assets/三种调度策略的取舍/00450.webp)

### 4.2 为什么「融合」不等于「免费」：micro-batch 的延迟由其中最重的那件事决定

问题在于：**这一步的时长不是两者的平均值，而是两者的和（甚至更接近其中较大的那个）**。把一次完整的 prefill 混进 decode batch，这一步就从「decode 的 10 ms」变成「prefill 的几百毫秒」，只不过现在它是**和 decode 一起**发生的。

先用 vLLM 的时间线做基线（[【跳转到 08:20】](https://www.youtube.com/watch?v=S8rq3pYboZY&t=500)）：$A_d$ 这一步耗时 8 ms，落在 10 ms 的 SLO 之内，看起来一切正常；紧接着 $B_p$ 整块开始跑，A 的下一个 token 必须等它算完。**问题不在于 prefill 慢，而在于 prefill 和 decode 被排进了同一条串行的时间线。**

![vLLM 的基线时间线：A 的 decode 一步 8 ms（SLO 10 ms 内），但下一步要等 B 的整块 prefill 跑完](assets/三种调度策略的取舍/00500.webp)

讲者用一张对照图把三种排法的 ITL 摆在一起（[【跳转到 08:06】](https://www.youtube.com/watch?v=S8rq3pYboZY&t=486)）。设定 decode 延迟 SLO = 10 ms：

- **vLLM（prefill 优先）**：$A_d$ 这一步 8 ms，落在 SLO 内；紧接着 $B_p$ 整块跑，$A$ 的下一步要等到 prefill 结束——图上标注这一步的延迟是 **24 ms**，SLO 直接破。
- **Orca（混合批）**：$B_p + A_d$ 融合成一步，**这一步的延迟仍然主要由 $B_p$ 决定**，所以 SLO 一样破。

![同一场景下的三种排法：vLLM 的 A 在 8 ms 后遇到 24 ms 的尖峰（SLO 10 ms 被击穿）；Orca 的融合步由 prefill 主导，同样破 SLO](assets/三种调度策略的取舍/00520.webp)

这张图是整支视频的转折点。它说明：**只要 prefill 是「整块」的，无论你怎么把它和 decode 排在一起，那一步的延迟都会被 prefill 的长度绑架。** 混合批改善的是「权重读取被浪费」这件事（吞吐），改善不了「这一步要等 prefill 算完」这件事（延迟）。

讲者由此引出全篇的核心洞察（[【跳转到 08:31】](https://www.youtube.com/watch?v=S8rq3pYboZY&t=511)）：**只要批得足够小心，prefill 的计算可以以「边际成本」完成**。这句话的关键词是「足够小心」——不是把 prefill 整块塞进去，而是**控制塞进去的量**。这就是分块预填充的出发点（机制细节见 3.2.2，本节不再展开）。

![核心洞察：prefill 的计算可以在「精心批处理」的前提下以边际成本完成](assets/三种调度策略的取舍/00536.webp)

---

## 五、三种排法落在同一张取舍图上，谁也出不了这个三角

把前面三种排法放到「吞吐（纵轴）vs decode 延迟（横轴）」的平面上（[【跳转到 06:51】](https://www.youtube.com/watch?v=S8rq3pYboZY&t=411)），位置非常清楚：

| 策略 | 代表系统 | 吞吐 | decode 延迟（ITL / TPOT） | TTFT |
| --- | --- | --- | --- | --- |
| decode 优先 | FasterTransformer | 很低 | 最好（一条平线） | 最差（等别人生成完） |
| 混合批 + 迭代级调度 | Orca | 中高 | 中等（被 prefill 长度绑架） | 中等 |
| prefill 优先 | vLLM | 最高 | 最差（锯齿） | 较好（prefill 不排队） |

图上的箭头也标出了演进路径：Orca 靠 **iteration-level batching（迭代级调度）** 从 FasterTransformer 的位置往右上走了一步；vLLM 再靠 **PagedAttention** 往右上走了一步。**每一步都在用 decode 延迟换吞吐**——横轴（decode 延迟）一路变差，纵轴（吞吐）一路变好。

讲者给这张图配的结论是加粗的：**现有的批处理策略构成一个残酷的延迟-吞吐取舍（a harsh latency-throughput tradeoff）**。

> 补充：这里要区分清楚「策略」和「机制」两个层次。iteration-level batching 和 PagedAttention 是**机制**（它们让「每步重排 batch」和「按块管理 KV cache」成为可能），prefill 优先 / decode 优先 / 混合批是**策略**（在机制之上决定这一步先算谁）。同一个机制可以配不同的策略，换策略不改机制。本节讨论的全部是策略层。

---

## 六、把候选策略列成一张清单

到这里可以成体系地列出所有候选策略，以及它们各自的取舍。这张表是本节的核心产出：

| 编号 | 策略 | 这一步怎么分 | TTFT | TPOT / ITL | 吞吐 | 主要代价 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | **prefill 优先**（vLLM V0） | 先塞 prefill，剩余预算给 decode | 较好 | 最差，锯齿 | 最高 | 存量请求被反复打断 |
| 2 | **decode 优先**（FasterTransformer） | 先做 decode，空闲才做 prefill | 最差 | 最好，平线 | 最低 | waiting 队列可能饿死 |
| 3 | **混合批 / 分预算**（Orca 起） | 每步给 prefill 和 decode 各分一部分预算 | 中等 | 中等 | 中高 | 这一步仍由 prefill 长度主导，除非限尺寸 |
| 4 | **分块预填充**（Sarathi-Serve 起） | 把长 prefill 切成小块摊到多个 step | 变长（prompt 要跨多步才读完） | 接近平线 | 高 | 实现复杂；TTFT 随块数线性变长 |
| 5 | **PD 分离** | 物理上把 prefill 和 decode 放到不同节点 | 可优化 | 可优化 | 取决于资源配比 | 需要跨节点传 KV cache |

几点说明：

- 第 1、2、3 项是**同一个 batch 内的三种排法**，区别只在「这一步的 token 预算怎么分」。第 1 项给 prefill 绝对优先，第 2 项给 decode 绝对优先，第 3 项按比例分。
- 第 4 项不是「换一种排法」，而是**改掉「prefill 必须整块跑」这个前提**——所以它能同时拿到接近平线的 ITL 和高吞吐。它的代价是 TTFT：一条 8k 的 prompt 如果被切成 8 块、每步只做 1k，那它的首 token 要等到第 8 步才出现。**块切得越细，ITL 越平、TTFT 越长**，这是一个新的、可调的取舍旋钮。机制细节与块大小的确定方法见 3.2.2。
- 第 5 项是**架构层**的解法，把问题从「同一个 batch 里怎么排」变成「根本不让它们共享一个 batch」。它归第 10 章，本节只点到。
- 混合批的工程实现（怎么在单次迭代里把 prefill 块和存量 decode token 打包同算）见 3.2.3，本节只给思路。

---

## 七、怎么判断自己中招了

讲者没有给运维清单（那是 2.2.3 的内容），但把因果链讲清楚之后，判断方法其实是自明的。以下三条是从上面的机制直接推出来的（**补充**，非讲者原话）：

1. **看 ITL 的时间序列，不要看均值。** 把每个请求的相邻 token 间隔按时间画出来。正常的 decode 应该是一条平线；如果出现「平—尖—平—尖」的锯齿，而且尖峰高度和某条 prompt 的长度正相关，那就是 prefill 抢占。
2. **看「prefill token 数 / 总 token 数」这个比例随时间的波动。** 这个比例平稳时，ITL 也平稳；比例突然冲高（比如某几秒里 prefill token 占了 90%），对应的那几步就是尖峰。它比看延迟更早暴露问题——因为它是**原因**，延迟是**结果**。
3. **看调度日志里每一步的构成。** vLLM 这类引擎会把每一步的 prefill token 数和 decode 请求数列出来。如果发现某些步的 prefill token 数突然接近 `max_num_batched_tokens` 上限，而那些步恰好对应 ITL 尖峰，因果就确认了。

反过来，如果 ITL 锯齿和 prefill 比例**没有**相关性，那问题不在调度策略，要往别处找（比如 2.2.3 里列的其他成因）。

---

## 八、一个反直觉的结论：prefill 优先并不等于 TTFT 最优

直觉上，「prefill 优先」这个名字听起来就该让 TTFT 最好——毕竟新请求的 prefill 被排到了最前面。但把时间线拉长看，这个结论是错的（**补充**，由讲者的时间线模型直接推出）：

- **长 prompt 连续到达时，后来的短 prompt 也要排队。** 假设队列里已经有 5 条 8k 的 prompt 等着 prefill，第 6 条只有 50 个 token。在 prefill 优先下，这条短 prompt 要等前面 5 条各 300 ms 的 prefill 全部做完，**TTFT 约 1.5 秒**；而如果调度器能按「先做便宜的」来排，它 10 ms 就能出首 token。prefill 优先保证的是「prefill 不排队」，不是「TTFT 最短」。
- **反复打断 decode 会让已连接的会话体验崩塌。** 一个已经聊了 20 轮的用户，他的会话在每一轮都要和「刚刚进来的那条长 prompt」竞争。prefill 优先下，他每一轮都可能被冻住几百毫秒。而 TTFT 只在这个会话的**第一轮**发生一次。用一次性的 TTFT 收益去换持续性的 ITL 损失，在长会话场景里是亏的。

讲者用现场演示把这一点讲得很直白（[【跳转到 12:05】](https://www.youtube.com/watch?v=S8rq3pYboZY&t=725)）：同样的模型、同样的负载、同样的背景流量，左边 vLLM 频繁 stall，右边 Sarathi-Serve 流畅得像没有背景负载，而且**右边反而更早完成**。也就是说，在这个场景里，prefill 优先不但没有换来更好的体验，连「更快做完」都没做到。

---

## 小结

- **卡顿的根因是调度策略，不是硬件。** 同一套模型、同一批 GPU，加负载就 stall，因为调度器每一步都在决定「先算 prefill 还是先算 decode」。
- **时间线上只有两种尺寸的工作。** prefill 一次跑完整段 prompt（几十到几百毫秒），decode 一次只出一个 token（几毫秒）。把它们放进同一个 batch，这一步的时长就被大的那个绑架。
- **prefill 优先（vLLM）把成本转移给存量请求。** 新请求的 prefill 插到队首，正在 decode 的所有请求一起冻住；那一步的 ITL 可以是平时的 31 倍（10 ms → 310 ms）。
- **实测倍数随 batch 变大而变小，但绝对尖峰不变。** Mistral 7B / A100 上 20.3x（batch 1）、7.8x（batch 32）、5.1x（batch 64）——开大 batch 只能稀释倍率。
- **decode 优先（FasterTransformer）把成本转移给新请求。** ITL 完美平线，代价是 batch size 掉到 1、吞吐崩、TTFT 由别人的生成长度决定、waiting 队列可能饿死。
- **混合批（Orca）改善吞吐，改善不了延迟。** micro-batch 的时长仍由其中的 prefill 主导，SLO 一样破。
- **三种排法构成一个残酷的延迟-吞吐三角。** 想跳出去，必须改前提——把 prefill 切块（3.2.2）、把两者物理分开（第 10 章）。
- **prefill 优先 ≠ TTFT 最优。** 长 prompt 连续到达时，短 prompt 也要排队；反复打断 decode 更让长会话体验崩塌。

## 关键术语速查

| 术语 | 一句话解释 |
| --- | --- |
| prefill | 把整段 prompt 的 token 一次性送进模型做前向，产出首 token 和 KV cache；计算密集、并行度高 |
| decode | 逐 token 生成阶段，每步只算一个 token；访存密集、GPU 利用率低 |
| ITL / TBT | Inter-Token Latency / Time Between Tokens，相邻两个输出 token 之间的间隔 |
| TPOT | Time Per Output Token，输出 token 的平均生成时间；是比值型指标，对尖峰不敏感 |
| TTFT | Time To First Token，从请求发出到首 token 出现的时间，主要由排队 + prefill 决定 |
| stall（停顿） | 正在 decode 的请求因为同批有 prefill 在跑而拿不到下一个 token，表现为输出卡住 |
| prefill 优先 | 每个调度步先把 waiting 队列里的 prefill 塞进去，剩余预算才给 decode；vLLM 的做法 |
| decode 优先 | 先把存量请求的 decode 跑完，系统空闲时才做 prefill；FasterTransformer 的做法 |
| 混合批（mixed batching） | 把 prefill 和 decode 的计算融合进同一个 micro-batch，共享一次权重读取；Orca 的做法 |
| 分块预填充（chunked prefill） | 把长 prefill 切成小块，摊到多个 step 上做，使每步延迟接近纯 decode；Sarathi-Serve 的做法 |
| 算术强度（arithmetic intensity） | 每从显存搬运一字节数据所完成的浮点运算次数；高则计算受限，低则访存受限 |
| PD 分离 | Prefill-Decode Disaggregation，把两个阶段放到不同节点/不同实例上分别服务 |