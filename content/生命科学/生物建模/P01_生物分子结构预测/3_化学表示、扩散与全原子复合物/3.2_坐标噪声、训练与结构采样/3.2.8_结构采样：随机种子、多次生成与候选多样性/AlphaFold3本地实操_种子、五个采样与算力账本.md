# AlphaFold3 本地实操：种子写进 JSON，5 个采样落进目录，算力花在数据管道上

> 视频来源：[《alphafold3本地运行实操演示01:官方示例+个人示例实操》](https://www.bilibili.com/video/BV1iuzZY8EwY/)（Bilibili · 水无月的雨rt，约 17 分钟）
> 简要导读：这是一次完整的本地运行记录——官方示例 2PV7 加三个个人示例。本文沿着"从配置到 5 个候选"的顺序，只抽与**采样和预算**相关的部分：种子写在 JSON 的哪个字段、输出目录的 `seed-` / `sample-` 命名说明了什么、固定种子为什么结果稳定、多给种子能换来什么、以及"5 分钟推理"背后那 5 小时的数据管道。输入配置（模板、共价键、CCD）的细节属于 3.1 与 3.2.7，本文只在反例里点到为止。

## 本讲要解决的核心问题（SCQA）

**背景**：本地跑 AlphaFold 3 的形态非常朴素——一个输入 JSON，加一条 `run_alphafold.py` 命令，指定模型权重、数据库和输出目录，然后等。

**冲突**：真跑起来，三件事会和直觉冲突。第一，跑完发现输出不是一个结构，而是一排 `seed-1_sample-0` 到 `seed-1_sample-4` 的目录（[【跳转到 04:09】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=249)）。第二，同一条命令再跑一遍，结果几乎不变——因为种子被写死在了输入里；讲者的原话是"因为它这边是固定了种子数的，所以不可能存在结果相差特别大的情况"（[【跳转到 06:34】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=394)）。第三，看起来最"贵"的结构推理只花了 5 分钟，而前面那段数据管道在机械硬盘上花了将近 5 个小时。

**疑问**：种子到底写在哪儿、控制了什么？一个种子为什么变成 5 个结构，这 5 个该怎么看？如果结果不满意，是该换种子还是该改输入？算力预算又该怎么在"数据管道"和"采样"之间分配？

**回答（中心思想）**：在本地版里，**采样是被显式记录下来的**——种子写在 JSON 的 `modelSeeds` 字段，一个种子默认展开成 5 个采样，落进以 `seed-<种子>_sample-<编号>` 命名的目录。固定种子换来的是可复现与可对照，想探索更多构象就要显式增加种子。而预算的大头不在采样，在数据管道：机械盘 5 小时、SSD 约 30 分钟，推理只要 5 分钟——所以**省预算的关键是复用数据管道，而不是少采样**。

## 一、一次本地运行的最小闭环

### 1.1 输入 JSON：种子就在里面

官方示例 2PV7 是两个蛋白酶和两个小分子配体的复合物；官方提供的配置文件不考虑修饰残基，也不预测小分子配体，只预测两条蛋白链。配置文件长这样（[【跳转到 00:20】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=20)）：

```json
{
  "name": "2PV7",
  "sequences": [
    { "protein": { "id": ["A", "B"], "sequence": "GMRESYANENQFGFKTINSDIHKIVIVGGYGKLGGLFARYLRASGYPISILDREDWAVAESILANADVVIVSVPINLTL..." } }
  ],
  "modelSeeds": [1],
  "dialect": "alphafold3",
  "version": 1
}
```

![输入 JSON 全貌：任务名、序列、modelSeeds 为 [1]、dialect 与 version；种子是输入的一部分，不是运行时的临时参数](assets/AlphaFold3本地实操_种子、五个采样与算力账本/00020.webp)

注意 `modelSeeds` 是一个**列表**，这里写的是 `[1]`。这个写法本身就在暗示：种子可以有多个，而每个种子会展开成多次采样。

### 1.2 命令：四个路径

真正执行的命令只有一行，关键是把四个路径指对（[【跳转到 01:26】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=86)）：

```bash
python run_alphafold.py \
  --json_path=2pv7_input.json \
  --model_dir=<模型权重路径> \
  --db_dir=<序列数据库父目录> \
  --output_dir=<输出目录>
```

![运行日志：Processing 1 fold inputs、Processing chain A/B、Writing model input JSON、Predicting 3D structure for 2PV7 for seed(s) (1)...](assets/AlphaFold3本地实操_种子、五个采样与算力账本/00874.webp)

`--db_dir` 可以重复指定多个路径，也可以在它下面给每个数据库单独指定具体路径。讲者提醒：这个体系大约需要 768 个 token，恰好能在他那张 4060 8G 的显卡上跑起来——**显存决定你能塞多大的体系**，这是本地版最硬的一条预算约束。

## 二、种子：写在 JSON 里的 `modelSeeds`

### 2.1 日志会把种子念给你听

运行起来之后，日志里有两行专门交代种子：

```
Predicting 3D structure for 2PV7 for seed(s) (1)...
Featurising 2PV7 with rng_seed 1
```

![日志里的种子：Predicting 3D structure for 2PV7 for seed(s) (1)、Featurising 2PV7 with rng_seed 1，以及 model inference for seed 1 took 315.83 seconds](assets/AlphaFold3本地实操_种子、五个采样与算力账本/00164.webp)

这两行值得记住，因为它们把"种子"从一个抽象概念变成了可核对的事实：

- `for seed(s) (1)`——这次要跑哪些种子；
- `with rng_seed 1`——特征化阶段用的随机数发生器种子；
- 同一张图里还有一行 `model inference for seed 1 took 315.83 seconds`——**一个种子的推理时间约 5 分钟**。

### 2.2 固定种子 = 结果稳定

讲者在看 2PV7 的汇总分数时说了一句很关键的话（[【跳转到 06:34】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=394)）：

> 因为它这边是固定了种子数的，所以不可能存在结果相差特别大的情况。

这句话同时是**好消息**和**限制**：

- 好消息：本地跑 AF3 是**可复现**的。同一个 JSON、同一个种子、同一套权重和环境，你得到的结果是稳定的；所以如果你跑出来是 -99 或者比参考值差很多，那基本是显卡或配置出了问题，而不是"运气不好"。
- 限制：固定种子意味着**你只抽了一条去噪路径**。跑一次得到一个答案，这个答案不代表"AF3 对这个体系的所有看法"。

![2PV7 的汇总置信度：ipTM 0.62、pTM 0.62、排序分数 0.66——讲者说 GitHub 上其他用户跑出来也是这个数值，因为种子固定](assets/AlphaFold3本地实操_种子、五个采样与算力账本/00394.webp)

图里这组数字（ipTM 0.62、pTM 0.62、排序分数 0.66）之所以能和别人的结果对上，正是因为种子固定。**这就是"可复现"在实践中的样子**：不是"结果一定正确"，而是"同样的输入必然得到同样的输出"。

### 2.3 想换一个答案，就换一个种子

那如果对结果不满意怎么办？讲者在分析 1K4T 那个失败例子时给出了方向（[【跳转到 13:08】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=788)）。他判断问题主要出在磷酸根的取向上：这个 DT 既要共价连接在这里，又要保持平行关系，位置基本上动不了——

> 如果增加种子数的话，我觉得它应该还是能找到比较合适的位置的。

这句话是本节的核心操作建议：**种子数是你手里的探索旋钮**。一个种子给你 5 个采样，多给几个种子就是在这个基础上继续扩大搜索。当然，讲者用的是"我觉得"，这是一个经验判断而不是保证——增加种子提高的是"抽到合理构象的机会"，不是"必然找到正确答案"。

## 三、五个采样：目录结构本身就是采样记录

### 3.1 `seed-1_sample-0` 到 `seed-1_sample-4`

2PV7 跑完之后，输出目录长这样（[【跳转到 04:09】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=249)）：

```
2pv7/
├─ seed-1_sample-0/   confidences.json  model.cif
├─ seed-1_sample-1/   confidences.json  model.cif
├─ seed-1_sample-2/   confidences.json  model.cif
├─ seed-1_sample-3/   confidences.json  model.cif
├─ seed-1_sample-4/   confidences.json  model.cif
├─ 2pv7_model.cif                  ← 外层：最佳结构
├─ 2pv7_summary_confidences.json   ← 汇总置信度
├─ ranking_scores.csv              ← 各采样的排序分数
└─ 2pv7_data.json                  ← 数据管道产物（MSA/模板）
```

![输出目录树：五个 seed-1_sample-N 子目录，每个含 confidences.json 与 model.cif；外层另有最佳结构、汇总置信度和 ranking_scores.csv](assets/AlphaFold3本地实操_种子、五个采样与算力账本/00245.webp)

这个目录结构把采样的每个环节都写在了名字里，读法很直接：

| 名字里的部分 | 含义 |
| --- | --- |
| `seed-1` | 来自 JSON 里 `modelSeeds` 的第 1 个种子 |
| `sample-0` … `sample-4` | 同一个种子下的 5 次采样 |
| `model.cif` | 这一次采样的结构 |
| `confidences.json` | 这一次采样的逐残基/逐对置信度 |
| 外层 `2pv7_model.cif` | 5 个采样里评分最高的那个（默认展示的就是它） |
| `ranking_scores.csv` | 5 个采样各自的排序分，用来比较 |

### 3.2 5 这个数字是可配置的默认值

`--helpfull` 的输出里能看到这个默认值（[【跳转到 16:21】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=981)）：

```
--num_diffusion_samples: Number of diffusion samples to generate.
  (default: '5')
  (an integer)
```

![--helpfull 里的采样相关选项：num_diffusion_samples 默认 5；jackhmmer_n_cpu / nhmmer_n_cpu 默认 min(cpu_count, 8)，超过 8 个 CPU 收益很小](assets/AlphaFold3本地实操_种子、五个采样与算力账本/00981.webp)

这张截图其实一屏之内把本节的三个量都摆出来了：

- `--num_diffusion_samples`（默认 5）：**一个种子生成几个采样**；
- `--jackhmmer_n_cpu` / `--nhmmer_n_cpu`（默认 `min(cpu_count, 8)`）：数据管道的并行度；
- 注释里那句 `Going beyond 8 CPUs provides very little additional speedup`：**并行不是越多越快**。

### 3.3 五个采样怎么用：讲者用的是 RMSD 对照

讲者把 2PV7 的预测结构与 PDB 实测结构叠在一起，用 PyMOL 算 RMSD，得到 4.50 Å（[【跳转到 08:23】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=503)）。

![PyMOL 里对齐预测结构与实测结构，算出的 RMSD 是 4.50 Å](assets/AlphaFold3本地实操_种子、五个采样与算力账本/00503.webp)

值得注意的是：他算的是**外层那个最佳结构**的 RMSD。这在"有实测结构可对照"时是合理做法；但在真实科研场景里没有标准答案，此时 5 个采样之间的**一致性**才是你能拿到的信息——如果 5 个采样在某个界面上分成两派，那这个界面就不该被当成定论。这一点在 Server 那篇博客里展开得更细。
## 四、算力账本：5 分钟推理，5 小时数据管道

### 4.1 时间花在哪：一张对比

讲者把这次运行的时间拆得很清楚（[【跳转到 02:49】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=169)）：

| 阶段 | 耗时 | 说明 |
| --- | --- | --- |
| 数据管道（MSA + 模板搜索） | **约 5 小时**（机械硬盘） | 主要是 MSA；有了 MSA，模板搜索很快 |
| 数据管道（同一套数据库，SSD） | **约 30 分钟** | 讲者之前用固态硬盘时的实测 |
| 结构推理 | **约 5 分钟** | 一个种子的一次推理，日志里是 315.83 秒 |

![幻灯片上写着：在移动硬盘上数据管道搜索阶段耗时约 5h（SSD 上约 10~30min），模型推理阶段耗时约 5min，因此极不推荐把数据库放在机械硬盘上](assets/AlphaFold3本地实操_种子、五个采样与算力账本/00209.webp)

这张表彻底改变了"采样预算"的重心：

- 你可能会以为"多生成几个样本很贵"，但**采样只占整个流程的零头**；
- 真正的时间黑洞是数据管道，而它只跟**数据库放在哪**有关——机械盘 5 小时，SSD 半小时，差一个数量级。

所以讲者的建议很直接：数据库有条件就放 SSD。

### 4.2 省预算的第一招：复用数据管道

既然数据管道这么贵，那就别重复跑。讲者演示了复用方式（[【跳转到 08:23】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=503)）：跑过一遍之后会生成一个 JSON 文件，里面蛋白的 MSA 和模板都已经找好了；你在这个 JSON 上继续加配体，然后指定它为输入文件，**模型推理只需要 5 分钟左右**，因为前面数据管道的时间已经用过了。命令上要加一个选项：

```bash
python run_alphafold.py --json_path=<改过的输入>.json \
  --model_dir=<权重> --output_dir=<输出> \
  --norun_data_pipeline
```

这条路径对"想多试几个种子"的人特别重要：**数据管道跑一次，种子可以换很多次**。如果你的目标是扫种子看多样性，那么预算的正确分配是"一次数据管道 + 多次推理"，而不是每次都从头跑。

### 4.3 省预算的第二招：并行要适可而止

序列搜索的并行度也是预算的一部分。讲者的实测（[【跳转到 16:21】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=981)）：

- 默认用 8 个 CPU 去搜索（`--helpfull` 里写的是 `min(cpu_count, 8)`）；
- 一个进程大约占用 1G 左右内存，可能不到 1G；
- 但"有的时候你增加了 10 倍的 CPU 核心数，整体速度可能只增加两倍，不要搞得太极限"。

![运行 1ESF 时的系统监视器：内存约 38.9/39.3 GB，CPU 16%，GPU 30%——数据管道阶段吃的是内存和 CPU，不是显卡](assets/AlphaFold3本地实操_种子、五个采样与算力账本/01004.webp)

这张系统监视器截图补上了另一半事实：数据管道阶段 GPU 基本闲着（30%），吃的是内存和 CPU。也就是说，**数据管道和模型推理用的是两种不同的资源**，它们的时间不能简单相加，优化手段也完全不同。

## 五、输入不对时，采样救不了：两个反例

这一节的例子严格来说属于输入配置问题（模板、共价键的定义），但它们对"采样预算"的启示很直接：**在输入准备到位之前，多采样只是在错误的方向上多花算力。**

### 5.1 1K4T：多聚体之间的共价键被过滤

讲者选的第二个例子是 1K4T——TOP1、双链 DNA 和拓扑替康的复合物，严格说是五元复合物（DNA 是断开的，共三条 DNA 链）。他本想预测蛋白与 DNA 的共价连接、顺便看汞离子的结合位点，但定义之后**共价键被过滤掉了**，因为程序认为这是"多聚体和多聚体之间的共价键"（[【跳转到 09:53】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=593)）。结果这个例子只能放弃，改为把 MSA 设为空字符串、模板设为空列表，做一次 MSA-free、template-free 的预测。

讲者的结论很克制：这样预测精度肯定好不了，只是比较快；整个时间算上推理也只要 5 分钟左右。**换句话说，这个例子的 5 分钟不是"高效"，而是"跳过了所有该做的准备"。**

### 5.2 1ESF：没有 MSA 和模板，RMSD 差到 16.5 Å

第三个例子是单链蛋白 1ESF（SEA 蛋白，用镉离子置换了锌离子）。讲者想看两件事：缺失序列的预测情况，以及这个少见金属离子的预测效果。

先跑的是 MSA-free、template-free 版本：pTM 0.38、ipTM 0.87、排序分数 0.84，看起来"还算可以接受"。但一算 RMSD 就露馅了（[【跳转到 15:18】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=918)）：

![没有 MSA 和模板时的预测与实测结构对比，PyMOL 算出的 RMSD 是 16.48 Å](assets/AlphaFold3本地实操_种子、五个采样与算力账本/00918.webp)

RMSD 16.48 Å，完全没对上。讲者随后重新把 MSA 和模板信息搜索了一遍，并指出另一个问题：缺失的那段 N 端序列预测得很不合理，置信度可能都在 50 以下（[【跳转到 15:42】](https://www.bilibili.com/video/BV1iuzZY8EwY/?t=942)）。

![UniProt 上 1ESF 的 AlphaFold 预测结构：N 端一段以低置信度（橙/红）向外延伸，说明这段本来就没有稳定结构](assets/AlphaFold3本地实操_种子、五个采样与算力账本/00957.webp)

### 5.3 这一节给采样预算的启示

把两个反例合起来看，能得到一条排序上的判断：

1. **先确认输入**：共价键能不能表达、模板有没有、MSA 搜没搜到——这些决定了结果的上限；
2. **再谈采样**：输入到位之后，增加种子、多看几个采样才有意义；
3. **否则**：你只是在用更多算力，重复地得到一个系统性偏移的答案。

（共价键、修饰残基、模板这些输入侧的问题，属于 3.1 与 3.2.7 的范围，这里只作为"预算该花在哪"的判据。）

## 六、把这套流程固化成采样清单

1. **把 `modelSeeds` 当作实验记录的一部分**：它是输入 JSON 里的字段，改了就是另一个实验。
2. **做对照时固定种子**：同一体系、同一输入、同一种子，结果稳定可比；这是本地版相对 Server 的最大优势。
3. **想探索就显式加种子**：一个种子默认 5 个采样（`--num_diffusion_samples` 默认 5），加种子等于在这个基础上继续扩大搜索。
4. **5 个采样都要看**：外层 `*_model.cif` 只是评分最高的那一个，`ranking_scores.csv` 和 5 个子目录才是完整的采样记录。
5. **数据管道跑一次就复用**：`--norun_data_pipeline` 让"换种子重跑"从 5 小时变成 5 分钟。
6. **并行别超 8**：默认 `min(cpu_count, 8)`，再加核心收益很小；每个进程约 1G 内存。
7. **数据库放 SSD**：机械盘 5 小时 vs SSD 半小时，这是整条链路上最划算的一次优化。

## 小结

- 本地版的采样是**显式**的：种子写在输入 JSON 的 `modelSeeds` 里，日志会打印 `for seed(s) (1)` 和 `rng_seed 1`，输出目录用 `seed-<种子>_sample-<编号>` 命名。
- **固定种子 = 可复现**：同样的输入必然得到同样的输出，所以"跑出来和参考值差很多"基本是环境问题，不是运气问题；代价是只抽了一条去噪路径。
- 一个种子默认生成 **5 个 diffusion 采样**（`--num_diffusion_samples` 默认 5），外层的最佳结构只是其中评分最高的一个。
- 想提高"抽到合理构象"的机会，讲者给的办法是**增加种子数**——这是经验判断，不是保证。
- **预算的大头是数据管道**：机械盘约 5 小时、SSD 约 30 分钟，而推理只要 5 分钟；所以省预算靠"复用数据管道 + 数据库放 SSD + 并行不超过 8"，不是靠少采样。
- **输入不对时采样救不了**：1K4T 的共价键被过滤、1ESF 缺 MSA/模板导致 RMSD 16.5 Å，都是先修输入、再谈采样的例子。

## 关键术语速查

| 术语 | 一句话解释 |
| --- | --- |
| `modelSeeds` | 输入 JSON 里的种子列表；决定这次采样走哪条去噪路径 |
| `rng_seed` | 日志里打印的随机数发生器种子，与 `modelSeeds` 对应 |
| `--num_diffusion_samples` | 一个种子生成几个扩散采样，默认 5 |
| `seed-1_sample-N` | 输出目录名，直接标出"第几个种子、第几次采样" |
| `ranking_scores.csv` | 同一批采样各自的排序分，用于比较而非定论 |
| `--norun_data_pipeline` | 跳过 MSA/模板搜索，直接复用已有数据管道产物做推理 |
| 数据管道（data pipeline） | MSA 与模板搜索阶段，耗时远大于推理，是本地运行的预算大头 |
| `--jackhmmer_n_cpu` | 序列搜索的 CPU 并行度，默认 `min(cpu_count, 8)` |
