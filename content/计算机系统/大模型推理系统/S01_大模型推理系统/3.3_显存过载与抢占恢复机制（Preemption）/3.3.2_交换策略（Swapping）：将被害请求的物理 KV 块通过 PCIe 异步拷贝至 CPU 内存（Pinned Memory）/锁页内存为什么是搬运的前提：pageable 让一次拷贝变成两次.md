# 锁页内存为什么是搬运的前提：pageable 让一次拷贝变成两次

> 视频来源：[CUDA Crash Course (v2): Pinned Memory](https://www.youtube.com/watch?v=ShT7raBPP8k)（YouTube · CoffeeBeforeArch）｜时长约 5 分钟
> 简要导读：这支短片只做一件事——用 `nvprof` 把「pageable 内存」和「pinned 内存」的传输耗时并排打出来，让你亲眼看到那多出来的一倍是哪里来的。它讲的是通用 CUDA 编程，不是 vLLM；但交换（swapping）的整条路径就是「HBM ↔ 主机内存」，所以这条结论在 swap 上是**硬要求**而不是优化项。文中讲者没讲的、我按他给的数字补算或补背景的地方，都标了「补充」。

## 本讲要解决的核心问题（SCQA）

**背景**：swap 要做的事，是把一条被抢占请求的 KV 块从显存拷到主机内存，等显存够了再拷回来。上一节算过这笔账：7B 模型、8k 上下文、GQA 的请求，KV 约 1 GiB，来回 2 GiB，PCIe 4.0 上约 86 毫秒。

**冲突**：这个 86 毫秒有一个前提——**拷贝只发生一次**。但主机内存默认不是这样工作的。讲者一开头就点破了这件事：主机（CPU）侧的内存分配**默认是可分页的**（pageable），而 **GPU 不能直接访问可分页的主机内存**。于是驱动必须先开一块临时的锁页（pinned / page-locked）缓冲区，把数据从可分页内存拷进去，再从这块缓冲区传到显存。

**疑问**：这一次多余的中转到底要付多少钱？换个分配方式就能省掉吗？省掉之后代价是什么？

**回答（中心思想）**：**pageable 内存让每一次跨 PCIe 的拷贝都变成「主机内一次内存拷贝 + 一次 DMA」两段，实测慢将近一倍；把 swap space 直接分配成 `cudaMallocHost` 的锁页内存，就只剩 DMA 一段。** 所以对 swap 来说，锁页内存不是「更快」，而是「不锁页就等于把带宽砍半」。

---

## 一、先看一个更根本的问题：搬运成本能不能吃掉 GPU 的全部收益

讲者没有一上来讲 API，而是先摆了一个判据（[【跳转到 00:00】](https://www.youtube.com/watch?v=ShT7raBPP8k&t=0)）：

> 如果「在 GPU 上分配内存 → 把数据拷过去 → 做计算 → 再把结果拷回来」这一整套比直接在 CPU 上算还慢，那把应用搬到 GPU 上就不值得。

这句话对 swap 同样成立，而且更尖锐。一条 decode step 的计算只要 10 毫秒量级，而一次 swap 要几十毫秒——**搬运成本一旦超过计算收益，整个机制就是负的**。所以任何能砍掉搬运环节的手段，在 swap 场景里都不是锦上添花。

锁页内存砍掉的，正是搬运环节里最不划算的那一段。

---

## 二、pageable 内存为什么不能直接 DMA

### 2.1 默认拿到的都是可分页内存

讲者引用了 NVIDIA 官方那篇讲数据传输优化的文章（[【跳转到 00:25】](https://www.youtube.com/watch?v=ShT7raBPP8k&t=25)）：

![NVIDIA 文档原文：Host 侧分配默认是 pageable，GPU 不能直接访问 pageable 主机内存，驱动必须先开一块临时的锁页数组做中转](assets/锁页内存为什么是搬运的前提：pageable让一次拷贝变成两次/00025.webp)

原文的意思很直接：**主机（CPU）侧的数据分配默认是 pageable 的**；因为 GPU 无法直接访问可分页的主机内存，所以当一次「pageable 主机内存 → 设备内存」的传输被发起时，CUDA 驱动**必须先分配一块临时的页锁定（pinned）主机数组，把主机数据拷到这块 pinned 数组里，再从 pinned 数组传到设备内存**。

在代码里，`std::vector`、`new`、`malloc` 拿到的都是这种内存。讲者说得很直白：这三种写法「 suffer the same problem」——同一个毛病（[【跳转到 00:50】](https://www.youtube.com/watch?v=ShT7raBPP8k&t=50)）。

### 2.2 两张图说清差别

![Pageable Data Transfer 与 Pinned Data Transfer 的对比：左边多一段 Pageable → Pinned 的主机内拷贝，右边 Pinned Memory 直接指向 DRAM](assets/锁页内存为什么是搬运的前提：pageable让一次拷贝变成两次/00088.webp)

左边是 pageable 的路径：`Pageable Memory` →（主机内一次拷贝）→ `Pinned Memory` →（DMA 过 PCIe）→ `DRAM`。
右边是 pinned 的路径：`Pinned Memory` →（DMA 过 PCIe）→ `DRAM`。

**差别就在左边那个箭头。** 它是纯主机内存之间的拷贝，不走 PCIe，但它要花时间，而且数据量是**全量**的——你搬 1 GiB 的 KV，就要在主机内存里多搬 1 GiB。

> **补充**：为什么 pageable 内存不能被 DMA 直接读？因为操作系统可以在任何时候把它的物理页换出或搬家，DMA 引擎拿到的物理地址会失效。pinned 内存的物理页被锁定，地址稳定，DMA 才能安全地在上面读写。代价是这块内存不能被换出——分配多少就实打实占多少。

---

## 三、改一行分配方式，代码其余部分完全不动

### 3.1 改之前的基线代码

讲者用一个向量加法（vector add）做例子，数组大小 $2^{26}$ 个 `int`，也就是 256 MiB（[【跳转到 01:46】](https://www.youtube.com/watch?v=ShT7raBPP8k&t=106)）：

![基线版本：主机侧用 vector<int> a(N)、b(N)、c(N) 分配，走的是默认的 pageable 内存](assets/锁页内存为什么是搬运的前提：pageable让一次拷贝变成两次/00106.webp)

### 3.2 改之后：换成 cudaMallocHost

![锁页版本：把 vector 换成裸指针，用 cudaMallocHost 分配主机内存，其余代码一字未改](assets/锁页内存为什么是搬运的前提：pageable让一次拷贝变成两次/00137.webp)

讲者强调了三件事（[【跳转到 01:52】](https://www.youtube.com/watch?v=ShT7raBPP8k&t=112)）：

1. **`cudaMallocHost` 分配的就是锁页的主机内存**，所以不用再经过「先拷到 pinned 页」那一步。
2. **它的用法和 `cudaMalloc` 几乎一样**：传一个双重指针（指针的地址）和一个字节数。分配完之后，用起来和普通指针没有任何区别。
3. **除了分配方式，两个版本的代码完全一样**——同一个 kernel，同一个 `vectorAdd`，同一个校验函数。

这就是锁页内存在工程上可爱的地方：**它是一个纯局部的改动，不需要动计算逻辑**。

![讲者把两个版本的代码都放在同一个仓库里：vectorAdd 目录下的 pinned_memory 子目录只有 vectorAdd_pinned.cu 一个文件](assets/锁页内存为什么是搬运的前提：pageable让一次拷贝变成两次/00318.webp)

讲者在结尾说，所有示例都在 GitHub 的 `CoffeeBeforeArch/cuda_programming` 仓库里，进 `CUDA programming` → `vectorAdd` → `pinned_memory` 就能看到（[【跳转到 05:18】](https://www.youtube.com/watch?v=ShT7raBPP8k&t=318)）。两个版本的差别真的只有一个文件。

> **补充**：`cudaMallocHost` 分配慢、且不可换出，所以工程上不会在热路径里反复调用它。swap 的做法是**启动时一次性预分配**一整块 pinned 的 swap space，之后所有换出/换入都在这一整块里做偏移寻址。这也解释了为什么「swap 空间够不够」是启动参数，而不是运行时能临时决定的事。

---

## 四、实测：慢的那一倍，正好就是那次中转

### 4.1 pageable 版本

讲者用 `nvprof` 抓了 pageable 版本的传输耗时（[【跳转到 03:14】](https://www.youtube.com/watch?v=ShT7raBPP8k&t=194)）：

![pageable 版本的 nvprof 结果：HtoD 两次共 104.04ms（平均 52.021ms），DtoH 一次 54.174ms](assets/锁页内存为什么是搬运的前提：pageable让一次拷贝变成两次/00194.webp)

| 方向 | 调用次数 | 总耗时 | 平均每次 |
| --- | --- | --- | --- |
| HtoD（主机 → 设备） | 2 | 104.04 ms | 52.021 ms |
| DtoH（设备 → 主机） | 1 | 54.174 ms | 54.174 ms |

讲者的说法是：来回一共大约 150–160 毫秒（[【跳转到 03:14】](https://www.youtube.com/watch?v=ShT7raBPP8k&t=194)）。HtoD 是两次，因为有两个输入数组 `a` 和 `b`；DtoH 是一次，只有结果 `c`。

### 4.2 pinned 版本

![pinned 版本的 nvprof 结果：HtoD 两次共 53.322ms（平均 26.661ms），DtoH 一次 27.123ms](assets/锁页内存为什么是搬运的前提：pageable让一次拷贝变成两次/00259.webp)

| 方向 | 调用次数 | 总耗时 | 平均每次 |
| --- | --- | --- | --- |
| HtoD（主机 → 设备） | 2 | 53.322 ms | 26.661 ms |
| DtoH（设备 → 主机） | 1 | 27.123 ms | 27.123 ms |

### 4.3 把两组数放在一起

$$
\frac{52.021}{26.661} \approx 1.95, \qquad \frac{54.174}{27.123} \approx 2.00
$$

**两个方向都正好快了将近一倍。** 讲者给的解释只有一句：因为我们不再需要先把数据拷进那块临时缓冲区（[【跳转到 04:25】](https://www.youtube.com/watch?v=ShT7raBPP8k&t=265)）。

![同一份代码、只改了分配方式：上面是 pageable 的 104.04ms / 54.174ms，下面是刚编译好的 pinned 版本](assets/锁页内存为什么是搬运的前提：pageable让一次拷贝变成两次/00265.webp)

> **补充**：这两组数字还藏着一个可以验证的推论。如果 pageable 的耗时真的是「一次主机内拷贝 + 一次 DMA」，而 pinned 只有 DMA，那么 pinned 的耗时应该约等于 DMA 本身。反推一下：256 MiB 的数据在 52 毫秒里传完，有效带宽约 $256/0.052 \approx 4.9$ GB/s。这个数远低于 PCIe 4.0 x16 的 25 GB/s——说明这台机器上的瓶颈不只在链路上，还有小传输的启动开销和主机内存带宽。但**比例关系是可靠的**：多出来的那一份，就是那次中转。
>
> 换到 swap 的场景，量级会不一样：swap 搬的是 GB 级的连续块，能跑满链路，此时 pageable 的代价仍然是「主机内存里多搬一遍」——而主机内存带宽（几十 GB/s）和 PCIe 带宽（25–60 GB/s）在同一量级，所以**中转的代价不会因为数据变大而消失，它始终是接近一倍**。

---

## 五、这条结论怎么落到 swap 上

把上面四节收成一张对照表：

| 环节 | pageable 的 swap space | pinned 的 swap space |
| --- | --- | --- |
| 换出（HBM → CPU） | GPU → 临时 pinned 缓冲 → pageable 内存（两段） | GPU → pinned swap space（一段） |
| 换入（CPU → HBM） | pageable 内存 → 临时 pinned 缓冲 → GPU（两段） | pinned swap space → GPU（一段） |
| 有效带宽 | 约一半 | 接近链路带宽 |
| 主机内存代价 | 可换出，占用灵活 | 不可换出，启动时就要占住 |

所以对 swap 来说，锁页内存带来三个直接后果：

1. **同样的 KV 字节数，耗时砍半。** 上一节算的 86 毫秒，如果 swap space 是 pageable 的，实际会变成 170 毫秒量级——那就不是「八到九个 decode step」，而是十七八个。
2. **swap space 必须在启动时预分配。** `cudaMallocHost` 慢且不可换出，不能按需申请。这也意味着「能不能 swap」在服务启动那一刻就定了。
3. **装不下就退化为重算。** 预留的 pinned 空间不足以容纳 victim 的全部 KV 块时，引擎只能走重算那条路（见 3.3.3）。

> **补充**：这也是为什么很多推理引擎在启动日志里会打印一行「CPU swap space: N GiB」。那行日志不是装饰，它决定了抢占时能救回多少条请求。

---

## 六、讲者没展开、但 swap 必须关心的两件事

### 6.1 锁页内存是有限资源

讲者在这支视频里只讲了收益，没讲上限。补充两点：锁页内存不可换出，所以它直接吃掉了操作系统的可用内存；而且内核有 `RLIMIT_MEMLOCK` 之类的配额限制，分配超过配额会直接失败。工程上的做法是给 swap space 设一个明确上限（比如显存的 1–2 倍），并在启动时检查分配是否成功——讲者在代码里也强调了要检查 `cudaMallocHost` 的返回值。

### 6.2 拷贝要异步，但锁页是异步的前提

`cudaMemcpyAsync` 只有在**主机侧是 pinned 内存**时才是真正异步的；如果源或目标是 pageable 内存，驱动为了安全会退化成同步行为（因为那块内存随时可能被换出）。也就是说，**锁页内存不只是省一次拷贝，它还是「异步」这个能力的前置条件**——而异步正是上一节讲的「双缓冲把搬运藏在计算后面」的基础。

---

## 小结

- **默认的主机内存是 pageable 的，GPU 不能直接 DMA 访问它。** 驱动必须先开一块临时的锁页缓冲区做中转，于是每次跨 PCIe 的拷贝都变成「主机内拷一次 + DMA 一次」两段。
- **`cudaMallocHost` 直接分配锁页内存，省掉那次中转。** 用法和 `cudaMalloc` 几乎一样，代码其余部分完全不动。
- **实测差将近一倍**：同一份 vector add 代码，HtoD 从 52.021 ms 降到 26.661 ms（1.95 倍），DtoH 从 54.174 ms 降到 27.123 ms（2.00 倍）。
- **对 swap 来说这是硬要求**：swap space 必须是 pinned 的，否则上一节算的 86 毫秒会翻成 170 毫秒量级。
- **锁页内存的代价**：不可换出、分配慢、有配额上限，所以必须在启动时一次性预分配；装不下就退化为重算。
- **锁页还是异步的前提**：`cudaMemcpyAsync` 只有在 pinned 内存上才真正异步，而异步是双缓冲重叠的基础。
- 另一条恢复路径是重算（丢弃 KV、重新 prefill），它的代价结构和 swap 完全不同——那是 3.3.3 的题目。

## 关键术语速查

| 术语 | 一句话解释 |
| --- | --- |
| Pageable Memory（可分页内存） | `malloc`/`new`/`std::vector` 默认拿到的内存，物理页可被操作系统换出，GPU 不能直接 DMA 访问 |
| Pinned Memory（锁页内存） | 物理页被锁定、不可换出的主机内存，GPU 的 DMA 可以直接读写；CUDA 里用 `cudaMallocHost` / `cudaHostAlloc` 分配 |
| Staging Area（中转缓冲区） | 驱动为 pageable 传输临时开的那块锁页数组，数据要先拷进去才能 DMA |
| DMA | 直接内存访问，外设不经过 CPU 直接在内存间搬数据；GPU 拷贝走的就是这条通路 |
| `cudaMallocHost` | 分配锁页主机内存的 CUDA API，签名与 `cudaMalloc` 类似（双重指针 + 字节数） |
| `cudaMemcpyAsync` | 异步拷贝 API，只有在 pinned 主机内存上才是真正异步的 |
| nvprof | NVIDIA 的命令行 profiler，这里用来抓 `[CUDA memcpy HtoD]` / `[CUDA memcpy DtoH]` 的耗时 |
| HtoD / DtoH | Host to Device / Device to Host，即「主机到设备」和「设备到主机」两个拷贝方向 |
| swap space | 抢占时为被换出的 KV 块预留的主机内存区域，必须是锁页的，且要在启动时预分配 |