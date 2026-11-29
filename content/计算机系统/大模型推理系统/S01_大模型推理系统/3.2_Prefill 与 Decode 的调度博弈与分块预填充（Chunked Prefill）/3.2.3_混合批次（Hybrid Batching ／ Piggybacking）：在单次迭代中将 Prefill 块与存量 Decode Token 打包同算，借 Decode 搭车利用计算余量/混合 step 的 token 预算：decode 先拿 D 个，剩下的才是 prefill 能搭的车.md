# 混合 step 的 token 预算：decode 先拿 D 个，剩下的才是 prefill 能搭的车

> 视频来源：[Why Fast LLMs Feel Slow: Inside the vLLM Scheduler](https://www.youtube.com/watch?v=wHgq5o7XNz0)（YouTube · Tim Lin）｜时长约 10 分 01 秒
> 简要导读：一支用动画时间线讲 vLLM 调度器的视频，全程只回答一个问题——**「这一步该让多少 prompt 工作，和已经在输出的答案一起跑？」** 它把 token 预算当成一本账来算：先扣掉 decode 要的那几个，剩下的才轮到 prefill 的 chunk；然后用 vLLM 0.30.0 源码里 `schedule()` 的一次真实推演（`1 + 1 + 6 = 8`）把账做实。本文只取**预算分配与观测**这条线：混合批的输入构成、$T-D$ 怎么分、与「chunk 单独占一步」的区别、以及为什么 token 预算不是秒表。piggybacking 的机制原理见本小节第一篇《Piggybacking：让 prefill 块搭 decode 的权重便车》；chunk 大小怎么选、tile quantization 见 3.2.2；prefill 优先为什么会吃光预算见 3.2.1。
> 视频自己反复声明：这些是**机制示意，不是实测加速比**；时间线上的高度是 token 数、宽度是时间，两者不可互换。

## 本讲要解决的核心问题（SCQA）

**背景**：连续批处理让调度器在每个迭代边界上重新决定「这一步有谁」。答完的请求出队，等着的请求补位。到这一步，批的成员可以变了。

**冲突**：成员能变，不等于每个迭代都一样长。一条长 prompt 的 prefill 是「一大坨活」，而正在输出的那些请求每步只要 1 个 token。把整坨 prefill 塞进同一个混合批，那一步就会变长，**两条正在输出的流会同时感到一次明显的卡顿**。

**疑问**：那这一步到底该塞多少 prompt 工作进去？塞少了新请求的首 token 迟迟不来，塞多了老请求的 token 间隔被拉长。有没有一个可计算的分配规则？

**回答（中心思想）**：**有一个，而且它就是一本 token 账。** 设每个 step 的总 token 预算为 $T$，正在 decode 的请求数为 $D$（每条要 1 个 token），那么这一步 prefill 能拿到的就是 $T - D$；如果 $T - D$ 太小，这一步就干脆不搭车、纯 decode。$T$ 同时是两个指标的旋钮：**$T$ 越大，prefill 推进越快、TTFT 越低，但 step 越长、ITL 越差**。而这本账有个前提必须记住——**token 预算限制的是「排进去多少工作」，不是「这一步会花多少毫秒」**。

---

## 一、先分清两个时钟：TTFT 与 ITL

视频开场就把两个体验拆成两个时钟（[【跳转到 00:00】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=0)）：

- **TTFT（time to first token，首 token 时间）**：从请求到达开始，到它的第一个输出 token 可用为止。这一段主要由 **prefill** 决定——模型得先把整条 prompt 读完。
- **ITL（inter-token latency，token 间延迟）**：同一条回答里，相邻两个输出 token 之间的间隔。这一段由 **decode** 决定——每一步处理这条流最近采样出的那个 token，产出一个新的分布。

「有时候你等第一个字等很久，有时候回答开头很快、后面一直卡」——这是两种不同的坏体验，对应两个不同的时钟。**混合批次的全部取舍，都发生在让哪个时钟变差上。**

![一条流在 decode：最近采样的 token 进，下一个 token 出；每一步都要走一遍完整的模型](assets/混合%20step%20的%20token%20预算：decode%20先拿%20D%20个，剩下的才是%20prefill%20能搭的车/00075.webp)

### 1.1 一个迭代里可以装好几个请求的工作

视频给的时间线画法是（[【跳转到 01:15】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=75)）：横轴是时间，**每一段彩色带的高度是这一步排进去的 token 工作量**；输出泳道上的实心点表示「这一步产出了一个 token」，空心标记表示「只推进了进度、还没产出 token」。

这里有一句必须记住的话：

> 一个 decode token 和一个 prompt token 都只是**记账单位**，它们并不承诺相同的执行时间。

这句话是后面所有讨论的地基。账是按 token 记的，但时间不是按 token 线性走的——同样 1 个 token，prefill 的 1 个 token 和 decode 的 1 个 token 在 GPU 上完全不是一回事。

![工作量对比：3 个 prompt token、18 个 prompt token、1 个 decode token，高度差就是「这一步有多重」](assets/混合%20step%20的%20token%20预算：decode%20先拿%20D%20个，剩下的才是%20prefill%20能搭的车/00175.webp)

### 1.2 连续批处理只解决「谁在里面」，不解决「这一步多长」

视频特意把两件事分开（[【跳转到 01:40】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=100)）：

- 连续批处理（continuous batching）给的是**在迭代边界上重新选择成员的机会**；
- 它**不会**伸进一个正在执行的 GPU 迭代里，把工作换掉一半。

调度决策只发生在边界上。请求 E 在 A、B 正在计算时到达，它必须等到下一个边界才可能被排进去（[【跳转到 02:05】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=125)）。

![调度边界：请求 E 在 A、B 计算期间到达，只能在边界处被调度器选中](assets/混合%20step%20的%20token%20预算：decode%20先拿%20D%20个，剩下的才是%20prefill%20能搭的车/00150.webp)

**所以「这一步多长」不取决于成员能不能变，而取决于这一步排了多少 token 进去。** 这就把问题从「调度策略」推到了「预算分配」。

---

## 二、混合 step 的输入构成：$D$ 个 decode token + 一个 prefill chunk

### 2.1 一个 step 里到底装了什么

把视频的时间线翻译成张量，一个混合 step 的输入是两段首尾相接（[【跳转到 02:30】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=150)）：

$$
\text{step 输入} = \underbrace{\{t_1, t_2, \dots, t_D\}}_{\text{每条正在 decode 的请求各 1 个 token}} \;\Vert\; \underbrace{\{p_1, \dots, p_c\}}_{\text{某条 prefill 请求的一个 chunk}}
$$

拼成一条长度为 $D + c$ 的序列，形状 $[(D+c), H]$。走 Linear 时它是一条大矩阵（逐 token 独立，不需要知道 token 属于谁）；走 attention 时按 `cu_seqlens` 切回 $D+1$ 段，各算各的（张量布局见 3.1.3，本文不重复）。

**这个构成就是 piggybacking 的准确含义**：不是「这一步做 prefill」也不是「这一步做 decode」，而是**同一个 step 里同时做两件事**。prefill 的 chunk 和存量 decode 的 token 一起被算掉。

### 2.2 两种极端排法，两种坏体验

视频用同一条 18 token 的 prompt 演示了两种排法（[【跳转到 02:55】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=175)）。

**排法一：整条 prefill 塞进一个混合批。** 那一步会明显变长，两条正在输出的流（A、B）在那一刻同时出现一个更宽的 token 间隔。

![排法一：整条 prefill（18 token）塞进一个 step，A、B 的 token 间隔被拉宽](assets/混合%20step%20的%20token%20预算：decode%20先拿%20D%20个，剩下的才是%20prefill%20能搭的车/00200.webp)

**排法二：把 prefill 切成 6 token 一块，跨多个迭代推进。** 同一个 prompt 分 3 块走完，A、B 每一步都能继续前进，卡顿被摊薄成 3 个小凸起。

![排法二：同一个 prompt 切成 3 个 6-token 的 chunk，A、B 每一步都在前进，间隔被摊平](assets/混合%20step%20的%20token%20预算：decode%20先拿%20D%20个，剩下的才是%20prefill%20能搭的车/00225.webp)

代价也很清楚：新请求 C 的**首 token 时间变长了**——它要等 3 个 chunk 全部走完才能采样第一个 token。视频把这句话说得很干脆（[【跳转到 03:20】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=200)）：

> 更短的 prefill chunk 能给已有流留出更小的间隙，但新请求可能要等更久才能拿到第一个 token。这就是那个取舍：**首 token 时间 vs token 间时间**。

---

## 三、预算怎么分：$T$、$D$、$T-D$

### 3.1 三个符号，一条算术

把上面的排法二写成可执行的规则：

| 符号 | 含义 |
| --- | --- |
| $T$ | 每个 step 允许排入的 token 总数（token budget） |
| $D$ | 这一步必须服务的 decode token 数，约等于当前 running 的请求数（每条 1 个） |
| $T - D$ | 这一步留给 prefill 的额度，也就是**允许 piggyback 的 prefill token 上限** |

分配顺序是固定的：**decode 先拿**，因为 decode 的 1 个 token 是「这条流能不能继续输出」的必要条件，漏掉一个就是一次可见的卡顿；**prefill 拿剩下的**，因为它晚一步只是 TTFT 稍长。

如果 $T - D$ 太小（比如 $T = 2048$、$D = 2040$，只剩 8 个位置），那么这一步就**不搭车、纯 decode**。硬塞一个 8 token 的 chunk 进去，换来的 prefill 推进量微不足道，却要多一次 attention 切分和一次 kernel 启动。

> **补充**：这就是「chunk 大小」与「每步 piggyback 上限」是同一个量的原因。chunk 不是独立设定的常量，而是**每步算出来的余量**；只有当余量足够大时才切一块出去。Sarathi-Serve 的 stall-free 调度、vLLM V1 的统一 token 预算，都是这条算术的不同写法（机制细节见 3.2.2）。

### 3.2 一次真实的推演：$1 + 1 + 6 = 8$

视频接着打开 vLLM 0.30.0 的 `vllm/v1/core/sched/scheduler.py`，用一个简化版的同步源码追踪把账做实（[【跳转到 05:00】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=300)）。前提条件：显存充足、忽略投机 token 与远程缓存。

调度器**先遍历 running 队列**，从每个请求的 token 进度推出它想要多少工作，再套上限（[【跳转到 05:25】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=325)）。这一步的两个 token 上限都设成 8，长预填充阈值设成 6。

| 请求 | 状态 | `computed` / `known` | 这一步要多少 | 扣完剩多少预算 |
| --- | --- | --- | --- | --- |
| A | decoding | 40 / 41 | 1 | 7 |
| B | decoding | 28 / 29 | 1 | 6 |
| C | prefill（只算了一部分） | 6 / 18 | 想要 12，但这一步只排 6 | 0 |
| D | waiting | 0 / 5 | — | 预算已耗尽，拿不到工作 |

![预算账本：A 要 1 个剩 7，B 要 1 个剩 6，C 排 6 个把预算吃光，waiting 的 D 这一步拿不到任何工作](assets/混合%20step%20的%20token%20预算：decode%20先拿%20D%20个，剩下的才是%20prefill%20能搭的车/00325.webp)

合计 $1 + 1 + 6 = 8$，正好等于 $T$。于是 D 被挡在门外——「预算为 0，D 等着」（[【跳转到 05:50】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=350)）。

![同一个 step 的结算：1 + 1 + 6 = 8，budget 归零，waiting 准入关闭](assets/混合%20step%20的%20token%20预算：decode%20先拿%20D%20个，剩下的才是%20prefill%20能搭的车/00375.webp)

注意 C 的 6 是怎么来的：它还剩 12 个 prompt token，但「长预填充阈值是 6」把它这一步的推进量卡在 6。**这个阈值就是每步 piggyback 上限的第二种写法**——一个针对单条请求的硬帽子，防止某一条长 prompt 独占整步余量。本例里余量恰好也是 6，两个约束同时生效，看不出谁在起作用；但只要 $T - D$ 大于 6，这个阈值就会单独把 C 按住。

### 3.3 账本记的是「预期进度」，不是「已完成」

视频在这里给了一个容易被忽略的提醒（[【跳转到 06:15】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=375)）：调度器在**执行之前**就把 token 进度记上了，这份记录**不是** GPU 已经算完的证明。

执行成功后，A、B 各拿到 1 个新 token；C 的 prompt 进度从 6 确认推进到 12，但**还没有产出回答 token**。下一个迭代再按同样的 $1 + 1 + 6$ 排一次，C 的 prompt 才算走完，那时它的第一个回答 token 才可用。

这里还藏着一个概念澄清（[【跳转到 04:35】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=275)）：

> **running 不等于 decoding，prefill 也不总是在 waiting。**

C 在 running 队列里，但它在做 prefill。所以「running 里有几条」不能直接当成 $D$——$D$ 是「这一步要 1 个 token 的那些请求」的数量，不是 running 队列的长度。把两者混为一谈，$T - D$ 就会算错。

---

## 四、与「chunk 单独占一步」的区别：同一个 chunk，落在哪种 step 上

这是最容易被混为一谈的地方，值得单独讲透。

**分块预填充（chunked prefill）本身只说了「把长 prompt 切片」，没说切片之后塞进哪种 step。** 同一个 chunk 机制，落在不同的 step 上，效果完全不同：

| | 纯 chunked prefill（chunk 单独占一步） | Piggybacking（chunk 塞进 decode 的 step） |
| --- | --- | --- |
| 这一步里有谁 | 只有 prefill 的 chunk | $D$ 条 decode 各 1 个 token + 一个 chunk |
| decode 有没有停 | **停了**，等这一步走完 | **没停**，每步都前进 |
| 谁受益 | 显存峰值下降、单步变短 | 老请求的 ITL 平滑 |
| 谁受损 | 老请求的 ITL（这一步是纯 prefill，没有它们的 token） | 新请求的 TTFT（chunk 被摊到更多步） |
| 预算怎么用 | $T$ 全给 prefill | 先扣 $D$，剩 $T-D$ 给 prefill |

**判据只有一条：这一步里有没有 decode 的 token。** 有，就是搭车；没有，就是纯 prefill 步。

按 3.1 的算术，什么时候会退化成纯 prefill 步？两种情况：① $D = 0$（没有正在输出的请求，比如冷启动或全部答完）；② 调度器把 prefill 排在 decode 之前、把预算先给 prefill（这正是 3.2.1 讲的「prefill 优先」）。**同一个 chunk 机制，配上不同的预算分配顺序，就是两种完全不同的系统行为。**

---

## 五、预算不是秒表：$T$ 与毫秒之间没有换算系数

视频在最后一段把最容易犯的错点出来（[【跳转到 08:01】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=481)）：

> token 预算限制的是**排进去多少工作**，它不预留固定的毫秒数。

即使两个配置的 token 预算完全相同，迭代时长也可能不同。原因是这一步的耗时还取决于：

- 每条请求携带的历史上下文有多长（KV 越长，attention 越慢）；
- 批的构成（1 个 2000-token 的 chunk 和 2000 个 1-token 的 decode，token 数一样，时间完全不一样）；
- kernel 实现与硬件。

所以「把 $T$ 从 2048 调到 4096，ITL 会涨多少」这个问题**没有解析答案，只能测**。视频给的建议是：改一个调度上限，同时观察两个时钟，然后检查是不是**别的约束**先成了瓶颈。

### 5.1 另一个约束：显存

token 预算只是约束之一（[【跳转到 07:16】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=436)）：排进去的工作还需要为它的 attention 状态分配显存。如果 cache manager 分配不出空间，**光有 token 预算也跑不起来**——调度器可能要先抢占某个请求、把显存腾出来，再把它放回 waiting 队列等重算或恢复。

视频特意强调：这是**另一套机制**，不要把它想象成「打断一个正在跑的 GPU kernel」。两套约束分开看，才能解释「为什么调大一个上限没有改善延迟」——因为瓶颈根本不在那个上限上。

> 抢占与显存过载属于 3.3.x 的内容，本文只点到「它是另一条约束」。

### 5.2 chunk 大小没有最优值，只有可测的取舍

- chunk 更小：已有流感受到的间隙更小，但新 prompt 被摊到更多迭代上，TTFT 更长；
- chunk 更大：prompt 更快走完，但和 decode 共享的那一步更长，ITL 更差。

视频明确说这两句话**都不是通用的延迟保证**：上下文长度、到达模式、并发度、kernel、硬件都会改变结果。所以 chunk 大小只能在自己的流量上测出来。

![两种排法并排：整条 prefill 让 A、B 出现一次宽间隔；分块后 TTFT 被拉长，但间隔被摊平](assets/混合%20step%20的%20token%20预算：decode%20先拿%20D%20个，剩下的才是%20prefill%20能搭的车/00500.webp)

---

## 六、怎么观测：看分布，不看均值

视频最后给了一份很具体的观测清单（[【跳转到 08:45】](https://www.youtube.com/watch?v=wHgq5o7XNz0&t=525)），可以直接抄进监控：

| 看什么 | 为什么 |
| --- | --- |
| **回答内部 token 间隔的分布**（不是平均生成速率） | 均值会把一次 1 秒的卡顿摊平到看不见；用户感知到的是那个尖峰 |
| **TTFT 分布** | 混合批的代价主要记在新请求的账上，只看老流会漏掉 |
| **端到端请求延迟** | 两个时钟都变好、端到端变差的情况是存在的 |
| **吞吐** | 预算是吞吐与延迟之间的杠杆，不看吞吐就无法判断这个杠杆值不值 |
| **是否满足延迟目标（SLO）** | 平均值达标不等于 SLO 达标 |
| **每步的 prefill token 数 / decode token 数** | 这就是 $c$ 与 $D$ 的实测值，直接反映预算分配是否如你所愿 |
| **每步时长分布** | 与 token 数对照，才能看出「token 预算不是秒表」这句话在你这台机器上偏了多少 |

还有两条方法上的提醒：

1. **用有代表性的流量测**，特别要包含那些「会被漂亮的平均值藏起来的长 prompt」；
2. **一次只改一个调度上限**，同时观察两个时钟，并确认瓶颈有没有从 token 预算转移到显存压力或别的约束。

> **补充**：vLLM 会在指标里暴露每步的 prefill / decode token 数，把它们与 step 时长画在同一张时间轴上，就能直接看出「哪一步搭了车、搭了多少、代价多大」。这是判断 piggybacking 是否按预期工作的最短路径。

---

## 小结

- 两个时钟：**TTFT** 由 prefill 决定，**ITL** 由 decode 决定。混合批的取舍就是让哪个时钟变差。
- 一个混合 step 的输入是 $D$ 个 decode token（每条正在输出的请求各 1 个）加一个 $c$ 个 token 的 prefill chunk，拼成 $[(D+c), H]$ 一条序列，attention 按 `cu_seqlens` 切回 $D+1$ 段。
- 预算分配是固定顺序：**decode 先拿 $D$，prefill 拿 $T - D$**；$T - D$ 太小就不搭车、纯 decode。
- 一次真实推演：$T = 8$、$D = 2$、C 的 chunk 被长预填充阈值卡在 6，于是 $1 + 1 + 6 = 8$，waiting 的 D 这一步拿不到工作。
- **running 不等于 decoding**：C 在 running 里却在做 prefill，$D$ 只能数「这一步要 1 个 token 的请求」。
- **纯 chunked prefill 与 piggybacking 的区别只有一条**：这一步里有没有 decode 的 token。有就是搭车，没有就是纯 prefill 步——同一个 chunk 机制，配上不同的预算分配顺序，就是两种系统。
- **token 预算不是秒表**：它限制排入的工作量，不预留毫秒；同样的预算可以产出完全不同的迭代时长，只能测。
- 显存是另一条独立约束，抢占是另一套机制；调大一个上限没效果，往往是因为另一个约束先绑住了。
- 观测要看**分布**：回答内间隔的分布、TTFT 分布、端到端延迟、吞吐、SLO 达成率，以及每步的 prefill/decode token 数与 step 时长。

## 关键术语速查

| 术语 | 一句话解释 |
| --- | --- |
| TTFT | 首 token 时间，从请求到达到第一个输出 token 可用，主要由 prefill 决定 |
| ITL / TBT | token 间延迟，同一条回答里相邻输出 token 的间隔，由 decode 决定 |
| token budget（$T$） | 每个 step 允许排入的 token 总数，是 TTFT 与 ITL 之间的杠杆 |
| $D$ | 这一步必须服务的 decode token 数，约等于要各出 1 个 token 的请求数 |
| $T - D$ | 这一步留给 prefill 的额度，也就是允许 piggyback 的 prefill token 上限 |
| 长预填充阈值 | 针对单条请求的每步 prefill 上限，防止一条长 prompt 独占整步余量 |
| 调度边界 | 两个 GPU 迭代之间的决策点，成员只在这里变，不会打断正在跑的 kernel |
| `computed` / `known` | 已计算 token 数 / 已知 token 数，两者的差就是剩余 prefill 量 |
| 纯 prefill 步 | 这一步里没有 decode 的 token，老请求集体停摆 |
| 预算不是秒表 | token 数限制工作量，不决定毫秒数；时长还取决于上下文长度、批构成、kernel 与硬件 |