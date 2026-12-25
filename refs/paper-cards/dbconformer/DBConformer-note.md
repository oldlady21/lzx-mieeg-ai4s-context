# DBConformer: Dual-Branch Convolutional Transformer for EEG Decoding｜中文精读笔记（文件名映射：DBConformer-note.md）

<a id="reading-top"></a>

[三篇导读](<../astra-20261223/README.md>) · **综合笔记** · [设计精读](<../astra-20261223/dbconformer/DBConformer-paper-xray.md>) · [研究卡片](<../astra-20261223/dbconformer/DBConformer-paper-card.md>) · [原文 PDF](<Wang 等 - 2025 - DBConformer Dual-Branch Convolutional Transformer for EEG Decoding.pdf>) · [跨篇分析](<../astra-20261223/DBCONFORMER_CROSS_ANALYSIS.md>) · [离线阅读](<../astra-20261223/index.html#dbconformer-note>)

> **[从图 2 入手](#reading-section-03)**　时间分支先混合电极，空间分支先压缩时间。读到图 6 时再区分两种权重。

| 阅读路线 | 跳到章节 |
|---|---|
| 先读背景 | [01 先读结论](#reading-section-01)　·　[02 背景](#reading-section-02) |
| 再读方法 | [03 走完网络](#reading-section-03)　·　[04 公式算例](#reading-section-04) |
| 回看证据 | [05 实验设计](#reading-section-05)　·　[06 消融与图](#reading-section-06)　·　[07 效率](#reading-section-07)　·　[08 可迁移认识](#reading-section-08) |
| 回查来源 | [09 原始记录](#reading-section-09) |

> **综合笔记已生成；中间产物链部分完成。** 原因是旧 Reader 为摘要式双语交接稿，并非全文逐段双语材料。本笔记依据同版本完整主文、原 PDF 和已完成的 X-Ray 综合，不用摘要替代原文。独立补充材料 Table S1、S6 未提供，相关结论保持未核验。
>
> Ziwei Wang、Hongbin Wang、Tianwang Jia、Xingyi He、Siyang Li、Dongrui Wu；IEEE JBHI，2025，作者接受稿；DOI：10.1109/JBHI.2025.3622725。整理日期：2026-10-15。下文“作者报告”是论文陈述，“阅读解释”是基于结构和证据的推断；教学算例不是实验数据。

<a id="reading-section-01"></a>

## 1. 一段话读懂：重点不是多加一条支路，而是保留另一种可比较的对象

DBConformer 面对的问题是：EEG 同时含有时间变化和通道之间的关系，但常见卷积—Transformer 模型先混合通道，再沿时间组织 token，后续注意力便主要在时间片之间计算。

作者另开一条以通道为 token 的分支，让模型直接比较通道表示；两支各自经过卷积、Transformer 和汇聚，最后拼接分类。

在作者的六个运动想象数据集上，完整模型的 CO、CV、LOSO 平均准确率分别为 **79.37%、82.32%、76.67%**。

这支持“双路径的这套实现组合有效”，尚不能单独证明空间 token 是增益的唯一来源，也不意味着每个数据集都胜出。[原文：Fig. 1–2；Table II、IV；PDF 第 2、4–5、9 页][pdf02]

最值得带走的一点是：**先压缩哪一维，决定了后面的注意力还能直接比较什么。** DBConformer 的时间分支保留时间片身份，空间分支保留通道 token 身份。两种信息并非彻底分离，而是经过不同压缩后，分别留下不同的访问接口。

<a id="reading-section-02"></a>

## 2. 先把背景和问题讲清

一个 EEG trial 可以写成 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>X</mi><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mi>C</mi><mo>×</mo><mi>T</mi></mrow></msup></mrow><annotation encoding="application/x-tex">X&#92;in&#92;mathbb R^{C&#92;times T}</annotation></semantics></math>：<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>C</mi></mrow><annotation encoding="application/x-tex">C</annotation></semantics></math> 个电极通道，每个通道有 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>T</mi></mrow><annotation encoding="application/x-tex">T</annotation></semantics></math> 个采样点。运动想象（motor imagery，MI）分类要从这一段信号判断想象动作类别。

卷积擅长提取局部变化，Transformer 自注意力则让一组 token 相互比较、交换信息。关键在于，Transformer 并不知道“什么是电极、什么是时间”：它只能比较输入时定义好的 token。

如果卷积已经把全部通道混成若干特征，再沿时间切块，那么一个 token 表示某个时间片的混合特征。它仍然可能包含空间信息，却不再与一个原始电极一一对应。因此，“时间分支没有空间信息”不准确；更准确的说法是，“原通道不再作为独立 token 直接参与后续注意力”。[原文：III-C；Table II；PDF 第 4–5 页][pdf04]

作者据此提出：不要让全部空间关系只经过时间表示这一个接口，再建立一条通道 token 路径。这里要区分设计动机和实验事实。论文没有专门测量串行模型的空间信息如何逐层消失，也没有交代真实研发中的失败顺序。我们能够还原的是设计逻辑，而不是作者实际尝试过哪些模型的历史。[原文：Introduction、Related Works；PDF 第 1–3 页][pdf01]

本笔记采用以下术语，避免把名称相似的操作混在一起：

| 术语 | 本文含义 | 容易混淆的地方 |
|---|---|---|
| T-Conformer | 以时间 patch 为 token 的分支 | 仍含通道混合，不是“纯时间信息” |
| S-Conformer | 以通道表示为 token 的分支 | 通道内先提取时间特征，不是直接输入裸电极值 |
| 空间自注意力 | 通道 token 之间的信息交换，矩阵形状为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>C</mi><mo>×</mo><mi>C</mi></mrow><annotation encoding="application/x-tex">C&#92;times C</annotation></semantics></math> | 不等于最终的通道加权汇聚 |
| 通道注意力汇聚 | 为最终通道 token 打分后求加权和，权重为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>α</mi><mi>c</mi></msub></mrow><annotation encoding="application/x-tex">&#92;alpha&#95;c</annotation></semantics></math> | 不等于 Fig. 6(c) 的通道重要性图 |
| 欧氏对齐（Euclidean alignment，EA） | 用被试参考矩阵变换 EEG 的前处理 | 不保证类别分布一致，也不是网络内的注意力 |

<a id="reading-section-03"></a>

## 3. 沿着一个 trial 走过网络

![DBConformer 的时间分支和空间分支](<assets/astra-db-fig02.png>)

**原文图 2**　看两条路径各自在哪一步压缩时间或电极，再看分类器收到的两份向量。 [放大原图](<assets/astra-db-fig02.png>) · [PDF 第 4 页][pdf04]

用 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>B</mi></mrow><annotation encoding="application/x-tex">B</annotation></semantics></math> 表示 batch 大小、<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi></mrow><annotation encoding="application/x-tex">P</annotation></semantics></math> 表示时间 patch 数、<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>D</mi></mrow><annotation encoding="application/x-tex">D</annotation></semantics></math> 表示 token 特征维度。主流程如下；维度说明来自 Table II，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>P</mi></mrow><annotation encoding="application/x-tex">P</annotation></semantics></math> 随输入长度与池化配置而变，不能无依据固定为某个值。[原文：Fig. 2、Table II、式 (3)–(15)；PDF 第 4–6 页][pdf04]

```text
预处理 / EA 后的 EEG：B × C × T
  ├─ T-Conformer
  │   通道混合 → 局部时间卷积 → 时间分块池化
  │   → B × P × D → 时间位置编码 → 时间 Transformer
  │   → 对 P 个 token 求均值 → Ft：B × D
  │
  └─ S-Conformer
      每个通道独立提取局部时间特征 → 沿时间汇聚
      → B × C × 16 → 线性投影 → B × C × D
      → 空间位置编码 → 空间 Transformer
      → 通道注意力加权汇聚 → Fs：B × D

拼接 [Ft; Fs]：B × 2D → MLP → 类别概率
```

### 时间分支：先混合通道，保留时间片

T 分支先进行空间混合和深度时间卷积，再经过批归一化、GELU、dropout 和不重叠平均池化，将信号变成一串时间 token。

加入可学习的位置编码后，Transformer 在这些 token 之间计算注意力，最后沿 token 维求均值得到 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>F</mi><mi>t</mi></msub></mrow><annotation encoding="application/x-tex">F&#95;t</annotation></semantics></math>。Dropout 概率在该结构中为 0.5。[原文：III-C.2、Table II、式 (6)–(8)；PDF 第 5 页][pdf05]

这里的取舍很具体：保留不同时间片作为可比较的对象，但不再保留每个原通道的独立 token 身份。Transformer 可以利用较远时间片的信息，不过“具备这种计算能力”和“实验已经证明某个长程依赖机制”是两回事。

### 空间分支：先压缩时间，保留通道 token

S 分支把每个通道暂时看作一条独立的一维信号，使用 16 个长度为 25 的卷积核提取局部时间特征，再沿时间平均。

每个通道由此得到 16 维描述，经线性投影变为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>D</mi></mrow><annotation encoding="application/x-tex">D</annotation></semantics></math> 维 token。空间位置编码提供通道位置身份，空间 Transformer 建模不同通道 token 的关系，最后由通道注意力汇聚为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>F</mi><mi>s</mi></msub></mrow><annotation encoding="application/x-tex">F&#95;s</annotation></semantics></math>。[原文：III-C.3、Table II、式 (9)–(13)；PDF 第 5–6 页][pdf05]

这一分支并不保留全部时间细节。假如两条通道特征轨迹经时间平均后完全相同，后续 S-Transformer 就不能仅凭这些相同 token 恢复它们原先的细粒度顺序。这是从池化操作直接得到的阅读解释，也说明了它为什么需要与时间分支配合。

空间位置编码也不自动等于真实头皮几何模型。可学习的位置向量让模型识别 token 位置，但论文没有因此获得跨不同电极布局的天然不变性。

### 融合：两种表示一起分类，不是训练两个互相独立的系统

模型将 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>F</mi><mi>t</mi></msub><mo separator="true">,</mo><msub><mi>F</mi><mi>s</mi></msub><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mi>B</mi><mo>×</mo><mi>D</mi></mrow></msup></mrow><annotation encoding="application/x-tex">F&#95;t,F&#95;s&#92;in&#92;mathbb R^{B&#92;times D}</annotation></semantics></math> 拼接，送入三层 MLP，其维度链为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>2</mn><mi>D</mi><mo>→</mo><mn>64</mn><mo>→</mo><mn>32</mn><mo>→</mo><msub><mi>N</mi><mi>c</mi></msub></mrow><annotation encoding="application/x-tex">2D&#92;rightarrow64&#92;rightarrow32&#92;rightarrow N&#95;c</annotation></semantics></math>，使用 ELU 和 dropout，并以交叉熵训练。两分支在分类前没有论文所描述的早期交叉注意力交换，也没有显式去相关或独立性损失。[原文：III-C.4、Table II、式 (14)–(15)；PDF 第 5–6 页][pdf05]

所以“并行解耦”是计算路径分开，不是已经实现了统计独立或严格的信息解耦；分类损失仍会同时塑造两支。它是一种相对节省 token 数的互补表示方案，而不是证明了时空因素可以完全分离。

<a id="reading-section-04"></a>

## 4. 用小算例理解公式真正做了什么

以下均为**教学示例，非论文实验数据**。为方便手算，特征维度和 token 数大幅缩小，也省略了不影响当前公式理解的层；不能把这些数字当成原网络的实际激活。

### 4.1 EA：校正平均二阶尺度，不是把不同类别变成同一分布

论文先计算被试参考矩阵，再左乘其逆平方根：

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mover accent="true"><mi>R</mi><mo>ˉ</mo></mover><mo>=</mo><mfrac><mn>1</mn><mi>n</mi></mfrac><munderover><mo>∑</mo><mrow><mi>i</mi><mo>=</mo><mn>1</mn></mrow><mi>n</mi></munderover><msub><mi>X</mi><mi>i</mi></msub><msubsup><mi>X</mi><mi>i</mi><mi mathvariant="normal">⊤</mi></msubsup><mo separator="true">,</mo><mspace width="2em"/><msub><mover accent="true"><mi>X</mi><mo>&#126;</mo></mover><mi>i</mi></msub><mo>=</mo><msup><mover accent="true"><mi>R</mi><mo>ˉ</mo></mover><mrow><mo>−</mo><mn>1</mn><mi mathvariant="normal">/</mi><mn>2</mn></mrow></msup><msub><mi>X</mi><mi>i</mi></msub><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">&#92;bar R=&#92;frac1n&#92;sum&#95;{i=1}^n X&#95;iX&#95;i^&#92;top,&#92;qquad &#92;tilde X&#95;i=&#92;bar R^{-1/2}X&#95;i.</annotation></semantics></math>

其中 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>X</mi><mi>i</mi></msub><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mi>C</mi><mo>×</mo><mi>T</mi></mrow></msup></mrow><annotation encoding="application/x-tex">X&#95;i&#92;in&#92;mathbb R^{C&#92;times T}</annotation></semantics></math>，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mover accent="true"><mi>R</mi><mo>ˉ</mo></mover><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><mi>C</mi><mo>×</mo><mi>C</mi></mrow></msup></mrow><annotation encoding="application/x-tex">&#92;bar R&#92;in&#92;mathbb R^{C&#92;times C}</annotation></semantics></math>。以上沿用论文写法，不额外补入原式没有写出的中心化或除以时间长度操作。[原文：式 (1)–(2)；PDF 第 4 页][pdf04]

设只有一个二维样本 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>X</mi><mo>=</mo><mi mathvariant="normal">diag</mi><mo>⁡</mo><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">X=&#92;operatorname{diag}(2,1)</annotation></semantics></math>。此时 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mover accent="true"><mi>R</mi><mo>ˉ</mo></mover><mo>=</mo><mi mathvariant="normal">diag</mi><mo>⁡</mo><mo stretchy="false">(</mo><mn>4</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">&#92;bar R=&#92;operatorname{diag}(4,1)</annotation></semantics></math>，逆平方根是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi mathvariant="normal">diag</mi><mo>⁡</mo><mo stretchy="false">(</mo><mn>0.5</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">&#92;operatorname{diag}(0.5,1)</annotation></semantics></math>，于是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mover accent="true"><mi>X</mi><mo>&#126;</mo></mover><mo>=</mo><mi>I</mi></mrow><annotation encoding="application/x-tex">&#92;tilde X=I</annotation></semantics></math>：第一维较大的尺度被压下来。在参考矩阵可逆且使用同一组参考样本时，变换后的平均二阶矩为单位阵；这不保证不同类别或不同被试的高阶分布也相同。

另一个容易忽略的结果是：一般情况下，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mover accent="true"><mi>R</mi><mo>ˉ</mo></mover><mrow><mo>−</mo><mn>1</mn><mi mathvariant="normal">/</mi><mn>2</mn></mrow></msup></mrow><annotation encoding="application/x-tex">&#92;bar R^{-1/2}</annotation></semantics></math> 不是对角阵，会混合原通道。因此，后续“通道 token”应理解为对齐后的通道坐标表示，不能未经验证就把它的权重解释为某个原电极的独立因果贡献。

### 4.2 池化和位置编码：把一段响应变成一个有位置的 token

以某一特征轨迹 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">&#91;</mo><mn>1</mn><mo separator="true">,</mo><mn>3</mn><mo separator="true">,</mo><mn>5</mn><mo separator="true">,</mo><mn>7</mn><mo stretchy="false">&#93;</mo></mrow><annotation encoding="application/x-tex">&#91;1,3,5,7&#93;</annotation></semantics></math> 为例，池化窗口为 2 时，两个时间 patch 的均值是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">&#91;</mo><mn>2</mn><mo separator="true">,</mo><mn>6</mn><mo stretchy="false">&#93;</mo></mrow><annotation encoding="application/x-tex">&#91;2,6&#93;</annotation></semantics></math>。若对应位置编码是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">&#91;</mo><mn>0.1</mn><mo separator="true">,</mo><mn>0.2</mn><mo stretchy="false">&#93;</mo></mrow><annotation encoding="application/x-tex">&#91;0.1,0.2&#93;</annotation></semantics></math>，送入下一步的数值就是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">&#91;</mo><mn>2.1</mn><mo separator="true">,</mo><mn>6.2</mn><mo stretchy="false">&#93;</mo></mrow><annotation encoding="application/x-tex">&#91;2.1,6.2&#93;</annotation></semantics></math>。真实模型中每个 token 是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>D</mi></mrow><annotation encoding="application/x-tex">D</annotation></semantics></math> 维向量，位置编码同样为向量。[原文：式 (6)–(7)、Table II；PDF 第 5 页][pdf05]

池化保留粗时间位置，却损失窗口内细节；位置编码为剩下的 token 提供顺序信息，不会把已被平均掉的细节重新找回来。

### 4.3 自注意力：按相似度借用另一个 token 的信息

单头缩放点积注意力可写成：

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>A</mi><mo>=</mo><msub><mrow><mi mathvariant="normal">softmax</mi><mo>⁡</mo></mrow><mtext>row</mtext></msub><mrow><mo fence="true">(</mo><mfrac><mrow><mi>Q</mi><msup><mi>K</mi><mi mathvariant="normal">⊤</mi></msup></mrow><msqrt><msub><mi>d</mi><mi>k</mi></msub></msqrt></mfrac><mo fence="true">)</mo></mrow><mo separator="true">,</mo><mspace width="2em"/><mi>O</mi><mo>=</mo><mi>A</mi><mi>V</mi><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">A=&#92;operatorname{softmax}&#95;{&#92;text{row}}&#92;left(&#92;frac{QK^&#92;top}{&#92;sqrt{d&#95;k}}&#92;right),&#92;qquad O=AV.</annotation></semantics></math>

<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>Q</mi><mo separator="true">,</mo><mi>K</mi></mrow><annotation encoding="application/x-tex">Q,K</annotation></semantics></math> 分别是查询和键，决定每个 token 从哪些 token 读取信息；<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>V</mi></mrow><annotation encoding="application/x-tex">V</annotation></semantics></math> 是被加权汇总的值。T 分支的注意力矩阵沿时间 token 展开，S 分支则沿通道 token 展开。这是对论文 Transformer 模块的计算展开，不另冒充论文中的新增编号公式。[原文：III-C.2–3；PDF 第 5–6 页][pdf05]

设两个 token 满足 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>Q</mi><mo>=</mo><msqrt><mn>2</mn></msqrt><msub><mi>I</mi><mn>2</mn></msub><mo separator="true">,</mo><mi>K</mi><mo>=</mo><msub><mi>I</mi><mn>2</mn></msub><mo separator="true">,</mo><msub><mi>d</mi><mi>k</mi></msub><mo>=</mo><mn>2</mn></mrow><annotation encoding="application/x-tex">Q=&#92;sqrt2 I&#95;2,K=I&#95;2,d&#95;k=2</annotation></semantics></math>，则得分矩阵为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>I</mi><mn>2</mn></msub></mrow><annotation encoding="application/x-tex">I&#95;2</annotation></semantics></math>。逐行 softmax 后：

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>A</mi><mo>≈</mo><mrow><mo fence="true">&#91;</mo><mtable rowspacing="0.16em" columnalign="center center" columnspacing="1em"><mtr><mtd><mstyle scriptlevel="0" displaystyle="false"><mn>0.7311</mn></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="false"><mn>0.2689</mn></mstyle></mtd></mtr><mtr><mtd><mstyle scriptlevel="0" displaystyle="false"><mn>0.2689</mn></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="false"><mn>0.7311</mn></mstyle></mtd></mtr></mtable><mo fence="true">&#93;</mo></mrow><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">A&#92;approx&#92;begin{bmatrix}0.7311&amp;0.2689&#92;&#92;0.2689&amp;0.7311&#92;end{bmatrix}.</annotation></semantics></math>

若 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>V</mi><mo>=</mo><mo stretchy="false">&#91;</mo><mn>2</mn><mo separator="true">,</mo><mn>4</mn><msup><mo stretchy="false">&#93;</mo><mi mathvariant="normal">⊤</mi></msup></mrow><annotation encoding="application/x-tex">V=&#91;2,4&#93;^&#92;top</annotation></semantics></math>，输出就是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">&#91;</mo><mn>2.5379</mn><mo separator="true">,</mo><mn>3.4621</mn><msup><mo stretchy="false">&#93;</mo><mi mathvariant="normal">⊤</mi></msup></mrow><annotation encoding="application/x-tex">&#91;2.5379,3.4621&#93;^&#92;top</annotation></semantics></math>。第一个 token 保留了较多自己的值，也借用了第二个 token 的信息；第二个同理。这个小算例没有展开多头拼接、残差、归一化和前馈层，因此只说明注意力加权这一步。

### 4.4 两种汇聚：均值保留平均响应，通道注意力学习如何加权

T 分支使用均值。若两个最终时间 token 为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>2</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(2,0)</annotation></semantics></math> 和 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>4</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0,4)</annotation></semantics></math>，则 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>F</mi><mi>t</mi></msub><mo>=</mo><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>2</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">F&#95;t=(1,2)</annotation></semantics></math>。S 分支则给每个最终通道 token <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>z</mi><mi>c</mi></msub><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mi>D</mi></msup></mrow><annotation encoding="application/x-tex">z&#95;c&#92;in&#92;mathbb R^D</annotation></semantics></math> 打分：

<math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><msub><mi>k</mi><mi>c</mi></msub><mo>=</mo><msubsup><mi>w</mi><mn>2</mn><mi mathvariant="normal">⊤</mi></msubsup><mi>tanh</mi><mo>⁡</mo><mo stretchy="false">(</mo><msub><mi>W</mi><mn>1</mn></msub><msub><mi>z</mi><mi>c</mi></msub><mo stretchy="false">)</mo><mo separator="true">,</mo><mspace width="2em"/><msub><mi>α</mi><mi>c</mi></msub><mo>=</mo><mfrac><msup><mi>e</mi><msub><mi>k</mi><mi>c</mi></msub></msup><mrow><munder><mo>∑</mo><mi>j</mi></munder><msup><mi>e</mi><msub><mi>k</mi><mi>j</mi></msub></msup></mrow></mfrac><mo separator="true">,</mo><mspace width="2em"/><msub><mi>F</mi><mi>s</mi></msub><mo>=</mo><munder><mo>∑</mo><mi>c</mi></munder><msub><mi>α</mi><mi>c</mi></msub><msub><mi>z</mi><mi>c</mi></msub><mi mathvariant="normal">.</mi></mrow><annotation encoding="application/x-tex">k&#95;c=w&#95;2^&#92;top&#92;tanh(W&#95;1z&#95;c),&#92;qquad &#92;alpha&#95;c=&#92;frac{e^{k&#95;c}}{&#92;sum&#95;j e^{k&#95;j}},&#92;qquad F&#95;s=&#92;sum&#95;c&#92;alpha&#95;c z&#95;c.</annotation></semantics></math>

这里省略 batch 下标；<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>W</mi><mn>1</mn></msub><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><mrow><msub><mi>d</mi><mi>a</mi></msub><mo>×</mo><mi>D</mi></mrow></msup></mrow><annotation encoding="application/x-tex">W&#95;1&#92;in&#92;mathbb R^{d&#95;a&#92;times D}</annotation></semantics></math>、<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>w</mi><mn>2</mn></msub><mo>∈</mo><msup><mi mathvariant="double-struck">R</mi><msub><mi>d</mi><mi>a</mi></msub></msup></mrow><annotation encoding="application/x-tex">w&#95;2&#92;in&#92;mathbb R^{d&#95;a}</annotation></semantics></math>，其中 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>d</mi><mi>a</mi></msub></mrow><annotation encoding="application/x-tex">d&#95;a</annotation></semantics></math> 是打分网络隐层维度。所有通道的 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>α</mi><mi>c</mi></msub></mrow><annotation encoding="application/x-tex">&#92;alpha&#95;c</annotation></semantics></math> 加起来为 1。[原文：式 (8)、(11)–(13)、Fig. 3；PDF 第 5–6 页][pdf05]

设 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>z</mi><mn>1</mn></msub><mo>=</mo><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><msub><mi>z</mi><mn>2</mn></msub><mo>=</mo><mo stretchy="false">(</mo><mn>0</mn><mo separator="true">,</mo><mn>2</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><msub><mi>W</mi><mn>1</mn></msub><mo>=</mo><msub><mi>I</mi><mn>2</mn></msub><mo separator="true">,</mo><msub><mi>w</mi><mn>2</mn></msub><mo>=</mo><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>0</mn><msup><mo stretchy="false">)</mo><mi mathvariant="normal">⊤</mi></msup></mrow><annotation encoding="application/x-tex">z&#95;1=(1,0),z&#95;2=(0,2),W&#95;1=I&#95;2,w&#95;2=(1,0)^&#92;top</annotation></semantics></math>。分数为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>k</mi><mn>1</mn></msub><mo>=</mo><mi>tanh</mi><mo>⁡</mo><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo><mo>≈</mo><mn>0.7616</mn><mo separator="true">,</mo><msub><mi>k</mi><mn>2</mn></msub><mo>=</mo><mn>0</mn></mrow><annotation encoding="application/x-tex">k&#95;1=&#92;tanh(1)&#92;approx0.7616,k&#95;2=0</annotation></semantics></math>，于是 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>α</mi><mn>1</mn></msub><mo>≈</mo><mn>0.6817</mn><mo separator="true">,</mo><msub><mi>α</mi><mn>2</mn></msub><mo>≈</mo><mn>0.3183</mn></mrow><annotation encoding="application/x-tex">&#92;alpha&#95;1&#92;approx0.6817,&#92;alpha&#95;2&#92;approx0.3183</annotation></semantics></math>，得到 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>F</mi><mi>s</mi></msub><mo>≈</mo><mo stretchy="false">(</mo><mn>0.6817</mn><mo separator="true">,</mo><mn>0.6366</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">F&#95;s&#92;approx(0.6817,0.6366)</annotation></semantics></math>。若直接均值汇聚，则结果为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0.5</mn><mo separator="true">,</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0.5,1)</annotation></semantics></math>。可学习汇聚改变的是各 token 对最终表示的贡献；它不保证产生的权重就是电极的重要性真值。

### 4.5 拼接与损失：把两种表示交给同一个分类目标

接上前面的示例，拼接向量为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>1</mn><mo separator="true">,</mo><mn>2</mn><mo separator="true">,</mo><mn>0.6817</mn><mo separator="true">,</mo><mn>0.6366</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(1,2,0.6817,0.6366)</annotation></semantics></math>。假设经过分类器后得到二分类 logits <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mi>ln</mi><mo>⁡</mo><mn>4</mn><mo separator="true">,</mo><mn>0</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(&#92;ln4,0)</annotation></semantics></math>，则 softmax 概率为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo stretchy="false">(</mo><mn>0.8</mn><mo separator="true">,</mo><mn>0.2</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">(0.8,0.2)</annotation></semantics></math>。若真实类别是第一类，单样本交叉熵为 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mo>−</mo><mi>ln</mi><mo>⁡</mo><mn>0.8</mn><mo>≈</mo><mn>0.2231</mn></mrow><annotation encoding="application/x-tex">-&#92;ln0.8&#92;approx0.2231</annotation></semantics></math>。[原文：式 (14)–(15)；PDF 第 6 页][pdf06]

这一损失只要求整体把类别判对，并没有单独要求时间支和空间支互补。所谓“互补”需要从对照实验与表示分析中寻找证据，不能只由拼接操作推出来。

[回到导航 ↑](#reading-top)

<a id="reading-section-05"></a>

## 5. 实验究竟在比较什么

### 5.1 先看评估对象，不能只记数据集名字

论文的六个 MI 数据集是 BNCI2014001、BNCI2014004、Zhou2016、Blankertz2007、BNCI2014002 和 OpenBMI。

尤其需要注意，BNCI2014001 使用第一 session 的左、右手二分类，而不是常见的四分类全数据设置；BNCI2014004 也仅用第一 session。

OpenBMI 的 Table III 写原始 62 通道、1000 Hz，但实际预处理选取 20 个运动区通道并降采样到 256 Hz。数据集同名不等于可直接横向比较准确率。[原文：IV-A、IV-B、Table III；PDF 第 6–8 页][pdf06]

三种主文 MI 划分回答的是不同问题：

| 设置 | 论文采用的划分 | 主要考察对象 |
|---|---|---|
| CO：时间顺序划分 | 前 80% trial 训练，后 20% 测试 | 同被试较晚记录的分类表现 |
| CV：交叉验证 | 按时间组织的五折划分 | 给定分块规则下的被试内泛化；不等于只用过去预测未来 |
| LOSO：留一被试 | 留出一位被试，其余用于训练 | 该数据与前处理条件下的跨被试泛化 |

跨数据集（CD）结果仅指向补充 Table S1，当前不能复核。MI 配置为 100 epochs、Adam、学习率 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mn>10</mn><mrow><mo>−</mo><mn>3</mn></mrow></msup></mrow><annotation encoding="application/x-tex">10^{-3}</annotation></semantics></math>、batch size 32，报告使用五个随机种子 1–5。

Table IV 虽含均值与 ± 项，但对 ± 的统计含义和跨 seed／被试聚合层级说明不足，本笔记不擅自指定其置信解释。[原文：IV-C、Table IV；PDF 第 7–9 页][pdf07]

EA 也属于评估管线。正文既给出被试参考矩阵的定义，又描述测试样本到来时在线更新；但本轮没有核验代码中的更新先后顺序和参考样本范围。因此既不能据此断言存在信息泄漏，也不能宣布已经排除。完整复现还需要补充逐数据集配置和实际实现。[原文：III-B、IV-C；PDF 第 4、7–8 页][pdf04]

### 5.2 平均领先是主结果，但不是每个比较都成立

下表按 Table IV 的六数据集平均行计算，“增益”为准确率百分点（pp），不是相对百分比。

| 设置 | DBConformer | 表内最佳基线均值 | 平均增益 |
|---|---:|---:|---:|
| CO | 79.37% | IFNet，77.26% | +2.11 pp |
| CV | 82.32% | MSVTNet，80.69% | +1.63 pp |
| LOSO | 76.67% | MSVTNet，75.37% | +1.30 pp |

正文把三个设置的最佳基线都称作 IFNet，与 CV、LOSO 表格不符；这里保留冲突并以表格明确列出的均值计算，而不悄悄统一两种说法。[原文：IV-D、Table IV；PDF 第 8–9 页][pdf08]

具体到 BNCI2014001，三种设置为 80.16%、83.66%、77.67%；BNCI2014004 为 75.09%、74.17%、69.85%。

但 Zhou2016 的 LOSO 中，DBConformer 85.37% 低于 IFNet 86.21%。

Table V 中对应的显著性不能被解释为 DBConformer 显著更好，方向必须回到 Table IV 判断。

还有一些领先非常小：BNCI2014001 CV 相对 EEG Conformer 仅高 0.04 pp，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>p</mi><mo>=</mo><mn>0.08</mn></mrow><annotation encoding="application/x-tex">p=0.08</annotation></semantics></math>；同数据集 LOSO 相对 TMSA-Net 高 0.35 pp，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>p</mi><mo>=</mo><mn>0.059</mn></mrow><annotation encoding="application/x-tex">p=0.059</annotation></semantics></math>，相对 MSVTNet 高 0.57 pp，<math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>p</mi><mo>=</mo><mn>0.14</mn></mrow><annotation encoding="application/x-tex">p=0.14</annotation></semantics></math>。因此，适当的结论是“整体均值较好，局部收益和显著性不一致”，而不是“全面显著胜出”。[原文：Table IV–V；PDF 第 9–10 页][pdf09]

### 5.3 跨任务结果支持架构适用性，不代表一个统一模型跨范式使用

癫痫发作检测使用 CHSZ 和 NICU，以 LOSO 评估；数据经双极导联转换并切为 4 秒非重叠片段。

CHSZ 的 AUC／加权 F1／平衡准确率（BCA）为 91.75／90.31／79.01；NICU 为 72.08／79.23／65.21。

NICU 中相对 EEGNet 的 AUC 和 BCA 增益仅为 0.21、0.42 pp，不能仅凭表内最高值把收益描述得很大。[原文：IV-A–C、Table VI；PDF 第 6–8、10 页][pdf06]

稳态视觉诱发电位（SSVEP）在 Nakanishi2015 上使用 12 类、1 秒窗口，CO 平均准确率 87.59%，相对 IFNet 79.44% 高 8.15 pp。但被试 S2 只有 46.30%，而 S5–S8 为 100%，说明平均数并没有消除明显个体差异。[原文：Table VII；PDF 第 10 页][pdf10]

这些是同一架构在不同任务上分别训练的结果，不是同一组权重未经适配就跨范式解码。Fig. 2 虽画有睡眠分期图标，主文却没有对应睡眠分期实验；不能把示意图扩成第四类已验证任务。临床数据结果也不等于在线或前瞻性诊断验证。

<a id="reading-section-06"></a>

## 6. 消融与可视化：哪些证据真正支撑设计

![五个数据集在三种协议下的四组消融](<assets/astra-db-fig04.png>)

**原文图 4**　各子图的纵轴起点不同。先在同一组内比较去掉空间支、均值汇聚和完整模型，再单看位置编码。 [放大原图](<assets/astra-db-fig04.png>) · [PDF 第 11 页][pdf11]

Fig. 4 比较去掉 S-Conformer、去掉位置编码，以及将通道注意力换成均值汇聚的情况。作者概括为三类删除均导致性能下降。可是图中实际只有五个数据集面板，没有 OpenBMI，与正文“六个数据集”的说法不一致；也没有足够依据把概括提升为每个条件均显著下降。[原文：IV-G、Fig. 4；PDF 第 10–11 页][pdf10]

这些对照支持完整实现中的组件有贡献，但证据仍有边界。去掉 S 分支同时减少参数、计算路径和特征容量，不能排除“多一个分支就有益”的解释；需要参数匹配的非空间支路对照，才能更直接判断空间 token 的特定价值。

位置编码一起移除，也不能分别证明时间位置和空间位置各自必要。注意力替换为均值，支持的是这种汇聚方式在当前实现中的收益，不证明权重具有生理因果含义。

Fig. 5 的 t-SNE 投影中，完整模型的特征看起来更紧凑、分离。它适合作为与分类表现一致的描述，但二维投影会丢失信息，也不直接识别“互补性”的来源。[原文：Fig. 5；PDF 第 11 页][pdf11]

Fig. 6 尤其值得分开看：

- **时间注意力图**：BNCI2014001 的 8 个 token 对应均匀权重为 0.125，而显示色值约为 0.118–0.130，差异并不大。不能把视觉色差直接说成强烈长程机制。
- **空间自注意力图**：显示通道 token 之间的关系，是信息交换矩阵，不是最终汇聚权重。
- **通道重要性图**：正文说明其来自空间自注意力矩阵去掉对角项后的入向关注汇总，不是式 (11)–(13) 的 <math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msub><mi>α</mi><mi>c</mi></msub></mrow><annotation encoding="application/x-tex">&#92;alpha&#95;c</annotation></semantics></math>。其图示尺度和具体缩放过程未充分报告，不能据图恢复一组归一化汇聚概率。

因而，“模型图上强调 C3、Cz、C4 等感觉运动区域”可以作为与任务先验相符的观察；要进一步说这些原电极对预测具有因果重要性，还需要明确作用于原输入的干预、遮蔽或其他验证，并考虑 EA 和 Transformer 已经混合信息。[原文：IV-H、Fig. 6；PDF 第 10–12 页][pdf10]

<a id="reading-section-07"></a>

## 7. 轻量化成立到哪一步

Table VIII 中 DBConformer 有 **92,066** 个参数，EEG Conformer 有 **789,668** 个参数，后者约为前者的 8.58 倍。这是论文较清楚的紧凑性结果，但 DBConformer 并非表中最小的模型。[原文：Table VIII；PDF 第 13 页][pdf13]

训练和推理需要另看。DBConformer 的训练时长是 **203.79 秒**，不是旧笔记写的 159.80 秒——159.80 属于 MSVTNet。

相较 EEG Conformer 的 223.36 秒，训练时长只减少约 **8.76%**；参数少 8 倍不等于训练快 8 倍。

其 0.0087 秒延迟按正文是**每 batch**，而不是整套在线 BCI 从采集到反馈的系统延迟。[原文：IV-I、Table VIII；PDF 第 11、13 页][pdf11]

Table VIII 表题只注明 BNCI2014001，未明确 CO／CV／LOSO。DBConformer 的 77.67% 与 Table IV 的 LOSO 值相同，但 MSCFormer、TMSA-Net、MSVTNet 的数值分别为 75.00%、76.67%、74.60%，与 Table IV LOSO 的 76.02%、77.32%、77.10% 不一致。

因此不能只凭一列相同就确认整张复杂度表采用同一 LOSO 配置；差异来源需要作者或代码说明。

深度与头数敏感性也应谨慎读。作者报告较浅配置、两个头表现较好；Fig. 7(b) 却把横轴写成层数且标 1–6，与正文列出的头数 1、2、4、5、8、10 不一致。这里可以保留作者陈述，不能从图轴可靠还原每个头数的精确效果，也不能把局部最优推广为其他数据的默认最优配置。[原文：IV-J、Fig. 7；PDF 第 11、13 页][pdf11]

[回到导航 ↑](#reading-top)

<a id="reading-section-08"></a>

## 8. 读完之后，哪些认识可以迁移

**可以直接带走的设计认识**是：token 化不是中性的格式转换，而是决定模型后面能够直接比较哪些对象。DBConformer 用两种压缩方式保留两种关系接口，提供了一种理解轻量多分支设计的具体方法。它不要求相信“时间和空间彻底独立”，只要求两种表示在当前任务下有利用价值。

**可以带走的证据习惯**是：整体模型有效、某模块有贡献、某种机制已被识别，是三个不同层级。主结果表主要支持第一层；消融能推进到第二层，但若参数与路径一起变化，就不能自动到第三层。注意力图还要先核对“画的究竟是哪一种权重”，才能讨论解释性。

**尚待验证的启发**是：在预算匹配的条件下比较空间 token 支路与额外时间支路，可帮助判断增益是否真的来自“保留通道身份”；在相同 token 和编码器条件下比较不同时间汇聚方式，可检验 S 分支丢失细粒度时间结构是否构成实际瓶颈。

这些只是由本文引出的可检验问题，不是已确认创新、研究路线决策或实验授权。已有 Card 的第 16 节保留了更完整的候选想法。

对当前 MI-EEG 阅读工作，最稳妥的结论是：DBConformer 值得作为结构清楚、参数适中的混合模型来理解和比较，但引用其性能时必须同时带上任务类别、session、划分、预处理与 EA 条件；引用机制时则必须保留尚未被匹配对照区分的替代解释。

<a id="reading-section-09"></a>

## 9. 来源、复用与本轮检查

> **版本说明**　下列记录属于原综合稿，表内卡片和精读链接保留当时版本。本次只整理展示，首读新稿见篇首。[排版前笔记](<history/20261223-2352-before-layout/DBConformer-note.md>)

### 原文与版本

本笔记使用同目录 [作者接受稿 PDF](<Wang 等 - 2025 - DBConformer Dual-Branch Convolutional Transformer for EEG Decoding.pdf>)，共 14 页，SHA-256：

`94862BE69B14287621B9EF2EEE0A478D5D76ABE869EAA08A3B67688EA1BFD762`

最初输入的 PDF 转写 Markdown（[原路径记录](source_map.json)，原链接已失效，可查[同版 PDF 的逐页提取](<../astra-20261223/dbconformer/_work/source_bundle.json>)） 用作阅读来源之一；数字和图示冲突回查 PDF，不混入其他版本。本文页码均为文件从 1 起算的 PDF 页索引；所核验核心页面与印刷页标签一致。

复用的 X-Ray 已通读转写正文、脚注、图表说明及参考文献清单，并完成核心 PDF 图像核验。本轮重新使用 Card 随附 preparer 解析同版本 14 页 PDF，得到 [note-source-bundle.json](note-source-bundle.json)，validation 为 valid，无错误或警告；解析器自动识别到 15 个公式，但未识别图表清单，因此图表定位依靠原文结构和已有人工回查，不能声称自动提取已覆盖全部图表。

### 产物状态

| 阶段 | 实际文件与状态 | 覆盖、检查及剩余缺口 |
|---|---|---|
| Reader | [DBConformer-paper.md](DBConformer-paper.md)：**partial / updated** | 保留摘要交接和术语；修正英文“原文”标签、耗时及关键边界。不冒称全文双语稿；未重新执行完整 Nature Reader |
| Card | [DBConformer-paper-card.md](DBConformer-paper-card.md)：**updated** | 保留 01–16 节，修复影响综合的事实；沿用结构引用。补充材料仍缺失 |
| X-Ray | [DBConformer-paper-xray.md](DBConformer-paper-xray.md)：**reused** | 保留原长文与核心图表、公式小算例及证据边界；本轮不重写 |
| Note | 本文件：**generated** | 完成主文范围的中文综合；整体产物链因 Reader 覆盖缺口仍标部分完成 |
| 来源支持 | [note-source-bundle.json](note-source-bundle.json)：**generated** | 同版本 PDF 页级提取成功；自动图表清单不完整 |
| Card 审计 | [audit-report.json](audit-report.json)：**updated** | 11 pass、1 warning、0 error；warning 为结构模式未传 bundle，未自动核查图表／公式覆盖 |
| 补充材料 | Table S1、S6：**missing** | CD 结果与完整逐数据集配置不可核验；不能由主文补造 |

旧 source_map.json 和 source_bundle.json 保留作历史追溯，它们含摘要改写、旧数字或不可靠图表映射，本轮不将其当作逐字引文或更新后的定量证据。Reader 和 Card 的修前版本保存在 [history/20261015-note](history/20261015-note/)；修正理由和前后 SHA-256 见 [note-changes.md](note-changes.md)。

本轮适配记录：

- 采用 `paper-note` 编排；Reader 有界补修、Card 更正与脚本复审、X-Ray 原样复用。Card 分析主轴仍为 methods，无次级主轴，外部背景模式为 paper-only。
- Card manifest 的嵌套相对路径未找到术语共享文件，显式改读全局 `nature-shared/core/terminology-ledger.md`；不修改任何 Skill。未发现项目根的 GLOSSARY-MAP.md 或 GLOSSARY.md，沿用原文、Reader 并澄清两种注意力的区别。
- `wait-what-adapted: 中文重述、背景补全、术语核对；原 Skill 未被自动调用`。对整份笔记应用背景补全、概念区分和算例解释，保留负结果与不确定性；不声称符合英文 ASD-STE100。
- 全文可得，未调用 DeepXiv；未查新、未独立核验代码仓库、未运行模型或实验、未调用外部科学审查，也未修改 AI4S 状态或论文主张。
- 本轮核对属于文件／链接检查、Card 结构审计及原文主要事实回查，**不是独立科学审查，也不是复现实验通过**。
- 交付检查：PDF SHA-256 与记录一致；文内 10 处本地链接均可解析；公式与教学数值已核对，修前文件及变更记录均保留。

---

[论文底稿](<DBConformer-paper.md>) · [首读逐页记录](<../astra-20261223/dbconformer/_work/READING.md>) · [排版前原稿](<history/20261223-2352-before-layout/DBConformer-note.md>) · [最初卡片](<DBConformer-paper-card.md>) · [最初精读](<DBConformer-paper-xray.md>) · [回到导航 ↑](#reading-top)

[pdf01]: <Wang 等 - 2025 - DBConformer Dual-Branch Convolutional Transformer for EEG Decoding.pdf#page=1>
[pdf02]: <Wang 等 - 2025 - DBConformer Dual-Branch Convolutional Transformer for EEG Decoding.pdf#page=2>
[pdf04]: <Wang 等 - 2025 - DBConformer Dual-Branch Convolutional Transformer for EEG Decoding.pdf#page=4>
[pdf05]: <Wang 等 - 2025 - DBConformer Dual-Branch Convolutional Transformer for EEG Decoding.pdf#page=5>
[pdf06]: <Wang 等 - 2025 - DBConformer Dual-Branch Convolutional Transformer for EEG Decoding.pdf#page=6>
[pdf07]: <Wang 等 - 2025 - DBConformer Dual-Branch Convolutional Transformer for EEG Decoding.pdf#page=7>
[pdf08]: <Wang 等 - 2025 - DBConformer Dual-Branch Convolutional Transformer for EEG Decoding.pdf#page=8>
[pdf09]: <Wang 等 - 2025 - DBConformer Dual-Branch Convolutional Transformer for EEG Decoding.pdf#page=9>
[pdf10]: <Wang 等 - 2025 - DBConformer Dual-Branch Convolutional Transformer for EEG Decoding.pdf#page=10>
[pdf11]: <Wang 等 - 2025 - DBConformer Dual-Branch Convolutional Transformer for EEG Decoding.pdf#page=11>
[pdf13]: <Wang 等 - 2025 - DBConformer Dual-Branch Convolutional Transformer for EEG Decoding.pdf#page=13>
