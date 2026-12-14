# sleep-boundary-geometry

### Why do sleep-staging models fail at the boundary?

**一句话版：** 睡眠是连续变化的生理过程，但临床和机器学习通常把它切成离散阶段。本项目研究：当模型把一个“正在过渡的 30 秒”强行分到某一类时，错误发生在哪里，为什么“模型不确定”没有提供额外帮助，以及这些错误是否对应真实的生理过渡。

本仓库是项目主页。分析代码、逐 epoch 预测和可复现数值基准位于[主代码仓库](https://github.com/df849k7k8n-max/sleep-abstention-geometry)；冻结数值文件位于[reference 目录](https://github.com/df849k7k8n-max/sleep-abstention-geometry/tree/main/reference)。

## 30 秒看懂

- **问题：** 自动睡眠分期会给每个 30 秒片段贴一个阶段标签，并输出“不确定度”。通常认为不确定度高时应该暂缓判断或转人工。本文检验这一假设是否真的成立。
- **结果：** 在脑电数据中，不确定度在控制 margin（模型离改判还有多远）后，没有稳定增加额外信息；一个与 margin 几乎无关的马氏距离指标也只有接近随机水平的错误识别能力。
- **关键解释：** “被迫错误”和“合理错误”不是两种截然不同的错误机制，而是样本落在两个类别中心之间坐标轴上的不同位置。
- **生理意义：** 从 N2 错判为 N1 的样本确实处在过渡态：它们失去了睡眠纺锤波功率，并呈现从 N2 走向 N1 的频谱结构。
- **边界：** 这是对边界误差几何和生理结构的审计，不是已经验证可用于临床的自动分期或“弃权”系统。

## 为什么值得研究

睡眠分期把连续的脑电活动写成离散标签。在稳定的 N2 或 N3 中，这种压缩通常没有问题；但在入睡、阶段转换或类间差异变小时，一个 30 秒片段可能同时具有两个阶段的特征。

常规思路是让模型输出一个不确定度 `U`，并把高 `U` 的样本交给人工。这个思路隐含一个假设：**在 margin 相近、同样靠近边界的样本里，U 仍能继续区分哪些会错、哪些不会错。**

本项目做的是对这个隐含假设的“几何审计”：

1. U 是否真的提供了 margin 之外的信息？
2. 错误是否只是随机噪声，还是具有稳定的空间位置？
3. 这个几何位置是否对应真实的生理过渡？

## 四个核心概念

| 概念 | 通俗解释 |
|---|---|
| `U` | 模型对自己的答案有多犹豫；主实验使用五个随机种子预测概率的标准差。 |
| `margin` | 当前答案离“改判”有多远；margin 越小，样本越靠近决策边界。 |
| `FCE / RCE` | 模型答错以后，样本在特征空间中更靠近真实类中心，记为 FCE；更靠近预测类中心，记为 RCE。 |
| `τ` | 样本在两个类中心之间的相对位置：0 在真实类中心，1 在预测类中心。 |

几何定义可以直观地写成：

```text
真实类中心                         两类中心的中点                         预测类中心
    τ = 0 ----------------------------- τ = 0.5 ----------------------------- τ = 1
                                           ↑
                                    几何意义上的分界
```

在这套定义下：

- `τ < 0.5` 等价于 FCE：模型已经改判，但样本的几何位置仍在真实类一侧。
- `τ > 0.5` 等价于 RCE：样本确实更靠近模型选择的类中心。

这里的 `τ = 0.5` 是两类中心的中点，是对决策区域的几何描述，并不是把 softmax 决策边界简单当作类中心中点。

## 主要结果

### 1. 不确定度没有稳定提供 margin 之外的信息

主实验包含 Sleep-EDF 的 20 名受试者、18 226 个 30 秒 epoch，其中 4 717 个分类错误。

- 单独使用 `U` 识别错误时，AUROC 为 **0.693**；单独使用 margin 时为 **0.792**。
- 在 margin 之外再加入 `U`，AUROC 只增加 **+0.004**，置信区间跨越零。
- margin 在 **19/20** 名受试者中优于 `U`。
- 在 margin 分层内部，`U` 的平均 AUROC 只有 **0.450**。
- 六个不确定度代理都没有给出稳定增量；七组替代分析中，只有时间切换率出现较小的独立增益（`+0.026`），仍弱于 margin，也没有改变主要结论。
- 一个与 margin 几乎正交的马氏距离指标（`ρ = +0.080`），对错误的 AUROC 也只有 **0.474**。因此，“U 之所以没用，只是因为它和 margin 共线”的解释不足以成立。

**这不是说不确定度在所有任务中都无用。** 它说明：在本研究的数据、模型和边界区域中，不确定度不是一个稳定独立于 margin 的“额外难度信号”。

### 2. 两种错误更像一个几何轴上的两个位置

在共享的可逆线性度量下，FCE 与 `τ < 0.5` 是严格的代数恒等式。

- 在 Sleep-EDF 的 4 717/4 717 个错误中，该关系没有违例。
- 在 HMC 外部队列和三个关键词识别系统中，检查范围同样是零违例。
- 换成共享协方差马氏距离后，被定义为 FCE 的样本集合会变化，与欧氏定义的 Jaccard 重合率只有 **0.374**；但 `FCE ⇔ τ < 0.5` 仍然成立。

这说明 FCE 不是一种天生独立的“生理错误类型”。它更像是：**某个样本在某种度量空间中，相对于两个类中心所在轴线的位置。** 度量会改变哪些样本跨过判据，但不会改变这条几何规律。

### 3. 对 N2→N1，错误位置有生理对应

相对于正确分类的 N2，被迫从 N2 错判到 N1 的 epoch：

- 睡眠纺锤波显著度降低 **0.41 dex**；
- 非周期指数降低 **1.03**；
- 位于 N1-to-N2 频谱跨度的 **0.47**；
- 两项频谱变化均在 **14/14** 名受试者中同向出现。

N2→N3 也表现出相关模式；W→N1 仍然没有得到同样清晰的解释。

这为一种直观解释提供了可量化证据：模型并不只是“随机犯错”，而是在一个连续生理轴的中间区域，把边界附近的样本强行推向了某一侧。

### 4. 仅仅把目标改成连续值，没有解决问题

研究还检验了一个自然补救：如果离散标签造成边界错误，那么改用连续目标是否就能改善？

答案是否定的：

- 分类准确率从 **0.7297** 降到 **0.6730**；
- 只有 **2/20** 名受试者改善；
- 错误答案的置信度反而从 **0.6603** 升到 **0.6708**。

这个实验只排除了“简单换成一个连续目标即可解决分类问题”的方案；它**没有**否定连续生理轴本身的存在。连续轴是否存在，和第 3 个发现是两条相互独立的证据。

## 这对实际应用意味着什么

本研究给出的是一个方向和三个可检验的实践假设：

1. **不要把不确定度自动等同于“需要弃权”。** 首先要与 margin、预测类别和适用范围比较。
2. **一个分期结果不应只报告“标签 + 置信度”。** 更有信息量的报告可能同时包含连续位置、它离边界有多远，以及对应的阶段标签。
3. **边界样本不应一概平滑掉。** 过渡样本可能正是最值得保留和分析的对象。

这些是后续验证假设，不是已经建立临床有效性的建议。

## 证据边界

为了正确理解这项工作的强度，也需要同时看到它的限制：

- 主模型是一个小型单通道 EEG CNN；外部 HMC 队列复现了主要不确定度比较和 `τ` 恒等式，但没有复现所有类别层面的干预结论。
- 单通道 EEG 不含 EOG 或 EMG，因此对清醒、N1 和 REM 的区分受到模态限制。
- `τ` 恒等式要求共享线性度量。使用逐类协方差或非线性边界时，它在约 3.2%–4.7% 的全体样本、21.4%–31.3% 的错误上失效；在其余多数错误上仍成立，说明边界附近多数情况下近似线性，但并非严格线性。
- 连续目标实验是一个受控的负结果，不等同于对 SDV、OSD 等完整连续睡眠深度系统的全面比较。
- 关键词识别审计验证的是误差类型几何，不是不确定度结论。
- 目前没有前瞻性临床验证。不能据此宣称系统已经适合临床决策。

## 给业内人士的两分钟阅读路线

如果只有两分钟，可以这样理解全文：

> **研究问题：** 不确定度能否在 margin 之外告诉我们哪些睡眠分期边界样本会出错？  
> **方法：** 在 LOSO 受试者划分、独立 HMC 队列、多个不确定度代理和三个跨任务系统上，对错误进行几何与生理双重审计。  
> **核验结果：** 不能稳定得到不确定度的条件性增量；但错误在类中心轴上具有严格可检验的位置，并且 N2→N1 的位置对应可测量的频谱过渡。  
> **主要贡献：** 把“不确定度失败”从经验性的模型缺陷，改写成一个可证明、可复现、并能对应生理轴的几何问题。  
> **主要限制：** 几何恒等式要求共享线性度量；分类实验尚未验证连续报告本身能改善临床决策。

## 代码、数据与复现

- [主代码仓库](https://github.com/df849k7k8n-max/sleep-abstention-geometry)：分析脚本、逐 epoch 预测和复现门禁。
- [冻结数值基准](https://github.com/df849k7k8n-max/sleep-abstention-geometry/tree/main/reference)：包括 [`reference/reference.json`](https://github.com/df849k7k8n-max/sleep-abstention-geometry/blob/main/reference/reference.json)。
- 核心复现脚本为 `code/run_core.py`。它从逐 epoch 预测重算摘要和表 2–4 的主要数值，并在数值偏离冻结基准时返回非零退出码。
- HMC 原始数据受提供方条款限制，不能直接再分发；相关的逐 epoch 数组可按合理请求获取。

本仓库是项目主页，当前用于说明研究背景、结果和阅读入口；代码和数值基准维护在上述主代码仓库。

## English overview

**Sleep Geometry** studies why sleep-staging models make structured errors when a continuous physiological process is forced into discrete 30-second labels.

We test whether ensemble uncertainty adds information beyond margin and where misclassifications sit in representation space. In the primary cohort (20 subjects; 18,226 epochs), uncertainty did not add a stable increment beyond margin (+0.004, CI spanning zero), and a nearly orthogonal Mahalanobis proxy reached only AUROC 0.474. Across the studied cohorts, the forced-error identity `FCE ⇔ τ < 0.5` held under shared invertible linear metrics even when changing the metric changed which samples counted as FCE.

For N2→N1 errors, this geometric position corresponded to an intermediate spectrum: lower spindle prominence and a lower aperiodic exponent (both 14/14 subjects). A simple continuous-target model did not improve classification. Together, the results support a bounded interpretation: boundary errors are positions on a continuous physiological axis, rather than unrelated failure mechanisms. They do not yet establish a clinical decision system.

This repository is the project homepage. The [analysis repository](https://github.com/df849k7k8n-max/sleep-abstention-geometry) contains the code and predictions, and the [reference directory](https://github.com/df849k7k8n-max/sleep-abstention-geometry/tree/main/reference) contains the frozen numerical baseline.

## License

MIT License. See [`LICENSE`](LICENSE).
