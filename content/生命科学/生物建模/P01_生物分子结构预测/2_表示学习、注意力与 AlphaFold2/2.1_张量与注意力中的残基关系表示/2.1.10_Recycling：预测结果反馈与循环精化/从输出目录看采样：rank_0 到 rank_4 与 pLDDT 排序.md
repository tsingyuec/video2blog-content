# 从输出目录看采样：rank_0 到 rank_4 与 pLDDT 排序

> 视频来源：[《AlphaFold2结果解读及可视化（口齿基本清楚，故未加字幕）》](https://www.bilibili.com/video/BV1Ef4y1N7vy/)（Bilibili · 面面的徐爷_Chevy）｜时长约 7 分钟
>
> 导读：这支视频没有字幕轨，本文依据本地语音转写整理。它不讲模型原理，只讲"跑完以后文件夹里那一堆文件是什么"。对本章主题来说，它的价值在于**从产物一侧确认了一件事**：一次 AlphaFold2 运行会给出**多份**结构，并按置信度排好序——这与"多跑几轮 recycling"是完全不同的两个维度。

## 本讲要解决的核心问题（SCQA）

**背景**：把一条蛋白序列丢给 AlphaFold2，跑完之后 `output` 目录里会出现一堆文件：features.pkl、`ranked_0.pdb` 到 `ranked_4.pdb`、relaxed_model_*.pdb、unrelaxed_model_*.pdb、result_model_*.pkl、timings.json，还有一个 msas/ 子目录。

**冲突**：初学者拿到这些文件最容易犯两个错：一是把 unrelaxed、relaxed、`ranked` 当成"三种不同的预测方法"；二是以为 `rank_0`～`rank_4` 是"同一份结构跑了五遍回收"。前者搞错了文件之间的关系，后者搞错了"多个结构"是从哪来的。

**疑问**：这些文件分别是什么？为什么会有五份？`rank_0` 为什么是"最好的"？拿到 `rank_0` 之后怎么打开看、怎么和另一个结构比？

**回答（中心思想）**：一次运行会产出**五份独立的模型输出**（编号 1～5），每份先给出未校正的 unrelaxed 结构，再做 Amber 校正得到 relaxed，最后把五份 relaxed 结构**按 pLDDT 置信度重新排序**，得到 ranked_0（最可信）到 ranked_4（最不可信）。所以 ranked_* 不是新的一批预测，而是同一批结果换了个顺序。**这五份是并行采样出来的独立结构，不是同一份结构被 recycling 精化了五次。**

---

## 一、输出目录里到底有几份结构

视频一开始就打开 AlphaFold2 的 GitHub README，直接翻到 "AlphaFold output" 一节：

![AlphaFold GitHub README 的 AlphaFold output 一节：目录树里列出 features.pkl、ranked_{0,1,2,3,4}.pdb、ranking_debug.json、relaxed_model_{1,2,3,4,5}.pdb、result_model_{1,2,3,4,5}.pkl、timings.json、unrelaxed_model_{1,2,3,4,5}.pdb 与 msas/ 子目录](assets/从输出目录看采样：rank_0%20到%20rank_4%20与%20pLDDT%20排序/00074.webp)

[【跳转到 01:14】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=74)

讲者的念法是：

> 「它的输出结果是会放在你指定的 output 这个目录下面。它这个目录包括有好几个文件和一个子目录，这个子目录我们先不管它。然后它的目录下面包括有 feature 的 pkl、rank 的 pdb 文件、ranking 的一个 json 文件，还有 relaxed model 的 pdb 文件。」[【跳转到 00:29】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=29)

注意目录树里那些花括号：relaxed_model_{1,2,3,4,5}.pdb、unrelaxed_model_{1,2,3,4,5}.pdb、result_model_{1,2,3,4,5}.pkl。**编号是 1 到 5，说明一次运行会产出五份模型输出**；而 ranked_{0,1,2,3,4}.pdb 的下标是 0 到 4，正好也是五个——这不是巧合，第三节会说明两者的关系。

---

## 二、三种 pdb：unrelaxed、relaxed、ranked

讲者把三种 pdb 的关系讲得很清楚，这是本节最实用的一段：

![README 对每个输出文件的说明：unrelaxed_model_*.pdb 是模型直接输出的结构，relaxed_model_*.pdb 是经过 Amber 校正后的结构，ranked_*.pdb 是按模型置信度重排后的 relaxed 结构](assets/从输出目录看采样：rank_0%20到%20rank_4%20与%20pLDDT%20排序/00119.webp)

[【跳转到 01:59】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=119)

> 「我们这边最重要的就是三种 pdb 文件。而这三种 pdb 文件，根据它下面的解释我们可以看到：unrelaxed 是最原始的这么一个预测的模型，之后它通过我们说的使用 unrelaxed structure prediction、基于这边用到的这个方法进行一个校正，最后再对校正的这么一个模型进行 rank。」[【跳转到 01:14】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=74)

把这段话拆成三步，就是一条流水线：

| 文件 | 是什么 | 怎么来的 |
| --- | --- | --- |
| unrelaxed_model_*.pdb | 模型**直接吐出来**的结构 | 神经网络前向计算的原始结果 |
| relaxed_model_*.pdb | 校正过的结构 | 对 unrelaxed 做 Amber 能量最小化（README 写作 Amber relaxation procedure） |
| ranked_*.pdb | **重排后**的 relaxed 结构 | 按 pLDDT 置信度排序，ranked_0 最可信 |

**关键点：ranked_* 不是第四种预测。** 它的内容和 relaxed_model_* 是同一批结构，只是文件名的编号换了——原来的 `model_3` 可能变成 ranked_0。讲者用一句话概括了这个关系：

> 「最后再对校正的这么一个模型进行 rank，这边有一个 pLDDT 的、lDDT 的 score 值进行一个 rank，这样拿到一个 rank 的 pdb 文件。」[【跳转到 01:19】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=79)

### 2.1 为什么要做 Amber 校正

讲者没有展开校正的细节，只说它是"基于 unrelaxed structure prediction 这个方法进行一个校正"。从效果上说，神经网络输出的坐标不保证满足真实的化学键长、键角，Amber 校正就是在保持整体形状的前提下，把这些局部几何"拉回"物理上合理的范围。**它不改变折叠方式，只修局部**——所以 relaxed 和 unrelaxed 的差别通常在侧链和键长上，而不是整体走向。

---

## 三、rank_0 为什么是"最好的"

讲者对 rank 的编号规则说得很直白：

> 「我们事实上最关注的就是这边显示的 rank 0、1、2、3、4 这边一个 pdb 文件。当然它的一个值越低，代表它的 rank 值也就越高。」[【跳转到 01:19】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=79)

这句话有点绕，翻译一下：**文件名的数字越小，排名越靠前，可信度越高**。ranked_0 是五份里 pLDDT 最高的，ranked_4 是最低的。

README 的原文（屏幕可见）说得更明确：ranked_*.pdb 是按 model confidence 重排后的结构，`ranked_0.pdb` 应当是置信度最高的预测，`ranked_4.pdb` 是最低的，排序依据是 predicted lDDT（pLDDT）分数。

### 3.1 pLDDT 是什么，为什么能用来排序

pLDDT 是模型自己对"每个残基预测得准不准"的打分，取值 0～100，越高越可信。README 里还提到 result_model_*.pkl 里存着 per-residue 的 pLDDT 数组，形状是 $[N_{\text{res}}]$，可以把整条序列的平均值当作整体的置信度。

这一点对使用者的意义是：**拿到五个结构时，不需要自己判断哪个好，直接看文件名就行**；但也要知道这个排序是"模型自评"，不是"和真实结构比对的结果"。

---

## 四、把 pdb 打开看：RCSB 的 3D View

拿到 `ranked_0.pdb` 之后，讲者用 RCSB PDB 网站的在线查看器打开它：

![RCSB PDB 的 Visualize Related Features 页面：Mol* 3D Viewer 一节说明可以启动独立版查看器并上传自己的文件，这正是讲者说的 stand alone 入口](assets/从输出目录看采样：rank_0%20到%20rank_4%20与%20pLDDT%20排序/00227.webp)

[【跳转到 03:47】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=227)

![RCSB PDB 的 3D View 页面：右侧 Import 面板里 Open Files 选中了 mly6a_0.pdb，Format 为 Auto，Visuals 开关打开](assets/从输出目录看采样：rank_0%20到%20rank_4%20与%20pLDDT%20排序/00246.webp)

[【跳转到 04:06】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=246)

> 「我们只需要选择这边的 Visualized 这个 molecular 3D viewer 就可以，然后我们点这边的 Stand alone。打开，它会跳到这么一个界面。这个时候你只需要点 Open file，选择你想要去可视化的这么一个 pdb 文件。」[【跳转到 03:34】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=214)

打开之后就能看到结构：

![同一个页面加载完成后的样子：左侧显示 mly6a_0.pdb 的卡通模型（螺旋与折叠片），上方是序列条，右侧 Structure 面板显示该模型与链信息](assets/从输出目录看采样：rank_0%20到%20rank_4%20与%20pLDDT%20排序/00253.webp)

[【跳转到 04:13】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=253)

> 「这样我们就可以在左边的这个窗口里面使用鼠标查看它的一个 3D 结构。当然你对这个 3D 结构也可以进行调整。」[【跳转到 04:06】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=246)

这一步看起来只是"打开文件"，但对判断预测质量很重要：**pLDDT 高不代表折叠方式一定对**，肉眼看一下二级结构是否合理、有没有明显穿模，是最省事的二次检查。

---

## 五、两个结构怎么比：Pairwise Structure Alignment

视频后半段回答了一个常见需求：手上有两个预测模型，怎么比较？

![RCSB 的 Pairwise Structure Alignment 页面：上方表格列出两个结构的 Modeled Residues 与 Coverage，下方 ALIGNMENT 表给出 RMSD 3.32、TM-score 0.59、Score 226.65 与序列一致性等指标](assets/从输出目录看采样：rank_0%20到%20rank_4%20与%20pLDDT%20排序/00380.webp)

[【跳转到 06:20】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=380)

> 「如果说我有两个预测模型想要进行一个 pairwise 的比对的话，我应该怎么办呢？那在这边同样我们会有一个 analyze 的这么一个选项，里面有一个 pairwise structure alignment。」[【跳转到 04:43】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=283)

操作路径是：Analyze → Pairwise Structure Alignment → 选择两个结构（可以上传自己的 pdb，也可以填数据库里的 PDB ID）→ 选 alignment method → Compare。

![Pairwise Structure Alignment 的填写界面：两个结构分别填 mly6a_0.pdb 与 mly6h_0.pdb，链选 A、残基范围 1～150，比对方法选 jFATCAT (rigid)](assets/从输出目录看采样：rank_0%20到%20rank_4%20与%20pLDDT%20排序/00368.webp)

[【跳转到 06:08】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=368)

![Analyze 菜单下的 Pairwise Structure Alignment 入口，讲者在这里选择了要比对的两个结构](assets/从输出目录看采样：rank_0%20到%20rank_4%20与%20pLDDT%20排序/00283.webp)

[【跳转到 05:23】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=323)

比对结果里有两个指标值得认识：

- **RMSD**（图中 3.32）：两个结构叠合后对应原子的平均距离，单位是 Å，**越小越像**；
- **TM-score**（图中 0.59）：归一化后的结构相似度，**越大越像**，一般认为大于 0.5 表示拓扑大体一致。

讲者还提醒了比对结果的看法：

> 「这边一个颜色是蓝色，一个颜色是橙色，而这边显示灰色的地方就是它们匹配度非常低的地方。」[【跳转到 05:50】](https://www.bilibili.com/video/BV1Ef4y1N7vy/?t=350)

也就是说，叠合图上**灰色区域**就是两个结构分歧最大的部分——这往往比一个总分更有信息量，因为它告诉你"哪里不一样"。

---

## 六、回到本章主题：五份结构是"采样"的产物

这一节是本文的补充说明，视频本身没有讨论模型内部机制。

把前面几节的事实排在一起，可以看清一件事：**ranked_0～ranked_4 这五份结构，是五次彼此独立的预测**。目录树里 relaxed_model_{1,2,3,4,5}.pdb 的编号就是证据——它们是五个并列的模型输出，各自从头算一遍，最后才被 pLDDT 排序成 ranked_0～ranked_4。

这与本章要区分的另一种"重复"完全不同：

| | recycling（循环精化） | 多份模型输出（采样） |
| --- | --- | --- |
| 跑几次 | 一次预测内部跑 3～4 轮 | 一次运行跑多个模型 |
| 轮与轮的关系 | 后一轮的输入含前一轮的预测 | 彼此独立，互不影响 |
| 产物 | **一个**结构，越改越细 | **多个**结构，供排序挑选 |
| 怎么选 | 没有选择，最后一轮就是结果 | 按 pLDDT 排序，取 ranked_0 |

所以看到"五个 pdb"时不要以为"回收跑了五次"：**回收是在一个结构内部把草稿改细，采样是并排画五张草稿再挑一张**。前者改变的是精度，后者改变的是"你有几个候选"。

---

## 小结

- 一次 AlphaFold2 运行会产出**五份**模型输出（编号 1～5），对应 relaxed_model_1～5.pdb、unrelaxed_model_1～5.pdb 与 result_model_1～5.pkl。
- 三种 pdb 是**流水线关系**而不是三种方法：unrelaxed 是原始输出 → Amber 校正得 relaxed → 按 pLDDT 重排得 ranked_*。
- ranked_0 是五份里 pLDDT 最高的，**编号越小越可信**；pLDDT 是模型自评，不是与真实结构比对的结果。
- 打开结构用 RCSB 的 3D View（Open file 上传 pdb 即可）；比较两个结构用 Analyze → Pairwise Structure Alignment，看 RMSD（越小越像）、TM-score（越大越像）和灰色分歧区。
- **五份结构是采样出来的独立结果，不是 recycling 的轮次产物**——这是本章最需要分清的一处。

## 关键术语速查

| 术语 | 一句话解释 |
| --- | --- |
| unrelaxed | 神经网络直接输出的结构，未做物理校正 |
| relaxed | 对 unrelaxed 做 Amber 能量最小化后的结构，局部几何更合理 |
| ranked_* | 把五份 relaxed 结构按 pLDDT 重排后的文件，编号越小越可信 |
| pLDDT | 模型对每个残基置信度的自评分数，0～100，越高越可信 |
| RMSD | 两个结构叠合后对应原子的平均距离，越小越像 |
| TM-score | 归一化的结构相似度，越大越像，大于 0.5 通常表示拓扑一致 |
| Coverage | 比对时被建模覆盖的残基比例，太低说明该区域没预测出来 |