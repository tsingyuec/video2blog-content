# PagedAttention 的内核改造：把 `K + offset` 换成「先查块表、再算地址」，循环从按 token 遍历改成按块遍历

> 视频来源：[【LLM学习记录】vLLM全解——PagedAttention CUDA Kernel源码解析](https://www.bilibili.com/video/BV1Uq1cYiEPg/)（Bilibili · 清和やよい）｜时长约 52 分钟
> 简要导读：这是一支逐段读 `csrc/attention/attention_kernels.cu` 的视频，讲的是 PagedAttention 的**内核实现层**：launcher 怎么算 stride、grid 怎么切、主循环怎么用 `block_table` 把逻辑块翻译成物理地址、softmax 怎么做两级归约、V 为什么和 K 的布局不一样。凡它没讲、由我补算或补背景的地方都标了「补充」。块的定义与块表结构见 4.2.1、4.2.2，变长批的张量布局见 3.1.3，本文只引用不重复。

## 本讲要解决的核心问题（SCQA）

**背景**：4.2.1 和 4.2.2 已经把 PagedAttention 的「账本」讲清楚了——KV cache 被切成固定大小的物理块，每个请求持有一张块表，把第 $i$ 个逻辑块映射到某个物理块号。到这一步为止，这些都还只是**数据结构**。

**冲突**：可是 attention kernel 不认识块表。一个标准的 attention kernel 是这样写的：`K` 是一段连续显存的首地址，第 $t$ 个 token 的 K 就在 $K + t \cdot h$ 上（$h$ 就是 head_size），编译器看到这个式子就知道后面要顺序读，硬件也会顺着预取。一旦 K 被拆成 16 个 token 一块、块与块在显存里乱序摆放，$K + t \cdot h$ 这个式子**算出来的地址是错的**——它指向的是「逻辑上第 $t$ 个 token」，而那个位置在物理上可能根本不属于这个请求。

**疑问**：那么一个 attention kernel 为了支持分页，循环结构到底要改成什么样？多花的那一步「查表」值不值？

**回答（中心思想）**：改造可以压缩成两句话。**第一，地址不再由「基址 + 偏移」一次算出，而要拆成两级：先用 token 位置整除块大小得到逻辑块号，再用块表查出物理块号，最后用「物理块号 × 块步长 + 块内偏移」算出字节地址。第二，循环的骨架从「按 token 遍历」改成「外层按逻辑块遍历、内层在块内遍历 token」——因为块表查询是标量操作，按块查一次就能服务 16 个 token，查询次数从 $O(S)$ 降到 $O(S/16)$。** 代价是每个块多一次间接寻址、并且失去顺序预取；换来的是显存利用率从两三成提到九成以上，这笔账非常划算。

---

## 一、改造前的内核：地址是一个乘法算出来的

（本节是补充背景，视频没有回放改造前的版本，但后面每一处对比都要用到它。）

先看 decode 阶段一个最朴素的 attention kernel 长什么样。一个 thread block 负责「一个请求 × 一个 Q 头」，它要做的事是：把这一头的 Q 读进来，然后遍历上下文里所有 token 的 K、V。

```cuda
// 改造前：K/V 是一整段连续显存
// k_cache 形状 [num_seqs, max_seq_len, num_kv_heads, head_size]
for (int n = 0; n < context_len; n += BLOCK_N) {      // 按 key 分块
    // 第 n 个 token 的 K 头：一次乘法就到
    const scalar_t* k_ptr = k_cache
                          + seq_idx * max_seq_len * num_kv_heads * head_size
                          + n       * num_kv_heads * head_size
                          + kv_head_idx * head_size;
    // 读 BLOCK_N 个 token 的 K，做 QK^T
    // 再读 BLOCK_N 个 token 的 V，做 PV
}
```

关键不是语法，而是**地址的可预测性**：`k_ptr` 随 `n` 线性前进，步长恒定为 num_kv_heads × head_size。GPU 的访存单元会把它识别成顺序流，L2 与 DRAM 的预取都能吃到红利。

分页把这个前提拆掉了：逻辑上第 5 块可能落在物理第 3 块，第 6 块可能落在物理第 17 块。地址不再是一个线性函数，而是一次**查表（gather）**。

---

## 二、改造后的两级寻址：多出来的那一步就是查块表

### 2.1 launcher 先把「块」翻译成三个 stride

视频从 `paged_attention_v1_launcher` 开始讲（[【跳转到 00:50】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=50)）。launcher 不碰数据，只把 Python 侧传下来的张量摊平成 kernel 能直接用的**指针 + 标量 + 步长**。

![vLLM 官方文档的基础概念与计算过程：grid、thread block、warp、thread group 的划分，以及 q_stride、kv_block_stride、kv_head_stride 的定义](assets/PagedAttention内核改造：按块遍历与非连续KV的Gather寻址/00100.png)

[【跳转到 01:40】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=100)

和本节最相关的是三个 stride（视频里的口述，配合代码可以核验）：

| 参数 | 值 | 含义 |
| --- | --- | --- |
| `q_stride` | `hidden_size` | 一个 sequence 的 query 数据跨多少元素 |
| `kv_block_stride` | $B \cdot H_{kv} \cdot h$ | 一个物理块跨多少元素，即 16 个 token 的 KV cache |
| `kv_head_stride` | $B \cdot h$ | 一个物理块里、一个 head 跨多少元素 |

表里 $B$ 是 block_size，$H_{kv}$ 是 num_kv_heads，$h$ 是 head_size。

再加上 `block_tables`（块表指针）、`context_lens`（每个请求的上下文长度）、`head_mapping`（GQA 用，把 Q 头映射到 KV 头）。**`kv_block_stride` 的存在本身就是分页的痕迹**：连续布局里块间距固定，跳到第几个块可以写成一次乘法；分页之后乘法还在，只是乘数从「逻辑块号」变成了「查表查出来的物理块号」。

视频里还提了一个容易忽略的细节：`block_table` 在传入之前被 **pad 到 `max_num_blocks_per_seq`**，也就是按批内最长序列的块数补齐（[【跳转到 01:15】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=75)）。这样 kernel 里定位「第 `seq_idx` 个请求的块表」就只需要 seq_idx 乘以 max_num_blocks_per_seq，不必再查一次偏移数组。

### 2.2 grid 与线程的三层切分

grid 是 (num_heads, num_seqs, max_num_partitions) 三元组，其中 v1 的 `max_num_partitions` 是 1；每个 thread block 128 个线程，即 4 个 warp（[【跳转到 02:30】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=150)）。

为什么把 `num_heads` 放在 grid 第一维（[【跳转到 10:25】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=625)）：若按 (num_seqs, num_heads) 排，相邻 thread block 会算同一 sequence 的不同 head，各自往 shared memory 写一份 Q，互相竞争；把 head 提前后，同时调度的是**不同 sequence 的同一个 head**，冲突小得多。

再往下是三层：thread block（128 线程）→ warp（32 线程）→ thread group（`thread_group_size` 为 2）。这个 2 的来历就是 $32 / 16 = 2$——**一个 warp 有 32 个线程，一个块有 16 个 token，于是两个线程合伙处理一个 token**。这个「2」后面会反复出现。

### 2.3 读 Q：这一段和分页无关

Q 的读取完全没有变化，因为 Q 只属于当前这一步、不属于 KV cache（[【跳转到 12:05】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=725)）：

```cuda
const scalar_t* q_ptr = q + seq_idx * q_stride + head_idx * head_size;
// 按 VEC_SIZE=4 个 FP16 打包成一个 vector，共 32 个 vector
// 一个 thread group 两个线程，一次读 2 个 vector，读 16 次读完
```

![Query 按 VEC_SIZE 划分成 q_ptr 与 q_vecs：一个 head 的 128 个元素切成 32 个 vector，两个线程一组交错取](assets/PagedAttention内核改造：按块遍历与非连续KV的Gather寻址/00625.png)

[【跳转到 10:25】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=625)

![读 Q 的代码与 shared memory 布局：q_vecs、logits、red_smem 三块都在 shared memory 上](assets/PagedAttention内核改造：按块遍历与非连续KV的Gather寻址/L00750.png)

[【跳转到 12:30】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=750)

值得留意的是 shared memory 的分配：`logits` 占 `padded_max_context_len` 个 float，`red_smem` 是 warp 间归约用的小数组，`q_vecs` 也占一份。视频在这里提了一个疑问并自己回答了（[【跳转到 08:20】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=500)）：为什么 `output_size` 要按两倍 `head_size` 算？因为这块 shared memory 不只放输出，还要放一个 head 的 query。

**`logits` 的大小是 `context_len`，这一点很关键**——它说明这个 v1 内核把整个上下文的注意力分数都物化在了 shared memory 里，稍后会展开。

---

## 三、主循环：外层按块查表，内层在块内遍历 token

现在到了全篇最核心的一段代码（[【跳转到 23:20】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=1400)）：

![主循环：外层按 block 遍历，每个 block 查一次 block_table 拿到物理块号，再算物理地址](assets/PagedAttention内核改造：按块遍历与非连续KV的Gather寻址/00050.png)

[【跳转到 00:50】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=50)

```cuda
const int* block_table = block_tables + seq_idx * max_num_blocks_per_seq;
const int num_blocks = (context_len + BLOCK_SIZE - 1) / BLOCK_SIZE;

// 外层：按逻辑块遍历，四个 warp 以步长 4 分摊
for (int block_idx = warp_idx; block_idx < num_blocks; block_idx += NUM_WARPS) {
    // ★ 唯一的查表点：一次标量 load，整块 16 个 token 共用
    const int physical_block_number = block_table[block_idx];

    for (int i = 0; i < NUM_TOKENS_PER_THREAD_GROUP; ++i) {
        // 内层：块内第几个 token（默认配置下这层只跑一次）
        const int physical_block_offset =
            (thread_group_idx + i * WARP_SIZE) % BLOCK_SIZE;
        const int token_idx = block_idx * BLOCK_SIZE + physical_block_offset;

        const scalar_t* k_ptr = k_cache
                              + physical_block_number * kv_block_stride
                              + kv_head_idx          * kv_head_stride
                              + physical_block_offset * x;
        // ... 取 K、做 QK^T、写 logits[token_idx]
    }
}
```

和第一节的连续版本并排看，差别只有一处：`k_ptr` 的基址从「seq_idx 乘 max_seq_len 再乘每 token 元素数」变成了 physical_block_number 乘 kv_block_stride。**其余全部照旧**——分页没有改 attention 的数学，只改了「第 $t$ 个 token 的 K 在哪」这个问题的答案。

### 3.1 两级寻址的完整公式

把上面的代码翻译成公式，就是本节最该记住的一张图：

```
token 位置 t（本请求内的第 t 个 token）
   │
   ├─ 逻辑块号   lb = t / block_size          （整除）
   ├─ 块内偏移   off = t % block_size
   │
   ├─ 物理块号   pb = block_table[seq_idx * max_num_blocks_per_seq + lb]   ← gather
   │
   └─ 物理地址   addr = k_cache
                      + pb  * kv_block_stride      （跳到第 pb 个物理块）
                      + kv_head_idx * kv_head_stride  （跳到块内第几个 head）
                      + off * x                    （跳到块内第几个 token）
```

对照 4.2.2 里那张「token → 逻辑块 → 块表 → 物理块 → 块内偏移 → 头偏移」的图，可以看到内核里的实现只多了一点：**块内偏移那一项乘的是 `x` 而不是 `head_size`**，并且 head 维度的向量索引被拆成了 `offset1` 与 `offset2` 两段。这不是随意写的，而是因为 K 的物理布局被刻意改成了 num_blocks × num_kv_heads × (head_size/x) × block_size × x 的五维形状（[【跳转到 47:59】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=2879)）：

```cuda
const int vec_idx = thread_group_offset * THREAD_GROUP_SIZE;
const int offset1 = (vec_idx * x) % BLOCK_SIZE;   // 块内偏移
const int offset2 = (vec_idx * x) / BLOCK_SIZE;   // head 维度上的第几段
k_vecs[i] = *reinterpret_cast<const K_vec*>(
    k_ptr + offset1 * BLOCK_SIZE * x + offset2);
```

$x = 16 / \text{sizeof}(\text{scalar\_t}) = 8$，也就是「16 个字节能装几个 FP16」。视频对 `x` 的来历很诚实：这个设计应该来自 FasterTransformer，但**为什么是 16，讲者说自己也不太了解**（[【跳转到 22:05】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=1325)）。到视频末尾他给出了一个可能的解释（[【跳转到 50:36】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=3036)）：SM80 到 SM89 架构一次最多读 128 比特（16 字节）的数据。

### 3.2 为什么按块遍历，而不是按 token 遍历

这是本节要回答的核心问题，答案有三层。

**第一层：查表次数。** 块表查询是一次标量 load，拿到一个 4 字节整数后广播给整个 warp。按 token 遍历要查 $S$ 次；按块遍历每 16 个 token 查一次，是 $S/16$ 次。以 4096 的上下文为例，从 4096 次降到 256 次。

**第二层：并行度。** 视频反复强调「一个 warp 处理一个 block」（[【跳转到 05:50】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=350)）。一个 warp 32 个线程、thread_group_size 为 2，于是正好 16 个 thread group 对应块里 16 个 token——**一个 warp 一次就把一整块 token 的 QK^T 铺满了**。四个 warp 再以步长 4 分摊逻辑块：warp0 算 block0、block4、block8……，warp1 算 block1、block5、block9……（[【跳转到 24:10】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=1450)）。这样「块」既是查表的单位，也是并行调度的单位，两者对齐，不需要额外的同步。

**第三层：写 shared memory 的冲突。** 这是视频讲得最细的地方（[【跳转到 47:09】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=2829)）：QK^T 的结果要写进 shared memory 的 `logits`。如果 warp 内所有线程都在算 Q 和**同一行** K 的点积，32 个线程算出的是同一个标量，写 shared memory 就是抢同一个地址，只能串行化、写完还要同步。反过来让线程分别算 Q 与**不同行** K 的点积，32 个线程各写各的位置，一次写完、不必同步。

![Key 的三层结构：外层 outer loop 跨块，内层 inner loop 跨 head_size 上的 vector，一个 thread group 负责一个 token](assets/PagedAttention内核改造：按块遍历与非连续KV的Gather寻址/01450.png)

[【跳转到 24:10】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=1450)

![Key 的循环示意：warp0 处理 block0、block4，warp1 处理 block1、block5；每个块内 16 个 thread group 各认领一个 token，内层再把 head_size 切成 32 个 vector](assets/PagedAttention内核改造：按块遍历与非连续KV的Gather寻址/01625.png)

[【跳转到 27:05】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=1625)

---

## 四、Gather 的代价：多一次间接寻址，少一次顺序预取

### 4.1 代价一：块表本身要读，但字节量可以忽略

先算一笔账。一个 token 的 K 加 V，按 FP16、head_size 取 128 算，是 $2 \times 128 \times 2 = 512$ 字节；一个 16 token 的块就是 8192 字节，而块表里对应的一项只有 4 字节。**块表带来的额外字节量约为万分之五**，可以忽略。

所以查表的代价不在带宽，而在**它打断了访存流水**：`k_ptr` 依赖一次 load 的结果，编译器没法提前算好地址，硬件也没法顺着上一次的地址往后预取。这才是 gather 真正的成本。

![KV cache 的维度不同：K 是 num_blocks × num_kv_heads × head_size/x × block_size × x，V 是 num_blocks × num_kv_heads × head_size × block_size](assets/PagedAttention内核改造：按块遍历与非连续KV的Gather寻址/02879.png)

[【跳转到 47:59】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=2879)

### 4.2 代价二：物理块不连续，预取与局部性都变差

（这一条是补充，视频只说了「布局是为了加速读写」，没有量化 L2 行为。）

连续布局下，一个请求的 KV 是一整条线性区间，读第 $n$ 块时硬件顺手把第 $n+1$ 块也拉进 L2，下一次几乎零延迟。分页之后，第 $n+1$ 块在显存里可能隔了几百兆，预取器无法预测，只能等查表结果、再发一次新的访存请求。这就是 vLLM 论文里报告的那部分额外开销的来源。

**块大小在这里是一个直接的旋钮**：

| 块大小 | 查表次数（$S=4096$） | 每次 gather 可连续读的字节 | 预取友好度 | 内部碎片 |
| --- | --- | --- | --- | --- |
| 16 | 256 次 | 16 token × 512 B = 8 KB | 差 | 小 |
| 128 | 32 次 | 128 token × 512 B = 64 KB | 好 | 大 |

块越大，查表越稀疏、每次 gather 能连续读的字节越多，预取越容易奏效；但块越大，一个请求最后一块里没用到的空位就越多（这部分在 4.2.1 已经算过，这里不重复）。vLLM 默认取 16，是在这两端之间选了一个折中。

### 4.3 一个反直觉的细节：块大小 16 与 warp 大小 32 不匹配

视频末尾花了很长一段讲这件事（[【跳转到 48:31】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=2911)）：块大小不只影响显存，还直接影响 kernel 的线程利用率。

假如 K 的最低维就是 block_size（16），那么一个 warp 的 32 个线程里只有 16 个能对上块内的 16 个 token，**另一半线程空转**。vLLM 的解法是把 `head_size` 再切一刀，借出 $x = 8$ 放到最低维：这样最低维变成 $16 \times 8 = 128$ 个元素，一次能读满 128 个元素，吞吐量相对「只读 16 个元素」提高了四倍，32 个线程也都有活干。

这也是为什么 **K 和 V 的布局不一样**：K 要被 Q 逐行点积、结果写回 shared memory，所以 `block_size` 在 `head_size` 之下；V 是拿 softmax 权重去乘、按行累加，所以 `block_size` 直接做最低维、一个线程一次读 16 字节（v_vec_size 为 8）。视频对这个不对称给出的理由很实在：**布局是为了让 warp 内的线程算不同的数据，避免写 shared memory 时串行化**（[【跳转到 47:34】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=2854)）。

---

## 五、这个内核其实没有用 online softmax

这一点必须讲清楚，否则很容易把 PagedAttention 的 kernel 和 FlashAttention 混为一谈。

### 5.1 v1 的做法：把整个上下文的 logits 放进 shared memory

从代码可以读出来：`logits` 的大小是 `padded_max_context_len` 个 float，QK^T 算完直接把 qk 写进 logits 的对应下标落盘，然后做**两遍扫描**（[【跳转到 35:00】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=2100)）：

```cuda
// 第一遍：求整个上下文的 max
qk_max = blockReduce<MAX>(qk_max);        // warp 内归约 → warp 间归约
// 第二遍：求 exp 之和
logits[i] = expf(logits[i] - qk_max);
exp_sum  += logits[i];
exp_sum   = blockReduce<SUM>(exp_sum);
// 归一化
logits[i] = logits[i] / exp_sum;
```

![softmax 的两级归约：先 warp 内用 __shfl_xor_sync 归约，再写 red_smem 做 warp 间归约，先求 qk_max 再求 exp_sum](assets/PagedAttention内核改造：按块遍历与非连续KV的Gather寻址/02100.png)

[【跳转到 35:00】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=2100)

这不是 online softmax，而是「**先全部算完、再统一归一化**」的两遍法。它成立的前提是 `context_len` 能塞进 shared memory——A100 每 SM 有 164 KB，`padded_max_context_len` 个 float 在 4096 上下文时就要 16 KB，还放得下；再长就不行了。

### 5.2 分块与 online softmax 的接口：`max_num_partitions`

vLLM 的应对办法是**把上下文切成分区（partition）**，每个 partition 由一个 thread block 独立算，grid 的第三维 `max_num_partitions` 就是干这个的（[【跳转到 01:45】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=105)）。这时 launcher 会多传 `exp_sum` 和 `max_logits` 两个参数，用来合并各分区的结果。

视频里有一句话点得很准：**v1 这个分支里 `exp_sum` 和 `max_logits` 都是 `None`，因为 max_num_partitions 等于 1，没做分区，所以真正跑 kernel 时用不到这两个参数**（[【跳转到 10:00】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=600)）。

它和 FlashAttention 的关系，结论只有一句：**「外层按块遍历」这个循环骨架，恰好就是 online softmax 需要的分块顺序**——每处理完一个物理块就更新一次 running max 与 running sum，把这一块的贡献累加进 `acc`，不必物化 $S \times S$ 矩阵。分页负责「这一块的 K/V 在哪」，online softmax 负责「算完一块怎么并进总结果」。FlashAttention 内部怎么 tiling、怎么在 warp 级做流水归 S02，本文不展开。

---

## 六、一个 step 的完整数据流

把上面所有片段串起来，一个 decode step 里「一个请求 × 一个 Q 头」的数据流是这样的：

```
① 读 Q      q_ptr + seq_idx*q_stride + head_idx*head_size → q_vecs
            访存 128 × 2 B = 256 B（连续）

② 逐逻辑块  lb = 0 .. ceil(context_len/16)-1
   查块表    pb = block_table[seq_idx*max_num_blocks_per_seq + lb]
            访存每块 4 B（标量，广播给整个 warp）

③ 逐物理块  k_ptr = k_cache + pb*kv_block_stride
                    + kv_head_idx*kv_head_stride + off*x
   做 QK^T  16 个 thread group 各算一个 token → logits[token_idx]
            访存每块 16 × 128 × 2 B = 4 KB

④ softmax  两遍扫描：blockReduce<MAX> 求 qk_max，算 exp 后
            blockReduce<SUM> 求 exp_sum，再 logits[i] /= exp_sum
            只在 shared memory 内，不碰 HBM

⑤ 逐物理块  v_ptr = v_cache + pb*kv_block_stride + kv_head_idx*kv_head_stride
   做 PV    logits（8 个一组）× v_vec（8 个元素）→ 8 个累加器
            访存每块 16 × 128 × 2 B = 4 KB

⑥ 归约写回 先 warp 内按 token 归约，再 warp 间归约
            （warp2→warp0，warp3→warp1，最后 warp1→warp0）
            → out_ptr + seq_idx*q_stride + head_idx*head_size
            访存 128 × 2 B = 256 B（连续）
```

![Value 的循环示意：block_size 直接做最低维，一个 warp 一次覆盖 16 行，内层沿 head_size 走](assets/PagedAttention内核改造：按块遍历与非连续KV的Gather寻址/02468.png)

[【跳转到 41:08】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=2468)

把访存量加起来：KV 一共读了 $2 \times S \times 128 \times 2$ 字节，块表读了 $\lceil S/16 \rceil \times 4$ 字节。以 $S = 4096$ 计，KV 是 2 MB，块表是 1 KB。**所以分页在字节层面的开销确实可以忽略，全部代价都在「不连续」这三个字上。**

输出写回那一段视频讲得比较轻（[【跳转到 45:09】](https://www.bilibili.com/video/BV1Uq1cYiEPg/?t=2709)），但值得注意：`output` 的 shape 和 `q` 一样，而 PV 阶段是按 head 行算的，所以写回时只需要在 `out_ptr` 上加一个 `row_index`，不用重算整条偏移链——**读路径上那套两级寻址，在写路径上完全不需要**，因为输出是连续的新张量。

---

## 七、写路径的对称改造

（本节是补充。视频只讲了读路径，`reshape_and_cache` 那个 kernel 没有展开；但既然读路径已经讲透，写路径可以顺着推出来。）

新算出来的 K、V 要写进 KV cache，落点由同一张块表决定：

```cuda
// reshape_and_cache：把这一步新算出的 K/V 写进分页的 cache
const int logical_block = pos / block_size;          // pos = 这个 token 在请求内的位置
const int block_offset  = pos % block_size;
const int physical_block = block_table[seq_idx * max_num_blocks_per_seq + logical_block];

k_cache[physical_block * kv_block_stride
      + kv_head_idx   * kv_head_stride
      + block_offset  * x] = new_k;
v_cache[physical_block * kv_block_stride
      + kv_head_idx   * kv_head_stride
      + block_offset]      = new_v;                  // V 的布局少一维 x
```

和读路径对照，三件事完全对称：

1. **同一个两级寻址**：pos 整除 block_size 得逻辑块号，查块表得物理块号，再乘 stride。
2. **同一个「块满才分配」的时机**：写之前先看当前最后一个逻辑块是否还有空位；满了就先申请一个新物理块、把块号追加到块表末尾，再写。块表的**长度**随写入增长，**内容**在写入这一刻才定下来。
3. **同一个不连续代价**：写也是散写，写进哪个物理块取决于分配器当时给了谁。

所以「块表在写完后更新」的真实含义是：**块表是读写两侧共享的唯一真相**。读路径相信块表里的物理块号就是有效的 KV，写路径负责让这句话成立。

---

## 八、这笔账划不划算

（本节是补充量化，视频没有给数字。）

vLLM 论文报告的 attention kernel 额外开销，量级是这样的：块大小取 16 时，在小模型上分页内核比 FasterTransformer 那种连续布局的高度优化内核慢 **20%~26%**；随着块增大，这个差距迅速收窄到个位数百分比。换句话说，**分页的代价是「注意力这一步慢一点」，收益是「整个显存能多塞两到四倍的请求」**。

这两件事不在一个量级上。decode 本来就是 memory-bound：每生成一个 token 都要把整个模型权重搬一遍（推导见 1.2.2 与 2.3.1）。显存利用率从两三成提到九成以上，能同时驻留的请求数直接翻倍，算力被喂饱的程度跟着翻倍——**注意力内核慢几个百分点，换来批大小翻几倍，净收益是大正**。这也是 PagedAttention 能在不损失精度的前提下拿到 2~4 倍吞吐的原因。

---

## 小结

- **改造前**：$K + t \cdot h$ 一次乘法算出地址，地址线性前进，硬件可以顺序预取。
- **改造后**：地址拆成两级——逻辑块号由 $t$ 整除块大小得到，物理块号由块表查出，地址是「物理块号 × 块步长 + 块内偏移」。多出来的就是那一次查表。
- **循环结构**：外层按逻辑块遍历（warp 以步长 4 分摊），每块查一次块表；内层在块内遍历 token（一个 thread group 认领一个 token）。查表次数从 $O(S)$ 降到 $O(S/16)$。
- **为什么必须按块遍历**：块表查询是标量操作，查一次服务 16 个 token；且「块」同时是并行调度单位与 shared memory 写入单位，让 warp 内线程算不同的 K 行才能避免写冲突。
- **Gather 的代价**：块表字节量可忽略（约万分之五），真正代价是打断访存流水、失去顺序预取。块越大代价越小，但内部碎片越多。
- **块大小 16 与 warp 32 不匹配**：靠把 `head_size` 切出 `x = 8` 借到最低维解决，一次读满 128 个元素，线程利用率翻倍。这也是 K 与 V 布局不同的根源。
- **v1 内核没有用 online softmax**：它把整个上下文的 logits 物化在 shared memory 里做两遍扫描；只有 max_num_partitions 大于 1 时才需要 `exp_sum` / `max_logits` 做跨分区合并——那时才和 FlashAttention 的分块累加对齐。
- **写路径对称**：`reshape_and_cache` 用同一张块表、同一套两级寻址，块满才分配新物理块，写完更新块表。块表是读写两侧共享的唯一真相。

## 关键术语速查

| 术语 | 一句话解释 |
| --- | --- |
| PagedAttention kernel | vLLM 里实现分页注意力的 CUDA 内核，入口是 `paged_attention_v1_launcher` |
| block_table | 逻辑块号到物理块号的映射表，kernel 里唯一的查表点 |
| kv_block_stride | 一个物理块跨多少元素，等于 $B \cdot H_{kv} \cdot h$ |
| kv_head_stride | 一个物理块里一个 head 跨多少元素，等于 $B \cdot h$ |
| thread group | warp 内若干线程合伙处理一个 token，大小等于 $32 / B$ |
| x | 16 除以单个元素的字节数，即一次访存能装几个元素；FP16 下为 8 |
| gather | 按索引去非连续地址取数，分页读 KV 的核心动作 |
| logits | shared memory 里存整个上下文注意力分数的数组，大小等于 context_len |
| max_num_partitions | 把上下文切成几个分区并行算；v1 为 1，等于不做分区 |
| reshape_and_cache | 把新算出的 K/V 按块表写进分页 cache 的内核，写路径与读路径对称 |