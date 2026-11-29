# 一个调度步的 token 预算，决定了长 prompt 能吃掉多少 decode 的时间

> 视频来源：[核心篇：vLLM 调度器模块](https://www.bilibili.com/video/BV18tB8BFE1L)（Bilibili · 先进编译实验室）｜时长约 19 分 08 秒
> 简要导读：一支**逐行读源码**的视频，把 vLLM 的 `Scheduler` 拆成「计算前的调度决策」和「计算后的结果解析」两段，重点讲清了三个东西：`waiting` / `running` 两个队列、每步的 `token_budget`、以及单个请求的 token 数是怎么被三重约束削减出来的。本文只取它的**策略层**：一个调度步的预算怎么分、长 prompt 为什么能把整步预算吃光、以及调度器为此专门设了哪道闸。分块预填充的机制见 3.2.2，混合批的实现见 3.2.3，抢占与显存过载见 3.3.x，本文只点到。视频里多模态请求那一段（约 11:28–13:13）与本节无关，略过。

## 本讲要解决的核心问题（SCQA）

**背景**：vLLM 的调度器是「整个推理引擎的核心控制中心」，贯穿推理流程的两个关键阶段——**计算前的调度决策**与**计算后的结果解析**。它不执行任何模型计算，只做一件事：把一批异构的输入请求，转换成一份结构化的、可直接执行的**计算计划**。

**冲突**：这份计划里有一个绕不开的取舍。每一步能算的 token 总数是有上限的（`max_num_scheduled_tokens`），而一条长 prompt 的 prefill 需要的 token 数可能远大于这个上限。**预算只有一份，prefill 多拿了，decode 就少拿**——而 decode 少拿的直接后果，就是所有正在输出的请求这一步拿不到新 token。

**疑问**：一个调度步的预算到底是怎么被分掉的？长 prompt 凭什么能把整步预算吃光？调度器有没有为这件事设闸？如果没有闸，会发生什么？

**回答（中心思想）**：**调度步的 token 预算是 TPOT 与 TTFT 之间唯一的物理杠杆**。在「prefill 优先」的排法下，一条长 prompt 会把整步预算吃满，那一步的时长就从 decode 的毫秒级变成 prefill 的几十到几百毫秒，正在 decode 的所有请求集体停摆，TPOT 出现尖峰。vLLM 后来的调度器为此专门加了一道闸——`long_prefill_token_threshold`，源码注释写得非常直白：**限制单次预填充的最大 token 数，防止长请求阻塞系统**。这句话就是本节讨论的那个问题在代码里的化石。

---

## 一、调度器的产出不是「请求列表」，而是一份带工作量的执行计划

### 1.1 输入一批请求，输出一份计划

视频从数据流的角度切入（[【跳转到 02:20】](https://www.bilibili.com/video/BV18tB8BFE1L/?t=140)）：调度器的输入是一批 `EngineCoreRequest` 对象，输出是一个 `SchedulerOutput` 对象。`EngineCoreRequest` 封装了一个已完成预处理的推理任务所需的全部信息——`request_id`、`prompt_token_ids`、`sampling_params`，多模态任务还会带 `pixel_values` 和 `mm_placeholders`。

![调度流程概览：输入一批 EngineCoreRequest，输出一份 SchedulerOutput 执行计划](assets/调度步的%20token%20预算/00150.webp)

关键在于输出的形态。`SchedulerOutput` **不是一份简单的请求列表**，而是「一份信息完备的执行蓝图」，它明确指示三件事：需要计算哪些请求、每个请求需要计算多少个 token、以及 KV 缓存块怎么分配。

![阶段一的目标是生成下一轮执行的请求列表，机制是维护 waiting / running 队列并以 Token 为单位做资源规划](assets/调度步的%20token%20预算/00060.webp)

### 1.2 计划里天然分成两类请求：要 prefill 的和要 decode 的

`SchedulerOutput` 按请求所处的计算阶段把它们分成两类（[【跳转到 03:20】](https://www.bilibili.com/video/BV18tB8BFE1L/?t=200)）：

- **`scheduled_new_reqs`**：首次被调度的请求，处于**预填充（prefill）**阶段，需要从零开始计算 prompt 部分的 KV 缓存。调度器会为它分配完整的物理块列表，并把 `num_computed_tokens` 标记为 0。
- **`scheduled_cached_reqs`**：运行中或抢占恢复的请求，处于**解码（decode）**阶段，已经有部分 KV 缓存。此时调度信息聚焦于**增量更新**——本次新生成的 token id、新 token 的物理块、以及更新后的总已计算 token 数。其中 `resumed_from_preemption` 标志位用来区分「正常解码」和「被抢占后恢复」。

此外还有三个全局字段（[【跳转到 04:04】](https://www.bilibili.com/video/BV18tB8BFE1L/?t=244)）：

- `num_scheduled_tokens`：字典，记录本轮**每个请求**需要计算多少 token；
- `total_scheduled_tokens`：本轮调度批次的**总计算量**，即前者中所有 token 数之和；
- `finished_req_ids`：本轮已完成的请求 id 集合，系统据此立即清理资源。

**这两个字段就是本节的主角。** `total_scheduled_tokens` 是「这一步有多重」，`num_scheduled_tokens` 是「这一步的重量怎么摊到各个请求上」。**TPOT 抖动，本质上是 `num_scheduled_tokens` 在某个请求上的取值从 1 突然变成了几千。**

---

## 二、两个队列决定了「先算谁」，三个约束决定了「能算多少」

### 2.1 waiting 与 running：一个双端队列，一个普通列表

调度器靠两个核心队列跟踪所有请求的生命周期（[【跳转到 04:34】](https://www.bilibili.com/video/BV18tB8BFE1L/?t=274)）：

- **`waiting` 队列**是一个**双端队列**（`deque`），存放所有「已提交但尚未开始计算」或「因资源不足被抢占」的请求。
- **`running` 队列**是一个普通列表（`list`），存放当前调度周期中被选中、将要或正在进行模型计算的请求。

`waiting` 之所以用双端队列，是因为它承载了两种完全相反的优先级语义：

- **新到达的请求从队尾加入**，遵循**先来先服务（FCFS）**；
- **被抢占的请求从队头插入**，确保它在下一轮调度中**最优先被考虑**，从而优化响应体验。

![waiting 是双端队列（新请求入队尾、被抢占请求入队头），running 是普通列表](assets/调度步的%20token%20预算/00276.webp)

### 2.2 每轮调度初始化三个辅助队列，然后分两个阶段跑

每轮调度开始时，调度器会初始化三个辅助队列来精确跟踪状态变化（[【跳转到 05:17】](https://www.bilibili.com/video/BV18tB8BFE1L/?t=317)）：

| 辅助队列 | 用途 |
| --- | --- |
| `scheduled_new_reqs` | 从 waiting 调度到 running 的**全新**请求 |
| `scheduled_resumed_reqs` | 从 waiting 调度到 running 的**曾被抢占**的请求 |
| `scheduled_running_reqs` | 上一轮就在 running、且本轮依然保留的请求 |

然后调度过程分成两个阶段（[【跳转到 05:35】](https://www.bilibili.com/video/BV18tB8BFE1L/?t=335)）：

- **阶段一：优先处理 running 队列。** 遍历 running 队列，检查每个请求能否继续执行；资源够就保留，不够就触发抢占。
- **阶段二：若无抢占，再处理 waiting 队列。** 从 waiting 队头开始，逐个检查资源是否足够、running 队列是否已满，满足条件就移入 running。

![两个阶段：先遍历 running 队列（含抢占），没有发生抢占才处理 waiting 队列](assets/调度步的%20token%20预算/00330.webp)

阶段一的动作是「遍历 running 队列，为每个请求尝试分配 KV 缓存块，成功则加入 `scheduled_running_reqs`」；失败则触发抢占，从 running 队列尾部逐个释放资源（[【跳转到 05:42】](https://www.bilibili.com/video/BV18tB8BFE1L/?t=342)）。

![阶段一：遍历 running 队列，资源够就保留，不够就从尾部逐个释放并置为 PREEMPTED](assets/调度步的%20token%20预算/00360.webp)

阶段二则是从 waiting 队头逐个处理，根据请求状态分入不同辅助队列：状态为 `WAITING` 的加入 `scheduled_new_reqs`，状态为 `PREEMPTED` 的加入 `scheduled_resumed_reqs`（[【跳转到 06:14】](https://www.bilibili.com/video/BV18tB8BFE1L/?t=374)）。

![阶段二：从 waiting 队头开始调度，按状态分入 scheduled_new_reqs 或 scheduled_resumed_reqs](assets/调度步的%20token%20预算/00420.webp)

> **补充（本节的关键对照）**：视频读的是 vLLM v0.9.0 的 `vllm/v1/core/sched/scheduler.py`，也就是 **V1 调度器**，它的顺序是「**先 running 后 waiting**」，即 decode 优先。而本节讨论的 **V0 调度器顺序正好相反**：每一步先尝试把 `waiting` 队列里的 prefill 请求塞进去（受 `max_num_batched_tokens` 约束），**只有剩下的预算才分给正在 decode 的请求**，没有 prefill 可做时才纯 decode。这就是「prefill 有绝对优先级」的具体含义。两个版本的差别只在**这两个阶段的先后顺序**，而顺序一换，TPOT 的表现就完全不同——这正是本节要讲的全部内容。

### 2.3 三个硬约束：所有微观决策的边界

在深入单个请求之前，视频先交代了调度器初始化时设定的三个核心约束（[【跳转到 07:22】](https://www.bilibili.com/video/BV18tB8BFE1L/?t=442)）。它们以 token 为粒度，为调度器的行为划定了硬性边界：

| 约束参数 | 含义 | 影响 |
| --- | --- | --- |
| `max_num_running_reqs` | running 队列最大容量 | 控制同时活跃的请求数量 |
| `max_num_scheduled_tokens` | 单轮调度 token 总数上限 | 控制单批次计算负载，影响 GPU 利用率与延迟 |
| `max_model_len` | 模型能处理的最大序列长度 | 确保请求总长度不超限 |

![三大核心约束：running 队列容量、单轮 token 总数上限、模型最大序列长度](assets/调度步的%20token%20预算/00446.webp)

讲者对 `max_num_scheduled_tokens` 的定性非常准：它「直接控制了单个批次的计算负载，**是影响 GPU 利用率和延迟的关键参数**」。这句话可以反过来读——**调大它，GPU 利用率上升、延迟变差；调小它，延迟变好、GPU 利用率下降**。它就是那个杠杆。

---

## 三、预算怎么被扣：`token_budget` 是一个每步重置的计数器

### 3.1 每轮开始，预算重置为上限

每轮调度启动时，调度器先初始化三样东西（[【跳转到 08:06】](https://www.bilibili.com/video/BV18tB8BFE1L/?t=486)）：

- **`token_budget`**：本轮可计算的 token 总预算，**初始值 = `max_num_scheduled_tokens`**；
- **`req_to_new_block_ids`**：字典，记录各请求本轮新分配的 KV 缓存块 id；
- **`num_scheduled_tokens`**：字典，记录各请求本轮被分配的 token 计算数量。

代码只有一行，但含义很重：

```python
token_budget = self.max_num_scheduled_tokens   # 初始化总预算
```

之后每处理一个请求，就把 `token_budget` 减去该请求的 `num_new_tokens`。**这是一个「先到先得、用完为止」的计数器**——谁先被调度，谁就先从这口锅里舀。于是「先算谁」这件事，直接决定了「谁能拿到预算」。

### 3.2 单个请求的 token 数：先算理论值，再被三重削减

处理一个请求时，调度器**首先计算它的理论 token 数**，然后依次用三道约束削减，才得到最终的 `num_new_tokens`（[【跳转到 09:00】](https://www.bilibili.com/video/BV18tB8BFE1L/?t=540)）：

1. **理论值** = `num_tokens_with_spec` 减去 `num_computed_tokens`。prefill 阶段这个值等于 **prompt 长度**，decode 阶段等于 **1**。
2. **削减约束（依次应用）**：
   - **长序列预填充约束（`long_prefill_token_threshold`）**：限制单次预填充的最大 token 数，**防止长 Prompt 阻塞系统**；
   - **全局 Token 预算约束（`token_budget`）**：不超过本轮剩余总额度；
   - **模型最大长度约束（`max_model_len`）**：确保总序列长度不超限。

![单请求 token 数的确定：理论值经 long_prefill_token_threshold、token_budget、max_model_len 三重削减](assets/调度步的%20token%20预算/00560.webp)

这三道约束的顺序很值得琢磨。**第一道闸专门拦长 prompt**，第二道闸保证不超预算，第三道闸保证不超模型长度。如果第一道闸不存在，那么一条 8k token 的 prompt 在 `token_budget` 面前的行为就是：**要么被整块放进这一步（吃掉全部预算），要么根本放不进去（在 waiting 里继续等）**。这就是「prefill 优先」策略下长 prompt 阻塞 decode 的机制根源。

---

## 四、为什么这一步会被长 prompt 吃掉：把预算、时间线和 TPOT 串起来

### 4.1 一步的时长由「这一步算了多少 token」决定

现在把三件事串起来：

- 调度器每步有一个固定的 token 预算 `max_num_scheduled_tokens`，比如 2048；
- 一条 8k token 的 prompt 如果被整块塞进某一步，它就**吃光了这一步的全部预算**；
- 这一步的计算量从「几十个 decode token」变成「8192 个 prefill token」，**这一步的时长也就从 decode 的几毫秒变成 prefill 的几十到几百毫秒**；
- 而这一步做完之前，**批里所有正在 decode 的请求都拿不到下一个 token**。

设 decode 单步 $T_{\text{decode}} = 10\ \text{ms}$、8k prefill 需要 $T_{\text{prefill}} = 300\ \text{ms}$，那一步的时长就是：

$$
T_{\text{step}} = T_{\text{decode}} + T_{\text{prefill}} = 10 + 300 = 310\ \text{ms}
$$

对正在 decode 的请求而言，它们的相邻 token 间隔（ITL）在这一步就是 310 ms，**是平时的 31 倍**。这就是 TPOT 锯齿的齿尖。

### 4.2 V0 与 V1 的差别，只是「谁先舀这口锅」

| | V0（prefill 优先） | V1（running 优先） |
| --- | --- | --- |
| 阶段顺序 | 先 waiting（prefill），再 running（decode） | 先 running（decode），再 waiting（prefill） |
| 长 prompt 到达时 | 整块吃掉预算，decode 全体停摆 | decode 先各拿 1 个 token，剩余预算才给 prefill |
| TPOT | 锯齿 | 接近平线 |
| TTFT | 较好（prefill 不排队） | 变差（prefill 只能拿剩余预算） |

**两个版本的差别不在「有没有 prefill」，而在「prefill 和 decode 谁先舀那口锅」。** V0 让 prefill 先舀，于是那一步的长度由最长的那条 prompt 决定；V1 让 decode 先舀，于是 decode 每步只占「请求数」个 token，剩下的才给 prefill——哪怕 prefill 只能做一点点，decode 也一步不落。

这就是为什么视频里 `long_prefill_token_threshold` 的注释会写「防止长 Prompt 阻塞系统」。**如果只靠阶段顺序（先 running 后 waiting），长 prompt 依然可能在一步里吃掉剩余的全部预算**，把这一步拉长。加一道「单次预填充最多算多少 token」的闸，才能把这一步的时长钉在可控范围内。这道闸的机制细节（切块怎么切、块大小怎么定、跨块注意力怎么保证等价）属于分块预填充，见 3.2.2，本节只讲它的策略含义：**它把「一步吃掉整条 prompt」改成「一步只吃一小口，剩下的摊到后面几步」**。

### 4.3 抖动的两个放大机制

**放大机制一：批内所有请求一起受害。** 被冻住的是**所有**正在 decode 的请求，不只是新来的那一个。上一步的 $A_d, B_d$ 全部停摆，而新来的 C 反而是受益者。也就是说，**prefill 优先把成本从新请求转移给了存量请求**。存量请求的用户看到的是：本来一字一字稳定流出的输出，突然卡住几百毫秒。

**放大机制二：锯齿的周期取决于到达率。** 每一次「长 prompt 到达」都会在 ITL 序列上打出一个尖峰。到达率越高，尖峰越密：低负载时尖峰之间有大段平段，P99 只被少数请求踩中；高负载时尖峰连成一片，P99 直接等于尖峰高度——而尖峰高度由**最长的那条 prompt** 决定。

**为什么「平均 TPOT 看起来还好」？** 因为尖峰被大量平段平均掉了。按 2.1.2 的口径，TPOT 是比值型指标，几段 310 ms 的尖峰插进几百段 10 ms 的平段里，均值只被抬高几个百分点；但 P99 会**精确地落在那几个尖峰上**。均值对尾部是稀释，分位数对尾部是放大。

---

## 五、资源不够时调度器会做什么：先申请，再抢占，最后记录

预算之外还有第二重约束：**KV 缓存块**。确定了 `num_new_tokens` 之后，调度器会尝试为它分配所需的 KV 缓存块（[【跳转到 09:39】](https://www.bilibili.com/video/BV18tB8BFE1L/?t=579)），流程是「**先申请，再抢占，最后记录**」：

1. 调用 `allocate_slots` 尝试分配。KV cache manager 有空闲块则成功。
2. 分配失败（返回 `None`）则触发**抢占**：从 **running 队列尾部**开始逐个释放请求占用的资源，把状态置为 `PREEMPTED`，并**插入 waiting 队列头部**（下一轮优先恢复）。
3. 如果一直释放到该请求自身仍无法满足资源，则判定该请求本轮无法调度。
4. 分配成功则记录本次分配的 token 数和块 id，**扣减 `token_budget`**，继续处理下一个请求。

![抢占流程：从 running 队列尾部释放资源，状态置为 PREEMPTED 后插入 waiting 队列头部](assets/调度步的%20token%20预算/00600.webp)

这里有一个对理解 TPOT 很重要的细节（[【跳转到 10:28】](https://www.bilibili.com/video/BV18tB8BFE1L/?t=628)）：**只有在处理 running 队列的整个过程中没有发生任何抢占，调度器才会继续处理 waiting 队列**。原因讲者说得很清楚——**一旦发生抢占，就表明系统资源已达瓶颈，没有能力再接纳新的请求**。

换句话说，**抢占是「这一步不再接纳新请求」的开关**。而抢占的代价是：被抢占的请求这一轮完全拿不到 token，它的 ITL 会出现一个**比 prefill 尖峰更长的空洞**——因为它的 KV 缓存被释放了，恢复时还要重新计算。抢占策略的细节（交换到 CPU 还是重算）属于 3.3.x，本节只点到。

---

## 六、怎么判断自己中招：看调度日志里的两个数

讲者没有给运维清单（那是 2.2.3 的内容），但从上面的机制可以直接推出三条判据（**补充**，非讲者原话）：

1. **看 `total_scheduled_tokens` 的时间序列。** 它应该是一条接近 `max_num_batched_tokens` 的平线。如果它出现「掉到很低 → 冲回上限」的锯齿，说明有请求在「进不来」和「一口气吃满」之间反复横跳。
2. **看单个请求的 `num_scheduled_tokens` 分布。** decode 请求正常应该是恒等于 1。如果某个 decode 请求某一轮突然是 0（被抢占或没轮到），或者某个新请求某一轮突然是 8192（整条 prompt 一次算完），那就找到了尖峰的来源。
3. **看 `num_scheduled_tokens` 里 prefill token 与 decode token 的比例随时间的波动。** 这个比例平稳时 ITL 也平稳；比例突然冲高（某几秒里 prefill token 占了 90%），对应的那几步就是尖峰。它比看延迟更早暴露问题——因为它是**原因**，延迟是**结果**。

反过来，如果 ITL 锯齿和 prefill 比例**没有**相关性，那问题不在调度策略，要往别处找（比如 2.2.3 里列的其他成因）。

---

## 七、一个反直觉的结论：把预算调大不一定让用户更爽

`max_num_scheduled_tokens` 这个参数最容易被误用。直觉是「调大它，一步算更多，吞吐更高，用户更快」。但从上面的机制看，**它同时是 TTFT 和 TPOT 的旋钮，而且方向相反**：

- **调大**：一条长 prompt 能在更少的步数里做完，TTFT 和吞吐都变好；但每一步都更重，正在 decode 的请求每一步都要多等，**TPOT 变差**。
- **调小**：每一步都更轻，TPOT 变好；但长 prompt 要跨更多步才做完，**TTFT 变差**，而且每步的固定开销（权重读取、kernel 启动）占比上升，**吞吐下降**。

所以「prefill 优先」这个名字容易骗人：**它保证的是「prefill 不排队」，不是「TTFT 最短」**。当长 prompt 连续到达时，后来的短 prompt 也要排在它们后面——一条 50 token 的短 prompt 可能要在 5 条 8k prompt 之后才拿到首 token。而 decode 被反复打断的代价是**持续性**的：一个已经聊了 20 轮的用户，每一轮都可能被冻住几百毫秒，而 TTFT 只在他的第一轮发生一次。**用一次性的 TTFT 收益去换持续性的 ITL 损失，在长会话场景里是亏的。**

---

## 小结

![本节小结：调度器的核心职责是闭环管理，关键机制是队列与抢占、Token 与块级资源精细化、以及每步完成检查](assets/调度步的%20token%20预算/01080.webp)

- **调度器的产出是一份执行计划，不是一个请求列表。** `SchedulerOutput` 里带着每个请求要算多少 token（`num_scheduled_tokens`）和本轮总量（`total_scheduled_tokens`）——TPOT 抖动就是这两个数在时间上的抖动。
- **两个队列定顺序，三个约束定容量。** `waiting`（双端，新请求入尾、被抢占入头）与 `running`（列表）决定先算谁；`max_num_running_reqs`、`max_num_scheduled_tokens`、`max_model_len` 决定能算多少。
- **`token_budget` 是一个每步重置、先到先得的计数器。** 初始值 = `max_num_scheduled_tokens`，每处理一个请求就扣一次。谁先被调度，谁就先从这口锅里舀。
- **单个请求的 token 数 = 理论值经三重削减。** 理论值在 prefill 阶段是 prompt 长度、在 decode 阶段是 1；三道闸依次是 `long_prefill_token_threshold`、`token_budget`、`max_model_len`。
- **V0 与 V1 的差别只在阶段顺序。** V0 先 waiting（prefill 优先）→ 长 prompt 整块吃掉预算 → decode 全体停摆 → TPOT 锯齿；V1 先 running（decode 优先）→ decode 每步先拿 1 个 token → TPOT 接近平线。
- **`long_prefill_token_threshold` 是代码里留下的化石。** 它的注释写着「防止长 Prompt 阻塞系统」——这句话就是本节讨论的问题的官方确认。
- **预算是 TTFT 与 TPOT 之间唯一的物理杠杆。** 调大改善 TTFT 与吞吐、恶化 TPOT；调小反之。不存在「两边都变好」的取值。
- **抢占是「这一步不再接纳新请求」的开关。** 一旦发生抢占，waiting 队列本轮不再处理；被抢占请求的 ITL 会出现比 prefill 尖峰更长的空洞。

## 关键术语速查

| 术语 | 一句话解释 |
| --- | --- |
| `Scheduler` | vLLM 的调度器模块，负责计算前的调度决策与计算后的结果解析，不执行模型计算 |
| `SchedulerOutput` | 调度器每轮产出的执行计划，含新调度请求、缓存请求两类列表与三类全局字段 |
| `waiting` 队列 | 双端队列，存已提交未开始计算或被抢占的请求；新请求入队尾，被抢占请求入队头 |
| `running` 队列 | 普通列表，存当前调度周期中被选中、将要或正在计算的请求 |
| `max_num_scheduled_tokens` | 单轮调度 token 总数上限，即每步的 token 预算；同时是 TTFT 与 TPOT 的旋钮 |
| `token_budget` | 每轮重置的预算计数器，初始值 = `max_num_scheduled_tokens`，每处理一个请求扣一次 |
| `num_scheduled_tokens` | 字典，记录本轮每个请求被分配的 token 计算数量；decode 请求正常恒为 1 |
| `total_scheduled_tokens` | 本轮调度批次的总计算量，即前者之和；是「这一步有多重」的度量 |
| `long_prefill_token_threshold` | 单次预填充的 token 数上限，用于防止长 prompt 阻塞系统 |
| `max_num_running_reqs` | running 队列最大容量，控制同时活跃的请求数量 |
| `max_model_len` | 模型能处理的最大序列长度，确保请求总长度不超限 |
| 抢占（preemption） | 资源不足时从 running 队列尾部释放请求、置为 PREEMPTED 并插入 waiting 队头的机制 |
| prefill 优先 | 每个调度步先做 waiting 队列的 prefill、剩余预算才给 decode；vLLM V0 的做法 |
| decode 优先 | 每个调度步先做 running 队列的 decode、剩余预算才给 prefill；vLLM V1 的做法 |